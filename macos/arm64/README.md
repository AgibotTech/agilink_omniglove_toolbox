# OmniGlove Toolbox for macOS

The macOS packages require an Apple Silicon Mac running macOS 14.0 or later.

## Install

1. Download the `macos-arm64.dmg` or `macos-arm64.zip` package and its matching `.sha256` file from the [latest release](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases/latest).
2. Put both files in the same folder. In Terminal, open that folder and verify the download. Replace `X.Y.Z` with the version in your filename. For the ZIP, pass its `.zip.sha256` file.

   ```sh
   shasum -a 256 -c omniglove-toolbox-X.Y.Z-macos-arm64.dmg.sha256
   ```

3. Open the DMG and drag `OmniGlove Toolbox.app` to Applications. For the ZIP, extract it first and move the app to Applications.
4. Open OmniGlove Toolbox from Applications.

The package includes the application and simulation runtimes. For OmniHand teleoperation, connect compatible hardware and install the driver required by your adapter.

[中文](README_zh_cn.md) · [Repository home](../../README.md)
