# MacShell 下载、验证与更新

适用于 Windows 11 x64 桌面环境。本公开仓库仅分发编译后的便携程序包、校验文件与使用文档，**不包含源代码**。首次使用前，请保存工作并备份原配置。建议先手动运行，确认退出后任务栏能正常恢复，再考虑设置开机启动。

**使用风险自担。** 本软件按现状提供，不承诺持续可用、兼容所有环境或完全无故障。在适用法律允许的范围内，使用者自行承担下载、安装、运行和卸载产生的风险及损失，包括配置丢失、显示异常、操作中断和数据丢失。作者的责任范围以随附的 [LICENSE](../LICENSE) 和适用法律为准。

## 1. 选择下载文件

进入 [SISHU-WEB/MacShell-Release 的 Releases 页面](https://github.com/SISHU-WEB/MacShell-Release/releases)（最新版本为 [v2.2.0](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.2.0)，历史归档含 [v2.1.7](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.7) / [v2.1.6](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.6) / [v2.1.5](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.5) / [v2.1.4](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.4) / [v2.1.3](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.3) / [v2.1.2](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.2) / [v2.1.1](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.1) / [v2.1.0](https://github.com/SISHU-WEB/MacShell-Release/releases/tag/v2.1.0)）。

| 文件 | 用途 |
| --- | --- |
| `MacShell-v2.2.0-win-x64.zip`（或历史版本对应 ZIP） | 含已签名程序、素材、通用 Dock 配置、公钥证书及文档，普通用户下载此项 |
| `SHA256SUMS.txt` | 校验 ZIP、公钥证书及解压后的程序 |
| `MacShell.cer` | DER 格式的公开签名证书，供核对发布密钥 |

只从本发布页下载。不要运行来历不明的二次打包程序。无需提供密码、令牌或管理员凭据。

## 2. 校验文件与签名

在下载文件夹打开 PowerShell，先核对 ZIP 的 SHA-256 与发布页及 `SHA256SUMS.txt` 是否一致。

```powershell
Get-FileHash .\MacShell-v2.2.0-win-x64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

完整解压到当前用户可写的独立文件夹。在包含 `MacShell.exe` 的目录执行以下命令。

```powershell
Get-FileHash .\MacShell.exe, .\MacShell.cer -Algorithm SHA256
$sig = Get-AuthenticodeSignature .\MacShell.exe
$sig | Format-List Status, StatusMessage
$sig.SignerCertificate | Format-List Subject, Thumbprint, NotBefore, NotAfter
```

- 签名主体为 `CN=MacShell (SISHU-WEB)`。RSA 3072，Authenticode 文件摘要为 SHA-256。
- 证书 SHA-256 为 `A74BA3D88BC85E47FAD64500316B42A79109B852E0688698822F065ED7E26A04`。
- Windows 证书指纹为 `BF269E3CE26ADF887AF632C02FD13873E10F4C34`。证书有效期为 2026-12-15 至 2028-12-15（北京时间），无第三方可信时间戳。
- 这是项目自签名证书，未经公共 CA 验证身份。系统可能报告不受信任或未知发布者。校验和只用于比对文件内容。请勿将证书导入受信任根、关闭系统防护或忽略安全告警。哈希不匹配、签名丢失、来源不明或无法确认时请停止运行，向维护者核实。

## 3. 运行与在线更新

1. 需系统自带的 .NET Framework 4.x。保留同层的 `assets` 和 `apps.txt`，双击 `MacShell.exe`。不要从压缩包内直接运行。程序常驻时会隐藏系统任务栏，使用顶部菜单和 Dock 进行操作。
2. 默认 Dock 包括访达、启动台、下载和回收站。已有实例会阻止重复启动。遇到双击无反应，请先检查托盘及任务管理器。
3. 首次启动会自动备份原有桌面信息并把桌面软件快捷方式收纳到启动台（桌面文档、文件夹与文件快捷方式均保留）。若您通过 AI Agent 下载或协助部署，请妥善保留程序目录下的 `desktop_backup` 文件夹；后续若不适应，可在「控制中心 → 通用与维护 → 恢复桌面原状」、托盘菜单「恢复桌面原状」或退出时选择一并还原桌面原有内容。
4. **控制中心一键在线更新（v2.1.4+）**：后续发布新修复版本后，MacShell 会在启动及后台定期检查 `SISHU-WEB/MacShell-Release` 并弹出顶部通知横幅；点击横幅或进入 **「控制中心 → 通用与维护 → 版本与在线更新」**，即可点击 **「立即更新」** 自动下载、核验 ZIP 与 `MacShell.exe` 的 SHA-256 哈希、无损替换程序并重启，完整保留个人 `apps.txt`、`macshell_settings.txt`、`notices.txt` 与 `desktop_backup` 目录。
5. 如从旧版（`v2.1.3` 及更早版本）手动升级：更新前先从托盘选择“退出 MacShell（恢复原状）”。保留旧目录作回滚备份，解压到新目录，并按需保留/复制旧版的 `apps.txt`、`macshell_settings.txt`、`layout.txt`、`tray.txt`、`launch_*.txt` 和 `desktop_backup` 目录。
6. 下载包不会自动设置开机启动。若需要，可在 Win+R 输入 `shell:startup`，放入指向固定安装目录中程序的快捷方式。修改安装路径时同步更新快捷方式。

## 4. 已知问题与处理

| 现象 | 处理方法 |
| --- | --- |
| 玻璃显示滞后、局部发黑或闪动 | 窗口取样依赖后台应用提供画面。受保护内容、硬件加速窗口、全屏切换和截图浮层可能产生空白或旧帧。退出浮层后等待刷新，必要时重启 MacShell |
| 图形驱动不兼容 | 退出程序，在 PowerShell 中运行 `$env:MACSHELL_GPU='0'` 后执行 `.\MacShell.exe` 测试 CPU 路径。关闭该终端后从资源管理器启动可恢复默认设置 |
| 多屏、远程桌面或缩放变化后错位 | 主要针对主显示器设计。显示参数稳定后退出并重新启动，暂未覆盖所有混合 DPI 组合 |
| 应用图标缺失、配置无法保存 | 检查目录写权限、素材和 `apps.txt`。移动应用后重新固定，退出后可将 `iconcache` 目录改名再启动 |
| 通知、媒体或系统开关不可用 | 检查系统通知权限、设备支持和播放器的系统媒体会话。部分软件不提供状态或控制接口，组织策略也可能限制访问 |
| 任务栏未恢复 | 优先正常退出。若进程无响应，按 Ctrl+Shift+Esc 打开任务管理器，结束 MacShell 后重新启动 Windows 资源管理器。仍异常时保存工作后注销并重新登录 |

## 5. 数据、退出与卸载

运行时会读取本机窗口、应用图标、壁纸、媒体及通知信息。玻璃取样可能包含可见窗口内容。通知标题与正文可能写入 `notices.txt`，应用路径、排序、设置和缓存保存在程序目录。检查更新仅向公开仓库 `SISHU-WEB/MacShell-Release` 发起只读 HTTPS 请求。临时诊断与更新缓存位于 `%TEMP%\macshell_*.log` 及 `%TEMP%\MacShell_update`。共享电脑上请注意访问权限，提交问题前遮盖个人信息。

先正常退出，确认任务栏恢复。删除自己创建的启动快捷方式。备份所需配置后移除程序目录即可完成卸载。

通过 [GitHub Issues](https://github.com/SISHU-WEB/MacShell-Release/issues) 提交版本号、Windows 版本、缩放、显卡、操作步骤、预期与实际结果。只附脱敏的截图或日志片段，不上传通知记录、私人应用列表或密钥。

## 6. 许可与归属

本软件为免费闭源桌面工具，请遵守随附 [LICENSE](../LICENSE) 条款并保留 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) 中的第三方声明。第三方商标及图标归相应权利人所有。MacShell 是独立项目，与 Apple、Microsoft 无官方隶属关系。

## English summary

This public repository distributes signed portable binary releases and documentation for Windows 11 x64 without source code. Download the portable ZIP and `SHA256SUMS.txt` from Releases. Compare the ZIP and extracted `MacShell.exe` hashes before running. Starting with v2.1.4, MacShell can check `SISHU-WEB/MacShell-Release` automatically, notify you on new fixes, and perform SHA-256-verified self-updates inside Control Center (`控制中心 → 通用与维护`) while keeping your `apps.txt`, settings, and `desktop_backup/`. The signer is self-signed without a trusted timestamp. Do not install the certificate as a trusted root or disable protection. The software is provided as is. See LICENSE and THIRD_PARTY_NOTICES.md.