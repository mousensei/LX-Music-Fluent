<div align="center">

# LX Music Fluent Dark

**为洛雪音乐（LX Music Desktop）打造的炭黑 × 薄荷绿 Fluent Design 暗色主题**

[![Version](https://img.shields.io/badge/version-v1.2.2-111827?style=flat-square)](https://github.com/mousensei/LX-Music-Fluent/releases/tag/v1.2.2)
[![Base](https://img.shields.io/badge/LX%20Music-2.12.7-10B981?style=flat-square)](https://github.com/lyswhut/lx-music-desktop/releases/tag/v2.12.7)
[![Platform](https://img.shields.io/badge/platform-Windows-2563EB?style=flat-square)](#安装与恢复)
[![Install](https://img.shields.io/badge/setup-替换%20app.asar%20即用-7C3AED?style=flat-square)](#安装与恢复)

**[⬇️ 下载最新版 (`app.asar`)](https://github.com/mousensei/LX-Music-Fluent/releases/latest/download/app.asar)** · **[📋 发布说明 (v1.2.2)](https://github.com/mousensei/LX-Music-Fluent/releases/tag/v1.2.2)** · **[📦 所有版本](https://github.com/mousensei/LX-Music-Fluent/releases)** · **[English README](./README.en.md)**

</div>

---

## 界面预览

| 首页 | 排行榜 |
| :---: | :---: |
| ![首页预览](./screenshots/home.png) | ![榜单预览](./screenshots/charts.png) |
| **播放详情** | **设置页** |
| ![播放详情预览](./screenshots/player.png) | ![设置页预览](./screenshots/settings.png) |

---

## 设计与美化亮点

| 维度 | 优化内容 |
| --- | --- |
| **炭黑 × 薄荷绿配色** | 以炭黑、深灰为基底，搭配高辨识度薄荷绿强调播放按钮、进度条与选中胶囊，久看不累眼 |
| **Windows 11 Fluent 质感** | 统一圆角、柔和阴影、浮层明度与顶边高光，侧边栏「设置」沉底区隔，整体更克制现代 |
| **播放器与歌单精简** | 突出「播放全部」，将单曲次要操作收进「⋯」菜单；播放详情页集中调节歌词字号、对齐与偏移 |
| **无框桌面歌词（Windows 横屏）** | 悬停切换抓取手势并柔和淡入轻量衬底与顶部控制胶囊（上一首 / 播放暂停 / 下一首 / 锁定），强化双层文字阴影提升浅色背景可读性 |
| **开箱即用零配置** | 内置完整主题样式并整合前端运行时优化，无需手动配颜色，替换单个 `app.asar` 即可生效 |

---

## 安装与恢复

### 安装步骤（30 秒完成）

1. **安装基础版**：确保已安装 Windows 版 [LX Music Desktop 2.12.7](https://github.com/lyswhut/lx-music-desktop/releases/tag/v2.12.7)。
2. **下载美化文件**：从 [Latest Release](https://github.com/mousensei/LX-Music-Fluent/releases/latest) 下载 `app.asar`。
3. **完全退出软件**：退出 LX Music（包含**系统托盘**中的后台进程）。
4. **备份并替换**：打开 LX Music 安装目录下的 `resources` 文件夹，**先将原版 `app.asar` 备份到其他位置**，再将下载的 `app.asar` 复制进去覆盖。
5. **重新启动**：打开 LX Music 即可体验完整 Fluent Dark 界面，无需任何额外设置。

### 恢复原版

完全退出 LX Music（含系统托盘）→ 打开安装目录 `resources` 文件夹 → 将之前备份的原版 `app.asar` 放回覆盖 → 重启软件即可。

---

## 更新日志

| 版本 | 适配基线 | 核心更新 |
| --- | --- | --- |
| **[v1.2.2](https://github.com/mousensei/LX-Music-Fluent/releases/tag/v1.2.2)** | 2.12.7 (Win) | 侧边栏「设置」沉底与胶囊对齐；修复搜索联想弹出并抬升浮层层次；Tooltip 连续划过预热瞬切；横屏无框桌面歌词悬停控制胶囊与双层阴影优化 |
| **v1.2.1** | 2.12.7 (Win) | 适配 LX Music Desktop 2.12.7（Windows） |
| **[v1.2.0](https://github.com/mousensei/LX-Music-Fluent/releases/tag/v1.2.0)** | 2.12.6 (Win) | 精简歌单页与单曲「⋯」菜单；歌词参数集中调节与桌面歌词平滑滚动/位置记忆；歌单榜单优先缓存与失败重试；独立「音源」页 |
| **v1.1.0** | — | 全面打磨页面视觉一致性、桌面歌词与暗色薄荷绿主题整合，免手动配置 |
| **v1.0.0** | — | 首个正式版，实现 Fluent Dark 暗色界面（首页、播放器与排行榜） |

---

## 注意事项与致谢

- 本项目为第三方 UI 美化项目，与 LX Music 官方无关，仅对界面进行美化，不改变原项目归属与版权。
- 当前版本针对 **LX Music Desktop 2.12.7（Windows）** 制作，不保证兼容其他版本；官方软件更新可能会覆盖美化文件。
- **替换前请务必备份原版 `app.asar`。**
- 感谢 [LX Music Desktop](https://github.com/lyswhut/lx-music-desktop) 原项目及其所有贡献者。
