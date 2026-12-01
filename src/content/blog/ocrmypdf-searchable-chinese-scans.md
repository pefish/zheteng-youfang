---
title: "OCRmyPDF 使用实践：在 Mac 上把中文扫描件变成可搜索的 PDF"
description: "用 OCRmyPDF 给中文扫描件添加文字层，保留原件并检查搜索、复制和页码。"
pubDate: 2026-12-01
category: "AI 工具实践"
tags: ["OCRmyPDF", "OCR", "macOS", "扫描件"]
draft: false
affiliate: false
---

拿到一份扫描版 PDF，能看到文字，却搜不到页码旁的编号，也无法复制段落。OCRmyPDF 可以在本机识别页面上的字，并把识别结果加到 PDF 的文字层里。下面用一份简体中文扫描件演示，最后用 macOS 的「预览」检查输出。

## 1. 准备一页带编号的扫描件

选一页清晰的印刷材料，最好包含一行中文标题和一个容易核对的编号。手头没有合适的文件，可以把「项目交付清单 A20261201」打印后扫描成 PDF。把文件命名为 `scan.pdf`，保留原件，用另一个文件名保存识别结果。

先在「预览」里尝试搜索标题。如果这页已经有完整准确的文字层，可以直接使用原文件。

## 2. 安装工具和语言包

在已安装 Homebrew 的 Mac 上运行以下命令。第二行安装 Tesseract 的额外语言包，第三行检查系统能否找到它们。 [OCRmyPDF 安装文档](https://ocrmypdf.readthedocs.io/en/stable/installation.html#installing-with-homebrew-macos-and-linux)

```bash
brew install ocrmypdf
brew install tesseract-lang
tesseract --list-langs
```

简体中文需要列表中有 `chi_sim`。本文示例还指定了 `eng`，用于识别混排的英文。主要内容为繁体中文时，可在确认语言包已安装后改用 `chi_tra+eng`。 [语言设置文档](https://ocrmypdf.readthedocs.io/en/latest/languages.html)

## 3. 生成可搜索的 PDF

在终端进入 `scan.pdf` 所在的目录，运行以下命令。

```bash
ocrmypdf --skip-text -l chi_sim+eng scan.pdf scan-searchable.pdf
```

`--skip-text` 会跳过已有文字的页面，适合一部分是电子文字、一部分是扫描图像的文件。如果同一页只有页脚可复制，正文仍是图片，这个选项也可能跳过整页。这种情况可以另存问题页单独处理，先检查原有文字层。 [OCRmyPDF 操作示例](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html)

## 4. 用搜索和复制验收

打开 `scan-searchable.pdf`，依次检查三件事。

1. 确认页数与原件一致，抽看首尾页面，检查方向、版面和清晰度。
2. 按 `⌘F` 搜索标题中的连续几个字，确认命中正确页面。
3. 选中一行文字，复制到纯文本编辑器，对照原图核查编号、金额和日期。例如，确认 `A20261201` 中的数字 `0` 没被写成字母 `O`。

如果搜索结果让你拿不准文件是否真的加了文字层，可在同一个 PDF 阅读器里比较处理前后的文本选取和复制结果。部分阅读器会自行识别图像。

## 常见问题

- **提示找不到中文语言包。** 先看 `tesseract --list-langs` 是否列出 `chi_sim`。如果仍找不到，检查终端使用的是哪套 Tesseract，再核对语言包装到了哪里。
- **扫描时纸张略微歪斜，识别错字多。** 在副本上加 `--deskew`，比较一页的识别结果和视觉效果。扫描本身模糊时，优先重新扫描。 [图像处理说明](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html)
- **复制表格后列顺序乱了。** 把 PDF 用作搜索和定位，按原版面核对每行每列，再录入表格。
- **文件带数字签名。** 保留已签名原件。加文字层会改变文件，OCRmyPDF 默认拒绝修改这类 PDF。 [数字签名说明](https://ocrmypdf.readthedocs.io/en/stable/cookbook.html#digitally-signed-pdfs)

本文按官方文档整理命令，编号为练习示例，未用真实扫描件实测。先用一页材料跑通并核对文字，再处理整份资料。
