# youdao-translate-debloat

一个脚本给 Windows 版网易有道翻译（原有道词典）做减法：只留查词和翻译，自动更新、广告（包括主窗口里的）、会员推广、AI 外挂和它对系统的改动默认全拦。 Debloat NetEase Youdao Translate (formerly Youdao Dictionary) on Windows: keep lookup and translation, block the updater, ads (in-window ones included), VIP promos, AI add-ons and its changes to the system by default, with no program file changed.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#用法)
[![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=flat)](#用法)
[![Tested: Youdao 11.3.24.0](https://img.shields.io/badge/Tested-Youdao%2011.3.24.0-green?style=flat)](docs/how-it-works.md)
[![Version 1.1.0](https://img.shields.io/badge/Version-1.1.0-blue?style=flat)](CHANGELOG.md)
[![Engine 1.7.0](https://img.shields.io/badge/Engine-app--debloat%201.7.0-blue?style=flat)](https://github.com/SanJerry007/app-debloat)
[![Program files unchanged](https://img.shields.io/badge/Program%20files-unchanged-green?style=flat)](docs/how-it-works.md)
[![Auto re-apply](https://img.shields.io/badge/Auto%20re--apply-logon%20%2B%20every%206h-green?style=flat)](#自动重做)
[![Release](https://img.shields.io/github/v/release/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/releases)
[![Languages](https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87%20%2F%20EN-blue?style=flat)](#english-summary)
[![Last commit](https://img.shields.io/github/last-commit/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/commits)
[![Stars](https://img.shields.io/github/stars/SanJerry007/youdao-translate-debloat?style=flat)](https://github.com/SanJerry007/youdao-translate-debloat/stargazers)

[中文](#youdao-translate-debloat) | [English](#english-summary)

---

给 Windows 版网易有道翻译做减法，只留翻译本身：查词、文本翻译、截图翻译、取词划词、文档翻译，还有单词本和设置。其余的默认全拦，包括后台更新、广告和会员弹窗、主窗口里的会员特惠按钮、角标和 AI 入口、左侧栏的同传转写和知识宝库两个标签、崩溃和使用数据上报，也包括有道往系统里加的东西：右键菜单、PDF 默认程序、开机自启、剪贴板监听、关窗后的托盘常驻、浏览器里的学术加速和系统通知。想留下哪一样，加对应的 `-Keep...` 开关就行。

不改任何程序文件。做法是用同名占位堵住程序和下载目录（文件换成空目录，目录换成只读空文件，广告页面换成只读空页面），在有道自己的 `config.ini` 里原地改开关，再加几条注册表项和浏览器策略。主窗口里的广告和推广画在有道自己的界面文件里，脚本就在你的电脑上改这些文件：往三个样式表末尾追加隐藏规则，在两份界面布局 XML 里改几个属性。每一步都先记日志、先备份，`-Uninstall` 能照日志还原。启动链、开关位置和测试记录见 [docs/how-it-works.md](docs/how-it-works.md)。

只支持 11.3.24.0 这一个版本，其他版本会被拒绝执行，见[版本支持](#版本支持)。

## 会去掉什么

下表每一项都默认执行。最后一列是能把它留下的开关，写着“无”的没有保留开关。

| 功能 | 怎么处理 | 想保留就加 |
|---|---|---|
| 自动更新（后台把更新器 `YoudaoDictUpt.exe` 下到 `updaters` 目录，下次启动时换掉程序） | `%LOCALAPPDATA%\Yodao\DeskDict\updaters` 换成只读空文件，目录不存在也先占上 | 无 |
| 软件自己的自动更新开关 | `config.ini` 写 `AUTOUPDATE=0` | 无 |
| `InstallDaemon.exe`（从字符串看会下载 `profile.ini` 并运行 `setup.exe`，没见它运行过） | 换成空目录 | 无 |
| 启动广告的图片缓存 | `PopupImage` 目录换成只读空文件 | 无 |
| 右下角广告窗 | 页面 `resultui\html\corner.html` 换成只读空页面 | 无 |
| 会员促销弹窗 | 页面 `resultui\html\ydDict\vipPopup.html` 换成只读空页面 | 无 |
| 主窗口里的广告、会员推广、角标、AI 入口，以及同传转写和知识宝库两个标签 | 改有道自己的样式表和界面布局，逐项见下一节 | AI 入口可用 `-KeepInWindowAI` 留下，两个标签可用 `-KeepFeatureTabs` 留下，其余无 |
| Windows 系统通知 | 关掉“网易有道翻译”的通知，托盘气泡和窗口内提示不受影响 | 无 |
| 崩溃弹窗和崩溃转储上传 `Monitor.exe` | 换成空目录 | 无 |
| 用户体验改进计划开关 | 写 `USERIMPROVEMENT=0`（这个版本的安装目录里没有任何文件包含这个键名，很可能没有效果） | 无 |
| 桌面 AI 助手 `YoudaoDesktopHelper.exe` | 换成空目录，主程序里有“找不到就退回原生桌面工具栏”的分支 | `-KeepDesktopAIHelper` |
| 输入纠错助手 `YoudaoEDIT.exe`（跟着微信、飞书、Outlook、Teams、WPS 和浏览器里的输入框走，能往里打字） | 关掉 `ENABLEINPUTERRCORRECT`，程序换成空目录 | `-KeepInputAssistant` |
| 学术加速：浏览器宿主 `YoudaoAcademic.exe`、它在 Chrome（HKCU）和 Edge（HKLM）里的注册、往 Edge 里静默安装的学术插件 | 宿主换成空目录；注册先导出再删除；插件用浏览器策略 `ExtensionInstallBlocklist` 拉黑 | `-KeepAcademicExtension` |
| 所有文件和文件夹右键菜单里的“使用有道翻译” | `DOCRIGHTMENU` 保持为 0 | `-KeepContextMenu` |
| 把自己设成 PDF 默认程序，并防止被别的软件改回去 | `DEFAULTREADER` 保持为 0 | `-KeepPdfDefault` |
| 开机自启 | `WILLAUTORUN` 保持为 0 | `-KeepAutostart` |
| 剪贴板监听（读所有软件里复制的内容） | `CLIPBOARDMONITOR` 保持为 0 | `-KeepClipboardMonitor` |
| 关窗口后托盘里还留着约 10 个进程 | 写 `APPEXITWHENCLOSEMAINWND=1`，关窗即退出 | `-KeepTrayResidency` |

规则只有一条：不在核心功能里的东西，默认就拦。证据级别现在只决定这项拦截怎么验证、计划里怎么标注。只靠推断或假设的拦截，要先在测试机上和其他拦截一起打开，执行后测一次核心功能，重启后再测一次：真的查一个词，截一张图翻译，在别的软件里划一次词，再看文档翻译的拖放区还在不在。两次都正常，才进默认。证据怎么分级见 [docs/how-it-works.md](docs/how-it-works.md#证据分级)。

还有几项没过这一关，或者改动面太大，仍是要手动加的选项，见[仍是选项的几项](#仍是选项的几项)。

## 主窗口里的广告

主窗口里的广告、会员推广、AI 入口和翻译以外的功能标签，一部分画在原生皮肤里（`skins` 目录下的布局 XML），一部分画在网页界面里（`resultui\html` 下的样式表和脚本）。内容大多由服务器下发，有道又没留开关，从外面拦不到，只能改界面文件本身。

最后一列是 1.1.0 在一台真实电脑上执行后的结果。“屏幕上已确认”是执行后打开主窗口亲眼看到它没了；“已改，还没看到”是文件已经改好，但那一处要查词、翻译、悬停或者额度用完才出现，这次没触发，所以还没在屏幕上看过。

| 位置 | 是什么 | 怎么去掉 | 默认还是选项 | 实机结果 |
|---|---|---|---|---|
| 左侧栏账号卡片 | “会员特惠”按钮，宽、窄两种侧栏各一个 | `skins\main_layout.xml` 里给 `VipInfo` 和 `VipInfoShink` 加上 `Visible="False"` | 默认 | 屏幕上已确认 |
| 左侧栏“同传转写”和“知识宝库” | 两个功能标签，同传和知识库都不在翻译核心里 | 同一个文件，给 `TongchuanTab`、`NotebookTab` 和它后面的间隔 `NotebookTabSpace` 加上 `Visible="False"`；只藏标签，页面文件不动 | 默认，`-KeepFeatureTabs` 可留 | 屏幕上已确认 |
| “知识宝库”标签上 | NEW 角标 | 同一个文件，去掉 `NotebookTab` 的 `IconNotify`；加了 `-KeepFeatureTabs`、标签留着时也不显示 | 默认 | 标签已藏，看不到；加 `-KeepFeatureTabs` 时的样子还没看 |
| “同传转写”标签上 | 小红点 | 同一个文件，去掉 `TongchuanTab` 的 `IconNotify` 和 `IconNotifyGray`；单词本复习提醒用的也是这个红点，那边不动 | 默认 | 同上 |
| 首页底部 | AIBox工具箱、AI写作、论文工具、降重降AI 这一排入口 | `resultui\html\css\237.css` 末尾追加规则，隐藏 `.more-entrance-panel` | 默认 | 屏幕上已确认 |
| 输入框的字数统计旁 | 快到字数上限时出现的“SVIP可翻译1万字符” | 同一个样式表，隐藏 `.showNums-vip-tips`，字数统计照常显示 | 默认 | 已改，还没看到 |
| 首页右上角 | AI助手 按钮 | 同一个样式表，隐藏 `.icon-AI` | 默认，`-KeepInWindowAI` 可留 | 屏幕上已确认 |
| 翻译结果下方 | AI 工具条：译文润色、论文去重、内容扩写 | 同一个样式表，隐藏 `.ai-toolbar-container` | 默认，`-KeepInWindowAI` 可留 | 已改，还没看到（这次没做翻译） |
| AI 模型的“高级”上 | 悬停时弹出的“SVIP无限畅享”气泡 | `resultui\html\css\1038.css`，隐藏 `.vip-tips`，标准和高级两个模型照常可选 | 默认 | 已改，还没看到；模型选择还在 |
| 查词结果下方 | 标着“广告”的图文广告 | `resultui\html\css\4441.css`，隐藏 `.promo-ad`；加 `-BlockAdHosts` 时，再在 hosts 里屏蔽只有广告 SDK 用的 `gorgon.youdao.com` 和 `conv.youdao.com` | 样式默认，hosts 是选项 | 样式和 hosts 都已改，还没看到（这次没查词） |
| 屏幕右下角 | 角落广告窗 | `corner.html` 换成只读空页面 | 默认 | 已改，测试中没出现过 |
| 账号卡片悬停 | 会员提示卡 | `vipPopup.html` 换成只读空页面；“会员特惠”按钮藏起来后，悬停的位置也没了 | 默认 | 已改，还没看到 |
| 看不见的 AIBox 窗口 | 每次启动都在后台加载一次 AIBox 网页 | `skins\ai_stroke_wnd_layout.xml` 里把起始页改成 `about:blank` | 选项 `-BlockAIBoxPreload` | 选项，还没测 |

每条隐藏规则只对准要去掉的那个组件。执行后主窗口照常打开，输入框、AI 模型选择、文档翻译拖放区，以及截图翻译、取词、划词这几个入口都在原处。

改这些文件时守着两条线：不解锁任何会员或付费功能，也不改有道发往支付、收银、授权和登录接口的任何内容；仓库里不放任何改过的有道文件，每处改动都由脚本在你自己的电脑上，对着它找到的原版现做。脚本只认分析过的 11.3.24.0 原版：文件的 SHA-256 对不上就报 `FAIL`，一个字节都不写。改前把原来的字节备份下来，`-Uninstall` 逐字节还原。这一版只改了上面这几个样式表和布局文件，没有动脚本包、程序文件和任何存着的哈希值。

主窗口里还剩几处没去掉，原因见[拦不住的部分](#拦不住的部分)。

## 用 Keep 开关留下功能

每个 Keep 开关只留一样功能，跳过默认拦截里对应的那几项。

| 开关 | 留下什么 | 跳过的默认拦截 |
|---|---|---|
| `-KeepTrayResidency` | 有道设置里的“窗口关闭时最小化到系统托盘”，默认是勾上的：关窗后留在托盘，取词、快捷键和悬浮球照常工作 | 关窗即退出 |
| `-KeepAutostart` | 有道设置里的“开机时自动启动”，你勾了就生效 | `WILLAUTORUN` 保持为 0 |
| `-KeepContextMenu` | 有道设置里的右键菜单“使用有道翻译”，你勾了就生效 | `DOCRIGHTMENU` 保持为 0 |
| `-KeepPdfDefault` | 有道设置里的“设为 PDF 默认阅读器”，你勾了就生效 | `DEFAULTREADER` 保持为 0 |
| `-KeepClipboardMonitor` | 有道的剪贴板监听，用来翻译复制的文字 | `CLIPBOARDMONITOR` 保持为 0 |
| `-KeepDesktopAIHelper` | 桌面 AI 助手 | 助手程序换成空目录 |
| `-KeepInputAssistant` | 别的软件里的输入纠错和 AI 写作帮助 | 关掉输入纠错开关，`YoudaoEDIT.exe` 换成空目录 |
| `-KeepAcademicExtension` | Chrome 和 Edge 里的学术加速，浏览器也就不会显示“由你的组织管理” | 宿主占位、删注册、策略拉黑 |
| `-KeepInWindowAI` | 主窗口里的 AI助手 按钮和翻译结果下的 AI 工具条 | 样式表里隐藏这两处的规则 |
| `-KeepFeatureTabs` | 左侧栏的“同传转写”和“知识宝库”两个标签，NEW 角标和小红点照样去掉 | 布局文件里藏起这两个标签和一个间隔的三处改动 |

开机自启、右键菜单、PDF 默认程序和剪贴板监听这四个开关，脚本只是不再把设置改回 0，功能开不开还得你自己去有道设置里定。加 `-KeepTrayResidency` 也是这样：脚本不再写 `APPEXITWHENCLOSEMAINWND=1`，关窗后留不留在托盘，按有道里那项设置来；你以前取消过勾选的话，关窗照样会退出。剪贴板监听在设置的哪一页还没确认，可能在取词划词那页。

Keep 开关只让脚本跳过对应的拦截，已经做过的改动不会因此撤销。已经执行过、又想要回某个功能，先 `-Uninstall`，再带上 Keep 开关重新 `-Install`。

## 副作用

有四项默认拦截会影响平时的用法，执行前先看一下：

- **关窗即退出。** 关掉主窗口，有道就整个退出，取词、快捷键和悬浮球都跟着停，直到下次打开。想关着窗口取词，就把窗口最小化，别点关闭；或者加 `-KeepTrayResidency`，把“窗口关闭时最小化到系统托盘”这项设置交还给你，有道默认是勾上的。
- **浏览器显示“由你的组织管理”。** 拉黑学术插件用的是 Chrome 和 Edge 的策略，只要这条策略在，浏览器的菜单和设置页里就会出现这句话。策略里只写了有道学术插件这一个 ID，别的扩展不受影响。不想看到它就加 `-KeepAcademicExtension`，学术加速会一起留下。
- **主窗口里打不开 AI 助手了。** AI助手 按钮默认藏起来，AI 助手面板也就没法从主窗口打开。要用它就加 `-KeepInWindowAI`，按钮和翻译结果下的 AI 工具条都会留下，广告和会员推广照样藏着。
- **左侧栏少了“同传转写”和“知识宝库”。** 同传和知识库都不在翻译核心里，两个标签默认藏起来，从主窗口就进不去了。要用就加 `-KeepFeatureTabs`，两个标签会留下，NEW 角标和小红点照样去掉。藏掉以后，“AI翻译”和“单词本”之间的空隙比别处宽 6 像素：同传转写后面那个间隔没有名字，脚本没法单独找到它。

另外，学术加速的宿主和注册去掉之后，浏览器里已经装着的有道学术插件就连不上本地程序了。

1.0.0 把会员促销弹窗的页面换成了空目录，而这个平时藏着的窗口每次启动都会加载一次页面，鼠标停在账号卡片上时就可能显示一个空的目录列表。这一版换成了只读空页面，不会再出现。

## 会保留什么

- 查词和翻译的主窗口：`YoudaoDict.exe`、`YodaoDict.exe`、CEF 子进程 `YoudaoDictHelper.exe`、`libcef.dll`、`resources.pak`。
- 取词划词：`YoudaoEH.exe`、`TextExtractorImpl32.dll`、`TextExtractorImpl64.dll`。取词开着时，它会把钩子 DLL 挂进鼠标下面的程序，这是取词本身的工作方式。
- 截图翻译和 OCR：`YdScreenCapture.exe`、`YoudaoOcr.exe`、`youdao_ocr_lib.dll`。
- 文档翻译：主窗口的拖放区，以及 `officeaddin` 目录（Office 里的文档翻译可能要用它）。
- 安装器 `YoudaoDictInstaller.exe`：卸载要用它；没有待装的更新、也没在设置里打开右键菜单、PDF 默认程序或浏览器插件时，它不运行。
- 词典数据 `%LOCALAPPDATA%\Yodao\DeskDict\Dictionary` 和配置文件 `config.ini`。脚本只在原地改个别键，从不替换或锁住这个文件。
- 角色不明、测试中也从没运行过的程序：`YoudaoCookieAssist.exe`、`YoudaoProxyServer.exe`、`YdAcademicAccProxy32.dll`、`InstallHelper.exe`。证明不了安全的就不动。
- 机器级的 `yddict:` 协议：网页登录和文档上传可能要靠它跳回客户端。
- 登录入口（侧栏头像）和设置里的会员页面。侧栏的“会员特惠”按钮会藏起来。
- 广告和推广旁边的核心界面：输入框和字数统计、AI 模型的“标准/高级”选择、文档翻译拖放区、查词结果。

代价：更新器被拦住，也就收不到有道的安全更新和新功能。想升级时先 `-Uninstall`，升级后的版本要重新分析，见[版本支持](#版本支持)。

## 拦不住的部分

**主窗口里剩下的几处。**

- 左侧的“视频翻译”标签：它也不在翻译核心里，本该和同传转写、知识宝库一起藏掉。但界面文件里它本来就设成隐藏，是程序运行时按服务器开关把它打开的，改界面文件留不住，所以没有动它。
- 标题栏的“新版本”按钮：有更新可装时由程序打开，改界面文件同样留不住。更新器已经拦了。
- 文档翻译拖放区上那行“AI文档翻译·问答速读”：服务器下发的文字，长在文档翻译里面，不动。
- 免费次数用完后的提示框，以及会员购买窗口：要等额度用完或者你点了才出现，藏掉也不会多给次数，留着。
- 登录提醒弹窗：只有 `-EnvSwitches` 里的 `YDDICT_DISABLE_LOGIN_POPUP` 对着它，效果没测过，测试机上也从没弹出来过。
- `config.db` 里还存着一条文字广告的地址，11.3.24.0 的安装目录里没有任何文件读它，所以这一版不会显示。

`api-overmind.youdao.com` 和 `dict.youdao.com` 同时下发界面必需的配置和查词结果，别拦。开着系统代理（比如 Clash 的系统代理模式）时，hosts 不起作用，想断广告请求，就在代理里把 `gorgon.youdao.com` 和 `conv.youdao.com` 设成拒绝。

**遥测和设备指纹。** 网页界面里打包了 FingerprintJS（会访问 `m1.openfpcdn.io`），主程序会读网卡和 TCP 连接表这类设备信息，界面操作通过 rlog 上报。这些都在程序本体或打包的网页里，脚本碰不到，只能在代理层处理。

**服务器开关。** 强制更新（`forceUpdate`、`force_update_switch_url`）和开发者调试端口的白名单（`cdpConditionIdWhiteList`）都由服务器决定。更新器的下载目录被占住后，强制更新也下载不了更新器。

**网易云音乐的推广入口。** 写在主程序里，没有能单独关掉的地方。

**要在软件里自己关的设置。** `config.ini` 是明文，脚本能改。但有道运行时把设置放在内存里，退出时整份写回，所以脚本只能趁它关着时改，而且有的开关改了也留不住。下面这些请你自己在有道里设：

- 设置 > 桌面工具栏 > 在桌面常驻悬浮球快速唤起：不要悬浮球就不勾。测试中脚本把 `isShowDeskBar` 改成 `false` 后，有道一退出又写回了 `true`，这一项只能在设置里关。
- 设置 > 文档翻译 > 插件设置 > 启用office插件：不在 Word、Excel、PowerPoint 里翻译就不勾。脚本不碰这一项，因为配置里哪个值代表“关”还没确认。
- 设置 > 基本 > 文档翻译 > 把“使用有道翻译”添加到鼠标右键菜单、设置 > 文档翻译 > 默认阅读设置、设置 > 基本 > 启动 > 开机时自动启动：保持不勾。脚本默认会把这三个开关改回 0，但有道以前已经写进系统的菜单项、自启项和 PDF 关联，它不会删。你以前勾过的话，先在有道里取消勾选，让有道自己撤掉。

重装有道或者换了新的用户配置后，这些开关会回到默认值，记得再看一遍。

**Windows 的定位权限。** 有道主程序用过系统定位。Windows 只给所有桌面应用一个总开关：设置 > 隐私和安全性 > 位置 > 允许桌面应用访问你的位置，没法只关有道。

## 用法

需要 Windows PowerShell 5.1 或更新的版本。演练不需要管理员；`-Apply`、`-Install`、`-Uninstall` 要在管理员 PowerShell 里跑，而且要用你平时登录的账号提权：有道装在当前用户的 `%LOCALAPPDATA%` 下，一部分改动写在 HKCU，换一个管理员账号提权，就改到那个账号的配置里去了。

从 [Releases](https://github.com/SanJerry007/youdao-translate-debloat/releases) 下载 `YoudaoDebloat.ps1`，或者克隆本仓库。执行前先从托盘图标退出有道（右键托盘图标 > 退出）。

```powershell
# 先演练，只列出会改什么，什么都不动（普通 PowerShell 即可）
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1

# 推荐：执行全部默认拦截，并在登录时和每 6 小时自动重做（管理员 PowerShell）
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Install

# 想留下托盘常驻和浏览器里的学术加速，就加上对应的 Keep 开关
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Install -KeepTrayResidency -KeepAcademicExtension

# 主窗口里想留着 AI助手、AI 工具条和同传转写、知识宝库两个标签
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Install -KeepInWindowAI -KeepFeatureTabs

# 连广告请求也一起断：在 hosts 里屏蔽两个广告域名，对所有程序生效
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Install -BlockAdHosts

# 只执行一次，不装守护任务
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Apply

# 撤销全部改动
powershell -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Uninstall
```

演练会打印安装目录是怎么找到的、身份检查是否通过、版本号和逐项计划，最后列出你没加的开关：每个 Keep 开关会留下哪几项，每个选项会多做什么，连同各自的证据。执行时用和演练一样的参数。脚本可以反复执行，已经处理过的项显示 `SKIP`。

退出码：0 正常；1 有一步失败，或者 `-Uninstall` 留下了没还原的项；2 执行前就拒绝了（同时给了多个模式、没提权、没装有道、身份检查不过、版本不支持）。

改 `config.ini` 的拦截（`AUTOUPDATE` 除外）在有道运行时不动手，等它退出后再改，原因见[自动重做](#自动重做)。

### 仍是选项的几项

| 选项 | 做什么 | 为什么不默认 |
|---|---|---|
| `-HideDeskBar` | 只把 `DESKBARSETTING` 里的 `isShowDeskBar` 改成 `false`，想藏起桌面悬浮球，位置和其他子开关不动 | 测试中有道退出时把它写回了 `true`，改动留不住。要关悬浮球，请直接在有道设置里关 |
| `-EnvSwitches` | 在 `HKCU\Environment` 把 `YDDICT_DISABLE_AUTOUPDATE`、`YDDICT_DISABLE_CRASHRPT`、`YDDICT_DISABLE_LOGIN_POPUP` 写成 1。`YDDICT_DISABLE_DLL_SIGN_CHECK` 永远不设 | 主程序认这些名字，接受什么值没测过；用户环境变量要重新登录后启动的程序才读得到，测试时它们还没进有道的进程 |
| `-BlockAdHosts` | 在 hosts 文件里加一段带标记的记录，把 `gorgon.youdao.com`（广告请求和曝光）和 `conv.youdao.com`（转化上报）指向 `0.0.0.0` 和 `::`。整个安装目录里只有打包的广告 SDK 用这两个域名 | 改 hosts 容易被安全软件报警，而且对整台电脑生效，浏览器里的有道广告也会一起没了。开着系统代理时它不起作用。查词结果下的广告不加这个选项也已经藏起来，它多做的是把广告请求也断掉 |
| `-BlockAIBoxPreload` | 把隐藏的 AIBox 窗口的起始页改成 `about:blank`，它就不再在每次启动时加载远程的 AIBox 网页 | 改了以后划词还正不正常，还没测过；AIBox 的 AI 功能也会跟着停掉 |

1.0.0 里的其他选项（`-DisableAutoUpdateSetting`、`-ExitOnClose`、`-BlockAcademicExtension` 等）现在都是默认，这些开关名已经删掉，再传会被 PowerShell 直接拒绝，脚本什么都不做。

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
2. 把脚本和这次用的开关复制到 `%ProgramData%\AppDebloat\youdao`（只有管理员能改），脚本存为 `YoudaoDebloat.ps1`，开关存为 `options.json`。
3. 注册计划任务 `YoudaoDebloat-Watch`：每次登录时和每 6 小时，以你的身份、最高权限、无窗口地跑一次 `-Auto`。

`-Auto` 就是用保存的开关、带日志的 `-Apply`。什么都没变时全部是 `SKIP`；哪一项被还原了，它就重做哪一项；之前放的占位被删掉了，只要上级目录还在，它会照日志重建。每次运行的完整输出在 `auto.log`，每次一行的摘要在 `history.log`，都在 `%ProgramData%\AppDebloat\youdao`。

改 `config.ini` 的拦截（`AUTOUPDATE` 除外）要等有道退出才动手，因为有道退出时会把内存里的设置整份写回文件。默认关窗即退出，关掉窗口之后的下一次守护任务就能补上。加了 `-KeepTrayResidency` 的话，有道关窗后还挂在托盘里，这些改动要等到下一次碰上有道没在运行的时候，比如登录时那一次（有道默认不开机自启）。

有道的版本变了，`-Auto` 一项都不改，在 `history.log` 里记一行 `REFUSED`，退出码 2。

脚本本身不会从网上自动更新，因为让一个管理员权限的任务执行网上下载的代码风险太大。新版本发布后，下载下来重新跑一次 `-Install` 即可。从 1.0.0 升级时，新的 `-Install` 会按新的默认执行，并用这次的开关覆盖原来保存的选项。

## 版本支持

脚本只认 11.3.24.0。版本号从 `YoudaoDict.exe` 的文件版本读，读不到时看版本目录名。遇到别的版本：

- 演练照常打印计划，同时警告计划可能已经过时。
- `-Apply` 和 `-Install` 拒绝执行，什么都不改，退出码 2。
- 守护任务什么都不改，在 `history.log` 里记 `REFUSED`。
- `-Force` 能强行执行。但新版本里的文件、开关和启动方式都可能变了，不建议。

有道换了版本，正确的做法是重新分析：用 [app-debloat](https://github.com/SanJerry007/app-debloat) 这个 Claude Code 技能对新版本重跑一遍分析，生成新的清单和脚本。

## 安全与撤销

- 不改任何程序文件，签名都保持原样。改的有道文件只有三个样式表、两份界面布局 XML 和两个换成空页面的广告页，见[主窗口里的广告](#主窗口里的广告)。改之前核对 SHA-256，只改分析过的原版，原来的字节先备份。
- 改界面文件只为去广告：不解锁会员或付费功能，不碰发往支付、收银、授权和登录接口的内容。仓库里不放任何改过的有道文件。
- 不动服务，不加 IFEO 或防火墙规则。hosts 只在加了 `-BlockAdHosts` 时改，只写两个广告域名，撤销时原样删掉。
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

**有道翻译怎么去广告？** 启动广告的图片缓存、右下角广告窗和会员促销弹窗都默认拦掉。主窗口里的查词结果广告、底部那排 AI 和会员入口、“会员特惠”按钮、NEW 角标和小红点，也默认藏起来，做法是改有道自己的样式表和界面布局，见[主窗口里的广告](#主窗口里的广告)。想连广告请求一起断，加 `-BlockAdHosts`。剩下没去掉的几处见[拦不住的部分](#拦不住的部分)。

**怎么关闭有道的自动更新？** 默认就会把更新器的下载目录 `%LOCALAPPDATA%\Yodao\DeskDict\updaters` 换成只读空文件，更新器下载不下来；软件自己的更新开关 `AUTOUPDATE` 也一并关掉。

**为什么现在几乎全是默认？** 这个脚本只为翻译服务，不在核心功能里的东西默认就拦，想留哪样再用 Keep 开关要回来。只靠推断的拦截，要先在测试机上和其他拦截一起跑过，执行后和重启后都确认核心功能没坏，才进默认；还没过这一关的 `-HideDeskBar`、`-EnvSwitches` 和 `-BlockAIBoxPreload` 仍是选项；`-BlockAdHosts` 要改 hosts，也只做选项。

**浏览器为什么显示“由你的组织管理”？** 脚本用 Chrome 和 Edge 的策略拉黑了有道学术插件，浏览器看到策略就会这样提示。策略只针对这一个扩展。不想要这个提示，先 `-Uninstall`，再加 `-KeepAcademicExtension` 重新 `-Install`。

**关了窗口，有道怎么就退出了？** 有道原本关窗后最小化到托盘，主程序、CEF 子进程和取词进程加起来大约 10 个进程都留着。脚本默认改成关窗即退出，代价是关窗后取词和快捷键也停了。想留在托盘，加 `-KeepTrayResidency`；平时也可以只最小化窗口。

**右键菜单里的“使用有道翻译”怎么去掉？** 在 设置 > 基本 > 文档翻译 里取消勾选。脚本默认让这个开关一直保持关闭，但不会删除已经写进注册表的菜单项。取消勾选后菜单还在的话，可以手动删 `HKCU\Software\Classes` 或 `HKLM\SOFTWARE\Classes` 下的 `*\shell\Youdao` 和 `Directory\shell\Youdao`。想留着这个菜单，加 `-KeepContextMenu`，再去设置里勾上。

**会不会把有道弄坏？** 脚本不改程序文件，核心文件在保护清单里，每项改动都能撤销。测试机上把 1.0.0 时的所有拦截一起打开之后，有道照常启动，主窗口完整，取词进程和 OCR 引擎都起得来，日志里没有警告或错误。1.1.0 在一台真实电脑上执行过：主窗口照常打开，会员特惠、底部那排 AI 和会员入口、AI助手 按钮、同传转写和知识宝库两个标签都没了，输入框、模型选择、文档翻译拖放区和截图翻译、取词、划词的入口都在。这次没有真的查词和翻译，所以查词结果下的广告和翻译结果下的 AI 工具条，文件改好了，屏幕上还没看过。执行后请你查一次词、截一张图翻译、划一次词，再拖一份文档进去试试。先跑一次演练，看清会改什么再执行。

**有道升级了怎么办？** 自动更新要先把更新器下到 `updaters` 目录，这条路已经被堵住。如果你自己用官方安装包装了新版本，守护任务会拒绝执行并记一行 `REFUSED`。想主动升级就先 `-Uninstall`，升级后按[版本支持](#版本支持)重新分析。

**和 sogou-ime-debloat 是什么关系？** 同一套做法：先找出真正的开关和会把东西装回来的路径，再用占位和开关拦住，不改二进制。有道多了一步：主窗口里的广告只能靠改它自己的界面文件去掉。本脚本由 app-debloat 从一份清单生成，清单就嵌在脚本开头的 `$ManifestJson` 里。

搜索关键词：有道翻译 去广告、有道翻译 会员特惠 去掉、有道词典 去广告、有道词典 精简、有道翻译 纯净版、有道翻译 关闭自动更新、有道 弹窗 广告、有道 右键菜单 删除、有道 托盘 后台、YoudaoDict、YoudaoDictUpt、YoudaoEDIT、YoudaoDesktopHelper、Youdao Dictionary debloat、Youdao Translate remove ads、disable auto update。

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

A PowerShell script that strips NetEase Youdao Translate (网易有道翻译, formerly Youdao Dictionary) 11.3.24.0 on Windows down to translation: word lookup, text translation, screenshot translation, word grab and text select, document translation, the user dictionary (wordbook) and settings. Everything else is blocked by default, including the app's changes to the system: the background updater and its own update switch, `InstallDaemon.exe`, the startup ad image cache, the corner ad and VIP upsell pages, Windows notifications, the crash reporter, the usage-improvement switch, the AI desktop helper, the input assistant that follows the focused editor in other apps, the academic accelerator's browser host, registrations and extension, the right-click menu, PDF default, autostart and clipboard monitor switches, and tray residency (closing the window exits the app).

Inside the main window it hides the 会员特惠 button, the NEW badge on 知识宝库, the red dot on 同传转写, the bottom tool row (AIBox工具箱, AI写作, 论文工具, 降重降AI), the AI助手 button, the AI toolbar under translations, the SVIP tips at the character counter and on the 高级 model, and the ad under dictionary results. It also hides the 同传转写 (live interpretation) and 知识宝库 (knowledge base) sidebar tabs themselves, since neither is part of translation. These slots are drawn by Youdao's own UI files, so the script edits them on your machine: hide rules appended to three stylesheets under `resultui\html\css` and a few attributes in two skin XML files. Two limits hold for these edits: nothing paid or VIP is unlocked and nothing the app sends to payment, cashier, license or login endpoints is changed; and no modified Youdao file is shipped, since the script edits only the analysed 11.3.24.0 originals it finds (checked by SHA-256, backed up first). The corner ad and VIP hover pages become read-only empty pages.

Keep switches bring one feature back each: `-KeepTrayResidency`, `-KeepAutostart`, `-KeepContextMenu`, `-KeepPdfDefault`, `-KeepClipboardMonitor`, `-KeepDesktopAIHelper`, `-KeepInputAssistant`, `-KeepAcademicExtension`, `-KeepInWindowAI` (the AI助手 button and the AI toolbar) and `-KeepFeatureTabs` (the 同传转写 and 知识宝库 tabs; their badges stay removed). A Keep switch skips blocks; it does not undo blocks already applied, so run `-Uninstall` first. Four side effects come with the defaults: closing the main window exits Youdao, so word grab and hotkeys stop until it is started again; Chrome and Edge show "Managed by your organization" while the extension policy (one value naming only the Youdao academic extension) is set; the AI assistant panel can no longer be opened from the main window; and live interpretation and the knowledge base can no longer be opened from the sidebar, which also leaves a 6 px wider gap between AI翻译 and 单词本. Four blocks stay opt-in options: `-HideDeskBar` (the app wrote the switch back on exit, so untick the floating ball in the app's settings instead), `-EnvSwitches` (user environment variables reach the app only after a new sign-in and have not been tested in effect), `-BlockAdHosts` (sinks `gorgon.youdao.com` and `conv.youdao.com`, the two hosts only the ad SDK uses, in the hosts file: machine-wide, may be flagged by security products, bypassed while a system proxy is on) and `-BlockAIBoxPreload` (stops the hidden AIBox page loading at every start; untested against text select). The 1.0.0 option names are gone; PowerShell rejects them and nothing runs.

It patches no program file: it replaces files with same-named empty folders and folders with read-only empty files, edits single keys of the app's own `config.ini` in place, edits the UI files listed above, and writes a few registry values and browser policies. Every change is journaled and backed up first under `%ProgramData%\AppDebloat\youdao`, and `-Uninstall` replays the journal in reverse, restoring only what is still in the state the script wrote. Run `YoudaoDebloat.ps1` without a mode switch for a dry run. Then quit Youdao from its tray icon and run `-Install` (or a one-off `-Apply`) from an elevated PowerShell under your own account, since part of the change lands in HKCU and in your `%LOCALAPPDATA%`. `-Install` copies the script to the admin-only state folder and registers the task `YoudaoDebloat-Watch`, which re-applies the blocks at every logon and every 6 hours. Only version 11.3.24.0 is supported; other versions are refused, and a new version needs a fresh analysis with the [app-debloat](https://github.com/SanJerry007/app-debloat) skill. Left in place inside the main window: the 视频翻译 tab and the 新版本 button (the app turns both on at run time, so a skin edit does not hold), the server wording on the document drop zone, the free-quota dialogs and the VIP purchase window (shown only when a quota runs out or after a click), and the login reminder, which only `-EnvSwitches` aims at. Version 1.1.0 (engine 1.7.0) was applied on a real machine: the main window renders, and the 会员特惠 button, the bottom tool row, the AI助手 button and the 同传转写 and 知识宝库 tabs are gone on screen while the query box, the model selector, the document drop zone and the screenshot translation, word grab and text select entries stay. No lookup or translation was typed, so the result page ad, the AI toolbar and the SVIP tips are edited but not yet seen on screen. The Office add-in switch stays in your hands. Not affiliated with NetEase Youdao.
