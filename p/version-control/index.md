# 工具推荐: 版本控制


记录一下我用过的 Git 和 Subversion 客户端。每款工具都附了界面截图，也列出了支持平台、开源许可证和收费方式。授权信息核对于 2026 年 12 月。

<!--more-->

## Git

### 图形客户端

#### Fork

Fork 可以按行暂存改动，也提供图形化的交互式变基和冲突解决工具。[Fork 官网](https://git-fork.com/)

- 支持 Windows 和 macOS。
- 闭源。可免费试用，长期使用需一次性购买，官网标价 59.99 美元。一个用户可同时在最多 3 台设备上使用，许可涵盖个人和商业用途。[购买页面](https://git-fork.com/buy) · [许可协议](https://git-fork.com/license)

![Fork 的提交历史和分支图](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/f143767b22c88a571a83d324b2706a3dc2b7bcfcb98ef380425883d0b7cffc1f.webp)

#### Tower

Tower 支持拖放操作、撤销 Git 操作，也可以在客户端里查看 Pull Request。[Tower 官网](https://www.git-tower.com/)

- 支持 Windows 和 macOS。
- 闭源，按用户年付。Pro 版可免费试用 30 天，符合条件的高校学生可申请 6 个月免费 Pro，之后可按教育计划折扣续订。[价格与套餐](https://www.git-tower.com/pricing) · [教育计划](https://www.git-tower.com/education) · [许可协议](https://www.git-tower.com/legal/eula)

![Tower 的工作区与逐行暂存界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/b3b631ed7d0e70b3d8264b4eab4f9c8d22397f154cbd697cf94094a4ddcb45a4.webp)

#### GitHub Desktop

GitHub Desktop 可以从桌面克隆 GitHub 仓库、查看改动、提交并推送。[GitHub Desktop 官网](https://github.com/apps/desktop)

- 官方支持 Windows 和 macOS。Linux 用户可以使用社区维护的 `shiftkey/desktop`。[官方安装文档](https://docs.github.com/zh/desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop) · [Linux 社区版](https://github.com/shiftkey/desktop)
- 免费，源码采用 MIT 许可证。[项目仓库](https://github.com/desktop/desktop)

![GitHub Desktop 的文件改动与提交界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/da15ca478eb521258f825ec01e63ff55ddbf236d5640da3ce0b7cde0d0aff150.webp)

#### SourceGit

SourceGit 可以查看分支和提交图，支持简体中文界面。[SourceGit 项目仓库](https://github.com/sourcegit-org/sourcegit)

- 支持 Windows、macOS 和 Linux。
- 免费，源码采用 MIT 许可证。[许可证](https://github.com/sourcegit-org/sourcegit/blob/develop/LICENSE)

![SourceGit 的分支导航和提交历史](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/56b01d5a5ad6b4999ac1bc7c944d269642088cdb549565004ca511815e3ebf29.webp)

### 命令行客户端

#### lazygit

lazygit 是 Git 的终端界面，可以用键盘查看改动、按块或按行暂存，也可以做交互式变基。[lazygit 项目仓库](https://github.com/jesseduffield/lazygit)

- 提供 Windows、macOS 和 Linux 的预编译包。[下载页面](https://github.com/jesseduffield/lazygit/releases)
- 免费，源码采用 MIT 许可证。[许可证](https://github.com/jesseduffield/lazygit/blob/master/LICENSE)

![lazygit 在终端中查看和暂存改动](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/b50bd01d35c15a516e3f3001c5139d3749b38cc892f43fb64e0eaba39b901a94.webp)

截图取自项目的[按块或按行暂存演示](https://github.com/jesseduffield/lazygit#stage-hunks-or-individual-lines)。

## Subversion

### SmartSVN

SmartSVN 把工作副本、改动列表和文件差异放在同一个窗口里。[SmartSVN 官网](https://www.smartsvn.com/)

- 支持 Windows、macOS 和 Linux。[下载页面](https://www.smartsvn.com/download/)
- 闭源，可免费试用 31 天。商业许可按用户一次性购买，可永久使用许可覆盖的版本，新大版本的升级期限取决于所购选项。[购买页面](https://www.smartsvn.com/purchase/)
- 从 14.3 版起，符合条件的开源开发者、学生和学术机构员工可申请免费非商业许可。[授权变更说明](https://www.smartsvn.com/whats-new/)

![SmartSVN 的工作副本和文件差异界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/be0ada3355ca7dfe9826d03aa81d8589afee3d52f3b6642901f8544947f842a7.webp)

### RapidSVN

RapidSVN 是基于 wxWidgets 的 Subversion 图形客户端，可以浏览仓库和管理工作副本。[RapidSVN 项目官网](https://www.rapidsvn.org/)

- 项目列出的平台包括 Windows、macOS 和 Linux。官网列出的发布版是 0.12.1，GitHub 仓库已归档，安装前可以先查对应系统的软件包。[项目仓库](https://github.com/RapidSVN/RapidSVN)
- 免费，项目官网标注采用 GNU GPL v3 许可证。[项目官网](https://www.rapidsvn.org/)

![RapidSVN 早期 Windows 版的工作副本界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/ac00a4dc79f580c8a6ad/fef21ba591a7faa8f6097076abe2445656f99d3c3492ca3775724b15e8134773.webp)

截图来自项目仓库的[历史截图](https://github.com/RapidSVN/RapidSVN/blob/master/notes/rapidsvn_screenshot.png)。

## 个人推荐

根据我的使用经验，推荐以下 Git 图形客户端：

- **GitHub Desktop**：最适合初学者和 GitHub 用户
  - 界面简洁，学习成本低
  - 与 GitHub 集成度最高
  - 开源免费

- **Fork**：功能强大且美观
  - 支持高级 Git 操作
  - 界面设计现代化
  - 性能优秀

- **SourceGit**：轻量级开源选择，不过我不喜欢这个，丑和不好用。
  - 跨平台支持
  - 功能全面
  - 社区活跃

## 其他资源

- [Git 官方文档](https://git-scm.com/doc)
- [GitHub 学习资源](https://docs.github.com/zh/get-started)
- [Git Flow 工作流](https://nvie.com/posts/a-successful-git-branching-model/)
- [Pro Git 中文版](https://git-scm.com/book/zh/v2)

---

这篇文章记录了我常用的版本控制工具和配置。选择合适的工具可以提高开发效率，建议根据自己的需求和使用习惯进行选择。

