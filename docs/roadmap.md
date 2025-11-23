# 从零实现远程控制（Tauri2 + Vue + Rust 全栈）路线图
&gt; 适用：零基础网络编程、想练手又打算长期摆脱 ToDesk 等收费软件  
&gt; 难度：4/5（可逐级通关，每阶段均有可运行 Demo）  
&gt; 周期：8~10 周（每周 10 h）

# 下面把必须踩的 7 大知识板块、对应难度星级、最小可行学习顺序和每阶段可运行的 Demo 一次性列给你，照着爬坑，3~4 个月可以做出“能连、能看、能控”的练手版。

## 一、整体难度星级表（1★～5★）

| 模块 | 关键技术 | 难度 | 备注 |
|------|----------|------|------|
| ① 基础网络 | TCP/UDP、端口、NAT | ★☆☆☆☆ | 地基必须第一步 |
| ② Rust 异步 | tokio、select!、spawn | ★★☆☆☆ | 并发服务器核心 |
| ③ 协议设计 | 消息帧、序列化、心跳 | ★★☆☆☆ | 决定后期是否改协议 |
| ④ P2P 打洞 | STUN、ICE、WebRTC | ★★★☆☆ | 理论简单，调试靠抓包 |
| ⑤ 图形管道 | 截屏、编码、码流控制 | ★★★★☆ | CPU/带宽平衡最难 |
| ⑥ 输入注入 | 模拟键鼠、UAC、提权 | ★★★★☆ | Windows API 地狱 |
| ⑦ 端到端加密 | TLS1.3、密钥交换 | ★★★☆☆ | 没做=裸奔 |

<!-- ![难度地图](image.png) -->

## 二、最小可行路线（MVP）

### 阶段 0：工具链 Hello World（1 天）
1. 装 Rust、Node、Tauri2 模板
2. 创建模板
   ```bash
   npm create tauri-app@latest
   # 选 vue + ts
   cd remote-control
   cargo tauri dev
3. 跑起来能看到空白窗口 → 证明 toolchain 没问题

### 阶段 1：Rust 写个“回声”TCP 服务器（3 天）
- 目标：客户端发一句，服务端回一句
- 收获：学会 tokio::net::TcpListener、异步读写
```rust
// src-tauri/src/main.rs
use tokio::io::{AsyncBufReadExt, AsyncWriteExt};
use tokio::net::{TcpListener, TcpStream};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("0.0.0.0:9222").await?;
    loop {
        let (mut socket, _) = listener.accept().await?;
        tokio::spawn(async move {
            let (r, mut w) = socket.split();
            let mut r = tokio::io::BufReader::new(r);
            let mut line = String::new();
            loop {
                line.clear();
                if r.read_line(&mut line).await.unwrap_or(0) == 0 { return; }
                w.write_all(line.as_bytes()).await.unwrap();
            }
        });
    }
}
```
- 前端用 @tauri-apps/api/core 里的 invoke("tcp_echo", {msg}) 调 Rust 命令，能把消息打到服务器并回显即可。

### 阶段 2：把 TCP 换成 WebSocket，加心跳（5 天）
- 用 tokio-tungstenite，因为浏览器只能 WebSocket
- 定义第一版协议：
```json
    {"type":"ping"}
    {"type":"pong"}
    {"type":"mouse_move","x":100,"y":200}
```
- 前端 Vue 里用原生 WebSocket 连 ws://127.0.0.1:9222
- 成果：能在网页里拖动鼠标，Rust 端打印坐标 → 证明“浏览器 ↔ Rust”通路已通

### 阶段 3：被控端截屏 + 编码（10 天）
- 截屏：
- Windows 用 windows 0.58 crate 调 BitBlt
- Linux 用 xcb / screencapture crate
- 编码：
- 先别管 H264，用 fastest 的 webp 或 png 0-压缩，单帧 < 200 KB 即可
- 把图片 base64 塞进 WebSocket → 前端 <img :src="dataURL"> 实时刷
- 成果：能在浏览器里看到 5-10 fps 的“幻灯片”，先让“看得见”跑起来
### 阶段 4：输入注入（7 天）
- Windows：
- windows-rs 调 SendInput / mouse_event
- 前端 canvas 监听 mousemove/click/keydown，把坐标发回 Rust
- Rust 收到后模拟系统级输入
- 成果：在浏览器里点一下，被控机桌面真的打开文件夹 → “能控”达成
### 阶段 5：中转服务器（7 天）
- 把阶段 2 的 WebSocket 拆两份：
- A 连接：被控端 → 服务器
- B 连接：主控端 → 服务器
- 服务器收到 A 的帧，直接 tx.unbounded_send(frame) 给 B
- 打洞先不做，强制走中继，保证 100 % 能通
- 成果：两台不同家宽机器也能连，延迟 60-120 ms
### 阶段 6：打洞 + 直连（14 天）
- 读 webrtc-rs 的 ice_agent 例子，把 STUN 服务器地址写进去
- 两端先尝试 UDP 打洞，成功就升级成 Quic 或裸 UDP，失败回退阶段 5
- 这一步理论简单，调试最耗时（抓包 + NAT 类型判断）
### 阶段 7：加密 & 登录（7 天）
- 用 rustls 给 WebSocket 上 TLS（wss）
- 被控端第一次启动生成 Ed25519 公钥，主控端输入一次性密码
- 完成后就算“能用”的 1.0 版
## 三、时间估算
- 每周投入 10 小时 ≈ 合计 8-10 周
- 其中 图形编码 & 输入注入 最卡人，做好“1 个月卡壳”的心理准备
- 打洞阶段需要 两台不同 NAT 网络 测试，建议借云手机 + 家用宽带
## 四、降低难度的 3 个“取巧”方案
- 先不做打洞，强制中继 → 省 2 周
- 截屏用 ffmpeg -f gdigrab 命令行拍帧 → 省掉 Windows API 地狱
- 输入注入先用 nircmd 命令行工具 → 快速验证，再慢慢换成 Rust 调用
## 五、结论
- 难度 4/5，但按上面 7 阶段逐级爬坡，每阶段都有可运行 Demo，不会“一口气憋死”
- 图形/输入是最花时间的，先求能跑、再求高清、再求低延迟
- 只要坚持到“阶段 5 中继通”，你就已经甩掉 90 % 的入门者；后续打洞、加密、硬件编码再慢慢迭代

# 带着这份地图，边学边做，3 个月后你就能拥有自己的“ToDesk 青春版”。
