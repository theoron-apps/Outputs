<p align="center"><img src="assets/icon.png" width="128" alt="Outputs"></p>

<h1 align="center">Outputs</h1>

<p align="center">Play your Mac's sound on several outputs at once: Bluetooth and wired headphones, speakers, AirPlay and HDMI. Each output gets its own volume, delay and equalizer, and Outputs keeps them in sync.</p>

<p align="center">
  <a href="https://github.com/theoron-apps/Outputs/releases/latest"><img src="https://img.shields.io/github/v/release/theoron-apps/Outputs?style=flat-square&label=&color=3f7561" alt="Release"></a>
  <img src="https://img.shields.io/badge/macOS-14.2%2B-555?style=flat-square" alt="macOS 14.2+">
  <a href="https://theoron.app/en/outputs"><img src="https://img.shields.io/badge/website-theoron.app-3f7561?style=flat-square&logo=safari&logoColor=white" alt="theoron.app"></a>
</p>

<p align="center"><a href="README.ru.md">Русский</a></p>

> [!IMPORTANT]
> **Outputs is in open beta.** The app is still taking shape, so some things may not work as expected yet. It is provided “as is”, without warranty of any kind, and the developer is not liable for any problems that may arise from its use.
>
> You can help it grow: if something breaks or behaves oddly, please [report it in Issues](../../issues/new/choose). Every report makes the next release better — thank you for testing!

## Features

- **Many outputs, one sound.** Pick any outputs from the menu bar and your Mac plays to all of them at the same time.
- **No Bluetooth lag.** Outputs lines the outputs up on its own, and any fine-tuning is remembered for every set of devices.
- **Click test.** Turn the knob until the clicks in every pair of headphones merge into one.
- **Per-app routing and volume.** Pull a cable from an app to an output: music in one pair of headphones, a call in another. Every app also gets its own volume knob.
- **Living patch bay.** Cables sag and swing, you can grab them, and pulses run along the ones that are playing. Pull a plug out and that output stops like a record; plug it back in and it spins up.
- **Volume that makes sense.** Each output has its own volume knob, and your Mac's volume keys control them all at once.
- **Five-band equalizer** with presets for each output.
- **Comes back on its own.** Reconnected headphones rejoin the group, and if one disconnects, the rest keep playing.
- Live menu bar icon, light and dark theme, welcome guide, English and Russian.

No driver to install. Outputs uses Core Audio process taps, so turning it off or quitting puts the sound back exactly as it was.

## Requirements

macOS 14.2 or later.

## Install

Download `Outputs-X.Y.dmg` from Releases, drag Outputs to Applications and open it. The app is ad-hoc signed, so on first launch right-click it and choose Open. The first time you turn Outputs on, macOS asks for permission to capture system audio: click Allow.

## Build

```bash
xcodebuild -project Outputs.xcodeproj -scheme Outputs -configuration Debug build
Scripts/test_dsp.sh
```

`Scripts/build_release.sh` builds a release, installs it to Applications and makes a DMG.

## Privacy

Outputs never records or saves audio and doesn't send anything anywhere. The only network request is a daily check for new versions on GitHub.

## License

Outputs is free to download and use. Its source code is public under the [PolyForm Noncommercial License 1.0.0](LICENSE): you may read, build and change it for personal and other noncommercial use, but you may not sell it or use it commercially. © 2026 Theoron.
