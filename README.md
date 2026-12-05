# Sumi 墨

**A drawing app for manga, webtoons and comics, with 3D backgrounds you describe in plain words.**

Sumi is a Windows desktop app for drawing comics from first sketch to finished episode. It combines a full painting app (brushes, layers, vector panels, speech bubbles, screen tones) with a 3D toolkit: posable characters, a 3D object library, and backgrounds generated from a short description and rendered in a webtoon style.

> This repository hosts the **installers and documentation** only. The source code is not published.

---

## Download

Go to **[Releases](../../releases)** and download `Installer_Sumi.exe` (Windows 10/11, 64-bit).

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Disk space | 1 to 2 GB |
| Internet | Not needed to install or draw (only for the optional AI features) |
| Graphics card | Not required, 3D rendering runs on the CPU |
| Pen tablet | Any tablet with Windows Ink (pressure supported), WinTab as a fallback |

### Install

1. Close Sumi if an older version is open. Your projects are kept.
2. Double-click `Installer_Sumi.exe`, choose your language, then **Install**.
3. Launch **Sumi** from the desktop or the Start menu.

**"Windows protected your PC"?** The installer is not code-signed. Click **More info → Run anyway**.

**Uninstall:** Windows Settings → Apps → Sumi. Your projects are kept.

**Something wrong?** A log file is written to `%LOCALAPPDATA%\Sumi` (`journal_....txt`).

---

## Features

### Drawing
- Pressure-sensitive brushes (pencils, pens, markers, airbrush, watercolour, effects), brush manager with size, opacity, spacing, texture, stabilisation and **anti-aliasing** levels (none / weak / medium / strong). Pen pressure set with a draggable curve. Import `.abr` brushes.
- Layers, folders, clipping, alpha lock, blend modes, masks, 23 adjustment filters. Every layer type from one menu: pixel, vector, fill, gradient, screentone, texture, effect lines (speed lines, focus lines, flashes), correction layers. Layer effects (border, shadow, glow, blur, layer color, screentone…) switched on with one click.
- Selections (rectangle, lasso, magic wand), free transform (Ctrl+T), mesh warp, symmetry, perspective rulers.
- Screen tones (type, density, angle) and conversion of greys to tones.
- Colour wheel and colour sets.
- Canvas rotation, mirror, navigator, dockable and floating palettes, customisable shortcuts.

### Comics and webtoons
- **Vector panels** that stay editable: draw, cut, tilt and resize them at any time. Each panel is a frame folder with its own mask, border and layers.
- Automatic webtoon panel layouts.
- **Speech bubbles and text** that stay editable (vertical text, alignment, spacing), comic fonts, sound effects and system windows.
- Multi-page works (illustration, webtoon, manga, comic, animation), page manager, reading direction.
- Text layers per language (for example French / English / Japanese) switchable in one click.

### 3D
- **Posable 3D characters**: drag hands and feet, rotate joints, keep feet planted, more than 110 ready poses in six families, hand poses, expressions.
- Body templates by **style** (shōnen, seinen, murim, shōjo, manhwa, isekai, chibi…), gender, age and build, with sculpted body shapes (muscles, curves, slim, broad shoulders, hips) and sliders.
- **3D object library** with previews, random variations, and import of your own models (`.glb`, `.gltf`, `.fbx`, `.obj`, `.stl`, `.ply`, `.blend`).
- "Draw over" mode: use a 3D model as a reference under your own lines.

### 3D backgrounds from a description (optional AI)
- Select a panel, describe the place ("a quiet café at noon, seen from the counter"), and Sumi builds the scene and renders it in the panel.
- Webtoon rendering: painted materials, cast shadows, line art, deep blacks, light and colour grading, 14 moods (day, dawn, sunset, night, rain, snow, fire, magic, underground…) and effects (dust, embers, particles, speed lines, impact).
- Styles: colour webtoon, grey manga, lines only, cast shadows, and variants (action, bright, fantasy, manhua, dark, cinema, murim…), plus six rendering families: anime, aesthetic, semi-realistic, realistic, painted and pencil drawing.
- Backgrounds can be split into editable layers (lines, shadows, light, fog…).
- **The AI only builds backgrounds. It never draws characters.** Characters stay yours (or posable 3D models you control).

### Animation
- Frame-by-frame animation with onion skin, 3D pose keyframes, camera moves, GIF and MP4 export.

### Files
- `.sumi` project files (all pages, layers, 3D scenes and backgrounds in one file). Double-click to open.
- Export to **PSD** (layers, groups and masks), **PDF**, PNG, and long webtoon strips.
- Automatic saving (every few minutes) and optional backup folder.

### Languages
English, French, Japanese, Chinese, Spanish and Korean.

---

## Optional AI features

Backgrounds from a description and the drawing assistant need an AI provider. Open the **AI** menu, choose a provider (Anthropic, OpenAI, Google, or an OpenAI-compatible service) and paste **your own API key**. The key is encrypted by Windows on your PC and never leaves it except to talk to the provider you chose.

Everything else in Sumi works offline without any account.

---

## Quick start

| Action | Shortcut |
|---|---|
| Draw panels | **U** |
| Select / move objects (panels, bubbles, text, 3D) | **K** |
| Cut a panel | **C** |
| Speech bubble / Text | **O** / **T** |
| Rectangle / Lasso / Magic wand selection | **S** / **L** / **Y** |
| Free transform | **Ctrl+T** |
| Zoom fit / full width / 100 % | **0** / **W** / **1** |
| Mirror view | **M** |
| Rotate view | **Shift+Space+drag** |
| Hide all palettes | **Tab** |

1. **File → New**: choose Webtoon, Manga, Comic or Illustration and the number of pages.
2. Draw panels with **U** (or Layer → Generate webtoon panels).
3. Select a panel with **K** and describe its background, or add 3D characters from the **3D Models** tab.
4. Draw over it, add bubbles (**O**) and text (**T**).
5. Export from the **File** menu (PSD, PDF, PNG, webtoon strip).

---

## Pen tablets
Enable **Windows Ink** in your tablet driver. The blue bar under the tools shows the pressure Sumi receives.

---

## FAQ

**Is a powerful PC needed?** No. Sumi was made on a modest laptop. A background takes from 20 seconds to 2 minutes to render.

**Are my drawings sent anywhere?** No. Projects stay on your PC. Only the text description of a background is sent to the AI provider you chose, if you use that feature.

**Mac / Linux?** Not available yet.

---

## Credits and licences of bundled components

- **Blender** (GPL v2 or later) is bundled as the 3D rendering engine. Blender source code: <https://download.blender.org/source/>.
- **Node.js** (MIT licence).
- **Microsoft Edge WebView2** runtime.
- 3D models from **Poly Haven**, **Kenney** and **Quaternius** (CC0).
- **MakeHuman** assets (CC0).
- VRoid sample avatars (**AvatarSample** series by pixiv), under VRoid's terms of use.

Sumi itself is proprietary software. All rights reserved. You may install and use the installers published here; reverse engineering, modifying or redistributing Sumi is not permitted.
