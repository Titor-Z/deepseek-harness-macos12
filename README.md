# deepseek-harness-macos12

为 macOS 12 用户提供 [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) Desktop 的第三方兼容构建。

官方 Desktop 以 Electron 44 构建，最低要求 macOS 13。本仓库跟进上游 `dsh-v*` 发版，通过 GitHub Actions 自动构建 **Electron 43（macOS 12 可用）** 的 ad-hoc 签名安装包，并自托管 GitHub Release 更新渠道。

- 安装与更新说明：[extra/README-macos12.md](extra/README-macos12.md)
- 构建工作流：[.github/workflows/macos12-release.yml](.github/workflows/macos12-release.yml)
- 上游补丁：[extra/macos-12-support.patch](extra/macos-12-support.patch)

## 构建原理

上游代码不存放于本仓库（保持与上游同步的纯净关系）。构建时工作流从 GitHub 检出上游指定 tag，应用 `extra/macos-12-support.patch`，在 `macos-15` runner 上经 Rosetta 交叉编译 x64 目标：

- Electron 44 → **43.0.0**（macOS 12 下限）
- CUA animator 在 Swift 6 缺失时**优雅跳过**（功能降级，不阻塞打包）
- unsigned 构建路径内嵌自托管更新地址（`DSH_DESKTOP_UPDATE_PUBLIC_URL`），App 更新只走本仓库的 Release 渠道
- 国内下载经 gh-proxy 前缀加速

## Release

| Release | 内容 |
|---|---|
| `macos12-v<版本>` | `.dmg` 安装包 + `sha256.txt`（仅此两个资产） |
| `macos12-update` | 更新渠道：`stable-mac.yml` + 更新 ZIP（自动更新技术资产） |

## 更新补丁

上游变更导致补丁失效时，在上游最新 tag 上重新应用本地改动并重新生成补丁：

```sh
git diff > extra/macos-12-support.patch
```

提交并推送即可；构建失败时工作流会明确提示补丁漂移。

## 免责声明

本项目与 DeepSeek 无隶属关系，不是官方构建，不含官方签名与公证。上游代码版权归 DeepSeek 所有，遵循其 MIT 许可；本仓库的构建配置与补丁以 MIT 许可发布。