# macOS 12 Build — 第三方构建说明

本仓库 fork 自 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)，为 macOS 12 用户提供官方不支持的 macOS 12 兼容构建。

## 为什么需要这个 fork

- 官方 Desktop 以 **Electron 44** 构建，最低要求 macOS 13；本fork 降级为 **Electron 43.0.0**（下限 macOS 12）
- 官方 CUA animator 依赖 Swift 6 工具链；本 fork 在工具链缺失时**优雅跳过 animator**（功能降级，不阻塞打包）
- 官方更新渠道（腾讯 COS / download.deepseek.com）本 fork 无法使用；打包内嵌的更新地址指向本 fork 的 GitHub Release 渠道

## 构建产物（Release）

| Release | 内容 |
|---|---|
| `macos12-v<版本>` | 每个上游 `dsh-v*` tag 一份，产物恰好两个：`.dmg` 安装包 + `sha256.txt` 校验文件 |
| `macos12-update` | 更新渠道（技术资产）：`stable-mac.yml` + 更新 ZIP，App 自动更新读取此处；非下载入口 |

- **Ad-hoc 签名，未公证**。Gatekeeper 会拦截直接下载的副本：右键点击 →「打开」→ 确认
- 自动更新通过 App 内「检查更新」触发；更新地址已内嵌（gh-proxy 前缀加速国内下载）
- 下载页提供 gh-proxy 前缀直链，下载慢时可替换前缀

## 安装

1. 从 `macos12-v*` Release 下载 `.dmg`（国内可加前缀 `https://v6.gh-proxy.org/` 加速）
2. `shasum -a 256 -c sha256.txt` 校验完整性
3. 拖入「应用程序」；首次启动右键 →「打开」绕过 Gatekeeper

## 更新机制

- App 内嵌 `app-update.yml`，provider 为 generic，URL 指向本 fork 的 `macos12-update` release
- electron-updater 请求 `{feed}/stable-mac.yml`，其中列出最新 ZIP；下载、sha512 校验、解压替换完成更新
- 每次上游发版，构建 workflow 更新 `stable-mac.yml` 与 ZIP；已安装的旧版 App 在 6 小时轮询内收到新版

## 工作原理

`.github/workflows/macos12-release.yml`：

- **触发**：每 6 小时 cron 轮询上游最新 `dsh-v*` tag；也可手动 dispatch 指定 tag
- **runner**：`macos-14`（arm64，GitHub-hosted，public 仓库免费），Rosetta 交叉编译 x64 目标
- **流程**：检出上游 tag → `git apply extra/macos-12-support.patch` → pnpm 安装 → `package:desktop:mac:x64:unsigned`（ad-hoc 签名，产出 DMG + ZIP）→ 发布 Release + 更新渠道 → 更新 `macos12-state` 分支状态

## 补丁维护

上游更新导致 `git apply` 失败时（如再次升级 Electron、改动 animator 脚本），重新生成补丁：

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness && git checkout <最新 dsh-v* tag>
# 重新应用本地改动（electron 43.0.0、animator 跳过、更新渠道覆盖）
git diff > extra/macos-12-support.patch   # 覆盖本仓库 extra/ 下的补丁
```

## 免责声明

- 本项目**与 DeepSeek 无隶属关系**，不是官方构建；不含官方签名与公证
- 上游代码版权归 DeepSeek 所有，遵循其 MIT 许可
- Electron 43 为旧版本，不享受后续安全更新；CUA animator 在 Swift 6 缺失环境下降级不打包