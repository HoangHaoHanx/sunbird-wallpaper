# Sunbird Wallpaper & Neon Glass Theme Studio

A **background wallpaper plugin (`.js` v3.3)**, **Neon Frosted Glass themes (`.theme.css` v6.0)**, and an **interactive Web Studio** for generating custom wallpapers and matching themes for **Sunbird** (Discord Android / Phoenix mod).

**Author:** [HoangHaoHanx](https://github.com/HoangHaoHanx)

> **Live Web Studio (GitHub Pages):**  
> **[https://hoanghaohanx.github.io/sunbird-wallpaper/](https://hoanghaohanx.github.io/sunbird-wallpaper/)**  
> *Pick any image from your device → auto-extract matching Neon Glass colors → preview live → export `.js` plugin & `.theme.css` in one click.*

---

## Features (Plugin v3.3 + Neon Glass v6.0)

- **Set Any Photo Without Links (Universal Across All Sunbird Builds):** Send any image from your phone gallery to a private channel/DM (or find any photo message in Discord), **long-press the message**, and tap **"Dat lam hinh nen Sunbird"** (`phoenix.ui.addMessageAction`). Requires only `@permissions hooks http`, so it works seamlessly on **all Sunbird Stable and Prerelease builds** — and automatically caches the image offline as Base64 on builds exposing `FetchResponse.bytes()`.
- **Built-in Custom Color Pickers:** Fine-tune your own **Accent** and **Glass Tint** colors right inside plugin settings to match any wallpaper you choose.
- **Real Background Wallpapers on Sunbird Mobile:** Goes beyond Sunbird's color-only `.theme.css` loader by mounting a non-blocking full-screen image layer via `phoenix.ui.mount("root", ...)`.
- **Reliable Cold-Boot Persistence:** Synchronously activates Sunbird's `ACTIVE` patch pipeline (`onNode` + `remapColors`) before Discord's first frame, paired with a lightweight watchdog that automatically remounts if Discord replaces the root node.
- **Zero Channel-List Bleed Behind Chat:** Detects the full-screen chat page container (including the top channel header down to the composer bar) and mounts an isolated wallpaper + soft dark glass veil beneath it, keeping chat translucent while completely blocking underlying channel list text.
- **Translucent Glass Across Profile, Settings, Sunbird & Bottom Floating Bar:** Clears heavy Nitro Profile overlays, overrides Android `--blur-fallback` tokens, and uses `phoenix.ui.remapColors` so Discord Settings, Sunbird pages, and the floating `Quests | Shop | Nitro | Settings` bar adopt crisp frosted glass surfaces.
- **Full Dark & Light Mode Support:** Maps 219 of 469 Sunbird mobile semantic color slots for both modes with accessible contrast.

---

## Installation

### Option 1: One-Tap Repository Install (Recommended — Auto-Updates)
1. Open Discord → **Settings → Sunbird → Install plugin**.
2. Under **From a repository**, enter:
   ```text
   HoangHaoHanx/sunbird-wallpaper
   ```
3. Install either:
   - **`anime-wallpaper`** — Full offline edition with 3 embedded wallpapers (Furina, Rimuru, Aqua Violet) + long-press any Discord image & custom URL support.
   - **`anime-wallpaper-lite`** — Lightweight online edition (~261 KB) that loads presets directly from GitHub + long-press any Discord image & custom URL support.

### Option 2: Direct URL (`From a URL`)
Go to **Sunbird → Install plugin → From a URL** and paste either link:

- **Full Offline Edition:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/plugins/anime-wallpaper.js
  ```
- **Lite Online Edition (~261 KB):**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/plugins/anime-wallpaper-lite.js
  ```

### Option 3: Standalone Color Palettes (`.theme.css`)
Go to **Sunbird → Themes → Import from a link** and paste any of the following:

- **1. Furina Neon Glass:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/themes/1-Furina.theme.css
  ```
- **2. Rimuru Neon Glass:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/themes/2-Rimuru.theme.css
  ```
- **3. Aqua Violet Neon Glass:**
  ```text
  https://raw.githubusercontent.com/HoangHaoHanx/sunbird-wallpaper/main/themes/3-Aqua-Violet.theme.css
  ```

---

## Create Your Own Custom Wallpaper & Theme

Visit **[https://hoanghaohanx.github.io/sunbird-wallpaper/](https://hoanghaohanx.github.io/sunbird-wallpaper/)**:

1. Choose an image from your phone or PC (automatically resized client-side to `840px` portrait width for smooth 60/120fps performance — nothing is uploaded to any server), or paste a direct `https://` image URL.
2. Fine-tune the auto-extracted **Accent** color, **Glass Tint**, glass style, and wallpaper brightness with live Profile and Chat previews.
3. Export your custom **`.js` plugin** (offline-ready) or standalone **`.theme.css`**, then import it under **Sunbird → Install plugin → Choose a .js or .wasm file**.

---

## Repository Structure

```text
sunbird-wallpaper/
├── index.html                        # Web Studio for custom Sunbird wallpapers & themes (GitHub Pages)
├── external.json                     # Sunbird-compatible plugin repository catalog with SHA-256 hashes
├── plugins/
│   ├── anime-wallpaper.js            # Plugin v3.3 full offline bundle (3 embedded wallpapers)
│   └── anime-wallpaper-lite.js       # Plugin v3.3 lightweight online edition
├── themes/
│   ├── 1-Furina.theme.css            # Neon Glass v6.0 palette — Furina
│   ├── 2-Rimuru.theme.css            # Neon Glass v6.0 palette — Rimuru
│   └── 3-Aqua-Violet.theme.css       # Neon Glass v6.0 palette — Aqua Violet
└── assets/wallpapers/                # Optimized portrait wallpapers
```

---

## Author

Created by **[HoangHaoHanx](https://github.com/HoangHaoHanx)**.

## License

Released under the [MIT License](LICENSE).
