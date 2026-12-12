---
title: ' Ladybird 在 Debian 13 上不完全安装和测评指南'
description: '没有 Linux 系统便用 InsatBox 尝试，这是一篇在 Ai 的帮助下写的安装和测试'
pubDate: '2026-12-11'
updatedDate: '2026-12-12'
---

## 1. 环境说明
输入如下命令查看版本号
```bash
cat /etc/os-release
```
![Linux版本查询](https://img.linexic.top/file/zsl0Sfn3.png)

> 系统：Debian 13 trixie，4 vCPU / 8 GiB，20 GiB 磁盘（`/data`），HOME 为 `/data/home`，登录用户 `dev`，免密 sudo，无 GPU

- Ladybird 没有 apt 包，只能用官方预编译 AppImage。
- AppImage 文件：`ladybird-2026.49.0-Linux-x86_64.AppImage`，114 MB，放在 `/data/home`。
- 浏览器官网：<https://ladybird.org/>

## 2. 解包 AppImage

直接跑 AppImage 会失败，缺 `fusermount` / `libfuse`，所以改成解包后运行。

在 InstaBox 机器终端里执行（工作目录 `/data/home`）：

```bash
cd /data/home
./ladybird-2026.49.0-Linux-x86_64.AppImage --appimage-extract
```

预期结果：

- 生成 `squashfs-root` 目录，约 323 MB
- 启动入口为 `/data/home/squashfs-root/AppRun`，它是指向 `usr/bin/ladybird` 的符号链接

## 3. 装运行依赖

```bash
sudo apt update
sudo apt install -y libgl1 libegl1 libopengl0
```

已验证的版本：`libgl1`、`libegl1`、`libopengl0` 均为 `1.7.0-1+b2`。

检查依赖是否缺失：

```bash
ldd /data/home/squashfs-root/AppRun
```

预期结果：没有 `not found`。

## 4. 验证版本

```bash
/data/home/squashfs-root/AppRun --version
```

预期输出：

```text
Version 2026.49.0
```

退出码为 0。

## 5. 装解压工具

Ladybird 解包之外，顺手装了常用解压工具，后面解压别的软件也能用：

```bash
sudo apt update
sudo apt install -y unzip p7zip-full xz-utils file
```

已验证的版本：

| 工具 | 版本 |
| --- | --- |
| UnZip | 6.00（20 April 2009） |
| 7-Zip | 25.01 (x64) 2025-08-03 |
| p7zip-full | 16.02 |
| xz (XZ Utils) | 5.8.1 |
| file | 5.46 |

常用命令：

```bash
unzip 文件.zip
7z x 文件.7z
```

## 6. 做桌面启动项

创建两份相同的 `.desktop` 文件，一份进应用菜单，一份放桌面：

- `~/.local/share/applications/ladybird.desktop`
- `~/Desktop/ladybird.desktop`（如果 `~/Desktop` 不存在，先 `mkdir -p ~/Desktop`）

文件内容：

```ini
[Desktop Entry]
Name=Ladybird
Exec=/data/home/squashfs-root/AppRun
Icon=/data/home/squashfs-root/org.ladybird.Ladybird.svg
Type=Application
Categories=Network;WebBrowser;
Terminal=false
```

图标路径是真实存在的：`squashfs-root` 里有 `org.ladybird.Ladybird.svg`。

设为可执行并校验：

```bash
chmod +x ~/.local/share/applications/ladybird.desktop ~/Desktop/ladybird.desktop
desktop-file-validate ~/.local/share/applications/ladybird.desktop
```

预期结果：校验退出码为 0，两个文件均为 186 kb。

> 注意：第一次用 heredoc 写这个文件时，终端换行没被识别，中断后改用 `printf` 单行重写才写对。如果 heredoc 写坏了，直接用 `printf` 重写一遍再校验。

## 7. 加到 XFCE 底部快捷栏

这台机是 XFCE 环境（`~/.config/` 下有 `xfce4`），用 `xfconf-query` 加启动器：

```bash
xfconf-query -c xfce4-panel -p /panels/panel-1/plugin-ids -s 1 -s 2 -s 3 -s 4 -s 5 -s 6
# 新增 plugin-6 为 launcher，items=ladybird.desktop
DISPLAY=:1 xfce4-panel -r
```

预期结果：

- 面板进程正常运行
- 底部快捷栏出现 Ladybird 图标（白底蓝色 Ladybird 标志）
- 桌面上的 `.desktop` 文件双击也能打开

## 8. 启动验证

### 命令启动

```bash
DISPLAY=:1 /data/home/squashfs-root/AppRun
```

打开指定网站：

```bash
/data/home/squashfs-root/AppRun https://www.linexic.top
```

后台启动（日志写到 `/tmp/ladybird.log`）：

```bash
DISPLAY=:1 nohup /data/home/squashfs-root/AppRun > /tmp/ladybird.log 2>&1 &
```

### 预期结果

- 窗口在桌面中央打开，标签页标题为 `Welcome`，地址栏为 `about:welcome`
- 页面大标题为 `Welcome to Ladybird`，下方有 `Search engine` 选择界面
- 进程里能看到 `ladybird-hub`、`ladybird-net`、`ladybird-gpu`、`ladybird-render` 

![预期结果](https://img.linexic.top/file/UyAj7sj1.png)

## 初体验

![打开网页](https://img.linexic.top/file/so7Toes2.png)
令我意外的是输入`g`会自动跳出`github.com`本来只是想搜索`google.com`的
![打开网页](https://img.linexic.top/file/NInQvDpG.png)
![image.png](https://img.linexic.top/file/NztfZIm3.png)
外观上也有暗色模式
![暗暗色模式](https://img.linexic.top/file/dIWYokLI.png)

目前浏览器不能安装扩展这是美中不足的事情

## 更新

> 系统版本同上

```bash
cd /data/home
mv squashfs-root squashfs-root.old
./ladybird-新版本号-Linux-x86_64.AppImage --appimage-extract
```
