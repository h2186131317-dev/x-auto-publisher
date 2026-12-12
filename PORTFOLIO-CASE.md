# X Auto Publisher｜一次设置的 X 自动发帖工作流

> **作品集卡片**：把设置好的 X 账号交给 AI，日常不用手动找新闻、写稿或排程。AI 用公开的一手资料写帖，Buffer 到点发出；想调整内容或语气时，直接给 AI 反馈，下一轮就能改。

## 中文案例

**问题。** 科技资讯过时得很快，提前塞满几天的队列容易发出旧闻。每天手动查证、写稿、定时发布又很耗精力。我想在不增加付费排程工具的前提下，每天更新内容，而且关上电脑后已排好的帖子还能继续发。

**我的角色。** 我负责确定题材、发帖节奏和文风，并根据成稿反馈调整标准。我把原本偏薄的资讯摘要，改成每条都要回答「发生了什么、哪一个细节重要、这对读者有什么影响」。AI 助手负责搜集公开资料、核对一手来源、写稿和排程；Buffer 负责在设定时间发送。

**怎么做。** 我用 ChatGPT Dot 的云端定时任务和浏览器跑通了这套流程，让 Buffer 负责实际发帖。一次连接 Buffer 与 X，设好题材、上限、时间和云端定时任务。之后不必每天开电脑、确认或补队列；连接失效时才需要重新授权。每天 07:30（马来西亚时间）自动刷新，先看已发和待发，再把新选题放入当天剩余时段。目标是每天最多 10 条，但宁缺毋滥。Buffer 免费版的 10 条是**每个频道同时待发的容量**，所以每天检查队列再补位。排程后确认进入队列，之后再对照已发送记录。整个流程不用邮箱内容，也不涉及自动评论。

**怎么改进。** 反馈不是发布前的必经步骤。我可以偶尔看主页，再告诉 AI 哪些内容要更深入、哪里可以加一点表情。AI 把反馈变成下一轮的写稿规则；没有新反馈就按现有标准继续。这个过程调整的是选题和文案，不是重新训练模型。

**一个例子。** [OpenRouter 的年度报告](https://openrouter.ai/state-of-ai/2026)显示，2026 年初到 11 月下旬，其平台的平均 token 单价下降了 84%，付费总支出却增长到原来的 8.4 倍。帖子的延伸观点是：评估 AI Agent 时，别只看每百万 token 的标价，也要看包含重试在内的**每次成功任务成本**。这是从数据出发的建议，不是报告直接测出的结论。

**试运行。** 12 月 10 日确认发送 3 条、12 月 11 日确认发送 10 条。12 月 12 日早间另核实有 10 条进入当日队列，未把它们算作已发。这是短期运营记录，未验证曝光提升、涨粉或收益。

**下一步。** 记录新闻事件到发帖的间隔、查证后淘汰的选题比例、发送成功率；再用数据判断 10 条是不是合适的频率。

## English case study

> **Portfolio card:** Set up once, then let AI research, verify, write, and queue original X posts. Buffer sends them on schedule. Optional feedback steers future posts without adding a daily review step.

**Problem.** A queue filled days in advance can make fast-moving news stale. I wanted a daily editorial workflow that kept posts timely without paying for a scheduling tool or leaving my laptop on for queued posts to go out.

**My role.** I set the editorial scope, publishing cadence, and quality bar. After reviewing the early copy, I asked for each post to explain what changed, identify a concrete detail, and say why it mattered. The AI assistant researched public primary sources, drafted posts, and managed the queue; Buffer handled scheduled delivery.

**Design.** The pilot ran on ChatGPT Dot's cloud scheduler and browser, with Buffer handling delivery. After one-time account connection and authorization, Dot refreshes the queue before the first daily slot. The owner does not need to keep a laptop on, approve each post, or refill the queue by hand. If access expires, the workflow stops and asks for a reconnect. Compare new stories against existing posts, skip stale or thin stories, and ration Buffer's 10 pending slots by checking what is already queued or sent. Verify scheduled and sent as separate states. The workflow uses no private inbox content and does not automate engagement.

**Feedback loop.** The owner can review the timeline whenever they like and tell the assistant what to change. The next batch applies that feedback to story selection or copy, such as adding a practical takeaway or using emojis sparingly. With no new feedback, the current editorial policy stays in effect.

**Example.** [OpenRouter's 2026 report](https://openrouter.ai/state-of-ai/2026) showed its average price per token falling 84% while paid spending grew 8.4× from early January to late November. The post drew a practical takeaway: compare AI agents by cost per successful task, including retries, as well as price per token. The takeaway was editorial interpretation, not a metric calculated by the report.

**Pilot evidence.** On December 10 and 11, the publishing tool confirmed 3 and 10 sends, respectively. A further 10 posts were verified in the December 12 queue that morning; those were not counted as sent. This is operational evidence, not a claim about reach, follower growth or revenue.

**Next step.** Measure event-to-post delay, editorial rejection rates and verified send success before changing cadence.

[Reusable workflow](SKILL.md) · [Buffer queue limits](https://support.buffer.com/articles/how-many-posts-can-i-schedule-in-advance-Kmy2IEecqm)
