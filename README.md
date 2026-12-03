# WebMon v2.5.0 (`WM`) — Native Web Component & Telemetry HUD Suite

**Interactive DOM Picker, Visual + Code JSON/XML Mapper, 13 Telemetry Card Styles & Desktop/iOS HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

WebMon v2.5.0 (Build 69) brings a unified native engine to macOS, iOS/iPadOS, and Windows 11 (~9.0 MB native binary): browse any live webpage, SPA, REST JSON endpoint, or XML/RSS feed, isolate elements with the Interactive DOM Picker (with auto-expanding trees and CSS/SVG status translation) or Visual + Code JSON/XML Data Mapper (`$.a.b[0]`, `/rss/channel/item[0]/title`, `{{value}}` templates), design 13 Adaptive Telemetry Card Styles including the Custom Bento Layout Builder, iOS Lock Screen Widget Styles & GUI Designer (with custom Header & Footer token strips, instant old-widget editing, 1-tap DOM Picker access, full iOS Dynamic Island safe-area accessibility, and Fit All / Zoom / Surface Contrast live DOM controls), and pin chromeless floating/desktop HUDs with decoupled 1Hz refresh timers, lock-free headless WKWebView SPA refresh, iOS background sync, 10 font families, Solid/Gradient/Wallpaper surfaces, zero-prompt Data Protection Keychain credential vault, loop-safe installer automation, and Low Effort Suite theme sync.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg)
- **Windows 11 Installer (`.exe`)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe)
- **iOS & iPadOS App Store / TestFlight**: [https://apps.apple.com/app/id6831788491](https://apps.apple.com/app/id6831788491)
- **All Releases**: [https://github.com/LowEffortDigital/WebMon/releases](https://github.com/LowEffortDigital/WebMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/webmon.html](https://loweffort.digital/webmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 69)

- **Custom Header Strip Rendering & Faithful Footer Settings Everywhere**: Renders custom Header items across Customize Preview, Studio/Overview cards, Full-Screen Live Display, Desktop HUDs, and iOS Home Screen WidgetKit widgets; rebuilds Header & Footer zones live by `id + selector` (eliminating hidden-item/reorder index drift); adds explicit Static Text value inputs and 1-tap Refresh/DateTime/Env/Link format pickers in the editor; evaluates every `wm-refresh://` & `wm-datetime://` preset live in JS and Rust; and honors `Source URL`, `Item Count`, `Sync & Latency`, `Prefix`/`Suffix`, and `Show/Hide` toggles alongside custom footer items.
- **Always-Live 1Hz Refresh Countdown, Sleep-Safe Scheduler & Loop-Safe macOS Auto-Updater**: Computes `next_refresh_in_secs` strictly from `last_polled`/`last_polled_epoch`, reconciles wall-clock & monotonic timers across iOS sleep/wake, decouples 1Hz UI ticking from headless `WKWebView` fetches (`Syncing…`), and validates candidate DMG bundle versions against the running app before installing or relaunching.
- **Instant Lock-Free Startup, Old-Widget Editing, 1-Tap DOM Picker & iOS Safe-Area Accessibility**: Decoupled remote HTTP and headless `WKWebView` fetches completely from `Mutex<WebMonEngine>`, `< 1s` offline-seeded startup, fast non-blocking editing, 1-tap `🎯` DOM Picker buttons on every card & editor tab, and Dynamic Island safe-area top headers across all modals.
- **Live DOM Display, Zoom Controls, Lock Screen Styles & Zero-Prompt macOS Keychain**: Strips lazy-image placeholder boxes, adds `Fit All`/`Fit Width`/`Manual` zoom (`25%–300%`) and surface contrast controls, restores iOS Lock Screen style customization & non-destructive GUI Canvas Hide/Show, and enforces macOS Data Protection Keychain (`kSecUseDataProtectionKeychain`).

---

## Highlighted Capabilities

- **Native macOS, iOS & Windows Suite**
- **~9.0 MB Native Binary**
- **Interactive Browser & DOM Picker**
- **Visual + Code JSON/XML Mapper**
- **13 Adaptive Telemetry Card Styles**
- **Custom 1–4 Col Bento Layout & GUI Mode**
- **Smart Data Dissolve & SVG Status**
- **Live Countdown Progression**
- **Static Text, Env Vars & Date Tokens**
- **Tabbed Main/Header/Footer & 30-Step Undo**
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
