# Changelog

## 1.0.0 (2026-11-25)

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
