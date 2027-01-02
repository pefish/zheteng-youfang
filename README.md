# 折腾有方

一个用 Markdown 维护的静态博客。记录工具、技术、效率和日常实践，包含教程、评测与经验文章。

技术：Astro / GitHub / Cloudflare Pages。无需数据库和付费服务器。

- 博客：https://zheteng-youfang.pages.dev
- 仓库：https://github.com/pefish/zheteng-youfang
- 新建文章：[打开 GitHub 编辑器](https://github.com/pefish/zheteng-youfang/new/main/src/content/blog)
- 部署分支：`main`，推送后由 Cloudflare 自动构建发布。

## 文章目录

- [RapidFuzz 零基础教程：会议室名称写错了，怎么从名单里找候选？](src/content/blog/rapidfuzz-room-matching.md)

- [Google Magika 零基础教程：文件没了后缀，怎么判断它原来是什么格式？](src/content/blog/magika-file-type.md)

- [MarkItDown 零基础教程：把库存 CSV 转成能直接贴给 AI 的表格](src/content/blog/markitdown-stock-csv.md)

- [tiktoken 零基础教程：精简中文提示词，实测少用了多少 token](src/content/blog/tiktoken-compare-prompts.md)

- [spaCy 零基础教程：把一段中文口播稿拆成逐句编号的录音清单](src/content/blog/spacy-chinese-voiceover-lines.md)

- [scrubadub 零基础教程：把客服留言交给 AI 前，先在 Mac 上遮掉邮箱和电话](src/content/blog/scrubadub-ticket-redaction.md)

- [YAKE 零基础教程：从英文活动通知里挑出三个归档标签](src/content/blog/yake-english-notice-tags.md)

- [dateparser 零基础教程：把中英俄留言里的「几天后」换成具体日期](src/content/blog/dateparser-relative-dates.md)

- [pyspellchecker 零基础教程：批量检查英文网店文案，避开错误建议](src/content/blog/pyspellchecker-store-labels.md)

- [VADER 零基础教程：给英文评价打分，找出被误判成好评的投诉](src/content/blog/vader-english-review-sentiment.md)

- [scikit-learn 零基础教程：找出商品清单里疑似重复的标题](src/content/blog/scikit-learn-title-duplicates.md)

- [结巴分词零基础教程：从中文商品评价提取关键词，找回对应原文](src/content/blog/jieba-review-keywords.md)

- [Lingua 零基础教程：在 Mac 上批量识别客户留言的语言](src/content/blog/lingua-message-language.md)

- [Goblin Tools 零基础教程：把搬家打包拆成一张可勾选清单](src/content/blog/goblin-tools-packing-checklist.md)

- [Excalidraw AI 零基础教程：画一张社区图书交换区布置草图](src/content/blog/excalidraw-ai-library-layout.md)

- [Piper 零基础教程：在 Mac 上把一句英文变成 WAV 音频](src/content/blog/piper-english-reminder-wav.md)

- [AudioPen 零基础教程：把一段口述整理成工作交接便条](src/content/blog/audiopen-voice-to-work-note.md)

- [Google 表格 Gemini 零基础教程：把三条客户留言整理成待办](src/content/blog/gemini-sheets-feedback-actions.md)

- [Mermaid AI 零基础教程：把退货处理规则画成流程图](src/content/blog/mermaid-ai-return-flowchart.md)

- [rembg 零基础教程：在 Mac 上批量给照片去背景](src/content/blog/rembg-batch-transparent-png.md)

- [LanguageTool 零基础教程：检查一条英文会面消息](src/content/blog/languagetool-english-message.md)

- [Teachable Machine 零基础教程：用摄像头训练 AI 区分水杯和书](src/content/blog/teachable-machine-mug-book.md)

- [DiffusionBee 零基础教程：在 Mac 上用一句话生成插画并保存](src/content/blog/diffusionbee-first-image.md)

- [Perplexity 零基础教程：从第一次提问到核对网页原文](src/content/blog/perplexity-check-sources.md)

- [Upscayl 零基础实践：在 Mac 上放大像素偏小的照片](src/content/blog/upscayl-enlarge-photo.md)

- [DeepL 零基础实践：把中文样品询问写成英文邮件](src/content/blog/deepl-supplier-email.md)

- [Canva 零基础实践：给照片去背景，保存透明 PNG](src/content/blog/canva-transparent-png.md)

- [Hugging Face Transformers 零基础实践：给三条中文反馈自动分类](src/content/blog/transformers-feedback-labels.md)

- [Sentence Transformers 使用实践：给中文 FAQ 加上语义搜索](src/content/blog/sentence-transformers-faq-search.md)

- [Ollama 使用实践：把中文会议记录整理成 JSON 待办清单](src/content/blog/ollama-meeting-notes-json.md)

- [OCRmyPDF 使用实践：在 Mac 上把中文扫描件变成可搜索的 PDF](src/content/blog/ocrmypdf-searchable-chinese-scans.md)

- [Whisper 使用实践：在本地把中文录音转成 SRT 字幕](src/content/blog/whisper-local-chinese-subtitles.md)

- [NotebookLM 使用实践：把三份资料整理成可追溯的研究笔记](src/content/blog/notebooklm-source-comparison.md)

- [CoreCode 推荐：Claude Code 按量付费中转，适合不想承担固定月费的人吗？](src/content/blog/corecode-review.md)

- [外婆云推荐：9.9元月付与不限时流量包，哪种更适合你？](src/content/blog/waipoyun-review.md)

- [Accio Work 值得试吗？给电商卖家和小团队的 AI 工作助手推荐](src/content/blog/accio-work-review.md)

- [国内翻墙新手教程：良心云注册、订阅导入与常见问题](src/content/blog/liangxinyun-getting-started.md)


## 本地使用

推荐 Node.js 22。

```bash
npm ci
npm run dev
npm run build
```

## 新建文章

```bash
npm run new-post -- my-article
```

生成的文章在 `src/content/blog/`，默认为草稿。写好后将 `draft: true` 改为 `draft: false`，提交并推送即可触发 Cloudflare 自动部署。

公开仓库中的草稿源文件也公开；不要把保密内容放入仓库。

文章字段：`title`、`description`、`pubDate` 必填；支持 `updatedDate`、`category`、`tags`、`draft`、`affiliate`。

图片放 `public/images/`，在文章中通过 `/images/example.png` 引用。示例代码放 `examples/`。

## Cloudflare Pages 首次配置

1. 将本项目推送到自己的 GitHub 仓库。
2. Cloudflare 控制台 → Workers & Pages → 创建 Pages 项目 → 连接 GitHub 仓库。
3. 部署分支：`main`；构建命令：`npm run build`；输出目录：`dist`。
4. 环境变量设置 `NODE_VERSION=22`。
5. 第一次部署取得免费 `https://项目名.pages.dev` 地址后，在构建环境变量设置 `SITE_URL=https://项目名.pages.dev`，重新部署。
6. 后续每次推送 `main` 自动发布。不需要额外的 Cloudflare API 密钥或 GitHub Actions 部署工作流。

`SITE_URL` 用于生成 canonical、sitemap 和 RSS 正式地址。未设置时优先使用 `CF_PAGES_URL`，本地构建不输出 sitemap；正式上线后应配置稳定的生产地址，避免预览域名成为 canonical。

## 站点配置

- `src/site.ts`：站点名称、介绍、GitHub仓库地址。
- `src/pages/about.astro`：关于页面。
- `src/pages/disclosure.astro`：推广与隐私声明。启用统计或其他功能时需同步修改。
- `src/styles/global.css`：样式。
- `public/_redirects`：后续如需旧网址重定向，可创建此文件。

## 推广链接

没有预置实际推广链接。有推广的文章设置 `affiliate: true`。在 Markdown 中可用 HTML 链接标记推广关系：

```html
<a href="你的真实推广链接" rel="sponsored nofollow">查看服务详情</a>
```

请先确认推广计划已批准你的实际渠道，并遵守 GitHub 对项目相关推广的限制。不要批量发布广告或在他人 Issues 中推广。

## 上线核对

- 确认名称、域名、内容和文章日期。
- 设置 `SITE_URL`，检查 `/robots.txt`、`/sitemap-index.xml` 和 `/rss.xml`。
- 将正式站点加入 Google Search Console 和 Bing Webmaster Tools。
- 检查手机阅读和所有外部链接。
- 如启用统计，更新隐私声明。

GitHub Actions 仅运行构建检查。实际发布由 Cloudflare 的 Git 集成完成。
