# 🎧 Music Customization Skill

[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![stars](https://img.shields.io/github/stars/XN-289/music-customization-skill)](https://github.com/XN-289/music-customization-skill/stargazers)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-7A5CFA)](https://www.anthropic.com/claude)
[![works with Suno](https://img.shields.io/badge/works%20with-Suno-FF6A00)](https://suno.com)

> **Turn limited words like "make it catchy" into the song you actually meant.**
> A Claude skill that structures natural-language intent, explores creative directions with you, then delivers a complete song package: lyrics or instrumental script, Suno-ready Style/Exclude prompts, quality gates, and iteration notes. Intent is modeled as an open set: known patterns are references, not boundaries.

[中文文档](README.zh-CN.md) · [What it does](#what-it-does) · [Demo](#demo) · [Install](#install) · [How it works](#how-it-works)

---

## What it does

| | |
|---|---|
| 🧭 **Intent structuring** | Separates what the user said, what the agent inferred, and what still matters. Purpose-first questioning instead of assuming the user wants an emotional ballad |
| 🎭 **Open intent modeling** | Known patterns (narrative, meme, comedy, character, brand, short video, functional, instrumental, experiment, and so on) are accelerators; unseen needs get a bespoke intent profile and success test instead of being forced into the nearest category |
| ✍️ **Chinese lyrics, human-grade** | For narrative and emotional songs: clichéd-word blacklist, imagery tests, 13-rhyme color table, tone-vs-melody defense, lyric-melody alignment, and 3-pass polishing. Meme, utility, and bespoke intents get fit-for-purpose standards instead of forced depth |
| 🎛️ **Suno-ready controls** | Short tags plus detailed natural-language Style prompts, optional Exclude Styles, slider guidance, and a first-listen/iteration decision table |
| ✅ **Intent-specific quality gates** | A hard requirement gate plus acceptance criteria derived from the user's stated use and success test |

## Why this skill

- **Not a therapist by default** — story mining is reserved for narrative/emotional work. Meme songs start from hook playability and remixability; BGM starts from use case and attention.
- **Not a chatbot** — clarification caps at 2-3 turns and always moves toward a concrete song plan.
- **Not a prompt pack** — distilled from 10+ open-source songwriting skills **and** validated on real Suno generations with a music PM's listening feedback.
- **Chinese-native** — the only skill with 十三辙 rhyme colors, tone-melody clash defense, and 假国风 (fake guofeng) avoidance.

## Demo

Real Suno-generation samples from the pre-v3 narrative workflow (v3 open intent modeling is not yet covered):

| Song | The brief | Full chain |
|---|---|---|
| 《留灯》 | "深夜一个人听" → scenario question → 3 direction options → chosen → plan → lyrics → generation | ✅ |
| 《窗台听雨》 | style-tag + lyric-spec validation (first real sample) | ✅ |
| 《再靠一会儿》 | breakup story mining: park scene → her leaning on him → her scent → "stop at that moment" direction | ✅ |

> 🎧 Audio demos will be attached here — stay tuned (or contribute one!).

## Install

**Claude Code**

```bash
git clone git@github.com:XN-289/music-customization-skill.git ~/.claude/skills/music-customization-skill
```

Restart the session, then just say 「帮我写一首歌」 / "I want a song about…"

**Claude.ai / other Claude clients** — upload `SKILL.md` as a skill, or paste `SKILL.md` (plus any needed reference files) into the system prompt.

**Other LLMs** — everything is plain Markdown with no tool dependencies; use `SKILL.md` + `references/` as a system prompt or knowledge base.

## How it works

```
natural-language idea
  → Music Brief (intent profile / use / success / subject / format / constraints)
  → one high-leverage question if needed
  → 2-3 genuinely different creative directions
  → confirmed intent and hook mechanism
  → intent-specific lyrics or instrumental script
  → Style (+ optional Exclude / slider guidance)
  → intent-specific quality gates
  → paste-ready package + Suno iteration notes
```

## Validation status (honest)

- Distilled from 10+ open-source songwriting skills (see credits) + iterated on a music PM's real listening feedback.
- **No-cost behavior eval**: `evals/cases.md` checks open intent modeling, bounded clarification, conflict handling, honest audio boundaries, copyright safety, and paid-generation safety without using Suno credits.
- **3 real-generation samples** so far; the sample size is a known weakness — issues/PRs reporting real generation results are very welcome.
- **Validation boundary**: all 3 samples are from the pre-v3 narrative/emotional workflow. `evals/generation-log.md` is ready for regression records, but v3 open intent modeling, the Hachimi case, brand-jingle and functional-music patterns, and Suno editing strategies have not yet been regression-tested with real generations.

## Structure

```
SKILL.md                      role + intent structuring + creative exploration + hard gate + workflow
references/
  intent-lanes.md             Music Brief, open intent profiles, common-pattern references
  lyric-writing.md            Chinese de-AI-flavor lyric spec (read before writing any lyrics)
  scenarios.md                scenario library: novice needs → pro directions
  style-tags.md               Style tags, natural-language Style, Exclude Styles, sliders
  song-structure.md           structure specs + templates (rap / EDM / hook-first)
  chinese-style.md            guofeng: pentatonic modes / instruments / anti-fake-guofeng
  arrangement-vocal.md        arrangement & vocal knowledge
  pronunciation-quirks.md     generator pronunciation pitfalls
  quality-gates.md            pre-delivery checklist (incl. hard gate)
  delivery-example.md         deliverable examples (validated narrative + illustrative meme)
  suno-generation.md          Suno control surfaces, first-listen checklist, edit-vs-reroll strategy
  suno-tools.md               optional execution adapter for Suno MCP/API environments
evals/
  cases.md                    no-cost behavior eval cases and global invariants
  generation-log.md           regression template for real, user-confirmed Suno generations
```

## Credits (distilled from)

| Source | License |
|---|---|
| [bitwize-music-studio/claude-ai-music-skills](https://github.com/bitwize-music-studio/claude-ai-music-skills) | CC0 |
| [NuNaught/suno-songwriting-skill](https://github.com/NuNaught/suno-songwriting-skill) | Apache-2.0 |
| [junhao-ye/suno-lyrics-skill](https://github.com/junhao-ye/suno-lyrics-skill) | MIT |
| [ismilewolf-eng/suno-fanqie-music](https://github.com/ismilewolf-eng/suno-fanqie-music) | MIT |
| [coinluu/chinese-songwriter-skill](https://github.com/coinluu/chinese-songwriter-skill) | MIT |
| [regiellis/suno-songwriter-agent-skill](https://github.com/regiellis/suno-songwriter-agent-skill) | MIT |

Methodology (ideas only, no license): erato-skill, woneway/suno-song-creation (methods of 林夕 / 黄伟文 / 方文山 / 唐恬).

The NuNaught source is Apache-2.0: this repository is a modified derivative work; copyright remains with the original project.

## License

[MIT](LICENSE). All source licenses (CC0 / Apache-2.0 / MIT) permit redistribution with attribution.

## Background

Distilled from the harness layer (`src/lib/harness/`) of [music-Agent](https://github.com/XN-289/music-Agent), a Suno music agent web app — validated against real generations in-product first, then generalized into this standalone skill.
