# 光渡 Lightferry v1.1.3

新增 ARRI 与 Apple 摄影机品牌及元数据识别，加入单副本静音提醒偏好并加固逐文件完整性校验，同时全面打磨项目详情触控板手势、面板动画与界面细节。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.3/Lightferry_1.1.3_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/) · [全部版本](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### 新增与改进

- 补齐 ARRI 与 Apple 摄影机品牌及元数据识别（涵盖 QuickTime、MXF、ARRIRAW V3 与 EXIF 字段），并收紧旧版 MXF 文本标签的识别边界，避免普通非 ARRI 素材被误标为 ARRI。
- 在「设置 › 拷贝与校验」中新增「仅 1 份副本时不标注意提示」开关（默认关闭）：单盘工作流在全部文件逐批校验通过后，可以更平和的中性状态显示，但绝不会将单副本误标为可安全格式化。
- 优化项目详情触控板下拉收起手感，并让主要面板与浮层动画在操作过程中可随时流畅打断。
- 收紧说明图标的悬停提示响应速度，优化设置页通知与授权卡片布局，并统一设置页六语文案标点。

### 修复

- 加固单副本素材的逐文件完整性校验与逐批身份核对，重验进行中或遇到失败、取消时及时撤销过期结论，混合风险、缺证与记录异常仍会准确提醒。
- 修复项目详情收起后触控板惯性滚动穿透回项目库的问题，以及面板反复开合、关闭新建项目同时打开项目压层、淡出残留与焦点交接问题。
- 修复设置页更新按钮与界面行内加载转圈图标偏位的问题。

---

Adds ARRI and Apple camera brand and metadata recognition, introduces a quiet single-copy reminder preference backed by stricter per-file integrity checks, and polishes trackpad dismissal, interruptible panel transitions, and Settings details.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.3/Lightferry_1.1.3_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/?lang=en) · [Pricing](https://lightferry.app/pricing/?lang=en) · [License portal](https://lightferry.app/account/?lang=en) · [All versions](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### Added & Improved

- Added ARRI and Apple camera brand and metadata recognition across QuickTime, MXF, ARRIRAW V3, and EXIF fields, and tightened legacy MXF ASCII parsing so ordinary non-ARRI clips are not mislabeled as ARRI.
- Added a "Quiet single-copy notice" toggle (off by default) under Settings › Copy & Verification, letting verified single-drive workflows display a calmer neutral status without ever marking a single copy safe to format.
- Refined trackpad pull-to-dismiss on project details and made major panel and overlay transitions smoothly interruptible mid-motion.
- Snappier hover tooltips on info icons, cleaner notification and license card spacing in Settings, and consistent punctuation across all six interface languages.

### Fixed

- Strengthened per-file integrity checks and batch-level verification for single-copy media, immediately revoking stale verdicts during re-verification or after failures and cancellations while keeping real risk warnings intact.
- Fixed trackpad momentum scrolling bleeding through into the project library after dismissing project details, along with repeated sheet transition races, new-project layering overlap, faded overlay remnants, and focus handoff issues.
- Fixed vertical alignment of inline loading spinners across Settings and the interface.

---

需要 macOS 13.1 及以上的 Apple Silicon Mac。安装包已通过 Apple Developer ID 签名与公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买，见[价格](https://lightferry.app/zh-cn/pricing/)。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、拷贝或归档进行中不会安装更新。请保留原卡和另一份可靠备份。问题反馈：[Issues](https://github.com/Sorasukiawa/lightferry/issues)；不便公开的问题请发邮件到 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac with macOS 13.1 or later. Signed with Apple Developer ID and notarized. Project organization and presets are free forever, and each task type includes 3 free trial tasks; after that a purchase is required, see [Pricing](https://lightferry.app/pricing/?lang=en). Use the DMG for manual installs; the `.app.tar.gz`, `.sig`, and `latest.json` files serve in-app updates. Updates are not installed while a card offload, copy, or archive is running. Keep the original card and another reliable backup. Report issues on [Issues](https://github.com/Sorasukiawa/lightferry/issues), or email [support@lightferry.app](mailto:support@lightferry.app) for anything private.
