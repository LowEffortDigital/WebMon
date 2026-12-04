# WebMon v2.5.0 (`WM`) — Native Web Component & Telemetry HUD Suite

**Interactive DOM Picker, Visual + Code JSON/XML Mapper, 13 Telemetry Card Styles & Desktop/iOS HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

WebMon v2.5.0 (Build 75) brings a unified native engine to macOS, iOS/iPadOS, and Windows 11 (~9.0 MB native binary): browse any live webpage, SPA, REST JSON endpoint, or XML/RSS feed, isolate elements with the Interactive DOM Picker (with automatic Browse-Mode click recording & replay for modal/drawer SPAs, visible-only + label/context selector disambiguation, unique non-volatile CSS selectors, sticky iOS URL/nav controls, live SPA route tracking, auto-expanding trees, and CSS/SVG status translation) or Visual + Code JSON/XML Data Mapper (`$.a.b[0]`, `/rss/channel/item[0]/title`, `{{value}}` templates), design 13 Adaptive Telemetry Card Styles including the Custom Bento Layout Builder, iOS Lock Screen Widget Styles & GUI Designer (with 90% screen expansion on macOS, an interactive Live Refresh Step & Command Debugger, custom Header & Footer token strips, instant old-widget editing, 1-tap DOM Picker access, sticky iOS Dynamic Island safe-area chrome, and Fit All / Zoom / Surface Contrast live DOM controls), and pin chromeless floating/desktop HUDs with decoupled 1Hz refresh timers, cached fast headless WKWebView SPA refresh honoring full Settle Wait budgets, honest live cycle/stale reporting, iOS background sync, 10 font families, Solid/Gradient/Wallpaper surfaces, zero-prompt Data Protection Keychain credential vault, loop-safe installer automation, and Low Effort Suite theme sync.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon.dmg)
- **Windows 11 Installer (`.exe`)**: [https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe](https://github.com/LowEffortDigital/WebMon/releases/latest/download/WebMon-Setup.exe)
- **iOS & iPadOS App Store / TestFlight**: [https://apps.apple.com/app/id6831788491](https://apps.apple.com/app/id6831788491)
- **All Releases**: [https://github.com/LowEffortDigital/WebMon/releases](https://github.com/LowEffortDigital/WebMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/webmon.html](https://loweffort.digital/webmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 75)

- **Visible-Only Selector Disambiguation, Live Refresh Step Debugger & 90% macOS Designer**: Filters out hidden/inactive SPA tab panels (such as inactive settings tabs mounted ahead of active views in the DOM) across headless `WKWebView` extraction, Auto-Step lookahead, and Live DOM Snapshots; scores multi-match visible elements by component label and preview context; climbs up to 14 DOM levels for unique non-volatile CSS selectors; promotes descriptive/countdown lines when Smart Dissolve encounters a repeated label heading; preserves prior Live DOM Snapshots on stale misses; adds a macOS **90% Screen** Designer toggle and an on-demand **Live Refresh Step & Command Debugger** (`🐛 Debug`, live step trace, and optional visible `WKWebView` inspector); and upgrades the iOS Picker with sticky always-visible URL/nav controls, replay-safe Pick Mode guards, restored Live Preview & item counts on re-edit, and a crisp vector Edit icon.

- **Automatic Pre-Capture Click Recording & Replay (Auto-Steps for Modal/Drawer SPAs)**: Clicks performed in **Browse / Sign-In Mode** (such as opening a Settings Gear icon → clicking a "Models" menu item) are recorded automatically using resilient 6-tier locators (`data-testid`, `aria-label`, structural selector, exact visible text, and SVG icon path fingerprint) and replayed automatically on every headless background refresh AND whenever you reopen the widget in the DOM Picker — with an inline `⚡ Auto-Steps` strip (`▶ Test`, step removal, and `Clear`) in both Picker and Customize.

- **Faster, More Reliable SPA Headless Refresh & Honest Stale/Cycle Reporting**: Switches headless `WKWebView` refreshes to `NSURLRequestUseProtocolCachePolicy` (avoiding redundant megabyte JS redownloads every cycle), honors full `dom_settle_delay_seconds` up to 15–18s instead of cutting off early at 7.5s, starts DOM polling even if streaming/WebSocket connections delay `didFinishNavigation:`, tracks live SPA client-side route transitions (`history.pushState`/`replaceState`/`hashchange`) on pick, only increments live `cycles` on actual successful matches, displays explicit `STALE` / `⚠ Stale` badges whenever a poll misses selectors, and pins the iOS safe-area topbar sticky above scrolling content so edit banners never slide behind the Dynamic Island.
- **Custom Header Strip Rendering & Faithful Footer Settings Everywhere**: Renders custom Header items across Customize Preview, Studio/Overview cards, Live Display, Desktop HUDs, and iOS Home Screen WidgetKit widgets; rebuilds Header & Footer zones live by `id + selector` with explicit Static Text inputs and 1-tap Refresh/DateTime/Env/Link format pickers; and honors `Source URL`, `Item Count`, `Sync & Latency`, `Prefix`/`Suffix`, and `Show/Hide` toggles alongside custom footer items.
- **Always-Live 1Hz Refresh Countdown, Sleep-Safe Scheduler & Loop-Safe macOS Auto-Updater**: Computes `next_refresh_in_secs` strictly from `last_polled`/`last_polled_epoch`, reconciles wall-clock & monotonic timers across iOS sleep/wake, decouples 1Hz UI ticking from headless `WKWebView` fetches (`Syncing…`), and validates candidate DMG bundle versions against the running app before installing or relaunching.
- **Lock-Free Startup, Live DOM Zoom/Contrast, Lock Screen Styles & Zero-Prompt macOS Keychain**: Sub-second launch, instant non-blocking old-widget editing, 1-tap `🎯` DOM Picker buttons, `Fit All`/`Fit Width`/`Manual` zoom (`25%–300%`) and surface contrast controls, non-destructive GUI Canvas layer hiding, and macOS Data Protection Keychain (`kSecUseDataProtectionKeychain`).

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
