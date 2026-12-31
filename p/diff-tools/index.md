# 工具推荐：我用过的 Diff 工具


整理一下我用过的 Diff 工具。有的用来比较文件和目录，有的方便在编辑器里查看、修改差异，还有一些用来美化终端中的 diff 输出。

下面按用途介绍这些工具，记录开源与付费情况、安装方法、常用操作，以及与 Git、SVN 配合使用时的配置。开源与付费信息最后核对日期：2026 年 12 月 2 日。

<!--more-->

## 我用过的几类 Diff 工具

- **直接比较文件**：Vim Diff、icdiff、difftastic。接收文件路径，其中 Vim 可以边看边编辑，difftastic 会按语法结构计算差异。
- **使用图形界面对比和编辑**：VS Code、Kaleidoscope、Beyond Compare、Meld。适合需要鼠标操作、目录比较或交互式合并的场景，具体功能因工具而异。
- **美化已有的 diff 输出**：delta、diff-so-fancy、colordiff、diff-highlight。主要改善颜色、行内高亮和排版，通常通过管道或 Git 的 `core.pager` 接入。

ydiff 也用于显示差异，既能读取管道输入，也能在版本库中主动调用 Git、SVN 等工具获取改动。

这些工具的侧重点各不相同，下面分别介绍文件比较、图形界面操作和终端显示。Git、SVN 配置放在相应工具和接入说明中。

下面的长期配置按需选择即可。`core.pager` 和 `diff.tool` 分别只能指定一套默认设置，逐节执行会覆盖之前的同名配置。建议先试一次性命令，再决定是否设为默认。

## 直接比较文件或代码结构

### Vim Diff：在终端中比较和编辑

熟悉 Vim 操作时，Vim Diff 可以把比较和编辑放在同一个界面里。它也适合远程终端环境，但需要掌握基本的窗口切换和保存操作。

**开源与费用**：免费开源，采用 [Vim License](https://github.com/vim/vim/blob/master/LICENSE)。Vim 鼓励自愿捐助，使用无需付费。

文中同时列出的 Neovim 也免费开源，主要采用 [Apache-2.0 许可证，部分代码沿用 Vim License](https://github.com/neovim/neovim/blob/master/LICENSE.txt)。

![Vim Diff 并排比较两份 Python 文件](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/c216454b54c3fdbb7b8b8a2cd078824ec6c24a1f55220a6a2824f2384abeeeff.png)

图为本机 Vim Diff 的实际终端画面渲染。

```bash
# 默认并排比较
vim -d file1 file2
nvim -d file1 file2

# 上下分割
vim -d -o file1 file2

# 比较多个文件
vim -d file1 file2 file3
```

常用快捷键：

- `]c`：跳到下一个差异。
- `[c`：跳到上一个差异。
- `do` / `:diffget`：从另一个窗口获取修改。
- `dp` / `:diffput`：将修改放到另一个窗口。
- `:diffupdate`：重新计算差异。
- `:diffoff`：关闭当前窗口的 diff 模式。

多个窗口之间存在歧义时，可以给 `:diffget`、`:diffput` 指定缓冲区。只查看 Git 改动时，可以直接调用 Git 内置的工具定义：

```bash
# 一次性使用
git difftool -y -t vimdiff

# 设为默认；以后用 git difftool 打开
git config --global diff.tool vimdiff
```

### icdiff：轻量的终端并排比较

[icdiff](https://github.com/jeffkaufman/icdiff) 接收两份文件，按左右两栏显示差异。临时比较配置文件、文本文件时很方便，但它本身不提供交互式编辑。

**开源与费用**：免费开源，采用 [PSF 许可证](https://github.com/jeffkaufman/icdiff/blob/master/LICENSE)。

![icdiff 并排比较 CSS 文件，并高亮行内差异](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/99445f10621f8d93be4bff5e4b378dec65e0e40f3bea46031a7a96198524e591.png)

图片来源：[icdiff 作者官网](https://www.jefftk.com/icdiff)。

```bash
# macOS
brew install icdiff

# 或通过 Python 安装
pip install icdiff

# 直接比较文件
icdiff --highlight --line-numbers file1 file2

# 在 Git 中使用，参数直接传给 icdiff
git difftool -y --extcmd='icdiff --highlight --line-numbers'
```

如果希望把参数放进 Git 配置，需要按[项目说明](https://github.com/jeffkaufman/icdiff#using-with-git)将随附的 `git-icdiff` 包装脚本放入 `PATH`，再使用下面的方式：

```bash
git config --global icdiff.options '--highlight --line-numbers'
git icdiff
```

`icdiff.options` 由这个包装脚本读取，直接运行 `git difftool --extcmd icdiff` 不会应用它。

### difftastic：按语法结构识别变化

[difftastic](https://github.com/Wilfred/difftastic) 会解析代码并比较语法树。代码只是换行、调整括号布局时，它有助于看清实际发生的结构变化；不支持的语言或过大的输入会回退到按行比较。

**开源与费用**：免费开源，采用 [MIT 许可证](https://github.com/Wilfred/difftastic/blob/master/LICENSE)。

![difftastic 识别代码换行后的语法变化](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/7722d09437993cd985b1d1a5a80192f723775b963259f1ab7fe0b9c882aee9c3.png)

图片来源：[difftastic 官网](https://difftastic.wilfred.me.uk/)。

```bash
# macOS；其他系统可从项目的 Releases 下载
brew install difftastic

# 安装包叫 difftastic，实际命令叫 difft
difft file1.py file2.py

# 在 Git 中一次性使用
git -c diff.external=difft diff
```

按[官方 Git 接入文档](https://difftastic.wilfred.me.uk/git.html)，可以添加专用别名：

```bash
git config --global alias.ddiff '-c diff.external=difft diff'
git ddiff
```

如果希望直接替换默认的差异计算工具：

```bash
git config --global diff.external difft
git diff

# show 和 log 需要显式允许外部 diff
git show --ext-diff
git log -p --ext-diff

# 临时恢复 Git 原生差异计算
git diff --no-ext-diff
```

difftastic 应配置为外部 diff 命令。它的语法感知结果适合人工阅读；需要标准补丁时，使用 Git 原生 diff 输出。

## 使用图形界面对比和编辑

以下 Git 配置中的 `$LOCAL`、`$REMOTE`、`$MERGED` 需要保留到 Git 启动工具时再展开。在 Bash、Zsh 和 Git Bash 中，设置 `.cmd` 时使用外层单引号，避免当前 shell 提前把它们替换为空字符串。

文件对比使用 `git difftool`，合并冲突处理使用 `git mergetool`。下面主要介绍前者；配置了对比工具，并不代表已经完成合并工具的配置。

### VS Code：编辑器内置的文件比较

[VS Code](https://code.visualstudio.com/) 内置文件比较功能，可以直接打开两个文件查看差异，也能在源代码管理面板中查看 Git 改动。

**开源与费用**：免费使用，内置文件对比无需额外付费。Code - OSS 源码采用 MIT 许可证；微软官方发行版采用专有许可，属于基于开源项目的免费产品。[官方授权说明](https://code.visualstudio.com/docs/supporting/faq#_licensing)

![VS Code 内置差异编辑器的并排视图](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/4db7e9a96aa10381930232100e848c7d18e525c7b13c3b681640318b09b39489.png)

图片来源：[VS Code 官方文档](https://code.visualstudio.com/docs/sourcecontrol/staging-commits#_view-diffs)。

在源代码管理面板点击有改动的文件，即可查看 Git 差异。比较任意两个文件，也可以使用[命令行](https://code.visualstudio.com/docs/configure/command-line)：

```bash
code --diff file1 file2
```

前提是 `code` 命令已经加入 `PATH`。要通过 Git 调用，可以配置：

```bash
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff "$LOCAL" "$REMOTE"'
git difftool -y
```

`--wait` 会让命令等待文件关闭后再返回。SVN 仓库管理需要另外安装对应的源代码管理扩展；这与内置文件比较是两回事。

### Kaleidoscope：macOS 上比较文本、图片和目录

[Kaleidoscope](https://kaleidoscope.app/) 是 macOS 上的付费工具，支持文本、图片、目录对比和三方合并。

**开源与费用**：闭源商业软件，按月或按年订阅，提供 7 天全功能免费试用。见[官方订阅页](https://cloud.kaleidoscope.app/store)和[许可协议](https://cloud.kaleidoscope.app/legal/terms)。

![Kaleidoscope 文件差异与版本历史界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/0ddcbb27191065d3e7a42e3b1e6e6e9dcc2086258aefff30716eea691c8ec902.png)

图片来源：[Kaleidoscope 官网](https://kaleidoscope.app/)。

从官网下载后，打开 **Kaleidoscope → Integration…**，安装 `ksdiff`，并按窗口中的说明设置 Git 集成。[官方集成说明](https://kaleidoscope.app/help/docs/integration)

也可以手动配置文件对比：

```bash
git config --global difftool.Kaleidoscope.cmd 'ksdiff --partial-changeset --relative-path "$MERGED" -- "$LOCAL" "$REMOTE"'
git config --global diff.tool Kaleidoscope
git difftool -y
```

### Beyond Compare：文件和目录比较

[Beyond Compare](https://www.scootersoftware.com/) 是跨平台的付费文件和目录对比工具，具体功能随版本、授权版本而异。

**开源与费用**：闭源商业软件，采用买断授权，分 Standard 和 Pro 两个版本。小版本更新免费，大版本升级通常需要另付费。[官方购买说明](https://www.scootersoftware.com/shop)

提供 [30 天免费试用](https://www.scootersoftware.com/kb/licensev5)，试用结束后继续使用需要购买许可证。

![Beyond Compare 深色主题下的文本比较界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/4b7fa994f131e3b4f963aa307f2a48e3baf81b9d54dc24a5ae209f726adebf9d.png)

图片来源：[Beyond Compare 官网](https://www.scootersoftware.com/)。

macOS 安装后，先在应用菜单中执行 **Install Command Line Tools**。较新的 Git 已经内置 `bc` 工具定义，按[官方说明](https://www.scootersoftware.com/kb/vcs_osx)配置即可：

```bash
# macOS
git config --global diff.tool bc
git difftool -y
```

Windows 可指定程序路径，下面以 Beyond Compare 5 为例；安装目录不同时按实际情况修改：

```bash
git config --global diff.tool bc
git config --global difftool.bc.path 'C:/Program Files/Beyond Compare 5/bcomp.exe'
git difftool -y
```

### Meld：开源的图形界面对比工具

[Meld](https://meldmerge.org/) 是开源的图形界面对比工具，支持文件、目录比较和三方合并。

**开源与费用**：免费开源，主要采用 [GPL-2.0-or-later 许可证](https://meldmerge.org/#project-details)。

![Meld 文件比较界面，用连接线标记对应的差异](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/d715c98df9fdbed8c4a2517b3f771f9cfd87658e5a098ef9ef39bfe60692fc98.png)

图片来源：[Meld 官网](https://meldmerge.org/)。

```bash
# Ubuntu/Debian
sudo apt install meld

# macOS：Homebrew 提供的是 Meld for macOS 构建
brew install --cask meld
```

Meld 官网说明 macOS 尚未得到正式支持，可用的是半官方构建；macOS 安装方式见 [Homebrew 页面](https://formulae.brew.sh/cask/meld)。

确认 `meld` 命令可用后配置 Git：

```bash
git config --global diff.tool meld
git config --global difftool.meld.cmd 'meld "$LOCAL" "$REMOTE"'
git difftool -y
```

## 美化终端中的 diff

### delta：语法高亮与并排显示

[delta](https://github.com/dandavison/delta) 支持语法高亮、行内差异、行号和并排显示，可以处理 `diff`、Git 和 SVN 等工具生成的差异。

**开源与费用**：免费开源，采用 [MIT 许可证](https://github.com/dandavison/delta/blob/main/LICENSE)。

![delta 并排视图：左侧为修改前，右侧为修改后，并突出行内变化](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/b0990656e0bfd08a1c6c0653c2c91fd846244ea7961f8d3aab14d60d8bf48571.png)

图为本机 delta 的实际输出渲染，版本为 `0.23.0`。

```bash
# macOS
brew install git-delta

# 一次性体验
git --no-pager diff | delta
```

确定需要长期使用后，参考[官方配置](https://dandavison.github.io/delta/get-started.html)：

```bash
git config --global core.pager delta
git config --global interactive.diffFilter 'delta --color-only'
git config --global delta.navigate true
git config --global delta.line-numbers true
git diff
```

并排视图可以按需启用：

```bash
git config --global delta.side-by-side true

# 恢复上下排列
git config --global delta.side-by-side false
```

并排显示适合较宽的终端；窗口较窄或代码行很长时，上下排列更容易读。

### diff-so-fancy：保留上下排列，突出行内变化

[diff-so-fancy](https://github.com/so-fancy/diff-so-fancy) 会简化 diff 的显示，保留上下排列，并突出行内变化。

**开源与费用**：免费开源，采用 [MIT 许可证](https://github.com/so-fancy/diff-so-fancy/blob/next/LICENSE)。

![diff-so-fancy 官方对比示例，右侧为美化后的差异](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/c8e2367a9bee38c5611392e6d5caa4812b5829046e8e4b7bc97d46a230b45336.png)

图片来源：[diff-so-fancy 项目](https://github.com/so-fancy/diff-so-fancy#-screenshot)。

```bash
# macOS；其他系统见项目的安装说明
brew install diff-so-fancy

# 一次性体验
git --no-pager diff --color=always | diff-so-fancy

# 长期配置
git config --global core.pager 'diff-so-fancy | less --tabs=4 -RF'
git config --global interactive.diffFilter 'diff-so-fancy --patch'
```

它接收已有的 diff 输出。比较普通文件时，先用 `diff -u` 生成统一格式的差异：

```bash
diff -u file1 file2 | diff-so-fancy
```

### colordiff：给传统 diff 加颜色

[colordiff](https://www.colordiff.org/colordiff.html) 可以包装系统的 `diff`，也可以给管道中的 diff 输出着色。只想给传统命令增加颜色时，这种方式比较直接。

**开源与费用**：免费开源，采用 [GPL-2.0-or-later 许可证](https://github.com/daveewart/colordiff/blob/master/colordiff.pl)。

![colordiff 为统一格式的文件差异添加颜色](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/fb687c519da0628302f45c38b7ad788dd8cfba5f5ccf972b1d496e98297c2d2c.jpg)

图片来源：[colordiff 官方截图页](https://www.colordiff.org/screenshots.html)。

```bash
# Ubuntu/Debian
sudo apt install colordiff

# macOS
brew install colordiff

# 直接比较两个文件
colordiff -u file1 file2

# 给已有的 diff 输出着色
diff -u file1 file2 | colordiff | less -R
```

Git 自身已经支持 `git diff --color`。如果需求只是给 Git 的增删行着色，直接使用内置功能即可。

### diff-highlight：Git 源码附带的行内高亮脚本

[diff-highlight](https://github.com/git/git/tree/master/contrib/diff-highlight) 位于 Git 源码的 `contrib` 目录，用于突出一行中实际变化的部分。不同发行版的安装位置不同，也不一定默认加入 `PATH`。

**开源与费用**：免费开源，随 Git 源码提供，采用 [GPL-2.0 许可证](https://github.com/git/git/blob/master/COPYING)。

![diff-highlight 突出 Python 代码中一行内发生变化的部分](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/1189be67bd5abba0dc276b135d8c0bdc011b5030d77c497565ce9e1c6c5a939d.png)

图为使用 [Git 项目附带脚本](https://github.com/git/git/tree/master/contrib/diff-highlight)高亮折扣系数变化的实际输出渲染。

确认命令可用后再配置：

```bash
command -v diff-highlight
git config --global core.pager 'diff-highlight | less -R'
```

### ydiff：直接查看工作区或历史改动

[ydiff](https://github.com/ymattw/ydiff) 支持并排和统一格式显示，可以读取管道中的差异，也能直接获取版本库中的改动。

**开源与费用**：免费开源，采用 [BSD-3-Clause 许可证](https://github.com/ymattw/ydiff/blob/master/LICENSE)。

![ydiff 默认主题下的并排差异视图](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/a7f126d9d954d415a995d8170d8a3e686434e28ef3116b701289d1ac8807d408.png)

图片来源：[ydiff 项目](https://github.com/ymattw/ydiff)。

```bash
# macOS
brew install ydiff

# 或通过 Python 安装
pip install ydiff

# 在版本库中查看工作区差异，当前版本默认并排显示
ydiff

# 查看包含补丁的历史记录，相当于查看 git log -p 的内容
ydiff -l

# 使用上下排列的统一格式
ydiff -u
```

它只支持统一格式的 diff 输入；如果自己生成差异，记得使用 `diff -u`。

## 同一份改动的显示效果

前面 Vim Diff、delta 的本地效果图，以及下面的 Git 原生输出，使用的是同一组 Python 文件：将折扣系数从 `0.9` 改为 `0.85`，增加结果保留两位小数的处理，并把函数调用拆成多行。

修改前保存为 `before.py`：

```python
def total(price, count):
    return price * count * 0.9


print(total(100, 2))
```

修改后保存为 `after.py`：

```python
def total(price, count):
    subtotal = price * count
    return round(subtotal * 0.85, 2)


print(total(
    100,
    2,
))
```

先看 Git 原生输出，新增和删除的内容按行排列：

```bash
git --no-pager diff --no-index --color=always -- before.py after.py
```

![Git 原生 diff：按行显示同一份 Python 代码的增删](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/9e1c70c1c4dd5b4dce0e18b39b1efe86cb40582176e1928df3694c315f9d41f0.png)

再把相同的差异交给 delta，使用并排视图、行号和行内高亮：

```bash
git --no-pager diff --no-index --color=always -- before.py after.py \
  | delta --side-by-side --line-numbers --dark --paging=never
```

这条命令对应前面 delta 小节的效果图。delta 改变的是显示方式；按语法结构识别变化的工具见 difftastic 小节。

这里的 `--no-index` 用来比较任意两个文件，不要求它们位于 Git 仓库中。Git 在发现差异时会返回状态码 `1`，这属于正常结果。

## SVN 接入：区分输出美化和外部比较

### 只改善显示：使用管道

delta、diff-so-fancy、ydiff、colordiff 都可以接收已有的 diff。查看 SVN 差异时，先生成输出再交给它们处理即可，下面任选一条：

```bash
svn diff | delta
svn diff | diff-so-fancy
svn diff | ydiff
svn diff | colordiff | less -R
```

`--diff-cmd` 用于替换 SVN 的外部差异计算命令。diff-so-fancy 是输出过滤器，不应直接写成 `svn diff --diff-cmd diff-so-fancy`。

### 需要直接比较文件：适配 SVN 参数

SVN 会向外部命令传入 GNU diff 风格的选项和文件路径，不能假定所有双文件对比工具都能直接接收。[SVN 文档](https://svnbook.red-bean.com/en/1.7/svn.advanced.externaldifftools.html)给出了包装脚本的做法。

例如，新建 `svnvimdiff`：

```bash
#!/bin/sh
# 适用于 SVN 默认的外部 diff 参数，不额外传入自定义 -x 选项
exec vimdiff "$6" "$7"
```

给脚本增加执行权限，再使用绝对路径调用：

```bash
chmod +x /absolute/path/to/svnvimdiff
svn diff --diff-cmd /absolute/path/to/svnvimdiff
```

若希望长期使用，在 `~/.subversion/config` 的现有 `[helpers]` 节中设置：

```ini
[helpers]
diff-cmd = /absolute/path/to/svnvimdiff
```

difftastic 可以使用单独的 `svndifft` 包装脚本；授权执行和配置方式相同：

```bash
#!/bin/sh
exec difft --exit-code "$6" "$7"
```

[`--exit-code`](https://difftastic.wilfred.me.uk/usage.html#exit-codes) 让 difftastic 在发现语法差异时返回 `1`，符合 SVN 对外部 diff 的状态码约定。图形界面工具若通过包装脚本启动，应等待比较结束，避免使用 `&` 后台运行而提前释放临时文件。

icdiff 已提供 SVN 参数兼容，可以直接调用：

```bash
svn diff --diff-cmd icdiff
```

Kaleidoscope 的 SVN 接入可以按 **Integration… → Subversion** 中的指引设置，避免手写应用包内路径。

## 开发者用的 diff 渲染组件

### diffs.com

[diffs.com](https://diffs.com/) 对应的 `@pierre/diffs` 是开源的代码和 diff 渲染库，使用 Shiki 提供语法高亮，支持并排、上下排列和主题定制。

**开源与费用**：本文介绍的 `@pierre/diffs` 渲染库免费开源，采用 [Apache-2.0 许可证](https://github.com/pierrecomputer/pierre/blob/main/packages/diffs/LICENSE.md)。

![diffs.com 官方展示的代码差异渲染效果](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/266d5582bde9c197d144/95fdee58087fdf97fd530c5b809616ed60c17e6fb333c7a5f0d51a6eaad32819.png)

图片来源：[diffs.com 官网](https://diffs.com/)。

如果需要在自己的网页或代码审查界面中展示差异，可以考虑它。这一类库需要接入应用，和前面安装后直接使用的命令行、桌面工具用途不同。

