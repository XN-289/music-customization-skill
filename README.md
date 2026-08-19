# 🎧 音乐定制 Skill（music-customization-skill）

一个 Claude skill：把「我想要一首好听的歌」变成**一首为你定制的歌**。

大多数人对写歌的需求只有一种模糊的感受。这个 skill 扮演一个懂音乐、懂你的 AI 制作人兼词作，通过几轮高效的对话挖掘你真正的需求与心境，把感受翻译成主题、情绪、风格、结构、唱法、时长——定制出能直接粘贴到 Suno 等生成工具里的**去 AI 味中文歌词**和风格标签。你得到的不是「一首好听的歌」，是「像你的歌」。

## 它做什么

- **需求澄清（核心能力）**：不连环追问，而是给 2-3 个具体的「方向选项」（风格 + 情绪 + 画面 + 一句歌词）让你选——「我想要一首好听的歌」→ 一个明确的创作方案
- **写中文歌词**：一整套去「AI 味」规范——万能抒情词黑名单、画面感四级测试、十三辙韵色、倒字防御、词曲咬合、Hook 设计、三遍精修
- **选风格标签**：曲风/情绪/唱腔/质感四层标签库，含「不自然电音」治理原则
- **交付前自检**：质量门禁清单，确保交付物可直接粘贴进生成工具

## 验证状态（诚实标注）

- 规范蒸馏自 10+ 个开源写词 skill（见下方致谢）+ 一位音乐产品 PM 的真实试听反馈迭代
- **真实验证样本：2 首**（《窗台听雨》《留灯》，后者为「模糊需求→场景澄清→方向选项→方案→写词→真实生成」全链验证）
- 规范在持续迭代中；样本量小是已知短板，欢迎 issue/PR 报告实际生成效果

## 安装

**Claude Code**：把 `music-customization-skill/` 目录放进 `~/.claude/skills/`（或项目的 `.claude/skills/`），重启会话即可用。

**Claude.ai / 其他 Claude 客户端**：上传 SKILL.md 作为 skill，或把 SKILL.md 全文（连同需要的 reference 文件内容）粘贴进系统提示词。

**其他 LLM**：`SKILL.md` + `references/` 都是纯 Markdown，把正文（连同需要的 reference）作为系统提示词/知识库即可，不依赖任何工具。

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
