---
title: "Lingua 零基础教程：在 Mac 上批量识别客户留言的语言"
description: "用四条模拟留言跑通语言识别，生成带中文标签的文本文件，检查英语、俄语、西班牙语和纯数字的分类结果。"
pubDate: 2026-12-19
category: "AI 工具实践"
tags: ["Lingua", "语言识别", "Python"]
draft: false
affiliate: false
---

收到一批海外客户留言，要把英语、俄语和西班牙语分别交给三个同事。遇到一串订单号，应该交给谁？今天用四条模拟留言做个练习。最后你会得到一份 `result.txt`，每条留言前都有中文语言标签，单独发来的数字会标为「待确认」。

Lingua 是一个用规则和统计模型判断文字语言的工具。本例把候选范围限定在团队能处理的三种语言。**范围外的留言也可能被归到其中一类**，所以第一次用自己的数据时，先抽几条核对。 [Lingua 项目说明](https://github.com/pemistahl/lingua-py)

## 1. 打开终端，准备练习目录

本例用 Mac、Python 3.12 和 uv。Python 负责执行下文的小程序，uv 负责准备 Python 和 Lingua。第一次需要联网下载软件包，练习无需注册账号。实测 Lingua 软件包下载量约 165 MiB，另外还要留出安装空间。

按住键盘上的 Command 键再按空格，输入「终端」，按回车。终端就是可以输入命令的窗口。下文每个代码框都可以整段复制。选中文字按 `⌘C`，点进终端按 `⌘V`，再按回车。

```sh
uv --version
```

看到版本号就可以继续。如果出现 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端运行。安装提示完成后，按 `⌘Q` 退出终端，重新打开再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/lingua-practice"
cd "$HOME/Desktop/lingua-practice"
pwd
```

第一行在桌面建文件夹，第二行进入它，第三行显示当前所在位置。看到末尾是 `/Desktop/lingua-practice`，就可以创建文件了。接下来在同一个终端窗口操作。

## 2. 写入四条练习留言

下面第一行让终端把后面的内容写进 `messages.txt`，单独占一行的 `END` 表示写到这里结束。复制时包含首尾两行。再次运行会覆盖同名文件，换成自己的留言前请另存原稿。

```sh
cat > messages.txt <<'END'
When will my order arrive?
Когда вы отправите заказ?
¿Cuánto cuesta el envío?
12345
END
```

打开「访达 → 桌面 → lingua-practice」，选中 `messages.txt`，按空格预览。应该能看到四行，最后一行只有数字。把它留着，等下可以检验程序在缺少语言线索时如何处理。

## 3. 创建识别程序

回终端，完整粘贴下面一段。它会创建 `detect.py`。其中的 `labels` 把三种语言对应到中文名称。程序逐行读取留言，判断语言，然后把标签和原文一起写进结果文件。Lingua 没有给出判断时，程序填入「待确认」。

```sh
cat > detect.py <<'END'
from pathlib import Path
from lingua import Language, LanguageDetectorBuilder

labels = {
    Language.ENGLISH: "英语",
    Language.RUSSIAN: "俄语",
    Language.SPANISH: "西班牙语",
}
detector = LanguageDetectorBuilder.from_languages(*labels).build()
messages = Path("messages.txt").read_text(encoding="utf-8").splitlines()
with open("result.txt", "w", encoding="utf-8") as output:
    for message in messages:
        language = detector.detect_language_of(message)
        label = labels.get(language, "待确认")
        print(label, message, sep=" | ", file=output)
END
```

这时文件夹里应该有两份文件。程序刚刚保存好，还需要运行一次才能得到结果。

## 4. 运行，打开结果文件

```sh
uv run --python 3.12 --with lingua-language-detector python detect.py
```

`uv run` 启动运行环境，`--python 3.12` 选择 Python 版本，`--with` 后面是要安装的工具包，最后的 `python detect.py` 执行刚保存的程序。第一次会显示下载进度。等窗口再次出现可以输入命令的提示，执行下面这行查看结果。

```sh
cat result.txt
```

我在本机用上面的四行输入跑了一遍，实际输出如下。

```text
英语 | When will my order arrive?
俄语 | Когда вы отправите заказ?
西班牙语 | ¿Cuánto cuesta el envío?
待确认 | 12345
```

回到桌面的练习文件夹，双击 `result.txt`。核对四行顺序、原文和语言标签，特别看数字有没有保留完整。拿到这份文件后，可以把前三条分别交给对应同事，最后一条结合前面的聊天记录判断。

## 5. 换成自己的内容

双击打开 `messages.txt`，将四行示例替换成自己的留言，每条占一行，按 `⌘S` 保存。只需重新运行第 4 步的两条命令。每次生成都会改写 `result.txt`，要对比前后两批时，先给旧结果改名。

- **终端一直显示 heredoc 或大于号**。检查是否少了最后一行。单独输入大写 `END`，前后都不要加空格，再按回车。
- **提示找不到 detect.py**。输入 `pwd` 检查位置，重新执行第 1 步的 `cd` 命令，输入 `ls` 确认有两个输入文件，再运行第 4 步。
- **短词被分错**。把同一位客户同一语种的完整句子放在一行再试。像「OK」这样的跨语言短词，建议直接标记为待人工确认。
