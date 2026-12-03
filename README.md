# WebMon v2.5.0 (`WM`) — Native Web Component & Telemetry HUD Suite

**Interactive DOM Picker, Visual + Code JSON/XML Mapper, 13 Telemetry Card Styles & Desktop/iOS HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

WebMon v2.5.0 (Build 66) brings a unified native engine to macOS, iOS/iPadOS, and Windows 11 (~9.0 MB native binary): browse any live webpage, SPA, REST JSON endpoint, or XML/RSS feed, isolate elements with the Interactive DOM Picker (with auto-expanding trees and CSS/SVG status translation) or Visual + Code JSON/XML Data Mapper (`$.a.b[0]`, `/rss/channel/item[0]/title`, `{{value}}` templates), design 13 Adaptive Telemetry Card Styles including the Custom Bento Layout Builder, iOS Lock Screen Widget Styles & GUI Designer (with non-destructive canvas hide/show and Fit All / Zoom / Surface Contrast live DOM controls), and pin chromeless floating/desktop HUDs with headless WKWebView SPA refresh, iOS background sync, 10 font families, Solid/Gradient/Wallpaper surfaces, zero-prompt Data Protection Keychain credential vault, and Low Effort Suite theme sync.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg)
- **Windows 11 Installer (`.exe`)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe)
- **iOS & iPadOS App Store / TestFlight**: [https://apps.apple.com/app/id6831788491](https://apps.apple.com/app/id6831788491)
- **All Releases**: [https://github.com/LowEffortDigital/WebMon/releases](https://github.com/LowEffortDigital/WebMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/webmon.html](https://loweffort.digital/webmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 66)

- **Headless JS/SPA Refresh & iOS Background Sync**: Automatic headless `WKWebView` escalation for JavaScript-rendered SPAs, shared-Keychain WidgetKit authentication, honest staleness timestamps, and iOS `BGAppRefreshTask` scheduling so Home & Lock Screen widgets stay current.
- **Live DOM Display & Zoom Controls**: Strips lazy-image placeholder boxes, upgrades deferred images, adds `Fit All`, `Fit Width`, `Manual` zoom (`25%–300%`), and surface contrast controls (`Auto`, `Dark`, `Light`, `Transparent`) in both the Widget Editor and Desktop HUDs.
- **iOS Lock Screen Styles & GUI Canvas Layer Visibility**: Restored Lock Screen style configuration on iOS alongside per-object Hide/Show on the GUI Canvas (preserving underlying data items for custom gauges/charts).
- **macOS Browser/Picker & Zero-Prompt Data Protection Keychain**: Fixed native `WKWebView` clipping over the URL bar, made Selected Basket fully scrollable with a sticky Create & Pin action, and migrated macOS Keychain storage strictly to the Data Protection Keychain (`kSecUseDataProtectionKeychain`) eliminating legacy Login Keychain startup dialogs.
- **Unified Cross-Platform Native Engine & Desktop HUD Parity**: Borderless Liquid Glass desktop HUD windows (`kCGDesktopIconWindowLevel + 2` or floating), magnetic `16pt` grid snapping, Dock-free accessory mode, and cross-app Low Effort Suite theme & icon sync.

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
