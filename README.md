# 个人博客

基于 Hugo 和 AIOVTUE 主题的中文博客，使用 Typora 编辑，`upgit` / `piclist` 上传图片，GitHub Pages 托管。

## 开发环境

使用 [mise](https://mise.jdx.dev/getting-started.html) 管理工具版本和常用任务。先安装 mise，再在项目根目录执行：

```bash
mise trust
mise install
mise run hooks:install
```

[mise.toml](mise.toml) 固定 Hugo Extended、Go、Dart Sass、Node.js、Python、uv、zhlint 和 pre-commit 的版本。Python 脚本依赖仍由 uv 管理。

主题通过 Hugo Modules 引用自己的 fork (`github.com/shangzongyu/hugo-theme-aiovtue`)，版本固定在 `go.mod`。升级时先验证主题，再更新模块版本。分类和标签图表使用随站点发布的 Apache ECharts 5.6.0 精简版，下载的主题模块不包含这组 vendor 资源，分发文件与许可由博客的 `static/vendor/echarts/` 提供。

## 常用命令

```bash
# 本地预览（含草稿、过期和未来文章）
mise run dev

# 指定预览端口
mise run dev --port 8080

# 新建文章
mise run blog:new "文章标题" -c 工具推荐

# 检查或修复文章格式
mise run lint
mise run fix

# 构建静态网站
mise run build
```

其他博客操作见[脚本工具说明](scripts/README.md)。任务参数会传递给对应命令；也可以用 `mise exec -- <命令>` 运行项目工具，无需激活 shell。

## 部署

推送 `master` 后，GitHub Actions 自动构建并部署到 `gh-pages`。CI 通过 [mise-action](https://github.com/jdx/mise-action) 安装 `mise.toml` 中指定的 Hugo Extended、Go 和 Dart Sass。

启动 Docker 后，在仓库根目录用以下命令通过 [act](https://nektosact.com/) 测试构建作业。工作流会跳过部署步骤。

```bash
mise run ci:build
```

首次运行会下载 `act`、Docker 镜像和构建依赖。可以通过 `BLOG_ACT_IMAGE` 指定已有镜像，也可以用 `mise run ci:build -- --list` 只列出作业。

只检查站点是否能构建时，可以直接运行 `mise run build`。
