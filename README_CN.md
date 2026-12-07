# 网易有道翻译去广告

[English](README.md) | **简体中文**

这个 PowerShell 脚本能拦住 Windows 版网易有道翻译的广告弹窗和自动更新，保留桌面查词和翻译功能。

[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)

## 快速开始

1. 到[最新发行版](https://github.com/SanJerry007/youdao-translate-debloat/releases/latest)下载打包好的 `youdao-translate-debloat-<version>.zip`，解压后打开有 `YoudaoDebloat.ps1` 的文件夹。
2. 双击 `一键去广告.cmd`，用平时登录 Windows 的账号同意提权。输入想保留的功能编号，直接回车就用默认设置。脚本会立即执行，并在登录时和每隔六小时重新应用这些设置。
3. 双击 `撤销.cmd` 可以恢复原来的设置，并移除计划任务。升级有道或更改之前选过的保留项时，先撤销。

想先看看会改什么，在解压后的文件夹里打开 Windows PowerShell。要用命令行执行或撤销，先从托盘退出有道，再用管理员身份打开 PowerShell。

```powershell
# 预览，无需管理员权限
powershell -NoProfile -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1

# 只执行一次
powershell -NoProfile -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Apply

# 撤销
powershell -NoProfile -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Uninstall
```

## 默认改动和保留开关

脚本默认拦截更新器、崩溃上报、启动广告和右下角广告窗，隐藏会员推广。服务器下发的部分提示和进程内上报仍然存在。

| 默认改动 | 想保留就加 |
|---|---|
| 隐藏主窗口的 AI 助手按钮和翻译结果下方的 AI 工具条 | `-KeepInWindowAI` |
| 隐藏「同传转写」和「知识宝库」标签 | `-KeepFeatureTabs` |
| 停用桌面 AI 助手 | `-KeepDesktopAIHelper` |
| 关闭其他软件输入框里的纠错和 AI 写作 | `-KeepInputAssistant` |
| 屏蔽 Chrome 和 Edge 的学术插件（浏览器会显示「由你的组织管理」） | `-KeepAcademicExtension` |
| 去掉文件右键菜单里的「使用有道翻译」 | `-KeepContextMenu` |
| 阻止有道把自己设为默认 PDF 阅读器 | `-KeepPdfDefault` |
| 关闭开机自启 | `-KeepAutostart` |
| 关闭剪贴板监听 | `-KeepClipboardMonitor` |
| 关窗即退出（取词和快捷键也会停，重新打开有道即可恢复） | `-KeepTrayResidency` |

其他选项和副作用见[完整使用说明](docs/usage.md)。

## 实测结果

在 Windows 11 的有道 11.3.24.0 上，v1.1.0 按默认设置加 `-BlockAdHosts` 执行后，界面上的「会员特惠」和「AI助手」按钮都消失了，翻译输入框和文档拖放区仍在。这次没有提交单词或文档验证翻译结果。另一次测试只启用了最早的六项拦截，持续两天多。守护任务跑了 13 次，每次都是零改动、零失败。其他 11.3 版本遇到对不上的界面改动会标记为 `PEND` 并跳过。默认执行命令会拒绝 11.3 系列以外的版本。[实测记录](docs/how-it-works.md#做过的耐久测试)

## 该选哪个工具？

| 工具 | 适合什么情况 | 它怎么做 |
|---|---|---|
| [有道翻译去广告](docs/usage.md) | 想继续用有道查词翻译，少看广告，少开后台组件。 | 隐藏翻译窗口内的推广，拦住有道更新器。 |
| [PopKiller](https://github.com/lmg325586/PopKiller#功能特性) | 某个 Windows 软件反复弹出单独的广告窗口。 | 按进程名、窗口标题等条件匹配，自动关闭命中的窗口。 |
| [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) | 想自己决定哪些程序可以随 Windows 启动。 | 列出自启动项，取消勾选就能单独停用一项。 |

## 致谢与引用

想让 AI 助手给其他 Windows 软件做精简脚本，可按 [app-debloat 的安装说明](https://github.com/SanJerry007/app-debloat#install)安装对应技能。本脚本内嵌 app-debloat 引擎 1.8.1。[引用信息](CITATION.cff) · [MIT 许可](LICENSE)

本项目与网易有道无关，付费功能仍需按有道的要求订阅。
