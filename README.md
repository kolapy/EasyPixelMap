# EasyPixelMap

A lightweight, dockable **Adobe After Effects** ScriptUI panel that generates pixel-exact, animated colour test grids / pixel maps for any custom **X × Y** resolution — built for LED walls, multi-screen arrays, projection mapping, and broadcast display testing.
 
**[Try the Live Demo & Download →](https://gregj.ca/products/easypixelmap/)**

![EasyPixelMap running live on an LED video wall](assets/led-wall-live.jpg)

---

## Features

- **Any Custom Resolution (X × Y)** — Works equally well on standard 4K (`3840×2160`), ultrawide LED walls (`6000×2500`), vertical towers (`1000×3000`), or narrow ribbon strips (`1000×250`), including non-multiple edge remainder columns/rows.
- **Pixel-Exact X & Y Axis Rulers** — Clearly marks every `100px` (or custom `Step`) along both X (Top, Middle, Bottom) and Y (Left, Right), with **500px** lines highlighted in bold white and **1000px** lines in bold yellow. Automatic collision avoidance keeps X and Y labels clean at every intersection.
- **30-Second Seamless Animated Loop** — Full-spectrum colour columns animated via `Color Balance (HLS)` through 5 exact 360° hue rotations over 30 seconds (`-1°/frame` at 60 fps, 6s per cycle) so you can verify frame pacing, sync, and colour uniformity with zero seam.
- **Pixel-Aligned Checkerboard Modulation** — Soft-light checkerboard locked to `(0, 0)` at your exact grid step so every cell boundary is immediately distinct.
- **Screen Array Guides** — Drop single-line native After Effects guides (`comp.addGuide`) along every bezel split for multi-TV / display arrays (e.g. `3×2`, `2×2`, `4×2`) without adding any extra layers.
- **Clean AE Project Structure** — Reusable X/Y ruler strip precomps are automatically organized into an `EasyPixelMap Assets` folder, wrapped in a single undo group (`Cmd/Ctrl + Z`), and opened straight in your viewer.

---

## Output Examples

### 4K UHD (`3840 × 2160`) — X & Y 100px Rulers
![EasyPixelMap 3840x2160 output](assets/grid-4k-3840x2160.png)

### Ultrawide LED Wall (`6000 × 2500`)
![EasyPixelMap 6000x2500 ultrawide output](assets/grid-ultrawide-6000x2500.png)

### Seamless 30-Second Motion Loop (`0s – 5s` Contact Sheet)
![EasyPixelMap animated hue loop contact sheet](assets/loop-motion-strip.png)

---

## Installation

1. Download **`EasyPixelMap.jsx`** from this repository.
2. Copy it into your After Effects **`ScriptUI Panels`** folder:
   - **macOS:** `/Applications/Adobe After Effects <version>/Scripts/ScriptUI Panels/`
   - **Windows:** `C:\Program Files\Adobe\Adobe After Effects <version>\Support Files\Scripts\ScriptUI Panels\`
3. Restart After Effects and open **`Window > EasyPixelMap.jsx`**.
   - *(Or run immediately without restarting via `File > Scripts > Run Script File...`.)*

---

## Usage

In the **`COMP`** panel:

| Field | Description | Default |
| --- | --- | --- |
| **Name** | Composition name (leave blank to auto-name from resolution) | *Auto* |
| **X (W)** | Composition width in pixels | `3840` |
| **Y (H)** | Composition height in pixels | `2160` |
| **Step** | Grid & ruler increment in pixels | `100` |
| **FPS** | Composition frame rate | `60` |

Click **Build Pixel Map** to generate the composition and open it in the viewer.

### `SCREEN ARRAY` (Bezel Guides)

Open or select any composition, then enter your TV array count and per-TV pixel dimensions:

| Field | Description | Default |
| --- | --- | --- |
| **TVs X** | Number of screens horizontally | `2` |
| **TVs Y** | Number of screens vertically | `2` |
| **TV W** | Native width of one TV in pixels | `1920` |
| **TV H** | Native height of one TV in pixels | `1080` |
| **Scale** | `Fit (Uniform)` scales the array proportionally to the comp (great when pushing e.g. `2880×2160` to a `3×4` wall of `1920×1080` TVs), `Stretch to Comp` fills both axes, or `1:1 Pixels` places unscaled guides | `Fit (Uniform)` |

Click **Add Guides** to place single-line native After Effects vertical and horizontal guides at each TV boundary (or **Clear Guides** to remove them).

---

## Requirements

- Adobe After Effects (CC 2020 or newer; tested on After Effects 2026)
- Zero third-party plugins required — uses native After Effects shape layers, text layers, `Checkerboard`, and `Color Balance (HLS)`.
