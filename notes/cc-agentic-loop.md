# 拆解 Claude Code 的引擎

> 在线阅读：[https://ai-engineering-notes.pages.dev/notes/cc-agentic-loop/](https://ai-engineering-notes.pages.dev/notes/cc-agentic-loop/)

## 循环长这样 🔄

上一篇讲了 Claude Code 每次调用都会组装一个「大 prompt」。这一篇讲那个循环——**agentic loop**。为什么说它是引擎？因为 prompt 写得再花哨，真正驱动 agent 干活的是这个循环；决定 agent 上限的，也在于它是如何运转的。

![agentic loop 四步循环示意图](../assets/images/cc-agentic-loop/loop-diagram.webp)

四步，无限转，直到模型认为任务完成，不再发 tool call 为止。

## 官方定义与分工

这不是民间总结，是 Anthropic 的官方定义。在《Building Effective Agents》里他们写道：agent「本质上就是 LLM 在循环中基于环境反馈使用工具」；Claude Agent SDK 的博客把循环拆成四步：**收集上下文 → 行动 → 验证成果 → 重复**。

关键分工：

- **模型**：只负责「想」，发出下一步指令
- **harness**：只负责「做」，执行工具、维护状态

模型每次醒来都失忆，但循环让它「接力自己」——上一回合的成果都在 messages 里等着它。

## 这个循环有多简单？9 行代码

别被「引擎」两个字唬住，这个循环本身简单得惊人——简单到有人专门写文章感叹这件事。

> 🔥 sketch.dev 的著名文章《LLM Agent Loop 的不合理有效性》：核心就是 9 行代码——收消息、拿到 tool call 就执行、结果回填、继续，没有 tool call 就停。

> Thorsten Ball 的《How to Build an Agent》说得更直接：「agent = 一个 LLM + 一个循环 + 足够的 token」。

所以循环人人一样，**拉开差距的是「改装」**——给这台引擎装什么刹车、配什么 skills。下面就讲这些。

## 它执行的，真的是你想要的吗？

模型发指令、harness 就执行——那万一它要 `rm -rf` 呢？万一它乱推代码到远端呢？

这就是 loop engineering 的第一课：**给循环装刹车。**

**刹车一：Permissions（权限清单）**，在 `settings.json` 里给工具调用分三档：

- **allow**：直接放行，不问（如 `npm run`、`git commit`）
- **ask**：每次都问我（如 `rm` 删文件）
- **deny**：直接拒绝（如 `git push`、改 `package.json`）

课程里有个演示很说明问题：讲师加了一条 deny 规则「禁止编辑 package.json」，然后故意让 Claude 去改版本号——Claude 直接回复「我做不了这个」。**哪怕 tool call 是模型发出的，harness 这一层也会拦下来。**

## 劝 vs 拦：prompt 和 permission 的本质区别

官方文档里有一句话值得划重点：

> Permission rules are enforced by Claude Code, not by the model.
> （权限规则由 Claude Code 强制执行，而不是由模型。）

CLAUDE.md 里的叮嘱只能影响模型「想做什么」，permissions 决定 harness「允许做什么」。前者是劝，后者是拦。

## 写配置前必知 🔧

两个规则细节：

- 评估顺序固定为 **deny → ask → allow**，先匹配先生效：宽泛的 `deny Bash(aws *)` 会压过更具体的 `allow Bash(aws s3 ls)`，deny 开不了例外
- 规则语法支持通配符：`Bash(npm run *)`、`Read(./.env)`、`WebFetch(domain:example.com)`

实用技巧两个：

- `/permissions` 命令：交互式管理规则，不用手写 JSON
- `/fewer-permission-prompts` 命令：自动扫描你的历史会话，找出你总是点「允许」的操作，帮你写进配置——而且很保守，拿不准的就不加

## 刹车二：配置有层级，公司说了算

上面说的 permissions 规则都写在 `settings.json` 里——这个配置文件在四个位置各有一份，作用范围不同：

- **企业托管（Managed）**：公司通过设备管理下发的 `managed-settings.json`，个人改不了
- **用户全局（User）**：`~/.claude/settings.json`，管你机器上所有项目
- **项目（Project）**：仓库里的 `.claude/settings.json`，进 git、全队共享
- **项目本地（Local）**：`.claude/settings.local.json`，只管自己、不进 git

## 层级冲突时，谁说了算？

四层配置冲突时的优先级从高到低：

**Managed > 命令行参数 > Local > Project > User**

企业托管配置最高、任何人不能覆盖；你的个人全局配置反而是最低的。设计意图很明确：团队成员的个人偏好，不能覆盖公司定的安全底线。

而 permission 规则更严格——不是「高层覆盖低层」，而是**各层合并后统一按 deny → ask → allow 评估**：任何一层写了 deny，其他层的 allow 都救不回来。

**刹车三：Plan Mode**——「先别动手，只出方案。」适合大改动前先对齐思路，确认了再进入执行。

## 把重复动作固化成 Skill 📦

刹车是「拦住不想要的」，skills 是「固化想要的」。

一个 skill 就是一个 markdown 文件，写清楚一套固定流程（部署、代码审查、Q&A 循环……），省得每次重新解释。几个进阶配置：

- **指定模型**：简单任务用便宜快的模型跑（比如 review 用 Sonnet/Haiku），不必事事用大杯
- **`disable-model-invocation: true`**：只许人手动触发（斜杠命令），模型不能自己调
- **`user-invocable: false`**：反过来，只许模型调，人不能手动触发
- **参数化**：`/deploy staging` 这样传参进去

创建也不用手写——用内置的 skill-creator，描述一下想要什么就行。

## 心法：从「写 prompt」升级到「管循环」

课程里有一句值得贴在墙上的话（大意）：

> 遇到问题先别急着自己写代码，先问一句：Claude Code 是不是已经能自动化这件事了？

Prompt engineering 管的是「这一次说什么」；loop engineering 管的是「循环的每一圈按什么规则转」：

- 哪些操作免审（allow）
- 哪些操作必须过我（ask/deny）
- 哪些流程固化成 skill 复用
- 什么时候只规划不动手（plan mode）

**把规则装进循环，而不是把叮嘱塞进 prompt。** 引擎交给模型，刹车握在自己手里。

## 参考资料

- [Building Effective Agents（官方，agent = LLM 在循环中用工具）](https://www.anthropic.com/engineering/building-effective-agents)
- [Agent SDK 四步循环（官方）](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)
- [Permissions 官方文档（deny→ask→allow、层级合并）](https://code.claude.com/docs/en/permissions)
- [Settings 层级（官方）](https://code.claude.com/docs/en/settings)
- [《The Unreasonable Effectiveness of an LLM Agent Loop》（9 行循环）](https://sketch.dev/blog/agent-loop)
- [Thorsten Ball《How to Build an Agent》](https://ampcode.com/notes/how-to-build-an-agent)
