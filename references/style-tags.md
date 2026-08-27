# 风格标签库

Style 是生产蓝图，不是形容词堆。优先用 2-6 个英文短标签，按「曲风 → 情绪/功能 → 唱腔 → 质感」组合；需要精细控制或稀有组合时，用一段自然语言描述听感和发展。

## 短标签格式

```text
dreamy pop, female vocals, lofi            （梦幻流行、女声、低保真质感）
upbeat rock, male vocals, energetic        （明快摇滚、男声、有干劲）
sad ballad, piano, cinematic               （悲伤抒情、钢琴、电影感）
lo-fi hip hop, chill, rap                  （低保真嘻哈、松弛、说唱）
EDM, euphoric, female vocals, festival     （电子舞曲、亢奋、女声、音乐节感）
playful novelty pop, toy piano, group chant （梗歌、玩具钢琴、群体喊唱）
```

## 曲风（genre）

pop · rock · hip hop · R&B · folk · country · jazz · blues · soul · funk · gospel · punk · metal · indie · ballad · electronic / EDM / house · techno · trance · lo-fi · dream pop · synthwave · ambient · classical · acoustic · novelty song · hyperpop · chiptune · cartoon music · musical theater · circus waltz

## 情绪与功能（mood / function）

upbeat · dreamy · melancholic · energetic · calm · romantic · nostalgic · epic · dark · playful · silly · absurd · bittersweet · euphoric · chill · aggressive · tender · hypnotic · repetitive · steady focus · driving workout

## 唱腔（vocal）

female vocals · male vocals · child vocals · duet · choir · rap · whisper vocals · falsetto · operatic · spoken word · group chant · call and response · cartoon vocals · deadpan narration · instrumental（纯音乐时用，并去掉人声类标签）

## 质感与时代（texture）

lofi · vintage · acoustic · electronic · cinematic · bedroom pop · trap · indie · retro · modern · minimalist · orchestral · toy piano · music box · 8-bit · glitch · sound design · toy box · crunchy drums · sticky bassline

## 选择原则

1. **互不矛盾**：不要同时出现风格冲突的标签（如 lullaby 和 aggressive metal），除非用户明确要反差并由自然语言说明结构
2. **足够具体**：选到能想象出听感为止；拿不准时宁可少而准
3. **服务于意图**：先定 intent profile 和成功标准，再配曲风。梗歌可以怪，功能音乐可以稳定，品牌歌必须清楚
4. **少而准**：短标签首轮通常 2-6 个；每增加一个标签都要有明确职责

## 自然语言 Style（V4.5+ 详细格式）

当短标签无法表达动态、结构、编制反差或稀有审美时，用一段 60-120 词的自然语言。写法顺序：核心曲风与速度 → 律动/编制 → 人声与表演 → 动态发展 → 质感与混音。

```text
A playful novelty pop track at 128 BPM with toy piano, cartoon synths, punchy
claps, and a sticky bassline. The lead vocal is bright and teasing, backed by
group chant responses. The verse feels like a mock serious meeting; the chorus
becomes a playground chant with high repetition and clear spaces for
call-and-response. Keep the mix bright, crisp, and slightly absurd.
```

规则：

1. 一段里只保留一个主曲风，最多一个子风格或明确反差
2. 描述可以听见的要素，不用「最好听」「高质量」「大师级」
3. 梗歌/实验歌可写荒诞编制；功能音乐写稳定性和注意力层级
4. 需要精确控制时才使用长格式；首轮通常短标签更稳

## Exclude Styles

只排除会真实破坏方向的元素：

```text
screaming vocals, heavy metal, slow ballad
```

使用原则：

- Style 已经正向写清楚时，Exclude 可省略
- 不写负面词墙；每项都必须能对应一次真实失败或明确风险
- 常用于排除错误人声、过重曲风、无关乐器、慢歌化

## Creative Sliders

- **Weirdness**：安全到混乱。梗歌、荒诞歌、实验歌可尝试调高；叙事定制和品牌歌通常保守。
- **Style Influence**：松到强。需要严格贴近 Style 时调强；希望模型自由发挥 hook 时可适度放松。
- **Audio Influence**（有参考音频时）：只用于用户授权素材，不用于复刻第三方作品。

滑块是实验变量，不是玄学开关。每轮只改一个，并记录结果。

## 质感原则（控制「不自然的电音」）

**电子本身是正常元素，不回避**。要避免的是「不自然的电音」：廉价合成器预设感、塑料质感、生硬 autotune、过量 EDM 鼓组。

- 电子元素要自然化：warm analog synth、vintage synth、retro synth、soft synth pads
- 电子 + 有机融合优先：synth + live drums、electronic + acoustic guitar、synth + piano
- 避免裸露硬电子组合：raw EDM、big room、hard trap（除非用户明确要舞曲/蹦迪感）
- 若用户只说「流行」，默认理解为乐队编制流行（live band, pop）；用户提到电子/合成器/复古时再用电子元素并自然化

## 常见 intent 起手词表

下表只是加速器。罕见需求先从用途、成功测试和声音画面反推 Style，再借用表中词汇；不要为了使用某个熟悉的模式而改变用户目标。

| 常见模式 | 起手方向 |
|---|---|
| 叙事/情绪 | acoustic ballad, piano, intimate vocals, warm / city pop, nostalgic, live band |
| 哈基米/梗歌 | playful novelty pop, toy piano, group chant, bouncy / hyperpop, glitch, cartoon synths |
| 搞笑/荒诞 | musical theater, deadpan narration, comic brass / silly pop, quirky drums |
| 角色/战歌 | epic orchestral, choir, driving percussion / chiptune, heroic lead melody |
| 品牌/jingle | catchy jingle, bright vocals, clean mix, upbeat |
| 短视频 | hook-first pop, punchy drums, catchy, short intro |
| 学习/工作 | lo-fi, steady focus, instrumental, warm chords |
| 运动 | driving workout, four-on-the-floor, energetic, punchy drums |
| 直播开场 | funky, confident hip hop, clean mix, short intro |
| 睡眠/氛围 | ambient, slow pads, no drums, calm, instrumental |
