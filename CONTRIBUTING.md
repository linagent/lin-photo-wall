# Contributing to PhotoWall

Thank you for helping improve PhotoWall.

感谢你参与改进 PhotoWall。

## Before opening an issue

- Search existing issues first.
- For a bug, include the PhotoWall version, Windows version, CPU architecture (x64 or ARM64), and clear reproduction steps.
- Screenshots or short screen recordings are especially useful for visual or animation problems.
- Do not attach private photos. Replace them with non-sensitive sample images before reporting a problem.

## Pull requests

1. Create a focused branch from `main`.
2. Keep the change limited to one clear purpose.
3. Test the relevant flow with `cargo tauri dev`.
4. Describe what changed, why it changed, and how you verified it.

For animation changes, please include a short before/after recording when possible. PhotoWall's motion and visual rhythm are part of the product behavior, so avoid unrelated animation rewrites in the same pull request.

## 中文说明

- 提交 Bug 前请先搜索已有 Issue，并写明 PhotoWall 版本、Windows 版本、x64/ARM64 架构和复现步骤。
- 请勿上传私人照片；可先替换成无敏感信息的示例图片。
- 每个 Pull Request 尽量只处理一个明确问题，并说明测试方式。
- 修改动画时建议附上修改前后的短录屏，避免在同一提交中顺带重写无关动画逻辑。
