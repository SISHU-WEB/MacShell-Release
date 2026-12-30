# Changelog

All notable changes to **MacShell** are documented in this file.

## [2.2.0] - 2026-12-30

### Added (Major Update)
- **AI Quota Monitor Plugin (`src/AgentQuotaCore.cs`, `src/AgentQuota.cs`, `src/AgentQuotaStandalone.cs`, `tools/build-agentquota.ps1`)**:
  - Real-time multi-provider AI quota & usage monitoring integrated directly into the Menu Bar (with optional standalone `AgentQuota.exe` build).
  - Supports **Antigravity**, **Codex** (`5h` + weekly percentages), **WorkBuddy**, **DeepSeek**, **TRAE CN**, **Cursor**, **Gemini** (Cookie RPC), and **Doubao** (Cookie API); DPAPI-encrypted local credential storage with Per-Monitor DPI-aware secrets dialog.
  - Three compact 1:1 native Dock Liquid Glass views (`圆环` / `实时` / `统计`), draining remaining-quota blue outer ring + coral-red inner weekly ring, reversed pace mark, real local app icons, click-to-pin directly onto the Menu Bar (borderless icon + dual mini-ring + tabular monospace readout, red text when quota reaches `0`).
- **Real-Time Network Speed Monitor & Flow Popup (`src/NetSpeed.cs`, `src/NetSpeedPop.cs`)**:
  - Always-on dual-row Menu Bar upload/download readout (`↑` / `↓` crisp vector arrows, right-aligned tabular monospace, zero jitter, `KB/s·MB/s ↔ Kbps·Mbps` toggle, smart zero-double-counting across physical NIC vs VPN/TUN adapters like `Meta Tunnel`).
  - Click to open the 1:1 Dock Liquid Glass detail popup with hero rate cards, 60-second dual-line waveform chart, **TUN/VPN proxy vs direct traffic split + ratio bar**, **live SMTC media/video playback status (`NowPlaying`)**, unprivileged `GetExtendedTcpTable` **Top 4 active networked apps** with category & proxy routing pills, link speed, local IP, session totals, peaks, reset, Task Manager shortcut, and hide option.
- **Desktop Spaces / Right-Edge File Shelves (`src/DesktopShelves.cs`)**:
  - Dockable right-edge file spaces (`Ctrl+Alt+S`) with folder binding, drag-and-drop import/pull-out, grid/list view, sorting, wheel/middle-button smooth panning, free resize, and native Windows Explorer right-click `IContextMenu`.
  - **Window proximity auto-retract & right-edge hover pop-out**: uses `DWMWA_EXTENDED_FRAME_BOUNDS` to detect approaching/overlapping external windows (including maximized windows, while keeping true borderless fullscreen games/videos and screen captures hard-hidden) and snaps cleanly off-edge; pushing the mouse against the right edge pops the rail back out with live backdrop refraction.

### Changed & Improved
- **Menu Bar Zone Grouping & Dividers (`src/MacShell.cs`, `src/SettingsCenter.cs`)**:
  - Added dynamic `1px` vertical zone dividers (`BarZoneOf` / `DrawBarDivider`) cleanly separating `实时网速`, `AI 用量` (keeping `[✦]` grouped with pinned agents), `系统托盘图标`, and `电量/日期/时间`, configurable in Settings Center (`BarRightOrder` / `BarShow.*`).
- **Exact Control Center Hit Testing (`src/MacShell.cs`)**:
  - Tightened left-click Control Center activation to `slotRect[0].Contains(...)` matching the hover capsule 1:1 (blank areas, dividers, Wi-Fi, and battery no longer mis-trigger Control Center), and corrected Menu Bar right-click status menu mappings.
- **Tray Hover App Name & Multi-App Quit Workflow (`src/Tray.cs`)**:
  - Moved hovered app names out of the Menu Bar into a high-contrast bottom capsule directly beneath the tray icon grid (`共 N 个程序` when idle), preventing overlap with Menu Bar plugins.
  - Keeping Tray popup open after right-click **「退出 XXX」** with optimistic immediate icon removal and `ShouldClickAwayAt` / `lastExitTick` guards, allowing multiple background apps to be closed in sequence.
- **Stage Manager, Launchpad & Liquid Glass Polish (`src/StageManager.cs`, `src/Launchpad.cs`, `src/Mission.cs`, `src/DockGlass.hlsl`, `src/Toast.cs`)**:
  - Added Stage Manager `NotifyActivating` coordination, close button overlay with hover/press feedback, and smoother spring transitions; refined Launchpad pin sync sharing `DockForm` helpers; updated `DockGlass.hlsl` to zero-displacement 9-tap acrylic blur to eliminate edge chromatic ghosting; unified `BadgeRed = Dinggao.Red` in `Toast.cs`.
- **UI Layout Discipline (`AGENTS.md`)**:
  - Documented mandatory zero-overlap, Per-Monitor DPI Aware V2 (`GetDpiForWindow` + `GraphicsUnit.Pixel`), and live screenshot verification rules.

## [2.1.7] - 2026-12-26

### Added & Changed
- **Stage Manager (`src/StageManager.cs`, `tools/build.ps1`)**:
  - Added Stage Manager sidebar strip with DirectComposition window previews, cached caption/empty-state rendering, 2-pass ambient+cool shadows, and automatic preferred Chinese app naming (e.g., `douyin` → `抖音`).
- **Centered Liquid-Glass Notification Pill (`src/MacShell.cs`, `src/Toast.cs`)**:
  - Added a centered **「通知」** liquid-glass capsule in the top Menu Bar to toggle Notification Center (and pull-down), replacing the invisible `CENTER_HALF` hitbox and disabling left-click notification trigger on the right-side clock time.
- **Uniform Bold Rounded Typography (`src/MacShell.cs`, `src/SettingsCenter.cs`, `src/ShellMenu.cs`, `src/Toast.cs`, `src/StageManager.cs`)**:
  - Unified UI typography to `Noto Sans SC Bold (700)` + `MPlusRound700` across Menu Bar, Control Center, Settings Center, Launchpad, Stage Manager, Toast/Notice Center, Tray, Calendar, and Shell Menus; added `PairInfo` and bounded `measureCache` in `Dinggao` to cut per-frame GDI+ overhead.
- **Component Alignment & Spacing (`src/MacShell.cs`, `src/SettingsCenter.cs`, `src/Toast.cs`)**:
  - Unified Control Center subpages to `SUB_M=16 / SUB_W=432 / SUB_TOP=96 / SUB_ROW_H=52 / SUB_ROW_STEP=60 / SUB_FOOT_H=40`, aligned `MenuPopup` separator height (`8px`) and concentric hover pill radius with `ShellMenu`, aligned Calendar and Notification Center spacing, and cached Launchpad empty-state fonts.

### Removed & Optimized
- **Code Cleanup & Redundant Refresh Removal (`src/Mission.cs`, `src/MacShell.cs`, `src/Launchpad.cs`, `src/ShellMenu.cs`, `src/Tray.cs`)**:
  - Removed `MissionForm`, Virtual Desktops bar/menus, duplicate tray view, `PowerPop`, dead legacy Control Center grid code, duplicate P/Invokes/`RoundRect`, and unused helpers (`-2,500+` compiled lines).
  - Eliminated duplicate `WM_DISPLAYCHANGE` relayouts, shared `75ms` visible-window & full/max window snapshots between Menu Bar and Dock, throttled redundant topmost/live-glass/screen polling, and skipped unchanged `Tray.SaveSnap` copies.
- **Pending Module Updates**:
  - Includes DesktopTidy incremental shortcut sync, Launchpad, Toast, Tray, and Updater refinements.

## [2.1.6] - 2026-12-19

### Added & Changed
- **Rounded iPhone-Style Typography (`src/MacShell.cs`, `assets/fonts/`, `tools/build.ps1`)**:
  - Embedded SIL OFL 1.1 subsetted `M PLUS Rounded 1c` (`400`/`500`/`700`) font resources and implemented baseline-aligned mixed Latin/digit + CJK rendering (`Dinggao.Label` & `Dinggao.Measure`) across Menu Bar, Control Center, Settings Center, Launchpad, Mission Control, Toast/Notice Center, Tray, and Shell Menus.
- **Snappier Dock Auto-Hide (`src/MacShell.cs`)**:
  - Shortened post-leave Dock hold buffer (`need`: `22` → `3` ticks / ~240ms) and collapse animation duration (`380ms` → `190ms`), clearing `hoverIndex` and tooltips immediately when the cursor exits rapidly.
- **Expanded Notification Cards (`src/Toast.cs`)**:
  - Widened & thickened `NoticeBar` (`580×136`) and `NoticeCenter` (`W=680`, `102px` tall cards with 2-line body wrapping and stronger dark-glass contrast backing).

### Fixed
- **150% DPI Text & Hover Alignment (`src/MacShell.cs`, `src/SettingsCenter.cs`, `src/ShellMenu.cs`, `src/Tray.cs`)**:
  - Fixed `Dinggao.FontPx` to convert `Point` fonts using live `g.DpiY / 72f` instead of hardcoded `96f`, fixing vertical text and hover pill misalignment on scaled displays (`144 DPI`), plus optical CJK/Latin centering and compact multi-line stride.
- **Settings Center, Traffic Lights & Close Buttons (`src/SettingsCenter.cs`, `src/Toast.cs`, `src/Launchpad.cs`, `src/Mission.cs`)**:
  - Aligned sidebar rows, centered `[|]` sidebar toggle icon, added centered vector arrows in layout pills, rendered crisp dark `×`/`−`/`+` symbols with hover-scaled `TrafficRect` hitboxes, unified vector `GfxUtil.DrawCloseX`, and aligned close-button hitboxes in `NoticeBar` & `NoticeCenter`.
- **NowPlaying Icon Reset (`src/NowPlaying.cs`)**:
  - Exposed `IconKey` and updated `SetAppIcon` cleanly even when no app icon is resolved.

## [2.1.5] - 2026-12-15

### Added & Changed
- **Custom MacShell App Icon (`assets/macshell.ico`, `macshell.png`, `macshell_white.png`, `macshell.svg`)**:
  - Designed a minimal dark squircle + pure-white counter-clockwise 90° rotated-W icon (`16..128` 32bpp BMP-DIB + `256` PNG ICO + transparent pure-white PNG/SVG variants).
  - Embedded `/win32icon:assets\macshell.ico` in `tools/build.ps1` and wired `Native.AppIcon()` to `GlassForm` and `NotifyIcon` (`tray.Icon`) while preserving the menu bar's top-left Windows emblem.

## [2.1.4] - 2026-12-15

### Added
- **In-App GitHub Update Notifier & Self-Updater (`src/Updater.cs`)**:
  - Background check at startup and every 6 hours against `SISHU-WEB/MacShell-Release` (TLS 1.2 + Web redirect fallback if REST API rate-limits).
  - Pops `NoticeBar` toast & logs to `NoticeCenter` when a new release is available; clicking jumps directly to **控制中心 → 通用与维护** with an unread sidebar dot indicator.
  - One-click **「立即更新」** in **控制中心 → 通用与维护** downloads the release archive, strictly verifies SHA-256 checksums for both ZIP and extracted `MacShell.exe`, swaps binaries with rollback protection, preserves `apps.txt` / settings / `notices.txt` / `desktop_backup/`, and restarts automatically.

### Fixed
- **Tray Multi-Process Exit (`src/Tray.cs`, `src/MacShell.cs`)**:
  - Replaced single-name `Process.GetProcessesByName` with full process-tree collection (`Native.CollectAppProcessTree`) + hidden-window `WM_CLOSE` + child-first cleanup and stale UIA filtering, fixing Electron / multi-process tray apps (such as WorkBuddy) failing to exit cleanly.
- **Tray Empty-Tooltip App Matching (`src/Tray.cs`, `src/MacShell.cs`)**:
  - Prioritized apps that own live Win32 `NotifyIcon` / `TrayIcon` host windows and explicit `InitialTooltip=""` + `UID` entries while deprioritizing child helpers of already-shown tray apps, preventing `WeChatAppEx` from hijacking `SakuraCat`'s empty-tooltip tray button.
- **Launchpad Discovery (`src/Launchpad.cs`, `src/MacShell.cs`)**:
  - Preserved non-UWP Win32 `shell:AppsFolder` entries and Start Menu `.url` game shortcuts alongside installed desktop apps.

## [2.1.0] - 2026-12-15

- Fixed a 184 px notification sampling offset after slide-in and refresh.
- Added an opaque settings window with an isolated glass preview and moved recycle bin polling off the UI thread.
- Replaced WGC with background window sampling and D3D11 vertical refraction with CPU fallback.
- Updated Dock and Launchpad, media integration and the Finder and Launchpad icons.
- Added a portable Windows x64 package, default Dock layout, self-signed executable, checksums and recovery instructions.

## [2.0.0] - 2026-12-08

### Added
- **60fps GPU Liquid Glass Engine (`src/GpuCapture.cs`)**: Pure .NET 4.x Direct3D 11 + WinRT `Windows.Graphics.Capture` pipeline feeding a precomputed `LensMap` SDF refraction, RGB chromatic dispersion, and Fresnel rim renderer.
- **macOS 26 Tahoe Floating Control Center**:
  - Frameless independent Liquid Glass islands (Wi-Fi, Bluetooth, Mobile Hotspot, Now Playing media card, Focus / DND, Night Shift eye-care, MicGuard, Brightness & Sound sliders, Dark/Light mode toggle, Airplane mode, Power Saver / Battery, Settings, and More Controls drawer).
  - Pre-baked island surface cache (`ccIslandCache`) cutting frame render time from ~60ms to `< 2ms`.
  - Background startup state prewarming (`WarmupStateAsync`) for instant 0ms active indicators on open.
  - Real-time bidirectional sync with hardware brightness and CoreAudio volume hotkeys.
- **One-Click Build Script (`tools/build.ps1`)**: Compiles all 8 source files with WinRT metadata at `/warn:4` with zero warnings and restarts cleanly.
- **Zero-Delay Boot Autostart (`tools/setup-autostart.ps1`)**: High-priority logon scheduled task setup.

### Changed
- **Borderless Top Menu Bar**: Removed the opaque/glass top bar strip in favor of floating translucent typography; moved power actions (Sleep / Restart / Shut Down / Lock) to the top-left Windows menu; kept the bar visible over non-maximized windows.
- **Icon Polish**: Added optical bounding-box trimming, 22.37% squircle framing for square tiles, and macOS SF Symbols-inspired vector geometry across Control Center.
- **Dock & Launchpad Physics**: Upgraded Dock magnification and Launchpad entrance to damped harmonic spring physics (`MacSpec.SpringStep`) and fixed drag-to-dock spring-loading.

### Fixed
- Eliminated `WH_MOUSE_LL` mouse-hook freeze risk in `ControlCenter` by replacing it with zero-hook click-away, foreground-change, and `Esc` dismissal.
- Fixed black-box UWP icon alpha rendering in Launchpad via `HBitmapToArgb`.
- Reduced peak RAM and LOH GC churn via persistent `CreateDIBSection` surfaces and reusable capture buffers (~58 MB steady-state).
