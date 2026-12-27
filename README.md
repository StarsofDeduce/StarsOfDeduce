<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header.svg">
    <img src="./assets/profile-header.svg" alt="StarsofDeduce — 个人操作目录" width="100%">
  </picture>
</p>

<p align="center">
  <strong>简体中文</strong>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://starsofdeduce.github.io/"><strong>个人主页</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/StarsofDeduce?tab=repositories"><strong>全部仓库</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/StarsofDeduce/SKILL"><strong>Agent 技能库</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/StarsofDeduce/StarsOfDeduce/issues"><strong>联系交流</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-AI%20Agent%20Infra-1267b5?style=flat-square" alt="AI Agent Infra">
  <img src="https://img.shields.io/badge/Platform-Windows%20Systems-1f6feb?style=flat-square" alt="Windows Systems">
  <img src="https://img.shields.io/badge/Principle-0--Token%20Local--First-2782d5?style=flat-square" alt="0-Token Local-First">
  <a href="https://starsofdeduce.github.io/"><img src="https://img.shields.io/badge/Site-starsofdeduce.github.io-1a7f9c?style=flat-square" alt="Personal Website"></a>
</p>

---

## 个人档案

> 在代码、系统与界面之间，建立自己的秩序。

独立开发者，当前聚焦于两条长期主线：**AI Agent 本地工程基建**（0-Token 核心引擎、跨宿主 Hooks、极简 MCP 与项目记忆治理）以及 **Windows 桌面效率与系统交互工具**。我习惯将复杂实现沉入底层，让外层界面与交互保持清楚、克制，并真正减少操作成本。

| 基地 · BASE | 核心方向 · FOCUS | 工程准则 · PRINCIPLE |
| :--- | :--- | :--- |
| GitHub · Windows | AI Agent 基建 & 系统效率 | 0-Token 本地优先 · 零仓库污染 · 克制界面 |

---

## 系统矩阵

<p align="center">
  <img src="./assets/project-grid.svg" alt="StarsofDeduce 核心系统矩阵" width="100%">
</p>

### 01 · AI Agent 工程与记忆基建

| 编号 | 项目 | 解决的问题 | 技术路径 |
| :---: | :--- | :--- | :--- |
| <code>AGENT&#8209;01</code> | [**Project_Criterion**](https://github.com/StarsofDeduce/Project_Criterion) | 个人 AI Agent 自适应工程规范引擎：本地 `<50ms` 0-Token 快路径 + 多宿主 Hooks + 按需微技能 | `TypeScript`<br>`Hooks · MCP` |
| <code>AGENT&#8209;02</code> | [**Project_Memory**](https://github.com/StarsofDeduce/Project_Memory) | 跨对话定长预算项目记忆引擎：6 分区防膨胀、`/memoff` 零泄漏静默与 0-Token 跨项目切片路由 | `TypeScript`<br>`Local Core · MCP` |
| <code>AGENT&#8209;03</code> | [**Project_Criterion_Team**](https://github.com/StarsofDeduce/Project_Criterion_Team) | Git 原生团队级 AI Agent 治理引擎：策略下限锁定、共享规则包、本机快路径 × CI 权威 PR 门禁 | `TypeScript`<br>`CI Action · SARIF` |
| <code>AGENT&#8209;04</code> | [**SKILL**](https://github.com/StarsofDeduce/SKILL) | 跨端 AI Agent Skills 精选库：按 8 大功能域收纳 26 个高频技能，零依赖脚本一键安装 | `Node.js`<br>`Agent Skills` |

### 02 · Windows 桌面工具与系统增强

| 编号 | 项目 | 解决的问题 | 技术路径 |
| :---: | :--- | :--- | :--- |
| <code>SYS&#8209;01</code> | [**Aplomb**](https://github.com/StarsofDeduce/Aplomb) | 基于 DWM 可见边框补偿的像素级窗口居中工具，内置缩略图选择器与事件驱动自动居中 | `Python · PySide6`<br>`Win32` |
| <code>SYS&#8209;02</code> | [**Tar V**](https://github.com/StarsofDeduce/Tar-V) | 快速、简洁、严格沙箱与 CSP 隔离的 Windows 本地快捷启动面板，集中管理应用、游戏与文件 | `Electron · Node.js`<br>`Win32` |
| <code>SYS&#8209;03</code> | [**vpngate2usque**](https://github.com/StarsofDeduce/vpngate2usque) | 零依赖 Python 工具：VPNGate 双源抓取、OpenVPN 协议握手测活与 Windows Usque 原生加密导入 | `Python · Tkinter`<br>`DPAPI` |
| <code>SYS&#8209;04</code> | [**WindHawk**](https://github.com/StarsofDeduce/WindHawk) | 个人 Windows 桌面与资源管理器 Windhawk Mod 集合：图标双击隐藏、开始菜单亚克力与图片直贴 | `C++`<br>`System Hooks` |

### 03 · 生态分支与个人站点

| 编号 | 项目 | 说明 | 技术路径 |
| :---: | :--- | :--- | :--- |
| <code>EXT&#8209;01</code> | [**CFPilot（UI 美化分支）**](https://github.com/StarsofDeduce/CFPilot) | 基于 `xmwengxing/CFPilot` 的全端双主题美化分支（桌面 / Android / +mesh / 云端面板深海烟熏与淡雾浅色） | `TypeScript · Go`<br>`Android` |
| <code>EXT&#8209;02</code> | [**StarsofDeduce.github.io**](https://github.com/StarsofDeduce/StarsofDeduce.github.io) | 个人系统档案与技术博客站点：严格 CSP、依赖哈希锁定与 Sveltia CMS 内容工作流 | `HTML/CSS · JS`<br>`CSP` |

---

## 技术栈

| 层级 | 主要技术与工具 |
| :--- | :--- |
| **Agent 基建与自动化** | `TypeScript` · `Node.js (>=20)` · `Stdio MCP` · `Lifecycle Hooks` · `GitHub Actions` |
| **桌面与系统底层** | `Python` · `PySide6` · `C++` · `Win32 API` · `DWM` · `Electron` · `PowerShell` |
| **界面与静态工程** | `HTML5` · `CSS3` · `JavaScript` · `SVG` · `严格 CSP` · `Sveltia CMS` |

---

## 工作札记

开发过程、实现边界与设计取舍统一沉淀在 [**个人主页**](https://starsofdeduce.github.io/)。这里不堆砌装饰性的活动统计，只保留能清晰说明“我在构建什么、为什么这样构建”的真实索引。

<p align="center">
  <a href="https://starsofdeduce.github.io/">
    <img src="./assets/status-strip.svg" alt="档案在线 — starsofdeduce.github.io" width="100%">
  </a>
</p>
