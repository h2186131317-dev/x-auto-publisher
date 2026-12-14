# X Auto Publisher

**Set up once. Publish on autopilot. Steer it with feedback.** After the owner connects Buffer to X, sets an editorial policy, and enables an authorized cloud schedule, the agent handles daily research, verification, drafting, queueing, and send checks. Feedback is optional and shapes future runs. An expired connection may require the owner to reconnect.

**Platform coverage:** The end-to-end workflow was tested on X; it can be adapted to other Buffer channels such as Threads, LinkedIn, and Bluesky.

- [SKILL.md](SKILL.md) · reusable workflow
- [Portfolio case study](PORTFOLIO-CASE.md) · what was run, what was verified, and what is still unmeasured

## Where it runs

| Path | Requirements and status |
| --- | --- |
| **ChatGPT Dot** | **Tested.** The pilot used Dot for scheduled research, drafting and queue updates, and Buffer for delivery. |
| **Similar personal agents, e.g. [Meta Muse](https://ai.meta.com/muse/)** | **Not tested.** Check these capabilities in your account; a cloud browser alone does not guarantee unattended publishing or native Skill import. |
| **Self-deploy** | **Not shipped or tested here.** Build and deploy code that ties them together, checks the queue for duplicates, reads editorial feedback, and handles errors. This repo does not include that code. |

## Platform coverage

**Tested: X (Twitter).** The end-to-end workflow has been tested on X only.

**Adaptable, not tested here.** Connecting a channel does not make this Skill publish to it automatically.

| Buffer channel | Publishing mode |
| --- | --- |
| **Threads, LinkedIn (profiles and pages), Bluesky, Mastodon, Facebook Pages** | Scheduled text publishing is available; adapt length, tone, and posting cadence for each channel. |
| **Substack Notes** | Buffer publishes Notes, not full posts or newsletter issues. |
| **Instagram** | Professional accounts can auto-publish supported formats; personal accounts require a manual publish step after a reminder. |
| **TikTok, YouTube Shorts, Pinterest** | These are media workflows, not drop-in destinations for plain-text X posts. |
| **Facebook Groups** | Reminder-only; someone must finish the post manually. |
| **Google Business Profile, Buffer Start Page** | Business updates and link-in-bio page content are separate use cases. |

Threads is the closest fit for news briefs; LinkedIn is better suited to fewer, more contextual posts.

See Buffer’s [official channel list](https://support.buffer.com/en-us/articles/supported-channels-LM3P7Y4zsp) and [API coverage](https://support.buffer.com/en-us/articles/using-buffers-api-GtIYIQilz5) before adapting. The Buffer web app and API do not necessarily support the same channels or post formats.

## Try it

Use the `x-auto-publisher` folder in any agent that supports the [Agent Skills format](https://agentskills.io/specification), following that client's installation instructions. If your client does not support skills, use the instructions in `SKILL.md` as a playbook.

Start with a draft-only request:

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
