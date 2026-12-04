---
title: "工具推荐：Secretive，把 SSH 私钥留在 Mac 的安全隔区"
description: "用 Secretive 在 Mac 上生成硬件保护的 SSH 密钥，接入 GitHub 和远程服务器，并在换电脑时更换密钥。"
slug: secretive
date: 2026-12-03T13:14:11+08:00
draft: false
categories:
  - 工具推荐
tags:
  - macos
  - ssh
featuredImage: "https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/1ac54c079e7288cb4d50/7d3938c565b69af5d848c1dafc783439cba92e944f0899dcb9214bbcbbe03920.png"
weight: 1
---

平时用 SSH 拉 GitHub 仓库、登录服务器，私钥通常就是 `~/.ssh` 里的一个文件。它可以加口令，也可以随备份一起带到下一台电脑。要是这把钥匙只打算在手边这台 Mac 上用，可以试试开源工具 Secretive，把私钥交给 Mac 的安全隔区 (Secure Enclave) 保护。[Secretive 项目主页](https://github.com/maxgoedjen/secretive)

<!--more-->

## 私钥留在 Mac 里，SSH 照常用

用 Secretive 新建密钥时，密钥对由安全隔区生成。连接 GitHub 或服务器时，SSH 客户端把签名请求交给 Secretive 的后台代理，安全隔区完成签名，客户端拿到签名结果。私钥无法导出，`~/.ssh` 里也就没有一份可被直接复制的私钥文件。GitHub 和服务器照常使用你登记的公钥验证身份。[Apple 开发者文档](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave) · [Secretive 项目说明](https://github.com/maxgoedjen/secretive#why)

本机程序仍然可以向代理发起签名请求。创建密钥时可以设为需要身份验证，签名前用 Touch ID 确认，也可以用已配置好的 Apple Watch 批准。需要手动确认的密钥适合日常操作，后台定时任务则可能卡在等待确认这一步。[Secretive 的访问控制说明](https://github.com/maxgoedjen/secretive#access-control)

## 安装并创建密钥

以下按 Secretive 4.0.0 说明，最低要求是 macOS 15。使用安全隔区需要带有该硬件的 Mac，例如搭载 Apple 芯片的机型。[Secretive 4.0.0 发布说明](https://github.com/maxgoedjen/secretive/releases/tag/v4.0.0) · [Apple 的硬件要求](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)

```bash
brew install --cask secretive
```

也可以从发布页下载。首次打开应用时，跟着设置向导启用后台代理 SecretAgent，然后在代理状态页确认它正在运行，并记下页面显示的套接字路径。[Homebrew 安装页](https://formulae.brew.sh/cask/secretive) · [GitHub 发布页](https://github.com/maxgoedjen/secretive/releases/latest) · [Secretive 官网](https://secretive.dev/)

点 Secretive 右上角的 **+** 新建密钥，名字可以取 `GitHub - MacBook`，密钥类型选 ECDSA-256，保护级别选 **Require Authentication**。创建后复制公钥，并记下详情里 **Public Key Path** 显示的公钥文件路径。手头已有的 SSH 私钥无法导入安全隔区，可以先保留旧密钥，等新密钥验证通过后再决定是否撤销旧公钥。[Secretive 常见问题](https://github.com/maxgoedjen/secretive/blob/main/FAQ.md)

![Secretive 的密钥详情页，显示右上角的新建按钮、代理状态，以及选中密钥的公钥和文件路径](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/1ac54c079e7288cb4d50/85cd3969da7238a4f78e7822762a626f5a026b8b22c7ba73b073d624ef0341d0.png)

图中是项目文档使用的示例密钥。[Secretive 官方截图](https://github.com/maxgoedjen/secretive/blob/v4.0.0/README.md)

## 用 GitHub 试一次

1. 在 GitHub 的设置中进入 **SSH 和 GPG 密钥**，新建 SSH 密钥。选择身份验证密钥作为类型，粘贴刚才复制的公钥并保存。[GitHub 添加 SSH 密钥文档](https://docs.github.com/zh/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
2. 编辑本机的 `~/.ssh/config`。已有 `Host github.com` 时，把配置合并进去。有通用的 `Host *` 时，把 GitHub 这一段放在它前面。将 `IdentityFile` 改成 Secretive 显示的公钥文件路径，`IdentityAgent` 以代理状态页显示的路径为准。这里可以用公钥文件指定身份，签名时 OpenSSH 会向代理请求使用对应的私钥。[OpenSSH 配置手册](https://man.openbsd.org/ssh_config#IdentityFile)

   ```sshconfig
   Host github.com
       IdentityAgent "~/Library/Containers/com.maxgoedjen.Secretive.SecretAgent/Data/socket.ssh"
       IdentityFile "/你的公钥文件绝对路径/github.pub"
       IdentitiesOnly yes
   ```

3. 在终端测试连接。首次连接时，先核对终端显示的主机指纹，再确认。按系统提示授权后，看到带有自己 GitHub 用户名的认证成功消息，就可以用这把密钥访问 SSH 地址的仓库。GitHub 同时提示不提供 Shell 访问，这是正常的。[GitHub 测试 SSH 连接文档](https://docs.github.com/zh/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

   ```bash
   ssh -T git@github.com
   ```

如果原来就能连上 GitHub，想确认这次用的是新密钥，可以运行 `ssh -vT git@github.com`，把 `Server accepts key` 那一行的指纹和 Secretive 里显示的指纹对一下。如果仓库的 `git remote -v` 显示 `https://github.com/...`，把远程地址切到 `git@github.com:用户名/仓库名.git`，后续 Git 操作才会走这套 SSH 配置。[GitHub 管理远程仓库文档](https://docs.github.com/zh/get-started/git-basics/managing-remote-repositories)

## 登录服务器和换电脑

接入自己管理的服务器也一样。用现有的登录方式把新公钥追加到目标用户的 `~/.ssh/authorized_keys`，再给这台机器加一段对应的 SSH 主机配置。可以给服务器单独建一把密钥。先保留原来的 SSH 会话，另开一个终端验证新密钥能登录，再撤销旧公钥。[OpenSSH 登录与公钥说明](https://man.openbsd.org/ssh#AUTHENTICATION)

换 Mac 时，在新电脑上生成新密钥，把新公钥加到 GitHub 和服务器，确认能用后再撤销旧公钥。安全隔区里的私钥无法随备份恢复，给重要服务器留一个独立的登录方式，旧电脑坏了也能进去换钥匙。[Secretive 的备份与迁移说明](https://github.com/maxgoedjen/secretive#backups-and-transfers-to-new-machines)
