# Suno 真实生成回归日志

本文件只记录真实发生的 Suno 生成，不记录行为干跑。每次生成一条记录，用来把用户的试听反馈转成下一轮最小改动证据。

## 记录规则

- 生成前先写好 intent profile、成功测试和完整生成包；方向未确认不得生成。
- 手动粘贴、MCP、API 都算真实生成，但必须记录执行路径和用户确认。
- 付费生成必须先获得用户确认；失败后不自动重试，重试需新确认并另立记录。
- 音频质量、咬字、hook 是否上头等试听结论必须来自用户；agent 只做文本层诊断。
- 每轮迭代记录实际修改的 1-3 个变量。不知道改了什么，就不算回归。
- 不记录 API key、cookie、账号敏感信息；公开链接前先确认用户同意。
- 结果不好也有价值：记录失败形态、诊断和下一步，不把失败包装成成功。

## 汇总索引

| Record | Date | Case / request | Intent profile | Core variables | User verdict | Next action |
|---|---|---|---|---|---|---|
| GEN-YYYYMMDD-01 |  |  |  |  |  |  |

## 单次生成记录模板

````markdown
## GEN-YYYYMMDD-01

### 基础信息
- Eval case ID:
- Date / time:
- Skill version / commit:
- Suno model / UI version:
- Related previous record:

### Intent profile
- Profile name:
- User's own words:
- Use:
- Success test:
- Subject / required assets:
- Language / vocal:
- Format / duration:
- Constraints:
- Explicit facts:
- Agent assumptions confirmed by user:
- Still unconfirmed:

### Generation package
- Style:

```text
<paste-ready Style>
```

- Lyrics / script:

```text
<paste-ready lyrics or instrumental script>
```

- Exclude Styles:
- Creative sliders:
- Edit tool / parent generation:

### Execution
- Execution path: manual paste / MCP / API
- User confirmation:
- Result ID / link:
- Credits or cost, if known:
- Errors:
- Retry: not attempted / user-confirmed retry <record ID>

### User first listen
用户填写，agent 不得代填：

- Overall:
- Vocal:
- Groove:
- Hook:
- Structure / duration:
- Success test: pass / partial / fail
- Timestamps worth reviewing:
- Would reuse or share: yes / maybe / no

### Diagnosis
- Main problem:
- Layer: Style / Lyrics / structure / edit tool / prompt input / still unclear
- What this generation proved:
- What remains unknown:

### Next minimal change
- Variable changed:
- Why this variable:
- New package or edit operation:
- Confirmation needed before paid generation:
````

提交记录时删除不适用的说明性占位内容；没有信息的字段写 `N/A`，不要留成空占位符。
