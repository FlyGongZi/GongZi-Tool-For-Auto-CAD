<div align="center">

# GZ-TOOL (GongZi-Tool) for AutoCAD

**An all-in-one radial productivity plugin for AutoCAD 2027 — crafted for interior design, construction drafting, and custom cabinetry workflows.**

[![Version](https://img.shields.io/badge/Version-0.11.0-295882?style=flat-square)](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/releases/latest)
[![AutoCAD](https://img.shields.io/badge/AutoCAD-2027%20(R26.0%20x64)-0696D7?style=flat-square)](#requirements--installation)
[![.NET](https://img.shields.io/badge/.NET-10.0%20Desktop%20Runtime-512BD4?style=flat-square)](#requirements--installation)
[![Platform](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?style=flat-square)](#requirements--installation)

[简体中文](README.md) ｜ **English**

[⬇️ Download Latest Release](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/releases/latest) · [📖 User Manual (CN Markdown)](使用手册.md) · [🌐 User Manual (CN HTML)](公子工具使用手册.html)

> *Code as ink, drawings as scrolls — built to save clicks, ease your workflow, and get you home earlier.*

</div>

---

<p align="center">
  <img src="Introduction/12.jpg" alt="GZ-TOOL for AutoCAD" width="520" />
</p>

---

## ✨ Key Highlights

* **Cursor-Following Radial Menu**: Summon instantly at the cursor via `Alt+Q` or `GZ`. Supports **1–4 rings** (8 / 12 / 16 / 24 slots) and **1–6 scrollable pages** with drag-and-drop customization for built-in tools and native AutoCAD commands, plus a dedicated **Color & Material** radial sub-disc.
* **Smart Drafting & 3D Cabinetry**: Features **Auto Attach** (2D edge & 3D face magnetic placement) and **Auto Straighten** (2D/3D axis or reference-edge alignment), alongside specialized tools for **Cabinet Modeling**, **Profiled Door Panels**, **3D Solid Fillet**, **Door Swing Lines**, **Interval Distribute**, and parametric **LED Strips / Hinged Doors / Sliding Doors**.
* **Batch Plotting & Block Library**: **Batch Print** auto-detects drawing frames and outputs single or merged bookmarked PDFs; **Frame Arrange** & **Auto Frame** streamline sheet layouts; **GongZi Library** manages local DWG blocks with multi-view thumbnails (Plan / Elevation / Side / Iso / 3D), 9-point anchors, drag-to-insert, and dynamic block preservation.
* **Everyday CAD Pain-Point Solvers**: **Font Conversion** repairs missing SHX/TrueType fonts, missing CJK glyphs, and PDF2CAD private-use garbled characters in one click; **Auto IME Switching** toggles Chinese/English automatically during text and attribute editing; **Init Settings** applies standard linetypes, styles, layers, and OP variables directly to `acadiso.dwt`.

---

## 🧰 Feature Matrix

| Category | Included Tools |
| :--- | :--- |
| **Layer & Library** | Open All Layers · Layer Reassign · Zoom Extents · Flatten Z to 0 · Deep Cleanup · Linetype Maker · Color & Material · Block Library Manager |
| **Annotation** | Smart Delete Dimensions · Replace Dim / Text Styles · Quick Dimension · Text Height / Width · Polyline Global Width (with Line Conversion) |
| **Printing & Frames** | Batch Print (PDF Merge & Bookmarks) · Frame Arrange & Sheet Numbering · Auto Frame Template · Embed Image (OLE) |
| **Drafting Helpers** | Interval Distribute · Door Swing Lines · Detail View Enlarge · Precision Scale · Quick Locate & Array · Quick Align · Super Hatch (Merge / Reassociate) · Block Reset · Block Mirror · Auto Attach · Auto Straighten |
| **Parametric Drawing** | Draw LED Strip · Draw Hinged Door · Draw Sliding Door *(Planned: Clothes Rod · Shower Enclosure)* |
| **3D Modeling** | 3D Solid Fillet · Profiled Door Panel · Draw Cabinet |
| **System & Utilities** | Custom Command Library · Auto IME Switcher · Font Conversion · CAD Init Profile · Categorized Debug Logs · Auto Update Checker · Settings Center |

---

## 🖼️ Feature Deep Dive

<table>
  <tr>
    <td align="center" colspan="2">
      <img src="Introduction/1.jpg" alt="GZ-TOOL v0.11.0 Overview" width="65%" /><br/>
      <sub><b>Overview</b> · Dual radial menus, core workspaces, and full module matrix</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/2.jpg" alt="Feature Highlights 01-05" width="100%" /><br/>
      <sub><b>01–05</b> · Auto Attach & Straighten / Smart Dimensioning / Batch Print / 3D Cabinetry / Library & Font Repair</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/3.jpg" alt="Function Deep Dive 06-10" width="100%" /><br/>
      <sub><b>06–10</b> · Detail Enlarge & Block Reset / Distribute & Scale / Swing Lines & Doors / Frame Arrange / Init & Auto IME</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/4.jpg" alt="Advanced Capabilities 11-15" width="100%" /><br/>
      <sub><b>11–15</b> · Color & Material Disc / Quick Align & Hatch / Solid Fillet / Image OLE & Auto Frame / Logs & Auto-Update</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/5.jpg" alt="Function Deep Dive 16-20" width="100%" /><br/>
      <sub><b>16–20</b> · Custom Linetype Maker / Polyline Width / Doors & Sliding Doors / Quick Locate Array / One-Click Setup</sub>
    </td>
  </tr>
</table>

---

## 💻 Interface Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/6.png" alt="Main Radial Menu" width="100%" /><br/>
      <sub><b>Radial Menu</b> · Cursor-following disc with 1–4 rings and 1–6 scrollable pages</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/7.png" alt="Color & Material Sub-Disc" width="100%" /><br/>
      <sub><b>Color & Material Disc</b> · Dedicated color-sphere sub-disc with multi-page swatches & dimension overrides</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/8.png" alt="Settings Center & About" width="100%" /><br/>
      <sub><b>Settings Center</b> · Clean categorized preferences, disc theming, and update notifier</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/9.png" alt="Batch Print Window" width="100%" /><br/>
      <sub><b>Batch Print</b> · Multi-frame detection, native plot preview, and merged PDF with bookmarks</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/10.png" alt="GongZi Block Library" width="100%" /><br/>
      <sub><b>GongZi Library</b> · Multi-view DWG thumbnails, folder tree, and drag-and-drop insertion</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/11.png" alt="Installer Wizard" width="100%" /><br/>
      <sub><b>Installer Wizard</b> · Automatic environment check, clean updates, and AutoCAD autoload registration</sub>
    </td>
  </tr>
</table>

---

## 📦 Requirements & Installation

### System Requirements
* **Host Application**: AutoCAD 2027 (R26.0, 64-bit)
* **Runtime**: .NET 10 Desktop Runtime
* **Operating System**: Windows 10 (1903 or later) / Windows 11

### Install or Upgrade
1. Download the latest installer (`公子工具 For Auto CAD_0.11.0.exe`) from [**GitHub Releases**](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/releases/latest).
2. **Close AutoCAD**, double-click the installer, and verify that both environment checks pass.
3. Choose your installation folder and **GongZi Library** directory, then click **Install** (or **Update**, which cleans outdated binaries while keeping your personal preferences and block library intact).
4. Launch AutoCAD — the plugin loads automatically with trusted paths configured.

---

## ⌨️ Quick Start

| Shortcut / Command | Description |
| :--- | :--- |
| `Alt+Q` or `GZ` | Summon the radial menu at the cursor (`Alt+Q` again to reposition; `Esc` or click outside to dismiss) |
| `GZ_SETTINGS` | Open the Settings Center |
| `GZ_SETTINGS_ABOUT` | Open the About page & check for updates |
| `Tab` / `~` / `+` `-` | Switch modes, alignment axes, scale, or spacing interactively (guided by the floating cursor HUD) |

---

## 📖 Documentation & Feedback

* **Full Manual (Chinese)**: Read [`使用手册.md`](使用手册.md) online, or download [`公子工具使用手册.html`](公子工具使用手册.html) for local browser viewing with clickable TOC navigation.
* **Bug Reports**: Enable the relevant category under **Settings Center → General → Debug Logs**, reproduce the issue, and attach the `.md` log from `%LocalAppData%\GongZiTool\Logs` when opening an [Issue](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/issues).
