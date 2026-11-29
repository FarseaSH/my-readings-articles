# 文章入库说明

每篇文章保存为一个 UTF-8 编码的 `.md` 文件，放在仓库的 `articles/` 下。文件夹会显示在应用左栏，正文中的二至四级标题会生成「本文大纲」。

## 放在哪里

```text
my-readings-articles/
├── README.md
└── articles/
    ├── 未分类文章.md
    └── 大模型应用/
        ├── 文章标题.md
        └── images/
            └── dashboard.png
```

- 已有对应分类时，把文章放进这个目录，例如 `articles/大模型应用/`。也可以继续建子目录。
- 暂时没有分类时，直接放入 `articles/` 根目录。应用会把这些文章归到左栏的「未分类」，也可以从「全部文章」打开。
- 文件名和目录名可以使用中文。列表标题读取 `title`，文章地址使用 `slug`。整理目录或改文件名时，保留 `slug` 即可保留文章地址。
- 说明、模板和草稿可以放在 `articles/` 外面。`articles/` 内的 Markdown 都会作为文章读取，发布到公开站点后访客可获取正文和附件。

## 文章模板

复制下面的模板，按实际情况修改。文件第一行是 `---`，第二个 `---` 之后写正文。

```markdown
---
title: "文章标题"
slug: "article-title"
date: "2026-11-29T09:00:00+08:00"
category: "文章正文"
author: "作者"
source_name: "来源网站"
source_url: "https://example.com/article"
publish_date: "2026-11-20"
---

一段正文可以直接从这里开始。

## 核心观点

### 相关例子

![示意图](./images/dashboard.png)
```

| 字段 | 必填 | 怎么填写 |
| --- | --- | --- |
| `title` | 是 | 阅读页及列表显示的标题。 |
| `slug` | 是 | 全库唯一，由小写英文字母、数字和连字符组成，如 `article-title`。避免使用 `assets`、`icons`、`data` 和 `reading-assets`，这些是应用路径。 |
| `date` | 是 | 添加时间，支持 `YYYY-MM-DD` 或带时区的 ISO 时间。填写了具体时间时，信息卡按北京时间显示到分钟。中栏按这个字段从新到旧排序。 |
| `category` | 否 | 文章类型，例如「文章正文」「文章系列链接」「AI笔记」「论文」「PPT」。文件夹由实际存放位置决定。 |
| `author` | 否 | 作者姓名。多人时可以写成一个字符串。 |
| `source_name` | 否 | 来源名称，例如网站、刊物或课程。 |
| `source_url` | 否 | 原文的 `https://` 或 `http://` 链接。 |
| `publish_date` | 否 | 原文发布日期，日期格式与 `date` 相同。 |

## 图片、附件与引用

- 本地图支持 PNG、JPEG、WebP、GIF、AVIF。把图放在文章附近，用相对路径引用，例如 `![说明](./images/dashboard.png)`。图片名有空格时，可用 `%20` 表示空格。
- PDF 可以作为普通附件链接，例如 `[下载讲义](./files/notes.pdf)`。引用库里的其他文章时可用相对 Markdown 路径，例如 `[相关文章](../文学类/bug.md)`，构建会将其转成对应的文章链接。
- 需要离线显示的图片请放在仓库里。在线打开文章并加载过的本地图可进入缓存，外链图片需要联网。

提交前检查必填字段、`slug` 是否重复、图片路径是否正确。

## GitHub Pages 部署

文章仓库的工作流会读取当前提交的 `articles/`，检出 PWA 仓库的默认分支，在本仓库构建并发布 GitHub Pages。

1. 在文章仓库的 **Settings → Pages → Build and deployment** 中，将 **Source** 设为 **GitHub Actions**。
2. 工作流默认读取同一所有者下的 `my-readings-storage-app`。如果 PWA 仓库有其他名称或所有者，在文章仓库设置 Actions 变量 `APP_REPOSITORY`，值为 `owner/repo`。
3. 如果 PWA 仓库是私有的，在文章仓库添加 Actions Secret `APP_READ_TOKEN`。使用一个仅获准读取该 PWA 仓库、具有 `Contents: Read` 权限的细粒度访问令牌。公开的 PWA 仓库可直接检出。
4. 将 `articles/` 的改动推送到文章仓库的 `main` 会自动部署。只更新了 PWA 代码时，在文章仓库的 **Actions → Deploy reading app to Pages** 中点击 **Run workflow**。

默认的 GitHub Pages 地址使用文章仓库名作为路径，即 `https://<owner>.github.io/my-readings-articles/`。工作流会从 Pages 配置读取构建所需的基础路径。
