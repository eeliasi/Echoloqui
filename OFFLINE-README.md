# Echoloqui 1.0 — Offline edition

The original Windows-only edition (released as EchoGram 1.0) runs speech recognition and text cleanup on your computer. It needs no cloud API key or internet connection for normal dictation.

## Setup

1. The original Windows x64 portable edition is privately archived pending further redistribution review. The following instructions document the historical application.
2. Run Echogram-Portable.exe. On first launch it extracts the bundled app, runtimes and models into your local application data directory. Allow roughly 1.5 GB additional disk space.
3. Allow Windows desktop microphone access if prompted.
4. Focus an editable text field, hold Caps Lock, speak, then release.
5. Open Settings or Exit through the tray icon.

The original build is unsigned. Verify its source and checksum before running it. The folder edition requires keeping all extracted files together.

## Local models

| Model | Purpose |
| --- | --- |
| NVIDIA Parakeet TDT 0.6B v3, INT8 ONNX conversion by istupakov | Speech recognition |
| S1-mini by Superwhisper, Q4_K_M GGUF | Punctuation and filler cleanup |

Both run on the CPU. Models load when needed and shut down after processing. Cold starts can take longer than cloud dictation. Optional Whisper models require additional downloads.

## Privacy and personal words

Speech and cleanup are local. The app processes audio in memory and does not save general audio or transcript history. Optional personal-word recordings and settings stay on the device. The single-file edition keeps personal data under %LOCALAPPDATA%\Echogram\Data. The extracted folder edition uses its own Data folder.

To add a personal word, open Settings, choose Personal words, enter its spelling, record five examples, save the pronunciation and test a sentence.

## Licensing

See [third-party notices](THIRD-PARTY-NOTICES.md), including the model attribution and upstream licenses. The historical download is subject to its bundled third-party terms. The current cloud edition is documented in the [main README](README.md).



