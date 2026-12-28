# AGILINK OmniGlove Toolbox

[English Documentation](README.md)

OmniGlove Toolbox 是用于连接 OmniGlove 手套、查看触觉与运动数据、个人标定、OmniHand 遥操作及固件升级的桌面上位机。

## 下载

从[最新版本](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases/latest)的 **Assets** 下载安装包和对应的 SHA-256 校验文件。[版本历史](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases)

- Ubuntu 22.04 / 24.04 x86_64，glibc 2.35 或更高版本。[安装指南](linux/x64/README_zh_cn.md)
- Windows x64。[安装指南](windows/x64/README_zh_cn.md)
- macOS 14 或更高版本，适用于 Apple Silicon。[安装指南](#macos-安装)

安装包包含 Qt/QML、OmniGlove、OmniHand 和 MuJoCo 仿真运行环境。连接设备时请使用平台对应的驱动。

## macOS 安装

适用于搭载 Apple 芯片且运行 macOS 14 或更高版本的 Mac。从[最新版本](https://github.com/AgibotTech/agilink_omniglove_toolbox/releases/latest)下载 `.dmg` 或 `.zip`，以及同名的 `.sha256` 校验文件。

```sh
shasum -a 256 -c omniglove-toolbox-X.Y.Z-macos-arm64.dmg.sha256
```

将 `X.Y.Z` 换成下载的版本号。ZIP 使用对应的 `.zip.sha256`。打开 DMG 后，将 `OmniGlove Toolbox.app` 拖到「应用程序」。使用 ZIP 时先完整解压，再将应用移到「应用程序」。安装包包含应用和仿真所需的运行库。实机遥操作需使用兼容硬件，并按适配器要求安装驱动。

## 主要功能

- 按序列号识别并连接手套，支持左手、右手及多设备。
- 查看触觉分布、POST 手部模型、POST/POSE 抗磁对比和指尖轨迹。
- 完成个人标定，并将选定的标定结果写入手套。
- 使用 .ogrecord 同步录制与回放数据，可同时导出 BVH。
- 支持 OmniHand 2025（O10）、Ultra（T1.5 配置）和 Lite 遥操作，可用 .ogteleop 录制与回放手套输入。
- 校验并升级设备固件，支持 BIN/HEX 文件。

## 文档

- [快速入门指南](doc/zh_cn/QUICK_START.md)
- [故障排除](doc/zh_cn/TROUBLESHOOTING.md)
- [更新日志](CHANGELOG.md)

[木兰宽松许可证，第 2 版](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)
