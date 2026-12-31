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
