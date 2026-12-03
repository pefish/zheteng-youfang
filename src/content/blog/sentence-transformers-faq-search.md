---
title: "Sentence Transformers 使用实践：给中文 FAQ 加上语义搜索"
description: "用多语言向量模型按意思检索 FAQ 原文，附 Python 示例、排序验收和找不到答案时的处理方法。"
pubDate: 2026-12-03
category: "AI 工具实践"
tags: ["Sentence Transformers", "语义搜索", "Python", "FAQ"]
draft: false
affiliate: false
---

FAQ 写的是“更换收货地址”，用户搜的却是“寄错地方了，能改吗”。关键词对不上时，可以用 Sentence Transformers 把问题和 FAQ 条目编码成向量，再按余弦相似度排序，把最接近的条目交给读者核对。这个流程返回已有条目，适合想让用户快速找到原文的小型知识库。 [官方语义搜索指南](https://www.sbert.net/examples/sentence_transformer/applications/semantic-search/README.html)

## 1. 准备环境和样例

用 Python 3.11 创建虚拟环境。下面的命令适用于 macOS 和 Linux，首次加载模型时需要联网下载模型文件。

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install sentence-transformers
```

本例使用多语言 MiniLM 模型。FAQ 采用虚构条目，每条保留一个标题和一段简短的回答。整理真实资料时，可以把同一条政策的适用条件和例外留在一起，方便读者检索后直接核对。 [模型卡和加载示例](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2)

## 2. 搜索意思接近的条目

把下面的代码存成 `search_faq.py`，运行 `python search_faq.py`。程序先编码全部 FAQ，再对每个问题找相似度最高的两条。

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

分数用于比较文本相似度。即使库里没有答案，程序也会返回最接近的两条，所以实际界面可以先把它们标为候选结果。

## 3. 用三条问题验收

| 测试问题 | 检查什么 |
| --- | --- |
| 填错寄送地点 | 「更换收货地址」是否排在前两条，回答是否保留「发货前」这个条件 |
| 怎么拿报销凭证 | 「补开发票」是否排在前两条 |
| 周日几点营业 | 库中没有营业时间，确认没有把相似结果直接当作答复 |

这张表是验收预期。代码依据文档编写，未下载模型运行，实际排序和分数请以本机结果为准。

## 常见问题

- **无关问题也排出了结果。** 加入一批明确无答案的问题，与有答案的样本一起观察分数和错排情况，再决定哪些结果可以自动展示为答案。样本少时，先展示候选原文并允许用户换个问法。
- **两个相似条目容易混淆。** 补上区分条件，例如「发货前」与「已签收」，再用只差一个条件的成对问题复查。
- **FAQ 改一条就要重跑全部。** 本例每次启动会重新编码全部条目。反复使用时可缓存条目向量，FAQ 或所用模型变化后更新对应索引。
