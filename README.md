> [!NOTE]
> **关于本 Fork（`imhujn/tachiyomiJ2K`）**
>
> 本仓库基于上游 [Jays2Kings/tachiyomiJ2K](https://github.com/Jays2Kings/tachiyomiJ2K) `v1.8.1` 进行维护，专注修复平板/横竖屏双页阅读体验中的 **Shift double pages（双页偏移一页）状态丢失** 及相关阅读器边界问题。
>
> 👉 **[点击前往 Releases 下载修复版 APK](https://github.com/imhujn/tachiyomiJ2K/releases)**

### ✨ 本 Fork 修复内容（基于 v1.8.1）

1. **修复横竖屏旋转后双页偏移（Shift double pages）状态重置**
   - 将双页偏移状态（`shiftDoublePage`、偏移锚点页 `pageToShift`、手动偏移标记 `manuallyShiftedPages`）迁移至 `ReaderViewModel`（配合 `SavedStateHandle`）。
   - 在**自动双页（Automatic）**模式下，经历「横屏开启偏移 → 竖屏单页 → 转回横屏双页」后，偏移状态、跨页大图后的局部偏移锚点以及工具栏图标均完整保留。
   - 同一章内旋转或切模式 100% 锁定手动偏移；翻到新章节默认继承会话偏移并恢复前 3 页留白智能纠偏；翻回本次阅读调过的旧章自动还原当时偏移。
2. **修复前 3 页留白自动检测反手覆盖手动偏移的漏洞**
   - 为 `PagerPageHolder` 首次留白检测及首页宽图自动偏移分支补全 `!manuallyShiftedPages` 守卫。
3. **修复手动切换单/双页模式丢失偏移状态**
   - 移除 `PagerConfig.doublePages` 切回单页时清零 `shiftDoublePage` 的副作用，切回双页优先恢复已保存的偏移状态。
4. **修复上一章预加载尾页被误偏移导致的配对错乱**
   - 修正 `PagerViewerAdapter` 上一章尾页切片奇偶计算，不对截断的上一章尾页重复套用当前章偏移。
5. **修复折叠屏/分屏缩放不自动切换双页 & 越界崩溃隐患**
   - `ReaderActivity` 新增 `onConfigurationChanged` 自动刷新单/双页；加固 `PagerViewer.updateShifting()` 与 `requestedPage` 下标越界保护。
6. **修复构建依赖**
   - 将 JitPack 失效的 `FlexibleAdapter` 依赖哈希由 `c8013533` 替换为可用缓存版本 `3268efe4`。

> **安装提示**：本仓库 Release APK 使用个人自签证书，与上游官方签名不同。首次安装前请先在原版中**导出本地备份**，卸载原版后再安装本版并恢复备份；后续更新可直接覆盖安装。

---

| Download | Contribute | Support Server |
|-------|----------|---------|
| [![release](https://img.shields.io/github/release/jays2kings/tachiyomi.svg?maxAge=3600&label=download)](https://github.com/jays2kings/tachiyomiJ2K/releases) | [![Translation status](https://hosted.weblate.org/widgets/tachiyomi/-/tachiyomi-j2k/svg-badge.svg)](https://hosted.weblate.org/engage/tachiyomi/?utm_source=widget) | [![Discord](https://img.shields.io/discord/349436576037732353.svg?label=discord&labelColor=7289da&color=2c2f33&style=flat)](https://discord.gg/mihon) |


# ![app icon](./.github/readme-images/app-icon.png)TachiyomiJ2K
TachiyomiJ2K is a free and open source manga reader for Android 6.0 and above. Based on the original Tachiyomi, now continued as [Mihon](https://mihon.app)

![screenshots of app](./.github/readme-images/screens.gif)

## Features

Features of Tachiyomi include:
* Online reading from a variety of sources
* Local reading of downloaded content
* A configurable reader with multiple viewers, reading directions and other settings.
* [MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [Kitsu](https://kitsu.io/explore/anime), [Shikimori](https://shikimori.one), and [Manga Updates](https://www.mangaupdates.com/) support
* Categories to organize your library
* Automatic light and dark themes
* Schedule updating your library for new chapters
* Create backups locally to read offline or to your desired cloud service 

Plus some new features in this fork such as:
* New Manga details screens, themed by their manga covers
* Combine 2 pages while reading into a single one for a better tablet experience
* An expanded toolbar for easier one handed use (with the option to reduce the size back down)
* Floating searchbar to easily start a search in your library or while browsing
* Library redesigned as a single list view: See categories listed in a vertical view, that can be collasped or expanded with a tap
* Staggered Library grid
* Drag & Drop Sorting in Library
* Dynamic Categories: Group your library automatically by the tags, tracking status, source, and more
* New Recents page: Providing quick access to newly added manga, new chapters, and to continue where you left on in a series
* Stats Page
* New Themes
* Dynamic Shortcuts: open the latest chapter of what you were last reading right from your homescreen
* [New material snackbar](.github/readme-images/material%20snackbar.png): Removing manga now auto deletes chapters and has an undo button in case you change your mind
* Batch Auto-Source Migration (taken from [TachiyomiEH](https://github.com/NerdNumber9/TachiyomiEH))
* [Share sheets upgrade for Android 10](.github/readme-images/share%20menu.png)
* View all chapters right in the reader
* A lot more Material Design You additions
* Android 12 features such as automatic extension and app updates

## Issues, Feature Requests and Contributing

Please make sure to read the full guidelines. Your issue may be closed without warning if you do not.

<details><summary>Issues</summary>

1. **Before reporting a new issue, take a look at the [FAQ](https://mihon.app/docs/faq/general), the [changelog](https://github.com/jays2kings/tachiyomi/releases) and the already opened [issues](https://github.com/mihonapp/mihon/issues).**
2. If you are unsure, ask here: [![Discord](https://img.shields.io/discord/349436576037732353.svg)](https://discord.gg/mihon)

</details>

<details><summary>Bugs</summary>

* Include version (Setting > About > Version)
 * If not latest, try updating, it may have already been solved
 * Dev version is equal to the number of commits as seen in the main page
* Include steps to reproduce (if not obvious from description)
* Include screenshot (if needed)
* If it could be device-dependent, try reproducing on another device (if possible)
* For large logs use http://pastebin.com/ (or similar)
* Don't group unrelated requests into one issue

</details>

<details><summary>Feature Requests</summary>

* Write a detailed issue, explaning what it should do or how. Avoid writing just "like X app does"
* Include screenshot (if needed)

Source requests should be checked at https://mihon.app/docs/faq/browse/extensions, they do not belong in this repository.
</details>

## FAQ

[See our website.](https://mihon.app/)
You can also reach out to us on [Discord](https://discord.gg/mihon).

## License

    Copyright 2015 Javier Tomás

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

## Disclaimer

The developer of this application does not have any affiliation with the content providers available.
