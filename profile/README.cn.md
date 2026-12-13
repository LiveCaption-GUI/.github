<div align="center">

<img src="https://github.com/LiveCaption-GUI/livecaption-gui.github.io/raw/main/docs/icon.png" width="128" alt="LiveCaption GUI 图标">

# LiveCaption GUI

实时字幕 · 说话人分离 · 任意支持的语言转录成文字，翻译成任何支持的另一种语言 —— 全部在本机运行，无云端、无订阅

**macOS（Apple Silicon）和 Windows（NVIDIA CUDA / CPU）**

[下载](https://github.com/LiveCaption-GUI/livecaption-gui-release/releases/latest) · [官网](https://livecaption-gui.app) · [English](README.md)

</div>

---

## 关于

[LiveCaption GUI](https://livecaption-gui.app) 是实时语音转录与翻译的原生图形界面，支持 macOS 和 Windows。macOS 版参考了 [livecaption](https://github.com/six-ddc/livecaption) 命令行引擎；Windows 版为完全自研引擎：

- 🎙️ **多种音源** — 麦克风、Zoom / Teams / 浏览器系统音频、双轨分录、音频文件
- ⚡ **实时流式识别** — 逐词上屏，句末二次识别纠偏（macOS 用 MLX 驱动 Apple GPU；Windows 用 faster-whisper，支持 NVIDIA CUDA 或 CPU）
- 👥 **说话人分离** — 全程稳定的说话人标签
- 🌍 **逐句翻译** — 把实时转录文字翻译成另一种支持的语言，带上下文与实时预览
- 🫧 **悬浮字幕** — 字号、行宽、透明度可调，会议时钉在屏幕任意位置
- 🔒 **本机隐私** — 音频与推理全部在设备上完成，联网仅用于首次下载模型

## 免费与付费

- **语音识别（转录）免费**，包括说话人分离和悬浮字幕。
- **翻译需要激活码**。在[官网](https://livecaption-gui.app/#buy)购买后，在 设置 → 翻译 中激活，一个激活码可在 2 台设备使用。

## 系统要求

| | macOS | Windows |
| --- | --- | --- |
| 设备 | Apple Silicon（M1 及以上） | 推荐 NVIDIA 显卡（CPU 可用） |
| 系统 | macOS 14.2+ | Windows 10 22H2+ / Windows 11 |
| 架构 | arm64 | x86-64（amd64） |
| 模型 | 首次启动自动下载（约 2 GB），`uv` 会自动安装 | 首次启动自动下载 |

## 许可证

- **网站内容**（[livecaption-gui.github.io](https://github.com/LiveCaption-GUI/livecaption-gui.github.io)）以 [MIT](https://github.com/LiveCaption-GUI/livecaption-gui.github.io/blob/main/LICENSE) 许可证发布。
- **LiveCaption GUI 应用**以二进制形式分发，遵循[专有许可协议](https://github.com/LiveCaption-GUI/livecaption-gui-release/blob/main/LICENSE)：语音识别免费，翻译需要激活码。
- livecaption 引擎（macOS）与各识别/翻译模型的许可条款单独适用。

## 致谢

- [six-ddc/livecaption](https://github.com/six-ddc/livecaption) — macOS 版引擎参考了该项目；Windows 版引擎为完全自研
- [NVIDIA Nemotron](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) · [Qwen3-ASR](https://huggingface.co/Qwen) · [混元 MT](https://huggingface.co/tencent) · [Whisper](https://github.com/openai/whisper) · [Opus-MT](https://huggingface.co/Helsinki-NLP) · [M2M100](https://huggingface.co/facebook/m2m100_418M) · [Silero VAD](https://github.com/snakers4/silero-vad) — 模型
