# Ting Reader Flutter

Ting Reader Flutter 是听悦的跨平台客户端，用于连接 Ting Reader 服务端，提供书架、书单、下载、本地离线播放和沉浸式播放体验。

## 源作者项目

https://github.com/dqsq2e2/ting-reader-flutter  感谢大佬开源

## Windows 系统集成

### 系统媒体会话（SMTC）

Windows 端通过 `smtc_windows` 发布系统媒体会话，播放状态、章节元数据（标题/作者/专辑/封面）和时间轴会随播放实时同步，可被系统媒体浮窗、键盘媒体键以及第三方控制器（如灵动岛类工具）识别和控制。

- 已启用控制：播放、暂停、上一章、下一章。
- 未启用控制：停止、快进、快退；系统侧拖动进度（seek）暂不响应。
- 会话仅在 Windows 平台初始化；初始化失败只记录日志，不影响应用内播放。
- 桥接依赖 Rust：`smtc_windows` 为 ffi 插件，构建时由 cargokit 编译原生库；`flutter_rust_bridge` 通过 `dependency_overrides` 锁定为与 codegen 一致的 2.11.1，升级时需同步调整。

### 最小化到托盘

Windows 端提供原生托盘图标（Win32 `Shell_NotifyIcon`），关闭或最小化主窗口时可隐藏到通知区域，播放与系统媒体控制保持可用。

- 行为可选：退出程序 / 最小化到任务栏 / 最小化到托盘，配置入口为「我的 → 个性化设置 → 桌面窗口 → 关闭主窗口时」，随账号设置同步。
- 双击托盘图标还原主窗口；右键菜单提供「显示主界面」和「退出软件」，退出走正常进度上报流程。
- 资源管理器重启后托盘图标自动恢复；托盘图标添加失败时不会隐藏窗口，避免界面丢失。


## 开源协议

本项目采用 [GNU Affero General Public License v3.0](LICENSE) 协议（SPDX：`AGPL-3.0-only`）。
