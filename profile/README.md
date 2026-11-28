<div align="center">
  <img src="https://raw.githubusercontent.com/Server-Core-Mananger/.github/main/profile/assets/icon.png" width="88" alt="Server Core Manager">
  <h1>Server Core Manager</h1>
  <p><strong>让带图形界面的程序，在 Windows Server Core 上真正跑起来。</strong></p>
  <p>
    <a href="https://server-core-mananger.github.io/"><img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-server--core--mananger.github.io-2ea043?style=flat-square" alt="官网"></a>
    <a href="https://github.com/Server-Core-Mananger/Server-core-manager/releases"><img src="https://img.shields.io/github/v/release/Server-Core-Mananger/Server-core-manager?label=release&style=flat-square&color=2ea043" alt="release"></a>
    <img src="https://img.shields.io/badge/platform-Windows%20Server%202008%20R2%2B-0078d4?style=flat-square" alt="platform">
    <a href="https://github.com/Server-Core-Mananger/Server-core-manager/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Server-Core-Mananger/Server-core-manager?style=flat-square" alt="license"></a>
  </p>
</div>

---

## 我们在做什么

Windows Server Core 省内存、少补丁、攻击面小，代价是**没有桌面**：没有 `explorer.exe`、没有 `dwm.exe`，带界面的程序装上去不是报错就是白屏。

我们把「补全图形环境 → 安装程序 → 启动并排障」这条链路做成可复用的工具，并且坚持两条底线：

- **只写真机验证过的结论**：所有兼容性判断都来自 Hyper-V 上的实机测试，不抄论坛传言
- **能单文件就不装依赖**：Rust 工具零第三方依赖，管理工具只用系统自带的 .NET 与 PowerShell

## 项目矩阵

| 项目 | 一句话 | 形态 |
|---|---|---|
| **[Server-core-manager](https://github.com/Server-Core-Mananger/Server-core-manager)** | Server Core 图形化管理工具：补 FOD、装程序、36 页原生界面 | C# WinForms + PowerShell |
| **[scterm](https://github.com/Server-Core-Mananger/scterm)** | Server Core 上的终端多路复用：分屏、会话、图片协议 | Rust，单 exe，零依赖 |
| **[Textm](https://github.com/Server-Core-Mananger/Textm)** | 文本 / Word / Excel 编辑器，TUI 与 GUI 双形态 | Rust，单 exe |
| **[TuiMonitor](https://github.com/Server-Core-Mananger/TuiMonitor)** | `scm-top`：进程与资源监控，一条命令直接跑 | PowerShell 5.1 |
| **[craftdock](https://github.com/Server-Core-Mananger/craftdock)** | Minecraft 服务器管理器：下载、启动、备份、FRP 内网穿透 | Node.js + TUI |

## 兼容性

| 系统 | 状态 |
|---|---|
| Windows Server 2022 Core | **完整实测**，发布包按此验收 |
| Windows Server 2019 | 部分功能实测：FOD 与 Windows Admin Center 已确认不可用，相关页面自动隐藏 |
| 2019 以下（2012 R2 / 2012 / 2008 R2 SP1） | 兼容路径已实现，**尚未在真机验证** |

> 2008 SP2 及更早不支持（装不了 WMF 5.1）。完整说明见 [安装文档](https://server-core-mananger.github.io/wiki/scm/install/)。

## 从这里开始

```powershell
# 国内线路
irm https://gitee.com/orangearc655743/server-core-manager/raw/main/install.ps1 | iex

# GitHub 线路
irm https://raw.githubusercontent.com/Server-Core-Mananger/Server-core-manager/main/install.ps1 | iex
```

装完直接敲 `scm` 打开界面。重复执行等于升级，不会动已有的程序列表、日志与配置。

## 联系

- 官网与文档：<https://server-core-mananger.github.io/>
- QQ 群：**1034243331**
- 问题反馈：优先提到对应仓库的 Issues

<div align="center">
<sub>mmm · OrangeArc655743 · OrangeArtc0915</sub>
</div>
