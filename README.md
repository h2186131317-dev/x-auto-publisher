# X News Publisher

A reusable Agent Skill for turning fresh public news into original X posts. It covers source verification, drafting, and optional scheduling through Buffer. **Running the skill defaults to drafts; it never grants publishing permission.**

中文简介：把 AI、科技和加密货币的公开资讯做成有来源、有判断的 X 帖子。它把找新闻、核实、写稿、排程和确认发出分开处理，不读取邮箱，也不自动评论。

- [SKILL.md](SKILL.md) · reusable workflow
- [Portfolio case study](PORTFOLIO-CASE.md) · what was run, what was verified, and what is still unmeasured

## Try it

Use the `x-news-publisher` folder in any agent that supports the [Agent Skills format](https://agentskills.io/specification), following that client's installation instructions. If your client does not support skills, use the instructions in `SKILL.md` as a playbook.

Start with a draft-only request:

> 用 X News Publisher 给我写最多 5 条中文 X 草稿，只选过去 24 小时的 AI、科技、加密货币公开资讯。每条给官方来源和一句「为什么值得看」。今天不排程。

To schedule, additionally specify an authorized Buffer channel, a daily cap, slots, and timezone. To run daily, configure a separate authorized scheduler. The skill is a workflow, not an app or a service: it does not bundle a Buffer session, X credentials, or its own scheduler.

## What to expect

| Situation | Expected behavior |
| --- | --- |
| Ten slots but only four fresh, verified stories | Prepare at most four; don't pad the queue. |
| 2 sent today, 3 queued today, 4 queued across all dates, daily target 10, queue cap 10 | Schedule at most 5 more today, and fewer if fresh stories or future slots run out. |
| Scheduling succeeded but no send receipt is visible yet | Say `queued`, not `sent`. |
| Buffer times out when scheduling | Check Queue and Sent first; do not submit again if the result is unclear. |
| No verified channel or no permission to schedule | Return drafts without posting. |

## Share this project

Suggested repository name: `x-news-publisher`. Place the three Markdown files at its root and pin the repo on your GitHub profile. Copy the language you want from [the case study](PORTFOLIO-CASE.md) into the Projects section of your portfolio, then link it back to this repo. Review what you want public before publishing. If you want others to have explicit reuse rights, choose a license before making that claim.

