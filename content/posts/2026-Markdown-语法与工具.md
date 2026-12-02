---
title: "Markdown 语法与工具"
description: 从一篇可复制的笔记学会 Markdown 常用语法，了解 Typora、妙言和 VS Code 的编辑、预览与导出方式
slug: markdown-macos-writing-tools
date: 2026-04-18T00:00:00+08:00
cover: "https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/0ea73411e0ccd355209c/9b6da07c32abb7481880eca184abd6c45543b086da68c85e1af86c2675d8adf8.webp"
draft: false
tags:
  - Markdown
  - 写作工具
  - macOS
categories:
  - 工具推荐
weight: 1
---

Markdown 用简单的符号给纯文本加上格式。比如，在行首用 `#` 加空格写标题，用 `-` 加空格列清单。文字和符号一起保存在 `.md` 文件里，打开预览就能看到排版效果。

<!--more-->

## 写下第一篇 Markdown 笔记

用纯文本编辑器把下面的内容保存为 `我的第一篇笔记.md`，再用 Typora 或妙言打开，看看标题、粗体、列表和链接分别是什么样子。如果直接粘贴到 Typora，可以按 `Shift + Command + V` 粘贴纯文本。

```md
# 我的第一篇笔记

用 **Markdown** 记下今天的计划。

- 写一段正文
- 列出两件待办

[语法指南](https://commonmark.org)
```

![同一篇笔记的 Markdown 源码和渲染效果，展示标题、粗体、列表和链接](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/0ea73411e0ccd355209c/8a72f6472221dd7f8eb282b4e3af56cf512c2be6e7b451f14dcdd68da23950ab.png)

## Markdown 基本语法

### 段落与换行

另起一段时，在两段文字之间留一个空行。在 CommonMark 中，只按一次回车通常是软换行，两行仍属于同一个段落。

```md
这是第一段。

这是第二段。
```

### 标题

在行首写 `#`，后面留一个空格，再写标题文字。`#` 的数量表示标题级别，最多六级。

```md
# 一级标题
## 二级标题
### 三级标题
```

### 列表

步骤有先后顺序时，可以用有序列表。每项以 `1.`、`2.` 这样的编号开头，编号后留一个空格。

```md
1. 新建一份笔记
2. 写下标题和正文
3. 打开预览检查排版
```

并列的项目可以用无序列表，每项以 `-` 加一个空格开头。

```md
- 写一段正文
- 列出两件待办
```

### 强调

```md
**粗体**
*斜体*
```

### 引用

在行首加 `>` 可以写引用。引用里要另起一段时，中间留一行只写 `>`。

```md
> 今天先把想法记下来。
>
> 明天再挑一条展开写。
```

### 代码

在一句话里提到文件名或命令，可以用反引号包起来。源码写成 `` `notes.md` ``，显示为 `notes.md`。

多行代码用三枚反引号放在首尾两行。开头可以加上语言名，供编辑器做语法高亮。

````md
```python
print("我的第一篇笔记")
```
````

### 链接

方括号里写读者看到的文字，圆括号里写链接地址。

```md
[Markdown 指南](https://www.markdownguide.org/)
[带标题的链接](https://www.markdownguide.org/ "访问 Markdown 指南")
```

### 图片

图片语法以 `!` 开头，方括号里写替代文本，圆括号里写图片路径。本地写稿时，可以把配图放在文章旁的同名 `.assets` 目录。用相对路径引用时，从当前 `.md` 文件所在的目录算起。

```md
![Markdown 源码与渲染效果对照](2026-Markdown-语法与工具.assets/markdown-source-preview.png)
```

### 分割线

单独一行写三个或更多相同的 `-`、`*` 或 `_`，可以生成分割线。用 `---` 时，建议在前后各留一个空行。如果 `---` 紧跟在一行普通段落文字下面，上一行会被解析为二级标题。参见 [CommonMark 规范](https://spec.commonmark.org/0.31.2/#thematic-breaks)。

```md
分割线前的文字。

---

分割线后的文字。
```

## 常用扩展

表格、任务列表和删除线属于 GitHub Flavored Markdown (GFM) 扩展。换到其他编辑器或发布平台时，先预览一下，确认当前渲染器支持这些语法。参见 [GFM 规范](https://github.github.com/gfm/)。

### 表格

```md
| 语法 | 说明 |
| ---- | ---- |
| 标题 | 使用 # 表示 |
| 列表 | 使用 - 或数字 |
```

### 任务列表

```md
- [x] 已完成
- [ ] 未完成
```

### 删除线

```md
~~删除线~~
```

## Mac 上的 Markdown 写作工具

### Typora

Typora 是一款支持 macOS、Windows 和 Linux 的 Markdown 编辑器和阅读器。它会在编辑区实时显示排版效果，例如输入 `**重点**` 后就能看到粗体。编辑长文档时，可以打开大纲，按标题跳到对应的段落。下载和使用说明见 [Typora 官网](https://typora.io/)和[快速入门](https://support.typora.io/Quick-Start/)。

![Typora 官网截图，展示编辑区里的目录、标题、引用和链接](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/0ea73411e0ccd355209c/d2ac90b5bafff69a4e2c985f72bfffad9044adaf6df248b668e6f1976111486a.png)

### 妙言

如果经常在一批笔记之间切换，妙言的侧栏可以同时展示文件夹和笔记列表。分栏模式下，左边写 Markdown 源码，右边实时显示预览，适合边写边检查表格或代码块。

笔记保存在自己选的文件夹里，也可以把文件夹放到 iCloud Drive。写到公式或流程图时，可以用 LaTeX 和 Mermaid。需要演示时，还可以把笔记切换成幻灯片。参见[妙言官网](https://miaoyan.app/zh/)和[开源仓库](https://github.com/tw93/MiaoYan)。

![妙言切换源码、分栏预览和阅读视图，展示图片、表格和代码块的渲染效果](https://raw.githubusercontent.com/tw93/static/main/miaoyan/miaoyan.gif)

### VS Code 系列工具

VS Code 是微软推出的跨平台代码编辑器，内置 Markdown 编辑和预览，适合在项目目录里一起维护代码和文档。在 Mac 上打开 `.md` 文件后，先按 `Command + K`，松开再按 `V`，就能在编辑区旁打开内置预览。参见 [VS Code 官网](https://code.visualstudio.com/)和 [Markdown 使用文档](https://code.visualstudio.com/Docs/languages/markdown)。

![VS Code 官方文档截图，左侧是 Markdown 源码，右侧是内置预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/0ea73411e0ccd355209c/cec58ff3242c3cab75a0b5393f11d2084e39603ac5a9e5037248a2cefb39ab7d.png)

需要从预览里导出 Word，或在文档中渲染 PlantUML 时，可以用 docu.md 的 Markdown Viewer。这个扩展也能并排显示源码和预览，支持表格、代码块、数学公式和 Mermaid 图表。

安装后打开 `.md` 文件，按 `Command + Shift + P` 打开命令面板，搜索 `docu.md: Open Preview to the Side`。这个扩展也可以通过 Open VSX 安装到 VSCodium。安装和配置见 [docu.md 的 VS Code 扩展文档](https://docu.md/platforms/vscode.html)。

![VS Code 左侧是 Markdown 源码，右侧是 docu.md 渲染的 Mermaid 流程图和任务清单](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/0ea73411e0ccd355209c/41c796bce4f21ef167ab255d2ab30e046180658a748a9b126152e83b57acbf70.png)

### 导出 PNG、PDF 和 Word

发长图用 PNG，发定稿或打印用 PDF，需要对方继续编辑就发 Word 文件，扩展名是 `.docx`。

| 工具 | PNG | PDF | Word |
| --- | --- | --- | --- |
| Typora | 整篇导出为图片 | 直接导出 | 安装 Pandoc 后导出 |
| 妙言 | 整篇导出为长图 | 直接导出 | 用 Pandoc 转换原始 `.md` 文件 |
| VS Code + docu.md | 单张图表可导出 PNG 或 SVG | 导出 HTML 后在浏览器里打印为 PDF | 直接导出 `.docx` |

- 在 **Typora** 里，打开文件菜单，选择导出，再选图片、PDF 或 Word。PDF 可以设置纸张大小、页边距和页眉页脚，图片可以调整宽度和字号。参见 [Typora 导出说明](https://support.typora.io/Export/)。
- 在**妙言**里，先在列表里选中笔记，再从文件菜单选择导出，可以选图片、PDF 或 HTML。要发 Word，可以用 Pandoc 转换同一份 Markdown。参见[妙言图片导出说明](https://miaoyan.app/zh/blog/markdown-to-image/)和[妙言的 Word 转换说明](https://miaoyan.app/zh/blog/markdown-to-word/)。
- 在 **VS Code** 里，打开 docu.md 的预览，点击预览右上角的导出按钮，可以保存为 Word、HTML 或 EPUB。要交 PDF，可以打开导出的 HTML，按 `Command + P` 并选择存为 PDF。参见 [docu.md 扩展文档](https://docu.md/platforms/vscode.html)和[各平台功能对照](https://docu.md/platforms/platform-comparison)。

如果对方用 Google 文档，可以把 `.docx` 上传到 Google 云端硬盘，再用 Google 文档打开和编辑。参见 [Google 文档帮助](https://support.google.com/docs/answer/9406611?hl=zh-Hans)。
