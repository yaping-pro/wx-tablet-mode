# wx-tablet-mode

[English](./README.md) | 简体中文

**把一台备用安卓手机伪装成「平板」，和主力手机同时登录同一个微信，互不踢下线。**

* **仓库真实定位**：**单 APK 自包含开源 Xposed 模块**（`com.wx.pad`，GPL-3.0），`v1.0.2+` 已内置第一方 `PadLoginHook` 与 `PadDisguise`，**无需任何闭源第三方 Hook APK**。
* **边界声明**：不分发修改版微信底包，也不绕过微信官方平板端的功能策略限制。

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/yaping-pro/wx-tablet-mode?color=brightgreen)](https://github.com/yaping-pro/wx-tablet-mode/releases/latest)
[![Build APK](https://github.com/yaping-pro/wx-tablet-mode/actions/workflows/build-apk.yml/badge.svg)](https://github.com/yaping-pro/wx-tablet-mode/actions/workflows/build-apk.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/architecture-dark.zh-CN.svg">
  <img alt="wx-tablet-mode 架构图" src="./docs/assets/architecture-light.zh-CN.svg" width="100%">
</picture>

---

## 1. 原理一目了然

微信官方允许 **「手机 + 平板」同时在线**；但两台手机同时登录时，后登录的会把前一台顶下线。

| 角色 | 设备 | 微信视角 | 需要做什么 |
| :--- | :--- | :--- | :--- |
| **主设备** | 主力手机（任意机型） | 手机 | 官方微信正常登录，无需 Root，仅用于扫码授权 |
| **副设备** | 备用安卓手机（**已 Root**） | **平板**（`sw600dp` + 竖屏锁定） | 安装 `com.wx.pad` + 官方未修改微信（已验证版本见[兼容性矩阵](docs/COMPATIBILITY.md)） |

单 APK 内包含两项核心能力：
* **`PadDisguise`**：伪装平板断点（`smallestScreenWidthDp >= 600`）并强制竖屏锁定。
* **`PadLoginHook`**：基于 [LuckyPray/DexKit](https://github.com/LuckyPray/DexKit) 的第一方 GPL-3.0 实现，动态匹配 `inTabletEnv` 与 `checkloginaspad`，启动微信即出现**「平板登录」扫码页**。
* **配套治理脚本**（`scripts/`）：官方底包哈希校验、隔离静默 Tinker 内测补丁、一键解除认证死锁。

---

## 2. 30 秒极速上手

**前置条件**：一台已 Root 的备用安卓手机 + **Vector（API-102，推荐）** 或兼容 Xposed 框架 + 官方未修改微信（实测版本见 [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md)）。

1. **下载并安装**最新 [GitHub Releases](https://github.com/yaping-pro/wx-tablet-mode/releases/latest) APK：
   ```bash
   adb install -r wx-tablet-mode-v*.apk
   ```
2. **启用模块**（在 Vector / LSPosed 管理器中）：
   * 启用 **`com.wx.pad`**（WX Tablet Mode）；
   * 在作用域（Scope）中勾选 **`com.tencent.mm`**（微信）；
   * 彻底强停微信：`adb shell am force-stop com.tencent.mm`（从最近任务划掉**杀不死** `:push` / `:support` 后台进程）。
3. **（推荐）运行环境自检与状态清理**：
   ```bash
   git clone https://github.com/yaping-pro/wx-tablet-mode.git
   cd wx-tablet-mode
   bash scripts/preflight_check.sh
   bash scripts/reset_wechat_auth.sh && bash scripts/quarantine_tinker.sh
   ```
4. **打开微信，用主力手机扫码授权**，此后两台手机同时在线、互不踢下线。

### 从源码构建

```bash
# 需要 JDK 17+
./gradlew assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

---

## 3. Top 3 高频问题

| 现象 | 根因 | 一键处理 |
| :--- | :--- | :--- |
| **直接跳手机号/密码页，没有扫码页** | 模块未启用 / 未勾作用域 / `persist.wx.pad.loginhook=0` | 检查作用域并确认 `getprop persist.wx.pad.loginhook` 不为 `0`；分身空间见 [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md#33-分身空间如-user-999安装模块后仍不生效--扫码页不出现) |
| **扫码提示登录异常 / 二维码反复刷新** | 历史登录中断导致认证态死锁（`auth_ishold=true`） | 运行 `bash scripts/reset_wechat_auth.sh` |
| **提示 “The beta version is only for eligible users”** | 微信静默下载了 Tinker 热修复内测补丁 | 运行 `bash scripts/quarantine_tinker.sh` |

> 双开/分身（User 999）UID 定位、Vector 缓存重建、软开关 `persist.wx.pad.{loginhook,disguise}`、开机自启校验，以及从闭源 `com.roro.tablethook` 迁移 SOP，均已完整收录在 **[`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md)**。

---

## 4. 仓库地图与文档索引

| 路径 | 作用 |
| :--- | :--- |
| `app/src/main/java/com/wx/pad/` | `PadDisguise.kt`、`PadLoginHook.kt`、`XposedInit.kt` |
| `scripts/` | `preflight_check.sh`、`quarantine_tinker.sh`、`reset_wechat_auth.sh`、`rollback_wechat_auth.sh`、`verify_injection.sh`、`verify_post_boot.sh` |
| `docs/` | [5 步扫码 SOP](docs/TABLET_LOGIN_SOP.md) · [兼容性矩阵](docs/COMPATIBILITY.md) · [完整排错手册](docs/TROUBLESHOOTING.md) · [验收判据](docs/TABLET_LOGIN_SUCCESS.md) · [Hook 规范](docs/EXTERNAL_HOOK_SPEC.md) · [共存分析](docs/COEXIST_ANALYSIS.md) |
| [`AGENT.md`](AGENT.md) | AI Agent 自动化部署 Runbook |

---

## 5. 兄弟项目与致谢

| 项目 | 说明 |
| :--- | :--- |
| **`wx-tablet-mode`** *（本仓库）* | 安卓平板模式登录 Hook + 外观伪装（单 APK 自包含） |
| [`wx-pad-exporter`](https://github.com/yaping-pro/wx-pad-exporter) | 平板模式微信实时聊天流只读导出守护进程与 AI 助理桥接 |
| [`wx-linux-exporter`](https://github.com/yaping-pro/wx-linux-exporter) | Linux 原生 / 容器化微信聊天导出管道 |

* **开源致谢**：[Houvven/I-Am-Pad](https://github.com/Houvven/I-Am-Pad)（GPL-3.0，DexKit 靶点设计参考）· [LuckyPray/DexKit](https://github.com/LuckyPray/DexKit)（LGPL-3.0）· [rovo89/XposedBridge](https://github.com/rovo89/XposedBridge)（Apache-2.0）。
* **协议与治理**：[LICENSE (GPL-3.0)](LICENSE) · [NOTICE](NOTICE) · [NO_PROPRIETARY_BINARIES.md](NO_PROPRIETARY_BINARIES.md) · [SECURITY.md](SECURITY.md) · [DISCLAIMER.md](DISCLAIMER.md) · [CONTRIBUTING.md](CONTRIBUTING.md)。
* **交流社区**：[GitHub Discussions](https://github.com/yaping-pro/wx-tablet-mode/discussions) · Telegram：[t.me/WeChatExporter](https://t.me/WeChatExporter)。

> 关键词：`wechat` · `android` · `xposed` · `lsposed` · `magisk` · `tablet-mode` · `pad-mode` · `multi-device` · `dexkit`
