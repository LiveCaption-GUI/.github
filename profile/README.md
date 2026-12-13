<div align="center">

<img src="https://github.com/LiveCaption-GUI/livecaption-gui.github.io/raw/main/docs/icon.png" width="128" alt="LiveCaption GUI icon">

# LiveCaption GUI

Real-time captions · speaker diarization · transcribe any supported language, translate into any other — all on-device, no cloud, no subscription

**macOS (Apple Silicon) & Windows (NVIDIA CUDA / CPU)**

[Download](https://github.com/LiveCaption-GUI/livecaption-gui-release/releases/latest) · [Website](https://livecaption-gui.app) · [简体中文](README.cn.md)

</div>

---

## About

[LiveCaption GUI](https://livecaption-gui.app) is a native graphical front-end for real-time speech transcription and translation, available for macOS and Windows. The macOS version references the [livecaption](https://github.com/six-ddc/livecaption) CLI engine; the Windows version is built on a fully self-developed engine:

- 🎙️ **Multiple audio sources** — microphone, Zoom / Teams / browser system audio, dual-track cross-checking, audio files
- ⚡ **Real-time streaming recognition** — word-by-word display with end-of-sentence second-pass correction (MLX on Apple Silicon, faster-whisper with NVIDIA CUDA or CPU on Windows)
- 👥 **Speaker diarization** — stable speaker labels throughout a session
- 🌍 **Sentence-by-sentence translation** — translate the live transcript into another supported language, with context and a live preview
- 🫧 **Floating captions** — adjustable font size, line width, and opacity; pin anywhere during meetings
- 🔒 **On-device privacy** — audio and inference never leave your machine; the network is only used for first-run downloads

## Free & Paid

- **Speech recognition (transcription) is free**, including speaker diarization and floating captions.
- **Translation requires a license code.** Buy on the [website](https://livecaption-gui.app/#buy) and activate in Settings → Translation. One code works on 2 devices.

## Requirements

| | macOS | Windows |
| --- | --- | --- |
| Device | Apple Silicon (M1 or later) | NVIDIA GPU recommended (CPU works) |
| System | macOS 14.2+ | Windows 10 22H2+ / Windows 11 |
| Architecture | arm64 | x86-64 (amd64) |
| Models | Downloaded automatically on first launch (~2 GB); `uv` is installed for you | Downloaded automatically on first launch |

## License

- **Website content** ([livecaption-gui.github.io](https://github.com/LiveCaption-GUI/livecaption-gui.github.io)) is released under the [MIT](https://github.com/LiveCaption-GUI/livecaption-gui.github.io/blob/main/LICENSE) license.
- **The LiveCaption GUI applications** are distributed as binaries under a [proprietary license](https://github.com/LiveCaption-GUI/livecaption-gui-release/blob/main/LICENSE): speech recognition is free, translation requires a license code.
- The livecaption engine (macOS) and each recognition/translation model are subject to their own license terms.

## Acknowledgements

- [six-ddc/livecaption](https://github.com/six-ddc/livecaption) — referenced by the macOS engine; the Windows engine is fully self-developed
- [NVIDIA Nemotron](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) · [Qwen3-ASR](https://huggingface.co/Qwen) · [Hunyuan MT](https://huggingface.co/tencent) · [Whisper](https://github.com/openai/whisper) · [Opus-MT](https://huggingface.co/Helsinki-NLP) · [M2M100](https://huggingface.co/facebook/m2m100_418M) · [Silero VAD](https://github.com/snakers4/silero-vad) — models
