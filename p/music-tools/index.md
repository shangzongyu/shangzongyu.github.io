# 工具推荐：音乐


选播放器，可以先看自己的歌单和曲库放在哪里。这篇整理了五款工具，覆盖网易云、YouTube Music、本地曲库、自建音乐服务和插件音源。

<!--more-->

## AlgerMusicPlayer

**适合已经在用网易云歌单，想在电脑上同步歌单、看桌面歌词的人。**

登录网易云账号后可以同步歌单。歌词有独立的桌面窗口，切到其他应用时也能继续看。需要用另一台设备切歌时，可以用它的远程播放控制。

![AlgerMusicPlayer 播放界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2025/upgit_20250708_music-algerkong.png)

[GitHub](https://github.com/algerkong/AlgerMusicPlayer) · [下载安装包](https://github.com/algerkong/AlgerMusicPlayer/releases/latest)

## Pear Desktop

**适合平时主要用 YouTube Music，想在独立桌面窗口听歌、用插件调整播放体验的人。**

下面是我用过的几个插件：

- **SponsorBlock**：跳过社区标记的片头、片尾和音乐视频里没有音乐的片段。
- **Scrobbler**：把播放记录同步到 Last.fm 或 ListenBrainz。
- **Playback Speed**：给播放器加一个速度滑块，比如可以放慢一段吉他独奏，听清细节。

![Pear Desktop 更名前的播放界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2025/upgit_20250708_music-youtube.png)

macOS 可以用 Homebrew 安装：

```sh
brew install pear-devs/pear/pear-desktop
```

[GitHub](https://github.com/pear-devs/pear-desktop) · [下载安装包](https://github.com/pear-devs/pear-desktop/releases/latest)

## YesPlayMusic

**适合用 Jellyfin 或 Navidrome 管理曲库，想在电脑上播放自建曲库的人。**

新版 YesPlayMusic 可以直接播放本地文件，也能接入自建音乐服务。打开设置，在插件页点击安装插件。Jellyfin 用户可以选同名插件，Navidrome 用户可以选 Subsonic。装好后，从窗口左下角切换音乐来源。

早期的 YesPlayMusic 主打网易云，下面这张图是旧版界面。新版支持 macOS、Windows 和 Linux，安装包可以从 GitHub 发布页下载。

![旧版 YesPlayMusic 的网易云音乐界面](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2025/upgit_20250708_music-YesPlayMusic.png)

[中文文档](https://github.com/qier222/YesPlayMusic/blob/main/README.zh-CN.md) · [下载安装包](https://github.com/qier222/YesPlayMusic/releases/latest)

## Spotube

**适合想按需接入在线歌单和播放音源，愿意自己配置插件的人。**

Spotube 通过插件接入曲库、歌单和音源。挑插件时，可以先确认它能否导入你常用的歌单，以及能提供哪些播放音源。支持 macOS、Windows、Linux 和 Android。

![Spotube 项目配图](https://raw.githubusercontent.com/shangzongyu/blog-image/main/hashnode/2025/upgit_20250708_music-spotube_banner.png)

[官网与下载](https://spotube.org/) · [GitHub](https://github.com/team-spotube/spotube)

## MyGo Music

**适合把 MP3、FLAC 等音乐文件存在电脑上，想按专辑和艺人整理曲库的人。**

添加音乐文件夹后，MyGo Music 会读取歌曲标签、封面以及单独存放的 `.lrc` 歌词。支持 macOS、Windows 和 Linux。

![MyGo Music 播放界面，左侧是专辑封面和播放控件，右侧是歌词与译文](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/e50342e1ca960fd8937b/f0892d1aff2a150cd224f2ecd8f4cb1ffefb3a0a18e53749099a9e0d4ddbf685.webp)

[官网与下载](https://music.egoist.dev/) · [截图来源](https://github.com/egoist/mygo-music/issues/88)

