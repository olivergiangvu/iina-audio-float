# Audio Float for IINA

Switch audio tracks directly from a floating waveform button in IINA, without opening the full player settings.

[![Stable](https://img.shields.io/badge/Stable-v1.1.0-blue)](https://github.com/olivergiangvu/iina-audio-float/releases/tag/v1.1.0)

[Download](https://github.com/olivergiangvu/iina-audio-float/releases/tag/v1.1.0) · [User guide](docs/USER-GUIDE.md)

## Features

- Floating audio-track list with track metadata and confirmed selection.
- Separate adjustable positions for windowed and fullscreen playback.
- System, Light and Dark appearance.
- Approximate automatic hide when not in use.

## Install and use

1. Download `Audio-Float-for-IINA-v1.1.0.iinaplgz` from Releases.
2. Open **IINA → Settings → Plugins → Install Local Package…** and select the file.
3. Quit IINA completely (⌘Q) and reopen.
4. Play a video with multiple audio tracks, click the waveform, and select a track.

Choose **Audio Tracks → Appearance** to change the theme; use **Adjust position** to move the button.

If the button is hidden, click the video or refocus IINA to wake it. The plugin cannot exactly follow native OSC visibility. Avoid hot-reloading plugins during playback: v1.1.0 mitigates a native overlay hit-testing crash but does not patch IINA itself.

Existing users install over the same plugin to retain settings. [User guide](docs/USER-GUIDE.md) · [IINA upstream issue](https://github.com/iina/iina/issues/6414).

MIT license. Independent community plugin.
