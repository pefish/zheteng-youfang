---
title: "scrubadub 零基础教程：把客服留言交给 AI 前，先在 Mac 上遮掉邮箱和电话"
description: "用一条模拟工单实测本地脱敏，检查邮箱、电话和订单号，保留能让 AI 判断问题的原话。"
pubDate: 2026-12-26
category: "AI 工具实践"
tags: ["scrubadub", "文本脱敏", "客服"]
draft: false
affiliate: false
---

客户说杯把坏了，顺手留下了邮箱、电话和订单号。你想请 AI 帮忙写一封英文回复，真正需要提供的是哪部分？这次用一份模拟工单跑一遍，看看软件能遮掉哪些内容，还有什么需要自己删。

把能识别个人的信息换成「邮箱」「电话」一类的标记，通常叫**脱敏**。scrubadub 可以在电脑上处理这段文字。我们会保留原始工单，把处理后的内容另存为 `review.txt`，逐项检查后再挑出要用的句子。 [scrubadub 官方入门说明](https://scrubadub.readthedocs.io/en/stable/)

## 1. 在 Mac 上准备练习目录

准备一台能联网的 Mac。第一次需要下载软件，练习无需注册账号。我们用 Python 3.11 执行程序，用 uv 帮忙安装 Python 和工具包。请先用下方虚构的英文样本，方便和实测结果逐字对照。

按住 Command 键再按空格，输入「终端」，按回车。这个窗口可以执行文字命令。每次选中下面一个代码框的全部内容，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

如果出现版本号，直接继续。若看到 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端运行。装好后按 `⌘Q` 退出终端，重新打开，再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/ticket-practice"
cd "$HOME/Desktop/ticket-practice"
pwd
```

第一行创建文件夹，第二行进入它，第三行显示当前位置。看到末尾是 `/Desktop/ticket-practice` 后，继续在同一个窗口操作。

## 2. 创建一条模拟工单

复制下方整个框。第一行指定写入的文件名，最后单独一行的 `END` 告诉终端输入结束。再次执行会覆盖同名练习文件。

```sh
cat > ticket.txt <<'END'
Order DEMO-472: The handle is broken.
Please email alex@example.com or call 1-800-555-0199.
END
```

打开「访达 → 桌面 → ticket-practice」，选中 `ticket.txt`，按空格预览。应该看到两行英文。第一行是订单号和损坏情况，第二行是联系方式。记住订单号里的 `472`，后面要用它检查遗漏。

## 3. 创建程序，生成一份待核对的副本

回到终端，粘贴下方整段。完成后，练习文件夹里会多出 `redact.py`。这是交给 Python 执行的小程序。

```sh
cat > redact.py <<'END'
from pathlib import Path
import scrubadub

text = Path("ticket.txt").read_text(encoding="utf-8")
cleaned = scrubadub.clean(text)
Path("review.txt").write_text(cleaned, encoding="utf-8")
END
```

程序先读取原文，再用 `scrubadub.clean` 查找并替换能识别的信息，最后写进 `review.txt`。现在执行下面一整行。

```sh
uv run --python 3.11 --with scrubadub==2.0.1 --with 'setuptools<81' python redact.py
```

`uv run` 准备运行环境，`--python 3.11` 指定 Python 版本。两个 `--with` 指定本次实测使用的工具包和配套软件版本。请保留英文单引号，让终端正确读取小于号。最后的 `python redact.py` 运行程序。

首次运行时可能看到一串下载进度。等终端重新出现输入提示符，再用下面的命令查看副本。

```sh
cat review.txt
```

## 4. 核对实测结果，找出漏掉的订单号

我在本机运行上面的命令，得到以下两行。

```text
Order DEMO-472: The handle is broken.
Please email {{EMAIL}} or call {{PHONE}}.
```

在访达里双击 `review.txt`。按 `⌘F` 打开查找框，依次搜索下面三个片段，每次先清空上一个搜索词。

| 搜索内容 | 本次结果 | 怎么处理 |
| --- | --- | --- |
| `alex@` | 找不到 | 对照第二行，邮箱已换成 `{{EMAIL}}` |
| `555-0199` | 找不到 | 电话已换成 `{{PHONE}}` |
| `472` | 仍能找到 | 订单号还在，写回复时可以省略 |

这次只需要让 AI 知道杯把坏了。第二行即使已经替换了联系方式，也可以整行省掉。下面是一份人工整理的提问示例，可以直接复制到常用的 AI 对话框里。示例只演示如何准备输入，未调用外部 AI 生成回复。

```text
客户反馈杯子的把手坏了，原话是 “The handle is broken.”
请写一封简短、礼貌的英文回复，询问客户能否提供损坏处的照片。
不要承诺退款、补发或具体处理时间。
```

## 5. 换成自己的内容时怎么检查

每次重跑都会覆盖 `review.txt`。先把需要保留的修订稿另存，再换掉 `ticket.txt` 里的练习内容，重复第 3 步最后两条命令。真实工单还要逐行核对姓名、地址、账号、订单编号和链接。不同地区的电话格式可能影响识别结果，本文只验证了上面这一条英文样本。

- **终端停在 heredoc 提示**。新起一行，顶格输入大写 `END`，按回车结束输入。
- **提示找不到文件**。重新执行第 1 步的 `cd` 命令，输入 `ls`，确认能看到 `ticket.txt` 和 `redact.py`。
- **副本中仍有联系方式**。在副本里手动删掉对应文字，再搜索原号码的后几位或邮箱用户名。最后只复制回复所需的句子，避免把原文件一起附上。
