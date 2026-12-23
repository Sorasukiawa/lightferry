# 光渡 Lightferry v1.1.4

修复项目详情页关闭时尾段弹簧回落动画被提前截断、直接瞬收硬切回项目列表的问题，恢复平滑减速落位手感。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.4/Lightferry_1.1.4_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/) · [全部版本](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### 修复

- 修复项目详情页关闭返回项目列表时，尾段弹簧回落动画在交接阶段被提前截断、卡片直接瞬收硬切回原位的问题，恢复自然连贯的平滑减速落位手感。
- 完整保留 v1.1.3 引入的触控板惯性防穿透、面板快速重开与切换、键盘焦点交接及系统「减弱动态效果」保护。

---

Fixes an issue where closing project details cut the final spring landing animation short and snapped abruptly back to the project library, restoring a smooth decelerating settle.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.4/Lightferry_1.1.4_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/?lang=en) · [Pricing](https://lightferry.app/pricing/?lang=en) · [License portal](https://lightferry.app/account/?lang=en) · [All versions](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### Fixed

- Fixed an issue where closing project details interrupted the final spring landing animation during handoff back to the project library, causing an abrupt snap instead of a smooth decelerating settle.
- Preserves all v1.1.3 protections including trackpad momentum scroll blocking, rapid sheet reopening and switching, keyboard focus handoff, and Reduced Motion support.

---

需要 macOS 13.1 及以上的 Apple Silicon Mac。安装包已通过 Apple Developer ID 签名与公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买，见[价格](https://lightferry.app/zh-cn/pricing/)。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、拷贝或归档进行中不会安装更新。请保留原卡和另一份可靠备份。问题反馈：[Issues](https://github.com/Sorasukiawa/lightferry/issues)；不便公开的问题请发邮件到 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac with macOS 13.1 or later. Signed with Apple Developer ID and notarized. Project organization and presets are free forever, and each task type includes 3 free trial tasks; after that a purchase is required, see [Pricing](https://lightferry.app/pricing/?lang=en). Use the DMG for manual installs; the `.app.tar.gz`, `.sig`, and `latest.json` files serve in-app updates. Updates are not installed while a card offload, copy, or archive is running. Keep the original card and another reliable backup. Report issues on [Issues](https://github.com/Sorasukiawa/lightferry/issues), or email [support@lightferry.app](mailto:support@lightferry.app) for anything private.
