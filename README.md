# youdao-translate-debloat

一个脚本给 Windows 版网易有道翻译（原有道词典）拦自动更新、拦弹窗广告、关 AI 外挂，只留查词和翻译。 Debloat NetEase Youdao Translate (formerly Youdao Dictionary) on Windows: block the updater, popup ads and AI add-ons, no binary patching.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#用法)
[![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=flat)](#用法)
[![Tested: Youdao 11.3.24.0](https://img.shields.io/badge/Tested-Youdao%2011.3.24.0-green?style=flat)](docs/how-it-works.md)
[![No binary patching](https://img.shields.io/badge/Binary%20patching-none-green?style=flat)](docs/how-it-works.md)
[![Auto re-apply](https://img.shields.io/badge/Auto%20re--apply-logon%20%2B%20every%206h-green?style=flat)](#自动重做)
[![Release](https://img.shields.io/github/v/release/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/releases)
[![Languages](https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87%20%2F%20EN-blue?style=flat)](#english-summary)
[![Last commit](https://img.shields.io/github/last-commit/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/commits)
[![Stars](https://img.shields.io/github/stars/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/stargazers)

[中文](#youdao-translate-debloat) | [English](#english-summary)

---

给 Windows 版网易有道翻译做减法。默认拦住后台自动更新和学术加速的浏览器外挂；按需再拦启动广告的图片缓存，关掉右下角广告窗、会员弹窗、桌面 AI 助手、跟着别的软件输入框走的 AI 纠错、崩溃上报、托盘常驻、系统通知和桌面悬浮球。查词、翻译、取词划词、截图翻译和文档翻译都保留。

不改任何二进制。做法是用同名占位堵住程序和下载目录（文件换成空目录，目录换成只读空文件），在有道自己的 `config.ini` 里原地改开关，再加几条注册表项和浏览器策略。每一步都先记日志、先备份，`-Uninstall` 能照日志还原。启动链、开关位置和测试记录见 [docs/how-it-works.md](docs/how-it-works.md)。

只支持 11.3.24.0 这一个版本，其他版本会被拒绝执行，见[版本支持](#版本支持)。

## 会去掉什么

| 功能 | 怎么处理 | 默认还是选项 |
|---|---|---|
| 自动更新（后台把更新器 `YoudaoDictUpt.exe` 下到 `updaters` 目录，下次启动时换掉程序） | `%LOCALAPPDATA%\Yodao\DeskDict\updaters` 换成只读空文件，目录不存在也先占上 | 默认 |
| 学术加速的浏览器宿主（Chrome、Edge 通过 native messaging 拉起 `YoudaoAcademic.exe`） | `Stable\YoudaoAcademic.exe` 换成同名空目录 | 默认 |
| 软件自己的自动更新开关 | `config.ini` 写 `AUTOUPDATE=0` | `-DisableAutoUpdateSetting` |
| 启动广告的图片缓存 | `PopupImage` 目录换成只读空文件 | `-BlockPopupAdCache` |
| 右下角广告窗 | 页面 `resultui\html\corner.html` 换成空目录 | `-BlockCornerAd` |
| 会员促销弹窗 | 页面 `resultui\html\ydDict\vipPopup.html` 换成空目录 | `-BlockVipPopup` |
| 桌面 AI 助手 `YoudaoDesktopHelper.exe` | 换成空目录，主程序里有找不到就退回原生桌面工具栏的分支（没实测） | `-RemoveDesktopAIHelper` |
| 输入纠错助手 `YoudaoEDIT.exe`（跟着微信、飞书、Outlook、Teams、WPS 和浏览器里的输入框走，能往里打字） | 关掉 `ENABLEINPUTERRCORRECT`，程序换成空目录 | `-RemoveInputAssistant` |
| 崩溃弹窗和崩溃转储上传 `Monitor.exe` | 换成空目录 | `-RemoveCrashReporter` |
| `InstallDaemon.exe`（从字符串看会下载 `profile.ini` 并运行 `setup.exe`，没见它运行过） | 换成空目录 | `-RemoveInstallDaemon` |
| 学术加速在 Chrome（HKCU）和 Edge（HKLM）里的宿主注册 | 先导出再删除 | `-RemoveAcademicHostKeys` |
| 往 Edge 里静默安装学术插件 | 用浏览器策略 `ExtensionInstallBlocklist` 拉黑这个扩展 | `-BlockAcademicExtension` |
| 文件右键菜单、PDF 默认程序抢占、开机自启、剪贴板监听 | 四个开关保持为 0 | `-KeepHijackSwitchesOff` |
| 用户体验改进计划开关 | `USERIMPROVEMENT=0`（这个版本很可能根本不读它） | `-DisableUserImprovement` |
| 关窗口后托盘里还留着约 10 个进程 | `APPEXITWHENCLOSEMAINWND=1`，关窗即退出 | `-ExitOnClose` |
| Windows 系统通知 | 关掉“网易有道翻译”的通知 | `-MuteToasts` |
| 桌面悬浮球 | 只把 `DESKBARSETTING` 里的 `isShowDeskBar` 改成 `false` | `-HideDeskBar` |
| 用户环境变量里的更新、崩溃上报、登录弹窗开关 | `YDDICT_DISABLE_*` 写成 1 | `-EnvSwitches` |

默认只开两项，因为脚本只在证据够硬时才默认动手：要么在测试机上亲眼看到过，要么在代码里把字符串和调用对上了。只靠推断的动作，以及有副作用的动作，都做成选项，由你决定。证据怎么分级见 [docs/how-it-works.md](docs/how-it-works.md#证据分级)。

推荐在默认两项之外再加四个选项：`-DisableAutoUpdateSetting -RemoveDesktopAIHelper -BlockPopupAdCache -RemoveCrashReporter`。这四项和默认项一起在测试机上长期跑过，其间主窗口、取词进程和网络都正常，守护任务每次运行都是 0 改动、0 失败。

## 会保留什么

- 查词和翻译的主窗口：`YoudaoDict.exe`、`YodaoDict.exe`、CEF 子进程 `YoudaoDictHelper.exe`、`libcef.dll`、`resources.pak`。
- 取词划词：`YoudaoEH.exe`、`TextExtractorImpl32.dll`、`TextExtractorImpl64.dll`。取词开着时，它会把钩子 DLL 挂进鼠标下面的程序，这是取词本身的工作方式。
- 截图翻译和 OCR：`YdScreenCapture.exe`、`YoudaoOcr.exe`、`youdao_ocr_lib.dll`。
- 文档翻译：主窗口的拖放区，以及 `officeaddin` 目录（Office 里的文档翻译可能要用它）。
- 安装器 `YoudaoDictInstaller.exe`：卸载要用它；没有待装的更新、也没在设置里打开右键菜单、PDF 默认程序或浏览器插件时，它不运行。
- 词典数据 `%LOCALAPPDATA%\Yodao\DeskDict\Dictionary` 和配置文件 `config.ini`。脚本只在原地改个别键，从不替换或锁住这个文件。
- 角色不明、测试中也从没运行过的程序：`YoudaoCookieAssist.exe`、`YoudaoProxyServer.exe`、`YdAcademicAccProxy32.dll`、`InstallHelper.exe`。证明不了安全的就不动。
- 机器级的 `yddict:` 协议：网页登录和文档上传可能要靠它跳回客户端。
- 登录和会员购买入口，仍在主窗口里。

代价：更新器被拦住，也就收不到有道的安全更新和新功能。想升级时先 `-Uninstall`，升级后的版本要重新分析，见[版本支持](#版本支持)。

## 拦不住的部分

**主窗口里服务器推的内容。** AI 助手、AIBox 工具栏（AI 写作、论文工具、降重降 AI）、会员特惠、NEW 角标和左侧标签页，都是 CEF 网页界面按 `api-overmind.youdao.com` 下发的配置渲染出来的。主窗口里那条文字广告由 `config.db` 里的服务器配置决定，广告请求发往 `impservice.dictapp.youdao.com`。不改二进制、不改资源文件，就没有本地开关能单独关掉它们。真要拦，只能在自己的代理或 DNS 上屏蔽广告域名（`gorgon.youdao.com`、`impservice.dictapp.youdao.com`、`conv.youdao.com`），界面可能因此出错。`api-overmind.youdao.com` 同时下发界面必需的配置，别拦。

**遥测和设备指纹。** 网页界面里打包了 FingerprintJS（会访问 `m1.openfpcdn.io`），主程序会读网卡和 TCP 连接表这类设备信息，界面操作通过 rlog 上报。这些都在程序本体或打包的网页里，脚本碰不到，只能在代理层处理。

**服务器开关。** 强制更新（`forceUpdate`、`force_update_switch_url`）和开发者调试端口的白名单（`cdpConditionIdWhiteList`）都由服务器决定。更新器的下载目录被占住后，强制更新也下载不了更新器。

**网易云音乐的推广入口。** 写在主程序里，没有能单独关掉的地方。

**要在软件里自己关的设置。** `config.ini` 是明文，脚本能改。但有道运行时把设置放在内存里，退出时整份写回，所以脚本只能趁它关着时改；而且设置菜单里的勾选除了改配置，还会让软件去增删它写进系统的东西。下面这些建议直接在有道里设：

- 设置 > 基本 > 文档翻译 > 把“使用有道翻译”添加到鼠标右键菜单：不勾。
- 设置 > 文档翻译 > 默认阅读设置（将【网易有道翻译】设置为PDF文档默认阅读器，并防止篡改）：不勾。
- 设置 > 基本 > 启动 > 开机时自动启动：不勾。
- 设置 > 文档翻译 > 插件设置 > 启用office插件：不在 Word、Excel、PowerPoint 里翻译就不勾。脚本不碰这一项，因为配置里哪个值代表“关”还没确认。
- 设置 > AIBox > 输入纠错：不想在别的软件里看到纠错浮层就不勾，或者加 `-RemoveInputAssistant`。
- 设置 > 桌面工具栏 > 在桌面常驻悬浮球快速唤起：不要悬浮球就不勾，或者加 `-HideDeskBar`。
- 设置 > 基本 > 窗口关闭时最小化到系统托盘：不勾就是关窗即退出，和 `-ExitOnClose` 一样，取词和快捷键也会跟着停。

重装有道或者换了新的用户配置后，这些开关会回到默认值，记得再看一遍。

**Windows 的定位权限。** 有道主程序用过系统定位。Windows 只给所有桌面应用一个总开关：设置 > 隐私和安全性 > 位置 > 允许桌面应用访问你的位置，没法只关有道。

## 用法

需要 Windows PowerShell 5.1 或更新的版本。演练不需要管理员；`-Apply`、`-Install`、`-Uninstall` 要在管理员 PowerShell 里跑，而且要用你平时登录的账号提权：有道装在当前用户的 `%LOCALAPPDATA%` 下，一部分改动写在 HKCU，换一个管理员账号提权，就改到那个账号的配置里去了。

从 [Releases](https://github.com/SanJerry007/youdao-translate-debloat/releases) 下载 `YoudaoDebloat.ps1`，或者克隆本仓库。执行前先从托盘图标退出有道（右键托盘图标 > 退出）。

```powershell
# 先演练，只列出会改什么，什么都不动（普通 PowerShell 即可）
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -DisableAutoUpdateSetting -RemoveDesktopAIHelper -BlockPopupAdCache -RemoveCrashReporter

# 推荐：默认两项加四个选项，并在登录时和每 6 小时自动重做（管理员 PowerShell）
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Install -DisableAutoUpdateSetting -RemoveDesktopAIHelper -BlockPopupAdCache -RemoveCrashReporter

# 只执行一次，不装守护任务
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Apply -DisableAutoUpdateSetting -RemoveDesktopAIHelper -BlockPopupAdCache -RemoveCrashReporter

# 撤销全部改动
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Uninstall
```

演练会打印安装目录是怎么找到的、身份检查是否通过、版本号、逐项计划，最后列出所有没选的选项和它们各自的证据。执行时用和演练一样的参数。脚本可以反复执行，已经处理过的项显示 `SKIP`。

退出码：0 正常；1 有一步失败，或者 `-Uninstall` 留下了没还原的项；2 执行前就拒绝了（同时给了多个模式、没提权、没装有道、身份检查不过、版本不支持）。

### 全部选项

| 选项 | 做什么 | 证据 |
|---|---|---|
| `-DisableAutoUpdateSetting` | 在 `config.ini` 写 `AUTOUPDATE=0`，关掉软件自己的自动更新开关 | 推断 |
| `-RemoveDesktopAIHelper` | 桌面 AI 助手 `Stable\YoudaoDesktopHelper\YoudaoDesktopHelper.exe` 换成空目录，主程序有“找不到就退回原生桌面工具栏”的分支 | 推断 |
| `-BlockPopupAdCache` | 启动广告的图片缓存目录 `PopupImage` 换成只读空文件 | 推断 |
| `-RemoveCrashReporter` | 崩溃弹窗和转储上传程序 `Monitor.exe` 换成空目录；去掉它之后有道照常启动 | 推断 |
| `-RemoveInstallDaemon` | `InstallDaemon.exe` 换成空目录 | 假设 |
| `-KeepHijackSwitchesOff` | 让 `DOCRIGHTMENU`（右键菜单）、`DEFAULTREADER`（PDF 默认程序）、`WILLAUTORUN`（开机自启）、`CLIPBOARDMONITOR`（剪贴板监听）保持为 0；已经写进系统的菜单、自启项和 PDF 关联不会被删 | 推断 |
| `-DisableUserImprovement` | 写 `USERIMPROVEMENT=0`。这个版本的安装目录里没有任何文件包含这个键名，很可能没有效果 | 假设 |
| `-RemoveAcademicHostKeys` | 删掉 `com.youdao.cidian.chrome_proxy_extension` 在 Chrome（HKCU）和 Edge（HKLM）里的注册，删前先导出 | 实测 |
| `-BlockAcademicExtension` | 用 Chrome 和 Edge 的 `ExtensionInstallBlocklist` 策略拉黑学术插件 `igijnnemfbnjppjnjniogeakcidpcfkn`，出现安装项就删。策略存在期间，浏览器会显示“由你的组织管理” | 代码锚定 |
| `-RemoveInputAssistant` | 关掉输入纠错（`ENABLEINPUTERRCORRECT=0`），`YoudaoEDIT.exe` 换成空目录，别的软件里的 AI 写作帮助随之停止 | 推断 |
| `-ExitOnClose` | 写 `APPEXITWHENCLOSEMAINWND=1`，关窗口就退出；取词、快捷键和悬浮球也跟着停 | 推断 |
| `-MuteToasts` | 关掉“网易有道翻译”的 Windows 通知，托盘气泡和窗口内提示不受影响 | 实测 |
| `-HideDeskBar` | 只把 `DESKBARSETTING` 里的 `isShowDeskBar` 改成 `false`，隐藏桌面悬浮球，位置和其他子开关不动 | 推断 |
| `-BlockCornerAd` | 右下角广告窗的页面 `resultui\html\corner.html` 换成空目录 | 推断 |
| `-BlockVipPopup` | 会员促销弹窗的页面 `resultui\html\ydDict\vipPopup.html` 换成空目录 | 代码锚定 |
| `-EnvSwitches` | 在 `HKCU\Environment` 把 `YDDICT_DISABLE_AUTOUPDATE`、`YDDICT_DISABLE_CRASHRPT`、`YDDICT_DISABLE_LOGIN_POPUP` 写成 1，重新登录后生效。主程序认这些名字，接受什么值没测过。`YDDICT_DISABLE_DLL_SIGN_CHECK` 永远不设 | 假设 |

改 `config.ini` 的选项（`-DisableAutoUpdateSetting` 除外）在有道运行时不动手，等它退出后再改，原因见[自动重做](#自动重做)。

### 其他参数

- `-Apply`：按演练打印的计划执行一次。
- `-Install`：执行一次，并装上守护任务，见下一节。
- `-Uninstall`：照日志撤销，见[安全与撤销](#安全与撤销)。
- `-Auto`：守护任务专用，不用手动加。`-Apply`、`-Install`、`-Uninstall`、`-Auto` 一次只能给一个。
- `-InstallRoot <目录>`：自己指定安装目录。它仍要通过身份检查：目录里必须有 `YoudaoDict.exe` 和 `YodaoDict.exe`，签名者是 `NetEase Youdao Information Technology (Beijing) Co.,Ltd.`。也可以设环境变量 `YOUDAO_DEBLOAT_ROOT`；用户数据不在默认的 `%LOCALAPPDATA%\Yodao\DeskDict` 时，设 `YOUDAO_DEBLOAT_USERDATA`。
- `-Force`：版本不在支持列表里也照样执行，不建议，见[版本支持](#版本支持)。
- `-IgnoreUninspectable <进程名>`：检查目标文件有没有被进程加载时，跳过这些读不了的进程。只对这一次运行有效，一般用不到。

默认情况下，脚本按卸载项“网易有道翻译”或者默认路径 `%LOCALAPPDATA%\youdao\dict\Application` 找到安装目录。

## 自动重做

有道会在启动和退出时重写 `config.ini`，清理软件可能删掉空的占位目录，同版本重装会把文件放回来。`-Install` 就是为这些情况准备的：

1. 先执行一次 `-Apply`。有失败就不装任务，说明原因，退出码 1。
2. 把脚本和这次用的选项复制到 `%ProgramData%\AppDebloat\youdao`（只有管理员能改），脚本存为 `YoudaoDebloat.ps1`，选项存为 `options.json`。
3. 注册计划任务 `YoudaoDebloat-Watch`：每次登录时和每 6 小时，以你的身份、最高权限、无窗口地跑一次 `-Auto`。

`-Auto` 就是用保存的选项、带日志的 `-Apply`。什么都没变时全部是 `SKIP`；哪一项被还原了，它就重做哪一项；之前放的占位被删掉了，只要上级目录还在，它会照日志重建。每次运行的完整输出在 `auto.log`，每次一行的摘要在 `history.log`，都在 `%ProgramData%\AppDebloat\youdao`。

改 `config.ini` 的选项（`-DisableAutoUpdateSetting` 除外）要等有道退出才动手，因为有道退出时会把内存里的设置整份写回文件。有道关窗口后默认留在托盘里，所以这些改动会落在下一次碰上有道没在运行的时候，比如登录时那一次（有道默认不开机自启）。

有道的版本变了，`-Auto` 一项都不改，在 `history.log` 里记一行 `REFUSED`，退出码 2。

脚本本身不会从网上自动更新，因为让一个管理员权限的任务执行网上下载的代码风险太大。新版本发布后，下载下来重新跑一次 `-Install` 即可。

## 版本支持

脚本只认 11.3.24.0。版本号从 `YoudaoDict.exe` 的文件版本读，读不到时看版本目录名。遇到别的版本：

- 演练照常打印计划，同时警告计划可能已经过时。
- `-Apply` 和 `-Install` 拒绝执行，什么都不改，退出码 2。
- 守护任务什么都不改，在 `history.log` 里记 `REFUSED`。
- `-Force` 能强行执行。但新版本里的文件、开关和启动方式都可能变了，不建议。

有道换了版本，正确的做法是重新分析：用 [app-debloat](https://github.com/SanJerry007/app-debloat) 这个 Claude Code 技能对新版本重跑一遍分析，生成新的清单和脚本。

## 安全与撤销

- 不改任何二进制，所有文件的签名保持原样。不动服务，不加 IFEO、hosts 或防火墙规则。
- 每项改动之前，先把原来的状态和要写入的状态记进日志 `%ProgramData%\AppDebloat\youdao\journal.jsonl`。
- 被替换的文件和目录先复制到同一目录下的 `backup`（文件核对哈希，目录核对文件数）。删除的注册表项先用 `reg export` 导出到 `regkeys`。
- `config.ini` 只在原地改单个键，或者 JSON 值里的单个成员，从不替换、不加锁。
- 核心文件（主程序、CEF、取词、OCR、安装器、词典数据）在保护清单里，脚本不会碰。
- 某个目标文件还被运行中的程序加载着时，这一项推迟执行并给出提示。

撤销：

1. 从托盘退出有道。
2. 在管理员 PowerShell 里跑 `-Uninstall`。用下载的那份，或者 `%ProgramData%\AppDebloat\youdao\YoudaoDebloat.ps1`，效果一样。
3. 它照日志倒序还原，只在当前状态仍是脚本写入的状态时才恢复原样。你后来在有道里自己改过的设置会标为 `CONFLICT`，保持不动。有 `WARN`、`CONFLICT` 或失败时，日志和状态目录都保留，退出码 1，按提示处理完再跑一次。
4. 全部还原干净后，它删掉计划任务和 `%ProgramData%\AppDebloat\youdao`。
5. 还是不对劲，就用官方安装包覆盖安装。

## 常见问题

**有道翻译怎么去广告？** 启动广告的图片缓存、右下角广告窗和会员促销弹窗，分别用 `-BlockPopupAdCache`、`-BlockCornerAd`、`-BlockVipPopup` 拦。主窗口里的文字广告、AI 入口和会员特惠是服务器推的网页内容，脚本拦不住，见[拦不住的部分](#拦不住的部分)。

**怎么关闭有道的自动更新？** 默认就会把更新器的下载目录 `%LOCALAPPDATA%\Yodao\DeskDict\updaters` 换成只读空文件，更新器下载不下来。再加 `-DisableAutoUpdateSetting`，把软件自己的更新开关也关掉。

**右键菜单里的“使用有道翻译”怎么去掉？** 在 设置 > 基本 > 文档翻译 里取消勾选。`-KeepHijackSwitchesOff` 只保证这个开关以后一直关着，不会删除已经写进注册表的菜单项。取消勾选后菜单还在的话，可以手动删 `HKCU\Software\Classes` 或 `HKLM\SOFTWARE\Classes` 下的 `*\shell\Youdao` 和 `Directory\shell\Youdao`。

**关了窗口，有道为什么还在后台？** 它默认最小化到托盘，主程序、CEF 子进程和取词进程加起来大约 10 个进程都留着。取消勾选 设置 > 基本 > 窗口关闭时最小化到系统托盘，或者加 `-ExitOnClose`。代价是关窗后取词和快捷键也停了。

**会不会把有道弄坏？** 脚本不改二进制，核心文件在保护清单里，每项改动都能撤销。测试机上执行之后，主窗口、CEF 子进程和取词进程都照常启动，网络连接正常。先跑一次演练，看清会改什么再执行。

**为什么大部分功能是选项？** 默认只做证据够硬的事。只靠字符串和设置文案推断出来的，或者有副作用的（浏览器显示“由你的组织管理”、关窗即退出），都留给你自己选。

**有道升级了怎么办？** 自动更新要先把更新器下到 `updaters` 目录，这条路已经被堵住。如果你自己用官方安装包装了新版本，守护任务会拒绝执行并记一行 `REFUSED`。想主动升级就先 `-Uninstall`，升级后按[版本支持](#版本支持)重新分析。

**和 sogou-ime-debloat 是什么关系？** 同一套做法：先找出真正的开关和会把东西装回来的路径，再用占位和开关拦住，不改二进制。本脚本由 app-debloat 从一份清单生成，清单就嵌在脚本开头的 `$ManifestJson` 里。

搜索关键词：有道翻译 去广告、有道词典 去广告、有道词典 精简、有道翻译 纯净版、有道翻译 关闭自动更新、有道 弹窗 广告、有道 右键菜单 删除、有道 托盘 后台、YoudaoDict、YoudaoDictUpt、YoudaoEDIT、YoudaoDesktopHelper、Youdao Dictionary debloat、Youdao Translate remove ads、disable auto update。

## 相关项目

- [sogou-ime-debloat](https://github.com/SanJerry007/sogou-ime-debloat)：Windows 版搜狗输入法的同类脚本。
- [app-debloat](https://github.com/SanJerry007/app-debloat)：生成本脚本的 Claude Code 技能，可以对新版本或者别的软件重跑分析。

## 说明

- 本项目与网易有道无关。脚本只修改你自己电脑上已安装的软件。
- 仓库里不带有道的任何文件。
- 仅供在自己的电脑上个人使用。
- 风险自负。

---

## English Summary

A PowerShell script that blocks the background updater and the academic-accelerator browser host of NetEase Youdao Translate (网易有道翻译, formerly Youdao Dictionary) 11.3.24.0 on Windows. On request it also blocks the startup ad image cache, the corner ad window, the VIP upsell popup, the desktop AI helper, the input assistant that follows the focused editor in other apps, the crash reporter, tray residency, toasts and the desktop floating ball. It patches no binary: it replaces files with same-named empty folders and folders with read-only empty files, edits single keys of the app's own `config.ini` in place, and writes a few registry values and browser policies. Every change is journaled and backed up first under `%ProgramData%\AppDebloat\youdao`, and `-Uninstall` replays the journal in reverse, restoring only what is still in the state the script wrote.

Run `YoudaoDebloat.ps1` without a mode switch for a dry run. Then quit Youdao from its tray icon and run `-Install` (or a one-off `-Apply`) from an elevated PowerShell under your own account, since part of the change lands in HKCU and in your `%LOCALAPPDATA%`. The recommended line is `-Install -DisableAutoUpdateSetting -RemoveDesktopAIHelper -BlockPopupAdCache -RemoveCrashReporter`. `-Install` copies the script to the admin-only state folder and registers the task `YoudaoDebloat-Watch`, which re-applies the blocks at every logon and every 6 hours. Only version 11.3.24.0 is supported; other versions are refused, and a new version needs a fresh analysis with the [app-debloat](https://github.com/SanJerry007/app-debloat) skill. Server-pushed content inside the main window (AI tabs, member offers, the text ad strip) cannot be blocked locally. Dictionary lookup, translation, word grab, screenshot OCR and document translation stay. Not affiliated with NetEase Youdao.
