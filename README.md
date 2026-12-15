[![暮色中的湖面与山顶天文台](static/img/szy-notes-hero.webp)](https://shangzongyu.github.io/)

<h1 align="center">SZY Notes</h1>

<p align="center">生命不熄，Coding 不止</p>

<p align="center">
  <a href="https://shangzongyu.github.io/"><strong>阅读博客</strong></a> ·
  <a href="content/posts/">文章源码</a> ·
  <a href="scripts/README.md">写作工具</a> ·
  <a href="config/_default/">站点配置</a>
</p>

这是我的中文个人博客，记录开发技巧、工具体验和折腾电脑的过程。站点用 Hugo 和 [AIOVTUE](https://github.com/shangzongyu/hugo-theme-aiovtue) 搭建，托管在 GitHub Pages。

## 本地预览

安装 [mise](https://mise.jdx.dev/getting-started.html) 后，在仓库根目录完成首次设置。

```bash
mise trust
mise install
mise run hooks:install
```

之后每次预览只需运行一条命令。

```bash
mise run dev
```

打开 [localhost:1313](http://localhost:1313/) 即可预览，也能看到草稿、已过期和定时发布的文章。要换端口，运行 `mise run dev --port 8080`。

## 写作与检查

我用 Typora 编辑 [Markdown 文章](content/posts/)。写作时，配图放在文章旁的同名 `.assets/` 目录，用相对路径引用。需要上传时，可以用 `upgit` 或 PicList。

| 操作 | 命令 |
| --- | --- |
| 新建草稿并指定分类 | `mise run blog:new "文章标题" -c 工具推荐` |
| 检查中文排版 | `mise run lint` |
| 自动修复排版 | `mise run fix` |
| 构建静态站点 | `mise run build` |

上传配图、批量更新日期或修复指定目录的排版，详见[写作工具说明](scripts/README.md)。

## 发布与维护

推送到 `master` 后，[GitHub Actions](.github/workflows/deploy.yml) 会自动构建站点并部署到 `gh-pages`。提交拉取请求时只检查构建。

<details>
<summary>在本地测试 GitHub Actions 构建</summary>

启动 Docker 后，在仓库根目录运行以下命令。[act](https://nektosact.com/) 会执行构建作业并跳过部署。

```bash
mise run ci:build
```

首次运行会下载 `act`、Docker 镜像和构建依赖。可用 `BLOG_ACT_IMAGE` 指定已有镜像。只想查看作业列表时，运行 `mise run ci:build -- --list`。

</details>

<details>
<summary>工具版本、主题与图表资源</summary>

- **开发工具**的版本固定在 [mise.toml](mise.toml)，包括 Hugo Extended、Go、Dart Sass、Node.js、Python、uv、zhlint 和 pre-commit。用 `mise exec -- <命令>` 可直接运行项目工具，无需激活 shell。Python 脚本依赖由 uv 管理。
- **持续集成**通过 [mise-action](https://github.com/jdx/mise-action) 安装项目指定版本的 Hugo Extended、Go 和 Dart Sass。
- **主题**通过 Hugo Modules 引入我维护的 AIOVTUE 分支。升级时先验证主题，再更新 [go.mod](go.mod) 中的版本。
- **分类和标签图表**使用 Apache ECharts 5.6.0 精简版。主题模块不包含这组资源，分发文件和许可证随站点保存在 [static/vendor/echarts/](static/vendor/echarts/)。

</details>
