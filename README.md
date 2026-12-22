# AI Engineering Notes

一线开发者的 **AI 工程实践手记**——不强分死板目录，深度方法论写成长文，工具实测与机制拆解做成可翻阅的图文卡片。

- **在线阅读（推荐，支持明暗切换与滑卡浏览）**：[https://jddcai.com](https://jddcai.com)
- **LLM 索引**：[`llms.txt`](https://jddcai.com/llms.txt)
- **当前收录**：共 14 篇（深度长文 3 篇 · 图文手记 11 篇）

---

## 全部内容（按时间倒序）

| 日期 | 体裁 | 标题 | 摘要 |
|---|---|---|---|
| `2026-12-22` | 图文 · 6P | [我的 CLAUDE.md，少写了一条](notes/opus-5-6-delegation.md) | Opus 5.6 能接更大的活，也比 5.5 更爱检查，有些任务会更慢。 官方的使用建议有十来条，我挑出派活时马上能用的：写清目标和验收… |
| `2026-12-14` | 图文 · 8P | [我让3个AI画齐白石，GPT画出了兔头猫](notes/ai-ink-cat-goose.md) | 我让 Opus、Gemini、GPT 三个 AI 模仿齐白石的《墨虾图》，画一张猫和大鹅对视、准备打架的图，给的是同一句话。 结果差很多… |
| `2026-12-09` | 图文 · 5P | [我用一张透明图，测出 agy 切了新模型](notes/agy-nano-banana-3-verify.md) | Nano Banana 3 刚发布，官方说 agy 已集成，但界面里找不到切换入口，生图走内置 image-generator 子代理，… |
| `2026-12-04` | 深度长文 | [用 AI 搭建个人网站全复盘：选型、分仓发布与 GEO 收录](posts/build-geo-personal-site.md) | 从零用 AI 搭一个能被搜索引擎和 AI 读到的个人站，到底要配哪些东西？本文按选型、发布、GEO 三个环节，整理了一套轻量、可迁移的静… |
| `2026-12-04` | 图文 · 5P | [agy 额度别等用完才发现](notes/agy-statusline-quota.md) | 用 agy 跑长任务，额度经常用到一半才发现见底。官方 /usage 能查，但要停下来敲命令。 我写了个状态栏脚本，把 5 小时额度、周… |
| `2026-11-28` | 图文 · 5P | [两个我都装了，其实一个就够](notes/gemini-vs-antigravity.md) | 黑五充了 Google AI Pro，第一步就卡住：Gemini 和 Antigravity 两个 app 到底装哪个？查了一圈才知道，… |
| `2026-08-08` | 深度长文 | [AI 写得越快，为什么越该优化流程？](posts/optimize-workflow-not-code.md) | 2026 年 7 月，Anthropic 复盘了一次用 Claude Code 完成的大规模代码重构：Bun 的创始人把大约 100 万… |
| `2026-08-01` | 深度长文 | [AI 时代如何重构代码？](posts/ai-refactoring.md) | 对于程序员而言，重构代码是绕不过去的话题。众所周知，随着业务的迭代，设计之初的代码架构总有一天是无法满足要求的。 |
| `2026-07-25` | 图文 · 7P | [Claude 官方删掉 80% 提示词](notes/context-engineering-claude5.md) | Anthropic 官方博客讲了一件反直觉的事：他们把 Claude Code 的系统提示词删掉 80% 以上，代码评测没有可测量的下降… |
| `2026-07-18` | 图文 · 6P | [Claude Code 最被低估的功能](notes/cc-auto-mode.md) | 官方数据：用户批准了 93% 的权限弹窗——问得太多，等于没问。Auto Mode 在「每步都问」和 「全部跳过」之间放了个智能门卫：分… |
| `2026-07-17` | 图文 · 11P | [拆解 Claude Code 的引擎](notes/cc-agentic-loop.md) | prompt 写得再花哨，真正驱动 agent 干活的是 agentic loop 这个循环。这篇拆开 Claude Code 的引擎：… |
| `2026-07-16` | 图文 · 8P | [按下回车，Claude 做了什么？](notes/cc-internals.md) | 在 Claude Code 里敲一句话按下回车，背后其实是一次精密的「组装」：工具清单、系统提示词、环境信息、 对话历史打包成一个大 p… |
| `2026-05-20` | 图文 · 8P | [如何生成好看的文字图片](notes/marp-intro.md) | 发现一个宝藏工具 Marp：用 Markdown 写一份文档，一行命令批量生成小红书风格的图卡，内容与样式分离，告别 PPT 拖框对齐。 |
| `2026-05-19` | 图文 · 9P | [Mac 用 Claude 的 3 种方式](notes/mac-claude-3-ways.md) | Mac 用 Claude 不止网页聊天：整理了桌面 App、VSCode 插件、终端 Claude Code 3 种打开方式，附 30 … |

---

## 仓库说明

- `posts/`：深度长文 Markdown 源文件
- `notes/`：图文手记文字稿（完整纯文本，便于搜索与复制）
- `assets/images/` & `assets/cards/`：经 WebP 压缩优化的配图与图卡资源
