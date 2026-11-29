# WebMon v2.5.0 (`WM`) — Rust + Tauri v2 Native Suite

**Rust + Tauri v2 Interactive DOM Picker, Visual + Code JSON/XML Mapper, 13 Telemetry Card Styles & Desktop/iOS HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

WebMon v2.5.0 (Build 50) brings the unified Rust + Tauri v2 native engine to macOS and iOS/iPadOS TestFlight (~9.0 MB native binary): browse any live webpage, REST JSON endpoint, or XML/RSS feed, isolate elements with the Interactive DOM Picker (with auto-expanding trees and CSS/SVG status translation) or Visual + Code JSON/XML Data Mapper (`$.a.b[0]`, `/rss/channel/item[0]/title`, `{{value}}` templates), design 13 Adaptive Telemetry Card Styles including the Custom Bento Layout Builder, and pin chromeless floating/desktop HUDs with live countdown progression, 10 font families, Solid/Gradient/Wallpaper surfaces, macOS Keychain (`security`) credential vault, and Low Effort Suite theme sync.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg)
- **Windows 11 Installer (`.exe`)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe)
- **iOS & iPadOS App Store / TestFlight**: [https://apps.apple.com/app/id6831788491](https://apps.apple.com/app/id6831788491)
- **All Releases**: [https://github.com/LowEffortDigital/WebMon/releases](https://github.com/LowEffortDigital/WebMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/webmon.html](https://loweffort.digital/webmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 50)

- **Unified Rust + Tauri v2 Architecture**: Re-engineered with a shared native Rust core (`rustc 1.100`, `tauri v2`, Mach/BSD/POSIX C FFI) targeting both **macOS 14+** and **iOS / iPadOS 16+** from a single high-performance codebase.
- **Ultra-Lightweight Footprint**: Native release binary reduced to ~5–9 MB with sub-millisecond IPC, minimal RSS footprint, and near-zero idle CPU overhead.
- **Desktop HUD & Multi-Monitor Parity**: Borderless Liquid Glass desktop HUD windows with `kCGDesktopIconWindowLevel + 2` wallpaper pinning or `NSFloatingWindowLevel` always-on-top mode, magnetic `16pt` desktop grid snapping (`18pt` screen margin), click-through support, and Dock-free accessory mode (`NSApplicationActivationPolicyAccessory`).
- **Low Effort Suite Style Sync**: Instant cross-app synchronization (`~/Library/Application Support/LowEffortSuite/theme_sync.json`) of 9 Studio Color Themes, custom accent swatches, suite monograms (`PM`, `EM`, `VM`, `WM`), and HUD opacity across **PerfMon**, **EventMon**, **VolMon**, and **WebMon**.

---

## Highlighted Capabilities

- **Rust + Tauri v2 Native Engine**
- **~9.0 MB macOS & iOS Binary**
- **Interactive Browser & DOM Picker**
- **Visual + Code JSON/XML Mapper**
- **13 Adaptive Telemetry Card Styles**
- **Custom 1–4 Col Bento Layout Builder**
- **Smart Data Dissolve & SVG Status**
- **Live Countdown Progression**
- **Static Text, Env Vars & Date Tokens**
- **Tabbed Main/Header/Footer & Undo**
- **Toggleable Chrome & Full-Card Bleed**
- **Live Cadence Auto-Refresh (5s–60m)**
- **Solid, Gradient & Wallpaper Surfaces**
- **Local macOS Keychain Vault**
- **Low Effort Suite Theme Sync**
- **Zero External Telemetry**

---

## Privacy & License

- **100% On-Device Execution**: Zero cloud accounts required, zero third-party analytics SDKs, and zero PII harvesting. See [PRIVACY.md](PRIVACY.md) and [FEATURE_GUIDE.md](FEATURE_GUIDE.md).
- Licensed under the [MIT License](LICENSE) — Copyright © 2026 Low Effort Design Studios / Low Effort Digital.
