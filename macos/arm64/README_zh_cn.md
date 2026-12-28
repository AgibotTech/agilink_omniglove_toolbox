# macOS 安装指南

适用于搭载 Apple 芯片且运行 macOS 14.0 或更高版本的 Mac。

## 安装

1. 从[最新版本](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases/latest)下载 `macos-arm64.dmg` 或 `macos-arm64.zip` 安装包，以及对应的 `.sha256` 校验文件。
2. 将两个文件放在同一目录，在终端进入该目录后执行校验。将 `X.Y.Z` 替换为下载文件名中的版本号。使用 ZIP 时，指定对应的 `.zip.sha256` 文件。

   ```sh
   shasum -a 256 -c omniglove-toolbox-X.Y.Z-macos-arm64.dmg.sha256
   ```

3. 打开 DMG，将 `OmniGlove Toolbox.app` 拖到「应用程序」。如果下载的是 ZIP，先完整解压，再将应用移到「应用程序」。
4. 从「应用程序」打开 OmniGlove Toolbox。

安装包包含应用和仿真所需的运行库。使用 OmniHand 实机遥操作时，请连接兼容硬件，并按适配器要求安装驱动。

[English](README.md) · [仓库首页](../../README_zh_cn.md)
