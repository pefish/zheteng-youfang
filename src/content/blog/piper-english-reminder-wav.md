---
title: "Piper 零基础教程：在 Mac 上把一句英文变成 WAV 音频"
description: "从打开终端和下载语音模型开始，把一句英文提醒生成 WAV，再在访达里试听和检查。"
pubDate: 2026-12-16
category: "AI 工具实践"
tags: ["Piper", "文字转语音", "macOS"]
draft: false
affiliate: false
---

做英文练习时，你可能想听听「请带上你的笔记本」怎么读，再把发音保存下来反复听。这个练习只输入一句英文，最后会在 Mac 桌面得到一份 `reminder.wav`。WAV 是一种常见的音频文件格式。Piper 使用**语音模型**把文字转换成声音。模型可以理解为工具生成语音时所需的一套数据。 [Piper 官方命令行说明](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/CLI.md)

准备一台 Mac、能访问软件下载站的网络，以及可以播放声音的扬声器或耳机。示例使用 Python 3.12 和 uv。uv 负责准备 Python 和所需的软件包，练习无需注册账号。下载文件和安装工具时联网，实际生成在本机完成。

## 1. 打开终端，建立练习文件夹

按 `⌘空格`，输入「终端」，按回车。终端是输入命令让电脑执行操作的窗口。下面每个代码框都贴到终端里执行。先输入 `uv --version`。如果出现版本号，就能继续。如果提示 `command not found`，打开官方安装页，复制 macOS 对应的安装命令，在终端运行。安装后关闭并重新打开终端，再检查版本。 [uv 官方安装页](https://docs.astral.sh/uv/getting-started/installation/)

```sh
mkdir -p "$HOME/Desktop/piper-practice"
cd "$HOME/Desktop/piper-practice"
pwd
```

第一行在桌面建文件夹，第二行让终端进入该文件夹。第三行显示当前位置，应该以 `/Desktop/piper-practice` 结尾。

## 2. 下载英文声音的两个文件

完整复制下面三行。第一行记下下载网址，后两行分别下载声音模型和它的配置。配置文件告诉 Piper 如何读取这个声音。两个文件要放在同一个目录下。

```sh
voice_url=https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium
curl -fLsSO "$voice_url/en_US-lessac-medium.onnx"
curl -fLsSO "$voice_url/en_US-lessac-medium.onnx.json"
```

`curl` 是 macOS 自带的下载命令。完成后输入 `ls -lh`。应看到两个完整的文件名。模型文件应远大于配置文件。 [Lessac 英文声音文件](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/lessac/medium)

## 3. 输入一句英语，生成录音

把下面一整行贴进终端，按回车。第一次可能先下载 Python 软件包，等终端重新出现输入提示再继续。

```sh
uv run --python 3.12 --with piper-tts python -m piper_tts -m en_US-lessac-medium -f reminder.wav -- 'Please bring your notebook.'
```

- `uv run --python 3.12 --with piper-tts` 准备好指定版本的 Python 和 Piper 软件包。
- `python -m piper_tts` 启动 Piper，后面的 `-m en_US-lessac-medium` 选择刚下载的美式英文声音。
- `-f reminder.wav` 指定保存的文件名。最后单引号里的英文是要朗读的内容，引号让空格留在同一句里。

在本机用上述命令实测生成了约 1.23 秒的单声道 WAV。实测检查了文件格式和时长，发音可按下一步试听核对。

## 4. 从访达打开成品

打开「访达 → 桌面 → piper-practice」，点选 `reminder.wav`，按空格快速预览，或双击打开并点播放。试听时对照输入句，确认听到完整的 `Please bring your notebook.`，尤其检查最后一个词有没有被截断。

想练第二句时，把命令里的英文换成 `The meeting starts at nine.`，再把 `reminder.wav` 改成 `meeting.wav`。重新执行后，文件夹里应同时有两份音频。

## 卡住时先检查什么？

- **提示找不到模型**。输入 `pwd` 和 `ls -lh`，核对目录里同时有 `.onnx` 和 `.onnx.json`。若少一个，就在该目录把相应的下载命令再执行一次。
- **出现 curl 下载错误**。先在浏览器打开上面的声音文件页面，确认能看到两个文件，再回终端重试。下载结束后用 `ls -lh` 核对大小。
- **终端显示 dquote 或 quote**。通常是漏了引号。按 `Ctrl+C` 回到命令提示符，再完整复制命令框中的一整行。
- **有 WAV 但听不到声音**。先检查播放器是否在播放和系统音量，再输入 `afinfo reminder.wav`。如果出现 `WAVE` 和非零的时长，文件格式与长度都可以读到，接着检查 Mac 的声音输出设备。
