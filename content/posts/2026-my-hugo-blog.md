---
title: "我的 Hugo 博客工作流：从 Typora 写作到 GitHub Pages 发布"
description: 用 mise 新建和预览 Hugo 草稿，在 Typora 写作，提交前用 zhlint 检查中文排版，最后通过 GitHub Actions 发布。
slug: "my-hugo-blog"
date: 2026-12-01T18:23:41+08:00
cover: "https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/53554575259e38667621/80dbd439359a11a8477d8dd8ea8d36e9541fb9806235f147ca2eb24ecf0022ef.png"
tags:
  - Hugo
  - 博客
  - GitHub Pages
categories:
  - Tips
weight: 1
---


我用 Hugo 博客。一篇文章从新建草稿到上线，基本就是这几步：在本地写 Markdown、预览正文和配图、检查中文排版，最后推送到 GitHub。工具版本和常用命令都放在仓库的 `mise.toml` 里，换电脑时，装好 mise 就能按同一套流程接着写。

<!--more-->

## 新建草稿

第一次用这个仓库，在项目根目录运行 `mise trust` 和 `mise install`。mise 会按仓库配置安装 Hugo Extended、zhlint 和 pre-commit 等工具。

平时开一篇新文章，我用 `blog:new`。比如写一篇换硬盘的笔记：

```bash
mise run blog:new "给旧电脑换块硬盘" -c Tips
```

命令会在 `content/posts/` 生成一篇 `draft: true` 的 Markdown 文章。在 macOS 上装了 Typora 的话，创建后会自动打开。文章标题、日期和分类都已经填好，可以直接写正文。

## 本地预览和配图

写到一半想看看文章在博客上的样子，就运行 `mise run dev`，打开终端里显示的本地地址。预览包含草稿，可以边写边检查标题层级和代码块的显示效果。

写作时，配图先放在文章旁边的同名 `.assets/` 目录。以上面的笔记为例，如果文件名是 `2026-Tips_给旧电脑换块硬盘.md`，正文里就用 `![换下来的硬盘](2026-Tips_给旧电脑换块硬盘.assets/disk.png)` 引用。在 Typora 里打开文章时，编辑器会按这个相对路径读取本地图片。

图片确定后，用 `blog:image` 上传。第一次上传前，需要让 upgit 读取有图床仓库 `Contents` 读写权限的 GitHub 令牌。可以在 `~/.config/upgit/config.toml` 的 `[uploaders.github]` 中设置 `pat`，也可以用环境变量 `UPGIT_TOKEN` 提供。

```bash
mise run blog:image 2026-Tips_给旧电脑换块硬盘.md
```

脚本会确认远端图片可下载且内容一致，然后替换文章里的图片链接，并清理已上传的本地副本。链接换好后，再到 Hugo 预览里检查图片。

## 检查中文排版

首次使用这个仓库时，运行 `mise run hooks:install` 安装提交钩子。想在提交前集中检查，可以运行 `mise run lint`，看看中英文间距和标点有没有需要调整的地方。

提交时，pre-commit 会对待提交的 Markdown 运行 `zhlint --fix`。如果钩子改了文件，先看一眼改动，再把修正后的文件加入暂存区，重新提交。

## 推送并发布

确认文章可以发布后，把文件开头的 `draft` 改成 `false`。在 `master` 分支上提交这篇文章，然后推送到 GitHub。

```bash
git add -- content/posts/2026-Tips_给旧电脑换块硬盘.md
git commit -m "新增换硬盘笔记"
git push origin master
```

GitHub Actions 会构建 Hugo 站点，把生成的静态文件部署到 `gh-pages`。等工作流跑完，再打开线上文章确认配图和链接。
