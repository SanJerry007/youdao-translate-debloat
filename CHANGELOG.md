# Changelog

## [1.2.1] - 2026-12-06

Split the English and Chinese guides, document the observed results on Youdao 11.3.24.0, and compare the script with PopKiller and Autoruns.

## [1.2.0] - 2026-11-30

One double click to run, and most vendor updates no longer stop the script. Built with app-debloat engine 1.8.1; the blocks, defaults and Keep switches are the same as in 1.1.0.

### Added

- One-click launchers `一键去广告.cmd` and `撤销.cmd` next to `YoudaoDebloat.ps1`. A double click asks for admin rights once, lists the Keep switches as a numbered menu (Enter or 15 seconds keeps none), closes Youdao if it runs, runs `-Install` (or `-Uninstall`), starts Youdao again and prints a short Chinese summary. They run only the script in their own folder and download nothing. Download the release zip, because GitHub renames assets whose names are not ASCII.
- `-Interactive`, the mode the launchers use, for `-Install` and `-Uninstall` from the command line.
- Version family `11.3.*`: on an untested 11.3 build every version-independent block runs, and each UI-file edit is retried on the new file and re-pinned in `learned-pins.json` when it still fits, so `-Uninstall` still restores it byte for byte. Edits that do not fit are reported as `PEND` instead of failing.
- New-version notice: the first watch run on an untested version writes one `NOTICE` line to `history.log` and runs an optional `notify.cmd` you place in the state folder. The watch task downloads nothing.
- Attribution: a "Built with app-debloat" badge, an Acknowledgements and Citation section and `CITATION.cff` with a reference to app-debloat. The generated script names app-debloat and its version in its first line.

### Changed

- Versions outside 11.3 are still refused by `-Apply`, `-Install` and the watch task (exit 2, nothing changed); `-Force` now treats such a version as a new build.
- Concise README: what it does, Quick Start, the default blocks with their Keep switches, limitations. The full guide moved to `docs/usage.md`.
- `.gitattributes` keeps the `.cmd` files CRLF in every checkout; `cmd.exe` misreads a UTF-8 batch file with LF line endings after `chcp 65001`.

## [1.1.0] - 2026-11-30

Keep only the core. The script now serves translation alone (word lookup, text translation, screenshot translation, word grab and text select, document translation, the user dictionary and settings) and blocks everything else by default, the app's changes to the system included. Options are now mostly Keep switches that keep one feature.

### Changed

- Philosophy: the core function contract decides what is blocked; evidence level only decides how a block is verified and labeled. An inferred or hypothesis block is a default only when a core test with every block applied passed once after the apply and once after a reboot: a word lookup, a screenshot translation and word grab over another app work, and the main window renders with its document drop zone.
- Defaults flipped: the app's own auto-update switch, `InstallDaemon.exe`, the startup ad image cache, the corner ad and VIP upsell pages, Windows notifications, the crash reporter, the usage-improvement switch, the AI desktop helper, the input assistant (`YoudaoEDIT.exe` and its switch), the academic accelerator's host registrations and browser extension, the right-click menu, PDF default, autostart and clipboard monitor switches, and tray residency are now blocked by default.
- Side effects of the new defaults, stated in the README: closing the main window exits Youdao, so word grab and hotkeys stop until it is started again; Chrome and Edge show "Managed by your organization" while the extension policy is set; the AI assistant panel can no longer be opened from the main window, since its button is hidden; the 同传转写 and 知识宝库 tabs are gone from the sidebar, which leaves a 6 px wider gap between AI翻译 and 单词本.
- The corner ad page `resultui\html\corner.html` and the VIP hover page `resultui\html\ydDict\vipPopup.html` become read-only empty HTML pages instead of empty folders. A Chromium window shows a folder as a directory listing, so with 1.0.0's `-BlockVipPopup` a hover over the account card could show an empty listing; an empty page shows nothing.
- The engine is 1.7.0, which adds the vendor edit and stub actions below.

### Added

- Keep switches, each skipping the default blocks that remove one feature: `-KeepTrayResidency`, `-KeepAutostart`, `-KeepContextMenu`, `-KeepPdfDefault`, `-KeepClipboardMonitor`, `-KeepDesktopAIHelper`, `-KeepInputAssistant`, `-KeepAcademicExtension`, `-KeepInWindowAI`, `-KeepFeatureTabs`. A Keep switch does not undo a block already applied; run `-Uninstall` first.
- Options `-BlockAdHosts` and `-BlockAIBoxPreload` (see In-Window Ad Removal).

### In-Window Ad Removal

The ads, VIP promos, badges and AI entries inside the main window are drawn by Youdao's own UI files: the native skin (`skins\*.xml`) and the stylesheets of the web UI (`resultui\html\css\*.css`). No setting or outside block reaches them, so the script now edits those files on your machine.

The rule behind it changed: the script may edit Youdao's files when that is what removes an ad. Two limits stay. It never unlocks paid or VIP features and never changes anything the app sends to payment, cashier, license or login endpoints. And this repository never ships a modified Youdao file: the script makes each edit locally from the original it finds, refuses any file whose SHA-256 is not the analysed 11.3.24.0 original, and backs up the bytes before each edit for `-Uninstall`. Edits that only change what is drawn come first. For 11.3.24.0 that is enough: three stylesheets and two skin files are edited, and no program file, script bundle or stored hash is changed. Every rule names the slot's own component, so the elements around it stay: the query box and its character counter, the model selector, the document drop zone and the dictionary result.

| Slot | Where | How It Is Removed | Default or Option | Status |
|---|---|---|---|---|
| 会员特惠 button | sidebar account card, wide and narrow sidebar | `skins\main_layout.xml`: `Visible="False"` on `VipInfo` and `VipInfoShink` | default | verified on screen |
| 同传转写 and 知识宝库 tabs (live interpretation, knowledge base; not part of translation) | sidebar | `main_layout.xml`: `Visible="False"` on `TongchuanTab`, `NotebookTab` and the spacer `NotebookTabSpace`; the page files stay | default; `-KeepFeatureTabs` keeps them | verified on screen |
| NEW badge on 知识宝库 | sidebar | `main_layout.xml`: `IconNotify` removed from `NotebookTab`, also when `-KeepFeatureTabs` keeps the tab | default | gone with the hidden tab; not yet seen with `-KeepFeatureTabs` |
| Red dot on 同传转写 | sidebar | `main_layout.xml`: `IconNotify` and `IconNotifyGray` removed from `TongchuanTab`, also when `-KeepFeatureTabs` keeps the tab; the word book reminder dot stays | default | gone with the hidden tab; not yet seen with `-KeepFeatureTabs` |
| Bottom tool row (AIBox工具箱, AI写作, 论文工具, 降重降AI) | home view | a rule appended to `resultui\html\css\237.css` hides `.more-entrance-panel` | default | verified on screen |
| SVIP tip next to the character counter | query box, near the length limit | `237.css`, `.showNums-vip-tips` | default | applied, not yet seen |
| AI助手 button | home view, top right | `237.css`, `.icon-AI` | default; `-KeepInWindowAI` keeps it | verified on screen |
| AI toolbar under a translation (译文润色, 论文去重, 内容扩写) | translation result | `237.css`, `.ai-toolbar-container` | default; `-KeepInWindowAI` keeps it | applied, not yet seen (no translation typed) |
| SVIP bubble on the 高级 model | model selector, on hover | `resultui\html\css\1038.css`, `.vip-tips`; both models stay selectable | default | applied, not yet seen; the model selector stays |
| Ad under dictionary results (广告) | result page | `resultui\html\css\4441.css`, `.promo-ad`; `-BlockAdHosts` also sinks `gorgon.youdao.com` and `conv.youdao.com`, the two hosts only the ad SDK uses, in the hosts file | rule default; hosts option | rule and hosts applied, not yet seen (no lookup typed) |
| Corner ad window | screen corner | `corner.html` becomes a read-only empty page | default | applied, not yet seen |
| VIP hover card | account card, on hover | `vipPopup.html` becomes a read-only empty page; the hidden 会员特惠 button also removes the hover target | default | applied, not yet seen |
| AIBox page preloaded at every start | hidden AIBox window | `skins\ai_stroke_wnd_layout.xml`: start page set to `about:blank` | option `-BlockAIBoxPreload` | option, untested |

The startup popup ad, Windows notifications and the login reminder keep their earlier actions (the popup image cache placeholder, the notification switch, `-EnvSwitches`).

Why two of them are options: `-BlockAdHosts` changes the hosts file, which security products may flag, and it is machine-wide, so Youdao ads in browsers go too; it only works while names resolve through Windows, and a system proxy bypasses it. `-BlockAIBoxPreload` has not yet been tested against text select (划词), and the AIBox AI features stop with it.

Not removed:

- The 视频翻译 tab: not part of translation either, but the app turns it on from a server switch over the skin's default, so no skin edit holds.
- The 新版本 button in the title bar: the app shows it when an update is offered, so a skin edit would not hold; the updater is already blocked.
- The AI文档翻译·问答速读 wording on the drop zone: server text inside document translation, which stays.
- The free-quota dialogs and the VIP purchase window: they appear when a server-side quota runs out or after a click, and hiding them would not change the quota.
- The login reminder popup: only `-EnvSwitches` aims at it, and its effect is untested; the popup never appeared on the test machine.
- The text ad strip address stored in `config.db`: no file of 11.3.24.0 reads it, so nothing shows.
- These edits belong to the 11.3.24.0 files. An update ships a new version folder without them, and the script refuses the new version until it is analysed again.

They were first checked on copies of the files and in a dry run on a machine with every earlier block applied (all earlier blocks SKIP, 17 changes planned with every option, 0 failures). Then 1.1.0 was applied on a real machine with the defaults and `-BlockAdHosts`: Youdao starts, the main window renders, and the slots marked "verified on screen" are gone while the query box, the model selector, the document drop zone and the screenshot translation, word grab and text select entries stay. No lookup or translation was typed, so the slots marked "applied, not yet seen" are edited on disk but have not shown up on screen yet; try a lookup, a translation and text select after applying.

### Removed

- The opt-in switches that are now defaults: `-DisableAutoUpdateSetting`, `-RemoveDesktopAIHelper`, `-BlockPopupAdCache`, `-RemoveCrashReporter`, `-RemoveInstallDaemon`, `-KeepHijackSwitchesOff`, `-DisableUserImprovement`, `-RemoveAcademicHostKeys`, `-BlockAcademicExtension`, `-RemoveInputAssistant`, `-ExitOnClose`, `-MuteToasts`, `-BlockCornerAd`, `-BlockVipPopup`. PowerShell rejects these names now, and nothing runs.

### Kept as Options

- `-HideDeskBar`: the app wrote `isShowDeskBar=true` back at its next exit, so the edit does not hold; untick the floating ball in the app's settings instead.
- `-EnvSwitches`: user environment variables reach the app only after a new sign-in, and the core has not yet been tested with them in effect.

### Upgrading from 1.0.0

- Run the new `-Install` once: it applies the new defaults and replaces the saved options with the switches of that run.
- The empty folders 1.0.0 placed for the corner ad and VIP pages become empty-page stubs; the original files backed up by 1.0.0 stay in the backup and come back with `-Uninstall`.

## [1.0.0] - 2026-11-25

First public release, for NetEase Youdao Translate (网易有道翻译) desktop 11.3.24.0 only.

### Default Actions

- Block the auto-updater download: `%LOCALAPPDATA%\Yodao\DeskDict\updaters` becomes a read-only empty file (created even when the folder is missing).
- Block the academic accelerator's browser host: `Stable\YoudaoAcademic.exe` becomes an empty folder.

### Options

- `-DisableAutoUpdateSetting`, `-RemoveDesktopAIHelper`, `-BlockPopupAdCache`, `-RemoveCrashReporter` (the recommended set, soak-tested together with the defaults).
- `-RemoveInstallDaemon`, `-KeepHijackSwitchesOff`, `-DisableUserImprovement`, `-RemoveAcademicHostKeys`, `-BlockAcademicExtension`, `-RemoveInputAssistant`, `-ExitOnClose`, `-MuteToasts`, `-HideDeskBar`, `-BlockCornerAd`, `-BlockVipPopup`, `-EnvSwitches`.

### Behavior

- Dry run by default; `-Apply`, `-Install` and `-Uninstall` need an elevated PowerShell under your own account.
- `-Install` registers the task `YoudaoDebloat-Watch` (at logon and every 6 hours), which re-applies the blocks and re-creates deleted placeholders.
- Every change is journaled and backed up under `%ProgramData%\AppDebloat\youdao`; `-Uninstall` replays the journal in reverse.
- `config.ini` edits other than `AUTOUPDATE` wait until Youdao has exited, because the app rewrites the file from memory.
- Versions other than 11.3.24.0 are refused unless `-Force` is given.
