# 帧检 · FrameCheck

微短剧送审助手，支持在 Mac 上批量预检母带，生成带片内时钟码和「审核专用」水印的送审副本，并导出 CSV 复核表。视频处理在本机完成。

**[下载 macOS 通用安装包](https://github.com/maoyayini/FrameCheck-Releases/releases/download/v1.0.0/FrameCheck-1.0.0-macOS-universal.dmg)**　·　[版本记录](https://github.com/maoyayini/FrameCheck-Releases/releases)　·　[校验值](https://github.com/maoyayini/FrameCheck-Releases/releases/download/v1.0.0/SHA256SUMS.txt)

## 安装与试用

| 项目 | 说明 |
| --- | --- |
| 版本 | 1.0.0 离线单机版，约 146 MiB |
| 处理器 | Intel 和 Apple 芯片 |
| 目标系统 | macOS 12.7.6，尚待真机验证 |
| 内置组件 | Python 3.12.16、FFmpeg、FFprobe 和水印字体 |
| 授权 | 无需激活即可预检，转码需要有效的本机试用或年版授权 |

> 此构建仅有临时签名，尚未经 Apple Developer ID 签名和公证，macOS 可能阻止打开。如遇拦截，请联系提供方获取已公证版本。请勿关闭系统安全保护。

1. 下载上方 DMG，打开后将帧检拖进 Applications。复制完成后推出磁盘映像。
2. 从「应用程序」打开帧检，默认浏览器会显示仅在本机运行的工作台。
3. 选择原始母带进行预检。需要转码时，点「离线激活」，将设备码私下发给销售方，粘贴对应的授权码完成激活。请勿在公开 Issues 中提交设备码、订单信息或授权码。
4. 选择可写的输出目录，先转一集核对时钟码、水印、声音和字幕，再开始批量处理。按需启用「AI 生成」标识。
5. 退出前导出复核表。表格含本地文件路径，外发前请自行检查。

帧检只处理送审副本，不会覆盖原始母带。技术预检不能替代人工复核，提交前请核实接收方的要求。

## 校验与开源组件

在下载目录运行以下命令，将结果与发布页的 SHA256SUMS.txt 核对。

```sh
shasum -a 256 FrameCheck-1.0.0-macOS-universal.dmg
```

本应用以独立进程调用 Jellyfin FFmpeg 8.1.3-2 和 FFprobe。相关工具按 GPL 第 3 版或后续版本提供。 [下载媒体组件源码、构建脚本及许可证](https://github.com/maoyayini/FrameCheck-Releases/releases/download/v1.0.0/FrameCheck-FFmpeg-8.1.3-2-sources.zip)。此压缩包无需安装。

如只需安装帧检，请选择扩展名为 .dmg 的附件。GitHub 自动生成的 Source code 压缩包仅含本仓库的发布说明。
