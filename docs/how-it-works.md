# 有道翻译是怎么把这些东西拉起来的

以下结论来自对 11.3.24.0 版的静态分析（导入表、字符串交叉引用、反汇编），以及在一台装好的 Windows 11 机器上的观察：进程树、文件监视、加载的模块和网络连接。函数地址（RVA）只对这个版本成立。

## 一句话版本

有道没有搜狗那种加密的全局组件开关。主窗口里的广告、AI 入口和会员推广，画在原生皮肤和 CEF 网页界面里，内容多由服务器下发，本地没有能单独关掉它们的开关，所以 1.1.0 直接改这些界面文件。

本地能管的有四类：
1. 磁盘上独立的程序和目录：更新器的下载目录、桌面 AI 助手、学术加速的浏览器宿主、崩溃上报、输入助手、几个弹窗页面。
2. 用户配置 `%LOCALAPPDATA%\Yodao\DeskDict\config.ini` 里的明文开关。
3. 有道写进系统的注册项：浏览器的 native messaging 宿主、系统通知、环境变量。
4. 有道自己的界面文件：网页界面里没有哈希保护的样式表，和原生皮肤的布局 XML。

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
│    │    页面拿到广告数据后自己调 ydk.showWin 把窗口显示出来
│    └─ VipTipWnd：会员促销，resultui\html\ydDict\vipPopup.html，每次启动都加载一次，悬停账号卡片时显示
├─ 隐藏的 AIBox 窗口（skins\ai_stroke_wnd_layout.xml）
│    每次启动加载 https://shared.youdao.com/dict/market/professional-translation/#/aibox-v2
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

`DESKBARSETTING` 的值是一段 JSON，里面还存着悬浮球的位置和几个 AI 子开关。`-HideDeskBar` 只改 `isShowDeskBar` 这一个成员，其余原样留着。测试中把它改成 `false` 之后，有道一退出又写回了 `true`，看来这个开关另有存处，所以它只是选项，悬浮球请在设置里关。

**环境变量。** 主程序认 `YDDICT_DISABLE_AUTOUPDATE`、`YDDICT_DISABLE_CRASHRPT`、`YDDICT_DISABLE_LOGIN_POPUP` 这几个名字，字符串都有代码引用，但读取变量的那一步和它接受什么值都没测过，所以 `-EnvSwitches` 的证据只是假设。用户环境变量还要重新登录之后启动的程序才读得到，测试时有道的进程里还没有这几个值，因此它也只是选项。同一组里还有 `YDDICT_DISABLE_DLL_SIGN_CHECK`，它会削弱有道自己的 DLL 签名检查，脚本永远不设。

**config.db。** `%LOCALAPPDATA%\Yodao\DeskDict\config.db`（SQLite）`global` 表 `userConfig` 里还存着一条文字广告的配置 `frame_adv_url`，指向 `impservice.dictapp.youdao.com`，由服务器下发。11.3.24.0 的安装目录里，程序、DLL、网页界面和皮肤都不含 `frame_adv` 或 `impservice`，没有谁读它，这条广告在这一版不会显示。脚本不动它，有道更新后要重新查一次。

**服务器开关。** `api-overmind.youdao.com` 下发 `forceUpdate`（强制更新）、`deskDictLeftTabButtons`（左侧标签页）、`deskDictDocQaSwitch`、`topicConfig` 和 `cdpConditionIdWhiteList`（开发者调试端口白名单），主程序里另有 `force_update_switch_url`。这些请求失败时有道会怎样，没测过；这个域名同时下发界面必需的配置，不建议拦。

## 主窗口里的广告画在哪，怎么去掉

主窗口的内容区是 `file:///<版本>/resultui/html/index_v2.html#/dict`，一个用 webpack 打包的 Vue 页面；左侧栏和标题栏是原生皮肤 `<版本>\skins\main_layout.xml` 画的。广告和推广分在这两处，下表按位置列出它们出自哪个组件、脚本怎么去掉。表里的 `[data-v-...]` 是 Vue 给每个组件加的作用域属性，隐藏规则带上它，就只命中那一个组件。只有查词结果广告那条 `.promo-ad` 规则不带作用域属性：这个类名只出现在 `4441.js` 和 `4441.css` 里 `PromoAd` 的三种版式上，别处没有，所以不带也只命中这三种广告。

| 位置 | 出自 | 怎么去掉 | 默认还是选项 |
|---|---|---|---|
| 账号卡片下的“会员特惠” | 皮肤里的 `TextButton Name="VipInfo"`，窄侧栏是 `VipInfoShink`。主程序按名字找它们七处：放悬停卡片、处理点击、按会员状态换图标和文字 | 两个元素各加 `Visible="False"`。只藏不删，删了主程序按名字就找不到它们 | 默认 |
| “同传转写”和“知识宝库”两个标签 | `TabButton Name="TongchuanTab"` 和 `TabButton Name="NotebookTab"`，后面各跟一个 6 像素的间隔：同传转写后面的 `<Space Size="6"/>` 没有名字，知识宝库后面的是 `VBoxLayout Name="NotebookTabSpace"`。主程序按名字找同传转写 22 处、知识宝库 5 处，都是处理点击、切页面、管角标和点击统计，读到的代码里没有一处调用改显隐的方法。“视频翻译”不一样：主程序拿服务器下发的 `tabName` 和 `AIMediaTab` 比，然后按名字把它和它的间隔 `AIMediaTabSpace` 显示出来。`NotebookTabSpace` 这个名字主程序里根本没有 | 两个标签和 `NotebookTabSpace` 各加 `Visible="False"`，只藏不删，页面文件不动。没名字的那个间隔找不到，藏掉以后“AI翻译”和“单词本”之间是 12 像素，别处是 6 像素 | 默认，`-KeepFeatureTabs` 可留 |
| “知识宝库”上的 NEW | `TabButton Name="NotebookTab"` 的 `IconNotify="tab-new.png;tab-new-dark.png"`。整个皮肤只有这个标签用这张图，主程序里也找不到这个图名 | 去掉 `IconNotify`。没有这个属性的标签（比如“视频翻译”）本来就不显示角标。加了 `-KeepFeatureTabs` 时标签留着，角标照样去掉 | 默认 |
| “同传转写”上的红点 | `TabButton Name="TongchuanTab"` 的 `IconNotify="wb-review-tip.png"` 和 `IconNotifyGray`。单词本的复习提醒用的是同一张图 | 只去掉这个标签的两个属性，单词本那边不动。加了 `-KeepFeatureTabs` 时同样去掉 | 默认 |
| 首页底部那排入口 | `237.js` 的 `MoreEntrancePanel`，根元素 `.more-entrance-panel[data-v-572e706c]`。条目由 `dict.youdao.com/vip/pay/pagecontent` 下发，请求失败就用本地自带的列表，所以拦请求也去不掉 | `css\237.css` 末尾追加 `display:none!important` | 默认 |
| 字数统计旁的“SVIP可翻译1万字符” | 输入框组件 `mainQueryInput` 里的 `.showNums-vip-tips[data-v-e1c1ee40]`，快到字数上限、又不是 SVIP 时出现 | 同上，追加在 `237.css` | 默认 |
| 首页右上角的 AI助手 | 同一个输入框组件里的 `<i class="icon-AI">`（`[data-v-994f0b6c]`），按钮上的字是一张内嵌图片，点了打开 AI 助手面板 | 同上 | 默认，`-KeepInWindowAI` 可留 |
| 翻译结果下的 AI 工具条 | `237.js` 的 AI 工具条，`.ai-toolbar-container[data-v-1edcf47f]`，每一项都是打开 AI 助手 | 同上。AI 写作页（chunk 443）有一个同名的工具条，作用域属性不同，不受影响 | 默认，`-KeepInWindowAI` 可留 |
| “高级”模型上的会员气泡 | `1038.js` 的 `ModelSelector`，`.vip-tips[data-v-009631e1]`，免费次数用完后悬停时显示“SVIP无限畅享” | `css\1038.css` 末尾追加隐藏规则，模型选择本身不动 | 默认 |
| 查词结果下的广告 | `4441.js` 的 `PromoAd`，打包了有道广告 SDK yadk 1.1.3，三种版式的根元素都是 `.promo-ad`；广告请求发往 `gorgon.youdao.com`，转化上报发往 `conv.youdao.com` | `css\4441.css` 末尾追加隐藏规则；`-BlockAdHosts` 再在 hosts 里屏蔽这两个域名 | 样式默认，hosts 是选项 |
| 右下角广告窗 | `corner.html` 加载 `corner.js`，只做一件事：拉一条 yadk 广告，拿到后自己把窗口显示出来 | 页面换成只读空页面。空页面不调 `ydk.showWin`，窗口应当一直藏着 | 默认 |
| 会员提示卡 | 隐藏窗口 VipTipWnd 每次启动加载 `ydDict\vipPopup.html`，悬停账号卡片时显示 | 页面换成只读空页面。1.0.0 换的是空目录，Chromium 会把目录显示成文件列表，空页面什么都不显示 | 默认 |
| AIBox 预加载 | 皮肤 `ai_stroke_wnd_layout.xml` 里 `CefWnd Name="AIBoxResult"` 的 `StartPage`，每次启动都在隐藏窗口里加载远程的 AIBox 网页 | 起始页改成 `about:blank` | 选项 `-BlockAIBoxPreload` |

`gorgon.youdao.com` 和 `conv.youdao.com` 只出现在两份广告 SDK 里（`corner.js` 和 `4441.js`），把安装目录里的每个文件都扫了一遍，别处都没有。有道的 CEF 走 Windows 的解析，先读 hosts，没有自带的 DNS-over-HTTPS，所以 hosts 记录对它有效；开着系统代理时，名字交给代理去解析，hosts 就绕过去了。

### 为什么只改样式表和皮肤

网页界面层层有哈希校验：

- `index_v2.html` 的 8 个入口脚本和 3 个入口样式表带 sha384 的 SRI，和磁盘上的文件逐个对得上。
- `js\runtime.js` 里存着每个懒加载脚本分块的 `sriHashes`，加载前给 `<script>` 设上 integrity。改一个脚本分块，就得跟着改 `runtime.js`，改了 `runtime.js` 又得改 `index_v2.html`。
- 主程序还拿 `resultui\js\file_config.ini` 校验 `index_v2.html`，文件里是一段加密过的 MD5。校验失败时有道会怎样，没测过。
- 懒加载的样式分块（`237.css`、`1038.css`、`4441.css` 这些）由 runtime 的样式加载器插成 `<link>`，不带 integrity，也不在 `file_config.ini` 里。
- 皮肤目录没有哈希清单，皮肤加载器也不查哈希，完整性探针里也没见过自我修复。

app-debloat 的 `ui_pin_map.py` 把这些都扫了一遍：451 处哈希固定，种类只有 SRI 和分块哈希表，脚本要改的五个文件都不在其中，主程序也没有固定 asar 头之类的东西。广告和推广都能从样式表或皮肤够到，所以脚本、程序文件和存着的哈希一处都不用动。

### 改界面文件的规矩

app-debloat 现在允许在你的电脑上改厂商自己的文件来去广告：样式表、皮肤 XML、网页、脚本、asar 里的条目，乃至程序文件和里面存着的哈希值，只要这是去掉广告的办法。有两条线不变：不解锁任何会员或付费功能，不改发往支付、收银、授权和登录接口的任何字段；也不公开发布改过的厂商文件，仓库里只有脚本，每处改动都由脚本在你的电脑上现做。同样能去掉广告时，先选只改显示的办法。有道 11.3.24.0 只用到了最轻的这一种。

每处改动都这样落地：

- 清单里写着每个文件分析时的 SHA-256。演练和执行都先算一遍，是分析过的原版，或者是脚本自己在原版上改出来的结果，才往下做；对不上就报 `FAIL`，什么都不写。
- 同一个文件上的几处改动按清单顺序叠着做（`237.css` 上四处，`main_layout.xml` 上七处，加了 `-KeepFeatureTabs` 是四处），每一处改之前的字节都备份到 `%ProgramData%\AppDebloat\youdao\backup`，文件经临时文件整体替换，保留编码和换行。
- `-Uninstall` 从最后一处往回撤，只在文件仍是脚本写下的样子时还原，全部撤完，文件和原版逐字节一致。
- 同版本重装或修复把原版放回来，守护任务会再改一次。
- 换成 11.3 系列的新版本，文件的 SHA-256 变了，脚本先拿同样的定位条件去对新文件：每处都正好命中原来的次数，改完的 XML 仍然合法（追加到样式表末尾的规则只要求文件能正常解码），才接受这个新文件，把它的 SHA-256 记进 `%ProgramData%\AppDebloat\youdao\learned-pins.json`，并在日志里记一笔；以后这个文件就和分析过的原版一样对待，`-Uninstall` 照样逐字节还原。对不上的那处不改，标成 `PEND`，不算失败。两个换成空页面的广告页不走这一步，新版本里页面一变就是 `PEND`。11.3 以外的版本，什么都不改。

### 没去掉的

- “视频翻译”标签：它也不在翻译核心里，按规矩本该藏掉。但皮肤里它本来就设成隐藏，是主程序按服务器开关 `deskDictLeftTabButtons` 在运行时打开的，改皮肤留不住，所以没有能用的办法。
- 标题栏的“新版本”按钮：皮肤里同样默认隐藏，有更新时由主程序打开。更新器已经拦了。
- 拖放区上的“AI文档翻译·问答速读”：`pagecontent` 下发的文字，长在文档翻译组件里，不动。
- 免费次数用完后的提示（`vip-msg.xml`、`screen_latex_vip_layout.xml`，以及 `237.js` 里额度耗尽的会员提示）和会员购买窗口：额度用完或者点了才出现，藏掉也不会多给次数。
- 登录提醒弹窗 `account_tip_layout.xml`：它是一个固定大小的独立窗口，只藏里面的内容会留下一个空框。现在只有 `-EnvSwitches` 里的 `YDDICT_DISABLE_LOGIN_POPUP` 对着它，效果没测过。
- AIBox 窗口标题栏上的 SVIP 按钮：只在 AIBox 窗口打开时才看得见，这个窗口本身是 AI 功能，脚本没改它。

## 会把东西装回来的路

| 路径 | 谁来写，什么时候 | 怎么堵 |
|---|---|---|
| 更新器下载到 `updaters\<时间戳>\` | 主程序检查更新时，以当前用户身份 | 默认：`updaters` 换成只读空文件，不存在也先占上；守护任务重做 |
| `YoudaoDictUpt.exe` 放好 `*.new` 文件和新版本目录 | 更新器，当前用户身份 | 上游已经堵住；万一版本变了，按[新版本来了会怎样](#新版本来了会怎样)处理 |
| 下次启动时安装器换文件、改写快捷方式的 AppUserModelID | `YoudaoDictInstaller.exe update` | 只在有 `*.new` 待装时才运行，上游堵住后不会触发 |
| 打开某个设置时，安装器重新写右键菜单、PDF 关联、浏览器宿主、Edge 扩展 | 主程序调 `YoudaoDictInstaller.exe` | 默认：右键菜单和 PDF 默认程序的开关保持为 0，宿主程序占位，宿主注册导出后删除，扩展用策略拉黑；守护任务重做 |
| 启动和退出时重写 `config.ini` | 主程序 | 守护任务重做，有道运行时等它退出（`AUTOUPDATE` 除外） |
| 清理软件删掉空的占位目录 | 任何清理工具 | 引擎照日志重建（上级目录还在时） |
| 用官方安装包重装或升级 | 用户 | 同版本重装后，下一次守护任务运行会重做；升到 11.3 系列的新版本，照常重做，对不上的几项标 `PEND`；升到 11.3 以外就拒绝执行 |
| 重装或修复放回界面原文件（样式表、皮肤、两个广告页） | 用户、安装器 | 守护任务对着分析过的原版再改一次；11.3 系列的新文件先试着重新对准，对不上的不改 |
| 升级带来新的版本目录 | 更新器、用户 | 新目录里是全新的界面文件，主窗口里的改动跟着旧目录一起没了；11.3 系列内，守护任务在新目录里重新放占位、重新对准界面改动；11.3 以外拒绝执行 |

非提权清点没找到有道装的服务、计划任务、Run 键、资源管理器扩展、IFEO 或防火墙规则。有道是按用户安装的，写自己的安装目录不需要管理员，所以也没有 SYSTEM 身份的修复通道。

## 新版本来了会怎样

清单里写了两层版本：测过的 11.3.24.0，和能跑的系列 `11.3.*`。分成两层，是因为有道的大多数更新不碰开关和启动方式，只换了界面文件的字节。

遇到系列里没测过的版本，计划开头写着 `new build of family 11.3.*`。和版本无关的拦截照常执行，包括占位、`config.ini` 里按键名改的开关（两个钩子也算，它们只按键名读写）、注册表、浏览器策略、系统通知和 hosts。改界面文件的拦截按上一节的办法重新对准，对不上的和两个空页面一起标成 `PEND`，计划最后汇总成一行 `new version X: N pinned edit(s) pending adaptation (...)`。`PEND` 不算失败，`-Install` 照样装守护任务。

守护任务第一次在没测过的版本上运行时，往 `history.log` 写一行 `NOTICE`，把版本号记进 `notified.txt`，以后不再重复。状态目录里要是有你自己放的 `notify.cmd`，它会以“软件名 版本号”为参数运行一次，最多等 60 秒。仓库里不带这个文件，也没有任何通知地址；守护任务从不下载代码。

系列以外的版本，`-Apply`、`-Install` 和守护任务都拒绝执行，退出码 2，什么都不改，守护任务在 `history.log` 里记 `REFUSED`。

维护这一侧用 app-debloat 的 `Update-AppVersion.ps1` 做只读检查：它把每一项拦截分成三类，不用改的、定位条件对不上的、新冒出来的组件和自启项，只对后两类重做分析。

## 对别的软件伸手的地方

除了自己的窗口，有道还会碰浏览器、资源管理器、Office 和别的软件的输入框。很多是“能力”：代码在那里，开关在测试机上是关着的。

| 行为 | 状态 | 怎么处理 |
|---|---|---|
| 所有文件和文件夹的右键菜单（`*\shell\Youdao`、`Directory\shell\Youdao`） | 能力，测试机上关着 | 默认让开关保持 0（`-KeepContextMenu` 可留）；已经写进去的，在设置里关 |
| 把自己设为 PDF 默认程序，“并防止篡改” | 能力，关着。脚本改不了带哈希保护的 UserChoice，只能管软件自己的开关 | 默认让开关保持 0（`-KeepPdfDefault` 可留） |
| 开机自启（Run 键，`-hide -autostart`） | 能力，关着 | 默认让开关保持 0（`-KeepAutostart` 可留） |
| 剪贴板监听：加入剪贴板查看器链，读所有软件里复制的内容 | 能力，关着 | 默认让开关保持 0（`-KeepClipboardMonitor` 可留） |
| Chrome（HKCU）和 Edge（HKLM，WOW6432Node）的 native messaging 宿主 | 已注册 | 默认：宿主程序占位，注册项导出后删除（`-KeepAcademicExtension` 可留） |
| 通过 Edge 的外部扩展注册表静默安装学术插件，更新地址在 `scholar-boost.youdao.com` | 能力；配置里记着做过一次自动安装尝试 | 默认用策略拉黑，浏览器会显示“由你的组织管理”（`-KeepAcademicExtension` 可留） |
| 读 Chrome、Edge 的 `PreferenceMACs` 和扩展目录 | 推断：用来检测扩展状态 | 同一条拉黑策略能覆盖 |
| 输入助手 `YoudaoEDIT.exe`：盯着前台窗口，能 `SendInput`；目标写着微信、飞书、Outlook、Teams、WPS 和各家浏览器 | 输入纠错开关默认开；测试中没见它启动 | 默认关掉开关、程序占位（`-KeepInputAssistant` 可留） |
| Word、Excel、PowerPoint 的 VSTO 插件 | 能力，测试机上没注册 | 保留文件，在设置里关；关的值没确认 |
| 更新时改写所有开始菜单和桌面快捷方式的 AppUserModelID（别家的公共快捷方式会拒绝写入，测试中只有有道自己的被改了） | 实测到写入尝试 | 更新器被拦后不再触发 |
| 机器级的 `yddict:` 协议（HKLM） | 已注册 | 保留，网页登录和文档上传可能要用 |
| 关窗后托盘里常驻约 10 个进程 | 有道的默认行为 | 默认改成关窗即退出（`-KeepTrayResidency` 可留） |
| Windows 系统通知 | 已注册 | 默认关掉 |
| 桌面悬浮球 | 默认开 | `-HideDeskBar`，但有道退出时会写回去，建议在设置里关 |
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

拦不拦由核心功能决定：查词、翻译、截图翻译、取词划词、文档翻译、单词本和设置以外的东西，默认都拦。证据级别决定的是怎么验证、计划里怎么标。实测和代码锚定的动作直接进默认。推断和假设的动作要有两条测试记录才进默认，执行后一条，重启后一条，都要证明它生效时核心功能照常：真的查一次词，截一张图翻译，在别的软件里划一次词，文档翻译的拖放区也还在。这两条记录的编号写在清单的 `verifiedBy` 里。没有记录的动作在计划里列为 `INACTIVE`，要加对应的选项才执行。仍是选项的几项里，`-HideDeskBar` 是因为有道退出时把开关写回去了，`-EnvSwitches` 是因为环境变量还没在有道的进程里生效过，`-BlockAIBoxPreload` 是因为改完后划词还没测过；`-BlockAdHosts` 的证据是代码锚定，但改 hosts 会被安全软件盯上，又对整台电脑生效，所以只做选项。验证不会抬高证据级别，计划里照样写“推断，已由某条记录验证”。

主窗口这一轮的改动都是代码锚定：每条隐藏规则的组件、每个皮肤元素，都在这一版的代码里对上了，所以直接进默认。实机执行之后，“会员特惠”、底部那排入口、AI助手 按钮和两个标签在屏幕上确认没了；要查词、翻译、悬停或额度用完才出现的几处，还没在屏幕上看过。会员状态刷新时主程序会不会把“会员特惠”重新显示出来，仍要多用几天才知道。`-BlockAIBoxPreload` 的证据只是假设，它仍是选项。

有副作用的拦截照样默认执行，副作用写进 [使用说明](usage.md#副作用)，再配一个 Keep 开关：拉黑学术插件会让浏览器显示“由你的组织管理”（`-KeepAcademicExtension`），关窗即退出会让取词在关窗后停下（`-KeepTrayResidency`），藏起同传转写和知识宝库会让这两个功能从主窗口进不去（`-KeepFeatureTabs`）。演练会把每个没加的开关连同证据一起列出来。

## 做过的耐久测试

- **完整性探针。** 删掉 `Monitor.exe` 后启动有道，75 秒内没有自我修复，没有拒绝启动，主窗口正常。
- **长时间浸泡。** 最早的六项（`updaters` 占位、学术宿主、`AUTOUPDATE=0`、桌面 AI 助手、启动广告缓存、崩溃上报）执行之后，连续跑了两天多，中间重启过一次，重启后主窗口和取词进程照常。守护任务跑了 13 次，每次都是 0 改动、0 失败。期间有道自己重写 `config.ini`，保留了 `AUTOUPDATE=0`。前后两次清点对比，没有新增或删除的文件，没有新的计划任务、服务或自启项。
- **还原测试：删占位、改开关。** 有道关着时，删掉 `updaters` 占位文件，把 `AUTOUPDATE` 改回 1，再手动跑守护任务。两项都被改回来，`config.ini` 和测试前逐字节一致，日志没有多出行。
- **还原测试：模拟厂商重新下载。** 把 `updaters` 重建成装着更新器的目录，把签名原版的 `Monitor.exe` 放回去，再跑守护任务。两项都重新占位，备份完好。
- **空闲 20 分钟。** 冷启动有道后不碰它。只起了核心进程（主程序、CEF 子进程、`YoudaoEH.exe`），桌面 AI 助手、学术宿主、崩溃上报、`InstallDaemon.exe`、安装器和更新器都没出现。720 次文件事件全在 CEF 缓存、取词排除表和诊断日志里，没碰 `updaters`、`PopupImage`、`Stable`、版本目录和 `%ProgramData%\Youdao`。连接数从启动时的 11 个降到 0，没有重试风暴。之后扫描了 AppData、ProgramData 和用户目录，没发现有道在别处落下新的程序或安装包。
- **加载模块。** 启动 30 秒和 20 分钟时，有道进程里能匹配上的只有取词用的 `TextExtractorImpl32.dll` 和 `TextExtractorImpl64.dll`，被拦的组件一个都没出现。
- **重启有道。** 关掉再开，主窗口 3 秒内出来，还是那 10 个进程，`AUTOUPDATE=0` 仍在。
- **所有拦截一起打开。** 默认项和当时的全部选项一起执行，16 项改动，0 失败，守护任务随后 0 改动。之后有道启动了两次：第一次关窗即退出；第二次 10 个进程到齐，主窗口完整，取词用的两个 DLL 照常加载，按需启动的 OCR 引擎也起来了，被拦的组件一个都没加载，日志里没有警告或错误。`config.ini` 里脚本写入或保持为 0 的八个键都经住了有道退出时的整份重写，只有悬浮球的 `isShowDeskBar` 被写回了 `true`。环境变量写进了注册表，但有道的进程里还没有。
- **新默认的演练。** 改成新默认后重新生成脚本，在已经全部执行过的机器上不加任何开关演练，计划是 0 改动。
- **界面改动的副本测试。** 把要改的三个样式表和两份皮肤复制出来，用引擎自己的改写函数按清单顺序改一遍：两份 XML 都还能正常解析，变的只有命中的那几个起始标签，BOM 和换行都没变；每个样式表都是原文加上带标记的规则块，每条规则的选择器在原样式表里都找得到。
- **1.1.0 的演练。** 用引擎 1.7.0 生成脚本，在 1.0.0 的改动全部执行过的机器上演练：之前做过的每一项都是 `SKIP`。加上全部选项、不加 Keep 开关时，计划 17 项改动：两个广告页从空目录换成空页面，十三处界面改动，hosts 一项，AIBox 一项，0 失败；只用默认时 15 项；只加 `-KeepFeatureTabs` 时 12 项，藏标签的三处不做。悬浮球那一项因为有道正开着，照旧推迟。
- **1.2.0 的演练。** 用引擎 1.8.1 重新生成脚本，按一套常用的选择（不加 Keep 开关，加上 `-HideDeskBar`、`-EnvSwitches`、`-BlockAdHosts`、`-BlockAIBoxPreload`）在 1.1.0 已经装好的机器上演练，计划和 1.1.0 那份脚本逐行一样：只有悬浮球那一项，因为有道退出时又把它写回了 `true`，和以前一样。另做了一套假的安装目录，版本目录叫 11.3.25.0，界面文件用原版改动过几个字节：皮肤 XML 和样式表重新对准成功，定位条件被改坏的 AIBox 布局和换过内容的角落广告页标成 `PEND`；把版本目录改成 11.4.0.0，演练警告版本不受支持。
- **1.1.0 实机执行。** 用引擎 1.7.0 生成的脚本，在一台真实电脑上按默认加 `-BlockAdHosts` 执行。之后有道照常启动，主窗口完整。屏幕上确认没了的：“会员特惠”按钮，首页底部的 AIBox工具箱、AI写作、论文工具、降重降AI 那一排，右上角的 AI助手 按钮，左侧栏的“知识宝库”和“同传转写”两个标签。还在原处的：输入框、AI 模型选择、文档翻译拖放区，以及截图翻译、取词、划词的入口。这次没有查词也没有翻译，所以查词结果下的广告、翻译结果下的 AI 工具条、字数统计旁和“高级”模型上的 SVIP 提示，文件已经改好，屏幕上还没见到。

## 脚本为什么不改程序文件

有道的主要程序都带 Authenticode 签名，主程序里还有一个叫 `YDDICT_DISABLE_DLL_SIGN_CHECK` 的开关，从名字看它会检查 DLL 签名。改过的文件签名失效，有被拒绝加载的风险。规矩上现在允许改程序和存着的哈希，但这一版用不着：占位、开关和注册表管住了后台那些组件，主窗口里的广告从没有哈希保护的样式表和皮肤就够得到。

## 已知的限制

- 只在 11.3.24.0 上测过。11.3 系列的新版本能跑，但重新对准的界面改动只经过定位条件和 XML 合法性两道检查，没有在屏幕上看过；11.3 以外要重新分析。
- 双击 `.cmd` 的流程在一台机器上用测试脚本代替真脚本走过：中文和带空格、`&` 的路径、找不到脚本时的提示、请求管理员权限的那一步都正常；带真脚本的完整双击（弹窗点“是”、关掉再重开有道）还没在实机上跑过。
- 测试期间厂商没有推送新版本，所以“更新器被堵住时强制更新会怎样”没有实测。
- 自动化测试没有往有道窗口里输入东西：主窗口渲染、CEF 子进程、取词进程、OCR 引擎和网络都确认过，查词、截图翻译的结果、划词、文档翻译和单词本需要你自己试一次。
- 最早的六项在测试机重启之后复查过；其余新默认只在执行之后测过，重启之后还没复查。
- 占位目录被删掉后自动重建，是测试中发现漏洞（旧引擎不重建也不报告）之后加进引擎的，在有道上还没有重新跑过这一项删除测试。
- `<版本>` 只指向最新的版本目录。更新前留下的旧版本目录里还有没拦的 `Monitor.exe`、`YoudaoEDIT.exe` 等副本，平时没有程序启动它们；没有待装的更新时，可以手动删掉旧目录。
- 启动广告不一定依赖缓存的图片，图片缓存被拦之后它也可能照样出现。右下角广告和会员弹窗在测试机上从没出现过，1.0.0 用空目录拦掉之后，只确认了有道照常运行，没有自己弹出空白窗口。1.1.0 把两个页面换成空页面，实机执行后有道照常运行；“会员特惠”按钮藏起来以后，悬停账号卡片时显示什么，还没看过。
- 主窗口里的改动，实机上只看了打开主窗口这一屏：“会员特惠”、底部那排入口、AI助手 按钮和两个标签确认没了。查词结果广告、AI 工具条、两处 SVIP 提示、角落广告窗和会员提示卡，要查词、翻译、悬停或额度用完才出现，还没在屏幕上看过。会员状态刷新时，主程序会不会把“会员特惠”按钮重新显示出来，没测过；读到的那七处代码都没有改显隐的调用，这是从调用形态推出来的。上次停在“同传转写”或“知识宝库”上时，下次打开主窗口显示哪一页，也还没看过。
- 隐藏规则按 11.3.24.0 的组件和类名写。服务器要是换了下发内容的样子，或者有道更新了界面，新冒出来的位置照样会显示。
- 查词结果下的广告不加 `-BlockAdHosts` 时只是藏起来，广告请求照常发出。加了它，开着系统代理时 hosts 也会被绕过。
- `-BlockAIBoxPreload` 改完以后划词正不正常，还没测过。
- 改 `config.ini` 的拦截（`AUTOUPDATE` 除外）要等有道退出才生效。默认关窗即退出，影响不大；加了 `-KeepTrayResidency`、有道一直挂在托盘里，就一直推迟。
- 右键菜单、PDF 默认程序、开机自启和剪贴板监听这四个开关，脚本只保证是 0，不删除已经写进系统的右键菜单、Run 值或 PDF 关联。
- 悬浮球开关留不住，环境变量开关要重新登录才生效、生效后还没测过，hosts 那项改动面大，AIBox 那项没测过，这四项都还是选项。
- HKCU 里的改动落在提权的那个账号上，要用自己的账号提权。
- 非提权清点看不到只有 SYSTEM 和管理员能读的计划任务、WMI 订阅和全体用户的 BITS 任务。
