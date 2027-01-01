---
title: "Google Magika 零基础教程：文件没了后缀，怎么判断它原来是什么格式？"
description: "在 Mac 上用三个内容相同、文件名不同的样本实测 Magika，识别无后缀文件和误标的 JPG，再保存一份格式报告。"
pubDate: 2027-01-01
category: "AI 工具实践"
tags: ["Magika", "文件整理", "macOS"]
draft: false
affiliate: false
---

整理旧资料时，碰到一个叫 `unknown` 的文件，旁边还有一张打不开的 `photo.jpg`。如果文件名曾被改过，怎么知道该用什么软件打开？这次先做三个自己知道答案的样本，再用 Google 的 Magika 检查，看看它能不能认出藏在不同文件名下的同一份网页。

文件名末尾的 `.jpg`、`.html` 叫作**扩展名**，也叫后缀。改名只会换掉这个标记，里面保存的数据仍然一样。Magika 使用机器学习模型分析文件内容，推测它的类型。完成练习后，你会在桌面得到一份 `report.txt`，里面列出每个文件和识别结果。 [Google Magika 官方项目说明](https://github.com/google/magika)

## 1. 在 Mac 上打开终端

准备一台能联网的 Mac。首次运行会下载工具包，练习无需注册账号。下面用 uv 准备 Python 3.12 和 Magika。你只需把命令复制到 Mac 自带的「终端」里。

按住 Command 键再按空格，输入「终端」，按回车。选中下面一行文字，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

出现版本号就可以继续。如果出现 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端执行。完成后按 `⌘Q` 退出终端，重新打开，再检查一次版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

## 2. 创建三个已知答案的文件

把下面三行一起复制到终端，按回车。它们会在桌面建一个练习文件夹、进入其中，再显示当前位置。

```sh
mkdir -p "$HOME/Desktop/magika-practice"
cd "$HOME/Desktop/magika-practice"
pwd
```

确认最后显示的路径以 `/Desktop/magika-practice` 结尾。后面的命令会写入同名练习文件，请在这个目录里操作。

下面整段从第一行复制到最后一行。第一行指定文件名，单独占一行的 `END` 表示网页内容写完了。最后两条 `cp` 命令分别复制一份网页，给副本取不同的名字。

```sh
cat > notice.html <<'END'
<!doctype html>
<html lang="zh">
<head><meta charset="utf-8"><title>读书会</title></head>
<body><h1>周六读书会</h1><p>请带一本书。</p></body>
</html>
END
cp notice.html unknown
cp notice.html photo.jpg
```

打开「访达 → 桌面 → magika-practice」。这里应该有三个文件。如果访达隐藏了扩展名，可以回到终端输入 `ls` 并按回车，查看完整文件名。先猜一下，那个叫 `photo.jpg` 的副本会被识别成什么？

## 3. 一次检查三个文件

回到刚才的终端，执行下面一整行。

```sh
uv run --python 3.12 --with magika magika notice.html unknown photo.jpg > report.txt
```

- `uv run --python 3.12` 准备运行环境。
- `--with magika` 让 uv 加载工具包，紧接着的第二个 `magika` 启动识别程序。
- 三个文件名用空格隔开，表示逐个检查。
- `> report.txt` 把结果写到文件里。重复运行会更新这份报告。

首次安装可能出现下载进度。等到窗口可以再次输入命令时，执行下面一行显示报告。

```sh
cat report.txt
```

我在本机用上述样本实测，得到以下三行。

```text
notice.html: HTML document (code)
unknown: HTML document (code)
photo.jpg: HTML document (code)
```

三行都显示 `HTML document`，代表网页文档。第一行是用来对照的原件。第二行没有后缀，第三行带着图片后缀，Magika 仍然给出了相同的结果。

## 4. 给副本补上后缀，再验证内容

这一步只对刚刚自己创建的 `unknown` 做。执行下面这行，在同一目录里制作一份带网页后缀的新副本。

```sh
cp unknown recovered.html
```

在访达里双击 `recovered.html`。浏览器应显示「周六读书会」和「请带一本书。」这是根据练习网页写出的预期画面。本次实测覆盖三个文件的创建和格式识别，浏览器显示效果可自行对照。

## 5. 换成你自己的文件

先在访达里复制一份待查文件到练习文件夹。假设副本叫「旧资料 01」，把下面引号内的名字换成你的完整文件名。引号能让命令把含空格的名称作为一个整体读取。

```sh
uv run --python 3.12 --with magika magika "旧资料 01"
```

这次结果会直接显示在终端。对照文件来源和用途再决定如何处理副本。文件类型预测有出错的可能，也无法证明附件安全。来源不明的文件可以先记录识别结果，避免直接双击运行。

## 遇到问题怎么处理？

- **窗口停在 heredoc 提示**。在新的一行顶格输入大写 `END` 再按回车。确认两个副本也已创建。
- **提示 No such file or directory**。重新执行第 2 步的 `cd` 命令，输入 `ls` 查看文件名，核对空格和后缀。
- **报告是空的**。把命令末尾的 `> report.txt` 去掉再执行一次，查看终端提示。若下载失败，先确认网络恢复，再运行原命令。
- **类型显示未知**。在访达里选中文件，按 `⌘I` 查看大小。若为零字节，先从原来源重新复制或下载。给空文件补后缀无法找回内容。
