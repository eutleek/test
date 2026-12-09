# Kisstr

书影音 · 优质网站收藏导航站。单页导航 + 63 个网站分类（数据按标签拆分、点击按需加载）+ 书籍页 + 9 个名著人物关系图谱 + 4 个创作者榜单页，纯静态、零构建，部署于 Cloudflare Workers。

官网：<https://kisstr.com>

## 技术栈

| 项       | 说明                                  |
| -------- | ------------------------------------- |
| 语言     | 原生 HTML / CSS / JavaScript          |
| 部署     | Cloudflare Workers Static Assets      |
| 构建     | 无（零构建，开箱即用）                |
| 统计     | Umami（轻量脚本，不收集个人身份信息） |
| 播放器   | APlayer 1.10.1（MIT）                 |
| 资源     | 本地静态资源，无 CDN 依赖             |

## 特性

- **64 个标签**：书籍 + 63 个网站分类，分类累计 10585 条链接，书籍 57 条
- **按需加载**：首屏只加载目录骨架和书籍，点标签时才拉对应分类文件（单个 1.3KB～31KB），搜索时并发加载全部分片
- **2 种布局**：Minimal（清晰） / Magazine（杂志）
- **67 张单字名壁纸**（2560×1440 WebP + 300×169 缩略图，编号 01～69 有跳号），默认从「荷 / 墨 / 锦 / 庭 / 契」五张中随机
- **内置播放器**：164 个 lofi 电台 + 3 首本地音乐（光るなら、トリカゴ、前前前世），带歌词
- **独立专题页**：9 个名著人物关系图谱（红楼梦、三国演义、水浒传、西游记、金瓶梅、百年孤独、追忆似水年华两版、罪与罚）+ 4 个创作者榜单（Instagram、TikTok、X、YouTube）
- 无广告 · 无弹窗 · 无盈利

## 目录结构

```text
site/                       # 部署根目录（wrangler assets.directory = "site"）
├── index.html              # 主页（单页导航，约 255KB）
├── index_test.html         # 测试页
├── disclaimer.html         # 免责声明
├── thanks.html             # 致谢
├── _player_demos.html      # 播放器候选对比
├── 9 个图谱页              # bainiangu / hongloumeng / jinpingmei / proust
│                           # sanguo / shuihu / xyj / zyf / zyssnh
├── 4 个榜单页              # instagram / tiktok / x / youtube_creators
├── assets/
│   ├── data_toc.js         # 目录骨架：64 项，含 __file 与 __pending 标记
│   ├── data_books.js       # 书籍页数据
│   ├── data/cat-01.js … cat-63.js   # 63 个分类分片
│   ├── data_rest_test.js   # 测试页整包数据
│   ├── doc_pages.js        # 免责声明与致谢正文
│   └── music/              # 3 首本地音乐（mp3 + 封面 + lrc）
├── wallpapers/             # 壁纸主图 67 张
└── thumbs/                 # 壁纸缩略图 67 张
```

## 数据维护

- **改某条链接**：只改 `assets/data/cat-XX.js` 里对应分类，不再动整包。
- **加条目**：在目标分类的 `subcategories[].links` 里追加对象，字段为 `name / url / description`。
- **加分类**：在 `assets/data/` 新建分片，并在 `data_toc.js` 增加同名条目，填 `__file` 与 `__pending: true`。
- **测试页**：仍加载 `data_rest_test.js` 整包，与正式分片互不影响。

## 壁纸与背景机制

- 每个页面内嵌 `imageBackgrounds` 数组（`id / name / url / thumb`），运行时读取 `wallpapers/` 与 `thumbs/` 下的 WebP。
- 背景选择器当前只展示壁纸；纯色主题数据保留但未渲染。
- 无用户选择时默认从「荷 / 墨 / 锦 / 庭 / 契」中随机一张。
- 用户选择保存在 `localStorage` 的 `kisstr_background_picker_selection_v1`。

## 快速开始

```bash
# 本地预览
npx serve site

# 部署至 Cloudflare
npx wrangler deploy
```

## 免责声明

站内链接整理自网络，仅供学习交流，请遵守相关法律法规。详见 [disclaimer.html](https://kisstr.com/disclaimer.html)。
