# WebMon Feature & User Guide (v2.3.0 — Build 43)

## Quick-Start Guide: Creating a Live DOM Widget

Use a **DOM Widget** when you want to pin a live visual section of a webpage (such as a status banner, chart, build matrix, or billing card) or extract a single live DOM element onto your macOS Desktop, iPhone/iPad Home Screen, or iOS Lock Screen.

1. **Open the Browser / Touch DOM Picker**:
   - **macOS**: Open the **Browser & Picker** tab (`globe.desk.fill`) in the left sidebar.
   - **iPhone / iPad**: Open the **Touch Picker** tab at the bottom of the screen.
2. **Load Your Target URL & Authenticate (Optional)**:
   - Enter any URL (or choose the offline-safe sample dashboard `loweffort://dashboard-demo`, `https://www.githubstatus.com`, or `https://api.github.com/rate_limit`) and tap **Go / Load URL**.
   - If the page requires sign-in, stay in **Browse Mode** (`Select Components: OFF` / `Pick Element: OFF`) to sign in normally, or pick a saved profile from **Keychain Auth Vault** to auto-fill credentials or inject Bearer/API headers.
3. **Set DOM Settle Wait Time (`0s–30s`, Default `12s`)**:
   - For Single-Page Apps (SPAs) or dashboards that fetch charts asynchronously after page load, set **DOM Settle Wait** (`⏱ 12s` by default) so WebMon waits for client-side hydration to finish and ignores transient `"Loading..."` skeletons.
4. **Select the DOM Section**:
   - Toggle **Select Components: ON** (macOS) or **Pick Element: ON** (iOS).
   - Hover and click (macOS) or tap (iOS) the webpage section you want to isolate. WebMon highlights the element border and records its CSS selector (e.g., `#pipeline-summary-card`), bounding box, and live text snapshot.
5. **Choose Display Mode & Framing**:
   - **Live DOM Snapshot / Web Component Mode**: Preserves the exact visual rendering of the selected webpage region. Use **Zoom (`50%–250%`)**, **Pan (`X` / `Y` offset)**, or **Fit Element** to frame the section, and toggle **Header / Footer** bars off for **100% Full-Card Edge-to-Edge Bleed**.
   - **Native Telemetry Card Mode**: Automatically dissolves the DOM element's text into a crisp native SwiftUI card (stripping `<div>` tags and splitting `Label : Value`).
6. **Set Refresh Cadence & Pin**:
   - Pick an auto-refresh interval (`5s` to `60m`) and tap **Create & Pin Widget** (or add a **WebMon** widget on your iOS Home Screen / Lock Screen).

---

## Quick-Start Guide: Creating a Multi-Item Card Widget

Use a **Multi-Item Card Widget** when you want to combine multiple DOM elements, REST JSON/XML fields, and custom tokens (up to **100 items per card**) into a single unified HUD with zero scrollbars.

1. **Stage Multiple Items in the Basket**:
   - With **Select Components: ON** in the Browser / Touch Picker, click or tap **2 or more elements** on the webpage (for example: `Codex Usage %`, `Resets in 6d 22h`, `55,603 credits remaining`, and `Updated timestamp`).
   - *JSON / XML Endpoints*: If the URL returns JSON or XML, tap **`{ } JSON / XML Mapper`** and tap **Label** or **Value** on multiple nodes in the interactive tree (`$.resources.core.remaining`, `$.components[0].status`, etc.).
2. **Add or Append Items Later (`Reopen DOM Chooser at URL`)**:
   - Already created a widget and want to add more items? Open **Customize Widget** and tap **Reopen DOM Chooser at URL**. WebMon opens the picker directly at that widget's URL—tap additional DOM elements and tap **Update Widget** to append them in place.
3. **Organize Across `Main DOM`, `Header`, and `Footer` Tabs**:
   - In **Customize Widget**, switch between the three component placement tabs:
     - **`Main DOM` (Default)**: Items displayed inside the main card body (up to 100 items).
     - **`Header` Tab**: Link any captured DOM section or add custom Static Text, Environment Variables (`$USER`, `$HOST`), or Date/Time tokens into the top header bar.
     - **`Footer` Tab**: Link a DOM status line or add a **Last Refresh Time** / custom token into the bottom footer bar.
   - Use the **Eye icon (`Visible` / `Hidden`)** on any item to hide or reveal it in the card without losing its DOM selector configuration, or use **Undo** (`↩`) and **Copy Widget** (`❐`) at any time.
4. **Pick a Multi-Item Card Style or Custom Card Layout Builder**:
   - **Prescribed Multi-Item & Gauge Styles**: Choose **Progress Gauge** (primary progress bar at top + all additional visible items expanded evenly below), **Multi-Row List / Key-Value Table**, **Split Label : Value**, or **Monospace Terminal**. Cards never show a scrollbar and automatically expand items to fill 100% of the card area.
   - **Custom Card Layout Builder (`Custom Layout`)**:
     - Switch to **Custom Card Layout** and pick a quick preset (**Default Stack**, **2×2 Flattened Bento**, **Dense 3-Column Matrix**, or **Minimal Borderless**) or customize every parameter:
     - **Grid & Geometry**: Set **Grid Columns (`1–3`)**, **Corner Radius (`0–24pt`, default `10pt` flattened)**, **Outer Padding (`6–28pt`)**, **Item Spacing (`2–20pt`)**, **Divider Style**, and **Top Control Bar Clearance** (ensuring corner items are never clipped by rounded edges or overlapped by the refresh bar).
     - **Per-Cell Micro-Widgets**: Assign each item its own **Column Span** (`1 col` or `Full Width`), **Cell Alignment**, and **Micro-Widget** (`Auto`, `Text Only`, `Linear Progress Bar`, `Mini Sparkline`, `Circular Gauge`, or `Status Pill`), plus per-item **Font Family (10 fonts)**, **Size**, **Weight**, and **Color**.
5. **Save & Pin Across macOS and iOS**:
   - Tap **Save Changes**. Your multi-item HUD updates immediately on your macOS desktop and syncs via iCloud (`iCloud.com.loweffort.webmon`) to your iPhone, iPad, Home Screen, and Lock Screen widgets.

---

## One-Time WebMon Pro (`$4.99`) & Restore Purchases (iOS / iPadOS)
- **Free Tier**: Includes **1 fully configurable and pinnable HUD widget** (supporting all 12 telemetry card styles, Custom Card Layout Builder, live DOM picker, and JSON/XML mapper).
- **WebMon Pro (`com.loweffort.webmon.pro.unlimited` — `$4.99` One-Time Non-Consumable)**: Unlocks **unlimited HUD widgets** and simultaneous multi-widget pinning across the iOS Home Screen, Lock Screen, and iPad ExtraLarge canvas.
- **Restore Purchases**: Available directly in the **Account & Vault** tab and on the **WebMon Pro** sheet via StoreKit 2 (`AppStore.sync()`).
