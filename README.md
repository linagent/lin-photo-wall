# PhotoWall · 照片墙

An Apple TV-inspired animated photo wall for Windows. Choose a local photo folder and turn the screen into a flowing wall of memories—offline, private, and lightweight.

一款受 Apple TV 经典照片墙启发的 Windows 桌面应用。选择一个本地照片文件夹，让照片在整面屏幕上翻滚、旋转、飘落和缓慢推进。

> PhotoWall is an independent open-source project and is not affiliated with or endorsed by Apple Inc.
> PhotoWall 是独立开源项目，与 Apple Inc. 无隶属、合作或背书关系。

<p align="center">
  <img src=".github/assets/photowall-preview.jpg" width="900" alt="PhotoWall for Windows — theme selection and local photo start screen">
</p>

<p align="center">
  <a href="https://github.com/linagent/lin-photo-wall/releases/latest/download/PhotoWall-x64-setup.exe"><strong>Download for Windows x64</strong></a>
  ·
  <a href="https://github.com/linagent/lin-photo-wall/releases/latest/download/PhotoWall-x64-portable.exe">Portable x64</a>
  ·
  <a href="https://github.com/linagent/lin-photo-wall/releases/latest">ARM64 & all downloads</a>
</p>

<p align="center">
  <a href="https://github.com/linagent/lin-photo-wall/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/linagent/lin-photo-wall?display_name=tag"></a>
  <a href="https://github.com/linagent/lin-photo-wall/actions/workflows/build.yml"><img alt="Windows build" src="https://github.com/linagent/lin-photo-wall/actions/workflows/build.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/github/license/linagent/lin-photo-wall"></a>
</p>

## Features · 功能

- Animated layouts: rolling grids, horizontal turns, vertex rotations, falling leaves, and slow zooms
- Import a local photo folder through the folder picker or drag and drop
- Three built-in demo themes: Mountains & Sea, City at Night, and Sunlit Forest
- Local-first: photos are processed on your device and never uploaded
- Windows x64 and ARM64 builds
- Installer and portable editions, built with Tauri 2 and Rust

---

- 多种动态效果：翻滚、横向翻滚、顶点旋转、落叶飘与缓慢缩放
- 支持选择本机照片文件夹和拖拽导入
- 内置“山海之间”“城市夜色”“暖阳林间”三套演示主题
- 照片只在本机处理，不会上传
- 支持 Windows x64 与 Windows ARM64
- 基于 Tauri 2 与 Rust，提供安装版和免安装便携版

## Download · 下载

| Device / 用途 | Recommended download / 推荐下载 |
| --- | --- |
| Most Windows PCs / 大多数 Windows 电脑 | [PhotoWall-x64-setup.exe](https://github.com/linagent/lin-photo-wall/releases/latest/download/PhotoWall-x64-setup.exe) |
| Portable, no installation / x64 免安装版 | [PhotoWall-x64-portable.exe](https://github.com/linagent/lin-photo-wall/releases/latest/download/PhotoWall-x64-portable.exe) |
| Windows on ARM installer / ARM64 安装版 | [PhotoWall-arm64-setup.exe](https://github.com/linagent/lin-photo-wall/releases/latest/download/PhotoWall-arm64-setup.exe) |
| Windows on ARM portable / ARM64 免安装版 | [PhotoWall-arm64-portable.exe](https://github.com/linagent/lin-photo-wall/releases/latest/download/PhotoWall-arm64-portable.exe) |

You can also view the [latest release notes](https://github.com/linagent/lin-photo-wall/releases/latest) and [build history](https://github.com/linagent/lin-photo-wall/actions).

也可以前往 [Releases](https://github.com/linagent/lin-photo-wall/releases/latest) 查看最新版本说明，或在 [Actions](https://github.com/linagent/lin-photo-wall/actions) 查看自动构建记录。

### Windows SmartScreen

The current release is not code-signed, so Windows may show a SmartScreen warning on first launch. Verify that the file was downloaded from this repository, then choose **More info → Run anyway** if you want to continue.

当前版本暂未进行代码签名，首次运行时 Windows 可能显示 SmartScreen 提示。请先确认文件来自本仓库，再选择“更多信息 → 仍要运行”。

## Privacy · 隐私

PhotoWall does not upload your photos. Folder scanning, thumbnail generation, caching, and playback all happen locally. Generated thumbnails are stored in the application's local cache directory.

PhotoWall 不会将照片上传到服务器。文件夹扫描、缩略图生成、缓存和播放均在本机完成，生成的缩略图保存在应用的本地缓存目录中。

## Development · 开发

- Frontend / 前端：HTML, CSS, JavaScript
- Desktop / 桌面框架：Tauri 2
- Backend / 后端：Rust
- Builds / 自动构建：GitHub Actions

```bash
cargo install tauri-cli --version "^2"
cargo tauri dev
```

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request. For bugs and feature ideas, open an [Issue](https://github.com/linagent/lin-photo-wall/issues).

欢迎提交改进。发起 Pull Request 前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)；Bug 与功能建议可以提交到 [Issues](https://github.com/linagent/lin-photo-wall/issues)。

## License · 许可

Released under the [MIT License](LICENSE).

本项目采用 [MIT License](LICENSE) 开源。
