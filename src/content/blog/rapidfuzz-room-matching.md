---
title: "RapidFuzz 零基础教程：会议室名称写错了，怎么从名单里找候选？"
description: "用三个中文名称实测模糊匹配，查看前两名的分数，判断哪些预约需要再问一次。"
pubDate: 2027-01-02
category: "AI 工具实践"
tags: ["RapidFuzz", "文本匹配", "办公自动化"]
draft: false
affiliate: false
---

同事发来「春風会议室」，预约系统里只有「春风会议室」和「春雨会议室」。人一眼就能看出「風」是「风」的繁体字，可电脑给两个候选都打了 80 分。要是程序直接选排在第一位的房间，名单顺序就可能影响预约结果。

今天用 RapidFuzz 做一次**模糊匹配**，也就是允许输入和标准名称有些差异，再按文字相似程度列出候选。练习结束后，你会得到一份 `rooms.txt`，里面每行都保留原始输入、前两名和各自的分数。 [RapidFuzz 官方项目](https://github.com/rapidfuzz/RapidFuzz)

## 1. 在 Mac 上准备练习目录

准备一台能联网的 Mac。首次运行需要下载软件包，无需注册账号。Python 负责运行程序，uv 帮你准备 Python 和 RapidFuzz。

按住 Command 键再按空格，输入「终端」，按回车。这个窗口用来输入命令。每次选中一个代码框里的全部内容，按 `⌘C` 复制，点击终端，按 `⌘V` 粘贴，再按回车。

```sh
uv --version
```

看到版本号就继续。若提示 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端执行。完成后按 `⌘Q` 退出终端，重新打开，再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/room-practice"
cd "$HOME/Desktop/room-practice"
pwd
```

这三行依次创建文件夹、进入文件夹、显示当前位置。确认最后的路径以 `/Desktop/room-practice` 结尾。后面的命令都在这个窗口操作。

## 2. 把标准名单和预约留言放进程序

完整复制下面整个框，包含第一行和最后一行的 `END`。第一行指定文件名，最后一行表示输入结束。重复执行会覆盖同名练习程序。

```sh
cat > match.py <<'END'
from rapidfuzz import process, fuzz

rooms = ["春风会议室", "春雨会议室", "秋月会议室"]
requests = ["春風会议室", "秋月会议室", "海边教室"]
with open("rooms.txt", "w", encoding="utf-8") as output:
    for name in requests:
        matches = process.extract(name, rooms, scorer=fuzz.ratio, limit=2)
        first, second = matches
        print(name, first[0], round(first[1]), second[0], round(second[1]), sep=" | ", file=output)
END
```

打开「访达 → 桌面 → room-practice」，应能看到 `match.py`。这是刚才保存的程序。里面有两份名单。

- `rooms` 是预约系统里的标准名称。程序需要至少两个候选，才能比较前两名。
- `requests` 是同事填的三个名称。第一个用了繁体字，第二个完全匹配，第三个在名单里找不到。

`process.extract` 负责从名单里找候选，`limit=2` 让它每次返回两项。这里选用的 `fuzz.ratio` 按字符计算相似度，分数越高，文字越接近。程序用 `round` 把分数四舍五入为整数，方便阅读。 [RapidFuzz 软件包说明](https://pypi.org/project/RapidFuzz/)

## 3. 运行程序，打开清单

回到终端，输入下面一整行。

```sh
uv run --python 3.12 --with rapidfuzz==4.0.1 python match.py
```

`uv run` 准备运行环境，`--python 3.12` 选择 Python 版本，`--with rapidfuzz==4.0.1` 选择实测使用的工具版本，最后的 `python match.py` 执行程序。等终端重新出现输入提示后，再输入下面这行查看结果。

```sh
cat rooms.txt
```

我在本机跑了上述三组模拟数据，输出如下。也可以在练习文件夹里双击 `rooms.txt` 查看。竖线从左到右隔开了原文、第一名、第一名分数、第二名和第二名分数。

```text
春風会议室 | 春风会议室 | 80 | 春雨会议室 | 80
秋月会议室 | 秋月会议室 | 100 | 春风会议室 | 60
海边教室 | 春风会议室 | 22 | 春雨会议室 | 22
```

## 4. 哪一条可以直接确认？

**第一条要看原字。** 「春風」和两个候选各差一个字。当前程序没有做繁简转换，所以两个候选并列。RapidFuzz 在相似度相同时按候选原来的位置排序。可以先核对繁简写法，再确认房间。

**第二条名称完全一致。** 「秋月会议室」原文和第一名逐字相同，分数为 100。就本次名单而言，可以确认名称。实际订房还要查看时段是否可用。

**第三条应追问。** 「海边教室」和两个候选只有末尾的「室」相同。即使工具列了第一名，也可以直接回复「请问海边教室在哪栋楼？方便发一下预约系统里的全名吗？」

想验证名单顺序有什么影响，可以把第 2 步代码里的标准名单改成下面这一行，其他部分照旧，重新创建程序并重复第 3 步。

```python
rooms = ["春雨会议室", "春风会议室", "秋月会议室"]
```

按同分排序规则，预期第一条会把「春雨会议室」排在前面。这个换序练习是根据规则推算的，前面的三行才是原始顺序的实测输出。

## 常见问题

- **终端停在 heredoc 提示**。新起一行，顶格输入大写 `END`，按回车。
- **提示找不到 match.py**。重新运行第 1 步的 `cd` 命令，输入 `ls`，确认能看到程序文件。
- **替换自己的名单时报 SyntaxError**。检查每个名称两边是不是英文双引号，名称之间是不是英文逗号。修改后重新保存整个程序。
- **需要保存两次结果**。每次运行都会更新 `rooms.txt`。第二次运行前先在访达里把旧结果改名为 `rooms-first.txt`，方便并排比较。
