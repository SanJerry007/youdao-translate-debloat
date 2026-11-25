# 有道翻译是怎么把这些东西拉起来的

以下结论来自对 11.3.24.0 版的静态分析（导入表、字符串交叉引用、反汇编），以及在一台装好的 Windows 11 机器上的观察：进程树、文件监视、加载的模块和网络连接。函数地址（RVA）只对这个版本成立。

## 一句话版本

有道没有搜狗那种加密的全局组件开关。主窗口里的广告、AI 入口和会员推广都是 CEF 网页界面，配置由服务器下发，本地没有能单独关掉它们的开关。

本地能管的有三类：
1. 磁盘上独立的程序和目录：更新器的下载目录、桌面 AI 助手、学术加速的浏览器宿主、崩溃上报、输入助手、几个弹窗页面。
2. 用户配置 `%LOCALAPPDATA%\Yodao\DeskDict\config.ini` 里的明文开关。
3. 有道写进系统的注册项：浏览器的 native messaging 宿主、系统通知、环境变量。

会把东西装回来的主路只有一条：主程序下载更新器 `YoudaoDictUpt.exe`，由它准备好新文件，下次启动时再由安装器换掉程序。把下载目录占住，这条路就断了。

## 启动链

```
YoudaoDict.exe（主程序，x86，CEF 宿主）                              [核心]
├─ YoudaoDictHelper.exe --type=gpu/utility/renderer（8 到 10 个）     [核心，CEF]
├─ YoudaoEH.exe（x64 取词钩子宿主，主程序启动约 30 秒后起来）           [核心]
│    取词开着时，TextExtractorImpl32/64.dll 被挂进鼠标下面的程序
├─ [按需] YdScreenCapture.exe / YoudaoOcr.exe                          [核心，截图和 OCR]
├─ [推断] Stable\YoudaoDesktopHelper\YoudaoDesktopHelper.exe           桌面 AI 助手（Tauri + WebView2）
│    文件不在时主程序退回原生桌面工具栏（"not found, fallback to native deskbar"）
├─ [推断] <版本>\YoudaoEDIT.exe                                        输入纠错和 AI 输入，跟着别的软件的输入框走
│    由 ENABLEINPUTERRCORRECT / ENABLEINPUTAI 打开（"Startup EnableEditDetect"）
├─ [崩溃时] <版本>\Monitor.exe → feedback.youdao.com、guard.youdao.com  崩溃弹窗和转储上传
├─ 弹窗
│    ├─ CHomePopUpWnd：启动广告，图片缓存在 PopupImage\homepage-popup-adv_<id>.jpg
│    ├─ 右下角广告窗：resultui\html\corner.html → gorgon.youdao.com、conv.youdao.com
│    └─ VipTipWnd：会员促销，resultui\html\ydDict\vipPopup.html
├─ [检查更新] 下载 YoudaoDictUpt.exe → %LOCALAPPDATA%\Yodao\DeskDict\updaters\<时间戳>\
│    └─ YoudaoDictUpt.exe 在安装目录放好 *.new 文件和新的版本目录
│         └─ 下次启动：主程序拉起 <版本>\YoudaoDictInstaller.exe update / rundicttask
│              换掉程序文件，并改写开始菜单和桌面快捷方式的 AppUserModelID
└─ [打开某个设置时]
     ├─ YoudaoDictInstaller.exe installdoctransmenu       所有文件和文件夹的右键菜单（DOCRIGHTMENU）
     ├─ YoudaoDictInstaller.exe installpdfdefaultclient   PDF 默认程序，“并防止篡改”（DEFAULTREADER）
     ├─ YoudaoDictInstaller.exe installBrowserPlugin / updateplugins   浏览器宿主注册、Edge 外部扩展
     ├─ 主程序写 Run 键，带 -hide -autostart               开机自启（WILLAUTORUN）
     └─ 主程序加入剪贴板查看器链                           读所有软件里复制的内容（CLIPBOARDMONITOR）

Chrome / Edge → Stable\YoudaoAcademic.exe（native messaging，com.youdao.cidian.chrome_proxy_extension）
<版本>\InstallDaemon.exe：从字符串看会下载 profile.ini 并运行 setup.exe，测试中从没运行过
```

`<版本>` 是安装目录 `%LOCALAPPDATA%\youdao\dict\Application` 下的版本目录，比如 `11.3.24.0`。`Stable\` 在版本目录之外，升级不会换掉它。

## 真正的开关在哪

**config.ini。** `%LOCALAPPDATA%\Yodao\DeskDict\config.ini`（注意是 `Yodao`）的 `[DESKDICT]` 段是明文 INI：键名是 ASCII，少数中文值用 GBK，没有校验和。下表里大部分键由主程序的设置读写函数直接读写（读在 RVA `0x1700f0`，写在 `0x172f10`）。

| 键 | 管什么 | 设置界面里的位置 |
|---|---|---|
| `AUTOUPDATE` | 自动更新 | 没找到 |
| `DOCRIGHTMENU` | 所有文件和文件夹的右键菜单 | 设置 > 基本 > 文档翻译 > 把“使用有道翻译”添加到鼠标右键菜单 |
| `DEFAULTREADER` | PDF 默认程序，并防止被别的软件改回去 | 设置 > 文档翻译 > 默认阅读设置 |
| `WILLAUTORUN` | 开机自启 | 设置 > 基本 > 启动 > 开机时自动启动 |
| `CLIPBOARDMONITOR` | 剪贴板监听 | 没确认，可能在取词划词页 |
| `USERIMPROVEMENT` | 用户体验改进计划 | 没找到；这个版本的安装目录里没有任何文件包含这个键名 |
| `ENABLEINPUTERRCORRECT` | 别的软件里的输入纠错（`YoudaoEDIT.exe`），默认开 | 设置 > AIBox > 输入纠错 |
| `APPEXITWHENCLOSEMAINWND` | 关窗口时是否退出 | 设置 > 基本 > 窗口关闭时最小化到系统托盘（勾上等于 0） |
| `DESKBARSETTING` 里的 `isShowDeskBar` | 桌面悬浮球 | 设置 > 桌面工具栏 > 在桌面常驻悬浮球快速唤起 |
| `OFFICEADDINNEW` | Office 插件 | 设置 > 文档翻译 > 插件设置 > 启用office插件；哪个值代表关没确认，脚本不碰 |

麻烦在于主程序把设置放在内存里，启动和退出时把整个文件重写一遍，所以有道运行时改文件没用，它一退出就被盖回去。除 `AUTOUPDATE` 外，脚本里改这些键的动作都带着“有道运行时不改”的条件，守护任务会等到碰上有道没在运行的那一次。`AUTOUPDATE=0` 实测过：有道重写文件时保留了这个值。

`DESKBARSETTING` 的值是一段 JSON，里面还存着悬浮球的位置和几个 AI 子开关。脚本只改 `isShowDeskBar` 这一个成员，其余原样留着。

**环境变量。** 主程序认 `YDDICT_DISABLE_AUTOUPDATE`、`YDDICT_DISABLE_CRASHRPT`、`YDDICT_DISABLE_LOGIN_POPUP` 这几个名字，字符串都有代码引用，但读取变量的那一步和它接受什么值都没测过，所以 `-EnvSwitches` 的证据只是假设。同一组里还有 `YDDICT_DISABLE_DLL_SIGN_CHECK`，它会削弱有道自己的 DLL 签名检查，脚本永远不设。

**config.db。** 主窗口里那条 655x30 的文字广告，由 `%LOCALAPPDATA%\Yodao\DeskDict\config.db`（SQLite）`global` 表 `userConfig` 里的 `frame_adv_url` 决定，指向 `impservice.dictapp.youdao.com`，内容由服务器下发。脚本没有改 SQLite 的手段，这条留着。

**服务器开关。** `api-overmind.youdao.com` 下发 `forceUpdate`（强制更新）、`deskDictLeftTabButtons`（左侧标签页）、`deskDictDocQaSwitch`、`topicConfig` 和 `cdpConditionIdWhiteList`（开发者调试端口白名单），主程序里另有 `force_update_switch_url`。这些请求失败时有道会怎样，没测过；这个域名同时下发界面必需的配置，不建议拦。

## 会把东西装回来的路

| 路径 | 谁来写，什么时候 | 怎么堵 |
|---|---|---|
| 更新器下载到 `updaters\<时间戳>\` | 主程序检查更新时，以当前用户身份 | 默认：`updaters` 换成只读空文件，不存在也先占上；守护任务重做 |
| `YoudaoDictUpt.exe` 放好 `*.new` 文件和新版本目录 | 更新器，当前用户身份 | 上游已经堵住；万一版本变了，守护任务拒绝执行 |
| 下次启动时安装器换文件、改写快捷方式的 AppUserModelID | `YoudaoDictInstaller.exe update` | 只在有 `*.new` 待装时才运行，上游堵住后不会触发 |
| 打开某个设置时，安装器重新写右键菜单、PDF 关联、浏览器宿主、Edge 扩展 | 主程序调 `YoudaoDictInstaller.exe` | 选项：`-KeepHijackSwitchesOff` 让开关保持关闭；`-RemoveAcademicHostKeys` 删注册，`-BlockAcademicExtension` 拉黑扩展；宿主程序默认已经占位 |
| 启动和退出时重写 `config.ini` | 主程序 | 守护任务重做，有道运行时等它退出（`AUTOUPDATE` 除外） |
| 清理软件删掉空的占位目录 | 任何清理工具 | 引擎照日志重建（上级目录还在时） |
| 用官方安装包重装或升级 | 用户 | 同版本重装后，下一次守护任务运行会重做；版本变了就拒绝执行 |

非提权清点没找到有道装的服务、计划任务、Run 键、资源管理器扩展、IFEO 或防火墙规则。有道是按用户安装的，写自己的安装目录不需要管理员，所以也没有 SYSTEM 身份的修复通道。

## 对别的软件伸手的地方

除了自己的窗口，有道还会碰浏览器、资源管理器、Office 和别的软件的输入框。很多是“能力”：代码在那里，开关在测试机上是关着的。

| 行为 | 状态 | 怎么处理 |
|---|---|---|
| 所有文件和文件夹的右键菜单（`*\shell\Youdao`、`Directory\shell\Youdao`） | 能力，测试机上关着 | `-KeepHijackSwitchesOff`；已经写进去的，在设置里关 |
| 把自己设为 PDF 默认程序，“并防止篡改” | 能力，关着。脚本改不了带哈希保护的 UserChoice，只能管软件自己的开关 | 同上 |
| 开机自启（Run 键，`-hide -autostart`） | 能力，关着 | 同上 |
| 剪贴板监听：加入剪贴板查看器链，读所有软件里复制的内容 | 能力，关着 | 同上 |
| Chrome（HKCU）和 Edge（HKLM，WOW6432Node）的 native messaging 宿主 | 已注册 | 宿主程序默认占位；注册项用 `-RemoveAcademicHostKeys` 删 |
| 通过 Edge 的外部扩展注册表静默安装学术插件，更新地址在 `scholar-boost.youdao.com` | 能力；配置里记着做过一次自动安装尝试 | `-BlockAcademicExtension`（浏览器会显示“由你的组织管理”） |
| 读 Chrome、Edge 的 `PreferenceMACs` 和扩展目录 | 推断：用来检测扩展状态 | 同一条拉黑策略能覆盖 |
| 输入助手 `YoudaoEDIT.exe`：盯着前台窗口，能 `SendInput`；目标写着微信、飞书、Outlook、Teams、WPS 和各家浏览器 | 输入纠错开关默认开；测试中没见它启动 | `-RemoveInputAssistant` |
| Word、Excel、PowerPoint 的 VSTO 插件 | 能力，测试机上没注册 | 保留文件，在设置里关；关的值没确认 |
| 更新时改写所有开始菜单和桌面快捷方式的 AppUserModelID（别家的公共快捷方式会拒绝写入，测试中只有有道自己的被改了） | 实测到写入尝试 | 更新器被拦后不再触发 |
| 机器级的 `yddict:` 协议（HKLM） | 已注册 | 保留，网页登录和文档上传可能要用 |
| 关窗后托盘里常驻约 10 个进程 | 默认行为 | `-ExitOnClose` |
| Windows 系统通知 | 已注册 | `-MuteToasts` |
| 桌面悬浮球 | 默认开 | `-HideDeskBar` |
| 取词钩子 DLL 挂进鼠标下的程序 | 取词开着时才有；空闲时没挂进任何别的进程 | 核心功能，保留 |
| CEF 开发者调试端口，由服务器白名单控制 | 缓存目录里有开过的痕迹，测试期间没有监听 | 没有有效手段（Windows 防火墙不管回环地址），留着 |
| 网页界面里的 FingerprintJS，主程序收集网卡和 TCP 连接表 | 代码在，没抓包确认发了什么 | 只能在代理或 DNS 层处理 |
| 用过 Windows 定位 | 实测 | Windows 只有全局开关 |
| 网易云音乐推广（`orpheus://` 协议和带 `market=youdaopc` 的下载页） | 推断，触发条件不明 | 写在主程序里，留着 |
| 学术加速本地代理 `YoudaoProxyServer.exe`、往系统 Cookie 库写东西的 `YoudaoCookieAssist.exe`、`InstallHelper.exe` | 角色只从字符串和导入表推出来，测试中从没运行过 | 保留 |

没找到的：图标叠加、导航窗格项、Shell 扩展 DLL、虚拟打印机、输入法（TSF）、BHO、AppInit_DLLs、IFEO、Winsock LSP、监听端口、P2P 或 PCDN、UPnP 端口映射、防火墙规则。

## 证据分级

清单里每个动作都标了证据级别：

| 级别 | 意思 |
|---|---|
| 实测（observed） | 在测试机上亲眼看到：进程、文件、注册表或网络连接 |
| 代码锚定（anchored） | 字符串和调用在代码里对上了，比如交叉引用落在一次 API 调用上 |
| 推断（inferred） | 从字符串、设置文案或键名推出来的，没做过开和关的对比 |
| 假设（hypothesis） | 有线索，没证据 |

引擎只会默认执行实测和代码锚定的动作。推断和假设的动作在计划里列为 `INACTIVE`，要加对应的选项才执行。默认开的两项（`updaters` 占位、`YoudaoAcademic.exe` 占位）都是实测。

证据够硬但有副作用或者还差一步验证的，也做成选项：`-RemoveAcademicHostKeys` 是实测，但还没确认删掉注册后安装器会不会报错；`-MuteToasts` 是实测，关不关通知是个人选择；`-BlockAcademicExtension` 是代码锚定，代价是浏览器上的“由你的组织管理”；`-BlockVipPopup` 是代码锚定，还没确认页面占位后会不会留下空白窗口。演练会把每个没选的选项连同证据一起列出来。

## 做过的耐久测试

- **完整性探针。** 删掉 `Monitor.exe` 后启动有道，75 秒内没有自我修复，没有拒绝启动，主窗口正常。
- **长时间浸泡。** 执行默认两项加推荐的四个选项之后，连续跑了两天多，中间重启过一次。守护任务跑了 13 次，每次都是 0 改动、0 失败。期间有道自己重写 `config.ini`，保留了 `AUTOUPDATE=0`。前后两次清点对比，没有新增或删除的文件，没有新的计划任务、服务或自启项。
- **还原测试：删占位、改开关。** 有道关着时，删掉 `updaters` 占位文件，把 `AUTOUPDATE` 改回 1，再手动跑守护任务。两项都被改回来，`config.ini` 和测试前逐字节一致，日志没有多出行。
- **还原测试：模拟厂商重新下载。** 把 `updaters` 重建成装着更新器的目录，把签名原版的 `Monitor.exe` 放回去，再跑守护任务。两项都重新占位，备份完好。
- **空闲 20 分钟。** 冷启动有道后不碰它。只起了核心进程（主程序、CEF 子进程、`YoudaoEH.exe`），桌面 AI 助手、学术宿主、崩溃上报、`InstallDaemon.exe`、安装器和更新器都没出现。720 次文件事件全在 CEF 缓存、取词排除表和诊断日志里，没碰 `updaters`、`PopupImage`、`Stable`、版本目录和 `%ProgramData%\Youdao`。连接数从启动时的 11 个降到 0，没有重试风暴。之后扫描了 AppData、ProgramData 和用户目录，没发现有道在别处落下新的程序或安装包。
- **加载模块。** 启动 30 秒和 20 分钟时，有道进程里能匹配上的只有取词用的 `TextExtractorImpl32.dll` 和 `TextExtractorImpl64.dll`，被拦的组件一个都没出现。
- **重启有道。** 关掉再开，主窗口 3 秒内出来，还是那 10 个进程，`AUTOUPDATE=0` 仍在。
- **新选项演练。** 选项全部打开时，计划里只多出预期的那几项；只用推荐选项时，在已执行过的机器上计划是 0 改动。

## 脚本为什么不改二进制

有道的主要程序都带 Authenticode 签名，主程序里还有一个叫 `YDDICT_DISABLE_DLL_SIGN_CHECK` 的开关，从名字看它会检查 DLL 签名。改过的文件签名失效，有被拒绝加载的风险。上面那套占位、开关和注册表已经够用，补丁用不上。

## 已知的限制

- 只支持 11.3.24.0，其他版本要重新分析。
- 测试期间厂商没有推送新版本，所以“更新器被堵住时强制更新会怎样”没有实测。
- 自动化测试没有往有道窗口里输入东西：主窗口渲染、CEF 子进程、取词进程和网络都确认过，查词、截图 OCR、文档翻译和悬浮球需要你自己试一次。
- 占位目录被删掉后自动重建，是测试中发现漏洞（旧引擎不重建也不报告）之后加进引擎的，在有道上还没有重新跑过这一项删除测试。
- `<版本>` 只指向最新的版本目录。更新前留下的旧版本目录里还有没拦的 `Monitor.exe`、`YoudaoEDIT.exe` 等副本，平时没有程序启动它们；没有待装的更新时，可以手动删掉旧目录。
- 启动广告不一定依赖缓存的图片，`-BlockPopupAdCache` 之后它也可能照样出现。
- 改 `config.ini` 的选项（`-DisableAutoUpdateSetting` 除外）要等有道退出才生效，有道一直挂在托盘里，就一直推迟。
- `-KeepHijackSwitchesOff` 只保证开关是 0，不删除已经写进系统的右键菜单、Run 值或 PDF 关联。
- HKCU 里的改动落在提权的那个账号上，要用自己的账号提权。
- 非提权清点看不到只有 SYSTEM 和管理员能读的计划任务、WMI 订阅和全体用户的 BITS 任务。
