---
title: "spaCy 零基础教程：把一段中文口播稿拆成逐句编号的录音清单"
description: "在 Mac 上用 spaCy 按句号、问号和感叹号拆分口播稿，保留句中停顿，生成可以逐句核对的文本文件。"
pubDate: 2026-12-27
category: "AI 工具实践"
tags: ["spaCy", "中文分句", "口播稿"]
draft: false
affiliate: false
---

录完一段活动预告，才发现把「下午两点」念成了「下午三点」。如果稿子已经逐句编号，只要在录音时记下「重录 03」，就能迅速找到要补的那一句。

这个练习用自然语言处理工具 spaCy，把一整段中文变成一份带编号的录音清单。原稿放在 `script.txt`，结果写进 `lines.txt`。我们用的是 spaCy 的规则分句功能，按指定的标点判断句子在哪里结束。它不需要额外下载训练模型，生成的清单也不含音频时间码。 [spaCy 分句组件官方文档](https://spacy.io/api/sentencizer)

## 1. 在 Mac 上建一个练习文件夹

准备一台能联网的 Mac，首次运行需要下载软件包。练习无需账号或麦克风。我们用 Python 3.12 执行程序，用 uv 来准备 Python 和需要的软件包。

按住 Command 键再按空格，输入「终端」，按回车。终端是可以输入命令的窗口。每次选中一个代码框里的全部内容，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

看到版本号就继续。若出现 `command not found: uv`，打开官方安装页，找到适用于 macOS 的独立安装命令，复制到终端执行。装好后按 `⌘Q` 退出终端，重新打开，再查一次版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/voice-practice"
cd "$HOME/Desktop/voice-practice"
pwd
```

第一行在桌面建文件夹，第二行进入它，第三行显示当前位置。确认末尾是 `/Desktop/voice-practice`。接下来在同一个窗口操作。

## 2. 保存一段口播稿

完整复制下面三行。第一行指定文件名，最后单独一行的 `END` 告诉终端输入结束。重复执行会覆盖同名练习文件。

```sh
cat > script.txt <<'END'
周末去哪儿？来社区图书馆吧！下午两点开始，记得带一本旧书。我们门口见。
END
```

打开「访达 → 桌面 → voice-practice」，选中 `script.txt`，按空格预览。你会看到一段活动预告。先自己读一遍，留意「开始」后面的逗号。这里读的时候可以停一下，但我们想让后半句和时间留在同一行。

## 3. 告诉程序哪些标点算一句结束

回到终端，粘贴下面整个代码框。保留行首空格，Python 靠缩进判断哪些动作需要重复。运行后文件夹里会多出 `split_lines.py`，它就是分句程序。

```sh
cat > split_lines.py <<'END'
from pathlib import Path
import spacy

text = Path("script.txt").read_text(encoding="utf-8").strip()
nlp = spacy.blank("zh")
nlp.add_pipe("sentencizer", config={"punct_chars": ["。", "！", "？"]})
sentences = [s.text.strip() for s in nlp(text).sents if s.text.strip()]
with open("lines.txt", "w", encoding="utf-8") as output:
    for number, sentence in enumerate(sentences, 1):
        print(f"{number:02d}  {sentence}", file=output)
END
```

`spacy.blank("zh")` 建立中文处理环境。接下来那行里的 `punct_chars` 指定句末标点。列表中只有中文句号、感叹号和问号，所以逗号后面的内容会留在原句里。最后两行把每句话写进清单，`02d` 让一位数编号补一个前导零，方便上下对齐。

## 4. 生成清单，检查第三行

在终端输入下面一整行。第一次会显示下载和安装进度，等到窗口重新出现输入提示再继续。

```sh
uv run --python 3.12 --with spacy==3.8.7 --with click python split_lines.py
```

`uv run` 准备运行环境，`--python 3.12` 选择 Python 版本。两个 `--with` 分别引入 spaCy 和它要用到的 click 软件包。最后的 `python split_lines.py` 运行刚保存的程序。接着显示结果文件。

```sh
cat lines.txt
```

我在本机用上面这段练习稿跑了一遍，实际输出如下。

```text
01  周末去哪儿？
02  来社区图书馆吧！
03  下午两点开始，记得带一本旧书。
04  我们门口见。
```

回到桌面上的练习文件夹，双击 `lines.txt`。确认有四行，头两行保留了问号和感叹号，第 03 行完整保留了时间和要带的东西。现在如果要补录时间，就照着第 03 行完整念一次，给补录文件起名时也可以带上 03。

## 5. 换成自己的稿子

双击打开 `script.txt`，用自己的口播稿替换练习文字，按 `⌘S` 保存。只重复第 4 步的两条命令。每次运行都会更新 `lines.txt`，旧清单上有录音备注时，先复制一份留底。

想让示例里的时间和携带物品分开录？把原稿里的「开始，」改成「开始。」再运行。按照分句规则，预期会得到五行，最后一句的编号也会变成 05。正式录音前先定好标点，方便后续对照录音文件。

## 卡住时怎么处理？

- **提示 No module named 'click'**。我第一次只加载 spaCy 时遇到了这个错误。完整复制第 4 步带 `--with click` 的命令重新执行，本机已验证可以生成清单。
- **终端一直显示 heredoc**。新起一行，顶格输入大写 `END` 再按回车。
- **提示找不到文件**。重新运行第 1 步的 `cd` 命令，输入 `ls` 确认能看到 `script.txt` 和 `split_lines.py`。
- **好几句话挤在一起**。先看原稿里用的是英文问号 `?` 还是中文问号 `？`。本例只处理列出的三种中文标点，把句末符号改好后保存，再运行第 4 步。
