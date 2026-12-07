# LangChain Deep Agents

*Refreshed 2026-12-07*

## What they do

Deep Agents is LangChain's harness on LangGraph: planning (`write_todos`), a filesystem backend, sub-agents, skills as layered directories, human-in-the-loop interrupts, and automatic context summarization. The pattern notes are [Deep Agents](../patterns/harness-engineering/deep-agents.md) and [harness engineering (LangChain)](../patterns/harness-engineering/harness-engineering-langchain.md).

The harness note separates two words. Context engineering is getting the right information into the window. Harness engineering is the whole execution environment: prompts, tools, middleware, and control flow. Context engineering is a subset.

## What they do well

- On Terminal Bench 2.0, `deepagents-cli` moved from 52.8% to 66.5% (+13.7 percentage points) with the model fixed (GPT-5.2-Codex). No fine-tune. The same note records 53.9% when extra-high reasoning was left on everywhere, against 66.5% for the reasoning-sandwich harness.
- Summarization triggers at 85% of the context window and keeps a recent slice (the index records a 10% keep-recent threshold).
- October 2026 posts collected in [X insights](../signals/x-insights.md): harness problems being solved by tying the harness to infrastructure (async sub-agents, browser use); review becoming the bottleneck as agents do more of the work; the simplest managed harness described as a while loop that production pushes toward its own observability, sandbox-as-tool, and async by default.
- The [27 October 2026 Interrupt talk](https://www.youtube.com/watch?v=xy_7SzwsIjM) splits an agent into model, harness, and context. Improvement can be manual, human-approved, or automated; fully automated improvement is described as not available. `smithtune` pulls LangSmith trajectories for supervised fine-tuning. A harness change read from traces should stay human-reviewed because it applies to every user.
- The [26 October 2026 talk](https://www.youtube.com/watch?v=Wb3hQaG_xf0) describes Managed Deep Agents as that harness on LangSmith Deployment, including durable execution and a task queue, so the team owns the business logic rather than that runtime. Large tool output is stored on the filesystem and read back when needed.
- On November 5 and 6, 2026, Harrison Chase said most agents LangChain builds internally use async subagents in a meaningful way, and that Deep Agents now ships them so the agent keeps talking to the user while subagents work in the background. The same week, a test of seven browser-use toolsets in Managed Deep Agents picked Stagehand.
- On November 14, 2026, with Actively AI, he wrote that a goal should be scoped around the work a person can give feedback on. Actively moved from one agent per sales account to "motions" on Deep Agents, one job such as outbound, so similar tasks are reviewed together and a correction transfers.
- On November 20, 2026, he said LangSmith's Tool Gateway handles auth for every agent tool call, and LangSmith for coding agents shows what each merged pull request cost. The same post mentions trace access controls for sensitive data. He also wrote that most agent runs are not triggered by humans, and that he expects that to continue.
- On December 1, 2026, Harrison Chase said a harness change should be reviewed by a person because it usually applies to every user. The description of that talk says LangSmith Engine clusters trace issues, proposes fixes, opens pull requests, and adds tests and eval points ([video](https://www.youtube.com/watch?v=EoBi4486d24)). The same day's retrieval video says Deep Agents reads large files about 100 lines at a time and offloads a tool result over about 20,000 tokens to a file ([video](https://www.youtube.com/watch?v=lpfenT47boI)).
- On December 3, Ben Tannyhill introduced Engine Goals, in public beta. A stated outcome becomes a metric. In the demo, the metric is the share of drafted sales emails reps send without edits. Engine compares edited and unedited drafts, finds unsupported product claims, and recommends a change to the drafting instructions. Engine is free for new LangSmith Plus users through the end of 2026 ([video](https://www.youtube.com/watch?v=jQdwBmKmsqo)).
- On December 5, Chase published "The unreasonable effectiveness of ticketing systems for agents." Humans creating tickets for agents fits many similar tasks people can list and check, and finished tickets are the eval. Agents creating tickets for humans is how the internal GTM agent surfaces blocked work, including email and LinkedIn sends, on a per-rep dashboard. Agents creating tickets for agents is his account of Factory workstreams: subagents track long-running work in their own tickets instead of only in context ([article](https://x.com/i/article/2129254598766628864)).
- On December 7, the description of an Interrupt London session says Usman Javaid, Group Chief AI Officer at Orange, told Chase that Orange has more than 400 AI use cases in production, separates employee agents from business agents, and wants governance in place before agents scale ([video](https://www.youtube.com/watch?v=eCgau90RSq0)).
- On November 24, 2026, the description of a LangChain video says Danny Lambert, who leads GTM engineering, with Julia Schottenstein, built a GTM agent on Deep Agents. It started by drafting personalized emails for inbound leads and is now one central agent with 47 graphs that half the company uses weekly. Requests are routed by role before they reach the harness. LangSmith Engine found a change that made contact enrichment about 40% cheaper. The agent drives about 46 meetings a week at $170 per meeting. Drafted replies go out in under three minutes, against five and a half hours by a rep. Two videos the day before, also from the descriptions: Managed Deep Agents sets access control by the channel the agent is called from, so personal memories and credentials in a Slack direct message stay out of shared channels, and a missing on-behalf-of token pauses for a person to authenticate. Content Studio, the Slack design agent, is open source, with 3,000+ assets. Graphics are HTML pages and videos are animation timelines, so the work stays editable. It runs on Deep Agents with Managed Deep Agents on LangSmith, and a sandbox per Slack thread.

## Patterns shown

- [Harness engineering](../patterns/harness-engineering/README.md)
- [Memory and knowledge](../patterns/memory-knowledge/README.md) — summarization and filesystem context
- [Governance and safety](../patterns/governance-safety/README.md) — auth on every tool call, and the cost of each merged pull request

## Key numbers

| Figure | Meaning | Where this repo records it |
|--------|---------|----------------------------|
| 52.8% → 66.5% | Terminal Bench 2.0, model fixed | LangChain harness note |
| +13.7pp | Harness-only gain | LangChain harness note |
| 53.9% | Extra-high reasoning everywhere, same model | LangChain harness note |
| 85% | Context fill that triggers summarization | Deep Agents note; key numbers |
| 10% | Keep-recent threshold recorded in the index | Prior index key numbers |
| 47 | Graphs on one GTM agent; half the company uses it weekly | [2026-11-24 video](https://www.youtube.com/watch?v=ID6SE3eY3PY) |
| about 46 / week | Meetings that agent drives, at $170 per meeting | Same |
| about 40% | Cheaper contact enrichment after a LangSmith Engine change | Same |
| under 3 minutes | Drafted replies, against five and a half hours by a rep | Same |
| 3,000+ | Assets in Content Studio, now open source | [2026-11-23 video](https://www.youtube.com/watch?v=emId9_O2sU8) |
| about 100 lines | How Deep Agents reads a large file, per the description | [2026-12-01 video](https://www.youtube.com/watch?v=lpfenT47boI) |
| about 20,000 tokens | Tool result size that gets written to a file, same description | Same |
| more than 400 | AI use cases Javaid says Orange has in production | [2026-12-07 video](https://www.youtube.com/watch?v=eCgau90RSq0) |

## Sources

- [Improving Deep Agents with harness engineering](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/)
- [Deep Agents on GitHub](https://github.com/langchain-ai/deepagents)
- [LangChain post, 2026-10-29](https://x.com/hwchase17/status/2115854759991369840)
- [LangChain post, 2026-10-20](https://x.com/hwchase17/status/2112650555852275951)
- [How to Build Agents That Improve Over Time](https://www.youtube.com/watch?v=xy_7SzwsIjM) (2026-10-27)
- [Inside Managed Deep Agents](https://www.youtube.com/watch?v=Wb3hQaG_xf0) (2026-10-26)
- [Async subagents, 2026-11-05](https://x.com/hwchase17/status/2118464263497142576)
- [Async subagents and Stagehand, 2026-11-06](https://x.com/hwchase17/status/2118739844696277338)
- [Goal engineering, 2026-11-14](https://x.com/hwchase17/status/2121635683999883577)
- [Feedback scopes the goal, 2026-11-14](https://x.com/hwchase17/status/2121636034303905911)
- [LangSmith for coding agents, 2026-11-20](https://x.com/hwchase17/status/2123802088547250358)
- [Most runs are not human-triggered, 2026-11-20](https://x.com/hwchase17/status/2123853805276348782)
- [Inside LangChain's GTM agent](https://www.youtube.com/watch?v=ID6SE3eY3PY) (2026-11-24)
- [Who's Your Agent Acting For?](https://www.youtube.com/watch?v=fMA3UavzbLo) (2026-11-23)
- [We Open Sourced Our Design Brain](https://www.youtube.com/watch?v=emId9_O2sU8) (2026-11-23)
- [Harness updates from traces](https://www.youtube.com/watch?v=EoBi4486d24) (2026-12-01)
- [Context retrieval](https://www.youtube.com/watch?v=lpfenT47boI) (2026-12-01)
- [Engine Goals](https://www.youtube.com/watch?v=jQdwBmKmsqo) (2026-12-03)
- [Ticketing systems for agents, 2026-12-05](https://x.com/hwchase17/status/2129260263098679585)
- [Orange's agent stack](https://www.youtube.com/watch?v=eCgau90RSq0) (2026-12-07)
