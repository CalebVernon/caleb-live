# Caleb Live

**Live performance. Studio precision.**

Caleb Live is a browser-based live audio mixing and multitrack playback workstation. It combines studio recordings, live microphones and adaptive vocal blending in one interface.

## Features

- Multitrack audio playback
- MP3 and WAV support
- Synchronized audio tracks
- Individual channel volume controls
- Stereo panning
- Mute and solo controls
- Live microphone input
- Master volume control
- Multiple vocal mixing modes

## Vocal Engine

Caleb Live includes four vocal modes:

- **Fully Live** – Uses the live microphone as the primary vocal source.
- **Fully Studio** – Uses the prerecorded studio vocal.
- **Adaptive Studio** – Adjusts studio vocal volume according to live microphone levels.
- **Adaptive Blend** – Dynamically blends studio and live vocals.

Additional controls:
- Microphone sensitivity
- Detection threshold
- Attack and release smoothing
- Noise floor adjustment
- Studio vocal level

## Track Types

Tracks can be assigned specific roles:

- Studio Lead Vocal
- Studio Backing Vocal
- Live Microphone
- Instruments
- Drums
- Other

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Import your audio tracks.
4. Assign each track its correct role.
5. Configure the mixer.
6. Select your preferred vocal mode.
7. Start playback.

**Note:** Microphone access requires HTTPS or localhost.

## Hosting

Caleb Live can be hosted for free using GitHub Pages.

1. Upload `index.html` and `README.md` to your repository.
2. Open repository Settings.
3. Navigate to Pages.
4. Select Deploy from a branch.
5. Select the `main` branch and `/ (root)`.
6. Save.

## Technology

- HTML5
- CSS3
- JavaScript
- Web Audio API
- MediaDevices API

No external audio framework is required.

## Development Status

Caleb Live is an early working prototype. It currently supports multitrack playback, basic mixing, microphone input and adaptive vocal blending.

Features such as multitrack recording, advanced effects, plugin hosting and dedicated monitor outputs are not yet implemented.

## Project Vision

The goal of Caleb Live is to create a professional live audio workstation that combines the flexibility of a traditional mixing console with intelligent vocal blending.

**Caleb Live — Live performance. Studio precision.**
