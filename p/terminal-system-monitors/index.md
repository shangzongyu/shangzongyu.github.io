# 2026 我使用的工具：终端里的系统监控


终端里的系统监控工具，我现在最常用的是 `btop`。想看哪一个进程占 CPU、哪个容器占内存，或者磁盘在被谁读写，手边还有几个更顺手的工具。

<!--more-->

## btop

`btop` 是我最常用的系统资源监控工具。我喜欢它的界面，CPU 曲线、内存、磁盘、网络和进程列表可以放在同一屏里。机器突然变慢时，可以先扫一眼 CPU 和内存，再看进程列表里谁占得多。

[btop 官方仓库](https://github.com/aristocratos/btop)

![btop 在 macOS 上的 CPU 和内存面板](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/6c7561f23a8bba3da24548b17be8177f5871c05bdadc1c5a8000553707348f7e.png)

## mactop

`mactop` 是给搭载 Apple 芯片的 Mac 用的终端监控工具，可以实时看性能核和能效核的负载、GPU 利用率、温度和功耗。比如导出视频时，可以看看 GPU 有没有跑满，整机功耗到了多少。

[mactop 官方仓库](https://github.com/metaspartan/mactop)

![mactop 的 CPU 核心负载、GPU 利用率和功耗面板](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/5127628ac1a5062cfb882c31757f600020fe4c4a18f41aca86706892b734c2ae.png)

图片来源见 [mactop 官方截图](https://github.com/metaspartan/mactop/blob/main/screenshota.png)。

## top

`top` 可以实时查看系统负载、内存和各进程的资源占用。临时登录一台 Linux 服务器，想看看哪个进程占 CPU，先敲 `top` 就行。

[Debian 官方 top 手册](https://manpages.debian.org/trixie/procps/top.1.en.html)

## htop

`htop` 是交互式进程查看器。想按名字找进程，或者看看它启动了哪些子进程，可以用搜索和进程树。

[htop 官网](https://htop.dev/)

![htop 的 CPU 和内存用量及进程树](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/ece99ab54b66ddd46db62eaf6f1d35e3819baa9bdb0f2bfb813aa2328acc1ee8.png)

图片来源见 [htop 官方截图页](https://htop.dev/screenshots.html)。

## atop

`atop` 可以监控 Linux 的系统和进程资源占用，也支持写入日志。服务器刚才卡了一阵，登录时已经恢复，就可以回看事先记录的日志，看看当时 CPU、内存和磁盘有多忙，以及哪些进程占用较多。

[atop 官方仓库](https://github.com/Atoptool/atop)

![atop 的系统资源统计和进程占用列表](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/6260a4318abcc6f701ab3f068f64dfd1696fb311681b8c39fb4ab9be061634cb.png)

图片来源见 [atop 官方截图页](https://www.atoptool.nl/screenshots.php)。

## ctop

`ctop` 可以在同一张表里比较多个 Docker 容器的 CPU、内存、网络和磁盘读写。想知道哪个容器占内存多时，打开扫一眼就行。

[ctop 官方仓库](https://github.com/bcicen/ctop)

![ctop 在 macOS](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/021224515b911fa35f46cac8cf5e1aee4df46ccbb5b89748e57b1cc24dda1817.png)

## iotop

`iotop` 可以在 Linux 上查看各进程的磁盘读写。磁盘忙起来时，可以用 `-o` 只看正在做 I/O 的进程或线程。

[iotop-c 官方仓库](https://github.com/Tomas-M/iotop)

![iotop 的磁盘读写速率和进程读写明细](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/1470ca2dad123bfc84631ce83ca584be8957be01bbc01667291716eb97afce03.png)

图片来源见 [iotop-c 官方示例](https://github.com/Tomas-M/iotop#sample-screenshot)。

## nethogs

`nethogs` 可以在 Linux 上按进程显示上传和下载速率。网卡流量突然升高时，可以用它看看是哪个进程在占带宽。

[nethogs 官方仓库](https://github.com/raboof/nethogs)

![nethogs 按进程列出的网络发送和接收速率](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/3ae5710cbf0282cbaeb4/5ff205e5791583a10644affc33b7d6937490415294e22b4614157318356f29fa.png)

图片来源见 [nethogs 官方截图](https://github.com/raboof/nethogs/blob/main/doc/screenshot.png)。

