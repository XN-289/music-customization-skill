# 🎧 Music Customization Skill

[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![stars](https://img.shields.io/github/stars/XN-289/music-customization-skill)](https://github.com/XN-289/music-customization-skill/stargazers)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-7A5CFA)](https://www.anthropic.com/claude)
[![works with Suno](https://img.shields.io/badge/works%20with-Suno-FF6A00)](https://suno.com)

> **Turn "I want a good song" into a song made for *you*.**
> A Claude skill that interviews you like a gentle music producer — then customizes a complete song package (theme, emotion, genre, structure, vocals) with de-AI-fied Chinese lyrics and Suno-ready style tags.

[中文文档](README.zh-CN.md) · [What it does](#what-it-does) · [Demo](#demo) · [Install](#install) · [How it works](#how-it-works)

---

## What it does

| | |
|---|---|
| 🎤 **Requirement clarification** | No interrogation. Scenario-first: at most one question ("who is it for, what occasion?") → 2-3 concrete direction options, each with style tags + mood + a scene + a sample lyric line |
| ✍️ **Chinese lyrics, human-grade** | A full anti-"AI-flavor" spec: clichéd-word blacklist, 4-level imagery test, 13-rhyme color table, tone-vs-melody clash defense, lyric-melody alignment, hook design, 3-pass polishing |
| 🎛️ **Style tags** | Genre/emotion/vocal/texture library with plain-language listening descriptions ("sounds like an 80s city night") + Chinese colloquial mappings ("赵雷那种" → `folk, acoustic`) |
| ✅ **Quality gates** | Pre-delivery checklist, including a hard gate: never generate before the requirement is confirmed |

## Why this skill

- **Not a chatbot** — empathy and story-mining are means, not ends. Mining caps at 2-3 turns, then it converges to a plan. The goal is always *your song*.
- **Not a prompt pack** — distilled from 10+ open-source songwriting skills **and** validated on real Suno generations with a music PM's listening feedback.
- **Chinese-native** — the only skill with 十三辙 rhyme colors, tone-melody clash defense, and 假国风 (fake guofeng) avoidance.

## Demo

Songs produced end-to-end with this skill (real Suno generation):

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
vague idea
  → scenario-first (one question: who / what occasion?)
  → story mining via scenes (≤ 2 turns, no prying)
  → 2-3 direction options (tags + mood + scene + sample line)
  → confirmed direction
  → arrangement plan in plain language
  → lyrics per the Chinese spec → style tags
  → quality gates → deliverable package (title + tags + lyrics)
```

## Validation status (honest)

- Distilled from 10+ open-source songwriting skills (see credits) + iterated on a music PM's real listening feedback.
- **3 real-generation samples** so far; the sample size is a known weakness — issues/PRs reporting real generation results are very welcome.

## Structure

```
SKILL.md                      role + rules (healer / efficiency / hard gate) + clarification + workflow
references/
  lyric-writing.md            Chinese de-AI-flavor lyric spec (read before writing any lyrics)
  scenarios.md                scenario library: novice needs → pro directions
  style-tags.md               style tag library + genre encyclopedia
  song-structure.md           structure specs + templates (rap / EDM / hook-first)
  chinese-style.md            guofeng: pentatonic modes / instruments / anti-fake-guofeng
  arrangement-vocal.md        arrangement & vocal knowledge
  pronunciation-quirks.md     generator pronunciation pitfalls
  quality-gates.md            pre-delivery checklist (incl. hard gate)
  delivery-example.md         a full validated deliverable example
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
