---
title: "VADER 零基础教程：给英文评价打分，找出被误判成好评的投诉"
description: "在 Mac 上用四条英文留言实测 VADER，检查否定词和反话对情感分析的影响，保存带原文的评分清单。"
pubDate: 2026-12-22
category: "AI 工具实践"
tags: ["VADER", "情感分析", "英文评价"]
draft: false
affiliate: false
---

客户说「Great, another broken cup!」，大意是「可真行，又一个碎杯子！」你会把它当成好评吗？我把它交给 VADER，得到的结果是**正向，0.3164**。今天就用这句反话和另外三条留言，看看哪些分数值得相信，哪些需要回头读原文。

VADER 是一个用词典和规则判断文字情绪的工具。它会考虑否定词、标点等线索。这种给文字标上正向、负向或中性的做法叫**情感分析**。练习结束后，桌面上会有一份 `scores.txt`，每一行都保留标签、分数和英文原话。 [VADER 官方项目说明](https://github.com/cjhutto/vaderSentiment)

## 1. 在 Mac 上准备一个练习文件夹

准备一台能联网的 Mac，首次安装需要下载软件包。练习无需注册账号。我们用 Python 3.12 运行一段小程序，用 uv 帮忙准备 Python 和 VADER。

按住 Command 键再按空格，输入「终端」，按回车。终端是输入文字命令的窗口。下面每个命令框都整段选中，按 `⌘C` 复制，点进终端按 `⌘V` 粘贴，按回车执行。先检查电脑有没有 uv。

```sh
uv --version
```

出现版本号就继续。如果显示 `command not found: uv`，在官方安装页找到 macOS 的独立安装命令，复制到终端执行。安装完成后按 `⌘Q` 退出终端，重新打开，再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/vader-practice"
cd "$HOME/Desktop/vader-practice"
pwd
```

三行依次是创建文件夹、进入文件夹和查看当前位置。确认最后显示的路径以 `/Desktop/vader-practice` 结尾。后面的命令都在同一个终端窗口执行。

## 2. 保存四条英文留言

下面第一行指定文件名，单独占一行的 `END` 表示写入结束。复制时包含首尾两行。再次运行会覆盖同名练习文件。

```sh
cat > comments.txt <<'END'
The service was good.
The service was not good.
The parcel arrived on Monday.
Great, another broken cup!
END
```

在「访达 → 桌面 → vader-practice」里选中 `comments.txt`，按空格预览。你应该看到四行。前两行只差一个 `not`，第三行只说包裹星期一送达，第四行是开头那句反话。先猜猜各行应该得到什么标签。

## 3. 创建评分程序

回到终端，粘贴下面整个框，保留行首空格。做完后，文件夹会多出 `score.py`，这是交给 Python 执行的程序。

```sh
cat > score.py <<'END'
from pathlib import Path
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer

analyzer = SentimentIntensityAnalyzer()
lines = Path("comments.txt").read_text(encoding="utf-8").splitlines()
with open("scores.txt", "w", encoding="utf-8") as output:
    for line in lines:
        if not line.strip():
            continue
        score = analyzer.polarity_scores(line)["compound"]
        if score >= 0.05:
            label = "正向"
        elif score <= -0.05:
            label = "负向"
        else:
            label = "中性"
        print(label, score, line, sep=" | ", file=output)
END
```

程序逐行读取英文，跳过空行。每次取出名为 `compound` 的综合分数，范围从 −1 到 1。按项目给出的常用分界，达到 0.05 归为正向，低至 −0.05 或更低归为负向，两者之间归为中性。0.3164 表示这条规则算出的情绪倾向，不能把它解读成「有 31.64% 的概率是好评」。 [官方评分说明](https://github.com/cjhutto/vaderSentiment#about-the-scoring)

## 4. 执行程序，核对实测输出

```sh
uv run --python 3.12 --with vaderSentiment==3.3.2 python score.py
```

`uv run` 启动运行环境，`--python 3.12` 选择 Python 版本，`--with vaderSentiment==3.3.2` 指定工具及版本，最后的 `python score.py` 执行程序。首次运行会下载依赖。程序把结果写到文件里，等窗口可以再次输入命令后，运行下面这行显示文件内容。

```sh
cat scores.txt
```

我在本机使用上面四条模拟留言，实际输出如下。

```text
正向 | 0.4404 | The service was good.
负向 | -0.3412 | The service was not good.
中性 | 0.0 | The parcel arrived on Monday.
正向 | 0.3164 | Great, another broken cup!
```

前两行从 0.4404 变成 −0.3412，说明在这组句子里，加入否定词改变了评分方向。第三行是中性。第四行虽然得了正分，客户却明确说杯子碎了，`another` 还暗示之前也遇到过类似情况。

**如果只筛负分，第四条投诉就会漏掉。** 试着双击打开 `scores.txt`，按 `⌘F` 搜索 `broken`，读完整句后把这一行记到需要跟进的清单里。换成真实评价时，可以再搜索 `missing`（缺件或丢失）和 `refund`（退款），逐条确认客户实际在说什么。

## 5. 换成自己的留言

双击 `comments.txt`，把练习内容换成英文评价，每条占一行。保留原本的大小写和标点，按 `⌘S` 保存。只需重新执行第 4 步的两条命令。程序每次都会重写 `scores.txt`，想保留上次的结果，可以先在访达里把旧文件改名。

- **窗口停在 heredoc 提示**。在新行顶格输入 `END`，按回车。检查前后有没有多余空格。
- **提示找不到文件**。重新运行第 1 步的 `cd` 命令，输入 `ls`，确认能看到 `comments.txt` 和 `score.py`。
- **提示 IndentationError**。程序缩进有误。重新复制第 3 步整个框，创建程序后再执行第 4 步。
- **一条评价被打了两个分数**。检查原文中间是否按过回车。把属于同一条的句子合到一行，保存后重跑。
