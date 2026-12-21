---
title: "scikit-learn 零基础教程：找出商品清单里疑似重复的标题"
description: "在 Mac 上用四行商品标题跑一次相似度检查，找出重复标题，再对照容量区别，避免误删不同规格。"
pubDate: 2026-12-21
category: "AI 工具实践"
tags: ["scikit-learn", "文本相似度", "商品管理"]
draft: false
affiliate: false
---

一张商品清单里，有两行蓝色保温杯的标题完全一样，第三行只差一个数字。你想找到重复录入的商品，又怕误删不同容量的款式。这个练习用四行模拟标题做一次检查，生成一份叫 `pairs.txt` 的复核清单。打开它就能看到应该把哪两行放在一起对照。

用到的工具叫 scikit-learn，是一套机器学习工具。我们让它把每条标题切成连续的两三个字符，例如「保温」「温杯」「保温杯」，再给这些片段分配权重。两条标题共享的高权重片段越多，相似度通常越高。这个分数衡量文字重合程度，商品身份还要靠货号和规格确认。 [官方文本处理说明](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) · [官方余弦相似度说明](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html)

## 1. 打开终端，给练习建一个文件夹

准备一台能联网的 Mac。第一次运行需要下载软件包，无需注册账号。下文用 Python 3.12 执行程序，用 uv 自动准备 Python 和工具包。

按住 Command 键再按空格，输入「终端」，按回车。这个窗口能接收文字命令。下面每个代码框都可以整段选中，按 `⌘C` 复制，再点进终端按 `⌘V` 粘贴，最后按回车。

```sh
uv --version
```

如果出现版本号，就可以继续。如果提示 `command not found: uv`，打开官方安装页，找到 macOS 的独立安装命令，复制到终端执行。安装结束后按 `⌘Q` 退出终端，重新打开，再查一次版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/title-practice"
cd "$HOME/Desktop/title-practice"
pwd
```

这三行依次创建文件夹、进入文件夹、显示当前位置。确认最后一行以 `/Desktop/title-practice` 结尾，接下来用同一个窗口操作。

## 2. 准备四条标题

下面第一行让电脑把后面的文字写进 `titles.txt`，最后单独一行的 `END` 表示输入结束。复制时把首尾也带上。每次运行这段都会覆盖同名练习文件。

```sh
cat > titles.txt <<'END'
不锈钢保温杯蓝色500毫升
不锈钢保温杯蓝色500毫升
不锈钢保温杯蓝色600毫升
折叠晴雨伞黑色
END
```

打开「访达 → 桌面 → title-practice」，单击 `titles.txt`，按空格预览。你应该看到四行。第一、二行都是 500 毫升，第三行是 600 毫升。最后一行特意放了把伞，方便观察差别很大的标题会不会混入结果。

## 3. 保存检查程序

回到终端，粘贴下面的代码框，保留行首空格。执行后目录里会多出 `check.py`。这里的 `.py` 表示文件里是一段 Python 程序。

```sh
cat > check.py <<'END'
from itertools import combinations
from pathlib import Path
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

titles = Path("titles.txt").read_text(encoding="utf-8").splitlines()
model = TfidfVectorizer(analyzer="char", ngram_range=(2, 3))
vectors = model.fit_transform(titles)
scores = cosine_similarity(vectors)
with open("pairs.txt", "w", encoding="utf-8") as output:
    for i, j in combinations(range(len(titles)), 2):
        if scores[i, j] >= 0.5:
            print(f"第{i+1}行和第{j+1}行 {scores[i, j]:.3f}", file=output)
END
```

程序会把四行标题两两比较，一共六对。最后几行里的 `0.5` 是本次练习的筛选线，达到这条线就把行号和分数写入文件。这个值可以调整。程序只读取原始标题，结果单独保存。

## 4. 跑一次，核对三组结果

```sh
uv run --python 3.12 --with scikit-learn python check.py
```

`uv run` 准备运行环境，`--python 3.12` 指定 Python 版本，`--with scikit-learn` 加载工具包，最后的 `python check.py` 运行刚保存的程序。首次可能需要等下载完成。重新看到命令提示符后，用下面这条命令显示文件内容。

```sh
cat pairs.txt
```

我在本机用上面四条模拟标题实测，得到以下结果。

```text
第1行和第2行 1.000
第1行和第3行 0.646
第2行和第3行 0.646
```

现在回到练习文件夹，双击打开 `pairs.txt`，把它和 `titles.txt` 并排看。第一对标题完全相同，如果是真实商品，还得检查两个货号是否相同。后两对都涉及第 3 行，容量相差 100 毫升，应该保留这项区别。雨伞没有出现在候选清单里。

再做一次小实验。把第 3 步代码中的 `0.5` 改成 `0.8`，重新保存程序并运行第 4 步。按上面的分数推算，文件里应该只剩第 1 行和第 2 行。换一批标题后，工具会根据这批文字重新计算权重，所以分数可能变化。

## 5. 换成自己的商品清单

双击打开 `titles.txt`，把原来的四行换成自己的标题，每行一条，去掉表头和空行，按 `⌘S` 保存。第一轮用十几条试一下。重复第 4 步，按文本文件的行号回查。原表如果有表头或跳过了部分商品，行号会和文本文件不同。每次运行都会重写结果，需要对比时先给旧结果改名。

- **终端停在 heredoc 提示**。在新的一行顶格输入 `END`，回车结束输入。
- **提示找不到 check.py 或 titles.txt**。重新执行第 1 步的 `cd` 命令，输入 `ls`，查看文件夹里缺了哪份文件，再补做对应步骤。
- **结果文件是空的**。检查是否至少有两条标题。把练习中前两条相同的标题复制进去再跑一次，如果出现 1.000，说明程序能找到这组重复标题。
- **提示 empty vocabulary**。检查输入里是否只有空行或单个字。当前程序需要至少两个连续字符才能提取片段。
