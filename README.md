# 🎵 LX Music Fluent Dark

**让洛雪音乐拥有更简洁、更现代的暗色界面。**

LX Music Desktop 第三方界面美化项目，采用炭黑、深灰与薄荷绿配色，融入 Windows 11 Fluent Design 风格。

无需手动配置主题，替换 `app.asar` 即可体验完整美化效果。

## 📥 下载

**最新版本：v1.2.2**

[⬇️ 下载 LX Music Fluent Dark v1.2.2](https://github.com/mousensei/LX-Music-Fluent/releases/latest)

适用平台：Windows  
基础软件：LX Music Desktop 2.12.7

## 📸 界面预览

![首页预览](screenshots/home.png)

![榜单预览](screenshots/charts.png)

![播放详情预览](screenshots/player.png)

![设置页预览](screenshots/settings.png)

## ✨ 美化特色

- 🌙 **现代暗色界面**：采用炭黑与深灰配色，整体更加简洁舒适。
- 💚 **薄荷绿强调色**：优化播放按钮、进度条及选中状态。
- 🪟 **Fluent Design 风格**：圆角、柔和阴影与半透明效果。
- 🎵 **播放器美化**：优化播放栏、弹窗及播放界面。
- 🎤 **桌面歌词美化**：优化歌词字体、颜色、布局及显示效果。
- 🎨 **主题整合**：内置完整主题样式，无需手动设置颜色。

## 📦 安装方法

**第一步：下载文件**

前往 [Releases 发布页面](https://github.com/mousensei/LX-Music-Fluent/releases/latest)，下载 `app.asar`。

**第二步：找到安装目录**

1. 完全退出 LX Music，包括系统托盘中的进程。
2. 打开 LX Music 的安装目录。
3. 进入 `resources` 文件夹。

**第三步：替换文件**

1. 找到原版 `app.asar`。
2. 将原文件复制到其他位置进行备份。
3. 将下载的新版 `app.asar` 放入 `resources` 文件夹。
4. 替换原来的 `app.asar`。

**第四步：启动软件**

重新启动 LX Music，即可体验完整的 Fluent Dark 美化界面。

无需额外创建主题，也无需手动调整颜色。

## 🔄 恢复原版

1. 完全退出 LX Music。
2. 打开安装目录下的 `resources` 文件夹。
3. 将备份的原版 `app.asar` 放回。
4. 重新启动软件。

## 📋 更新日志

### v1.2.2

- 适配 LX Music Desktop 2.12.7（Windows），进一步整合优化样式与运行时性能。
- 侧边栏「设置」入口沉底并添加分隔线与主导航区隔，选中胶囊指示器同步对齐。
- 抬升搜索联想下拉框的浮层明度与顶边高光，修复顶栏搜索输入不弹出联想提示的问题。
- 优化自定义 Tooltip 手感，连续划过相邻图标时支持预热瞬时切换。
- 优化 Windows 横屏无框桌面歌词：悬停光标改为抓取手势，未锁定悬停时淡入轻量衬底与顶部纯图标控制胶囊（上一首 / 播放暂停 / 下一首 / 锁定），强化双层柔和文字阴影以提升浅色背景可读性。

[查看完整发布说明](https://github.com/mousensei/LX-Music-Fluent/releases/tag/v1.2.2)

### v1.2.1

- 适配 LX Music Desktop 2.12.7（Windows）。

### v1.2.0

- 适配 LX Music Desktop 2.12.6（Windows）。
- 精简歌单首页和详情页，突出「播放全部」，将下载、添加到歌单等单曲操作移入「⋯」菜单。
- 在播放详情页集中调整歌词字号、对齐和偏移；桌面歌词支持当前行放大、平滑滚动和位置记忆。
- 歌单和排行榜优先使用缓存，歌单加载失败时可在当前页面重试。
- 精简设置分类，将自定义音源管理移到独立的「音源」页。

[查看完整发布说明](https://github.com/mousensei/LX-Music-Fluent/releases/tag/v1.2.0)

### v1.1.0

- 优化多个页面的整体视觉效果。
- 美化桌面歌词界面。
- 优化字体、颜色及界面布局。
- 完善暗色主题与薄荷绿配色。
- 整合主题样式，无需用户手动配置。
- 优化整体视觉一致性。

### v1.0.0

- 首个正式版本发布。
- 初步实现 Fluent Dark 暗色界面。
- 优化首页、播放器及排行榜。
- 支持自定义主题颜色。

## ⚠️ 注意事项

- 本项目为第三方 UI 美化项目，与 LX Music 官方无关。
- 目前适用于 LX Music Desktop 2.12.7（Windows）。
- 不保证兼容其他软件版本。
- 软件更新可能覆盖美化文件。
- 替换前请务必备份原版 `app.asar`。

## ❤️ 致谢

感谢 [LX Music Desktop](https://github.com/lyswhut/lx-music-desktop) 原项目及其贡献者。

本项目仅对软件界面进行美化，不改变原项目的归属及版权。
