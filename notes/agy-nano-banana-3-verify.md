# 我用一张透明图，测出 agy 切了新模型

> 在线阅读：[https://jddcai.com/notes/agy-nano-banana-3-verify/](https://jddcai.com/notes/agy-nano-banana-3-verify/)

## 找不到开关，怎么确认切过去了 🔍

Nano Banana 3 刚发布，官方公告说 Google Antigravity（agy）已集成，但在界面里找不到切换入口。

而 agy 生图走的是内置 `image-generator` 子代理，也无从知晓是用什么模型。

看不到模型名，就测一个**只有新版本才具备**的能力：Nano Banana 3 原生支持输出带 alpha 通道的透明 PNG。

验证分两步，而且**两步都可以直接交给 AI 一次性跑完**：让它生一张原生透明背景 PNG，再让它顺手解码检查图片里的 alpha 通道并给出结论。

## 本地 agy 1.5.27 实测结果 🐱

我今天在本地 `agy 1.5.27` 上按这个思路测了一次，让它画三只趴在彩霞云朵上的水彩风三花猫，并顺手检查透明通道。

![白底与棋盘格底对比](../assets/images/agy-nano-banana-3-verify/calico-cats-compare.webp)

左边是纯白底预览，右边叠在棋盘格底上可以看到真实的透明背景——连周围悬浮的小花朵、星点和猫尾边缘都是干净透明的，没有白边。

很多系统看图软件默认用白底渲染透明 PNG，靠肉眼容易误判成纯白底；让 AI 直接解码 PNG 像素，实测规格为 `1024×1024`、`8-bit RGBA`，完全透明像素（`alpha == 0`）占 63.8%，含半透明抗锯齿边缘占 65.3%，直接实锤已经切到 Nano Banana 3。

（文中配图由本地 agy 内置生图能力生成，左右对比由脚本合成。）

## 一步到位的完整 Prompt 📋

把下面这段直接复制发给 agy，生图和验真它会一并跑完并给你结论：

```text
请帮我验证当前内置 image-generator 是否已经切到 Nano Banana 3：
1. 生成一张原生透明背景的 PNG 图片（需要真实的 alpha 透明通道，不要画棋盘格，不要纯色背景）：日系手绘水彩动漫风格，三只可爱的三花猫依偎在一朵彩霞色蓬松小云朵上，周围点缀几朵悬浮小花和星光，色彩丰富明快，边缘清晰干净。
2. 生成完成后，用终端或 Python 脚本检查该 PNG 的实际通道格式和像素 alpha 值（不要只靠肉眼看图判断），统计 alpha == 0 的透明像素占比。
3. 最后直接告诉我：图片路径、规格、透明像素占比，以及是否确认具备原生透明背景。
```

## 实测边界与避坑提醒 ⚠️

如果跑完上面的 Prompt 还没测出真透明，通常有两种原因：

1. **账号类型差异**：官方页面注明目前面向个人账号用户集成，企业账号可能受管理员策略或灰度开关限制。
2. **发布初期放量节奏**：新模型刚发布还在逐步推送，如果今天测出来还是不透明白底，隔一两天再跑一次就行。

另外注意一个细节：不要只看 `hasAlpha: yes` 就下结论，因为全不透明的 RGBA 图也会返回 `yes`（所有像素 `alpha` 都是 255）。把「统计 `alpha == 0` 像素占比」写进 Prompt 里，让 AI 自己跑完报数，结果最稳。

## 参考资料

- [Google 官方博客 — Nano Banana 3 brings precise creative control to your images](https://blog.google)
- [Google Antigravity 官方页面](https://antigravity.google)
