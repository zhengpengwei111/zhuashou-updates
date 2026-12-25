# 抓手（Zhuashou）macOS 个人版更新源

公开只读发布仓库：仅存放签名更新清单、完整 DMG 安装包与约 1 MB 的核心增量包，不含源码。

## 下载安装（给朋友）

1. 打开 [最新版本 Releases](https://github.com/zhengpengwei111/zhuashou-updates/releases/latest)，下载 `抓手-v2.3.5.dmg`。
2. 打开 DMG，把「抓手」拖进「应用程序」。
3. 首次打开请**右键 → 打开**（个人免费版为 ad-hoc 签名，未做 Apple 公证/Developer ID，无需付费账号）。
4. 装好 v2.3.5 后，以后有新版时左下角「设置」上方会出现「更新到 vX.Y.Z」，点一下即可在线升级并自动重启；更新只下载约 1 MB 核心包，失败会自动回滚，不会损坏已装版本。

## 从旧版本升级

- v2.3.4 及更早版本（含此前发布过但核心更新有缺陷的 v2.3.3 / v2.3.4）请**手动安装一次 v2.3.5 DMG** 覆盖旧版。
- 装好 v2.3.5 后，后续版本均可直接在线一键更新。

## 当前版本（v2.3.5）

- 修复核心更新替换 `app.asar` 后未同步 Electron Framework `__asar_integrity` 摘要导致重启崩溃的问题；
- 修复长签名重定向 URL 误报 `REDIRECT_INVALID`；
- 修复 Electron 把临时 `app.asar` 当虚拟目录导致 `CORE_ASAR_MISSING`；
- 更新链路：远程签名清单 → 下载约 1 MB 核心包 → 校验 SHA-256/版本/asar 完整性 → 退出后备份并替换 asar/Info.plist/Framework 摘要 → 重签与严格校验 → 自动重开，失败自动回滚。

## 更新源地址

`https://github.com/zhengpengwei111/zhuashou-updates/releases/latest/download/zhuashou-personal.json`

清单由 Ed25519 签名，客户端内置公钥校验；请勿修改或替换发布文件。

## 边界说明

- 个人免费、私下分发，不走 App Store，永久不做 Developer ID 签名/公证。
- 首次打开需右键「打开」；如仍被拦截，到「系统设置 → 隐私与安全性」点「仍要打开」。
- 断网或 GitHub 不可达时，在线检查会提示中文错误并保留当前版本，不影响已安装应用使用。
