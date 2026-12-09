---
title: "DiffusionBee 零基础教程：在 Mac 上用一句话生成插画并保存"
description: "从确认 Mac 芯片、下载安装和首次下载模型开始，用 DiffusionBee 做一张读书笔记插画，保存到桌面并检查图片。"
pubDate: 2026-12-09
category: "AI 工具实践"
tags: ["DiffusionBee", "AI 绘图", "macOS"]
draft: false
affiliate: false
---

假设你想给自己的读书笔记配一张小图，画面是一只蓝色马克杯和一本合上的书。手边没有合适的照片，也不会画画。这个练习只需要输入一段描述，就能做出一张插画。最后你会把图片单独保存到桌面，能在「预览」里打开，也能插进笔记。

DiffusionBee 是一个可以在 Mac 上生成图片的应用。它会先下载模型。可以把**模型**理解为软件绘图时需要的一套数据。模型准备好以后，绘图运算由你的 Mac 完成。下面的安装与操作按官方资料编写，示例描述可直接复制，本文未实测这段描述的出图效果。 [DiffusionBee 官方项目说明](https://github.com/divamgupta/diffusionbee-stable-diffusion-ui#readme)

## 1. 确认你的 Mac 能做这个练习

本文以搭载 M1 或 M2 芯片的 Mac 为例。准备能上网的电脑、可安装应用的 macOS 账户，并给应用和模型留出存储空间。这个练习使用本地应用，无需购买在线生成额度，也不用安装 Python 或打开终端。

1. 点击屏幕左上角苹果图标，再点「关于本机」。
2. 看「芯片」一行。如果显示 Apple M1 或 Apple M2，下载时选 Apple Silicon 版。Apple Silicon 就是苹果自研芯片的名称。如果显示 Intel，这篇文章的下载选项需要换成 Intel 版。
3. 看同一窗口里的 macOS 版本。官方项目列出的最低版本是 M1/M2 用 macOS 11，Intel 用 macOS 12.3.1。下载页列有其他 Apple Silicon 芯片，使用其他型号时也请检查下载页以及所选版本的说明。
4. 在桌面右键点空白处，选「新建文件夹」，把文件夹命名为「AI 绘图练习」。生成后会把图片存进去。

[官方系统要求](https://github.com/divamgupta/diffusionbee-stable-diffusion-ui#requirements) · [官方下载页](https://diffusionbee.com/download)

## 2. 安装应用，等首次下载完成

1. 打开官方下载页，点 **MacOS - Apple Silicon** 对应的下载选项。下载结束后，在「访达 → 下载」中找到 DiffusionBee 的 `.dmg` 文件。DMG 是 Mac 常用的安装镜像文件。
2. 双击它。安装窗口打开后，将 DiffusionBee 图标拖到「应用程序」文件夹。如果窗口没有显示「应用程序」图标，可以拖到访达侧栏里的「应用程序」。
3. 打开「访达 → 应用程序」，双击 DiffusionBee。如果系统提示这是从互联网下载的应用，核对名称和下载来源后再继续。
4. 首次使用时，如果应用显示模型下载进度，保持联网并等它完成。如果应用提示先下载模型，按界面的模型下载入口完成准备。初次练习保留软件提供的默认设置，看到能输入文字并开始生成的界面再进行下一步。

[官方下载页](https://diffusionbee.com/download) · [官方使用文档](https://github.com/divamgupta/diffusionbee-stable-diffusion-ui/blob/master/docs/DOCUMENTATION.md)

## 3. 粘贴描述，生成第一张图

找到 **Text to Image**（文字生成图片）入口。点击写描述的文本框，把下面一整行复制进去。**提示词**就是你要画的东西和画法，可以像给插画师留言一样写。

```text
A simple flat illustration of one blue ceramic mug next to one closed book, on a pale cream background, centered composition, soft colors, no text, no logos
```

这段话要求画一个蓝色陶瓷杯和一本合上的书，背景用浅奶油色，主体居中，采用色彩柔和的扁平插画风格。最后两项要求画面里尽量别出现文字和标志。

点 **Generate**（生成），等待画面出现在结果区域。第一次先保留默认尺寸和其他设置。生成内容会变化，验收时看三个地方：

- 能一眼认出杯子和合上的书。
- 杯子和书都在画面内，杯把没有被切掉。
- 背景比较干净，杯子和书上没有明显的乱码。

如果主体挤到边缘，在提示词末尾加上 `, wide margins around both objects`，意思是给两个物体四周多留一点空白，再点一次生成。其他条件先保留，这样你能看出改了哪句以后画面发生了什么变化。

[官方文字生成图片说明](https://github.com/divamgupta/diffusionbee-stable-diffusion-ui/blob/master/docs/DOCUMENTATION.md)

## 4. 保存成图片，并在访达重新打开

1. 在满意的结果下方点 **Save Image**（保存图片）。如果你的版本把保存入口放进图片的操作菜单，先打开菜单，再找 **Save**。
2. 保存窗口出现后，选「桌面 → AI 绘图练习」。文件名填「读书笔记插画」，保留应用默认提供的文件扩展名，再点「保存」。
3. 打开「访达 → 桌面 → AI 绘图练习」，找到图片并双击。图片通常会用「预览」打开。如果打开了别的应用，可右键点图片，选「打开方式 → 预览」。
4. 在「预览」里按 `⌘I`（按住 Command 键再按 I），打开检查器。确认文件能显示图片宽高，放大再看一下杯把、书角和背景。能从访达重新打开这张图，你就已经得到一个可以插入笔记的图片文件。

## 没看到预期结果怎么办？

- **安装后找不到应用**。打开访达，点击左侧「应用程序」找 DiffusionBee。如果应用只出现在安装镜像窗口里，再把图标拖一次。
- **应用打开后一直停在模型下载**。先确认同一台电脑的浏览器能打开官方下载页，再检查「系统设置 → 通用 → 储存空间」。如果磁盘接近满了，先清理你确认可以移除的文件，然后重新打开应用，完成下载再生成。
- **点了 Generate 没出图**。先看界面是否还在下载模型或显示进度，等当前操作结束。若界面提示生成失败，重开应用，用默认设置只生成一次。错误反复出现时，记下提示文字并核对下载版本是否与「关于本机」里的芯片匹配。
- **图已经生成，桌面上找不到**。回应用对该图再点一次保存。在保存窗口明确选「AI 绘图练习」文件夹。也可以按 `⌘D` 切到桌面，再双击该文件夹保存。
