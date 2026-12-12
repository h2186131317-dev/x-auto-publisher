# X News Publisher｜AI 辅助的 X 资讯发布工作流

> **作品集卡片**：把公开的 AI、科技与加密货币新闻，变成带来源、有观点的中文 X 帖子。用 AI 做选题和查证，用 Buffer 云端排程，内容不够新就少发。

## 中文案例

**问题。** 科技资讯过时得很快，提前塞满几天的队列容易发出旧闻。每天手动查证、写稿、定时发布又很耗精力。我想在不增加付费排程工具的前提下，每天更新内容，而且关上电脑后已排好的帖子还能继续发。

**我的角色。** 我负责确定题材、发帖节奏和文风，并根据成稿反馈调整标准。我把原本偏薄的资讯摘要，改成每条都要回答「发生了什么、哪一个细节重要、这对读者有什么影响」。AI 助手负责搜集公开资料、核对一手来源、写稿和排程；Buffer 负责在设定时间发送。

**怎么做。** 每天 07:30（马来西亚时间）刷新，先看已发和待发，再把新选题放入当天剩余时段。目标是每天最多 10 条，但宁缺毋滥。Buffer 免费版的 10 条是**每个频道同时待发的容量**，所以每天检查队列再补位。排程后确认进入队列，之后再对照已发送记录。整个流程不用邮箱内容，也不涉及自动评论。

**一个例子。** [OpenRouter 的年度报告](https://openrouter.ai/state-of-ai/2026)显示，2026 年初到 11 月下旬，其平台的平均 token 单价下降了 84%，付费总支出却增长到原来的 8.4 倍。帖子的延伸观点是：评估 AI Agent 时，别只看每百万 token 的标价，也要看包含重试在内的**每次成功任务成本**。这是从数据出发的建议，不是报告直接测出的结论。

**试运行。** 12 月 10 日确认发送 3 条、12 月 11 日确认发送 10 条。12 月 12 日早间另核实有 10 条进入当日队列，未把它们算作已发。这是短期运营记录，未验证曝光提升、涨粉或收益。

**下一步。** 记录新闻事件到发帖的间隔、查证后淘汰的选题比例、发送成功率；再用数据判断 10 条是不是合适的频率。

## English case study

> **Portfolio card:** An AI-assisted editorial workflow that turns fresh public AI, tech and crypto news into source-backed Chinese-language X posts, then schedules them with Buffer.

**Problem.** A queue filled days in advance can make fast-moving news stale. I wanted a daily editorial workflow that kept posts timely without paying for a scheduling tool or leaving my laptop on for queued posts to go out.

**My role.** I set the editorial scope, publishing cadence, and quality bar. After reviewing the early copy, I asked for each post to explain what changed, identify a concrete detail, and say why it mattered. The AI assistant researched public primary sources, drafted posts, and managed the queue; Buffer handled scheduled delivery.

**Design.** Refresh before the first daily slot. Compare new stories against existing posts, skip stale or thin stories, and ration Buffer's 10 pending slots by checking what is already queued or sent. Verify scheduled and sent as separate states. The workflow uses no private inbox content and does not automate engagement.

**Example.** [OpenRouter's 2026 report](https://openrouter.ai/state-of-ai/2026) showed its average price per token falling 84% while paid spending grew 8.4× from early January to late November. The post drew a practical takeaway: compare AI agents by cost per successful task, including retries, as well as price per token. The takeaway was editorial interpretation, not a metric calculated by the report.

**Pilot evidence.** On December 10 and 11, the publishing tool confirmed 3 and 10 sends, respectively. A further 10 posts were verified in the December 12 queue that morning; those were not counted as sent. This is operational evidence, not a claim about reach, follower growth or revenue.

**Next step.** Measure event-to-post delay, editorial rejection rates and verified send success before changing cadence.

[Reusable workflow](SKILL.md) · [Buffer queue limits](https://support.buffer.com/articles/how-many-posts-can-i-schedule-in-advance-Kmy2IEecqm)

