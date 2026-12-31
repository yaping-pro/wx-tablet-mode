# wx-tablet-mode

English | [简体中文](./README.zh-CN.md)

**Two Android phones, one WeChat account, neither gets kicked out.**

* **What it is**: A **self-contained, open-source single APK** (`com.wx.pad`, GPL-3.0) that disguises a **rooted** secondary Android phone as a tablet so WeChat sees the allowed **`Phone + Tablet`** pair — zero closed-source third-party hooks required (`v1.0.2+`).
* **What it is NOT**: It does not redistribute modified WeChat APKs and does not bypass official tablet feature limits.

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/yaping-pro/wx-tablet-mode?color=brightgreen)](https://github.com/yaping-pro/wx-tablet-mode/releases/latest)
[![Build APK](https://github.com/yaping-pro/wx-tablet-mode/actions/workflows/build-apk.yml/badge.svg)](https://github.com/yaping-pro/wx-tablet-mode/actions/workflows/build-apk.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/architecture-dark.svg">
  <img alt="wx-tablet-mode architecture diagram" src="./docs/assets/architecture-light.svg" width="100%">
</picture>

---

## 1. How It Works (At a Glance)

WeChat officially allows **Phone + Tablet** online together, while two phones kick each other out.

| Role | Device | WeChat View | What You Need |
| :--- | :--- | :--- | :--- |
| **Primary** | Main phone (any model) | Phone | Official WeChat, no Root — scans QR to authorize |
| **Secondary** | Spare Android phone (**Rooted**) | **Tablet** (`sw600dp` + portrait lock) | `com.wx.pad` APK + unmodified official WeChat (see [compatibility matrix](docs/COMPATIBILITY.md)) |

Inside `com.wx.pad`:
* **`PadDisguise`**: Spoofs tablet layout breakpoint (`smallestScreenWidthDp >= 600`) and locks portrait orientation.
* **`PadLoginHook`**: First-party GPL-3.0 hook (powered by [LuckyPray/DexKit](https://github.com/LuckyPray/DexKit)) that intercepts `inTabletEnv` and `checkloginaspad` so WeChat shows the **QR tablet login page** directly.
* **Optional governance scripts** (`scripts/`): APK hash preflight, silent Tinker beta quarantine, and auth-deadlock reset.

---

## 2. 30-Second Quickstart

**Prerequisites**: A rooted secondary Android phone with **Vector (API-102, recommended)** or a compatible Xposed framework, plus an unmodified official WeChat APK (check verified versions in [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md)).

1. **Download & install** the latest release APK from [GitHub Releases](https://github.com/yaping-pro/wx-tablet-mode/releases/latest):
   ```bash
   adb install -r wx-tablet-mode-v*.apk
   ```
2. **Enable the module** in Vector / LSPosed Manager:
   * Toggle on **`com.wx.pad`** (WX Tablet Mode).
   * Check **`com.tencent.mm`** (WeChat) in its **Scope**.
   * Force-stop WeChat (`adb shell am force-stop com.tencent.mm` — swiping from Recents does **not** kill `:push` / `:support`).
3. **(Recommended) Run preflight & clean auth state**:
   ```bash
   git clone https://github.com/yaping-pro/wx-tablet-mode.git
   cd wx-tablet-mode
   bash scripts/preflight_check.sh
   bash scripts/reset_wechat_auth.sh && bash scripts/quarantine_tinker.sh
   ```
4. **Launch WeChat & scan QR** from your primary phone. Both phones stay online together.

### Build from Source

```bash
# Requires JDK 17+
./gradlew assembleRelease
# Output: app/build/outputs/apk/release/app-release.apk
```

---

## 3. Top 3 FAQs

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| **WeChat opens phone/password login instead of QR** | Module not active or scope missing (or `persist.wx.pad.loginhook=0`) | Verify `com.wx.pad` is enabled with `com.tencent.mm` scoped; for dual-app/clone spaces see [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md#33-分身空间如-user-999安装模块后仍不生效--扫码页不出现) |
| **QR fails to refresh / "login error"** | Stale auth deadlock (`auth_ishold=true`) | Run `bash scripts/reset_wechat_auth.sh` |
| **"The beta version is only for eligible users"** | Silent Tinker hotfix bumped clientversion to beta | Run `bash scripts/quarantine_tinker.sh` |

> Dual-app / User 999 UID lookup, Vector cache refresh, runtime soft toggles (`persist.wx.pad.{loginhook,disguise}`), reboot checks, and legacy migration from `com.roro.tablethook` are documented in **[`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md)**.

---

## 4. Repository Map & Docs

| Path | Purpose |
| :--- | :--- |
| `app/src/main/java/com/wx/pad/` | `PadDisguise.kt`, `PadLoginHook.kt`, `XposedInit.kt` |
| `scripts/` | `preflight_check.sh`, `quarantine_tinker.sh`, `reset_wechat_auth.sh`, `rollback_wechat_auth.sh`, `verify_injection.sh`, `verify_post_boot.sh` |
| `docs/` | [5-Step SOP](docs/TABLET_LOGIN_SOP.md) · [Compatibility](docs/COMPATIBILITY.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Success Criteria](docs/TABLET_LOGIN_SUCCESS.md) · [Hook Spec](docs/EXTERNAL_HOOK_SPEC.md) · [Coexistence](docs/COEXIST_ANALYSIS.md) |
| [`AGENT.md`](AGENT.md) | Autonomous deployment runbook for AI agents |

---

## 5. Sibling Projects & Credits

| Project | Description |
| :--- | :--- |
| **`wx-tablet-mode`** *(this repo)* | Android tablet-mode login hook & appearance disguise (single self-contained APK) |
| [`wx-pad-exporter`](https://github.com/yaping-pro/wx-pad-exporter) | Read-only realtime chat exporter & webhook bridge for tablet-mode WeChat |
| [`wx-linux-exporter`](https://github.com/yaping-pro/wx-linux-exporter) | Linux-native / containerized WeChat chat exporter pipeline |

* **Credits**: [Houvven/I-Am-Pad](https://github.com/Houvven/I-Am-Pad) (GPL-3.0, DexKit matcher reference) · [LuckyPray/DexKit](https://github.com/LuckyPray/DexKit) (LGPL-3.0) · [rovo89/XposedBridge](https://github.com/rovo89/XposedBridge) (Apache-2.0).
* **Governance**: [LICENSE (GPL-3.0)](LICENSE) · [NOTICE](NOTICE) · [NO_PROPRIETARY_BINARIES.md](NO_PROPRIETARY_BINARIES.md) · [SECURITY.md](SECURITY.md) · [DISCLAIMER.md](DISCLAIMER.md) · [CONTRIBUTING.md](CONTRIBUTING.md).
* **Community**: [GitHub Discussions](https://github.com/yaping-pro/wx-tablet-mode/discussions) · Telegram: [t.me/WeChatExporter](https://t.me/WeChatExporter).

> Keywords: `wechat` · `android` · `xposed` · `lsposed` · `magisk` · `tablet-mode` · `pad-mode` · `multi-device` · `dexkit`
