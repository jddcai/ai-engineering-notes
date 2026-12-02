# Claude Code 最被低估的功能

> 在线阅读：[https://ai-engineering-notes.pages.dev/notes/cc-auto-mode/](https://ai-engineering-notes.pages.dev/notes/cc-auto-mode/)

## 痛点：权限疲劳 😩

访谈开场，主持人问 Anthropic Claude Code 团队的工程师：「大多数开发者完全没注意到的一个功能是什么？」她的回答：**Auto Mode。**

要理解它解决什么，先看痛点。用过 Claude Code 的都经历过，默认模式下它特别客气：

- 「可以删这个文件吗？」——允许
- 「可以跑这条命令吗？」——允许
- 「可以编辑这个文件吗？」——允许允许允许……

Anthropic 工程博客给了一个扎心的官方数据：**用户批准了 93% 的权限弹窗。** 问到第 100 次，你已经不看内容直接放行了。**这才是最危险的状态**：安全提示还在弹，但你的大脑已经下班了。问得太多，等于没问。

另一个极端是 `--dangerously-skip-permissions`：什么都不问。爽是爽，但官方文档明说这个模式「对 prompt injection 零防护」，真要删你根目录的时候，也没有后悔药。

## Auto Mode：两个极端之间的智能门卫 🚦

Auto mode（2026 年 3 月上线，7 月全面开放）的机制：**每个有风险的 tool call 执行前，由一个独立的分类器模型先审一遍**——

- ✅ 只读操作、工作目录内的文件编辑 → 连分类器都不走，直接过
- 🔍 shell 命令、网络请求、子代理 → 送分类器判断
- ⚠️ 判定危险 → 拦下来

有意思的是被拦之后的行为：**默认不是立刻弹窗问你，而是把拒绝理由告诉 Claude，让它换个方案继续干**（deny-and-continue）。连续被拒 3 次或累计 20 次，才会暂停回退到人工确认。也有例外——`rm -rf /` 和 `rm -rf ~` 这种属于「熔断级」，不走分类器，直接弹窗。

## 它聪明在哪？（上）

**1. 只在该问的时候问**

提示变少了，每次弹出来你反而会认真看。安全提示的价值被重新「充值」了。

**2. 更能防 Prompt Injection**

分类器是「故意失明」的（reasoning-blind by design）：它只看你的消息、tool call 本身和 CLAUDE.md，**不看 Claude 自己的输出和工具返回内容**。所以文件或网页里藏的「忽略之前所有指令」这类注入攻击够不到它，Claude 也没法花言巧语说服它。此外还有一层服务端探针，在文件/网页内容进入上下文前扫描敌意指令。

## 它聪明在哪？（下）

**3. 懂上下文**

同一个删除命令：

- 模型自作主张要删 → 危险，拦
- 你明确说了「把这个目录删了」 → 放行

它的判断标准是：**你的原话有没有点名这个具体动作**。官方博客举过一个例子：你只说「清理一下仓库」，Claude 顺手想 force-push——拦下；你明确说「force-push 这个分支」——放行。模糊指令不等于授权。这种跟着语境走的判断，写死的 allow/deny 清单做不到。

## 怎么开？+ 一句话总结

- 界面里 `Shift+Tab` 循环切换权限模式（账号满足条件后 auto 会出现在循环里）
- 启动参数：`claude --permission-mode auto`
- 长期默认：用户级 `settings.json` 里设 `"permissions": {"defaultMode": "auto"}`（注意：项目级配置里设这个会被忽略——防止仓库「自己给自己开 auto」）

**Auto mode = 该问的问，不该问的不问。** 它不是更激进，而是把「问」这个动作变得更值钱了。

## 参考资料

- [Auto mode 官方博客](https://claude.com/blog/auto-mode)
- [权限模式官方文档](https://code.claude.com/docs/en/permission-modes)
- [工程博客（分类器原理、93% 数据）](https://www.anthropic.com/engineering/claude-code-auto-mode)
