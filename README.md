# X Auto Publisher

**设置一次，日常自动发帖；想改风格，直接跟 AI 说。**

连接 Buffer 和 X、设好发布范围并启用云端定时任务后，AI 会按日找公开资讯、核对一手来源、写稿、补队列和查发送结果。Buffer 到点发布，不用每天确认、手动补队列或开着自己的电脑。有想法再给反馈，例如「这类新闻少发一点」「每条加一句对开发者有什么影响」，下一轮就按新标准写。

**Set up once. Publish on autopilot. Steer it with feedback.** After the owner connects Buffer to X, sets an editorial policy, and enables an authorized cloud schedule, the agent handles daily research, verification, drafting, queueing, and send checks. Feedback is optional and shapes future runs. An expired connection may require the owner to reconnect.

- [SKILL.md](SKILL.md) · reusable workflow
- [Portfolio case study](PORTFOLIO-CASE.md) · what was run, what was verified, and what is still unmeasured

## Try it

Use the `x-auto-publisher` folder in any agent that supports the [Agent Skills format](https://agentskills.io/specification), following that client's installation instructions. If your client does not support skills, use the instructions in `SKILL.md` as a playbook.

Start with a draft-only request:

> 用 X Auto Publisher 给我写最多 5 条中文 X 草稿，只选过去 24 小时的 AI、科技、加密货币公开资讯。每条给官方来源和一句「为什么值得看」。今天不排程。

## One-time setup for autopilot

1. Connect the intended X account to Buffer. Give the agent access only to the authorized channel.
2. Set the topics, language, maximum posts per day, and time slots with a timezone. Explicitly authorize recurring scheduling within that scope.
3. Enable a cloud scheduler to run the skill before the first slot. Verify a test run can reach public sources, read the latest editorial feedback, and confirm a queued post without depending on your computer.

Then leave the daily run alone. It posts fewer items if the day has fewer strong stories. Leave feedback in the designated conversation whenever you want to steer the next run. If a connection expires or a send cannot be confirmed, the agent reports the blocker rather than posting to a different account.

Installing the skill alone only enables **draft mode**. It does not create the scheduler, connect accounts, or provide publishing permission.

## What to expect

| Situation | Expected behavior |
| --- | --- |
| Ten slots but only four fresh, verified stories | Prepare at most four; don't pad the queue. |
| 2 sent today, 3 queued today, 4 queued across all dates, daily target 10, queue cap 10 | Schedule at most 5 more today, and fewer if fresh stories or future slots run out. |
| Scheduling succeeded but no send receipt is visible yet | Say `queued`, not `sent`. |
| Buffer times out when scheduling | Check Queue and Sent first; do not submit again if the result is unclear. |
| No verified channel or no permission to schedule | Return drafts without posting. |

## About the pilot

The [bilingual case study](PORTFOLIO-CASE.md) includes the actual publishing counts and an example of feedback that improved the editorial playbook. It reports sends, not audience growth or revenue.
