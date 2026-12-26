<div align="center">

# GZ-TOOL 公子工具 For AutoCAD

**面向 AutoCAD 2027 的全能效率圆盘插件 · 专为室内设计、施工图深化与全屋定制打造**

[![Version](https://img.shields.io/badge/Version-0.11.0-295882?style=flat-square)](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/releases/latest)
[![AutoCAD](https://img.shields.io/badge/AutoCAD-2027%20(R26.0%20x64)-0696D7?style=flat-square)](#环境要求与安装)
[![.NET](https://img.shields.io/badge/.NET-10.0%20Desktop%20Runtime-512BD4?style=flat-square)](#环境要求与安装)
[![Platform](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D6?style=flat-square)](#环境要求与安装)

**简体中文** ｜ [English](README_EN.md)

[⬇️ 下载最新版安装包](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/releases/latest) · [📖 使用手册 (Markdown)](使用手册.md) · [🌐 网页版使用手册 (HTML)](公子工具使用手册.html)

> *代码为墨，图纸为卷。愿微末工具助君画线少蹙眉、早归家。*

</div>

---

<p align="center">
  <img src="Introduction/12.jpg" alt="GZ-TOOL 公子工具" width="520" />
</p>

---

## ✨ 核心亮点

* **随行效率圆盘**：按 `Alt+Q` 或输入 `GZ` 在光标处瞬间呼出，支持 **1–4 圈**（依次 8 / 12 / 16 / 24 槽）与 **1–6 页** 滚轮翻页；支持从功能库与 CAD 指令库自由拖拽编排槽位，另设独立「颜色材质」色球分支盘。
* **智能绘图与三维深化**：内置「自动吸附」「自动摆正」覆盖二维线段与三维实体表面；面向室内与定制家具深化提供「绘制柜体」「造型门板」「实体圆角」「画开门线」「间隔均布」及参数化「绘制灯带 / 房门 / 移门」。
* **批量出图与图库体系**：「批量打印」自动识别多种图框并支持多图合并 PDF 与书签；「图框排列」「自动图框」一键整理排版；「公子图库」提供多视图（平 / 立 / 侧 / 轴 / 3D）缩略图管理、九宫格基点切换、拖拽即插与动态块保护。
* **工程高频痛点一站解决**：「字体转换」一键修复缺失 SHX、缺中文字形 TrueType 及 PDF2CAD 私有区偏移乱码；「自动切换输入法」在编辑文字 / 属性块时自动切换中英文；「初始化设置」一键将常用线型、样式、图层与 OP 系统变量写入 `acadiso.dwt` 样板。

---

## 🧰 功能一览

| 分类 | 包含功能 |
| :--- | :--- |
| **图层设置** | 打开图层 · 图层归置 · 缩放全图 · Z轴归零 · 清理垃圾 · 线型制作 · 颜色材质 · 图库管理 |
| **标注设置** | 删除标注 · 替换标注（含替换文字）· 快速标注 · 文字宽度（高度 / 宽度）· 多段线宽 |
| **打印设置** | 批量打印 · 图框排列（含图号排序）· 自动图框 · 图片内嵌（OLE） |
| **辅助绘图** | 间隔均布 · 画开门线 · 节点放大 · 指定缩放 · 快速定位 · 快速对齐 · 超级填充（填充关联）· 旧块重置 · 图块镜像 · 自动吸附 · 自动摆正 |
| **参数绘图** | 绘制灯带 · 绘制房门 · 绘制移门 *（规划中：绘制衣通 · 绘制淋浴）* |
| **三维建模** | 实体圆角 · 造型门板 · 绘制柜体 |
| **系统通用** | 指令库 · 自动切换输入法 · 字体转换 · 初始化设置 · 调试日志 · 版本更新检测 · 设置中心 |

---

## 🖼️ 功能海报详解

<table>
  <tr>
    <td align="center" colspan="2">
      <img src="Introduction/1.jpg" alt="GZ-TOOL 公子工具 v0.11.0 功能总览" width="65%" /><br/>
      <sub><b>全景总览</b> · 双圆盘交互、核心窗口与全模块功能一览</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/2.jpg" alt="核心功能解析 01-05" width="100%" /><br/>
      <sub><b>01–05</b> · 自动吸附摆正 / 智能标注 / 批量打印 / 柜体建模 / 图库与字体修复</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/3.jpg" alt="功能深度解析 06-10" width="100%" /><br/>
      <sub><b>06–10</b> · 节点放大与旧块重置 / 间隔均布缩放 / 开门线灯带 / 图框排列 / 初始化与输入法</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/4.jpg" alt="高级功能解析 11-15" width="100%" /><br/>
      <sub><b>11–15</b> · 颜色材质调色盘 / 快速对齐与超级填充 / 实体圆角 / 图片内嵌自动图框 / 调试与更新</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/5.jpg" alt="功能深度解析 16-20" width="100%" /><br/>
      <sub><b>16–20</b> · 自定义线型制作 / 多段线宽 / 房门移门绘制 / 快速定位阵列 / 极速部署与随行呼出</sub>
    </td>
  </tr>
</table>

---

## 💻 界面预览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/6.png" alt="主效率圆盘" width="100%" /><br/>
      <sub><b>效率圆盘</b> · 光标随行呼出，支持 1–4 圈与 1–6 页滚轮切页</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/7.png" alt="颜色材质分支圆盘" width="100%" /><br/>
      <sub><b>颜色材质分支盘</b> · 独立色球分支展开，支持多页选色与标注覆盖赋色</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/8.png" alt="设置中心与关于页" width="100%" /><br/>
      <sub><b>设置中心</b> · 清晰分类导航、圆盘外观定制与版本更新提示</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/9.png" alt="批量打印窗口" width="100%" /><br/>
      <sub><b>批量打印</b> · 多图框智能识别、原生打印预览与 PDF 合并书签</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Introduction/10.png" alt="公子图库管理" width="100%" /><br/>
      <sub><b>公子图库</b> · 多视图缩略图管理、分类检索与拖拽入图</sub>
    </td>
    <td align="center" width="50%">
      <img src="Introduction/11.png" alt="安装向导" width="100%" /><br/>
      <sub><b>安装向导</b> · 自动环境检测、一键安装 / 更新安装与自动加载配置</sub>
    </td>
  </tr>
</table>

---

## 📦 环境要求与安装

### 运行环境
* **CAD 版本**：AutoCAD 2027（R26.0，64 位）
* **运行库**：.NET 10 桌面运行时（.NET 10 Desktop Runtime）
* **操作系统**：Windows 10（1903 及以上）/ Windows 11

### 安装与更新步骤
1. 前往 [**Releases**](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/releases/latest) 页面下载最新版 `公子工具 For Auto CAD_0.11.0.exe`。
2. **关闭 AutoCAD** 后双击运行安装程序，确认界面中的「环境检测」通过。
3. 指定「安装位置」与「公子图库位置」，点击 **安装**（已有旧版时自动切换为 **更新安装**，会先清理旧文件并完整保留个人配置与图库数据）。
4. 重启 AutoCAD，插件将自动加载并写入信任路径。

---

## ⌨️ 快速上手

| 快捷键 / 命令 | 作用 |
| :--- | :--- |
| `Alt+Q` 或 `GZ` | 在当前光标位置呼出效率圆盘（再次按 `Alt+Q` 移至光标处，`Esc` 或点空白处关闭） |
| `GZ_SETTINGS` | 打开设置中心 |
| `GZ_SETTINGS_ABOUT` | 打开「关于」页与版本更新检测 |
| `Tab` / `~` / `+` `-` | 各交互命令中实时切换模式、方向、比例或间距（详见光标旁的动态提示浮层） |

---

## 📖 文档与反馈

* **完整操作说明**：查看仓库内 [`使用手册.md`](使用手册.md)，或下载 [`公子工具使用手册.html`](公子工具使用手册.html) 用浏览器本地打开查阅（带目录跳转）。
* **问题反馈**：如遇异常，请在「设置中心 → 通用 → 调试日志」勾选对应类别复现后，通过「打开目录」提取 `%LocalAppData%\GongZiTool\Logs` 下的对应 `.md` 日志，并连同操作步骤提交至 [Issues](https://github.com/FlyGongZi/GongZi-Tool-For-Auto-CAD/issues)。
