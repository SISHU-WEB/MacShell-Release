# MacShell for Windows 11

[中文首页](README.md) · [Download Latest v2.1.7 (Windows x64)](https://github.com/SISHU-WEB/MacShell-Release/releases/download/v2.1.7/MacShell-v2.1.7-win-x64.zip) · [All Releases & Checksums (incl. v2.1.6 / v2.1.5 / v2.1.4 / v2.1.3 / v2.1.2 / v2.1.1 / v2.1.0)](https://github.com/SISHU-WEB/MacShell-Release/releases)

MacShell adds a menu bar, a Dock and a searchable application launcher to Windows 11. It hides the taskbar while running. File Explorer continues to handle desktop and file context menus, including multi-selection, Shift actions and shell extensions.

This public repository distributes **compiled portable binary releases and user documentation only** (closed-source freeware; source code is not published here).

<img src="docs/screenshots/v2.1/launchpad.png" alt="Launchpad with the search field, application grid and Dock">

## Start and exit

Download the portable ZIP (`v2.1.7` latest, or `v2.1.6` / `v2.1.5` / `v2.1.4` / `v2.1.3` / `v2.1.2` / `v2.1.1` / `v2.1.0`) and `SHA256SUMS.txt` from [Releases](https://github.com/SISHU-WEB/MacShell-Release/releases). Check the SHA-256 hashes before running. The project uses a self-signed certificate, so Windows may report an unknown publisher. Do not install it as a trusted root or disable security protections. Starting with `v2.1.4`, MacShell checks for new fixes automatically, shows a notification banner when an update arrives, and supports one-click SHA-256-verified self-updating inside **Control Center → 通用与维护**.

> **Desktop Tidying & Backup Reminder (for manual or AI-Agent-assisted installs):** On first launch, MacShell automatically moves **software shortcuts** on your Desktop into Launchpad while **keeping your personal files, documents, and folders** on the Desktop. If you download or set up MacShell using an AI Agent (or manually), **preserve your original desktop info and keep the `desktop_backup\` folder**. MacShell automatically saves an original snapshot (`original_desktop_snapshot.txt`), Explorer icon layout (`desktop_layout.dat`), and moved shortcuts before tidying—you can restore everything in one click anytime from **Control Center → 通用与维护 → 恢复桌面原状**, the tray menu, or when exiting via **退出 MacShell（恢复原状）**.

Extract the entire folder to a writable location. Keep `assets` and `apps.txt` alongside `MacShell.exe` and run the executable. The default layout contains Finder, Launchpad, Downloads and Recycle Bin. The screenshots show a customized layout and the Chinese interface. Network, media and notification examples use sample data.

To restore the taskbar, open the four-square menu at the top left and select **退出 MacShell**, or choose **退出 MacShell（恢复原状）** in the tray. Back up your settings before upgrading.

## Dock and Launchpad

<img src="docs/screenshots/v2.1/dock-blue.png" alt="Customized Dock with running indicators">

Click Finder to open your user folder in Explorer. Dots mark running apps. Hover for names and available window previews. Drag pinned items horizontally to reorder them. Use the app menu to keep a running item in the Dock or unpin it without uninstalling the app.

<img src="docs/screenshots/v2.1/tip-blue.png" alt="Launchpad label and magnification on hover">

Click Downloads to fan out up to nine recently modified files. Hover for filenames and click to open. Use the folder menu to open Downloads directly. Drag files to the Recycle Bin or open it to review the contents before emptying it.

### Search and pin

Open Launchpad from the Dock or use the menu bar magnifier. Type a name or keyword to filter shortcuts, packaged Windows apps and system tools. Drag an app into the Dock or pin it from its context menu. Icons can be rearranged or hidden. The maintenance page restores hidden items.

<img src="docs/screenshots/v2.1/results.png" alt="Launchpad filtered by the query code">

| Key | Action |
| --- | --- |
| Arrow keys, Enter | Navigate the grid and open a result. Enter defaults to the first result |
| Page Up / Page Down | Change pages |
| F5 | Rescan applications |
| Esc | Dismiss Launchpad |

## Menu bar and task overview

<img src="docs/screenshots/v2.1/menubar.png" alt="Application menus on the left, system indicators on the right">

| Entry | Action |
| --- | --- |
| <img src="docs/screenshots/v2.1/menu.png" alt="System menu" width="210"> | The four-square menu opens MacShell settings, Windows settings, Task Manager, device and disk management, Run and power commands. Adjacent menus expose commands for the foreground app. |
| Input indicator and status icons | Switch input mode or right-click supported indicators for task-specific commands. Scroll over the volume indicator when enabled to adjust volume. |
| Tray arrow | Activate resident apps and use their available context actions. The MacShell tray menu can toggle the Dock or taskbar, refresh glass and rescan apps. |
| Date and clock | Click the date for a monthly calendar with navigation and a link to Windows date settings. Click the clock or the empty center of the bar for notifications. |

<img src="docs/screenshots/v2.1/tray.png" alt="Tray popover" width="395">
<img src="docs/screenshots/v2.1/calendar.png" alt="Monthly calendar" width="290">

**Ctrl + Alt + ↑** opens the window overview. Use the virtual desktop strip at the top, click a thumbnail or navigate with arrows and Enter. Scroll to browse. Tab switches between windows and tray apps. Esc exits. Middle-click, the close button and Delete can close windows. Save your work first.

## Quick controls

Click the two sliders at the top right to adjust the current session.

| Main panel | More controls |
| --- | --- |
| <img src="docs/screenshots/v2.1/controls.png" alt="Network, media, focus, display and audio controls" width="335"> | <img src="docs/screenshots/v2.1/more.png" alt="Additional Windows controls" width="345"> |

- **Connectivity** opens the Wi-Fi and Bluetooth lists and provides a mobile hotspot switch.
- **Media** shows available artwork and track details. Previous, play/pause and next depend on the player's Windows media session.
- **Sound and display** provide volume and brightness sliders. Click the speaker to mute or the arrow next to Sound to switch output devices. Brightness support depends on your display.
- **Focus** pauses MacShell banners, toggles eye comfort and controls microphone protection. Protection helps prevent virtual audio devices from taking over the default input. Windows manages app recording permissions.
- **System shortcuts** include dark mode, airplane mode (Wi-Fi and Bluetooth), energy saving and Windows Settings.
- **More controls** opens live captions, accessibility, wireless casting, display projection, the per-app volume mixer and nearby sharing.

### Notifications

Hover to pause a banner. Open the notification list to review messages, dismiss individual entries, clear the list or enable Do Not Disturb. Windows permissions and individual app settings affect availability.

<img src="docs/screenshots/v2.1/notification.png" alt="Sample notification banner" width="475">

<img src="docs/screenshots/v2.1/notices.png" alt="Sample notification list" width="515">

## Customize the desktop

Open **控制中心** from the four-square menu at the top left. This resizable settings window uses an opaque background. A local glass sample stays visible in the appearance sidebar so you can compare adjustments against a fixed pattern.

<img src="docs/screenshots/v2.1/appearance.png" alt="Opacity, darkness, saturation, highlight and rim controls">

- **Appearance** controls opacity, darkening, saturation, top highlights and rim intensity.
- **Menu bar** changes the height, visibility and order of status indicators.
- **Control layout** swaps the media and network cards, reorders sliders and sections, hides optional rows and adjusts popup offsets.
- **Dock and interaction** adjusts icon size and hover magnification. Choose 1.00× to disable magnification. The collapsed sidebar can reopen on hover.
- **Maintenance** checks for and installs GitHub updates (`立即更新`), restores defaults, refreshes the background, reveals hidden apps, tidies/restores desktop shortcuts, or opens the configuration folder.

| Menu bar | Control layout |
| --- | --- |
| <img src="docs/screenshots/v2.1/menu-settings.png" alt="Menu bar settings"> | <img src="docs/screenshots/v2.1/layout.png" alt="Panel ordering and placement"> |
| **Dock and interaction** | **Maintenance** |
| <img src="docs/screenshots/v2.1/motion.png" alt="Size and hover settings"> | <img src="docs/screenshots/v2.1/maintenance.png" alt="Maintenance actions"> |

## Requirements, distribution and terms

Requires **Windows 11 x64** and the built-in **.NET Framework 4.x**.

Background window sampling feeds a Direct3D 11 vertical refraction shader with CPU fallback. Protected windows, screenshot overlays and mixed display scaling may still cause blank or delayed samples. Hardware support and system policies affect individual controls.

Local files can contain notification text and application paths. Remove personal data before [reporting an issue](https://github.com/SISHU-WEB/MacShell-Release/issues). The software is provided as is. You assume the risks of use to the extent permitted by law.

[Verification and recovery](docs/DOWNLOAD.md) · [Changelog](CHANGELOG.md) · [Terms (LICENSE)](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
