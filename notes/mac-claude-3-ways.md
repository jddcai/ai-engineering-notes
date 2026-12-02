# Mac 用 Claude 的 3 种方式

> 在线阅读：[https://ai-engineering-notes.pages.dev/notes/mac-claude-3-ways/](https://ai-engineering-notes.pages.dev/notes/mac-claude-3-ways/)

![cover](../assets/images/mac-claude-3-ways/cover.webp)

在 Mac 上，Claude 有 **3 种打开方式** 👇
不管你是写文案的、学编程的，还是完全的小白，总有一种适合你。

## 先准备一个 Claude 账号

去官网注册一个账号。套餐速览：

| 套餐    | 价格    | 适合谁                           |
| ------- | ------- | -------------------------------- |
| Free    | $0      | 想先尝尝鲜                       |
| **Pro** | $20/月  | 日常聊天、写文档，绝大多数人够用 |
| Max 5x  | $100/月 | 重度用户、想用 Claude Code       |
| Max 20x | $200/月 | 全天和 AI 一起干活的狠人         |

也可选择使用国产模型的方式。

## 方式一：Claude 桌面 App 🍎

**适合谁**：想直接上手的所有人。

### 安装（30 秒搞定）

1. 打开 [claude.com/download](https://claude.com/download)
2. 下载 Mac 版（需要 macOS 12 及以上）
3. 双击 `.dmg` 安装包，一路下一步
4. 打开 Claude App，登录 Anthropic 账号

> 玩 Homebrew 的可以一行搞定：`brew install --cask claude`

### 好用在哪？

![menubar](../assets/images/mac-claude-3-ways/menubar.webp)

- ⌨️ **全局快捷键**：菜单栏小图标点一下，随时随地呼出
- 📎 **拖拽即用**：截图、PDF、Word 直接拖进对话框
- 🔌 **MCP 加持**：能连接本地文件、Gmail、Calendar，让 Claude 帮你查邮件、定日程
- 📁 **Projects**：把常用资料（合同模板、产品文档）丢进去，长期记住，不用每次重新喂

**一句话总结**：日常 AI 助理这一个就够，告别浏览器卡顿。

## 方式二：VSCode 装 Claude 插件 💻

**适合谁**：想边看内容边问 AI 的人。

### 前置：先装 VSCode

没装的去 [code.visualstudio.com](https://code.visualstudio.com) 下载，下一步下一步就完事了。

![vscode-download](../assets/images/mac-claude-3-ways/vscode-download.webp)

### 安装 Claude 插件

1. 打开 VSCode，左边栏点「扩展」图标（或按 `Cmd + Shift + X`）
2. 搜索 **Claude Code**
3. ⚠️ **认准发布者是 `Anthropic`**（市面上有不少同名山寨，别装错）
4. 点 Install
5. 装好后侧栏会出现 ✨ 图标，点击登录账号即可

![vscode-chat](../assets/images/mac-claude-3-ways/vscode-chat.webp)

### 怎么用？

- **解释代码**：选中一段看不懂的代码 → 让 Claude 解释。
- **改代码**：用大白话描述你想要什么，Claude 直接改文件，给你 diff 看
- **重构 / 加注释 / 写测试**：一键搞定
- 和下面要讲的「终端 Claude Code」是互通的

## 方式三：终端使用 Claude Code 🔥

**适合谁**：想体验最新最完整功能的人。

官网安装命令，一键安装

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

第一次启动

```bash
cd 你想让 Claude 干活的目录
claude
```

首次启动会弹出一个登录链接，浏览器里授权一下就行。

### 新手能干啥？（敲下去就完事的命令）

直接对它说人话👇

- 「**整理一下我桌面上的杂乱文件，按类型分文件夹**」→ 文件管家
- 「**把这个 Excel 转成 Markdown 表格**」→ 格式转换器
- 「**读一下这个 PDF，总结成 5 条要点**」→ 阅读助理
- 「**给我做一个个人简介的网页，放在 Desktop/me 下**」→ 全栈程序员
- 「**帮我把这一堆截图压缩到 500K 以下**」→ 图片处理

是不是很赛博朋克？这才是 AI 真正"动手"的样子。

## 三种方式怎么选？

若没用过 VSCode 和终端，先用 Claude App。
若需要经常查看文件内容，则使用 VSCode 插件。
否则使用 Claude Code 就可以了。

### 进阶

Skills、Subagents、MCP、Hooks……这些进阶玩法能让 Claude Code 更聪明，后面单独出一篇 👀
