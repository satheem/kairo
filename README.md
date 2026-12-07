# Kairo

**A local, voice-locked, hands-free AI assistant for macOS.**

Kairo listens for a wake word, checks that it's really you speaking, understands your command with a local language model, controls your Mac, and talks back, all on your own machine. No cloud, no subscriptions, no audio leaving your laptop.

> **Status:** 🚧 In active development. Features below are planned unless marked done in the [roadmap](#roadmap).

---

## Features

- **Wake word**: always-on, low-power detection of "Hey Jarvis" (custom wake word planned)
- **Voice lock**: speaker verification so Kairo only obeys its owner
- **Fast local speech-to-text**: Whisper running on the Apple GPU through MLX
- **Local brain**: any model served by [Ollama](https://ollama.com), with tool calling
- **Near real-time replies**: streamed tokens, spoken sentence by sentence
- **Computer control**: open apps, change volume, take screenshots, and more through AppleScript and shell tools
- **Spoken confirmation** for risky actions, checked against your voiceprint
- **Fully offline** once models are downloaded

## How it works

```
 Mic ──► Wake word ──► Voice activity detection ──► Voice lock
                                                        │
 Speaker ◄── Text-to-speech ◄── Local LLM (Ollama) ◄── Whisper (speech-to-text)
                                     │
                                     ▼
                              Tool calling ──► Mac actions
                                     │
                          (risky? ask "confirm" by voice)
```

1. **Wake word** triggers listening.
2. **VAD** records until you stop talking.
3. **Voice lock** compares the audio to your voiceprint and drops it if it doesn't match.
4. **Whisper** turns speech into text.
5. **The LLM** answers or picks a tool to run.
6. **TTS** speaks the reply while it is still being generated.

## Tech stack

| Stage | Tool |
| --- | --- |
| Language | Python 3.11+ |
| Wake word | [openWakeWord](https://github.com/dscripka/openWakeWord) |
| Voice activity detection | [webrtcvad](https://github.com/wiseman/py-webrtcvad) |
| Speaker verification | [Resemblyzer](https://github.com/resemble-ai/Resemblyzer) |
| Speech-to-text | [MLX Whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper) |
| Language model | [Ollama](https://ollama.com) (4-bit quantised 7B to 8B model) |
| Text-to-speech | macOS `say`, with Kokoro or Piper planned |
| Computer control | AppleScript (`osascript`), `open`, `subprocess` |
| Audio I/O | `sounddevice`, NumPy |

## Requirements

- A Mac with Apple Silicon (developed on an M5, 16 GB memory)
- macOS with microphone, Accessibility and Automation permissions granted to your terminal
- Python 3.11 or newer
- [Homebrew](https://brew.sh)
- [Ollama](https://ollama.com) with a tool-calling model pulled (check with `ollama show <model>`)

## Installation

```bash
git clone https://github.com/<your-username>/kairo.git
cd kairo

brew install portaudio ffmpeg

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Make sure Ollama is running and your model is available:

```bash
ollama list
```

## Setup

1. **Enroll your voice.** Record about 20 seconds of natural speech:

   ```bash
   python -m kairo.enroll
   ```

   This creates your voiceprint locally. It is never uploaded.

2. **Pick your model** in `config.yaml`:

   ```yaml
   model: your-model-name
   wake_word: hey_jarvis
   voice_lock_threshold: 0.75
   ```

3. **Tune the threshold** using your own recordings. Raise it if other voices get through, lower it if Kairo rejects you.

## Usage

```bash
python -m kairo
```

Then say the wake word and give a command:

> "Hey Jarvis, open Safari."
> "Hey Jarvis, set the volume to 30."

## Project structure

```
kairo/
├── __main__.py        # entry point and main loop
├── config.py          # settings
├── audio.py           # mic stream and recording
├── wakeword.py        # wake word detector
├── vad.py             # voice activity detection
├── speaker.py         # voice lock (speaker verification)
├── stt.py             # speech-to-text
├── brain.py           # Ollama chat and tool calling
├── tts.py             # text-to-speech
├── logger.py          # command log
└── tools/
    ├── base.py        # base Tool class
    ├── open_app.py
    ├── volume.py
    └── shell.py       # risky tool, needs confirmation
```

## Safety

Kairo can control your computer, so safety is part of the design:

- **Risky actions need spoken confirmation**, and the confirmation must pass the voice lock.
- **Shell access is limited**: a command blocklist is only a safety net, so prefer narrow, specific tools over general shell access.
- **Every executed action is logged** to a local file for auditing.
- **Voice lock is not bulletproof.** A recording or cloned voice could fool it, so don't rely on it alone for destructive actions.
- Run with an uncensored model at your own risk: it will follow instructions without hesitation, so keep dangerous tools behind confirmation.

## Roadmap

- [ ] Mic recording and playback
- [ ] Speech-to-text with MLX Whisper
- [ ] Chat with local model via Ollama (streaming)
- [ ] Spoken replies, sentence by sentence
- [ ] Wake word and voice activity detection
- [ ] Voice lock (speaker verification)
- [ ] Tool calling and Mac control
- [ ] Spoken confirmation for risky actions
- [ ] Full end-to-end loop
- [ ] Auto-start at login (launchd)
- [ ] Natural voice (Kokoro or Piper)
- [ ] Barge-in: interrupt Kairo by speaking
- [ ] Memory across sessions
- [ ] Custom wake word ("Hey Kairo")
- [ ] Screen awareness with a vision model

## Contributing

This is a learning project built by hand. Issues and suggestions are welcome. Open an issue before sending a large pull request.

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgments

[Ollama](https://ollama.com), [MLX](https://github.com/ml-explore/mlx), [OpenAI Whisper](https://github.com/openai/whisper), [openWakeWord](https://github.com/dscripka/openWakeWord), and [Resemblyzer](https://github.com/resemble-ai/Resemblyzer).
