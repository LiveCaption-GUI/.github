<div align="center">

<img src="https://github.com/LiveCaption-GUI/livecaption-gui.github.io/raw/main/docs/icon.png" width="128" alt="LiveCaption GUI 图标">

# LiveCaption GUI

**为 [livecaption](https://github.com/six-ddc/livecaption) 打造的原生 macOS 图形界面**

实时字幕 · 说话人分离 · 任意支持的语言转录成文字，翻译成任何支持的另一种语言 —— 全部在本机运行，无云端、无订阅

[下载 DMG](https://github.com/LiveCaption-GUI/livecaption-gui.github.io/releases/latest) · [项目官网](https://livecaption-gui.github.io) · [源代码](https://github.com/LiveCaption-GUI/livecaption-gui.github.io) · [English](README.md)

</div>

---

## 关于

[LiveCaption GUI](https://github.com/LiveCaption-GUI/livecaption-gui.github.io) 是 [six-ddc/livecaption](https://github.com/six-ddc/livecaption) 的非官方图形界面。上游是一个出色的命令行工具，我们在它的基础上提供原生的 macOS 窗口体验：

- 🎙️ **多种音源** — 麦克风、Zoom / Teams / 浏览器系统音频、双轨分录、音频文件
- ⚡ **实时流式识别** — MLX 驱动 Apple GPU，逐词上屏，句末二次识别纠偏
- 👥 **说话人分离** — Sortformer 流式模型，最多 4 人，编号全程稳定
- 🌍 **逐句翻译** — 混元 MT 模型，把实时转录文字翻译成任何支持的目标语言，带上下文与实时预览
- 🫧 **悬浮字幕** — 字号、行宽、透明度可调，会议时钉在屏幕任意位置
- 🔒 **本机隐私** — 音频与推理全部在设备上完成，联网仅用于首次下载模型

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 设备 | Apple Silicon（M1 及以上） |
| 系统 | macOS 14.2+ |
| 依赖 | [uv](https://docs.astral.sh/uv/)（`brew install uv`） |
| 模型 | 首次启动自动下载（约 3.4 GB） |

## 许可证

本组织下的代码以 [MIT](https://github.com/LiveCaption-GUI/livecaption-gui.github.io/blob/main/LICENSE) 许可证发布。上游引擎与各识别/翻译模型的许可条款单独适用。

## 致谢

- [six-ddc/livecaption](https://github.com/six-ddc/livecaption) — 核心引擎
- [NVIDIA Nemotron](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) · [Qwen3-ASR](https://huggingface.co/Qwen) · [混元 MT](https://huggingface.co/tencent) · [Silero VAD](https://github.com/snakers4/silero-vad) — 模型
