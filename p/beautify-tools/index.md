# 我的美化清单


最近折腾了几款字体和主题，也给 GitHub 主页换了个样子。以后碰到喜欢的美化工具或玩法，就接着往这里记。

<!--more-->

## GitHub 美化

### beautify-github-profile

![beautify-github-profile](https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251114_beautify-github-profile.webp)

该项目收集了一系列美化 GitHub 个人首页的工具和教程，包括徽章、小部件和各种个性化的元素，打造个性化且美观的 GitHub 个人首页。

GitHub：<https://github.com/rzashakeri/beautify-github-profile>

### Gitfyel

- GitHub：<https://github.com/imrofayel/Gitfyel>
- 在线工具：<https://gitfyel.vercel.app/>

GitHub 个人资料 README 生成器，帮助轻松创建引人注目的 GitHub 个人主页。

**主要功能**：

- 丰富的徽章库：社交媒体、技术栈、项目状态等
- 多样的徽章类型：GitHub 关注者、Stars、npm 下载量等
- 一键复制 README：直接粘贴到 GitHub 仓库
- 高度可定制性：自定义徽章颜色和文本

## 字体

在常用的软件中设置自己常用的字体，可以统一视觉体验。

### 推荐字体

- **中文**：[霞鹜文楷](https://github.com/lxgw/LxgwWenKai)
- **英文**：[FiraCode](https://github.com/tonsky/FiraCode)，支持连字的等宽字体

#### OpenMono

OpenCode 团队做的编程字体，免费，也能商用。我拿它跟 Mac 自带的 Menlo 摆在一起看，最顺眼的是 `===` 的连字：三条横线叠在一起，跟两条横线的 `==` 一眼就能分开。

![同字号对比：上方是 Menlo，下方是 OpenMono。OpenMono 把双等号和三等号分别连成两条和三条横线，也把 => 连成箭头。](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/1e1b915669a70eeab752/6e5bee79a938cbd174b19e74b4c854961d16a95f871a915a134c851c89df84dc.png)

编辑器用 OpenMono，终端用 OpenMono Nerd。普通版的箭头占两格，在终端里容易挤到旁边的字符；Nerd 版的箭头只占一格。OpenMono 没有中文字形，中文继续用原来的字体就好。

VS Code 默认关闭连字。把 OpenMono 放在 `editor.fontFamily` 的首位，再把 `editor.fontLigatures` 设为 `true`，就能看到 `->` 连成箭头了。

官网：<https://openmono.com/>

### 其他字体

- [Berkeley Mono](https://github.com/ahatem/IoskeleyMono)：漂亮的等宽字体，有开源平替。
- [Zenbones Mono](https://github.com/zenbones-theme/zenbones-mono)：现代化的等宽字体。
- [Font Sensei](https://fontsensei.com/zh-cn)：谷歌字体选择器，按照标签选择字体，包含中日韩字体。
- [Google Sans Code](http://github.com/googlefonts/googlesans-code)：Google 开源了一款专为程序员打造的等宽字体，主打长时间编码更舒适、阅读更省眼。它针对编程语法细节做了专门调校，小字号依然清晰锐利，并提供 300–800 的可变字重，轻重随心切换。

## 编辑器主题

### VS Code

#### Kanagawa Theme

从浮世绘《神奈川冲浪里》获取的配色和灵感。

GitHub：<https://github.com/rebelot/kanagawa.nvim>

#### vtheme

收集了大量精美的 VS Code 主题。

GitHub：<https://github.com/nabinkhair42/vtheme>
预览：<https://vthemes.nabinkhair.com.np>

### Obsidian

#### Notebook Navigator

![notebook-navigator](https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251114_notebook-navigator.webp)

笔记本导航插件，融合了 Apple Notes 的流畅速度、Bear 的优雅美感、Evernote 的高效生产力。

GitHub：<https://github.com/johansan/notebook-navigator>

#### Baseline

极简主义主题，提供清爽的笔记界面。

GitHub：<https://github.com/aaaaalexis/obsidian-baseline>

设计哲学是 “less AND more”：默认提供简洁的界面，同时提供无限的定制可能性。

### Neovim

#### Token

现代化的 VS Code 主题，注重对比度和可读性。

GitHub：<https://github.com/palladain/vscode-token-theme>

#### Pixel.nvim

![theme-pixel-nvim](https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251114_theme-pixel-nvim.webp)

基于终端 ANSI 颜色的 Neovim 主题。

GitHub：<https://github.com/bjarneo/pixel.nvim>

#### Kanagawa.nvim

从浮世绘《神奈川冲浪里》获取灵感的配色方案。

GitHub：<https://github.com/rebelot/kanagawa.nvim>

## 浏览器主题

### Firefox Lab

实验性的 Firefox CSS 主题，提供多种现代化和美化的浏览器界面样式。

GitHub：<https://github.com/cyp3rr/firefox-lab>

## 软件字体配置

### VS Code

打开 VSCode 的配置，修改配置：

```json
"editor.fontFamily": "'FiraCode Nerd Font Mono', 'LXGW WenKai Mono'"
```

### Logseq

在 `Settings -> General -> Custom theme -> Edit custom.css` 添加：

```css
@font-face {
  font-family: "FiraCode Nerd Font Mono";
  font-weight: 200 900;
  font-style: normal;
  font-stretch: normal;
  src: url("https://letui-game-res.oss-cn-shenzhen.aliyuncs.com/tmp/RobotoMono.ttf");
}

@font-face {
  font-family: "LXGW WenKai Mono";
  font-weight: 200 900;
  font-style: normal;
  font-stretch: normal;
  src: url("https://letui-game-res.oss-cn-shenzhen.aliyuncs.com/tmp/LXGWWenKaiMono-Regular.ttf");
}

:root {
  --ct-text-size: 20px;
  --ct-line-height: 1.6;
  --ls-font-family: FiraCode Nerd Font Mono, "Only Emoji", "LXGW WenKai Mono";
  --ct-page-title-font-family: var(--ls-font-family);
  --ct-code-font-family: FiraCode Nerd Font Mono,"LXGW WenKai Mono", monospace;
}

.CodeMirror {
  font-family: FiraCode Nerd Font Mono,"LXGW WenKai Mono", monospace;
}

:not(pre)>code {
  font-family: FiraCode Nerd Font Mono,"LXGW WenKai Mono", monospace;
}
```

### iTerm2

打开配置 `Preferences -> Profiles -> Default -> Font`：

- `Font` 设置为 `Fira Code Nerd Font`
- `Non-ASCIIFont` 设置为 `LXGW WenKai Mono`

### Typora

在 Typora 的主题文件夹下，创建 `base.user.css`：

```css
body {
    font-family: 'FiraCode Nerd Font Mono', "LXGW WenKai Mono";
    --monospace: 'FiraCode Nerd Font Mono', "LXGW WenKai Mono";
}
```

重启 Typora 即可生效。

