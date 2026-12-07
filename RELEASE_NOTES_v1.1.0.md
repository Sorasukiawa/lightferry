# 光渡 Lightferry v1.1.0

每张卡能不能格式化，在通知、侧栏、任务中心和项目里都看得见；回读校验更快，切到后台也不降速，并支持 120Hz 高刷屏。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.0/Lightferry_1.1.0_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/) · [全部版本](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### 新增

- 「能不能格式化」处处看得见：拷完的通知、侧栏、任务中心、项目卡片和项目详情都直接写出结论；还没复核的卡在侧栏显示「N 张卡待复核」，「还不能格式化」的通知不会自动消失。
- 项目库新增「需处理」筛选：没拷完、校验没通过或只有一份副本的项目会在卡片上标出来。
- 菜单栏新增「前往」：⌘1–⌘6 切换各页，⌘0 打开任务中心；项目库支持方向键和右键菜单，预设编辑可以撤销。

### 改进

- 插回待复核的卡时，光渡会照实提示上次的情况，并把「补做存储卡复核」放在最前面。
- 回读校验更快：读取和比对同时进行，内置盘约快 21%；拷卡、归档、转码期间光渡切到后台也不会被系统降速。
- 支持 ProMotion 120Hz 高刷屏；打开、收起和弹出的动画统一成一套更顺的手感。
- 清理本地副本时关掉项目详情，项目卡片和侧栏上也能看到进度。

### 修复

- 修复某个 NAS 或外接盘卡住时，查看能不能格式化、导出报告和邮件提醒会让整个光渡跟着卡住的问题。
- 修复插回待复核的存储卡时，被当成新卡提示拷贝的问题。
- 修复部分文字对比度不足、主按钮悬停时变灰、提示框弹出过快等界面问题。

### 升级须知

- 最低系统改为 macOS 13.1：macOS 13.0 自带的系统组件显示不了光渡的部分界面。还在用 13.0 的话，请先在「系统设置 › 通用 › 软件更新」升级系统，再更新光渡。

---

Whether each card is safe to format now shows in notifications, the sidebar, Tasks, and your projects. Read-back verification is faster, keeps full speed in the background, and the app runs at 120 Hz on ProMotion displays.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.0/Lightferry_1.1.0_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/?lang=en) · [Pricing](https://lightferry.app/pricing/?lang=en) · [License portal](https://lightferry.app/account/?lang=en) · [All versions](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### New

- See at a glance whether a card is safe to format: completion notifications, the sidebar, Tasks, project cards, and project details all state the verdict. Cards still waiting for a re-read show as "N awaiting re-read" in the sidebar, and "Not safe to format yet" notifications stay until you dismiss them.
- A new Needs Attention filter in Projects: projects with an unfinished offload, failed verification, or only one copy are flagged on their cards.
- A new Go menu: ⌘1–⌘6 switch pages and ⌘0 opens Tasks. Projects supports arrow keys and a context menu, and preset edits can be undone.

### Improved

- When you reinsert a card that is waiting for a re-read, Lightferry tells you what happened last time and puts Re-Read Card first.
- Faster read-back verification: reading and comparing now run at the same time, about 21% faster on the internal drive. Offloads, archives, and transcodes keep full speed when Lightferry is in the background.
- 120 Hz on ProMotion displays, with one consistent, smoother feel for opening, closing, and pop-up animations.
- While a local copy is being cleaned up, its progress shows on the project card and in the sidebar even after you close project details.

### Fixed

- Fixed an unresponsive NAS or external drive freezing all of Lightferry while checking whether a card is safe to format, exporting a report, or sending an email alert.
- Fixed a reinserted card that was waiting for a re-read being treated as a new card to offload.
- Fixed low-contrast text, primary buttons turning gray on hover, tooltips appearing too quickly, and other interface issues.

### Before you upgrade

- Lightferry now requires macOS 13.1: the system components in macOS 13.0 cannot display parts of the interface. If you are still on 13.0, update macOS in System Settings › General › Software Update before updating Lightferry.

---

需要 macOS 13.1 及以上的 Apple Silicon Mac。安装包已通过 Apple Developer ID 签名与公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买，见[价格](https://lightferry.app/zh-cn/pricing/)。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、拷贝或归档进行中不会安装更新。请保留原卡和另一份可靠备份。问题反馈：[Issues](https://github.com/Sorasukiawa/lightferry/issues)；不便公开的问题请发邮件到 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac with macOS 13.1 or later. Signed with Apple Developer ID and notarized. Project organization and presets are free forever, and each task type includes 3 free trial tasks; after that a purchase is required, see [Pricing](https://lightferry.app/pricing/?lang=en). Use the DMG for manual installs; the `.app.tar.gz`, `.sig`, and `latest.json` files serve in-app updates. Updates are not installed while a card offload, copy, or archive is running. Keep the original card and another reliable backup. Report issues on [Issues](https://github.com/Sorasukiawa/lightferry/issues), or email [support@lightferry.app](mailto:support@lightferry.app) for anything private.
