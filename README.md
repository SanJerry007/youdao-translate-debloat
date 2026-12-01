# youdao-translate-debloat

把 Windows 版网易有道翻译精简到只剩查词和翻译，双击一次就好，随时能撤销。
Strip NetEase Youdao Translate on Windows down to lookup and translation: one double-click, fully reversible.

[![Release](https://img.shields.io/github/v/release/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/releases)
[![Tested: Youdao 11.3.24.0](https://img.shields.io/badge/Tested-Youdao%2011.3.24.0-green?style=flat)](docs/how-it-works.md)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#快速开始)
[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](#youdao-translate-debloat) | [English](#english)

- 拦掉自动更新、启动广告、右下角广告窗、会员弹窗和使用数据上报。
- 藏起主窗口里的广告、「会员特惠」、AI 入口和角标；查词、翻译、截图翻译、划词和文档翻译照常。
- 关掉右键菜单、PDF 默认程序、开机自启、剪贴板监听和浏览器学术插件。
- 不改任何程序文件。每处改动先记日志、先备份，`撤销.cmd` 原样还原；守护任务在登录时和每 6 小时补一遍。

## 快速开始

1. 到 [Releases](https://github.com/SanJerry007/youdao-translate-debloat/releases) 下载 zip，解压到任意文件夹。
2. 双击 `一键去广告.cmd`，Windows 问是否允许时点「是」。
3. 窗口列出可以留下的功能，输入编号回车；直接回车就是都不留。

想恢复原样，双击 `撤销.cmd`。演练、命令行和另外四个选项见 [docs/usage.md](docs/usage.md)。

## 默认去掉什么

| 内容 | 想留下就加 |
|---|---|
| 自动更新、`InstallDaemon.exe`、崩溃上报、使用数据 | 无 |
| 启动广告、右下角广告窗、会员弹窗、系统通知 | 无 |
| 主窗口里的广告、会员推广和角标 | 无 |
| 主窗口的 AI助手 按钮和结果下的 AI 工具条 | `-KeepInWindowAI` |
| 左侧栏「同传转写」「知识宝库」 | `-KeepFeatureTabs` |
| 桌面 AI 助手 `YoudaoDesktopHelper.exe` | `-KeepDesktopAIHelper` |
| 输入纠错和 AI 写作 `YoudaoEDIT.exe` | `-KeepInputAssistant` |
| Chrome 和 Edge 里的学术加速 | `-KeepAcademicExtension` |
| 右键菜单「使用有道翻译」 | `-KeepContextMenu` |
| PDF 默认程序 | `-KeepPdfDefault` |
| 开机自启 | `-KeepAutostart` |
| 剪贴板监听 | `-KeepClipboardMonitor` |
| 关窗后留在托盘（默认关窗即退出） | `-KeepTrayResidency` |

## 局限

- 实测 11.3.24.0；11.3 的其他版本对不上的几项标成 `PEND` 跳过，11.3 以外拒绝执行。
- 更新器被拦住就收不到更新。想升级，先撤销，装好新版再双击一次。
- 关窗即退出后取词和快捷键也停；拦学术插件期间浏览器显示「由你的组织管理」。
- 「视频翻译」标签、「新版本」按钮、服务器下发的提示和进程内上报还在，见 [docs/usage.md](docs/usage.md#拦不住的部分)。

## 致谢与引用

`YoudaoDebloat.ps1` 用到的分析方法、引擎和脚本生成器都来自 [app-debloat](https://github.com/SanJerry007/app-debloat)（app-debloat 引擎 1.8.1）。生成的脚本内嵌 app-debloat 引擎（MIT 许可），保留了它的版权声明；本仓库同样采用 MIT 许可。引用本仓库请用 [`CITATION.cff`](CITATION.cff)，里面也引用了 app-debloat。

## 许可

[MIT](LICENSE)。本项目与网易有道无关，不解锁任何付费功能，只修改你自己电脑上已安装的软件，风险自负。

---

## English

Keeps NetEase Youdao Translate (网易有道翻译) for lookup and translation only.

- Blocks the updater, startup and corner ads, VIP popups and usage reporting.
- Hides in-window ads, VIP promos, badges and AI entries; lookup, screenshot and document translation and word grab keep working.
- Turns off the context menu, PDF default, autostart, clipboard monitor and the academic browser extension.
- Patches no program file. Every change is journaled and backed up, `撤销.cmd` restores it, and a watch task re-applies the blocks at logon and every 6 hours.

### Quick Start

Download the zip from [Releases](https://github.com/SanJerry007/youdao-translate-debloat/releases), unzip it anywhere and double-click `一键去广告.cmd`. Approve the admin prompt, pick any Keep switch from the table above or press Enter to keep none. Undo with `撤销.cmd`. Command-line use and options are in [docs/usage.md](docs/usage.md) (Chinese).

### Limitations

Tested on 11.3.24.0; other 11.3 builds report edits that no longer fit as `PEND`, and other versions are refused. With the updater blocked, Youdao stops updating itself. Closing the window quits the app, and Chrome and Edge show "Managed by your organization" while the extension policy is set.

### Acknowledgements and Citation

The analysis method, the engine and the script generator behind `YoudaoDebloat.ps1` come from [app-debloat](https://github.com/SanJerry007/app-debloat) (app-debloat engine 1.8.1). The generated script embeds the app-debloat engine (MIT) and keeps its notice; this repo is MIT as well. To cite this repo, use [`CITATION.cff`](CITATION.cff), which also cites app-debloat.

### License

[MIT](LICENSE). Not affiliated with NetEase Youdao. Nothing paid is unlocked; it only changes software installed on your own machine.
