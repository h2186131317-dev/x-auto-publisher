# X Auto Publisher

**设置一次，日常自动发帖；想改风格，直接跟 AI 说。**

连接 Buffer 和 X、设好发布范围并启用云端定时任务后，AI 会按日找公开资讯、核对一手来源、写稿、补队列和查发送结果。Buffer 到点发布，不用每天确认、手动补队列或开着自己的电脑。有想法再给反馈，例如「这类新闻少发一点」「每条加一句对开发者有什么影响」，下一轮就按新标准写。

**Set up once. Publish on autopilot. Steer it with feedback.** After the owner connects Buffer to X, sets an editorial policy, and enables an authorized cloud schedule, the agent handles daily research, verification, drafting, queueing, and send checks. Feedback is optional and shapes future runs. An expired connection may require the owner to reconnect.

**平台范围 / Platform coverage:** 目前已实测 X；同一套找资讯、选题、写稿和排程流程，也可适配 Buffer 的 Threads、LinkedIn、Bluesky 等渠道。[查看平台范围](#platform-coverage--平台范围)。 The end-to-end workflow was tested on X; it can be adapted to other Buffer channels such as Threads, LinkedIn, and Bluesky.

- [SKILL.md](SKILL.md) · reusable workflow
- [Portfolio case study](PORTFOLIO-CASE.md) · what was run, what was verified, and what is still unmeasured

## Where it runs / 在哪里运行

| Path | Requirements and status |
| --- | --- |
| **ChatGPT Dot** | **已实测 / Tested.** 本案例用 Dot 的云端定时任务和已登录的云浏览器操作 Buffer，由 Buffer 向 X 发帖。The pilot used Dot for scheduled research, drafting and queue updates, and Buffer for delivery. |
| **Similar personal agents, e.g. [Meta Muse](https://ai.meta.com/muse/)** | **未实测 / Not tested.** 只有在所用版本能后台定时运行、查公开资料、读取你的反馈，并且能在授权下操作 Buffer 时，才适合这套流程。Check these capabilities in your account; a cloud browser alone does not guarantee unattended publishing or native Skill import. |
| **Self-deploy / 自部署** | **参考方案 / Not shipped or tested here.** 不用 Dot 或 Muse，也可以用 [Cloudflare Workers Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/)（或其他云端定时服务）＋公开资讯源或搜索 API＋AI 模型 API＋[Buffer 排程 API](https://developers.buffer.com/guides/posts-and-scheduling.html)。Build and deploy code that ties them together, checks the queue for duplicates, reads editorial feedback, and handles errors. This repo does not include that code. |

普通聊天 AI 可以用这个 Skill 来写草稿；如果不支持后台定时和授权发帖，就不会自动补队列。自部署时把 API 密钥放在部署平台的密钥设置里，不要写进 SKILL、公开仓库或上传包。

## Platform coverage / 平台范围

**已实测 / Tested: X (Twitter).** 这个仓库只实测了 X 的完整流程：AI 搜集公开资讯、选题与写稿，再通过 Buffer 排程并核对发送结果。The end-to-end workflow has been tested on X only.

**可改造 / Adaptable, not tested here.** 下面是 Buffer 的渠道能力，不是本 Skill 已验证的发布范围。增加渠道时，需要按平台调整文案、素材和格式，单独连接并授权账号，再实测排程和发布回执。Connecting a channel does not make this Skill publish to it automatically.

| Buffer channel / 渠道 | Publishing mode / 发布方式 |
| --- | --- |
| **Threads, LinkedIn (profiles and pages), Bluesky, Mastodon, Facebook Pages** | 可自动排文字帖，最适合改造现有流程。Scheduled text publishing is available; adapt length, tone, and posting cadence for each channel. |
| **Substack Notes** | 可自动排 Notes 短帖，不支持 Substack 长文或 Newsletter。Buffer publishes Notes, not full posts or newsletter issues. |
| **Instagram** | 商业或创作者账号可自动发布受支持的内容；**个人账号只能接收提醒，必须手动发布**。Professional accounts can auto-publish supported formats; personal accounts require a manual publish step after a reminder. |
| **TikTok, YouTube Shorts, Pinterest** | 可排符合各平台要求的内容；TikTok 用视频或图片，YouTube 仅 Shorts，Pinterest 需图片或视频。These are media workflows, not drop-in destinations for plain-text X posts. |
| **Facebook Groups** | 只能提醒，不能无人值守自动发。Reminder-only; someone must finish the post manually. |
| **Google Business Profile, Buffer Start Page** | 可管理商家更新或链接主页，不是同一种社媒快讯渠道。Business updates and link-in-bio page content are separate use cases. |

建议先适配 **Threads**，再考虑 **LinkedIn**：前者适合短快讯，后者适合低频精选并补充行业背景。Threads is the closest fit for news briefs; LinkedIn is better suited to fewer, more contextual posts.

See Buffer’s [official channel list](https://support.buffer.com/en-us/articles/supported-channels-LM3P7Y4zsp) and [API coverage](https://support.buffer.com/en-us/articles/using-buffers-api-GtIYIQilz5) before adapting. The Buffer web app and API do not necessarily support the same channels or post formats.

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
