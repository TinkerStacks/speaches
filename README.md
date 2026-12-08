# Speaches

`speaches` is an OpenAI API-compatible server supporting streaming transcription, translation, and speech generation. Speach-to-Text is powered by [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and for Text-to-Speech [piper](https://github.com/rhasspy/piper) and [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) are used. This project aims to be Ollama, but for TTS/STT models.

See the documentation for installation instructions and usage: [tinkerstacks.github.io/speaches](https://tinkerstacks.github.io/speaches/)

## Features:

- OpenAI API compatible. All tools and SDKs that work with OpenAI's API should work with `speaches`.
- Audio generation (chat completions endpoint) | [OpenAI Documentation](https://platform.openai.com/docs/guides/realtime)
  - Generate a spoken audio summary of a body of text (text in, audio out)
  - Perform sentiment analysis on a recording (audio in, text out)
  - Async speech to speech interactions with a model (audio in, audio out)
- Streaming support (transcription is sent via SSE as the audio is transcribed. You don't need to wait for the audio to fully be transcribed before receiving it).
- Dynamic model loading / offloading. Just specify which model you want to use in the request and it will be loaded automatically. It will then be unloaded after a period of inactivity.
- Text-to-Speech via `kokoro`(Ranked #1 in the [TTS Arena](https://huggingface.co/spaces/Pendrokar/TTS-Spaces-Arena)) and `piper` models.
- GPU and CPU support.
- [Deployable via Docker Compose / Docker](https://tinkerstacks.github.io/speaches/installation/)
- [Realtime API](https://tinkerstacks.github.io/speaches/usage/realtime-api)
- [Highly configurable](https://tinkerstacks.github.io/speaches/configuration/)

Please create an issue if you find a bug, have a question, or a feature suggestion.

## Demos

### Realtime API

https://github.com/user-attachments/assets/457a736d-4c29-4b43-984b-05cc4d9995bc

(Excuse the breathing lol. Didn't have enough time to record a better demo)

### Streaming Transcription

TODO

### Speech Generation

https://github.com/user-attachments/assets/0021acd9-f480-4bc3-904d-831f54c4d45b

## Continuous Integration

The `test` GitHub Actions workflow is disabled by default because the tests are slow and need secrets. To enable it, set the repository variable `ENABLE_TESTS` to `true` (Settings > Secrets and variables > Actions > Variables).

When enabled, the workflow uses the following secrets:

- `OPENAI_API_KEY`: used as the chat completion backend for the realtime tests.
- `HF_TOKEN_W_PYANNOTE_GATED_MODEL_ACCESS`: Hugging Face token with access to the gated pyannote models.

Tests that depend on a missing model or a gated model without access are skipped with a warning instead of failing.

To run the tests locally, use `uv run pytest tests/`.
