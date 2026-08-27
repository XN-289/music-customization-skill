# 歌曲结构规范与模板库

结构先服务用途，不服务「完整流行歌」的惯性感。用户要 15 秒梗 hook、品牌 jingle、循环 BGM 或声音小样时，不要硬塞标准流行结构。

## 结构标记

用英文方括号标记，生成模型逐字演唱这些标记之间的歌词：

```
[Intro] [Verse 1] [Pre-Chorus] [Chorus] [Verse 2] [Chorus] [Bridge] [Outro]
```

- 叙事/流行歌副歌通常重复出现；梗歌/短视频可以 hook 重复替代完整副歌
- 主歌叙事、副歌抒情/爆发、桥段转折是流行歌的段落功能；梗歌的段落功能可以是「规则、包袱、重复、反差、收束」
- 前奏/尾奏标记可省略（模型自动处理）

## 篇幅与节奏

- 主歌 4-8 行、副歌 4-6 行；整首控制在 2-4 分钟（中文歌词约 150-350 字）
- 中文歌词每行 7-13 字，相邻行长度差 ≤2 字（见《中文歌词规范》第五节）
- 押韵按《中文歌词规范》第五节执行：主歌隔行押、副歌句句押、桥段必换韵
- 数字写全拼（"twenty" 而非 "20"）；缩写展开

## Hook 原则（副歌记忆点）

Hook 设计（位置/长度/语义类型）见《中文歌词规范》第四节。此处只补生成友好约束：

- 叙事/抒情歌禁止无意义占位符，用具体意象而不是抽象形容词
- 梗歌/儿歌感/戏谑歌中，`la la la`、拟声词、空耳词、无意义音节可以是核心资产，但必须有节奏形状和重复设计
- 声音小样的核心 hook 可以是音效、口播或突然停止，而不是歌词

## 结构模板库（按风格/场景/intent 选模板）

| 模板 | 结构 | 适用 |
|---|---|---|
| 标准流行 | Verse 1 → Pre-Chorus → Chorus → Verse 2 → Chorus → Bridge → Chorus | 默认选择；3-4 分钟主流歌曲 |
| Hook 前置 | Chorus（hook 直接开场）→ Verse 1 → Chorus → Verse 2 → Chorus | 短视频/抖音神曲；Hook 前 3 秒进 |
| 叙事民谣 | Verse 1 → Verse 2 → Chorus → Verse 3 → Chorus → Outro | 讲故事型歌词；主歌是主角 |
| 说唱 | Intro（beat）→ Verse 1 → Hook → Verse 2 → Hook → Bridge → Hook×2 | hip hop / trap；hook 8 小节、verse 16 小节 |
| 电子舞曲 | Intro → Build-up → Drop → Break → Build-up → Drop → Outro | EDM/house；drop 段无词或口号短句 |
| 梗歌/哈基米 | Intro（荒诞宣言）→ Hook → Verse（2-3 句规则）→ Hook → Bridge（反差人格）→ Final Hook → End | 短视频梗、群体玩梗、角色/社区暗号 |
| 15 秒病毒 hook | Hook → Breakdown → Hook → Hard Stop | 短视频挑战、表情包音源、直播互动 |
| 品牌/jingle | Hook（品牌词/卖点）→ 2-4 句说明 → Hook → End | 15-45 秒广告、门店、活动、发布会 |
| 声音小样 | Sound Effect/Speech → Rhythmic Hit → Tagline → Hard Stop | 开场、转场、整蛊、通知、stinger |
| 功能循环 | Intro → Stable Groove → Light Variation → Loop Point / Fade | 学习、工作、直播垫底、游戏循环 |
| 纯音乐 | 无歌词，风格+质感标签驱动 | instrumental 场景（配乐/学习/氛围） |
| 国风 | 起承转合（见国风知识） | 古风/仙侠场景 |
| 自定义结构 | 从用途、使用动作、成功测试和声音资产现场派生 | 参考表外的罕见需求、多阶段音频、交互或场景化声音 |

**模板选择规则**：
- 用户明确时长（15/30/60 秒）→ 用场景库的短视频结构，不用标准模板
- 风格自带结构（说唱/电子/国风）→ 按风格模板，不硬套流行模板
- 用户没要求且 intent 是叙事/情绪/常规听感 → 标准流行模板
- intent 是梗歌、jingle、功能音乐、声音小样 → 按对应常见模板优先，不默认完整流行
- 需求不在表内 → 先设计自定义结构和验收点，不硬套近邻模板

**说唱模板细节**：hook 8 小节、verse 16 小节；按 flow 断行（一口气一行）；韵脚落在每行末尾重音节；hook 逐字重复。

## 生成器标记补充

- `[End]` 或 `[Hard Stop]`：社区常用来抑制额外段落，适合梗歌、jingle、声音小样
- `[Breakdown]`：抽掉部分编制，制造「突然安静再爆发」的玩梗空间
- `[Call and Response]`、短括号回应：适合群体喊句，但不宜每行都加
- `[Loop Point]`：功能循环的实验性标记；精确循环通常仍需 Crop/Trim
- `[Instrumental Break]`：适合角色主题、游戏/影视感、纯音乐推进；一首歌不要堆多个 solo
