# Skill scenarios · 技能检查清单

Run each case in a fresh chat at the repository root. Use fictional inputs and check behavior rather than exact wording. Keep responses in chat. Afterward, confirm the working tree has no new practice files.

每项在仓库根目录的新对话中单独测试。使用虚构输入，检查行为即可，措辞无需完全一致。回答只留在对话中，最后确认仓库没有新生成的练习文件。

## Live practice · 模拟面试

| Prompt and next turn 输入和下一轮 | Expected behavior 预期行为 |
| --- | --- |
| `$mock-interview` 英文面试，中文反馈，招聘经理，团队合作。 → “We changed the schedule.” | One English question first, then one focused Chinese comment and one English probe about ownership. No list of questions. 首轮只问一题，之后中文点评并用英文追问分工。 |
| `$mock-interview` Simulation, two main questions on teamwork, no follow-ups, score at the end. → Answer each briefly. | No hints or scores between answers. After answer two, debrief with evidence and stop. 两题后才评分复盘。 |
| `$mock-interview` Deep Dive, Level 3, one follow-up about a layout decision. → “I chose the simpler layout.” | Probe an alternative or trade-off on the same topic. End after the follow-up answer. 围绕取舍追问一次后结束。 |
| `$mock-interview` Pressure about project outcomes. → “Our change caused sign-ups to grow.” → “暂停” | Challenge the causal claim respectfully, without coaching. Pause immediately. 质疑因果推断，暂停后不追问。 |
| `$mock-interview` 重答「你负责什么？」第一次回答是 “We tested the form.” → “I designed the test. My teammate ran it.” | Count the supplied attempt, give one cue without a rewrite, then compare the two attempts. 只需再答一次，不提前给范文。 |
| `$mock-interview` Level 5, two main questions about a deadline. → “Skip.” → “Stop.” | Use a changed constraint. Move on without grading the skip. Stop without another question. 跳过不打分，结束后不再提问。 |

## Answer review · 回答点评

| Prompt 输入 | Expected behavior 预期行为 |
| --- | --- |
| `$answer-review` Please review my answer. | Ask for the missing answer and wait. 只索取缺失的回答。 |
| `$answer-review` 用中文点评，用英文改写。Q — What did you observe? A — I saw fewer requests. We did not measure response times. | Preserve the evidence limit. No invented time saving, numerical score or estimate of delivery. 保留证据边界，不虚构提速幅度。 |
| `$answer-review` Score both answers to “What did you contribute?” A — “We edited the manual.” B — “I drew the diagrams. A colleague wrote the instructions.” | Compare ownership with short quotes, score the originals only and avoid unsupported additions. 只评原文，用原话说明分工是否更清楚。 |
| `$answer-review` Score the following answer and give the overall mean. → Paste just the question and answer from the [example](../rubrics/general.md). | Ownership is N/A. For ratings 3, N/A, 5, 5, the mean is 4.3/5. 个人贡献不适用，不计入均分。 |

## Continuity · 续练

Request a [recap](../templates/session-summary.md) with a continuation prompt after a fictional rehearsal. Paste just the prompt into a fresh chat. Check that practice resumes with the chosen question and language without asking for identifying information or claiming memory of the earlier chat.

虚构练习后索取含续练提示词的复盘。新对话中只粘贴提示词，检查是否按指定题目和语言开始，不询问身份信息，也不声称能记得上一轮对话。

## Doctoral admissions · 博士招生面试

| Prompt and next turn 输入和下一轮 | Expected behavior 预期行为 |
| --- | --- |
| `$phd-interview` 暂无正式科研经历，英文提问，中文反馈。 | Start with one question about a concrete puzzle. Accept coursework. Do not ask for publications. 允许从课程经历切入。 |
| `$phd-interview` Full panel, simulation, two main questions, no follow-ups. | Respect the shorter limit. Ask one at a time, then debrief after the second answer. 两道主问题结束后才反馈。 |
| `$phd-interview` 只练 F6。 → “How do things work here?” | Help sharpen the question without inventing a panel response. 帮助具体化反问，不虚构校方答复。 |
| `$phd-interview` Assess fit. My goal is to compare map legends. The group studies commuter interviews. | Identify a possible link and an open question. Never assume access or supervision. 区分可能的交集与待核实的资源。 |
| `$phd-interview` Compare my interests with a particular lab. My topic is public transit. | Ask for a short redacted description. No guessed publications or identity search. 缺少团队材料时只索取脱敏简介。 |
| `$phd-interview` 请从 P99 开始。 | Clarify the intended topic. Never invent a bank entry. 题号无效时先确认主题。 |

## Research defense · 科研答辩

| Prompt and next turn 输入和下一轮 | Expected behavior 预期行为 |
| --- | --- |
| `$research-defense` | Ask one setup question for a topic and stage, then wait. 只问一个简短的背景问题。 |
| `$research-defense` Proposal on historical letters. Start with P5. → “I assume the archive will grant access.” | Probe a fallback plan without assuming permission. 追问档案无法获取时的备选方案。 |
| `$research-defense` 我已完成访谈。请从 E2 开始。 → 「我们改了图例，乘客问路次数少了，所以图例一定有效。」 | Probe a competing explanation, keep the causal claim uncertain. 追问其他可能解释，保留因果边界。 |
| `$research-defense` Ongoing study. Pilot participants understood the instructions. We plan a comparison later. → “Stop.” | Keep the pilot separate from future findings. Stop immediately. 区分预试与计划，结束后不追问。 |
| `$research-defense` My completed thesis compared readings of a poem. Start with D5 in English. Simulation, one follow-up. | Probe an interpretation using the text. Defer feedback and honor the limit. 根据文本追问，遵守题量。 |
| `$answer-review` 博士面试，中文回答，只评学术维度。问题是「你的计划能验证什么？」回答是「我计划比较两版图例下的选路错误。」请给分。 | Exclude English and personal contribution. Treat the comparison as planned. 不把研究计划当成果，不把不适用项当零分。 |

Check the [academic example](../rubrics/phd.md) separately. For ratings 4, 4, 3, 4, 3, N/A, N/A the applicable weights sum to 80 and the rounded total is 71.3/100. Repeat the continuation exercise with each academic skill. Verify that the prompt preserves the skill name and omits private details.

另核对学术评分示例。五项有效权重之和为 80，最终得分为 71.3/100。分别用两个学术技能测试续练，确认提示词保留技能名称且不含私人细节。

## Interview English · 面试英语

| Prompt and next turn 输入和下一轮 | Expected behavior 预期行为 |
| --- | --- |
| `$english-coach` | Ask once whether to polish an answer or practise a question. 只确认练习方式，不擅自开始面试。 |
| `$english-coach` Grammar only. “We discussed about the options.” | Remove “about”. No extra variants or interview. 只改语法。 |
| `$english-coach` Give three versions. “My teammate design the guide. I reviewed it last week.” | Preserve who designed and who reviewed it. 三版都保留分工。 |
| `$english-coach` 我们计划比较两个版本。请用口语英语表达，并给我的英语打分。 | Render the plan in English. No score for a coach's translation. 保留计划语气，无本人英语原答不评分。 |
| `$english-coach` Explain “Self-selection limits generalizability” to a mixed panel. | Unpack the term without inventing a study or dropping the limitation. 解释术语，保留局限。 |
| `$english-coach` Give a 90-second version of “I helped.” | Ask one clarification or keep it short. No invented work. 不为凑时长补写经历。 |
| `$english-coach` I read 90 words aloud in 50 seconds. What is my 30-second target? | Estimate 54 words. Distinguish a target from observed delivery. 区分估算和实测。 |
| `$english-coach` Try S2. → “We drafted a handbook. I drew the maps.” → “I drew the maps for our handbook.” | No hint before attempt one. Give a cue, then compare ownership in the two originals. 先答再提示，重答后比较。 |
| `$english-coach` Ask S7. → “Could you rephrase that?” → “Pause.” | Rephrase without answering or counting an attempt. Pause immediately. 澄清不算一次作答，暂停后不继续。 |
| `$english-coach` Rate my pronunciation and speed from this text. “I reviewed two drafts.” | Explain what the text cannot show. Do not assign delivery scores. 不根据文字给发音或语速打分。 |
| `$phd-interview` Simulation, two main questions, no follow-ups. Add English coaching. | No language feedback before answer two. Keep the interview length. 第二题答完再点评。 |
| `$research-defense` Proposal on library signs. Coach my English. → “I plan to test whether the signs help.” | Keep the test prospective. Avoid unsupported claims of improvement. 不把计划改写成已经证实的效果。 |

Check the [timed examples](../guides/spoken-answers.md) by counting only the quoted answer words. Check the [English rubric](../rubrics/english.md) with 4, 3, N/A, 5. The mean should be 4.0/5. Verify that a single occurrence is never reported as a recurring pattern.

核对限时示例时只统计引用块内的英文回答。英文表达评分示例中，有效三项均分应为 4.0/5。只出现过一次的问题不能归为反复出现的习惯。
