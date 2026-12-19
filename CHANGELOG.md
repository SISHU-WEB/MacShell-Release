# Changelog

All notable binary releases of **MacShell** are documented in this file.

## [2.1.6] - 2026-12-19

- **Rounded iPhone-Style Typography**: Embedded subsetted SIL OFL 1.1 `M PLUS Rounded 1c` (`400`/`500`/`700`) Latin & numeric glyphs with baseline-aligned CJK rendering across the Menu Bar, Dock tooltips, Launchpad, Control Center, Settings Center, Mission Control, Tray popover, Notifications, and Shell Menus.
- **High-DPI Alignment & UI Polish**: Fixed 150% DPI vertical text/hover misalignment, centered Control Center / Settings Center sidebar rows & `[|]` collapse glyph, added crisp `×`/`−`/`+` traffic light symbols with hover-scaled hitboxes, centered vector arrows in layout pills, and unified clean vector `×` close buttons with aligned hitboxes.
- **Thicker Notification Cards**: Expanded the top notification banner (`580×136`) and Notification Center (`680px` wide, `102px` tall cards with 2-line body wrapping and stronger contrast).
- **Snappier Dock Auto-Hide**: Reduced post-leave Dock retract wait (~240ms) and collapse animation duration (`190ms`), clearing hover states immediately when the pointer exits quickly.

## [2.1.5] - 2026-12-15

- Added official **MacShell application icon** (pure-white counter-clockwise 90° rotated-W emblem on a dark squircle tile for `MacShell.exe`, taskbar/Alt+Tab windows, and Windows system tray, plus transparent white PNG & SVG vector assets in `assets/`).

## [2.1.4] - 2026-12-15

- Added built-in GitHub update notifications (`NoticeBar` + `NoticeCenter`) and one-click SHA-256-verified self-update inside Control Center (`控制中心 → 通用与维护 → 版本与在线更新`) against `SISHU-WEB/MacShell-Release`, preserving user `apps.txt`, `macshell_settings.txt`, `notices.txt`, and `desktop_backup\`.
- Fixed tray exit for Electron and multi-process apps (such as WorkBuddy) by tracing the full descendant process tree, closing hidden message/notify windows, performing child-first termination, and filtering lingering UIA ghost buttons.
- Fixed empty-tooltip tray icon matching (such as `SakuraCat` being misattributed to `WeChatAppEx`) by ranking native tray-host windows (`Electron_NotifyIconHostWindow`, `*TrayIcon*`) and explicit empty-tooltip `UID` registrations while deprioritizing child helpers of already-shown tray apps.
- Improved Launchpad discovery to preserve non-UWP Win32 `shell:AppsFolder` shortcuts and Start Menu `.url` game launchers.

## [2.1.3] - 2026-12-15

- Added automatic first-launch Desktop app tidying (`DesktopTidy`): moves software shortcuts (`.lnk`, `.appref-ms`, and game/app `.url` launchers) off the Desktop into Launchpad while leaving all user files, documents, folders, and folder/file shortcuts untouched on the Desktop.
- Added lossless pre-tidy desktop backup in `desktop_backup\` (`original_desktop_snapshot.txt`, Explorer desktop icon layout registry snapshot `desktop_layout.dat`, and `manifest.txt` + original shortcut files).
- Extended Launchpad scanning & Dock pinning to index stowed desktop apps (preserving command-line arguments, ClickOnce apps, and game/app `.url` launchers) with deduplication against Start Menu entries.
- Added toggle and one-click **立即收纳桌面 / 恢复桌面原状 / 打开桌面备份** actions in Control Center (`通用与维护`), tray menu shortcuts, and an optional desktop-restore prompt when choosing **退出 MacShell（恢复原状）**.

## [2.1.2] - 2026-12-15

- Replaced periodic PowerShell toast polling (`powershell.exe` every 4.5s) with in-process WinRT `UserNotificationListener` event subscription for zero child-process overhead and instant notification updates.
- Replaced full-drive `SHQueryRecycleBin` shell crawling with an O(1) Win32 `FindFirstFileW` check across fixed drives, cutting idle disk reads by >99.9% and eliminating ~430ms periodic stalls when the Recycle Bin contains thousands of items.
- Unified `RefreshRunning()` window scanning into a single `EnumWindows` pass using `[ThreadStatic]` buffers, eliminated periodic `Process.GetProcesses()` / `GetProcessById()` large-object heap allocations, and scoped headless tray-process matching via `CreateToolhelp32Snapshot`.
- Added 16x16 pixel signature deduplication in `Backdrop.FeedWinSnap` to skip redundant scaling and Dock glass recomposition on static foreground windows while preserving full 60fps animation and 80ms hotzone responsiveness.

## [2.1.1] - 2026-12-15

- Improved Dock occlusion and Z-order handling: Dock auto-hides when overlapped by visible windows or the expanded/dragged Control Center settings window, fixes false-positive desktop detection on snapped layouts, keeps Windows native context menus above the shell, and keeps previews, stacks, tooltips, and popups reliably above the Dock and Launchpad.
- Reduced UI latency across Settings Center sliders and window dragging via debounced disk saves and batched live updates.
- Moved Tray UIA3/process polling, audio output switching, accessibility state probing, and detached app launching off the UI thread, and removed blocking sleeps from Dock and Mission Control focus switching.

## [2.1.0] - 2026-12-15

- Fixed a 184 px notification sampling offset after slide-in and refresh.
- Added an opaque settings window with an isolated glass preview and moved recycle bin polling off the UI thread.
- Replaced WGC with background window sampling and D3D11 vertical refraction with CPU fallback.
- Updated Dock and Launchpad, media integration and the Finder and Launchpad icons.
- Added a portable Windows x64 package, default Dock layout, self-signed executable and checksums.

## [2.0.0] - 2026-12-08

### Added
- **Liquid Glass Engine**: Direct3D 11 shader refraction with CPU fallback, RGB chromatic dispersion, and Fresnel rim lighting.
- **macOS 26 Tahoe Floating Control Center**: Frameless independent Liquid Glass islands (Wi-Fi, Bluetooth, Mobile Hotspot, Now Playing media card, Focus / DND, Night Shift eye-care, MicGuard, Brightness & Sound sliders, Dark/Light mode, Airplane mode, Power Saver / Battery, Settings, and More Controls).
- **Pre-baked Island Surface Cache & Warmup**: Fast popup opening and real-time bidirectional volume/brightness sync.

### Changed
- **Borderless Top Menu Bar**: Translucent typography with Windows menu power/tool actions.
- **Icon & Motion Polish**: Optical bounding-box trimming, squircle framing, and damped harmonic spring physics across Control Center, Launchpad, and Dock.

### Fixed
- Eliminated Control Center mouse-hook freeze risk in favor of hook-free click-away, foreground-change, and `Esc` dismissal.
- Fixed UWP icon alpha rendering in Launchpad and lowered idle memory usage via reusable capture surfaces.
