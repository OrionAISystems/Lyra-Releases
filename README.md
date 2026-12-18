# Lyra — official downloads

Lyra is a free, open-source, local-first voice dictation and speech-to-text app
for Windows, with an Arch Linux build for Plasma Wayland. Use the microphone
bar or a global shortcut to turn speech into text with local NVIDIA Parakeet
recognition. On Windows, Lyra automatically inserts the text into the active
application. An NVIDIA GPU is optional.

[Download the latest stable release](https://github.com/OrionAISystems/Lyra-Releases/releases/latest) · [Source code](https://github.com/OrionAISystems/Lyra) · [Changelog](https://github.com/OrionAISystems/Lyra-Releases/blob/main/CHANGELOG.md)

![Lyra Home screen in the application UI preview](https://raw.githubusercontent.com/OrionAISystems/Lyra/main/docs/design/lyra-home.png)

## Installation

- **Windows x64:** download `Lyra_*_x64-setup.exe` from the latest stable release and run it. Open Audio & Engine to select and install the local speech runtime and model. See the [Windows setup guide](https://github.com/OrionAISystems/Lyra/blob/main/docs/SETUP.md).
- **Arch Linux x86-64:** download the `.pkg.tar.zst` package and accompanying `.sha256` file. Verify the checksum and install the package with `pacman -U`. See the [Plasma Wayland setup guide](https://github.com/OrionAISystems/Lyra/blob/main/docs/LINUX.md) for requirements and feature coverage. Lyra delivers text to the clipboard on Linux.

## Windows system requirements

- Windows x64, 8 GB RAM and a modern four-core CPU.
- Approximately 2 GB of free disk space during setup.
- A CPU runtime is available without a dedicated GPU or CUDA Toolkit.

The default local [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) model is approximately 714 MB. Runtime and model installation are approved separately inside the app. Systems with 4 GB RAM may load the model for short utterances, but fall below the supported performance baseline.

## Features and privacy

Lyra supports configurable dictation shortcuts, text cleanup, custom vocabulary,
local corrections and snippets. Windows also offers target-aware automatic
insertion, optional local transcript History and Scratchpad.

Local Only mode processes speech on your device. The default local-first
cloud-fallback mode automatically sends audio to OpenAI if local recognition
fails and an OpenAI credential is configured. Lyra never saves microphone
recordings, and transcript History starts off. See the [project README](https://github.com/OrionAISystems/Lyra#privacy) for further details.

## Releases and updates

This repository hosts the official Windows installers, Arch packages, updater
artifacts, seasonal themes and release history. Lyra's MIT-licensed source
is available in [OrionAISystems/Lyra](https://github.com/OrionAISystems/Lyra).

Windows clients use the public [Tauri updater feed](https://github.com/OrionAISystems/Lyra-Releases/releases/latest/download/latest.json)
with signature verification. Authenticode signing is optional, so Windows may
display a publisher trust prompt for an unsigned installer. Arch packages are
updated through pacman and have a SHA-256 checksum alongside each release.
