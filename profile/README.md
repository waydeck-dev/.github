# waydeck

A **Wayland-based headless game streaming server** written in Rust, focused on isolated headless sessions, zero-copy GPU pipelines, low-latency gaming optimizations, and **Moonlight** client compatibility.

> Blending the spirit of *droiddeck* and *waydroid*, **waydeck** brings a clean Wayland-native streaming host designed for desktop GPUs and handheld-style gaming workflows.

## Highlights

- **Headless Wayland & XWayland Isolation** — Built on `smithay` to run games and launchers (Steam Big Picture, Proton, emulators, etc.) inside isolated headless sessions without interfering with your host desktop.
- **Zero-Copy GPU Pipeline** — Vulkan Compute color conversion (`BGRA → NV12/P010`) directly into hardware video encoding (`hevc_vulkan` / VAAPI) via DMA-BUF, minimizing CPU copies and capture jitter.
- **Low-Latency Gaming Optimizations** — Strict frame pacing, tight CBR VBV control, burst-shaped packet pacing, isolated PipeWire → Opus audio sinks, and `/dev/uinput` virtual keyboard, mouse, and Xbox gamepad support with force-feedback rumble.
- **Moonlight Compatible** — Decoupled `SessionTransport` architecture with **Moonlight / GameStream** compatibility as the first-class receiving frontend (macOS, Windows, Linux, iOS, Android, TV), while keeping a native UDP + software-PLL transport path for ultra-low-latency experiments.

---

# waydeck（中文简介）

**waydeck** 是一套基于 **Wayland 协议**、使用 Rust 编写的**无头（Headless）游戏串流服务端**，专注于无头会话隔离、零拷贝 GPU 管线、低延迟游戏优化，并兼容 **Moonlight** 客户端。

> 名称融合 `droiddeck` 与 `waydroid`，定位为面向 Wayland 生态与掌机/客厅串流体验的游戏串流服务端。

## 核心特性

- **无头 Wayland + XWayland 隔离会话** — 基于 `smithay` 构建独立无头合成器，可在不影响宿主机桌面的前提下运行 Steam Big Picture、Proton 游戏与模拟器等应用。
- **零拷贝 GPU 编码管线** — 通过 Vulkan Compute 完成色彩转换（`BGRA → NV12/P010`）并经 DMA-BUF 直连硬件编码器（`hevc_vulkan` / VAAPI），减少 CPU 拷贝与抓屏抖动。
- **面向游戏的低延迟优化** — 严格固定帧节拍、紧 CBR VBV 码率控制与发包整形；配套独立 PipeWire 虚拟音频 Sink（Opus 低延迟编码）及 `/dev/uinput` 虚拟键鼠与 Xbox 手柄（含震动反馈）。
- **兼容 Moonlight 客户端** — 传输层通过 `SessionTransport` 抽象解耦，默认以 **Moonlight / GameStream** 兼容前端作为第一接收端（覆盖 macOS、Windows、Linux、iOS、Android、TV 等），同时保留自研原生 UDP + 软件 PLL 时钟锁相路线。

## License

Dual-licensed under `MIT OR Apache-2.0`.
