<p align="center">
  <img src="Echoloqui-Banner.png" alt="Echoloqui — Cloud-powered voice typing" width="100%">
</p>

<p align="center">
  <strong>Hold a key, speak, and watch your words appear.</strong><br>
  Lightweight cloud dictation for Windows and Mac.
</p>

<p align="center">
  <a href="#install-on-mac"><img alt="macOS 13+ | Intel and Apple Silicon" src="https://img.shields.io/badge/macOS-13%2B%20%7C%20Intel%20%2B%20Apple%20Silicon-8B381D?logo=apple&logoColor=white"></a>
  <a href="#install-on-windows"><img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-8B381D?logo=windows&logoColor=white"></a>
  <a href="#setting-up-your-api-accounts"><img alt="5 cloud providers" src="https://img.shields.io/badge/cloud-5%20providers-B95A36"></a>
  <a href="https://github.com/Kryoni/Echoloqui/releases/tag/v2.4.1"><img alt="Version 2.4.1" src="https://img.shields.io/badge/version-2.4.1-F5B648"></a>
</p>

<p align="center">
  <strong><a href="#download">Download</a></strong> ·
  <a href="#features">Features</a> ·
  <a href="#install-on-mac">Mac</a> ·
  <a href="#install-on-windows">Windows</a> ·
  <a href="#setting-up-your-api-accounts">API setup</a> ·
  <a href="#release-history">History</a>
</p>

---

Echoloqui turns your voice into text wherever you type. Hold Caps Lock on Windows or Right Option on Mac, and watch the words appear as your speech is processed. All transcription runs through cloud APIs, so you can use Echoloqui without downloading a local AI model.

## Features

- **Live character typing** — Speak and see your text appear progressively.
- **Automatic provider fallback** — Switches between five cloud services when a quota is reached or a service becomes unavailable.
- **Lightweight** — Records microphone audio and sends it to a cloud service.
- **Personal API keys** — Credentials are stored securely in the Windows user profile or macOS Keychain.
- **Two desktop platforms** — Windows tray app and native macOS menu bar app.

## Download

Download an official release from this repository.

| Platform | Version | File | Requirements |
| --- | --- | --- | --- |
| **Mac** | 2.4.1 | Public cloud release with Windows runtime terms and first-run agreement |
| 2.4.0 | [Echoloqui-macOS.zip](https://github.com/Kryoni/Echoloqui/releases/download/v2.4.1/Echoloqui-macOS.zip) (337 KB) | macOS 13+, Intel or Apple Silicon |
| **Windows** | 2.4.1 | [Echoloqui.exe](https://github.com/Kryoni/Echoloqui/releases/download/v2.4.1/Echoloqui.exe) (166 MB) | Windows x64 |

[View all releases](https://github.com/Kryoni/Echoloqui/releases)

You'll need an internet connection and at least one supported API account. The Mac build compiled and its signature was verified on a macOS runner. Its microphone and hotkey behavior still needs testing on a physical Mac.

## Install on Mac

1. Download and extract the macOS archive, then move the app into Applications.
2. Open Echoloqui. If macOS blocks it because the app is ad-hoc signed, open **System Settings → Privacy & Security**, then choose **Open Anyway** for Echoloqui.
3. Grant microphone and Accessibility permissions in System Settings. Choose **Retry permissions** from Echoloqui's menu if needed.
4. Click the terracotta Echoloqui icon in the menu bar, and add your [API credentials](#setting-up-your-api-accounts).
5. Focus a text field, hold **Right Option**, speak, and release. Choose **Use F8 instead** in the menu if you prefer.

## Install on Windows

1. Download **Echoloqui.exe** and save it in a permanent folder.
2. Double-click the executable. If Windows displays a SmartScreen warning, verify you downloaded it from this repository before choosing **More info → Run anyway**.
3. Read and accept the software and bundled Microsoft runtime terms on first launch. Locate the terracotta Echoloqui icon in the taskbar notification area (the arrow next to the clock may hide it).
4. Right-click the icon and enter your [API credentials](#setting-up-your-api-accounts).
5. Focus a text field, hold **Caps Lock**, speak, and release.

## Setting up your API accounts

Start with Groq or Cloudflare for daily-renewing free allowances, or configure all five services for the most backup capacity. Review each provider's billing settings, free allowances and terms before use. Free allowances can change and may expire; do not create multiple accounts to evade quotas. Keep your own API keys private.

| Priority | Provider | Free allowance |
| --- | --- | --- |
| 1 | [Groq](#1-groq) | Daily request and audio quotas |
| 2 | [Cloudflare Workers AI](#2-cloudflare-workers-ai) | Daily allocation |
| 3 | [Deepgram](#3-deepgram) | One-time introductory credits |
| 4 | [AssemblyAI](#4-assemblyai) | One-time introductory credits |
| 5 | [Speechmatics](#5-speechmatics) | One-time introductory credits |

### 1. Groq

1. Create an account at [Groq Console](https://console.groq.com/).
2. Open [API Keys](https://console.groq.com/keys), choose **Create API Key**, and copy the entire key including the gsk_ prefix.
3. Open the Echoloqui tray or menu bar, select **Groq API key**, paste it, and save.
4. View the daily and minute limits on the [Groq Limits page](https://console.groq.com/settings/limits).

### 2. Cloudflare Workers AI

1. Create a free account at [Cloudflare](https://dash.cloudflare.com/sign-up).
2. Open [Workers AI](https://dash.cloudflare.com/?to=/:account/ai/workers-ai) and choose **Use REST API**.
3. Create a **Workers AI API Token** with Workers AI Read and Edit permissions.
4. Copy that token and the separate 32-character account ID. Enter both in Echoloqui under **Cloudflare API key** and **Cloudflare account ID**.
5. See [Cloudflare's REST API instructions](https://developers.cloudflare.com/workers-ai/get-started/rest-api/) and [free allowance](https://developers.cloudflare.com/workers-ai/platform/pricing/).

### 3. Deepgram

1. Create an account at [Deepgram Console](https://console.deepgram.com/).
2. Open your project, go to **API Keys**, and create a key with transcription access. Copy it when shown.
3. Paste it under **Deepgram API key** in Echoloqui.
4. Check your balance in the dashboard and see [pricing](https://deepgram.com/pricing).

### 4. AssemblyAI

1. Create an account at [AssemblyAI](https://www.assemblyai.com/dashboard/signup).
2. Copy your API key from the dashboard.
3. Paste it under **AssemblyAI API key** in Echoloqui.
4. See [AssemblyAI pricing](https://www.assemblyai.com/pricing).

### 5. Speechmatics

1. Create an account at [Speechmatics](https://portal.speechmatics.com/).
2. Open your project or API keys page and generate a transcription API key.
3. Paste it under **Speechmatics API key** in Echoloqui.
4. See [Speechmatics plans](https://docs.speechmatics.com/administration/plans).

### Automatic mode

Choose **Transcription provider → Automatic** in the tray or menu bar. Echoloqui tries Groq, Cloudflare, Deepgram, AssemblyAI, and Speechmatics in that order. It skips unconfigured providers and returns to earlier providers as their limits reset. If every configured service is unavailable, transcription cannot be completed.

## Controls

| Action | Mac | Windows |
| --- | --- | --- |
| Dictate | Hold Right Option (or F8) | Hold Caps Lock |
| Finish speaking | Release the key | Release Caps Lock |
| Choose provider or edit keys | Menu bar icon | Right-click tray icon |
| Check the last error | Menu bar → Last error | Tray → Last error |

The floating indicator stays visible while Echoloqui finishes processing your speech.

## Privacy

- Audio is transmitted to your selected cloud speech provider for transcription.
- API keys are encrypted using Windows user-profile protection or stored in macOS Keychain.
- Each provider applies its own privacy, retention, quota, and billing policies.

Never post your keys, logs containing credentials, or confidential transcripts in a repository issue.

## Downloads and source

Echoloqui is distributed as free proprietary software. This repository hosts the official downloads, documentation, and release notes. The original offline edition and earlier build artifacts are preserved in a private historical archive.

## Credits

Echoloqui uses [NAudio](https://github.com/naudio/NAudio) and .NET on Windows, plus AppKit, AVFoundation and Security on Mac. Cloud transcription is provided through the APIs listed above. Windows builds include third-party license notices in the tray menu.

## Reporting problems

[Open an issue](https://github.com/Kryoni/Echoloqui/issues) with your platform, version, selected provider, and what happened. Include the non-sensitive text from **Last error** if available.

## Release history

| Version | Change |
| --- | --- |
| 2.4.1 | Public cloud release with Windows runtime terms and first-run agreement |
| 2.4.0 | Echoloqui branding and warm-colored indicators |
| 2.3.1 | Free-quota priority and universal Mac build |
| 2.3.0 | Automatic switching between five providers |
| 2.2.0 | Deepgram support and the previous white icon |
| 2.1 | Faster live transcription |
| 2.0 / 1.1 / 1.0 | Live typing, Groq cloud dictation, original offline release |


## License and privacy

Echoloqui is free proprietary software. See [software license](LICENSE.md), [third-party notices](THIRD-PARTY-NOTICES.md), and [privacy information](PRIVACY.md).

For the original local-model edition, see the [Echoloqui 1.0 offline README](OFFLINE-README.md).





