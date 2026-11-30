# WebMon Feature & User Guide (v2.5.0 — Build 55)

## Quick-Start Guide: Creating a Live HTML DOM Snapshot or Telemetry Card

Use a **Live HTML DOM Widget** when you want to pin an interactive visual section of any webpage (such as a status banner, billing card, build matrix, or chart) onto your macOS Desktop, iPhone/iPad Home Screen, or iOS Lock Screen.

1. **Open Browser & Picker**:
   - Select **Browser & Picker** in the left sidebar (`⌘2`) or the mobile bottom tab bar.
2. **Load Any Webpage, JSON API, or XML/RSS Feed**:
   - Enter any URL (or select a bookmark preset such as `loweffort://dashboard-demo`, `https://www.githubstatus.com`, `https://www.cloudflarestatus.com`, or `https://api.github.com/rate_limit`) and press **Go**.
   - Switch to **Browse / Sign-In Mode** (`Select Components: OFF`) to interact with forms and links normally, or click **Auto-Fill Login** / **Save Session** using a profile from the **macOS Keychain Auth Vault**.
3. **Configure DOM Settle Wait Time (`0s–30s`, Default `12s`)**:
   - For Single-Page Apps (SPAs) that hydrate asynchronously, keep **DOM Settle Wait** at `12s` so WebMon shields transient `"Loading..."` skeletons.
4. **Pick 1 to 100 Components**:
   - Enable **Select Components: ON**. WebMon auto-expands collapsible `<details>` and accordion trees, translates CSS/SVG status icons into `✓ Operational` / `⚠ Degraded` / `✕ Outage`, and highlights hovered DOM elements.
   - Click elements to stage them in the **Selected Basket (N)**, or open **`{ } JSON / XML Mapper`** to bind structured paths with separate **Set as Label** and **Set as Data** actions.
5. **Choose Presentation Mode & Pin**:
   - **Live HTML DOM Snapshot**: Preserves exact webpage visuals with Zoom (`50%–250%`), Pan (`X`/`Y`), Fit/Fill, Inset Padding, Custom CSS, and 100% Full-Card Edge-to-Edge Bleed.
   - **Telemetry Card (13 Styles + Custom Bento & GUI Mode)**: Renders across 13 adaptive telemetry layouts, a 1–4 column Custom Bento Layout Builder with 10 micro-widgets per cell, or freeform WYSIWYG **GUI Mode**.
