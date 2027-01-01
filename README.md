# MVCleaner

[![Скачать MVCleaner.exe](https://img.shields.io/badge/Скачать-MVCleaner.exe-16803C?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/maxvoe93/MVCleaner/releases/download/v2.0.0-rc.1/MVCleaner.exe)


Windows 10 / 11 x64 · v2.0.0-rc.1 · Предварительная версия без цифровой подписи / Unsigned pre-release

[Русский](README_RU.md) · [Releases](../../releases) · [Feedback](../../issues)

Free Windows maintenance and diagnostics for Windows 10 (build 19041 or newer) and Windows 11 x64. By Maxim Voevodin (@maxvoe93). Previously distributed as CleanCore. No ads, registration, subscription or product telemetry. Source code is private.

**2.0.0 is an unsigned release candidate.** The current test matrix covers Windows 11 x64 with AMD graphics. Clean installation, upgrade, repair and removal on Windows 10 and 11 await testing in licensed virtual machines.

## Choose a download

Open Releases and check the version, release notes and signature status. A release marked Pre-release is a test build. The first public version was CleanCore 1.4.4. The following instructions apply to MVCleaner 2.0.0.

- **MVCleaner.exe** runs directly with a local profile. No separate .NET installation is needed.
- **MVCleaner-Portable.zip** must be extracted to a writable local folder. Keep Data next to the executable.
- **MVCleaner-Setup.msi** installs for the current user with a Start menu shortcut.

Download SHA256SUMS.txt alongside the selected file. Compare the entire hash with the output of `Get-FileHash .\MVCleaner.exe -Algorithm SHA256` using the appropriate filename. A matching checksum alone does not authenticate the publisher. Review the release notes before running unsigned software. Keep Windows security protections enabled.

## Upgrade from CleanCore

Exit all versions. Back up the entire profile and restore any important items before moving disks. EXE and MSI share `%LOCALAPPDATA%\CleanCore`. The MSI upgrade from 1.4.4 still needs validation on clean systems. Use an isolated Portable folder for a trial. For Portable, keep the same Data folder. Profiles from before 1.5 get a database backup during migration. Avoid running two versions together.

## What you can do

Review cleanup candidates and exclusions, inspect disk usage and duplicates, find games and caches, manage installed apps and startup entries, review hardware and SMART readings, open Windows tools and inspect operation history. Availability depends on hardware and Windows permissions.

Preview files before confirming. Exit apps when prompted. The MVCleaner bin and game bin keep files on disk until permanent deletion. External uninstallers and Windows tools have separate effects. Back up saves and important files first. F1 opens section help.

Use **About** to choose language, check GitHub for updates or preview a local diagnostic report. Update checks are optional. No report is sent automatically. See [Privacy](PRIVACY.md), [Security](SECURITY.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

## Feedback

Include version, Windows build, steps, expected behavior and actual result. Remove personal data before posting. Never upload profiles or full logs. For sensitive reports see SECURITY.md.
## Disk space history

Open “Where did my space go?”, select a local drive or folder and take a snapshot. Repeat later for the same location. Choose two snapshots or a period ending at the selected date and click Compare. Moves require a matching identity on the same NTFS volume. Non-comparable rows are excluded from totals. Parent folder growth includes child folders.

Switch charts between free space on the whole drive, selected folder size and cache categories. Cache detection uses known paths and names. The 90-day forecast requires a steady decline and at least five observations spanning seven days. It is an estimate.

History and schedule lets you remove snapshots or opt into daily or weekly scans for one location while the app runs. Recording stops at 60 snapshots or 512 MB. Snapshots contain paths and metadata only. New exclusions do not alter earlier snapshots. CSV exports contain full paths. Clearing history leaves your files intact.

## Why is my PC slow?

Open Monitoring and start a measurement. Reproduce the slowdown, then review the observation periods, evidence and suggested checks. The report distinguishes sustained load from short peaks. Missing counters are marked unavailable. Windows events cover the preceding 24 hours. Tool links take you to a relevant panel without running a command.
