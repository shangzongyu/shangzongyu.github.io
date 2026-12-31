# 工具推荐：T3 Code


T3 Code 是个开源的 AI 编程工具，可以在同一个界面里用 Codex、Claude Code 等编程代理，继续用原来的账号。最近写代码我基本都使用它。

下班或者出门前把写好任务留在电脑上跑，途中收到通知，再用手机打开同一个会话看看结果，或者接着补一句。这是我喜欢 T3 Code 手机端的地方。

<!--more-->

## 我平时怎么用 T3 Code

### 我最常用的布局

我平时最常用的是这个布局：左边切换会话，中间看代理的回复，底部留一个终端跑命令，右侧开着 Lazygit 看文件改动和提交记录。需要看移动端时，还可以把 iPhone 模拟器悬浮在会话旁边。

![我最常用的 T3 Code 布局，底部是终端，右侧是 Lazygit，会话旁悬浮着 iPhone 模拟器](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/bff116e3274125fd1136aca11fa3ed0c96cf2acb064903dc96e80626a0019ab6.png)

如果只想看代理刚才那一轮改了什么，可以在右侧的 **Diff** 面板选 **Turn changes**。比如发现它改了两处测试，但漏了一个边界条件，可以直接选中对应的代码行写批注。几处意见可以一起发回会话，代理就知道每条意见指的是哪几行。[Diff 与行内批注](https://t3.codes/docs/diffs)

### T3 Connect：用手机接着电脑上的会话

我用 T3 Connect 连回电脑，离开桌面后也能看进度、回复代理的问题，或者发起新任务。任务跑完、报错或需要我确认时，手机通知会提醒我回来处理。这个功能需要在电脑端开启活动发布，并在手机端打开通知。[移动通知官方说明](https://t3.codes/docs/mobile-notifications)

在电脑端打开 **Settings → Sharing & access**，登录并开启 T3 Connect。手机端登录同一个账号，选中这台电脑对应的环境即可。电脑需要保持唤醒，T3 Code 服务也要继续运行。家里有一台常开的机器的话，可以用 `t3 up` 配置后台服务，出门后照样连得上。[T3 Connect 官方说明](https://t3.codes/docs/remote-access)

![手机端通过 T3 Connect 连回 Mac 后显示的会话列表](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/fddc98f51dd4f1fad9ed7c29a90095c6d7dfaba9745e0f3606e62202f8aad25f.png "在手机上选中 Mac，就能打开电脑上的会话。")

路上遇到信号不好的地方，也可以先在手机上写好消息并加入队列，连上后再发送，附件会继续上传。代理正在工作时，补充消息可以排到下一轮。如果当前代理支持 **Steer**，也可以把消息发进正在进行的这一轮。[消息排队与离线发送](https://t3.codes/docs/composer)

### 在同一个会话里换模型或 Provider

比如先让 Codex 修一个报错，再从输入框旁的选择器切到 Claude Code，请它看刚才的改动有没有漏掉边界情况。也可以在同一个 Provider 下选另一个模型，两种切换都可以留在原来的会话里做。

跨 Provider 时，T3 Code 会把一部分会话历史交给新会话。对话较长时，会优先保留最初的需求、最近的对话和关键命令结果。之前的附件不会自动带过去，如果第二个代理也需要看同一张截图，可以再附一次。[跨 Provider 的上下文交接](https://t3.codes/docs/portable-handoffs)

### 用 Git worktree 并行处理任务

同一个仓库有两件事要同时做时，我会给任务分别开会话。新建时选 **New worktree**，每个任务就有自己的分支和工作目录。比如一个会话修问题，另一个会话试新功能，即使两边动到同一个文件，各自的改动也留在自己的工作目录里。[会话与 worktree](https://t3.codes/docs/thread-sidebar)

## 在会话里调试网页和移动应用

### 内置浏览器：直接在网页上圈出问题

在会话右侧打开 **Browser**，可以把本地开发页面放到对话旁边。比如登录页在手机宽度下出现横向滚动，可以先把预览切到手机尺寸，再用元素选择器点到溢出的区域，附一条批注发给代理。改完之后就在同一个预览里刷新，看看问题还在不在。[内置浏览器官方说明](https://t3.codes/docs/browser)

> PS：但是这标注功能没有 ChatGPT 自己的好用。

### Devices：在对话旁边调试移动应用

做移动端开发时，可以用 Devices 把 iOS 模拟器、Android 模拟器或 Android 真机的实时画面放到对话旁边。在项目会话里打开右侧面板，选 **Device**，就能启动模拟器或接入已经运行的设备。可以直接在画面上点击、滑动和输入，也可以打开工具面板切换深色模式、调整字号，或者模拟定位。

![T3 Code 的 Devices 面板在会话右侧显示 iPhone 17 Pro Max 模拟器](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/477124113a24c01937fc6ca89be76dd73df7acefbbf93dc7b30c6e9baecc13c9.png "右侧是 iPhone 17 Pro Max 模拟器，左边可以继续看会话和终端。")

在 **Settings → Devices** 里开启 **Agents can use devices** 后，Codex 或 Claude Code 等代理也能查看和操作设备。比如发现登录页在大字号下把按钮挤出了屏幕，可以让代理在模拟器里复现问题，改完代码后再走一遍登录流程。已经打开的代理会话需要重启，才能使用设备工具。

设备由运行 T3 Code 服务的主机接入。iOS 模拟器需要装有 Xcode 的 Mac，Android 模拟器需要配置 Android SDK 和虚拟设备，Android 真机则需要开启调试并通过 ADB 连接。也可以通过 SSH 接入另一台机器上的模拟器。用 T3 Connect 从手机连回开发机时，还能在手机上的会话里查看和操作设备画面。[T3 Code v0.1.13 的 Devices 文档](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/devices.md)

## 接入和自定义

官网：<https://t3.codes/>

![T3 Code 官网的桌面界面截图](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/55e626c516dbec901e3d2980da75d9653285b861ab461f240f08ff20a56f7c2f.webp)

如果之前已经在命令行里用 Codex、Claude Code 或 Pi 做过项目，欢迎页可以扫描这些工具用过的目录，导入最近活跃的会话。导入会保留最初的提问和近期可见的对话文字，旧的工具活动和附件留在原会话里。[欢迎页与会话导入](https://t3.codes/docs/welcome-page)

### 支持哪些 Provider

除了 Codex 和 Claude Code，T3 Code 还可以接入其他编程代理。截至 2026 年 12 月 2 日，稳定版 v0.1.13 内置了 10 个 Provider，其中 4 个用 ACP (Agent Client Protocol) 和代理通信。在设置里，这 10 个都可以直接启用。[稳定版 Provider 列表](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/install.md#providers)

| 接入方式               | 支持的 Provider                                                                                                                           |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 内置专用集成           | Codex、Claude Code、Cursor、OpenCode、Pi、Muse Code                                                                                       |
| 内置，底层走 ACP       | Grok Build、Google Antigravity、Kiro、fx                                                                                                  |
| 通过 ACP Registry 添加 | GitHub Copilot CLI、Gemini CLI、Qwen Code、Kimi Code、MiniMax Code、GLM Agent、Cline、Devin、Factory Droid、Junie、Goose、Mistral Vibe 等 |

比如想用 GitHub Copilot CLI，在 **Settings → Providers → Add provider → Show more** 里搜 GitHub Copilot，添加之后按提示登录就行。如果你已经装好了一个支持 ACP 的代理，也可以在同一页选 **Local ACP command**，填入可执行文件和启动参数。[T3 Code 的 ACP 接入说明](https://github.com/pingdotgg/t3code/blob/v0.1.13/docs/user/providers-acp.md) · [ACP Registry 完整列表](https://agentclientprotocol.com/get-started/registry)

Grok Build 有个版本差异。12 月 1 日，T3 Code 主分支把原来的 Grok ACP 和 Cursor SDK 集成合并成一个 Grok Build 入口，底层沿用 Cursor SDK。上表按稳定版 v0.1.13 列出。[官方变更记录](https://github.com/pingdotgg/t3code/pull/46363)

### 主题

- [Pixel Quest](https://t3themes.com/themes/pixel-quest/)：16-bit 像素游戏风，动态星空、魔法阵和城堡

  ![Pixel Quest 深色主题预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/8849ba990eda97c9acbc79cb457f33e427bfbb180e0ea6bac1c29cef9b9cd336.png)

- [Koi Pond](https://t3themes.com/themes/koi-pond/)：像素锦鲤池塘，聊天背景还有游动动画

  ![Koi Pond 深色主题预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/9594e877325173784626872186c8661aeb54cde27ba648475682f71c36573495.png)

- [Neon Sakura](https://t3themes.com/themes/neon-sakura/)：霓虹粉与青蓝色搭配的赛博朋克风格

  ![Neon Sakura 深色主题预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/52709dd85c7d6030da7ea5587ca3d708794f39e60c02f3e67570c4918a93eb83.png)

- [NieR：Automata](https://t3themes.com/themes/nier-automata/)：尼尔风格的复古纸张配色，支持深浅模式

  ![NieR Automata 浅色主题预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/52da30c78a49431a1b45259aec720f853fc6ae9a4fee5732ea246a11d4c65de3.png)

- [Brass Lasers Liquid Metal](https://t3themes.com/themes/brass-lasers-liquid-metal/)：石墨灰与金属色搭配，质感很不错

  ![Brass Lasers Liquid Metal 深色主题预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/6b12c60e38eeec9588db18dc3387bb0e46e44cfca16de35451aa0562ee7ee3fa.png)

- [Apple Frost](https://t3themes.com/themes/apple-frost/)：苹果风格的简洁配色，适合喜欢浅色界面的用户

  ![Apple Frost 浅色主题预览](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e2e94dd81f80b97d4356/0db78ae70d8dcda591133dc9568f01dbfbee207d6bd40d46d98789a86404ed87.png)

## 我还没用到的功能

项目配置 `t3.json` 我还没用起来。它可以把安装依赖、启动预览、跑测试这些命令写进仓库，之后从会话里直接运行，也可以在新建 worktree 时自动执行初始化脚本。[项目脚本官方说明](https://t3.codes/docs/t3-json)

