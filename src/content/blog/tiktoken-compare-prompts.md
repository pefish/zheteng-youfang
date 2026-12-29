---
title: "tiktoken 零基础教程：精简中文提示词，实测少用了多少 token"
description: "在 Mac 上给两版会议整理指令计数，从 38 个 token 减到 22 个，再用一条会议记录检查精简时有没有漏掉要求。"
pubDate: 2026-12-29
category: "AI 工具实践"
tags: ["tiktoken", "提示词", "OpenAI"]
draft: false
affiliate: false
---

每次开完会，你都会把同一段要求贴到 AI 对话框里，请它整理待办。把「麻烦你帮我」这些客套话删掉，再把重复的要求合到一起，能缩短多少？我用两版中文指令测了一次，结果从 **38 个 token 减到 22 个**。

模型处理文字时会把它切成小片段，每个片段叫一个 token。切分规则叫「编码」。这里用 OpenAI 的 tiktoken 工具，固定使用 `o200k_base` 这套编码，分别数两行文字。你会得到一个叫 `counts.txt` 的文件，可以同时对照字符数和 token 数。 [tiktoken 官方项目说明](https://github.com/openai/tiktoken)

## 1. 打开终端，建一个练习文件夹

准备一台能联网的 Mac。第一次运行需要下载软件包和编码数据。练习在本地计数，无需申请 API 密钥。下面用 Python 3.12 执行程序，uv 负责准备 Python 和软件包。

按住 Command 键再按空格，输入「终端」，按回车。这个窗口可以接收文字命令。每次选中下面一个代码框的全部内容，按 `⌘C` 复制，点进终端后按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

如果出现版本号，继续下一步。如果出现 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端执行。完成后按 `⌘Q` 退出终端，重新打开，再检查一次版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/token-practice"
cd "$HOME/Desktop/token-practice"
pwd
```

第一行创建文件夹，第二行进入它，第三行显示当前位置。确认末尾是 `/Desktop/token-practice`。接下来在同一个窗口操作。

## 2. 把两版指令存到一个文件里

下面的第一行指定文件名，最后单独一行的 `END` 表示输入结束。整段复制，包括首尾。重复执行会覆盖同名练习文件。

```sh
cat > prompts.txt <<'END'
麻烦你帮我把下面这段会议记录整理一下，请把每一项待办事项的负责人和截止日期都列出来，缺少的信息请写待确认。
整理会议待办，逐项列出负责人和截止日期，缺失项写“待确认”。
END
```

打开「访达 → 桌面 → token-practice」，选中 `prompts.txt`，按空格预览。第一行是原版，第二行是精简版。这里把给 AI 的指令叫作「提示词」。每一版各占一行，窗口窄时文字自动折行没关系，别手动在句子中间按回车。

## 3. 保存计数程序

回终端，粘贴下面整个框。保留每行开头的空格，它们告诉 Python 哪些操作需要对每一行重复执行。做完后，练习文件夹里应多出 `count_tokens.py`。

```sh
cat > count_tokens.py <<'END'
from pathlib import Path
import tiktoken

encoding = tiktoken.get_encoding("o200k_base")
prompts = Path("prompts.txt").read_text(encoding="utf-8").splitlines()
with open("counts.txt", "w", encoding="utf-8") as output:
    for number, prompt in enumerate(prompts, 1):
        tokens = encoding.encode_ordinary(prompt)
        print(f"第{number}行：{len(prompt)} 个字符，{len(tokens)} 个 token", file=output)
END
```

`splitlines()` 按换行拆开两版指令，行尾的换行符不计入每版。程序先数原文里的字符，再用 `encode_ordinary` 切分文本，数出片段数量。标点和句子里的空格都参与计算。

## 4. 运行一次，对照实测结果

```sh
uv run --python 3.12 --with tiktoken==0.12.0 python count_tokens.py
```

`uv run` 准备运行环境，`--python 3.12` 选择 Python 版本，`--with tiktoken==0.12.0` 指定本次实测用的软件包版本。最后的 `python count_tokens.py` 执行程序。第一次下载时可能要等一会儿。等终端重新出现输入提示，再执行下面这行。

```sh
cat counts.txt
```

我用上面两行原文在本机得到以下结果。回到练习文件夹双击 `counts.txt` 也能看到。

```text
第1行：53 个字符，38 个 token
第2行：30 个字符，22 个 token
```

字符少了 23 个，token 少了 16 个。以第一版为基准，指令部分缩短了约 42%。这里仅统计了两行指令本身。实际对话还会包含会议记录、消息格式和模型回答，不能据此推算整次对话的费用也会下降 42%。

## 5. 检查有没有把重要要求一起删掉

拿下面这段虚构会议记录做一次人工核对。先读精简版指令，再试着填两行待办。

> 小林周五前交新版海报。还要联系印刷厂确认纸张，谁来联系、什么时候完成，下次再定。

| 待办 | 负责人 | 截止日期 |
| --- | --- | --- |
| 交新版海报 | 小林 | 周五前 |
| 联系印刷厂确认纸张 | 待确认 | 待确认 |

这是人工整理的验收样例。本次实测覆盖了计数程序，未调用模型比较两版回答。第二行最值得看。如果精简时删掉「缺失项写待确认」，就少了处理空缺信息的规则。想继续缩短时，可以先圈出「逐项」「负责人」「截止日期」和「待确认」，改完再逐一对照。

## 换自己的指令时，常见问题怎么处理？

双击打开 `prompts.txt`，每行粘贴一个版本，按 `⌘S` 保存，再重复第 4 步。每次运行都会更新 `counts.txt`，需要留底可以先复制旧文件。

- **窗口停在 heredoc 提示**。单独起一行，顶格输入大写 `END` 再按回车。
- **提示找不到文件**。重新执行第 1 步的 `cd` 命令，输入 `ls`，核对是否有 `prompts.txt` 和 `count_tokens.py`。
- **结果多出一行，字符数是 0**。打开原文，删掉两版之间的空白行，保存后重跑。
- **和示例差一两个 token**。先核对中文引号、标点和首尾空格，再确认程序里的编码名称。不同编码可能把同一句话切成不同数量的片段。
