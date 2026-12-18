# 光渡 Lightferry v1.1.2

优化首次启动欢迎动画的节奏与由糊变清过渡，让副本恢复失败原因一目了然，并修复多处界面显示、弹窗快捷键与慢盘及取消边界问题。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.2/Lightferry_1.1.2_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/) · [全部版本](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### 改进

- 优化首次启动欢迎动画的节奏与由糊变清过渡，收尾与进入主界面的衔接更自然顺滑。
- 从完好副本修复素材失败时，直接展示具体的失败原因，便于快速定位问题。

### 修复

- 修复在部分显示与缩放条件下品牌字标与进度环可能被轻微裁切的问题。
- 修复弹窗打开期间全局快捷键或重播欢迎动画可能误触发的问题。
- 修复外置盘或 NAS 响应缓慢时部分路径检查可能阻塞界面的问题。
- 修复中途取消或资料库恢复回退等边界场景下的计数、状态判定与保护问题。

---

Refines the first-launch welcome animation pacing and focus reveal, surfaces clear failure reasons when repairing files from a healthy copy, and fixes clipping, modal shortcut, slow-drive, and cancellation edge cases.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.2/Lightferry_1.1.2_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/?lang=en) · [Pricing](https://lightferry.app/pricing/?lang=en) · [License portal](https://lightferry.app/account/?lang=en) · [All versions](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### Improved

- Refined the first-launch welcome animation pacing and optical focus reveal for a smoother handoff into the main workspace.
- Surfaced specific failure reasons when repairing media from a healthy copy fails, making issues easier to diagnose.

### Fixed

- Fixed brand wordmarks and progress rings occasionally clipping under certain display and scaling conditions.
- Fixed global shortcuts and welcome-animation replay occasionally triggering while a modal dialog is open.
- Fixed slow external drives or NAS volumes briefly blocking the interface during path checks.
- Fixed edge cases in counts, status verdicts, and safeguards during cancellations and library rollback recovery.

---

需要 macOS 13.1 及以上的 Apple Silicon Mac。安装包已通过 Apple Developer ID 签名与公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买，见[价格](https://lightferry.app/zh-cn/pricing/)。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、拷贝或归档进行中不会安装更新。请保留原卡和另一份可靠备份。问题反馈：[Issues](https://github.com/Sorasukiawa/lightferry/issues)；不便公开的问题请发邮件到 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac with macOS 13.1 or later. Signed with Apple Developer ID and notarized. Project organization and presets are free forever, and each task type includes 3 free trial tasks; after that a purchase is required, see [Pricing](https://lightferry.app/pricing/?lang=en). Use the DMG for manual installs; the `.app.tar.gz`, `.sig`, and `latest.json` files serve in-app updates. Updates are not installed while a card offload, copy, or archive is running. Keep the original card and another reliable backup. Report issues on [Issues](https://github.com/Sorasukiawa/lightferry/issues), or email [support@lightferry.app](mailto:support@lightferry.app) for anything private.
