---
title: "Whisper 使用实践：在本地把中文录音转成 SRT 字幕"
description: "用开源 Whisper 和 FFmpeg 把中文口播或访谈录音转成带时间轴的 SRT 字幕，附 macOS 安装命令、参数说明和校对方法。"
pubDate: 2026-11-30
category: "AI 工具实践"
tags: ["Whisper", "语音转文字", "SRT字幕", "本地AI"]
draft: false
affiliate: false
---

剪一段中文口播时，可以先让 Whisper 生成字幕初稿，再对照音频修正专有名词和断句。这个流程的输入是一份录音，输出是可以导入剪辑软件的 SRT 文件。下载模型后，转录这一步在本机完成。

下面以 macOS 为例。命令依据官方仓库整理，字幕片段是格式示例。识别效果和处理时间请用自己的素材验证。[Whisper 官方仓库](https://github.com/openai/whisper#readme)

## 1. 录一段容易核对的样本

先用手机录一段 20 到 30 秒的中文，把文件命名为 `demo.m4a`，放到一个单独的目录。可以念这句话，再补两三句自己的内容，并在句子之间稍作停顿。

> 今天我们确认了两个交付日期。第一版在十二月三日发出，第二版需要等客户反馈。

保留这段文字用作对照。实际做访谈字幕时，先拿一小段有背景噪声、数字或人名的片段试跑，更容易看出初稿需要多少校对。

## 2. 安装转录工具

在终端进入录音所在目录。以下步骤假设电脑已装 Homebrew 和可用的 Python 3.11。虚拟环境用于隔离这次安装的依赖。

```bash
brew install ffmpeg
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install openai-whisper
ffmpeg -version
whisper --help
```

最后两条命令都能输出内容，就可以开始转录。首次运行需要下载所选模型权重，预留网络和磁盘空间。[官方安装说明](https://github.com/openai/whisper#setup)

## 3. 生成中文字幕

```bash
whisper "demo.m4a" --model small --language Chinese --task transcribe --output_format srt --output_dir subtitles
```

- `small` 是多语言模型，适合先拿短样本试跑。
- `--language Chinese` 指定输入语音为中文。
- `--task transcribe` 保留原语言。
- `--output_format srt` 输出带时间码的字幕文件，位置是 `subtitles/demo.srt`。

模型选择和命令参数可通过官方仓库及本机的 `whisper --help` 核对。[官方命令行说明](https://github.com/openai/whisper#command-line-usage)

## 4. 导入剪辑软件，检查文字与时间轴

SRT 每个字幕块包含序号、起止时间和字幕文字。以下仅演示格式，时间码取决于录音。

```text
1
00:00:00,000 --> 00:00:03,200
今天我们确认了两个交付日期。
```

把 SRT 导入剪辑软件，先播放开头、中间和结尾，观察字幕是否在对应的话音附近出现。再专门检查人名、数字、日期和否定词。例如，把“三日”识别为“四日”只差一个字，却会改变交付日期。

一条字幕过长时，可以按意思拆成两条，并按话音调整各自的起止时间。改完后从上一条字幕开始连续播放，确认读得完、接得上。

## 遇到问题怎么处理

| 现象 | 处理方法 |
| --- | --- |
| 找不到 FFmpeg | 在当前终端执行 `ffmpeg -version`。如果失败，检查是否完成安装，以及终端能否访问 Homebrew 的命令。 |
| 人名或日期反复识别错误 | 先听原音确认。可以用同一段素材比较其他多语言模型的结果，也可以直接在字幕里修正明确的错字。 |
| 多人抢话时字幕混在一起 | 先按说话顺序人工校对。有独立录音轨道时，可以分别转录，再按原时间轴合并。 |
| 繁简字混用 | 校对后统一字形，并保留人名、地名和品牌的标准写法。 |

第一轮验收很简单：能打开 SRT，开头和结尾对得上原音，关键数字与日期核对过。短样本跑通之后，再处理整段访谈或口播。
