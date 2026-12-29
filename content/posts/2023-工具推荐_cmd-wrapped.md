---
title: 工具推荐：cmd-wrapped - 查看 Shell 历史记录
description: "cmd-wrapped 用 Rust 写成，可以统计并展示自己的 Shell 历史记录。"
slug: cmd-wrapped
date: 2023-12-20 16:00:00+0000
featuredImage: https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251114_2023-工具推荐_cmd-wrapped--查看命令行使用.webp
categories:
  - 工具推荐
tags:
  - tools
  - command-line
weight: 1
---

查看 Shell 历史记录。

<!--more-->

## 介绍

使用 Rust 实现的用户查看自己命令行的使用。

## 安装

Github：<https://github.com/YiNNx/cmd-wrapped>

```sh
# 使用 cargo
cargo install cmd-wrapped

# Arch Linux
yay -S cmd-wrapped

# 自己编译使用
git clone git@github.com:YiNNx/cmd-wrapped.git
cd cmd-wrapped

## 生成 2023年
cargo run -- 2023
## 或者
./target/debug/cmd-wrapped 2023
```

## 查看自己 2023 年命令使用

我的运行结果如下图。

![cmd-wrapped-00](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2024/upgit_20240106_cmd-wrapped-00.png)

![cmd-wrapped-01](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2024/upgit_20240106_cmd-wrapped-01.png)

![cmd-wrapped-02](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2024/upgit_20240106_cmd-wrapped-02.png)

## 查看自己 2024 年命令使用

![cmd-wrapped-2024](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2024/upgit_20241221_cmd-wrapped-2024.png)

![cmd-wrapped-2024-01](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2024/upgit_20241221_cmd-wrapped-2024-01.png)

![cmd-wrapped-2024-02](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2024/upgit_20241221_cmd-wrapped-2024-02.png)

## 查看自己 2025 年命令使用

![cmd-wrapped-2025-00](https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251231_cmd-wrapped-00.webp)

![cmd-wrapped-2025-01](https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251231_cmd-wrapped-01.webp)

![cmd-wrapped-2025-02](https://raw.githubusercontent.com/shangzongyu/blog-image/main/2025/piclist_20251231_cmd-wrapped-02.webp)

## 查看自己 2026 年命令使用

![cmd-wrapped-2026-00](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/f0699537a0c7bd7fc691/8da282db45d7b9f45dae14ffd07735e009eda2e9cd17e2c1678ec4bb32260130.png)

![cmd-wrapped-2026-01](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/f0699537a0c7bd7fc691/27531330c131f7328eba41ca591186a68eb15988858bc6ab496bae7794fe30c2.png)

![cmd-wrapped-2026-02](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/f0699537a0c7bd7fc691/0ced6a8f8b54f70b73e594e4fc9844dcfdb9c4ee8b822eb24e80f6657add787f.png)
