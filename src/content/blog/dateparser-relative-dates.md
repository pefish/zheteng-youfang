---
title: "dateparser 零基础教程：把中英俄留言里的「几天后」换成具体日期"
description: "在 Mac 上用四行练习数据批量换算相对日期，保留原文，手动核对跨年结果和无法识别的内容。"
pubDate: 2026-12-24
category: "AI 工具实践"
tags: ["dateparser", "自然语言处理", "日期换算"]
draft: false
affiliate: false
---

12 月 24 日收到三条发货回复，分别写着「明天」「in 3 days」和「через 10 дней」。到了月底再看聊天记录，最后一条说的究竟是哪一天？

今天用自然语言处理工具 dateparser 读懂这些时间短语，生成一份左边保留原话、右边写明日期的清单。这里的「相对日期」指的是要先知道说话当天是哪一天，才能算出结果的表达。**计算时用消息发出的日期作为起点**，这样下周再运行也能复现结果。 [dateparser 官方设置说明](https://dateparser.readthedocs.io/en/latest/settings.html#relative-base)

## 1. 在 Mac 上建一个练习文件夹

准备一台能联网的 Mac。首次运行会下载软件包，练习无需注册账号。我们用 Python 3.12 执行程序，用 uv 帮忙准备 Python 和日期处理工具。

按住 Command 键再按空格，输入「终端」，按回车。终端是输入文字命令的窗口。每次选中下面一个代码框里的全部内容，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，再按回车。先查一下 uv 是否已经装好。

```sh
uv --version
```

如果出现版本号，就继续。如果看到 `command not found: uv`，打开官方安装页，找到 macOS 的安装命令，复制到终端执行。结束后按 `⌘Q` 退出终端，重新打开，再检查版本。 [uv 官方安装指南](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/date-practice"
cd "$HOME/Desktop/date-practice"
pwd
```

这三行依次在桌面建文件夹、进入文件夹、显示当前位置。最后显示的路径应该以 `/Desktop/date-practice` 结尾。保留这个窗口，下面都在这里操作。

## 2. 把日期短语一行一条存下来

先从留言里挑出表示时间的几个字。例如对方写「We will ship in 3 days」，这里只放 `in 3 days`。这次假设所有留言都在同一天、同一个时区发出，按自然日计算。第四行特意留了一条没有日期的回复。

```sh
cat > dates.txt <<'END'
明天
in 3 days
через 10 дней
待确认
END
```

复制时包含第一行和最后的 `END`。第一行指定保存的文件，最后一行告诉终端输入结束。打开「访达 → 桌面 → date-practice」，单击 `dates.txt` 后按空格预览。应看到四行文字，第三行是俄语，意思是「十天后」。重复运行这段会覆盖练习文件。

## 3. 把起算日写进程序

回终端，完整粘贴下面这段，保留行首空格。完成后，练习文件夹里会多出一个叫 `convert.py` 的程序文件。

```sh
cat > convert.py <<'END'
from datetime import datetime
from pathlib import Path
import dateparser

base = datetime(2026, 12, 24, 9, 0)
lines = Path("dates.txt").read_text(encoding="utf-8").splitlines()
with open("calendar.txt", "w", encoding="utf-8") as output:
    for text in lines:
        result = dateparser.parse(text, settings={"RELATIVE_BASE": base})
        day = result.date().isoformat() if result else "需人工确认"
        print(text, day, sep=" → ", file=output)
END
```

`datetime(2026, 12, 24, 9, 0)` 依次写年、月、日、小时和分钟，也就是 2026 年 12 月 24 日上午 9 点。程序通过 `RELATIVE_BASE` 把这个起点交给 dateparser。得到结果后只保留年月日。如果工具没有识别出日期，程序就写「需人工确认」。 [官方日期解析示例](https://dateparser.readthedocs.io/en/latest/)

## 4. 运行一次，找出跨年的那条回复

```sh
uv run --python 3.12 --with dateparser==1.2.2 python convert.py
```

`uv run` 准备运行环境，`--python 3.12` 指定 Python 版本，`--with dateparser==1.2.2` 选用本次实测的工具版本。最后的 `python convert.py` 执行程序。等终端再次能输入命令时，运行下面这行查看文件内容。

```sh
cat calendar.txt
```

我用上面四条模拟输入在本机跑了一遍，得到以下结果。

```text
明天 → 2026-12-25
in 3 days → 2026-12-27
через 10 дней → 2027-01-03
待确认 → 需人工确认
```

回到桌面的练习文件夹，双击 `calendar.txt`。你可以翻开手机日历，从 12 月 25 日算第 1 天，数到 12 月 31 日正好是第 7 天。再向后数 3 天，就是次年 1 月 3 日。第四条没有给出日期，需要再问发消息的人。

## 5. 换成自己的留言

先复制一份 `calendar.txt` 留底。双击 `dates.txt`，换成同一天收到的时间短语，按 `⌘S` 保存。把第 3 步整段复制到纯文本编辑器里，把起点改成实际发消息的时间，再将改好的整段粘贴到终端执行。最后重复第 4 步，新结果会覆盖旧清单。

如果消息分两天收到，分两批处理，每批使用各自的起算日。遇到「三个工作日后」，先核对对方的工作日和假期安排。上面的程序只演示自然日换算。

## 卡住时怎么检查？

- **终端停在 heredoc 提示**。新起一行，顶格输入大写 `END` 后按回车。
- **提示找不到 convert.py 或 dates.txt**。重新执行第 1 步的 `cd` 命令，输入 `ls` 查看文件名。缺少哪份文件，就重新执行对应的创建步骤。
- **所有日期都差一天**。对照原消息的发送时间和时区，检查程序里的起算日。改完后重新运行，别只打开上次的结果。
- **整句都显示需人工确认**。把日期短语单独放一行再试。遇到「尽快」这类没有明确天数的说法，保留待确认标记。
