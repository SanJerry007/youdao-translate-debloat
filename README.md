# NetEase Youdao Translate Debloat

**English** | [简体中文](README_CN.md)

This PowerShell script blocks popup ads and automatic updates in NetEase Youdao Translate (网易有道翻译) for Windows while keeping the desktop dictionary and translation tools.

[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)

## Quick Start

1. Download the packaged `youdao-translate-debloat-<version>.zip` from the [latest release](https://github.com/SanJerry007/youdao-translate-debloat/releases/latest). Extract it and open the folder containing `YoudaoDebloat.ps1`.
2. Double-click `一键去广告.cmd` and approve the administrator prompt using your usual Windows account. Select the features you want to keep, or press Enter for the defaults. The launcher applies the changes and schedules them to run again at sign-in and every six hours.
3. To restore your settings and remove the scheduled task, double-click `撤销.cmd`. Undo before updating Youdao or changing an earlier selection.

To preview the plan, open Windows PowerShell in the extracted folder. For a one-time apply or undo, quit Youdao from the tray and use an administrator PowerShell window.

```powershell
# Preview without administrator rights
powershell -NoProfile -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1

# Apply once
powershell -NoProfile -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Apply

# Undo
powershell -NoProfile -ExecutionPolicy Bypass -File .\YoudaoDebloat.ps1 -Uninstall
```

## Defaults and Keep Switches

The script blocks the updater and crash reporter, suppresses startup and corner ads, and hides VIP offers. Some server messages and in-process reporting remain.

| Default Change | Switch to Keep the Feature |
|---|---|
| Hide the AI Assistant button and translation result toolbar | `-KeepInWindowAI` |
| Hide the transcription and knowledge base tabs | `-KeepFeatureTabs` |
| Disable the desktop AI helper | `-KeepDesktopAIHelper` |
| Turn off input correction and AI writing in other apps | `-KeepInputAssistant` |
| Block the academic extension in Chrome and Edge (the browsers show “Managed by your organization”) | `-KeepAcademicExtension` |
| Remove Youdao from the File Explorer context menu | `-KeepContextMenu` |
| Prevent Youdao from setting itself as the default PDF reader | `-KeepPdfDefault` |
| Turn off launch at sign-in | `-KeepAutostart` |
| Turn off clipboard monitoring | `-KeepClipboardMonitor` |
| Quit when the window closes (word capture and hotkeys stop until Youdao reopens) | `-KeepTrayResidency` |

The [usage guide](docs/usage.md) covers additional options and side effects in Chinese.

## Verified Behavior

On Youdao 11.3.24.0 under Windows 11, the v1.1.0 check with `-BlockAdHosts` confirmed that the VIP offer and AI Assistant button disappeared. The translation input and document drop area remained visible. That check did not submit a word or document for translation. A separate two-day check of six early blocks recorded 13 scheduled runs with zero changes and zero failures. On other 11.3 builds, UI edits that no longer match are marked `PEND`. The default apply command refuses builds outside 11.3. [Verification record](docs/how-it-works.md#做过的耐久测试)

## Which Tool Fits?

| Tool | When to Use It | What It Does |
|---|---|---|
| [Youdao Translate Debloat](docs/usage.md) | Keep using Youdao with fewer ads and background components. | Hides promotions inside the translator and blocks its updater. |
| [PopKiller](https://github.com/lmg325586/PopKiller#功能特性) | Close a recurring popup window in a Windows app. | Matches windows by process name or window title and closes matches. |
| [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) | Choose which programs start automatically in Windows. | Lists startup entries and lets you disable individual entries by clearing a checkbox. |

## Acknowledgements and Citation

For an agent skill that builds a debloat script for another Windows app, see the [app-debloat installation instructions](https://github.com/SanJerry007/app-debloat#install). This script embeds app-debloat engine 1.8.1. [Citation](CITATION.cff) · [MIT License](LICENSE)

This project is independent of NetEase Youdao. Paid features still require the vendor's subscription.
