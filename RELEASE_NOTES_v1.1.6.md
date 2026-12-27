# 光渡 Lightferry v1.1.6

在任务中心换卡后，预检和拷卡都会使用新选的卡，还能分盘查看进度和重新校验后的结果。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.6/Lightferry_1.1.6_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/)

### 改进

- 同时拷到两块盘时，可以分别查看各盘的回读进度和校验结果，即使任务中断也能看出各盘已读了多少。
- 重新校验后，项目库、项目详情和任务中心会更新对应批次的结果，切回光渡窗口时还会核对加载中的批次，避免显示过期的「可以格式化」提示。
- 调整窗口大小后，项目网格会尽量保留当前浏览位置，重新显示被遮挡的窗口时，页面内容也能正常出现。
- 任务记录较多时，重新安排转码的等待时间更短，取消排队中的转码也更及时。

### 修复

- 修复归档重试后，项目详情偶尔又显示上一次尝试状态的问题。

---

Switching cards in Tasks now updates both preflight and offload, and you can track each drive separately and see which copies still need attention after a recheck.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.6/Lightferry_1.1.6_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/) · [Pricing](https://lightferry.app/pricing/) · [Manage your license](https://lightferry.app/account/)

### Improved

- When offloading to two drives, you can see read-back progress and verification results for each drive, including how much was read before an interruption.
- The project library, project details and Tasks reflect rechecks for the relevant batch. When you return to Lightferry, it rechecks batches that were still loading so you don’t see an outdated message saying it’s safe to format a card.
- When resizing the window changes the number of columns, the project grid helps you keep your place. Page content also reappears reliably when you return to a previously obscured window.
- Retrying transcodes is quicker with a long task history, and waiting jobs respond sooner when you cancel them.

### Fixed

- Fixed an issue where project details could show the status of an earlier archive attempt after a retry.

---

需要运行 macOS 13.1 或更高版本的 Apple Silicon Mac。应用和 DMG 已使用 Apple Developer ID 签名并通过 Apple 公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、文件拷贝或归档期间不会安装更新。请保留原卡和另一份可靠备份。可在 [Issues](https://github.com/Sorasukiawa/lightferry/issues) 反馈问题，涉及隐私请写信给 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac running macOS 13.1 or later. The app and DMG are signed with Apple Developer ID and notarized by Apple. Project management and folder presets are free. Each task type includes three free trials, after which a purchase is required. Use the DMG for manual installation. The app uses `Lightferry_aarch64.app.tar.gz`, `.sig` and `latest.json` for updates. Updates wait until offloads, file copies and archives finish. Keep the original card and another reliable backup. Report problems on [Issues](https://github.com/Sorasukiawa/lightferry/issues) or email [support@lightferry.app](mailto:support@lightferry.app) for private matters.
