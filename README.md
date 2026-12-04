<p align="center">
  <b>简体中文</b> | <a href="./README_EN.md">English</a>
</p>
<p align="center">
  <img src="Introduction/cover.jpg" alt="公子工具 CAD Toolkit" width="520">
</p>

<h1 align="center">GongZi-Tool-For-Auto-CAD（公子工具）</h1>

<p align="center">
  <strong>专为 AutoCAD 2027 打造的现代圆盘交互效率工具箱</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.9.12-006963?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/AutoCAD-2027%20(R26.0)-blue?style=flat-square" alt="AutoCAD">
  <img src="https://img.shields.io/badge/Runtime-.NET%2010%20Desktop-512BD4?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?style=flat-square" alt="OS">
</p>

> *“代码为墨，图纸为卷。愿微末工具助君画线少蹙眉、早回家。”*

---

## ✨ 界面预览

### 1. 极速圆盘菜单（`Alt+Q` 或 `GZ` 随光标呼出）
支持 1–4 圈自定义槽位、滚轮翻页（1–6 页）、拖拽排版、动态光标提示窗，告别繁琐的传统工具栏。

<p align="center">
  <img src="Introduction/wheel.png" alt="圆盘菜单" width="460">
</p>

### 2. 可视化图库管理
支持跨图纸浏览、分类检索、多视图缩略图预览（平/立/侧/轴/3D）、一键拖拽插入与旋转/镜像定位，支持动态块原样入库。

<p align="center">
  <img src="Introduction/library.png" alt="图库管理" width="720">
</p>

### 3. 智能批量打印
兼容矩形、直线、图块等多种图框识别模式，支持多图纸队列、合并 PDF、自动旋转、原生打印预览及自定义留白。

<p align="center">
  <img src="Introduction/batch-print.png" alt="批量打印" width="720">
</p>

### 4. 现代化设置中心
统一管理圆盘外观、快捷键、局内虚拟框样式、各模块参数及调试日志，修改即时生效。

<p align="center">
  <img src="Introduction/settings.png" alt="设置中心" width="720">
</p>

---

## 🛠️ 核心功能一览

| 模块 | 包含功能 |
| :--- | :--- |
| **图层设置** | 打开图层、图层归置、缩放全图、Z 轴归零、清理垃圾（零长度/空文字/重合线等）、自定义线型制作（支持文字线型与导出 `.lin`） |
| **标注设置** | 删除标注（分类筛选与指定尺寸过滤）、替换标注/文字样式、快速标注（支持柜体外观立面与内部结构净宽/净高）、文字高度/宽度批量调整 |
| **打印设置** | 批量打印（支持合并 PDF 与多图队列）、图框排列与自动图号排序、自动图框套用、图片无损内嵌（OLE） |
| **绘图辅助** | 间隔均布（柜体/常规双模式）、画开门线（智能识别与单扇反转）、节点放大、指定缩放、快速定位、快速对齐、填充关联与合并、旧块重置、一键绘制、绘制房门、绘制移门、图块镜像（带标注补偿） |
| **三维建模** | 造型门板（模板自动扣尺生成）、绘制柜体（侧顶底/背板/层板/门板快捷建模）、实体圆角（自动识别锐边） |
| **效率拓展** | **本地图库管理**、**自定义指令库**（将常用 CAD 命令拖入圆盘）、**自动切换输入法**（编辑文字/标注自动切中文，结束自动切回英文） |

> 📖 **完整功能详解**：请查看仓库内的 [`公子工具使用手册.html`](./公子工具使用手册.html)（下载后用浏览器打开即可查看完整目录与快捷键说明）。

---

## 📥 环境要求与安装

### 运行环境
* **CAD 版本**：AutoCAD 2027（R26.0，64 位）
* **运行库**：.NET 10 桌面运行时
* **操作系统**：Windows 10（1903 及以上）/ Windows 11

### 安装步骤
1. 下载最新的 `公子工具 For Auto CAD_0.9.12.exe` 安装包（推荐前往右侧 **[Releases](../../releases)** 页面获取最新版本）。
2. 双击运行安装向导，确认环境检测通过后，指定「安装位置」与「公子图库」目录，点击 **安装 / 更新安装**。
3. 重启 AutoCAD，按 **`Alt+Q`** 或输入 **`GZ`** 即可在光标处呼出圆盘。

<p align="center">
  <img src="Introduction/installer.png" alt="安装向导" width="560">
</p>

---

## 💬 反馈与建议

如果在使用过程中遇到任何 Bug，或有新功能建议，欢迎在 [Issues](../../issues) 中提交反馈（反馈 Bug 时建议附上「设置中心 → 通用 → 调试日志」中对应的日志文件）。
