# Interview-Pre · V1.3

Practise one interview question at a time. Try again with one specific change, or run a full rehearsal and review it at the end. For PhD, job and other formal interviews.

适用于升学、求职等正式面试。可以逐题练习、带着一个改进点重答，也可以完整模拟后再集中复盘。

## Start in Codex · 在 Codex 中开始

Open this repository in Codex or select a Cloud environment with this checkout. Start a chat at the repository root and type `$` to find the skills. Pick one prompt below. No packages or API keys are required.

用 Codex 打开仓库，或选择已检出本仓库的云环境。在仓库根目录新建对话，输入 `$` 查找技能。任选下面一条开始，无需安装依赖或配置 API 密钥。

### [`$english-coach`](.agents/skills/english-coach/SKILL.md) · Interview English 英文口语与学术表达

> $english-coach Give me three versions of this answer — minimal correction, natural spoken English and academic English for a mixed panel. “We discussed about the layout. I collected comments, but we didn't measure reading time.”

> $english-coach 把这段中文笔记整理成自然的英文面试回答，用中文说明关键措辞。团队改了展板布局，我负责收集意见，但没有测量阅读时间。

| Goal 目标 | Try it 练习方法 |
| --- | --- |
| [Natural and academic English 口语和学术表达](guides/english-expression.md) | Explain the same claim to a specialist and a non-specialist. 保留证据边界，分别向同行和跨专业评委解释同一观点。 |
| [30, 60 and 90 seconds 三种目标时长](guides/spoken-answers.md) | Practise one answer at three lengths. Count words for planning, then time yourself aloud. 用词数备稿，实际朗读计时。 |
| [Impromptu practice 即兴题库](question-bank/english.md) | Pick S1–S12 or ask for a surprise. Try once, get one cue and retry. 指定题号或随机抽题，先回答，再根据一条提示重答。 |
| [English ratings 英文表达评分](rubrics/english.md) | Request a separate review of your original English. 按需评价本人英文原答，独立于学术或通用分数。 |

> $english-coach Give me an unexpected question about a project decision. Let me try twice before showing a model answer.

> $english-coach 练 S7。英文提问，中文反馈。第一遍只给一条改进提示，重答后再比较两版。最后总结我反复出现的表达问题，有两处原话支持才算重复。

For a full interview, use the relevant skill below and ask for English feedback at the end. To edit a draft alone, paste it after your request. Keep personal material in chat.

要练整场面试，请选择下方对应的技能并要求结束后再点评英语。只想改稿时，直接在指令后粘贴回答。个人材料只留在对话中。

### [`$phd-interview`](.agents/skills/phd-interview/SKILL.md) · PhD admissions 博士招生面试

> $phd-interview Run a three-question admissions interview in English. Start with my motivation. Give feedback in Chinese at the end.

> $phd-interview 扮演跨专业教授，按完整委员会路线模拟博士面试，难度 3。英文提问，每题最多追问一次。结束后用中文复盘，按学术评分表打分，给我一题重答。

### [`$research-defense`](.agents/skills/research-defense/SKILL.md) · Research defense 科研项目与研究计划答辩

> $research-defense I plan to compare how readers use two versions of a transit map. Challenge the assumptions in my proposal, one question at a time.

> $research-defense 我完成了一项访谈研究，发现部分乘客误解了图例。请从 E2 开始，围绕证据和结论边界用英文追问，中文反馈。

> $research-defense I plan to compare two map legends. Simulate the defense in English. At the end, coach my academic English in Chinese, especially how I distinguish predictions from findings.

**[PhD practice guide · 博士面试指南](guides/phd-interview.md)** — Choose a route or give a question ID. Each of 30 bilingual questions includes a condition for a follow-up. Use the [project card](templates/research-project.md) to prepare privately.

从指南选择练习路线，或直接指定题号。30 道双语主问题均附追问条件和例句。可在私人笔记中用[项目卡](templates/research-project.md)整理背景。

| Topic 主题 | Try it 试一试 |
| --- | --- |
| [M · Motivation 读博动机](question-bank/phd/motivation.md) | M1 — Why now? 为什么现在读博？ |
| [E · Experience 科研经历](question-bank/phd/research-experience.md) | E1 — Identify your decision. 讲清个人决定。 |
| [D · Methods 方法论](question-bank/phd/methodology.md) | D4 — Test a rival explanation. 考虑另一种解释。 |
| [P · Proposal 研究计划](question-bank/phd/research-proposal.md) | P5 — Plan for lost access. 关键资源无法获取时怎样调整？ |
| [F · Supervisor fit 导师匹配](question-bank/phd/supervisor-fit.md) | F6 — Ask the panel a question. 练习向面试官反问。 |

> $phd-interview Help me assess supervisor fit. Group description — “We study how commuters interpret transit maps through interviews.” My experience — coding interviews. My goal — compare two map legends. What should I verify?

> $phd-interview 请分析导师匹配度。团队简介是「通过访谈研究通勤者如何理解交通地图」。我做过访谈编码，计划比较两版图例。请给出有依据的交集、我能贡献的能力和一个需要核实的问题。

### [`$mock-interview`](.agents/skills/mock-interview/SKILL.md) · Live practice 模拟面试

> $mock-interview Act as a hiring manager. Ask me about teamwork, one question at a time. Coach me after each answer.

> $mock-interview 扮演招聘经理，英文提问，中文反馈。完整模拟，难度 3，问两道团队合作主问题，每题最多追问一次，最后再复盘。

### [`$answer-review`](.agents/skills/answer-review/SKILL.md) · Review an answer 点评回答

> $answer-review What is the one thing I should clarify? Keep my voice. Question — What did you contribute? Answer — Our team rewrote the guide. I tested the new instructions with two volunteers.

> $answer-review 用中文点评，保留我的语气，用英文改写。题目是 What did you contribute? 我的回答是 Our team rewrote the guide. I tested the new instructions with two volunteers.

> $answer-review 这是博士面试题 What will your pilot establish? 我的回答是 The pilot will prove the new map is better. 请按学术评分表点评，帮我区分计划和已有证据。

If a skill is missing, open its link above and ask Codex to read that file. For example, “Read `.agents/skills/mock-interview/SKILL.md` and interview me about a project decision.”

如果找不到技能，可以直接说「请阅读 `.agents/skills/answer-review/SKILL.md`，按其中的规则点评我接下来发的回答。」

## Choose a session · 设置练习

General and PhD interviews default to **Coaching, Level 2, three main questions**. Research defense defaults to **Deep Dive, Level 3, one main question and up to three follow-ups**. Questions and feedback each default to the chat language. Rewrites keep the answer's language. You can set them separately.

通用面试和博士招生面试默认采用**逐题辅导、难度 2、三道主问题**。科研答辩默认采用**深挖、难度 3、一道主问题、最多三次追问**。提问和反馈默认使用对话语言，改写沿用原回答语言，三者均可单独指定。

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
| Feedback 点评时 | [General 通用](rubrics/general.md) · [Academic 学术](rubrics/phd.md) | Ask for evidence and 1–5 ratings. Optional totals use 5 points for general practice and 100 for academic practice. 默认不打分。按需逐项评 1–5 分，通用总分满分 5 分，学术加权总分满分 100 分。 |
| Next time 下次练习 | [Session summary 复盘卡](templates/session-summary.md) | Ask for a continuation prompt and paste it into your next chat. 请教练生成续练提示词，复制到新对话。 |

> $mock-interview Retry the question “Why did you choose this method?” Give me one cue after my first answer. Compare both attempts using the rubric and give me a prompt for next time.

> $mock-interview 重答「你为什么选择这个方法？」第一次答完只给一条提示。两次都答完后按评分标准对比，给我一段能复制到新对话的续练提示词。

## Privacy · 隐私

This repository is public. Keep completed answers, names, recordings, transcripts, scores and project details in chat or private notes. Leave templates blank. Use fictional examples in public contributions, issues, commits and pull requests.

本仓库公开可见。真实回答、姓名、录音、文字稿、分数和项目细节只留在对话或私人笔记里。仓库中的模板请留空。公开示例、议题、提交和拉取请求只用虚构材料。

[Contributor checks · 维护者检查清单](tests/scenarios.md)
