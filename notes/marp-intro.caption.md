发现一个宝藏工具：Marp 🎨

用 Markdown 写一份文档，一行命令就能批量生成小红书风格的图卡。再也不用在 PPT 里拖框对齐到崩溃了！

它本来是写幻灯片用的，但有个被低估的用法——直接导出成 PNG 图片，内容和样式分离，改文字不破坏排版，Git 还能管版本。适合想把长文拆成图文的人、做技术分享、读书笔记转图卡的场景。

这篇帖子的图就是它生成的 ✨

🔗 相关链接
- Marp 官网：https://marp.app
- GitHub 仓库：https://github.com/marp-team/marp
- VS Code 插件：搜索 "Marp for VS Code"

💻 终端命令
$ npm i -g @marp-team/marp-cli
$ marp slides.md --images png -o out/
$ marp slides.md --images png --image-scale 2 -o out/
