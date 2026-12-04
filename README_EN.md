<p align="center">
  <a href="./README.md">简体中文</a> | <b>English</b>
</p>

<p align="center">
  <img src="Introduction/cover.jpg" alt="GongZi Tool CAD Toolkit" width="520">
</p>

<h1 align="center">GongZi-Tool-For-Auto-CAD</h1>

<p align="center">
  <strong>A modern radial-menu productivity toolkit built for AutoCAD 2027</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.9.12-006963?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/AutoCAD-2027%20(R26.0)-blue?style=flat-square" alt="AutoCAD">
  <img src="https://img.shields.io/badge/Runtime-.NET%2010%20Desktop-512BD4?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?style=flat-square" alt="OS">
</p>

> *"Code as ink, drawings as scrolls. May this humble tool help you draft with ease and get home early."*

---

## ✨ Preview

### 1. Radial Command Wheel (`Alt+Q` or `GZ` at cursor)
Supports 1–4 customizable rings, scroll-wheel paging (1–6 pages), drag-and-drop slot arrangement, and dynamic cursor tooltips.

<p align="center">
  <img src="Introduction/wheel.png" alt="Radial Menu" width="460">
</p>

### 2. Visual Block Library
Browse and insert local DWG blocks across drawings with category filtering, multi-view thumbnails (Plan / Elevation / Side / Iso / 3D), drag-and-drop placement, and full dynamic block preservation.

<p align="center">
  <img src="Introduction/library.png" alt="Block Library" width="720">
</p>

### 3. Smart Batch Plotting
Recognizes rectangles, lines, and title blocks automatically. Supports multi-drawing queues, merged PDF export, auto-rotation, native plot preview, and custom margins.

<p align="center">
  <img src="Introduction/batch-print.png" alt="Batch Print" width="720">
</p>

### 4. Settings Center
Manage wheel appearance, hotkeys, virtual preview frame styles, module parameters, and debug logs in one place with instant apply.

<p align="center">
  <img src="Introduction/settings.png" alt="Settings Center" width="720">
</p>

---

## 🛠️ Core Features

| Module | Highlights |
| :--- | :--- |
| **Layers** | Unlock/thaw all layers, layer reassign, zoom extents, flatten Z to 0, deep purge (zero-length/empty text/overlaps), custom linetype creator (`.lin` export) |
| **Dimensions** | Filtered dimension delete, style replacer (dimensions & text), quick dimensioning (cabinet exterior & interior net widths/heights), batch text height/width adjustment |
| **Plotting** | Batch plotting (merged PDF & multi-DWG queue), title-block grid arrangement & auto-numbering, auto title-block framing, lossless OLE image embedding |
| **Drafting** | Even spacing (cabinet & standard modes), door swing lines, detail callout enlargement, specified/reference scaling, quick copy-locate, quick align, hatch merge & re-associate, block reset, one-click offset draw, parametric doors & sliding doors, compensated block mirror |
| **3D Modeling** | Molded cabinet doors (template-based auto-deduction), quick cabinet panel modeling, 3D solid full-edge filleting |
| **Utilities** | **Local Block Library**, **Custom Command Library** (bind native CAD commands to wheel slots), **Auto IME Switcher** (switches to Chinese when editing text/annotations and back to English afterward) |

> 📖 **Full Documentation**: Check [`公子工具使用手册.html`](./公子工具使用手册.html) (Chinese) in this repository for detailed instructions and hotkeys.

---

## 📥 Requirements & Installation

### System Requirements
* **AutoCAD**: AutoCAD 2027 (R26.0, 64-bit)
* **Runtime**: .NET 10 Desktop Runtime
* **OS**: Windows 10 (1903+) / Windows 11

### Installation
1. Download the latest installer from the **[Releases](../../releases)** page.
2. Run the setup wizard, verify the environment check, choose your installation and library folders, and click **Install / Update**.
3. Restart AutoCAD and press **`Alt+Q`** or type **`GZ`** to summon the radial menu.

<p align="center">
  <img src="Introduction/installer.png" alt="Installer" width="560">
</p>

---

## 💬 Feedback

Found a bug or have a feature request? Feel free to open an [Issue](../../issues) (attaching the relevant log from **Settings → General → Debug Logs** helps speed up troubleshooting).
