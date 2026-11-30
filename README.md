<div align="center">

<img src="assets/bow-crop.png" alt="Parthenon Crest" width="110" />

# PARTHENON

**Pure Rust Desktop Web Browser · Liquid Glass HUD · `< 51 MB` Enforced RAM Budget (`~5 MB` at Rest)**

![Language: Rust](https://img.shields.io/badge/Rust-2021_Edition-CE422B?style=flat-square&logo=rust&logoColor=white)
![Platform: Windows](https://img.shields.io/badge/Platform-Windows_WebView2-0078D6?style=flat-square&logo=windows&logoColor=white)
![Host Footprint: ~5 MB Idle](https://img.shields.io/badge/Host_RSS-~5_MB_at_Rest-00FF9D?style=flat-square)
![Hard Ceiling: 51 MB](https://img.shields.io/badge/Hard_Budget-51_MB_Max-EFAEC4?style=flat-square)

[![Download Windows Setup](https://img.shields.io/badge/Download-ParthenonSetup.exe_(10.3_MiB)-00FF9D?style=for-the-badge&logo=windows&logoColor=black)](https://github.com/TonySuprm/Parthenon-shell/releases/latest/download/ParthenonSetup.exe)

*Built for users who want Chromium-grade web rendering without Electron or Chrome eating 600+ MB of idle RAM.*

</div>

---

## Download (`Windows 10 / 11`)

- **[Download Parthenon Setup (`ParthenonSetup.exe`, `10.34 MiB`)](https://github.com/TonySuprm/Parthenon-shell/releases/latest/download/ParthenonSetup.exe)** — Direct standalone native installer download (requires Windows 10/11 with Microsoft Edge WebView2 Runtime).

---

## What Is Parthenon?

**Parthenon** (`v2.0.0`) is a native Windows desktop web browser written in **pure Rust** using `tao` for OS windowing, Direct Win32 (`windows-sys`) APIs for zero-overhead system integration, `wry` (Edge WebView2) for hardware-accelerated page rendering, and a custom HTML/CSS **Liquid Glass** browser HUD rooted in the **Pink Satin (`#EFB2C7` / `#EFAEC4`)** palette.

Instead of bundling an entire multi-process Chromium fork inside the browser binary, Parthenon compiles to a **`4.85 MiB` (`5,085,696`-byte) release executable**, monitors its own Windows process working set (`GetProcessMemoryInfo` `WorkingSetSize`) against a hard **`51 MB` (`53,477,376`-byte)** ceiling, and rests at **`~4.89–5.18 MB` RAM** (`~9.6%–10.2%` of budget) while open at idle.

---

## Feature & Behavior Showcases

### 1. ~5 MB RAM at Rest & Memory Enforcement

![Parthenon ~5 MB RAM at Rest Showcase](docs/videos/parthenon-5mb-ram.gif)

**What this demonstrates:**
- **Live Bottom Status Bar Telemetry:** Real OS `WorkingSetSize` reporting (`RSS MEMORY: 4.89 MB / 51.00 MB (9.6%)` up to `5.18 MB` idle) rendered directly in Parthenon's HUD (`[BUDGET ENFORCED: <51MB RAM]`).
- **Lean Rust Binary Architecture (`~5 MB` Idle Host):** Direct `tao` + `wry` + `windows-sys` integration with **zero Node/Electron runtime**, **zero bundled Chromium fork inside the `.exe`**, and a **`0 B` idle** pure-Win32 `WS_POPUP` context menu (`~12 KB` only while open).
- **Proactive Tab Hibernation:** Soft auto-hibernation triggers at **`75%` (`~38.25 MB`)**, serializing inactive tabs to compact `TabStateSnapshot` structs across three idle pressure tiers (**Normal `600s`**, **Moderate `120s`**, **Critical `30s`**) while keeping every tab blade clickable.

---

### 2. Everyday Browser Usage (Search, Adaptive Tabs & Win32 Menus)

![Parthenon Everyday Browser Usage Showcase](docs/videos/parthenon-browser-usage.gif)

**What this demonstrates:**
- **Omnibox Searches Unlock Google AI Overview:** Searching directly from the address bar injects desktop Chrome query context (`oq`, `sourceid=chrome`, `ie=UTF-8`), returning full Google SERPs with **AI Overview** intact just like searching directly on `google.com`.
- **Chrome/Edge Adaptive Tab Squeezing:** As dozens of tabs open, the tab strip progressively compacts through normal (`155px–170px`), `.tabs-compact`, `.tabs-ultra`, and `.tabs-micro` (down to **`34px` minimum blade width**) while keeping the `+` New Tab trigger pinned and reachable.
- **Non-Clipping Floating Context Menu:** Right-clicking dispatches coordinates to a native **Win32 `WS_POPUP` popup menu** clamped cleanly via `MonitorFromPoint`, extending freely outside window borders like Microsoft Edge with ClearType text and **no fake/uninstalled extension clutter**.

---

### 3. Features, Contrast-Audited Themes & IDM-Style Downloader

![Parthenon Features, Themes & IDM Downloader Showcase](docs/videos/parthenon-features-and-themes.gif)

**What this demonstrates:**
- **Unified Full-App Theme Engine:** **`14` curated themes + Custom Hex builder** update CSS tokens simultaneously across the Top HUD, New Tab art frame, Bottom Telemetry Bar, Sidebar drawers, Downloads Center, and Settings dialogs — with guaranteed contrast readability across light pastel and deep dark palettes.
- **IDM-Style Resumable Downloader (`parthenon://downloads`):** Uses a bounded **`16 KB` (`16 * 1024`-byte) streaming chunk buffer** so large downloads never spike host memory above `51 MB`. Supports HTTP **`Range: bytes=<offset>-` (`206 Partial Content`)** exact-byte pause/resume, up to **`5` automatic backoff retries** (`1s → 2s → 4s → 8s → 12s`) picking up right where the transfer stopped, and persistent queue history.
- **Session Restore & Persistent Browser State:** Settings, theme colors, favorites, browsing history, typed URLs, grouped tab sessions, and open tabs persist across restarts in `%LOCALAPPDATA%\Parthenon\browser_state.json`, restoring exact URLs cleanly alongside a non-repeating first-tab restore prompt.

---

## Core Capabilities

| Capability | Highlights |
| --- | --- |
| **Memory Governor** | Enforces `< 51 MB` RAM ceiling via Windows `GetProcessMemoryInfo` + `75%` auto-hibernation snapshots |
| **Resumable Downloader** | `16 KB` streamed chunks, HTTP `Range` `206` pause/resume, `5×` backoff retry, up to `2` concurrent transfers |
| **Omnibox & Search** | URL parser + `Google`, `DuckDuckGo`, `Bing`, `Ecosia`, and `Kagi` integration with Google AI Overview query parity |
| **Liquid Glass HUD** | Non-card, non-pill tab strip (`#00FF9D` active conduit), Silk Satin New Tab page, Chrome-style `⋮` menu, side drawers |
| **Win32 Context Menu** | Pure OS `WS_POPUP` floating menu with `MonitorFromPoint` clamping & ClearType GDI text (`0 B` idle) |
| **Extensions & CRX Hub** | Built-in `parthenon://extensions` page to download `.crx` packages by Chrome Web Store URL or 32-char ID |
| **Privacy Shield** | Regex & domain request interceptor covering tracker networks and YouTube ad endpoints |
| **Split View & Reader** | Clampable dual-pane side-by-side browsing (`0.2`–`0.8` ratio) + distraction-free article text extractor |
| **Vault & AI Assistant** | Lightweight local credential store + deterministic page summary & omnibox query expansion |

---

## Internal Routes, Storage & Shortcuts

- **Internal Routes:** `parthenon://newtab` · `parthenon://downloads` · `parthenon://extensions`
- **Local App Data (`%LOCALAPPDATA%\Parthenon\`):** `browser_state.json`, `downloads.json`, `WebView2Data\` (completed downloads save to `%USERPROFILE%\Downloads`)
- **Keyboard Shortcuts:** `Ctrl+T` · `Ctrl+N` · `Ctrl+Shift+N` · `Ctrl+W` · `Ctrl+R` · `Ctrl+B` · `Ctrl+H` · `Ctrl+Shift+O` · `Ctrl+J` · `Ctrl+P` · `Ctrl+F` · `Alt+F` · `Alt+F4`
