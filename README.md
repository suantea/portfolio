# portfolio · 作品集首页

[![CI](https://github.com/suantea/portfolio/actions/workflows/test.yml/badge.svg)](https://github.com/suantea/portfolio/actions/workflows/test.yml) ![Type](https://img.shields.io/badge/type-GitHub%20Pages-1f6fd0.svg) ![MIT](https://img.shields.io/badge/license-MIT-blue.svg)

> 六个开源作品的**统一展示页**，一行链接看全，不让人在六个仓库间乱点。
> 线上地址：**https://suantea.github.io/portfolio/**

## 这是干什么的

把「长文档拆解、会议纪要、文件归档、写作自检、工具选型、原创桌游」六个作品汇总到一页。
访客进来看一眼每张卡片上的**真实运行演示图**，就知道每个作品是什么、能不能用。

## 文件结构

| 文件 | 内容 |
|---|---|
| `index.html` | 单页首页：hero + 统计卡 + 六作品卡片（带演示图、可点击跳仓库）+ 方法论 |
| `og.png` | 社交预览图（1200×630），链接分享到微信/飞书/Twitter 时显示的品牌卡片 |
| `thumbs/*.png` | 六个作品的演示缩略图，**同源相对路径加载**，避免外链失效 |

## 本地预览

```bash
# 直接打开即可（纯静态，无构建）
open index.html
# 或起个本地服务
python3 -m http.server 8080
```

## 如何更新

1. 改 `index.html` 文案/卡片；
2. 更新某个作品的演示图时，同步替换 `thumbs/<repo>.png`（各仓库 `assets/demo.png` 为源）；
3. 推送到 `main`，GitHub Pages 自动重建（约 20-40 秒）。

> 本页由 AI 辅助整理，为本人实际制作与验证。MIT License，可自由引用。
