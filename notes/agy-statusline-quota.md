# agy 额度别等用完才发现

> 在线阅读：[https://jddcai.com/notes/agy-statusline-quota/](https://jddcai.com/notes/agy-statusline-quota/)

agy 是 Google 出的命令行 AI 编程工具（Antigravity CLI）。我用它跑长任务，好几次跑到一半额度用完了，剩下的活只能等重置。

## 额度要敲命令才看得到

agy 的额度分两档：5 小时一档，一周一档。想看还剩多少，要停下来敲 `/usage`。任务跑着的时候，我很少想起去敲。

agy 支持把输入框下方的状态栏换成自己的脚本。我写了一个，让额度一直显示在那里。

## 一行看懂

![agy 状态栏实拍](../assets/images/agy-statusline-quota/statusline-xhs.webp)

最下面这一行就是状态栏，从左往右：

- **Gemini 4 Neon (Medium)**：当前模型和思考强度。
- **ctx**：上下文窗口用了多少，进度条 + 百分比。对话越长越满，满了就该开新会话。
- **5h:28%**：5 小时额度已经用了 28%。
- **7d:50%**：周额度用了一半。
- **↻2h41m、↻5d3h**：分别还有多久重置。

我最常看的是倒计时：5h 快用完、离重置只剩二十分钟，就先停一会儿，不用切模型。

会话里有了对话后，还会多出一段 `in / out`，是本次会话累计的输入和输出 token。

上图最左边被遮住的一段是网络模式标记，原图如下：

![状态栏原图](../assets/images/agy-statusline-quota/statusline.webp)

脚本用 `ifconfig` 查本机是否有 TUN 虚拟网卡，用 `scutil --proxy` 查系统代理开关，分别显示 `[TUN]`、`[P]`、`[TUN+P]` 或 `[ ]`。TUN 网卡默认按 `198.18.0.1` 识别，不同网络工具的地址不一样，可以用环境变量 `STATUSLINE_TUN_IP` 改成自己的地址。这一段只读本机网络状态，不影响 agy 本身。

## 为什么放心用

状态栏是 agy 官方提供的功能：agent 状态变化时，agy 把当前状态整理成一段 JSON 交给脚本，脚本输出一行文字，agy 把这行文字显示出来。

这个脚本只从这段 JSON 里取几个字段：

- 不读 agy 的本地数据库和会话文件
- 不读登录凭据
- 不联网

官方对脚本也有限制：最多 300 毫秒执行一次，超过 5 秒会被终止，连续失败 30 次就自动停用。所以脚本出错，不会影响 agy 本身的使用。

我不想用读内部数据的插件，怕账号出问题，所以只用官方给的这份数据。

## 怎么装

脚本在 GitHub 仓库 `jddcai/ai-cli-kit`，`statusline/agy` 目录下的 README 写了安装步骤。

仓库地址：https://github.com/jddcai/ai-cli-kit （`statusline/agy` 目录）。配置项的完整说明见官方文档 https://www.antigravity.google/docs/cli/statusline 。

最省事的做法：把这份 README 发给你常用的 AI 编程工具（agy 自己也可以），让它照着装，装完重启 agy。

不想用了，在 agy 里输入 `/statusline reset` 就能恢复原样。

## 想显示别的字段，先看 agy 给了什么

官方文档没有列出所有额度档位，不同账号拿到的字段可能不一样。设置 `AGY_STATUSLINE_DEBUG=1` 后，脚本会把 agy 传进来的原始 JSON 存到 `/tmp/agy-statusline-debug.json`，打开就能看到自己账号有哪些字段。这个文件里有你的邮箱，别直接发给别人。

我也给 Claude Code 写了一份格式相同的，在同一个仓库里，两个工具来回切换时，不用重新适应。

## 参考资料

- [Antigravity CLI 官方文档 Status line](https://www.antigravity.google/docs/cli/statusline)
- [Antigravity CLI 官方文档 /statusline 命令](https://www.antigravity.google/docs/cli/commands/statusline)
- [脚本仓库 jddcai/ai-cli-kit](https://github.com/jddcai/ai-cli-kit)
