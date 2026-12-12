<div align="center">

<img src="https://github.com/LiveCaption-GUI/livecaption-gui.github.io/raw/main/docs/icon.png" width="128" alt="LiveCaption GUI icon">

# LiveCaption GUI

**A native macOS front-end for [livecaption](https://github.com/six-ddc/livecaption)**

Real-time captions · speaker diarization · transcribe any supported language, translate into any other — all on-device, no cloud, no subscription

[Download DMG](https://github.com/LiveCaption-GUI/livecaption-gui.github.io/releases/latest) · [Website](https://livecaption-gui.github.io) · [Source](https://github.com/LiveCaption-GUI/livecaption-gui.github.io) · [简体中文](README.cn.md)

</div>

---

## About

[LiveCaption GUI](https://github.com/LiveCaption-GUI/livecaption-gui.github.io) is an unofficial graphical front-end for [six-ddc/livecaption](https://github.com/six-ddc/livecaption). The upstream is an excellent command-line tool; we build a native macOS window experience on top of it:

- 🎙️ **Multiple audio sources** — microphone, Zoom / Teams / browser system audio, dual-track cross-checking, audio files
- ⚡ **Real-time streaming recognition** — MLX-powered Apple GPU, word-by-word display, second-pass correction at sentence ends
- 👥 **Speaker diarization** — Sortformer streaming model, up to 4 speakers with stable labels
- 🌍 **Sentence-by-sentence translation** — Hunyuan MT models translate the transcript into any supported target language, with context and a live preview
- 🫧 **Floating captions** — adjustable font size, line width, and opacity; pin anywhere during meetings
- 🔒 **On-device privacy** — audio and inference never leave your Mac; the network is only used for first-run downloads

## Requirements

| | |
| --- | --- |
| Device | Apple Silicon (M1 or later) |
| System | macOS 14.2+ |
| Dependency | [uv](https://docs.astral.sh/uv/) (`brew install uv`) |
| Models | Downloaded automatically on first launch (~3.4 GB) |

## License

Code in this organization is released under the [MIT](https://github.com/LiveCaption-GUI/livecaption-gui.github.io/blob/main/LICENSE) license. The upstream engine and each recognition/translation model are subject to their own license terms.

## Acknowledgements

- [six-ddc/livecaption](https://github.com/six-ddc/livecaption) — the core engine
- [NVIDIA Nemotron](https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b) · [Qwen3-ASR](https://huggingface.co/Qwen) · [Hunyuan MT](https://huggingface.co/tencent) · [Silero VAD](https://github.com/snakers4/silero-vad) — models
