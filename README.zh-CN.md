# 🎧 音乐定制 Skill（music-customization-skill）

[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![stars](https://img.shields.io/github/stars/XN-289/music-customization-skill)](https://github.com/XN-289/music-customization-skill/stargazers)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-7A5CFA)](https://www.anthropic.com/claude)
[![works with Suno](https://img.shields.io/badge/works%20with-Suno-FF6A00)](https://suno.com)

> **把「做个哈基米」「想要好听的」「给游戏做个 BGM」变成你真正想要的那首歌。**

[English](README.md) · [它做什么](#它做什么) · [Demo](#demo) · [安装](#安装) · [工作流](#工作流)

一个 Claude skill：先把你用自然语言有限表达的想法结构化成 Music Brief（做什么用、给谁、怎样算成功、必须出现什么、什么格式），再和 AI 制作人兼词作探讨 2-3 个真正不同的方向，最终交付能直接粘贴到 Suno 的歌词/纯音乐脚本、Style、Exclude 建议和迭代路径。它不预设你要抒情、治愈或深刻，也不枚举你的需求：哈基米、brainrot、品牌 jingle、学习 BGM、实验音景，以及还没被命名的一类用法，都通过同一个开放意图建模流程处理。

## 它做什么

| | |
|---|---|
| 🧭 **意图结构化（核心能力）** | 把「用户明说 / 我的推断 / 还没确认」分开，优先问用途和成功标准，不默认追问情绪 |
| 🎭 **开放意图建模** | 常见模式（叙事、梗歌、搞笑、角色、品牌、短视频、功能音乐、纯音乐、实验等）只作参考；表外需求会现场定义 intent profile 和验收标准，不硬套近邻类别 |
| ✍️ **去 AI 味中文歌词** | 叙事/情绪歌保留完整工艺：万能抒情词黑名单、画面感测试、十三辙韵色、倒字防御、词曲咬合、Hook 设计；梗歌和功能音乐不会被强行「升华」 |
| 🎛️ **Suno 控制面** | 短标签 + 自然语言 Style，可选 Exclude Styles、滑块建议、首轮试听清单和编辑/重生决策表 |
| ✅ **intent 专属质量门禁** | 需求未确认不得生成；按本次成功标准验收，而不是全按流行抒情歌打分 |

## 为什么是这个 skill

- **不是默认疗愈师**——故事挖掘只服务叙事/情绪模式；梗歌先做 hook 和二创接口，BGM 先做使用场景和注意力层级
- **不是陪聊机器人**——澄清最多 2-3 轮就收敛到方案，目标是出作品，不是聊天
- **不是提示词包**——蒸馏自 10+ 个开源写词 skill，并在真实 Suno 生成 + 音乐 PM 试听反馈中迭代验证
- **中文原生**——唯一带十三辙韵色、倒字防御、防「假国风」规范的中文写歌 skill

## Demo

以下为旧版叙事链路产出的真实 Suno 生成样本（v3 开放意图建模尚未纳入回归）：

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
自然语言想法
  → Music Brief（intent profile / 用途 / 成功标准 / 主题 / 格式 / 约束）
  → 必要时只问一个最高杠杆问题
  → 2-3 个真正不同的创作方向
  → 确认 intent 与 hook 机制
  → 按 intent profile 写歌词或纯音乐脚本
  → 构建 Style（可选 Exclude / 滑块建议）
  → intent 专属质量门禁
  → 可粘贴生成包 + Suno 迭代路径
```

## 验证状态（诚实标注）

- 规范蒸馏自 10+ 个开源写词 skill（见下方致谢）+ 一位音乐产品 PM 的真实试听反馈迭代
- **零额度行为评测**：`evals/cases.md` 覆盖开放意图建模、有限澄清、冲突处理、音频诚实边界、版权安全和付费生成安全，不消耗 Suno 额度
- **真实验证样本：3 首**（《窗台听雨》《留灯》《再靠一会儿》；《留灯》为「模糊需求→场景澄清→方向选项→方案→写词→真实生成」全链验证，《再靠一会儿》为分手场景挖掘链路验证）
- **验证边界**：3 个真实样本均来自 v3 之前的叙事/抒情链路；`evals/generation-log.md` 已准备好记录回归，但 v3 开放意图建模、哈基米案例、品牌 jingle、功能性音乐模式与 Suno 编辑策略尚未做真实生成回归
- 规范在持续迭代中；样本量小是已知短板，欢迎 issue/PR 报告实际生成效果

## 文件结构

```
SKILL.md                      角色 + 意图结构化 + 方向探讨 + 硬门禁 + 主流程 + 交付格式
references/
  intent-lanes.md             Music Brief、开放 intent profile、常见模式参考
  lyric-writing.md            中文歌词去 AI 味规范（写词前必读）
  scenarios.md                场景库：新手需求（表白/短视频/生日…）→ 专业方向
  style-tags.md               Style 标签库、自然语言 Style、Exclude 与滑块
  song-structure.md           歌曲结构规范与模板库
  chinese-style.md            国风知识（五声调式/传统乐器/防假国风）
  arrangement-vocal.md        编曲与唱腔
  pronunciation-quirks.md     生成模型发音避坑
  quality-gates.md            交付前自检清单（含硬门禁）
  delivery-example.md         生成包示例（叙事真实验证 + 梗歌示意稿）
  suno-generation.md          Suno 控制面、首轮试听与编辑/重生策略
  suno-tools.md               可选 Suno MCP/API 执行层（桩）
evals/
  cases.md                    零额度行为评测用例与全局不变量
  generation-log.md           用户确认后的 Suno 真实生成回归模板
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
