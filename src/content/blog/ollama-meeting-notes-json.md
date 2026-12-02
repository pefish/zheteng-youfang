---
title: "Ollama 使用实践：把中文会议记录整理成 JSON 待办清单"
description: "通过 Ollama 的本地接口和 JSON Schema 提取会议待办，保留原文依据，缺失的负责人和截止日期留空。"
pubDate: 2026-12-02
category: "AI 工具实践"
tags: ["Ollama", "本地AI", "JSON", "会议记录"]
draft: false
affiliate: false
---

会议记录里常混着决定、建议和闲聊。只让模型“总结一下”，得到的段落还得手动拆成待办。用 Ollama 的结构化输出，可以直接要求模型返回任务、负责人、截止日期和原文依据，再逐项审核。本文使用虚构会议记录示范，命令按官方文档编写，未运行模型实测。 [Ollama 结构化输出说明](https://ollama.com/blog/structured-outputs)

## 1. 准备本地模型和一段记录

从官网下载并打开 Ollama。如果安装方式只提供命令行，可在另一个终端运行 `ollama serve` 启动服务。下载示例使用的多语言模型。 [Ollama 下载](https://ollama.com/download) · [Qwen2.5 模型库](https://ollama.com/library/qwen2.5)

```bash
ollama pull qwen2.5:3b
ollama list
```

这里的输入特意包含两项已确定的任务和一项未确认的建议。

> 林雨负责在周五前发新版报价单。页面截图也要更新，负责人待定。有人建议下周开培训会，暂未决定。

## 2. 指定字段并调用本地接口

`format` 接收 JSON Schema，也就是对返回字段和类型的约定。下面用 `null` 表示原文未说明的负责人或截止日期。命令还需要 `curl` 和 `jq`，后者负责读取接口响应中的正文并解析成 JSON。 [官方请求格式](https://ollama.com/blog/structured-outputs#curl)

```bash
curl -fsS http://127.0.0.1:11434/api/chat \
  -H 'Content-Type: application/json' --data-binary @- <<'JSON' | jq -e '.message.content | fromjson'
{
  "model": "qwen2.5:3b",
  "stream": false,
  "options": {"temperature": 0},
  "messages": [
    {
      "role": "system",
      "content": "只提取已经决定执行的任务。保留原文的期限表述，缺少负责人或截止日期则填 null。evidence 必须是原文片段。"
    },
    {
      "role": "user",
      "content": "林雨负责在周五前发新版报价单。页面截图也要更新，负责人待定。有人建议下周开培训会，暂未决定。"
    }
  ],
  "format": {
    "type": "object",
    "properties": {
      "tasks": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "task": {"type": "string"},
            "owner": {"type": ["string", "null"]},
            "deadline": {"type": ["string", "null"]},
            "evidence": {"type": "string"}
          },
          "required": ["task", "owner", "deadline", "evidence"]
        }
      }
    },
    "required": ["tasks"]
  }
}
JSON
```

## 3. 对照原文验收

下面是人工整理的验收预期，字段内容可用等义措辞，依据仍要能在原文中找到。

| 应提取的任务 | 负责人 | 截止日期 |
| --- | --- | --- |
| 发新版报价单 | 林雨 | 周五前 |
| 更新页面截图 | `null` | `null` |

确认培训建议没有混入清单，再逐条查 `evidence`。例如，“周五前”要原样保留，缺少会议日期时无法可靠换算成日历日期。JSON 可以成功解析，但字段里的判断仍需核对。验收完成后，再将确认过的待办录入项目管理工具。

## 常见问题

- **连接不上。** 检查 Ollama 是否正在运行，确认请求发往本机的默认端口 `11434`。
- **提示找不到模型。** 用 `ollama list` 核对已下载的模型名和标签。
- **总把讨论中的建议当成任务。** 加一条对比例子，比如“有人建议”属于讨论，“已决定由某人负责”才纳入，随后用原文逐项检查。
- **长记录漏项。** 先按议题切段提取，再合并同一事项。保留各段原文依据，合并时同时核对负责人和期限。
