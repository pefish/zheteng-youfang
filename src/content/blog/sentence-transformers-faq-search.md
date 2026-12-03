---
title: "Sentence Transformers 使用实践：给中文 FAQ 加上语义搜索"
description: "用多语言向量模型按意思检索 FAQ 原文，附 Python 示例、排序验收和找不到答案时的处理方法。"
pubDate: 2026-12-03
updatedDate: 2026-12-03
category: "AI 工具实践"
tags: ["Sentence Transformers", "语义搜索", "Python", "FAQ"]
draft: false
affiliate: false
---

FAQ 写的是“更换收货地址”，用户搜的却是“寄错地方了，能改吗”。关键词对不上时，可以用 Sentence Transformers 把问题和 FAQ 条目编码成向量，再按余弦相似度排序，把最接近的条目交给读者核对。这个流程返回已有条目，适合想让用户快速找到原文的小型知识库。 [官方语义搜索指南](https://www.sbert.net/examples/sentence_transformer/applications/semantic-search/README.html)

## 做完会得到什么？

FAQ 就是常见问题与答案。我们会在 Mac 的终端里运行一个小程序，让它从四条示例问答中找出最接近的两条。终端是输入命令并查看结果的窗口。你可以先直接复制示例，跑通后再换成自己的问答。首次安装和下载模型需要联网。

## 1. 打开终端，准备 Python

按 `⌘空格`，搜索「终端」并回车。复制下面这行到终端，按回车执行。之后的命令也按这个方式输入。

```bash
python3.11 --version
```

看到 `Python 3.11.x` 就可以继续。如果提示找不到命令，从 [Python 官方 macOS 下载页](https://www.python.org/downloads/macos/)选择 Python 3.11 系列中提供 macOS 安装包的版本，打开下载的 `.pkg` 按提示安装，然后重新打开终端再检查。

## 2. 创建练习文件夹，安装工具

逐行执行下面的命令。第一行在你的个人文件夹里创建练习目录，第二行进入目录。第三、四行创建并启用一个专供这次练习使用的 Python 环境。最后一行安装 Sentence Transformers，也就是本教程用来比较句子意思的工具。

```bash
mkdir -p ~/faq-search-demo
cd ~/faq-search-demo
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install sentence-transformers
```

启用环境后，终端提示符通常会出现 `(.venv)`。安装时可能滚动显示多行下载信息。等提示符重新出现，且末尾没有安装失败信息，再继续。首次运行脚本还会从模型库下载模型。 [示例模型说明](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2)

## 3. 创建文件并运行

在同一个终端输入 `nano search_faq.py` 并回车。屏幕会进入一个文字编辑器。只复制下面代码框内的内容并按 `⌘V` 粘贴。按 `Control+O`，按回车确认文件名，再按 `Control+X` 返回终端。

```python
from sentence_transformers import SentenceTransformer, util

faq = [
    ("更换收货地址", "订单发货前可以联系客服变更配送地址。"),
    ("查看配送进度", "从订单详情查看运单号和最新物流记录。"),
    ("补开发票", "请在订单详情提交开票资料。"),
    ("退款到账时间", "退款进度以原支付渠道的记录为准。"),
]

model = SentenceTransformer(
    "sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2"
)
entries = [f"{title}。{answer}" for title, answer in faq]
entry_vectors = model.encode(entries, convert_to_tensor=True)

questions = [
    "东西还没寄出，我填错寄送地点了怎么办？",
    "买完以后怎么拿报销凭证？",
    "你们周日几点营业？",
]
question_vectors = model.encode(questions, convert_to_tensor=True)
results = util.semantic_search(question_vectors, entry_vectors, top_k=2)

for question, hits in zip(questions, results):
    print(f"\n问题：{question}")
    for hit in hits:
        title, answer = faq[hit["corpus_id"]]
        print(f'{hit["score"]:.3f}  {title}  {answer}')
```

在终端执行 `python search_faq.py`。首次运行请等模型下载完成。程序会打印三个以「问题」开头的段落，每段有两条候选。每行依次是相似度分数、FAQ 标题和原答案。

例如，第一段里可以检查有没有「更换收货地址」，并读一下后面的答案是否写着「发货前」。这就是本次练习要找的原文。

你可以把「向量」理解为模型给每句话生成的一串数字。程序把两串数字拿来比较，判断两句话表达的意思有多接近。分数用于比较文本相似度。即使库里没有答案，程序也会返回最接近的两条，所以实际界面可以先把它们标为候选结果。

## 4. 用三条问题验收

| 测试问题 | 检查什么 |
| --- | --- |
| 填错寄送地点 | 「更换收货地址」是否排在前两条，回答是否保留「发货前」这个条件 |
| 怎么拿报销凭证 | 「补开发票」是否排在前两条 |
| 周日几点营业 | 库中没有营业时间，确认没有把相似结果直接当作答复 |

这张表是验收预期。代码依据文档编写，未下载模型运行，实际排序和分数请以本机结果为准。

## 换成自己的问答

再用 `nano search_faq.py` 打开文件。把 `faq` 里的某一行改成自己的标题和答案，保留成对引号、括号及行末的英文逗号。把 `questions` 里的一行改成你想搜索的问题。保存后再次运行 `python search_faq.py`，看看目标条目是否进入前两条。

## 常见问题

- **提示找不到脚本。** 先执行 `cd ~/faq-search-demo`，再输入 `ls` 查看目录。如果没有 `search_faq.py`，回到第三步创建并保存。
- **提示找不到 sentence_transformers。** 在练习目录重新执行 `source .venv/bin/activate`，然后重复安装命令。重新打开终端后需要再次启用环境。
- **模型下载失败。** 检查能否打开上面的模型页面，网络恢复后重新执行 `python search_faq.py`。

- **无关问题也排出了结果。** 加入一批明确无答案的问题，与有答案的样本一起观察分数和错排情况，再决定哪些结果可以自动展示为答案。样本少时，先展示候选原文并允许用户换个问法。
- **两个相似条目容易混淆。** 补上区分条件，例如「发货前」与「已签收」，再用只差一个条件的成对问题复查。
- **FAQ 改一条就要重跑全部。** 本例每次启动会重新编码全部条目。反复使用时可缓存条目向量，FAQ 或所用模型变化后更新对应索引。
