# 按下回车，Claude 做了什么？

> 在线阅读：[https://ai-engineering-notes.pages.dev/notes/cc-internals/](https://ai-engineering-notes.pages.dev/notes/cc-internals/)

## 反常识：模型是「失忆」的 🧠

你有没有想过：在 Claude Code 里敲一句「帮我加个测试」，按下回车之后，到底发生了什么？
Anthropic 官方课程用 5 分钟讲透了这件事。理解它，能让我们把 AI 工具用得更得心应手。

第一个事实就反常识：**模型没有记忆。** 没有会话内记忆，两次调用之间也不记得任何事。每次调用模型，它都是从零开始。

这不是玄学，是 API 层面的白纸黑字。官方文档原话：

> The Messages API is stateless — you always send the full conversational history to the API.
> （Messages API 是无状态的——你每次都要把完整对话历史重新发一遍。）

## 状态全靠 harness 提供

那它怎么「记得」你刚才说了什么、项目里有哪些文件？

答案：**全靠 harness（执行外壳）喂给它。** 官方对 Claude Code 的定位就是这个词：「Claude Code 是围绕 Claude 的 agentic harness——提供工具、上下文管理和执行环境，把一个语言模型变成能干活的编程 agent。」

你的文件、对话历史、环境配置——这些状态全部由这个「壳」来维护和提供。模型只负责一件事：看完输入，给出下一步。

这就是后面所有玩法（CLAUDE.md、skills、permissions）的底层逻辑：**你不是在调教模型，你是在管理每次喂给模型的那份材料。**

## 大 Prompt 之一：工具清单 🛠️

你以为你发的是一句话，实际上 Claude Code 在背后组装了一份大礼包，一次性发给模型。第一部分是 **Tool Schemas**：

Bash、Edit、Read、Agent、WebFetch……每个工具都是一份 JSON Schema：名字 + 描述 + 参数格式。

注意：**模型自己不能执行任何工具。** 它只能「点菜」——告诉 harness 我想用哪个工具，真正动手的是 harness。

> 冷知识：很多「没吩咐它也会做」的行为就藏在工具描述里。比如 Bash 工具的描述里写死了 git commit message 的格式约定——所以它不用你教，就会写规范的 commit。

## 大 Prompt 之二：系统提示词 + 环境信息

**System Prompt**：硬编码在 Claude Code 里，Anthropic 写的：你是谁、什么语气、编码规范、安全红线。官方交互式文档给的参考量级约 4200 token——而且它不是一段静态文字，是 30+ 个组件按条件动态拼装的。

**Environment**：操作系统、shell、当前模型、git 分支和最近提交……开启会话时一次性采集，约几百 token。

## 大 Prompt 之三：完整的对话记录 ⭐ 最重要

最后一部分，也是最重要的：**这场对话的完整记录**——你说过的每一句、Claude 回的每一步、工具返回的每个结果，都按顺序排在里面（API 里管它叫 messages）。

而且你的 prompt 并不孤单，第一条消息里还捎带了：

- **CLAUDE.md 的完整内容**（所以它才「记得」你的项目规范）
- **skills 列表**——注意只有名字和描述，不含正文

> 💡 这叫 **渐进式披露（progressive disclosure）**——Anthropic 官方给 Skills 定的核心设计原则，分三层：① 启动时只装每个 skill 的名字 + 描述；② 模型判断相关时才读入 SKILL.md 正文；③ 目录里的其他文件按需再读。MCP 工具也是同款机制。一句话概括：**还用不上的信息，就先不塞给 AI。**

## 看一个真实回合 🔄

你说：「给 utils.ts 加个测试」。

1. 模型看完整个大 prompt，开始推理：「用户要给 utils.ts 加测试……但材料里根本没有这个文件的内容」
2. 它没法瞎写，但它看到工具清单里有个 **Read** 工具
3. 于是它的回复不是代码，而是一个 **tool call**：「harness，帮我读一下这个文件」
4. harness 真正去读文件（底层可能就是 fs.readFile）
5. 文件内容作为 **tool result** 写回对话记录
6. **整个大 prompt 重新组装一遍**，再次发给模型
7. 这次模型看到文件内容了，才开始写测试

看出来了吗？**每一个回合，都是一次「从零开始」的完整调用。** 所谓连续对话，只是这份对话记录越来越长而已。

## 知道这些有什么用？

理解了「stateless 模型 + harness 组装」，很多事情豁然开朗：

- **为什么 CLAUDE.md 有用？** 因为它每次都被塞进第一条消息。
- **为什么上下文会「爆」？** 因为对话记录只增不减，每回合全量重发。
- **为什么改 prompt 不如改环境？** prompt 只是大礼包里的一小块，工具、规范、权限才是大头。

下一篇拆开 Claude Code 的引擎——**agentic loop**，以及怎么给它装刹车。

## 参考资料

- [Messages API 无状态（官方）](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
- [How Claude Code works（官方，harness 定位）](https://code.claude.com/docs/en/how-claude-code-works)
- [上下文窗口交互式图解（官方，各部分 token 量级）](https://code.claude.com/docs/en/context-window)
- [Agent Skills 与渐进式披露（官方工程博客）](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [社区深度拆解（system prompt 30+ 组件动态拼装）](https://www.dbreunig.com/2026/04/04/how-claude-code-builds-a-system-prompt.html)
- [各内置工具描述原文](https://github.com/Piebald-AI/claude-code-system-prompts)
