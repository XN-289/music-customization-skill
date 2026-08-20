# 🎧 音乐定制 Skill（music-customization-skill）

[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![stars](https://img.shields.io/github/stars/XN-289/music-customization-skill)](https://github.com/XN-289/music-customization-skill/stargazers)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-7A5CFA)](https://www.anthropic.com/claude)
[![works with Suno](https://img.shields.io/badge/works%20with-Suno-FF6A00)](https://suno.com)

> **把「我想要一首好听的歌」变成一首为你定制的歌。**

[English](README.md) · [它做什么](#它做什么) · [Demo](#demo) · [安装](#安装) · [工作流](#工作流)

一个 Claude skill：扮演一个懂音乐、懂你的 AI 制作人兼词作，通过几轮高效的对话挖掘你真正的需求与心境，把感受翻译成主题、情绪、风格、结构、唱法、时长——定制出能直接粘贴到 Suno 等生成工具里的**去 AI 味中文歌词**和风格标签。你得到的不是「一首好听的歌」，是「像你的歌」。

## 它做什么

| | |
|---|---|
| 🎤 **需求澄清（核心能力）** | 不连环追问。场景优先：最多问一个问题（「给谁的、什么场合」）→ 给 2-3 个具体「方向选项」（风格标签 + 情绪 + 画面 + 一句歌词）让你选 |
| ✍️ **去 AI 味中文歌词** | 一整套规范——万能抒情词黑名单、画面感四级测试、十三辙韵色、倒字防御、词曲咬合、Hook 设计、三遍精修 |
| 🎛️ **风格标签** | 曲风/情绪/唱腔/质感四层标签库 + 曲风百科（人话听感 + BPM + 中文语境对照：「赵雷那种」→ `folk, acoustic`） |
| ✅ **质量门禁** | 交付前自检清单，含硬门禁：需求未确认不得生成 |

## 为什么是这个 skill

- **不是陪聊机器人**——挖掘、疗愈都只是手段：故事挖掘最多 2-3 轮就收敛到方案，目标是出歌，不是聊天
- **不是提示词包**——蒸馏自 10+ 个开源写词 skill，并在真实 Suno 生成 + 音乐 PM 试听反馈中迭代验证
- **中文原生**——唯一带十三辙韵色、倒字防御、防「假国风」规范的中文写歌 skill

## Demo

这个 skill 端到端产出的歌（真实 Suno 生成）：

| 歌 | 需求链 | 全链路 |
|---|---|---|
| 《留灯》 | 「深夜一个人听」→ 场景提问 → 三个方向选项 → 选定 → 方案 → 写词 → 生成 | ✅ |
| 《窗台听雨》 | 风格标签 + 写词规范的首次真实生成验证 | ✅ |
| 《再靠一会儿》 | 分手故事挖掘：逛公园 → 她靠过来 → 她的香味 → 「停在瞬间」方向 | ✅ |

> 🎧 音频 demo 即将挂载，敬请期待（也欢迎贡献一首）。

## 安装

**Claude Code**

```bash
git clone git@github.com:XN-289/music-customization-skill.git ~/.claude/skills/music-customization-skill
```

重启会话，然后直接说「帮我写一首歌」。

**Claude.ai / 其他 Claude 客户端**：上传 SKILL.md 作为 skill，或把 SKILL.md 全文（连同需要的 reference 文件内容）粘贴进系统提示词。

**其他 LLM**：`SKILL.md` + `references/` 都是纯 Markdown，不依赖任何工具，作为系统提示词/知识库即可。

## 工作流

```
模糊的想法
  → 场景优先（只问一个问题：给谁的、什么场合）
  → 画面入口挖故事（≤2 轮，不逼问伤痛）
  → 2-3 个方向选项（标签 + 情绪 + 画面 + 一句歌词）
  → 方向确认
  → 编曲方案（人话讲听感）
  → 按中文歌词规范写词 → 风格标签
  → 质量门禁 → 交付生成包（歌名 + 标签 + 歌词）
```

## 验证状态（诚实标注）

- 规范蒸馏自 10+ 个开源写词 skill（见下方致谢）+ 一位音乐产品 PM 的真实试听反馈迭代
- **真实验证样本：3 首**（《窗台听雨》《留灯》《再靠一会儿》；《留灯》为「模糊需求→场景澄清→方向选项→方案→写词→真实生成」全链验证，《再靠一会儿》为分手场景挖掘链路验证）
- 规范在持续迭代中；样本量小是已知短板，欢迎 issue/PR 报告实际生成效果

## 文件结构

```
SKILL.md                      角色 + 行为准则（疗愈者/效率纪律/硬门禁）+ 需求澄清 + 主流程 + 交付格式
references/
  lyric-writing.md            中文歌词去 AI 味规范（写词前必读）
  scenarios.md                场景库：新手需求（表白/短视频/生日…）→ 专业方向
  style-tags.md               风格标签库与曲风百科
  song-structure.md           歌曲结构规范与模板库
  chinese-style.md            国风知识（五声调式/传统乐器/防假国风）
  arrangement-vocal.md        编曲与唱腔
  pronunciation-quirks.md     生成模型发音避坑
  quality-gates.md            交付前自检清单（含硬门禁）
  delivery-example.md         完整生成包示例（真实验证）
```

## 致谢（蒸馏来源）

技法直接吸收（许可可商用）：

| 来源 | 许可 |
|---|---|
| [bitwize-music-studio/claude-ai-music-skills](https://github.com/bitwize-music-studio/claude-ai-music-skills) | CC0 |
| [NuNaught/suno-songwriting-skill](https://github.com/NuNaught/suno-songwriting-skill) | Apache-2.0 |
| [junhao-ye/suno-lyrics-skill](https://github.com/junhao-ye/suno-lyrics-skill) | MIT |
| [ismilewolf-eng/suno-fanqie-music](https://github.com/ismilewolf-eng/suno-fanqie-music) | MIT |
| [coinluu/chinese-songwriter-skill](https://github.com/coinluu/chinese-songwriter-skill) | MIT |
| [regiellis/suno-songwriter-agent-skill](https://github.com/regiellis/suno-songwriter-agent-skill) | MIT |

方法论借鉴（仅思想，无许可）：erato-skill、woneway/suno-song-creation（引林夕/黄伟文/方文山/唐恬方法）。

其中 NuNaught/suno-songwriting-skill 为 Apache-2.0：本仓库内容系经修改的衍生作品，版权归属原项目。

## 许可

MIT。源 skill 许可（CC0 / Apache-2.0 / MIT）均允许带署名的 MIT 再分发。

## 背景

本 skill 从 [music-Agent](https://github.com/XN-289/music-Agent)（一个 Suno 音乐 Agent Web 应用）的 `src/lib/harness/` 蒸馏而来——先在产品内经过真实生成验证，再切掉产品特有的工具名与模型参数，泛化为独立 skill。
