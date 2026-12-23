---
title: "pyspellchecker 零基础教程：批量检查英文网店文案，避开错误建议"
description: "在 Mac 上检查五行英文文案，生成带行号的拼写报告，再找出为什么收货地址会被建议改成连衣裙。"
pubDate: 2026-12-23
category: "AI 工具实践"
tags: ["pyspellchecker", "拼写检查", "英文文案"]
draft: false
affiliate: false
---

网店结账页的「收货地址」写成了 Shipping adress。拼写工具发现有错，却建议把它改成 Shipping dress。照着改，地址就变成了连衣裙。

今天用 pyspellchecker 批量检查五行模拟网店文案。它会查词典，给陌生单词找出拼法相近、使用频率较高的候选词。我们把建议写进单独的报告，保留原文逐行核对。做完后，你会知道哪些建议可以采纳，哪些需要看上下文。 [pyspellchecker 官方入门指南](https://pyspellchecker.readthedocs.io/en/latest/quickstart.html)

## 1. 准备电脑和练习文件夹

准备一台能联网的 Mac，首次运行时需要下载软件包，无需注册账号。下面用 Python 3.12 执行程序，uv 负责准备 Python 和拼写工具。所有练习文件都放到桌面的同一个文件夹里。

按住 Command 键再按空格，输入「终端」，按回车。终端是输入文字命令的窗口。对下面每个命令框，选中框里的全部内容，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

看到版本号就继续。若显示 `command not found: uv`，在官方安装页找到 macOS 的独立安装命令，复制到终端运行。完成后按 `⌘Q` 退出终端，重新打开，再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/spelling-practice"
cd "$HOME/Desktop/spelling-practice"
pwd
```

第一行创建文件夹，第二行进入它，第三行显示当前位置。确认路径以 `/Desktop/spelling-practice` 结尾，后面都在同一个窗口操作。

## 2. 保存五行待检查的文案

完整复制下面的代码框。第一行告诉终端把内容写入 `labels.txt`，最后单独一行的 `END` 表示输入结束。重复执行会覆盖同名练习文件。

```sh
cat > labels.txt <<'END'
Shipping adress
Order confimation
Track your order
Contact suport
Pay now
END
```

打开「访达 → 桌面 → spelling-practice」，单击 `labels.txt`，按空格预览。文件里应有五行，从收货地址到立即付款。第一、二、四行各有一个故意拼错的词。第三、五行用来检查程序是否会误报。

## 3. 创建只给建议的程序

回到终端，粘贴下方整段，保留行首空格。运行后会看到文件夹里多了 `proof.py`。这是 Python 程序文件。

```sh
cat > proof.py <<'END'
from pathlib import Path
from spellchecker import SpellChecker

spell = SpellChecker()
lines = Path("labels.txt").read_text(encoding="utf-8").splitlines()
with open("report.txt", "w", encoding="utf-8") as report:
    for number, line in enumerate(lines, 1):
        for word in line.lower().split():
            if word.isalpha() and word not in spell:
                suggestion = spell.correction(word) or "需人工核对"
                print(f"第{number}行 {word} → {suggestion}", file=report)
END
```

程序逐行读取文案，把单词转成小写，再按空白分开。碰到词典不认识的纯字母单词，就把行号、原词和建议写到 `report.txt`。练习只处理简单的英文短语。像 `adress!` 这样连着标点的词会被跳过，准备自己的材料时可以先把标点换成空格。

## 4. 运行检查，读懂报告

```sh
uv run --python 3.12 --with pyspellchecker==0.9.0 python proof.py
```

`uv run` 准备运行环境，`--python 3.12` 选择 Python 版本，`--with pyspellchecker==0.9.0` 安装本例用的工具版本。最后的 `python proof.py` 执行检查。首次下载完成后，等终端再次可以输入命令，再运行下面这行查看报告。

```sh
cat report.txt
```

我在本机使用上面五行模拟文案，实际得到三条建议。

```text
第1行 adress → dress
第2行 confimation → confirmation
第4行 suport → support
```

把 `labels.txt` 和 `report.txt` 并排打开，按行号读完整短语。下面是人工核对后的选择。

| 原文 | 最终写法 | 为什么这样改 |
| --- | --- | --- |
| Shipping adress | Shipping address | 这里要填收货地址，address 有两个 d。工具建议的 dress 意思是连衣裙。 |
| Order confimation | Order confirmation | 订单确认，原词少了 r。 |
| Contact suport | Contact support | 联系客服，support 有两个 p。 |

第一条尤其值得留意。程序交给纠错工具的只有 `adress`，它看不到前面的 `Shipping`，也不知道这是地址输入框。即使报告捕捉到了三处错拼，其中也只有两条建议适合直接采用。

## 5. 改完再跑一次

在访达选中 `labels.txt`，按 `⌘D` 复制一份留底。双击原来的 `labels.txt`，按表格改好三行，按 `⌘S` 保存。再次执行第 4 步的两条命令。报告会被重新写入，按这组示例预期应为空。最后读一遍第一行，确认它写的是 Shipping address。即使把它写成 Shipping dress，两个词也都能通过词典检查。

- **窗口停在 heredoc 提示**。新起一行，顶格输入 `END`，再按回车。
- **找不到 labels.txt 或 proof.py**。重新执行第 1 步的 `cd` 命令，输入 `ls` 核对文件名。缺少哪一份，就回到对应的创建步骤。
- **第一次就得到空报告**。确认保存的是带错字的练习原文，并检查文件里是否有附在单词上的标点。重新运行程序后再查看报告。
- **品牌名被标错**。对照品牌官网核实拼写。确认无误就保留原词，别按相似的普通单词替换。
