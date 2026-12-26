<div align="center">

# MacShell

**在 Windows 11 上，用顶部菜单栏、Dock 和启动台管理应用与窗口。**

[下载最新便携版 (v2.1.7)](https://github.com/SISHU-WEB/MacShell-Release/releases/download/v2.1.7/MacShell-v2.1.7-win-x64.zip) · [全部版本与校验文件 (含 v2.1.6 / v2.1.5 / v2.1.4 / v2.1.3 / v2.1.2 / v2.1.1 / v2.1.0)](https://github.com/SISHU-WEB/MacShell-Release/releases) · [中文操作手册](README_ZH.md) · [English](README_EN.md)

</div>

<img src="docs/screenshots/v2.1/launchpad.png" alt="启动台分页显示应用，下方 Dock 可直接切换到常用程序">

MacShell 是一款适用于 Windows 11 x64 的免费桌面效率工具（仅分发编译版本，不公开源码）。它在运行期间隐藏系统任务栏，保留资源管理器和 Windows 原生右键菜单。你可以从 Dock 打开应用、在菜单栏调整系统状态，也可以随时退出并恢复任务栏。

## 第一次运行

1. 前往 [Releases](https://github.com/SISHU-WEB/MacShell-Release/releases/latest) 下载 Windows 11 x64 便携包（当前最新 `v2.1.7`，历史版 `v2.1.6` / `v2.1.5` / `v2.1.4` / `v2.1.3` / `v2.1.2` / `v2.1.1` / `v2.1.0` 同在 Releases 中）与 `SHA256SUMS.txt`。
2. 按[下载与验签指南](docs/DOWNLOAD.md)核对文件。程序使用项目自签名证书，Windows 可能提示未知发布者。请勿将证书加入受信任根或关闭系统防护。后续发布修复版后（`v2.1.4+` 老版本已可自动收到通知），可直接在 **控制中心 → 通用与维护 → 立即更新** 中在线更新。
3. **重要提醒（手动或使用 AI Agent 协助下载前必读）**：
   - 下载并首次启动 `MacShell.exe` 后，程序会自动将**桌面上的软件快捷方式**收纳到启动台，同时**完整保留桌面原有文件、文档与文件夹**供你自行整理。
   - **请务必保留原始桌面信息以便随时还原**：无论你是亲自下载还是通过 Agent 自动安装配置，建议先确认留存原始桌面记录。MacShell 首次整理前也会自动在程序目录 `desktop_backup\` 下生成原始桌面信息快照（`original_desktop_snapshot.txt`）、桌面图标布局备份（`desktop_layout.dat`）与快捷方式原件备份。如果之后不习惯，可随时在 **控制中心 → 通用与维护 → 恢复桌面原状**、托盘右键 **恢复桌面原状**，或选择 **退出 MacShell（恢复原状）** 一键还原原有桌面内容。
4. 完整解压至可写目录，保留 `assets` 和 `apps.txt`，运行 `MacShell.exe`。默认 Dock 包含访达、启动台、下载和回收站。下图展示的是自定义布局。
5. 退出时点左上角四格图标，选择 **退出 MacShell**。也可在托盘菜单里选择 **退出 MacShell（恢复原状）**（可选择一并还原已收纳的桌面软件图标）。

## 从 Dock 开始

<img src="docs/screenshots/v2.1/dock-blue.png" alt="自定义 Dock，左侧是访达和启动台，右侧是下载和回收站">

- **打开与切换**　访达打开用户主目录，启动台列出应用。图标下的小圆点表示应用正在运行。悬停可查看名称，有可用窗口时还能预览窗口。
- **固定与排序**　从启动台把应用拖进 Dock，或右键选择“固定到 Dock”。按住图标左右拖动即可换位。需要长期保留正在运行的临时图标时，右键选择“在 Dock 中保留”。
- **下载与回收站**　点下载文件夹，最近修改的文件沿扇形展开，悬停查看文件名。回收站支持打开、拖入文件和确认清空。

<img src="docs/screenshots/v2.1/tip-blue.png" alt="鼠标悬停在启动台图标上，图标放大并显示名称">

### 按名称搜索应用

点击启动台或菜单栏放大镜，直接输入关键字。用方向键选择，按 **Enter** 打开，按 **Esc** 退出。新装的程序没有出现时，按 **F5** 重新扫描。

<img src="docs/screenshots/v2.1/results.png" alt="在启动台输入 code 后的筛选结果">

## 顶部菜单栏

<img src="docs/screenshots/v2.1/menubar.png" alt="左侧为系统入口和应用菜单，右侧为托盘、输入法、网络、搜索、控制中心、电池与日期时间">

| 入口 | 打开后可以做什么 |
| --- | --- |
| 左上角四格图标 | 打开主控制中心、系统设置、任务管理器及电源操作 |
| 前台应用旁的菜单 | 访问文件、编辑、显示、前往、窗口及帮助命令，实际操作取决于前台应用 |
| 右侧箭头与输入法指示 | 展开托盘应用，切换输入状态 |
| 放大镜与双滑杆 | 搜索应用，打开快捷控制中心 |
| 日期与时钟 | 点日期翻看月历，点时间或菜单栏中部空白处查看通知 |
| **Ctrl + Alt + ↑** | 进入任务视图，选择窗口、切换虚拟桌面或查看托盘常驻应用 |

## 两个控制中心，分别管什么？

### 右上角双滑杆 · 调整当前状态

<table>
<tr>
<td width="43%" align="center">

<img src="docs/screenshots/v2.1/controls.png" alt="控制中心的网络、媒体、勿扰、亮度、音量与系统快捷按钮" width="340">

</td>
<td valign="top">

**连接**<br>
查看 Wi-Fi 网络和蓝牙设备，使用移动热点。具体能力依赖系统权限与硬件。

**媒体与声音**<br>
查看当前媒体信息，切换曲目或暂停。拖动音量滑块，点扬声器静音，点“声音”旁的箭头选择输出设备。

**显示与专注**<br>
调整亮度，切换勿扰、护眼和麦克风保护。底部提供深色模式、飞行模式（联动 Wi-Fi 和蓝牙）、节能及 Windows 设置入口。

**更多控制**<br>
打开实时字幕、辅助功能、无线投放、屏幕投影、音量合成器及就近共享。

<img src="docs/screenshots/v2.1/more.png" alt="更多控制抽屉，包含六项系统功能" width="265">

</td>
</tr>
</table>

### 左上角四格图标 → 控制中心 · 定制桌面

主控制中心采用不透明底色，调节玻璃时文字保持清晰。左下角的预览框用固定图案展示参数变化，方便比较同一个位置的透光、折射和描边。

<img src="docs/screenshots/v2.1/appearance.png" alt="主控制中心的外观与玻璃页，可调节五项参数，左下角显示预览">

| 顶部菜单栏 | 控制中心布局 |
| --- | --- |
| <img src="docs/screenshots/v2.1/menu-settings.png" alt="顶栏高度、图标排序和显示开关"> | <img src="docs/screenshots/v2.1/layout.png" alt="媒体位置、声音滑块顺序、模块显示与排序"> |
| 调节菜单栏高度，排列或隐藏右侧图标。 | 交换媒体卡片与网络区的位置，调整模块顺序及弹窗偏移。 |
| **Dock 与交互** | **通用与维护** |
| <img src="docs/screenshots/v2.1/motion.png" alt="Dock 图标大小、悬停倍率与侧栏设置"> | <img src="docs/screenshots/v2.1/maintenance.png" alt="恢复默认、刷新背景、恢复隐藏项及配置目录"> |
| 设置图标尺寸、放大倍率和侧栏悬停展开。 | 在线检查并一键更新版本、刷新玻璃、恢复隐藏项、收纳或还原桌面。 |

## 通知、日历与托盘

| 顶部通知横幅与通知中心 | 月历与托盘 |
| --- | --- |
| <img src="docs/screenshots/v2.1/notification.png" alt="通知横幅示例"><br><img src="docs/screenshots/v2.1/notices.png" alt="通知中心的消息列表、勿扰与清除"> | <img src="docs/screenshots/v2.1/calendar.png" alt="日历与日期设置入口" width="290"><br><img src="docs/screenshots/v2.1/tray.png" alt="展开的系统托盘图标" width="340"> |
| 悬停暂停横幅收起。通知中心可以逐条关闭、清除列表或开启勿扰。 | 月历可前后翻月。托盘可以打开常驻应用，右键查看更多操作。 |

截图来自 MacShell 2.1 系列中文界面。网络、媒体和通知使用示例数据。应用排列、设备状态、日期和可用开关会因电脑而异。[查看完整操作与快捷键](README_ZH.md)

## 兼容性与使用风险

- 玻璃通过后台窗口取样和 Direct3D 11 着色器实现垂直折射，支持 CPU 回退。受保护窗口、截图浮层和混合 DPI 环境仍可能出现延迟、空白或错位。
- 播放控制依赖播放器提供的 Windows 媒体会话。通知同步需要系统授权。程序目录可能包含通知正文和本机路径，请勿直接分享整个使用过的目录。
- **软件按现状提供。在适用法律允许的范围内，使用者自行承担使用风险及可能造成的损失。** 更新前请先保存工作并备份配置。[下载校验与卸载说明](docs/DOWNLOAD.md) · [问题反馈](https://github.com/SISHU-WEB/MacShell-Release/issues)

## 分发与许可

本仓库仅面向终端用户分发已编译安装包、校验文件与使用指南，**源代码暂不开源**。程序需 Windows 11 x64 与系统内置 .NET Framework 4.x 运行环境。[更新日志](CHANGELOG.md) · [下载与恢复说明](docs/DOWNLOAD.md)

[使用条款 (LICENSE)](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)。MacShell 为独立项目，与 Apple 和 Microsoft 无官方隶属关系。
