---
title: "Hugging Face Transformers 零基础实践：给三条中文反馈自动分类"
description: "从安装 Python 开始，在 Mac 上把中文反馈分成物流、商品和退款三类，附完整代码和逐条验收方法。"
pubDate: 2026-12-04
category: "AI 工具实践"
tags: ["Hugging Face", "Transformers", "文本分类", "Python"]
draft: false
affiliate: false
---

“包裹还没到”“杯盖裂了”“退款什么时候到账”是三条不同的反馈。如果每天都要看类似留言，可以先让模型建议一个类别，再由你核对。今天只做一件事：把三条示例留言交给程序，在屏幕上看到每条对应的类别。

本文以 Mac 和 Python 3.11 为例，需要能联网下载软件和模型，下载内容包含较大的模型文件。这个练习用公开模型在本机运行，无需填写 API 密钥。留言是虚构的，分类表是人工设定的验收预期。示例代码已做语法检查，模型推理尚未实测。 [模型作者的使用说明](https://huggingface.co/MoritzLaurer/mDeBERTa-v3-base-mnli-xnli#how-to-use-the-model)

## 1. 从打开终端开始

按 `⌘ 空格`，输入「终端」，按回车。终端就是一个可以输入命令的窗口。复制下面这一行到窗口里，再按回车。

```bash
python3.11 --version
```

如果看到 `Python 3.11.x`，就可以继续。如果看到 `command not found`，打开 Python 官网的 macOS 下载页，找到提供 macOS 安装包的 Python 3.11 发行版，下载并打开 `.pkg`，按提示安装。安装完重新打开终端，执行同一条检查命令。 [Python 官方 macOS 下载页](https://www.python.org/downloads/macos/)

## 2. 创建练习目录并安装依赖

把下面的命令逐行复制到终端，每行输完按回车。前两行创建并进入练习文件夹。接着创建一个只供这次练习使用的 Python 环境，然后启用它。最后安装三个组件：Transformers 负责调用模型，PyTorch 负责计算，SentencePiece 用于处理模型所需的文字输入。

```bash
mkdir -p ~/feedback-demo
cd ~/feedback-demo
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install torch transformers sentencepiece
```

启用后，终端提示符通常会多出 `(.venv)`。安装过程可能显示多行下载进度。等提示符重新出现，确认末尾没有安装错误，再继续。

## 3. 保存程序，运行第一次分类

在同一个终端输入 `nano classify_feedback.py` 并按回车。进入文字编辑器后，复制下面代码框里的内容，按 `⌘V` 粘贴。然后按 `Control+O`，按回车确认文件名，再按 `Control+X` 返回终端。

```python
from transformers import pipeline

model_name = "MoritzLaurer/mDeBERTa-v3-base-mnli-xnli"
classify = pipeline("zero-shot-classification", model=model_name, device=-1)

labels = ["物流配送", "商品质量", "退款进度"]
comments = [
    "快递五天没更新，包裹还没送到。",
    "收到的杯子盖子有裂纹。",
    "退货已经签收，请问钱什么时候退回？",
]

for comment in comments:
    result = classify(
        comment,
        candidate_labels=labels,
        hypothesis_template="这条反馈涉及{}。",
        multi_label=False,
    )
    print(f'{comment} → {result["labels"][0]}')
```

在终端输入 `python classify_feedback.py` 并回车。第一次运行时程序会下载模型，先等下载完成，再找以原留言开头的三行输出。这里的“零样本分类”指的是你可以直接给出想用的类别，模型会在这些类别里比较，无需拿自己的留言重新训练。

## 4. 核对结果，再换成自己的留言

逐条找箭头右边的分类，然后和下面的人工预期对照。

| 示例留言谈的是什么 | 人工预期 |
| --- | --- |
| 包裹没送到 | 物流配送 |
| 杯盖有裂纹 | 商品质量 |
| 想知道钱何时退回 | 退款进度 |

三条都符合预期后，再用 `nano classify_feedback.py` 打开文件，把 `comments` 中的一条留言换成自己的测试句。保留句子两边的英文双引号和行末英文逗号，保存后重新运行。一次只换一条，便于知道是哪种表述让模型分错。

如果原文同时投诉配送和质量，这段代码仍然只显示一个建议类别。给自己留一个「待人工检查」栏，遇到跨类留言或完全不相关的内容就放进去。示例分类只供分拣，涉及退款等处理时再回到订单和留言原文核对。

## 卡住时怎么处理

- **找不到脚本。** 运行 `cd ~/feedback-demo`，再用 `ls` 查看当前文件夹。没有 `classify_feedback.py` 就回到第三步重新保存。
- **提示 `No module named transformers`。** 在练习文件夹重新执行 `source .venv/bin/activate`，再执行第二步的安装命令。每次新开终端都需重新启用这个环境。
- **下载没完成。** 核对能否打开上面链接中的模型页面，网络恢复后重新运行脚本。
- **分类经常混淆。** 先把类别改得更具体，再用几条已经人工标好的留言比较。两个类别原本就很难区分时，先确定人工判断标准。
