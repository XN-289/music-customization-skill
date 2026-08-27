# Suno 生成与迭代

本文件是工具无关的创作指导。实际调用 Suno MCP/API 时，先读《Suno 执行层》；没有工具时，输出可粘贴生成包即可。

## 证据分级

- **官方**：Suno Help 明确说明的功能或控制面。
- **社区经验**：大量创作者有效，但非官方保证；把它当默认策略，不当硬规则。
- **实验建议**：值得 A/B 测试的做法，结果可能随模型、曲风、语言变化。

## 控制面分工

| 控制面 | 放什么 | 官方/社区 | 注意 |
|---|---|---|---|
| Style | 稳定生产蓝图：曲风、子风格、速度、情绪、编制、人声、制作质感、动态 | 官方支持短标签和 V4.5+ 更详细自然语言说明 | 先少而准；不要堆冲突曲风 |
| Lyrics | 演唱脚本：结构标记、歌词、表演/段落变化、短括号和声或 ad-lib | 官方支持自定义歌词；V4.5+ 对歌词框内语境理解更好 | 稳定编曲放 Style，瞬时变化放 Lyrics |
| Exclude Styles | 明确不想要的元素、乐器、人声或曲风漂移 | 官方功能 | 只列会破坏方向的少数项，不写负面词墙 |
| Creative Sliders | Weirdness、Style Influence；有音频上传时还有 Audio Influence | 官方功能 | 梗歌/实验可提高 Weirdness；精确定制可提高 Style Influence |
| Edit 工具 | Extend、Replace Section、Crop/Trim、Cover/Remix、Remaster、Stems 等 | 官方功能名随版本/套餐变化 | 先诊断，再选最小改动 |

官方参考：[Custom Mode 与自定义歌词](https://help.suno.com/en/articles/2415873)、[V4.5 详细 Style 指令](https://help.suno.com/en/articles/5782849)、[歌词框指令处理](https://help.suno.com/en/articles/5782977)、[Exclude Styles](https://help.suno.com/en/articles/3161921)、[Creative Sliders](https://help.suno.com/en/articles/6141377)、[音乐词汇表](https://help.suno.com/en/articles/9010177)。

## Style 写法

### 短标签版

适合第一轮、曲风边界清楚的需求：

```text
playful novelty pop, toy piano, group chant, bouncy 128 BPM, bright female vocals
```

### 自然语言版

适合精细控制或稀有组合：

```text
A playful novelty pop track with a bouncy 128 BPM groove, toy piano, cartoon synths, punchy claps, and group chant vocals. The chorus feels like a playground chant, with clear spaces for call-and-response and a short repeated nonsense hook. Bright, crisp, slightly absurd, but cleanly mixed.
```

自然语言版建议覆盖：核心曲风、速度/律动、编制、人声、动态、空间/质感、结构意图。仍要克制：一段能想象听感的描述，胜过三段形容词。

### Exclude

只在负面元素会真实破坏结果时使用：

```text
screaming vocals, heavy metal, slow ballad
```

如果 Style 已经写 `gentle acoustic lullaby`，不必再排除 `metal`。过多负面词会把模型注意力耗在不该出现的东西上。

## Lyrics 脚本

- 英文方括号结构标记放独立行：`[Verse 1]`、`[Pre-Chorus]`、`[Chorus]`、`[Bridge]`、`[Outro]`。
- 短括号内容常被处理为和声、回应或 ad-lib，如 `(yeah)`、`(hā-jī-mǐ)`；这是社区经验，不是保证。
- 括号宜短，放在需要回应的位置；长括号可能被唱成主句。
- `[Instrumental Break]`、`[Drum Break]`、`[Guitar Solo]` 可控制器乐段，但一首 2-4 分钟歌里不宜堆太多。
- `[End]` 是社区常用的停止额外生成方式；模型仍多生成段落时可尝试。
- 纯音乐不写人声歌词，可用结构化声音脚本描述段落、织体、动态和结束方式。

## 首轮生成策略

1. 先确认 intent profile、hook、人声、格式和禁区。
2. Style 和 Lyrics 保持同一世界观：一个管乐队/制作，一个管演唱脚本。
3. 首轮只判断核心，不听小瑕疵：
   - 人声角色是否符合；
   - 律动/groove 是否让人想动或想重复；
   - hook 是否成立；
   - 咬字是否清楚；
   - 结构是否符合用途。
4. 核心不对，不要 Extend。换一个明确变量重新生成。
5. 核心对，只剩局部问题，用编辑工具做最小修复。

## 迭代决策表

| 用户反馈 | 优先动作 | 修改什么 |
|---|---|---|
| 整体曲风/世界观不对 | 新生成或 Cover/Remix | 重写 Style，一次只改 1-2 个核心变量 |
| 人声不对 | 新生成 | 换人声描述，删掉冲突词；必要时调 Style Influence |
| 律动不对 | 新生成 | 调 BPM、鼓组、groove、低音描述 |
| hook 不行 | 新生成或重写核心段 | 缩短 hook、改音节、增加空间、明确重复 |
| 某一段弱 | Replace Section | 只重写该段，保持音节形状和段落长度 |
| 结尾太早/多余 | Extend 或 `[End]` | 补新段落或给停止信号 |
| 需要精确时长/循环 | Crop/Trim | 先选稳定段落，再处理首尾 |
| 同词换风格 | Cover/Remix | 只换 Style，歌词结构少动 |
| 音质旧/糊但喜欢 | Remaster | 期待音质提升，不期待主题大改 |
| 要后期/替换乐器 | Stems | 导出分轨给 DAW，不承诺具体分轨质量 |

社区经验：两轮之间只改 1-3 个变量，并记录改动。把 Style、歌词、结构、滑块同时全改，会无法知道是哪一步带来了进步。

## 按常见 intent 的第一轮建议

| 常见模式 | 首轮听什么 | 常见修复 |
|---|---|---|
| 叙事/情绪 | 人声可信度、主歌咬字、副歌能否唱 | 简化长句，换具体画面，降低抒情词密度 |
| 梗歌/哈基米 | hook 音节、反应、重复是否上头 | 缩短 hook，加 response，提高重复，调 Weirdness |
| 搞笑/荒诞 | 表演人格和 punchline 是否清楚 | 减少解释，用角色/音色/编制制造反差 |
| 角色/同人 | 是否一听可识别 | 用特征词和主题动作替代设定罗列 |
| 品牌/jingle | 品牌名和卖点是否清楚 | 缩短结构，品牌词进 hook，删次要卖点 |
| 短视频 | 前 3 秒和结尾 | hook 前置，Crop 成精确长度，留循环点 |
| 功能音乐 | 是否稳定、不抢戏 | 降人声或改 instrumental，减少突变 |
| 纯音乐 | 结构与动态 | 用段落脚本控制推进，避免无关旋律 |
| 声音小样 | 起止是否干净 | 缩短结构，明确 sound effect 和 stop |
| 实验 | 失控是否可控 | 提高 Weirdness 或简化指令，保留一个审美锚点 |
| 自定义/罕见需求 | 是否通过用户定义的成功测试 | 回到 intent profile 修改变量，不套近邻模式 |

## 诚实反馈格式

用户试听后，引导用五类信息反馈：

```text
整体：喜欢/不喜欢什么
人声：性别、质感、情绪、咬字
律动：速度、鼓、是否想动
hook：哪一句记得住/想删
结构：前奏、段落、结尾、时长
```

收到反馈后先判断是 Style 问题、Lyrics 问题还是编辑问题，再给一个最小改动方案。不要把每次反馈都变成全盘重写。
