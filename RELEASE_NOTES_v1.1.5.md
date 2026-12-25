# 光渡 Lightferry v1.1.5

全面优化底层拷卡写入、无缓存回读校验与归档速度，新增大型项目库列表虚拟化并提升界面整体流畅度，同时修复项目详情页展开半途打断时的无响应、半空停滞与正文闪现问题。

**[下载 DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.5/Lightferry_1.1.5_aarch64.dmg)** · [安装指南](https://lightferry.app/zh-cn/guides/) · [价格与购买](https://lightferry.app/zh-cn/pricing/) · [授权管理](https://lightferry.app/zh-cn/account/) · [全部版本](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### 改进

- **底层拷卡与校验提速**：全面优化拷卡写入、无缓存回读校验、本地归档、素材拷贝与独立复验流程，显著减少大量小文件、中文路径与任务收尾阶段的重复开销，在保持原有逐文件完整性校验与素材保护不变的前提下提升整体拷贝与校验效率。
- **百项目虚拟化与界面流畅度优化**：项目数超过 60 个时自动启用列表虚拟化与按需渲染，大幅降低大量项目滚动与任务进度刷新时的界面卡顿，加快日常启动响应。
- **多语言排版与视觉细节打磨**：补齐繁体中文与日文字体配置、动态数字等宽对齐、项目封面状态标签对比度加固及六语窄屏防溢出排版，统一弹窗与菜单键盘导航体验。

### 修复

- 修复项目详情页展开半途通过触控板下滑、宽屏遮罩下滑或按住顶部色块拖拽打断时无响应、半空停滞或回弹僵硬的问题。
- 修复项目详情页半途打断收起瞬间正文区域微缩上蹿闪现的问题，同时防止快速切换页面时的退场回调干扰，保持完整打开后正常关闭的平滑落位手感。

---

Significantly improves card offload, uncached read-back verification, and archive performance, adds virtualized rendering for large project libraries with smoother UI responsiveness, and fixes unresponsive interruptions, mid-air stalls, and brief content flashes when dismissing project details mid-open.

**[Download DMG · Apple Silicon Mac](https://github.com/Sorasukiawa/lightferry/releases/download/v1.1.5/Lightferry_1.1.5_aarch64.dmg)** · [Install guide](https://lightferry.app/guides/?lang=en) · [Pricing](https://lightferry.app/pricing/?lang=en) · [License portal](https://lightferry.app/account/?lang=en) · [All versions](https://github.com/Sorasukiawa/lightferry/blob/main/VERSIONS.md)

### Improved

- **Faster offload and verification engine**: Reworked core offload writing, uncached read-back verification, local archiving, media copy, and standalone verification pipelines to remove redundant overhead across small files, non-ASCII paths, and task wrap-up while keeping full per-file integrity checks and media protection intact.
- **Large library virtualization and smoother UI**: Automatically enables virtualized rendering when a library exceeds 60 projects, eliminates redundant UI redraws during active progress updates, and speeds up everyday startup.
- **Typography and multilingual polish**: Refined Traditional Chinese and Japanese font stacks, tabular numeric alignment, project cover status contrast across light and dark themes, six-language overflow guards, and consistent keyboard navigation in menus and modals.

### Fixed

- Fixed unresponsive interruptions, mid-air stalls, and abrupt bounce when interrupting a project detail sheet mid-open via trackpad scroll, wide-screen scrim scroll, or dragging the top header area.
- Fixed a brief scaled content flash when collapsing project details mid-open and guarded exit callbacks during rapid view switching, while keeping the smooth decelerating close settle when fully opened.

---

需要 macOS 13.1 及以上的 Apple Silicon Mac。安装包已通过 Apple Developer ID 签名与公证。项目管理与目录预设永久免费，每类任务可免费试用 3 次，之后需要购买，见[价格](https://lightferry.app/zh-cn/pricing/)。DMG 用于手动安装，`Lightferry_aarch64.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用。拷卡、拷贝或归档进行中不会安装更新。请保留原卡和另一份可靠备份。问题反馈：[Issues](https://github.com/Sorasukiawa/lightferry/issues)；不便公开的问题请发邮件到 [support@lightferry.app](mailto:support@lightferry.app)。

Requires an Apple Silicon Mac with macOS 13.1 or later. Signed with Apple Developer ID and notarized. Project organization and presets are free forever, and each task type includes 3 free trial tasks; after that a purchase is required, see [Pricing](https://lightferry.app/pricing/?lang=en). Use the DMG for manual installs; the `.app.tar.gz`, `.sig`, and `latest.json` files serve in-app updates. Updates are not installed while a card offload, copy, or archive is running. Keep the original card and another reliable backup. Report issues on [Issues](https://github.com/Sorasukiawa/lightferry/issues), or email [support@lightferry.app](mailto:support@lightferry.app) for anything private.
