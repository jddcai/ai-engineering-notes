# 我让3个AI画齐白石，GPT画出了兔头猫

> 在线阅读：[https://jddcai.com/notes/ai-ink-cat-goose/](https://jddcai.com/notes/ai-ink-cat-goose/)

<!-- _class: split -->

## 同一句话，3 个 AI

我把齐白石的《墨虾图》原图分别发给 Opus 5.5（Claude）、Gemini 4 Carbon、GPT 6.3 Astra（在 Codex 里用），再配上同一句话：

> 你模仿「墨虾图」的风格，画一张猫和大鹅，正在对视，准备打架的图。模仿的内容里，不需要有印章、题字这些。

![齐白石《墨虾图》原作](../assets/images/ai-ink-cat-goose/qi-baishi-moxia.webp)

## Opus 自己手绘：很抽象

![Opus 写代码手绘的猫鹅对峙，线条简单抽象](../assets/images/ai-ink-cat-goose/opus-handdrawn.webp)

不调用别的工具时，Claude 没有生图能力，只能写一段 Python 代码，一笔一笔拼出一张图，看起来是有点抽象。

## Gemini：偏温和

![Gemini 画的猫鹅对峙：猫趴着，鹅半张翅膀](../assets/images/ai-ink-cat-goose/gemini.webp)

水墨晕染的质感不错，猫和鹅也都像样。

就是少了「一触即发」的感觉，猫的眼神偏呆萌，鹅也不像要扑上来，偏温和了些。

## GPT 6.3 Astra：猫头像兔头

![GPT 6.3 Astra 画的横幅长卷：猫耳细长像兔子，鹅低头探颈](../assets/images/ai-ink-cat-goose/gpt-astra.webp)

淡墨、留白都有《墨虾图》的味道，猫须细长，但耳朵拉得又长又尖，猫头有点像兔头了。

鹅嘴快碰到猫鼻子了，两边更像在互相试探，不像要打架。

## Opus 写提示词，Codex 来画：最凶

![Opus 写提示词、Codex 画的竖幅：鹅张翅俯冲，猫炸毛弓背](../assets/images/ai-ink-cat-goose/opus-codex.webp)

Opus 把我那句话写成提示词，交给 Codex 内置的画图工具来画。

三张生图里只有这张有「马上要打起来」的感觉。

## 反转：最凶的和兔头猫，同一支笔

翻了会话记录才发现，Opus 写提示词的那张和 GPT 那张，用的是同一个画图工具：Codex 内置的 `image_gen`。

收到我那句话后，两个 AI 都先自己扩写一段提示词，再交给画图工具。图片的差别，就出在这段提示词上：

- **Opus 写的**：猫弓背炸毛、尾巴竖起、压低身体；鹅伸长脖子、张开翅膀、张嘴嘶叫。
- **GPT 写的**：一笔成形、极简惜墨、寥寥数笔……最后还自己加了一句「还没打起来，有一点诙谐」。

GPT 写得更细致，笔法也抠得更像原作。但我要的是「准备打架」，它没很好表现出来，反而是加的「诙谐」把火药味冲淡了。

不过 Gemini 的提示词里也写了「剑拔弩张」，出图依然偏温和，说明落笔的模型也有影响。

## 我的做法：一个想，一个画

只试了一次，说明不了谁更强。但个人感觉，不同 AI 得配合起来用：

- **想**：Opus 理解能力强，把我那句大白话翻成提示词，重点抓得很准。
- **画**：再交给 Gemini 或 GPT 这种有生图能力的模型落笔。

下次 AI 出图不对味，先别急着换模型。多半是提示词没抓准：让理解能力强的 AI 写提示词，会画的 AI 来出图。
