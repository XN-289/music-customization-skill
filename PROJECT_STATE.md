# PROJECT_STATE

Updated: 2026-08-27 19:14
Current phase: v3 published

## 一句话现状

Skill v3「开放意图建模 + 验证闭环」已提交并推送到 GitHub `main`（`e035b57`）。静态检查与发布前密钥扫描通过；行为评测尚未接入独立执行器，也未做真实 Suno 生成回归。

## 已接受事实

- 仓库是纯 Markdown 的 music-customization-skill，无构建依赖。证据：仓库文件列表。
- 用户确认目标：把自然语言有限表达的信息结构化，并通过探讨收敛成用户真正想要的作品。证据：2026-08-26 对话确认。
- 用户赞同 intent lane first 方向。证据：2026-08-26 对话确认。
- Suno 执行层仍是可选 stub：仅环境真实暴露工具且用户明确要求时启用；付费生成必须确认且不自动重试。证据：`references/suno-tools.md`。
- 用户确认先补验证闭环，不继续扩充需求表。证据：2026-08-26 对话确认。
- 用户于 2026-08-27 授权将当前 v3 变更提交到 GitHub。证据：对话记录。
- v3 变更已推送至 `origin/main`。证据：`git ls-remote origin refs/heads/main` 返回 `e035b572eb98422623023f1cb9ef8ddebdd5ede6`。

## 决策索引

- 2026-08-26 — D1 意图车道优先 — 详见 `decisions.md`。
- 2026-08-26 — D2 开放意图建模，而非需求枚举 — 详见 `decisions.md`。
- 2026-08-26 — D3 先补验证闭环，不继续扩需求表 — 详见 `decisions.md`。

## 已实现

- 主流程重构：`SKILL.md`。
- 开放 intent profile、常见模式参考与自定义需求规则：`references/intent-lanes.md`。
- Suno 控制面与迭代策略：`references/suno-generation.md`。
- 意图适用歌词规范：`references/lyric-writing.md`。
- 场景与梗歌结构：`references/scenarios.md`。
- Style/Exclude/滑块指导：`references/style-tags.md`。
- 常见模式结构模板与自定义结构规则：`references/song-structure.md`。
- intent 专属质量门禁：`references/quality-gates.md`。
- 交付示例与哈基米示意稿：`references/delivery-example.md`。
- 双语定位与文件图：`README.md`、`README.zh-CN.md`。
- 可选执行层与裁切/分轨路径：`references/suno-tools.md`。
- 零额度行为评测：`evals/cases.md`，包含全局不变量、14 个高风险用例和运行记录模板。
- 真实生成回归模板：`evals/generation-log.md`，记录 intent profile、生成包、执行路径、用户试听反馈、诊断和最小改动。

## 内部校验

- 代表请求干跑 1：「帮我做一个哈基米」→ 复用梗歌经验卡，优先给 2-3 个 hook/荒诞逻辑方向并追问用途；不追问情感动机。
- 代表请求干跑 2：「给品牌做个 15 秒 jingle」→ 复用品牌 jingle 经验卡，先卡品牌名、唯一卖点和口径；采用短结构并预留 Crop/Trim 精修路径。
- 代表请求干跑 3：「写一首分手后一个人听的歌」→ 复用叙事/情绪经验卡，先做画面/瞬间挖掘，再套中文歌词严格规范。
- 代表请求干跑 4：「给我们楼的电梯做一个到站声音」→ 不套近邻声音小样模板；先建立楼内到站提示的自定义 intent profile、成功测试和禁区。
- Markdown 检查：`git diff --check` 通过；代码块闭合；`SKILL.md` 与 README 引用的本地 reference 文件均存在。
- D2 后一致性复查：除 `decisions.md` 的 D1 历史标题和 `intent-lanes.md` 文件名外，现行规则不再把 lane 当作固定分类器。
- 验证边界：本机访问 Suno Help 超时，未能在本次收尾时重新请求官方文档；`references/suno-generation.md` 保留证据分级，不把社区经验写成官方保证。
- 验证闭环静态检查：`git diff --check` 通过；Markdown 代码块闭合；本地 Markdown 链接均存在。
- 行为评测边界：`evals/cases.md` 已定义用例，但尚未在独立模型会话中批量执行，也未接入自动 runner。

## 已验收

发布范围已获用户授权；内部校验不等同于独立行为评测或真实生成回归。

## 未决问题

- P1 — 哈基米/梗歌示例尚未真实生成试听验证 — 用户/音乐人 — 下一步生成并记录 hook、重复、response 和 Weirdness 表现。
- P2 — 新增自然语言 Style 与 Exclude 的效果尚未按曲风分层回归 — 用户 — 每次真实生成记录一组变量对照。
- P2 — `PROJECT_STATE.md` 与 `decisions.md` 尚未纳入 Git 提交 — Codex — 提交时一并处理。

## 下一步

1. 用户审阅 v3 diff 与验证资产，确认语气、开放建模规则和硬门禁是否符合预期。
2. 在独立会话中手动跑第一轮 `evals/cases.md`，把失败样本回填成最小修复。
3. 有 Suno 额度且用户确认后，先对哈基米示意稿做一次真实生成回归并记录到 `evals/generation-log.md`。

## 恢复上下文

- 入口：`SKILL.md`
- 设计决策：`decisions.md`
- 核心意图建模：`references/intent-lanes.md`
- 核心生成策略：`references/suno-generation.md`
- 行为评测：`evals/cases.md`
- 生成回归：`evals/generation-log.md`
- 检查命令：`git status --short`、`git diff --check`

## 最近更新

- 2026-08-26 — 从抒情默认流程升级为开放意图建模，新增 Suno 生成迭代策略 — 影响主流程、参考库、质量门禁和双语 README。
- 2026-08-26 — 新增零额度行为评测与真实生成回归模板 — 影响验证流程、决策日志、项目状态和双语 README。
- 2026-08-27 — v3 变更发布至 GitHub — 影响仓库发布状态。
