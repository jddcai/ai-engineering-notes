# 如何生成好看的文字图片

> 在线阅读：[https://ai-engineering-notes.pages.dev/notes/marp-intro/](https://ai-engineering-notes.pages.dev/notes/marp-intro/)

发现一个工具可把文字生成图片：Marp，特别适合大段文字生成多个图片的场景。

## 是什么

Marp（Markdown Presentation Ecosystem）本是个写幻灯片的工具，但它有个被低估的用法——**把 Markdown 直接导出成一张张 PNG 图片**。

`---` 分页，每页就是一张图；原生支持主题、数学公式、Mermaid 图表；一份 `.md` 文件即可导出 **PNG / PDF / PPTX / HTML**。相比 Figma 拖框、PPT 截图，它的优势是：

- 内容和样式分离，改文字不破坏排版
- 一行命令批量出图，适合小红书、公众号配图
- 纯文本可版本管理，Git 友好

## 怎么用

三种姿势，按需选：

- **VS Code 插件**：装 `Marp for VS Code`，写完实时预览，右键导出 PNG。最适合日常。
- **CLI**：`npm i -g @marp-team/marp-cli`，然后 `marp slides.md --images png -o out/`。一键批量出图。
- **自定义主题**：写一份 CSS 当主题，所有图片自动统一风格。

## 一个最小例子

```markdown
---
marp: true
theme: gaia
size: 4:5
---

# Hello Marp

---

## 第二页

- 写 Markdown
- 出图片
```

导出命令：

```bash
marp slides.md --images png --image-scale 2 -o out/
```

`--image-scale 2` 出 2 倍图，发社交平台更清晰。

## 适合谁

- 想把长文拆成小红书图文的人
- 技术分享、读书笔记转图卡
- 任何不想为「居中那个框」浪费 10 分钟的人

仓库：https://github.com/marp-team/marp

此帖子的图即是通过 Marp 生成。
