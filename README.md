# Jarvis Mark

A voice-controlled AI assistant based on Mark-X.1, customized and maintained by initialwear2025-crypto.

## Features

- 🎤 Voice interaction (speech-to-text)
- 🤖 LLM-powered responses
- 🔊 Text-to-speech output
- 🖥️ Graphical user interface
- 💾 Memory system for context retention

## Original Source

This project is based on [Mark-X.1](https://github.com/FatihMakes/Mark-X.1) by FatihMakes.

## Requirements

See `REQUIREMENTS.txt` for dependencies.

## Setup

1. Install dependencies:
   ```bash
   pip install -r REQUIREMENTS.txt
   ```

2. Configure your settings in the `config/` directory

3. Run the assistant:
   ```bash
   python main.py
   ```

## Structure

- `main.py` - Entry point
- `llm.py` - Language model integration
- `speech_to_text.py` - Voice input processing
- `tts.py` - Text-to-speech output
- `ui.py` - User interface
- `core/` - Core functionality
- `actions/` - Action modules
- `memory/` - Context and memory storage
- `config/` - Configuration files

## License

See original project for license information.
