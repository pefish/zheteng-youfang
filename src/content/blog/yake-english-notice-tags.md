---
title: "YAKE 零基础教程：从英文活动通知里挑出三个归档标签"
description: "在 Mac 上用四句英文实测 YAKE，读懂关键词分数，去掉重复的单词，给活动资料选出三个标签。"
pubDate: 2026-12-25
category: "AI 工具实践"
tags: ["YAKE", "关键词提取", "资料整理"]
draft: false
affiliate: false
---

社区群发来一份英文活动通知。你想把它收进资料库，几个月后搜「社区花园」或「种子交换」就能找到。只看软件给出的前三个词，会漏掉活动名称。这个练习用四句英文，先让 YAKE 列出六个候选词，再从中挑出三个适合归档的标签。

YAKE 是一个从单篇文章提取关键词的自然语言处理工具。它根据词在文中的位置、出现频率和上下文等线索打分。**同一次提取里，分数越小，工具越看好这个词。** 练习结束时，你会有一份带分数的清单和一行可以贴进笔记的标签。 [YAKE 官方项目说明](https://github.com/INESCTEC/yake)

## 1. 准备一台 Mac，建好练习文件夹

第一次运行需要联网下载软件包，无需注册账号。下面用 Python 3.12 运行程序，用 uv 准备 Python 和 YAKE。

按住 Command 键再按空格，输入「终端」，按回车。这个窗口能接收文字命令。每次选中下面一个代码框的全部内容，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。先检查电脑有没有 uv。

```sh
uv --version
```

如果看到版本号，就继续。如果出现 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端执行。安装完成后按 `⌘Q` 退出终端，重新打开，再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/yake-practice"
cd "$HOME/Desktop/yake-practice"
pwd
```

第一行创建文件夹，第二行进入它，第三行显示当前位置。路径结尾应为 `/Desktop/yake-practice`。接下来用同一个终端窗口操作。

## 2. 保存一份模拟活动通知

这四句话说的是社区花园在周六上午十点举办种子交换活动。参与者要带上贴好标签的种子包，志愿者帮忙分类和摆桌子。把首尾两行也一起复制到终端，第一行指定文件名，最后的 `END` 表示输入结束。

```sh
cat > notice.txt <<'END'
The community garden needs volunteers for a seed swap.
Bring labeled seed packets to the community garden on Saturday.
Volunteers will sort seed packets and set up tables.
The seed swap starts at ten in the morning.
END
```

打开「访达 → 桌面 → yake-practice」，选中 `notice.txt`，按空格预览。应该看到四行英文。重复执行上面整段命令会覆盖这份练习通知。

## 3. 保存提取程序，运行一次

回到终端，完整粘贴下面这段，保留行首空格。文件夹里会多出一份 `tags.py`，它是交给 Python 执行的程序。

```sh
cat > tags.py <<'END'
from pathlib import Path
import yake

notice = Path("notice.txt").read_text(encoding="utf-8")
extractor = yake.KeywordExtractor(lan="en", n=2, top=6)
with open("tags.txt", "w", encoding="utf-8") as output:
    for phrase, score in extractor.extract_keywords(notice):
        print(f"{phrase} | {score:.4f}", file=output)
END
```

`lan="en"` 表示按英语处理，`n=2` 允许提取单词和两个词组成的短语，`top=6` 表示最多保留六个候选项。程序会把分数保留四位小数，连同词语一起写进 `tags.txt`。

```sh
uv run --python 3.12 --with yake==0.6.0 python tags.py
```

`uv run` 准备运行环境，`--python 3.12` 选择 Python 版本，`--with yake==0.6.0` 指定本次实测的 YAKE 版本，最后的 `python tags.py` 才是执行程序。等终端重新出现输入提示，运行下面这行显示清单。

```sh
cat tags.txt
```

## 4. 对照实测清单，看看为什么要读到第四行

我在本机用上面这份通知得到以下结果。也可以在练习文件夹里双击 `tags.txt` 查看。

```text
community garden | 0.0506
seed | 0.1212
community | 0.1361
seed swap | 0.1516
seed packets | 0.1516
garden | 0.1687
```

前三项是「社区花园」「种子」「社区」。单独的「社区」已经包含在「社区花园」里，活动名称「种子交换」却排第四。整理时可以用三个问题筛选。

| 以后可能怎么找这份通知？ | 选哪个标签 | 原因 |
| --- | --- | --- |
| 在哪儿办？ | community garden | 保留完整地点类型 |
| 办什么活动？ | seed swap | 可以和一般的种植活动区分开 |
| 要带什么？ | seed packets | 搜索要准备的物品时也能找到 |

把下面这一行复制到笔记的末尾。如果你用 Mac 自带的「备忘录」，按 `⌘空格` 搜索「备忘录」，打开后按 `⌘N` 新建一条笔记，先粘贴四句英文，再换行粘贴下面这行。试着在备忘录的搜索框输入「种子交换」，确认能找回这条记录。

```text
社区花园 community garden｜种子交换 seed swap｜种子包 seed packets
```

中文由人工补充。原始输出没有列出周六和上午十点，归档时把英文通知一起留下，免得标签能找到，活动时间却丢了。

## 换成自己的通知与排错

双击打开 `notice.txt`，换成一篇英文通知，按 `⌘S` 保存。重新运行第 3 步最后两条命令即可。下次运行会更新 `tags.txt`，需要保留旧清单时先给它改名。

- **终端停在 heredoc 提示**。新起一行，顶格输入大写 `END` 再按回车。
- **提示找不到文件**。重新执行第 1 步的 `cd` 命令，输入 `ls`，确认目录里有 `notice.txt` 和 `tags.py`。
- **结果只有几个词**。先打开原文，检查是否只复制了标题。六是数量上限，短文本可能提取不到六个合适的词。
- **想保留三个词组成的活动名**。把创建程序那段里的 `n=2` 改成 `n=3`，重新创建并运行程序。新设置允许更长的短语，仍需对照原文检查活动名是否完整。
