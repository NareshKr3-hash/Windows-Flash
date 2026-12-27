# Windows Flash

**Slow startup, a full drive, or apps that keep freezing?** Scan your Windows PC, find out what’s using its resources, and review each change before it runs.

**[Download WindowsFlash.exe](https://github.com/NareshKr3-hash/Windows-Flash/releases/latest/download/WindowsFlash.exe)** · [First-run guide](https://nareshkr3-hash.github.io/Windows-Flash/#how) · [Release notes and checksums](https://github.com/NareshKr3-hash/Windows-Flash/releases/latest)

Free to use · No sign-in · No usage tracking · Run from a folder or USB drive · Optional installation

## What’s new in v1.1.0.7

- **See what was removed.** Overview and Disk cleanup verify each file before counting it as removed. The results explain why files were skipped and show how much remains in the browser cache folders Windows Flash checked.
- **Stop cleanup safely.** Watch the file count as cleanup runs. Select **Stop cleanup** or close the window to skip the remaining work. Changes already made stay in place. If Windows is handling a system task, **Stop waiting** lets it continue in the background.

Close your browser before scanning and keep it closed until you’ve checked the results. Reopening the browser can create new cache files.

### Update from v1.1.0.6

Open Windows Flash while online. It checks for updates at launch. If it’s already open, select **Check for updates** in the left sidebar. Choose the yellow **Update to 1.1.0.7** button and confirm after the download is verified. Standalone copies restart. Installed copies open Setup to finish the upgrade. [See the illustrated upgrade guide](https://nareshkr3-hash.github.io/Windows-Flash/#new).

## Driver center

- **Compare driver sources.** Scan supported devices for offers from Windows Update, your PC maker (OEM) and Intel, NVIDIA or AMD. Yellow highlights indicate available updates. A gray button can still open details.
- **Choose one version per device.** Driver center counts each eligible device once in **Update all**. If several sources offer an update, choose one or uncheck the device to skip it. Optional Windows drivers stay separate. Firmware and review-only items are excluded.
- **Follow the download.** Direct downloads show the source, version, bytes received and percentage when the total size is known. You can switch tabs while the shared progress bar tracks the task.
- **Review before installation.** Windows Flash checks supported archives without launching the vendor setup wizard. It checks every selected driver backup before the first installation. If verification fails, it stops.

Supported catalogs cover selected Acer, ASUS, Dell, Gigabyte, HP, Lenovo and MSI models, Intel graphics and Wi-Fi, NVIDIA GeForce and AMD Radeon RX. Availability depends on the device and package. A scan checks listings without downloading a driver.

## More tools for a slow PC

- **One EXE** chooses the correct runtime for 32-bit or 64-bit Windows. Lightweight mode starts checked on 32-bit Windows and PCs with up to 4 GB of usable RAM. You can change it at launch.
- **Select recommended** picks eligible Windows caches, closed-browser caches and supported app cache resets. You still review and confirm changes. Temporary files, the Recycle Bin, system cleanup, closing apps and disabling startup entries stay manual.
- **Install all** in Maintenance groups eligible Windows updates. **Update all** in Driver center groups eligible drivers. Both leave optional and review-only offers out. Firmware stays review-only.
- **Driver backups and restore** let you review a previous version for one device. Windows Flash now checks the active driver directly with Windows to avoid showing a stale version after a change.

## Start with what’s happening

| What you notice | Where to start |
| --- | --- |
| Windows is slow after sign-in | Open **Startup apps**. Turn off an optional app, then compare your next sign-in. You can turn it back on. |
| Your PC freezes or takes a long time to respond | Check **Running apps**. In **Maintenance**, record 30 seconds during a slowdown and compare the same workload after making one change. |
| A program keeps crashing | Check for a relevant driver update. For supported closed apps, **App cache & recovery** lets you move a rebuildable cache into recovery and restore it later. |
| Your drive is almost full | Review **Disk cleanup** and use **File finder** to locate large or duplicate files. **Uninstall apps** opens the selected program’s uninstaller. |
| A driver update caused a problem | Open **Driver center → Restore drivers** using the account that approved the update. Review the installed and saved versions before restoring. |

The scan can help narrow down a slowdown. It cannot determine the cause of every freeze, crash or hardware failure.

## First scan

1. Open **WindowsFlash.exe**. For your own PC, choose **Start Standard**. Review the license and accept it if you agree.
2. Select **Scan my PC**. Read the report and choose individual fixes or **Select recommended**.
3. Select **Fix selected** to review and confirm. Registry findings are read-only. Back up important files first because regular cleanup can permanently delete files.

![Windows Flash offering Lightweight mode on a 2.5 GB Windows 10 test PC](modes.png)

**Standard** keeps preferences and maintenance history locally. **Technician** clears session notes at exit. Export a service report before closing if needed. Changes, saved reports, backups and recovery files can remain on the PC in both modes.

## Updates and recovery

- **App updates** require a writable folder for a standalone copy. Versions v0.9.4.3 through v1.1.0.4 have **Check for updates** under **Updates & license**. For earlier releases, close the app and open the new download. Choose **Install on this PC** for an optional per-user installation or upgrade.
- **Drivers** are backed up and verified before installation. If an export times out, the batch stops before installing drivers. Restore requires the original device, a newer installed version, a verified backup and the matching package still in Windows. It does not create a Windows restore point. Some changes need administrator approval or a restart.
- **Performance** can restore the latest saved profile or power-plan change. Supported cache resets have their own recovery copies. Discarding a recovery copy, ordinary cleanup and Windows updates are outside profile recovery.

## Compatibility and verification

Designed for Windows 10 (x86 or x64) and Windows 11 (x64) with .NET Framework 4.8 or later. Direct driver installation requires Windows 10 x64 build 19041 or later or Windows 11 x64, 12 GB of free space on the system drive and administrator approval.

**Direct driver installation is experimental.** Tests used live catalog listings and local sample archives. Native 32-bit Windows, live driver installation and rollback with vendor packages remain unverified for this build. Some vendor archives may be unsupported.

This is an **unsigned preview**. The in-app updater verifies a signed update manifest. The EXE itself has no publisher signature. See the [illustrated SmartScreen guide](https://nareshkr3-hash.github.io/Windows-Flash/#smartscreen) and [checksums](https://github.com/NareshKr3-hash/Windows-Flash/releases/latest/download/SHA256SUMS.txt). Stop if Windows reports a threat or you’re unsure.

Windows Flash keeps scan results on the PC. Driver scans may send model and operating system information to supported hardware suppliers. The automatic version check in Standard and Technician modes can share your IP address and current Windows Flash version with GitHub and its release hosts. Windows services may contact Microsoft. Read the [privacy notice](Privacy.txt) and [license](EULA.txt).

## Support

Naresh Kumar · Bangalore, India · cybernaresh180@gmail.com

Include your Windows version, Windows Flash version, mode and the action that triggered the issue. Keep private paths, credentials and personal reports out of public issues.

This repository contains release information, notices and a screenshot. GitHub’s automatic source archives contain those public files. Use **WindowsFlash.exe** to run the app.

Copyright © 2026 Naresh Kumar. All rights reserved. Share the official download link. Redistribution, resale, repackaging and rebranding require prior written permission. Third-party rights and mandatory legal exceptions are preserved. Windows Flash is independent and is not affiliated with Microsoft.
