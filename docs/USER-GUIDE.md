# User guide — Audio Float

[Home](../README.md) · [Download v1.1.0](https://github.com/olivergiangvu/iina-audio-float/releases/tag/v1.1.0)

## Install or update

Download the .iinaplgz and use IINA → Settings → Plugins → Install Local Package. Install over the same plugin to preserve settings. Quit IINA completely and reopen. Avoid Reload All Plugins during playback.

## Use

Play a video with multiple audio tracks, click the floating waveform and select a track. The selection mark changes once the player confirms the audio ID. Use Adjust position to move the button separately in windowed and fullscreen playback. Choose Audio Tracks → Appearance → System, Light or Dark.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Button hidden | Click video once or refocus IINA, then click waveform |
| Only one/no alternate track | Check IINA's native Audio menu; the plugin cannot create tracks |
| Theme incorrect | Select System/Light/Dark and verify the preference |
| Crash after update | Quit and cold-start IINA; disable plugin if crash persists |

Auto-hide is approximate, not an exact copy of IINA's native OSC. The mitigation disables hidden overlay hit-testing, but cannot guarantee crash-free native IINA behavior. See [IINA issue #6414](https://github.com/iina/iina/issues/6414).
