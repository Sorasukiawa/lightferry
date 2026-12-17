# 光渡 Lightferry v1.1.1

小文件拷卡速度大幅提升，带来全新的首次启动欢迎体验、更顺手的进度与启动表现，并进一步加固历史校验、清卡判定与代理连接稳定性。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.1/Lightferry_1.1.1_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/) · [全部版本](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### 新增

- 全新首次启动欢迎开场与「帮助 › 重播欢迎动画」入口；日常打开零阻塞平滑入场，不打断工作。
- 资料库加入结构版本保护，防止误装不兼容的旧版本读写新资料库。

### 改进

- 大幅提升大量小文件的拷卡速度：本地 APFS 与带日志的 HFS+ 磁盘改为分批安全落盘，照片与大量小素材拷卡提速约 6 至 9 倍。
- 拷卡与文件拷贝进度条改用柔和渐变并消除切换瞬间的空白与跳动，界面动画与响应更跟手。
- 改进启动体验：主窗口待资料库准备就绪后再显示，启动被拦截时不再闪现空窗口，系统提示框按钮跟随界面语言。
- 授权激活、检查更新、邮件提醒与官方 LUT 下载支持 SOCKS5 代理。
- 底层桌面框架与运行环境升级（Tauri 2.13.1），提升 macOS 原生稳定性与 120Hz 高刷表现。

### 修复

- 修复外置盘或 NAS 响应缓慢时，补做存储卡复核可能短暂卡住界面的问题。
- 修复高负载下系统转码导出静默丢帧时未及时提示验证失败的问题，补齐输出帧数核对。
- 修复中途取消、重验或复核等复杂组合下历史校验与单批清卡判定的边界问题。
- 修复从完好副本恢复文件时，若回读校验中途取消或退化为缓存读仍可能被记为恢复通过的问题，改为严格要求完整绕缓存回读证据。
- 修复极少数情况下冷启动首屏短暂空白与确认对话框意外关闭时状态残留的问题。

---

Much faster offloads for thousands of small files, a new first-launch welcome experience, smoother startup and progress transitions, plus stronger verification safeguards and SOCKS5 proxy support.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.1/Lightferry_1.1.1_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/?lang=en) · [Pricing](https://lightferry.app/pricing/?lang=en) · [License portal](https://lightferry.app/account/?lang=en) · [All versions](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### New

- A new first-launch welcome intro with Help › Replay Welcome Animation, paired with an instant, non-blocking entrance on everyday launches.
- Library schema version protection to prevent older, incompatible builds from opening a newer library.

### Improved

- Significantly faster offloads for large batches of small files: batched safe flushing on local APFS and journaled HFS+ drives speeds up photo and small-file copies by roughly 6–9x.
- Smoother gradient progress bars with zero blank flicker or layout jump across offload and file-copy transitions.
- Cleaner startup: the main window now appears only after the library is ready—no blank window flash when startup is blocked—and system dialog buttons follow the app language.
- Added SOCKS5 proxy support for license activation, update checks, email alerts, and official LUT downloads.
- Updated the underlying desktop runtime (Tauri 2.13.1) for improved macOS stability and 120 Hz ProMotion smoothness.

### Fixed

- Fixed a slow NAS or external drive briefly freezing the interface when finishing a card re-read.
- Fixed silent frame drops during high-load system transcodes going undetected; exports now verify frame counts before publishing.
- Fixed edge cases in historical verification and per-batch format-safety verdicts across cancellations, re-verifications, and re-reads.
- Fixed copy repair from a healthy copy still marking a file as restored if post-copy readback was cancelled or fell back to cached I/O; repairs now require complete, non-degraded readback evidence.
- Fixed rare blank flashes on cold launch and dangling state when a confirmation dialog unmounts early.

---

需要 macOS 13.1 及以上的 Apple Silicon Mac。安装包已通过 Apple Developer ID 签名与公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买，见[价格](https://lightferry.app/zh-cn/pricing/)。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、拷贝或归档进行中不会安装更新。请保留原卡和另一份可靠备份。问题反馈：[Issues](https://github.com/Sorasukiawa/lightferry/issues)；不便公开的问题请发邮件到 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac with macOS 13.1 or later. Signed with Apple Developer ID and notarized. Project organization and presets are free forever, and each task type includes 3 free trial tasks; after that a purchase is required, see [Pricing](https://lightferry.app/pricing/?lang=en). Use the DMG for manual installs; the `.app.tar.gz`, `.sig`, and `latest.json` files serve in-app updates. Updates are not installed while a card offload, copy, or archive is running. Keep the original card and another reliable backup. Report issues on [Issues](https://github.com/Sorasukiawa/lightferry/issues), or email [support@lightferry.app](mailto:support@lightferry.app) for anything private.
