# Instagram 自律（InstaFocus）

一个 LSPosed / Xposed 自律模块：屏蔽 Instagram 首页 Feed、Reels 短视频与发现页推荐瀑布流，把 Instagram 还原为纯粹的沟通与查阅工具；发现页顶部搜索框与搜索结果、私信（DM）、个人主页、通知页以及从私信或搜索点开的单个帖子与 Reels 详情页均照常可用。

An LSPosed / Xposed self-discipline module for Instagram (`com.instagram.android`). Shields passive Home, Reels, and Explore feeds while keeping the Explore search bar, Search results, Direct Messages, Profile, Notifications, and single posts or Reels usable.

- 源码仓库 / Source Code: https://github.com/HackwoodL/insta-focus
- 英文说明 / English README: https://github.com/HackwoodL/insta-focus/blob/main/README_EN.md

<p align="center">
  <img src="https://raw.githubusercontent.com/HackwoodL/insta-focus/main/docs/screenshots/shield-explore.png" width="240" alt="日间极简纸白遮罩（保留发现页搜索框）" />
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/HackwoodL/insta-focus/main/docs/screenshots/shield-dark.png" width="240" alt="夜间 AMOLED 纯黑遮罩（冷静期锁定）" />
</p>

## 功能 / Features

- **三大被动流屏蔽 / Three Passive Feeds Shielded**：本地屏蔽首页 Feed、Reels 与发现页瀑布流，完整保留发现页顶部搜索框与全部搜索结果，并默认清理搜索框轮播联想词。
- **焦点门控静音 / Focus-Gated Mute**：在屏蔽页面静音自动播放音轨防后台漏音，切入私信、搜索或单条详情立即恢复正常播放与出声。
- **深浅自适应遮罩 / Adaptive Light & Dark**：默认跟随 Instagram 浅色纸白与深色 AMOLED 纯黑主题，也可锁定全天纯黑。
- **限时放风 / 永久屏蔽 / Timed Breaks & Permanent Block**：默认单次放风 15 分钟（自定义上限默认 30 分钟），结束后强制锁定 2 小时，支持提前结束；亦可开启永久屏蔽模式彻底移除放风入口。
- **可选约束与精简 / Optional Limits & Cleanup**：每日配额、时段宵禁，以及隐藏底部 Reels、底部 `+` 发帖与首页 Stories 快拍栏（默认关闭）。
- **原生体验 / Native Experience**：Material 3 界面、中英双语切换，全部配置免重启热同步。

## 使用 / Usage

1. 安装本模块并在 LSPosed 启用，作用域仅勾选 **Instagram（`com.instagram.android`）**。
2. 彻底退出并重启 Instagram 即可生效。

## 兼容性与声明 / Notes

- 支持 Android 8.1 至 17、LSPosed v1.9 至 v2.x，已在 Instagram `457.0.0.55.73` 实测通过。
- 第三方个人开源工具（GPL-3.0），与 Instagram / Meta 官方无任何关联；零联网、零数据收集，仅供个人数字健康使用。
