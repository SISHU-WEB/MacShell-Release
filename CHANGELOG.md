# Changelog

All notable binary releases of **MacShell** are documented in this file.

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
