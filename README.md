# AGILINK OmniGlove Toolbox

[中文文档](README_zh_cn.md)

OmniGlove Toolbox is the desktop application for connecting OmniGlove gloves, viewing tactile and motion data, personal calibration, OmniHand teleoperation, and firmware updates.

## Download

Get the installation package and its SHA-256 checksum from **Assets** on the [latest release](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases/latest). [Release history](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases)

- Ubuntu 22.04 / 24.04 x86_64 with glibc 2.35 or later. [Installation guide](linux/x64/README.md)
- Windows x64. [Installation guide](windows/x64/README.md)
- macOS 14 or later on Apple Silicon. [Installation guide](#install-on-macos)

The packages include the Qt/QML, OmniGlove, OmniHand, and MuJoCo runtimes. Connect devices using the drivers for your platform.

## Install on macOS

Download the Apple Silicon `.dmg` or `.zip` and the matching `.sha256` from the [latest release](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases/latest).

```sh
shasum -a 256 -c omniglove-toolbox-X.Y.Z-macos-arm64.dmg.sha256
```

Use the version in your downloaded filename. For the ZIP, use its matching `.zip.sha256` file. Open the DMG and drag `OmniGlove Toolbox.app` into Applications, or extract the ZIP and move the app into Applications. The package includes the application and simulation runtimes. For physical teleoperation, use compatible hardware and install any driver required by your adapter.

## Features

- Discover gloves by serial number and connect left, right, or multiple devices.
- View tactile maps, POST hand models, POST/POSE magnetic interference comparison, and fingertip trajectories.
- Calibrate each hand and write the selected calibration to the glove.
- Record and replay synchronized data as .ogrecord, with optional BVH export.
- Teleoperate OmniHand 2025 (O10), Ultra (T1.5 configuration), and Lite. Record and replay glove inputs as .ogteleop.
- Validate and update device firmware using BIN/HEX files.

## Documentation

- [Quick Start Guide](doc/en/QUICK_START.md)
- [Troubleshooting](doc/en/TROUBLESHOOTING.md)
- [Changelog](CHANGELOG.md)

[Mulan PSL v2](LICENSE) · [Third-Party Notices](THIRD_PARTY_NOTICES.md)
