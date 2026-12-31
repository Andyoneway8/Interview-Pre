# Interview-Pre · V1.1

Practise one interview question at a time. Try again with one specific change, or run a full rehearsal and review it at the end. For PhD, job and other formal interviews.

适用于升学、求职等正式面试。可以逐题练习、带着一个改进点重答，也可以完整模拟后再集中复盘。

## Start in Codex · 在 Codex 中开始

Open this repository in Codex or select a Cloud environment with this checkout. Start a chat at the repository root and type `$` to find the skills. Pick one prompt below. No packages or API keys are required.

用 Codex 打开仓库，或选择已检出本仓库的云环境。在仓库根目录新建对话，输入 `$` 查找技能。任选下面一条开始，无需安装依赖或配置 API 密钥。

### [`$mock-interview`](.agents/skills/mock-interview/SKILL.md) · Live practice 模拟面试

> $mock-interview Act as a hiring manager. Ask me about teamwork, one question at a time. Coach me after each answer.

> $mock-interview 扮演跨专业教授，模拟博士面试。英文提问，中文反馈。完整模拟，难度 3，问两道主问题，每题最多追问一次，最后再复盘。

### [`$answer-review`](.agents/skills/answer-review/SKILL.md) · Review an answer 点评回答

> $answer-review What is the one thing I should clarify? Keep my voice. Question — What did you contribute? Answer — Our team rewrote the guide. I tested the new instructions with two volunteers.

> $answer-review 用中文点评，保留我的语气，用英文改写。题目是 What did you contribute? 我的回答是 Our team rewrote the guide. I tested the new instructions with two volunteers.

If a skill is missing, open its link above and ask Codex to read that file. For example, “Read `.agents/skills/mock-interview/SKILL.md` and interview me about a project decision.”

如果找不到技能，可以直接说「请阅读 `.agents/skills/answer-review/SKILL.md`，按其中的规则点评我接下来发的回答。」

## Choose a session · 设置练习

You can give instructions in ordinary language. Default settings are **Coaching, Level 2, three main questions**. Questions and feedback each default to the chat language. Rewrites keep the answer's language. You can set them separately.

直接用自然语言指定偏好。默认采用**逐题辅导、难度 2、三道主问题**。提问和反馈默认使用对话语言，改写沿用原回答语言，三者均可单独指定。

| Mode 模式 | What happens 练习方式 |
| --- | --- |
| Coaching 逐题辅导 | Get one priority edit after each answer. 每次回答后重点改一处。 |
| Simulation 完整模拟 | Questions only until the debrief. 过程中只提问，最后统一反馈。 |
| Deep Dive 深挖 | One topic and up to three connected follow-ups by default. 默认围绕一道主问题，最多连续追问三次。 |
| Retry 重答 | Try the same question twice and compare. 同一题答两次，对比改进，重答前不给范文。 |
| Pressure 压力练习 | A professional challenge to one claim at a time. Defaults to Level 4 with feedback at the end. 每次质疑一个观点，默认难度 4，结束后反馈。 |

| Level 难度 | Focus 重点 | Sample question 示例 |
| --- | --- | --- |
| 1 | Example 具体事例 | What did you change? 你改了什么？ |
| 2 | Reason 选择理由 | Why did you choose that approach? 为什么这样做？ |
| 3 | Trade-off 取舍 | What did you give up by choosing it? 为此放弃了什么？ |
| 4 | Counterexample 反例 | What else could explain the result? 还有什么能解释这个结果？ |
| 5 | New constraint 条件变化 | How would you decide with half the time? 如果时间减半，你会怎样决定？ |

Follow-ups do not count towards the main question limit. Normally expect up to one per main question, or two at Level 5. Deep Dive and Retry have their own limits. Specify a different limit, including zero, or change modes at any time. Say “skip”, “pause”, “stop” or “debrief”.

追问不占主问题名额。通常每题最多追问一次，难度 5 最多两次。深挖和重答有单独规则。可以指定零追问或其他上限，也可以随时切换模式，或说「跳过」「暂停」「结束」「复盘」。

## From preparation to review · 从准备到复盘

| When 何时 | Resource 资源 | How to use it 用法 |
| --- | --- | --- |
| Before 开始前 | [Profile 背景卡](templates/personal-profile.md) | Share only relevant context in chat. 只粘贴本轮需要的背景。 |
| With a partner 同伴练习 | [Practice guide 一题两练](guides/practice.md) · [Worksheet 练习表](templates/worksheet.md) | Pick one prompt and retry it. 选一道题，答两次。 |
| Feedback 点评时 | [Rubric 评分标准](rubrics/general.md) | Ratings are optional. Ask for 1–5 ratings with evidence. 默认不打分，可要求按 1–5 分逐项说明依据。 |
| Next time 下次练习 | [Session summary 复盘卡](templates/session-summary.md) | Ask for a continuation prompt and paste it into your next chat. 请教练生成续练提示词，复制到新对话。 |

> $mock-interview Retry the question “Why did you choose this method?” Give me one cue after my first answer. Compare both attempts using the rubric and give me a prompt for next time.

> $mock-interview 重答「你为什么选择这个方法？」第一次答完只给一条提示。两次都答完后按评分标准对比，给我一段能复制到新对话的续练提示词。

## Privacy · 隐私

This repository is public. Keep completed answers, names, recordings, transcripts, scores and project details in chat or private notes. Leave templates blank. Use fictional examples in public contributions, issues, commits and pull requests.

本仓库公开可见。真实回答、姓名、录音、文字稿、分数和项目细节只留在对话或私人笔记里。仓库中的模板请留空。公开示例、议题、提交和拉取请求只用虚构材料。

[Contributor checks · 维护者检查清单](tests/scenarios.md)
