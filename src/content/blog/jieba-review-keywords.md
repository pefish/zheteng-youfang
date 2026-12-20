---
title: "结巴分词零基础教程：从中文商品评价提取关键词，找回对应原文"
description: "在 Mac 上用 jieba 处理四条模拟评价，生成带原文行号的关键词清单，再核对究竟有几条投诉漏水。"
pubDate: 2026-12-20
category: "AI 工具实践"
tags: ["jieba", "中文分词", "评价分析"]
draft: false
affiliate: false
---

四条保温杯评价里，三条提到「漏水」。有多少人真的遇到了漏水？今天用结巴分词（jieba）生成一张带行号的关键词清单，再沿着行号回去读原话。做完你会得到一个可以反复使用的小程序和一份叫 `keywords.txt` 的清单。

中文句子里很少用空格隔开词语。把「杯盖很难拧开」拆成词，叫做**分词**。这里还会用到 TF-IDF，它综合考虑一个词在这批文字里出现的频率，以及它在参考资料里有多常见，从中挑出有代表性的词。下面的程序会把四条评价合起来提取五个词，再逐行找出含有这些字的评价。 [结巴分词官方说明](https://github.com/fxsjy/jieba#基于-tf-idf-算法的关键词抽取)

## 1. 打开 Mac 终端，建一个练习文件夹

准备一台能联网的 Mac。第一次运行需要下载 Python 和相关软件包，无需注册账号。本例用 uv 帮你准备软件，Python 3.12 负责执行程序。

按住 Command 键再按空格，输入「终端」，按回车。打开的窗口可以输入指令。下面每个代码框都整段选中，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

看到版本号即可继续。如果出现 `command not found: uv`，打开官方安装页，找到 macOS 的安装命令，复制到终端执行。结束后按 `⌘Q` 退出终端，重新打开，再检查一次版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/jieba-practice"
cd "$HOME/Desktop/jieba-practice"
pwd
```

第一行在桌面建文件夹，第二行进入它，第三行显示当前位置。确认结尾是 `/Desktop/jieba-practice`。接下来保持这个窗口开着。

## 2. 把四条模拟评价保存到电脑

复制下面整个框，包括第一行和最后单独一行的 `END`。第一行指定文件名，最后一行告诉终端输入结束。重复执行会覆盖同名文件。

```sh
cat > reviews.txt <<'END'
杯盖拧紧后还是漏水，书包湿了。
杯盖很难拧开，保温效果很好。
包装破了，杯子没有漏水。
杯盖上的密封圈掉了，倒过来就漏水。
END
```

在「访达 → 桌面 → jieba-practice」找到 `reviews.txt`，单击后按空格预览。应看到四行文字。把每条评价放在单独一行，这样拿到行号就能找到它。

## 3. 让程序记录关键词出现在哪几行

回到终端，粘贴下面这段。它会在同一文件夹创建 `keywords.py`。保留每行开头的空格，Python 用这些空格判断哪些操作要重复执行。

```sh
cat > keywords.py <<'END'
from pathlib import Path
import jieba.analyse

reviews = Path("reviews.txt").read_text(encoding="utf-8").splitlines()
keywords = jieba.analyse.extract_tags("\n".join(reviews), topK=5)
with open("keywords.txt", "w", encoding="utf-8") as output:
    for word in keywords:
        hits = [str(i) for i, line in enumerate(reviews, 1) if word in line]
        print(word, "原文行号", "、".join(hits), file=output)
END
```

其中 `topK=5` 表示最多取五个关键词。程序从第 1 行开始编号。即使同一个词在一行里出现两次，这一行也只记一次。

## 4. 运行程序，查看实测结果

```sh
uv run --python 3.12 --with jieba==0.42.1 --with 'setuptools<81' python keywords.py
```

`uv run` 准备运行环境，两个 `--with` 分别指定结巴分词及配套软件的版本。保留英文单引号，避免终端误读小于号。最后的 `python keywords.py` 执行刚保存的文件。

我用这四条模拟评价在本机运行时，先看到几条 `SyntaxWarning` 和 `UserWarning`，随后词典加载成功。等终端重新出现输入提示，再输入下面的命令显示清单。

```sh
cat keywords.txt
```

本次实际输出如下，也可以回到练习文件夹双击 `keywords.txt` 查看。

```text
杯盖 原文行号 1、2、4
漏水 原文行号 1、3、4
密封圈 原文行号 4
拧紧 原文行号 1
拧开 原文行号 2
```

## 5. 回到原文，数一数真正的投诉

看「漏水」对应的第 1、3、4 行。第 1 行说拧紧后仍漏水，第 4 行说倒过来就漏水。第 3 行说的是「包装破了，杯子没有漏水」。因此这四条里有 **3 条提到漏水，2 条报告了漏水问题**。如果要找密封圈的具体描述，就只读第 4 行。第 1 行没写漏水原因，先留作待核实。

换成自己的评价时，打开 `reviews.txt`，替换里面的四行文字，按 `⌘S` 保存。只重复第 4 步。每次执行会更新清单，想比较两批结果时先给旧清单改名。

## 如果没有生成清单

- **窗口一直显示 heredoc**。在新行顶格输入 `END` 再按回车。前后都不要留空格。
- **提示找不到文件**。输入 `ls` 查看当前目录，确认同时有 `reviews.txt` 和 `keywords.py`。如果打开过新终端，先重新执行第 1 步的 `cd` 命令。
- **提示 IndentationError**。说明程序缩进有误。重新复制第 3 步整个代码框，执行后再运行第 4 步。
- **想查的词没进前五**。把第 3 步里的 `topK=5` 改成 `topK=15`，重新创建并运行程序。若仍未出现，可以打开原文按 `⌘F` 搜索该词，检查评价里用了什么说法。
