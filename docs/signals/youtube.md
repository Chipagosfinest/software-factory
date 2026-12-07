# YouTube

*Refreshed 2026-12-07*

Running log of official YouTube channels for teams in [Practitioners](../practitioners/README.md), plus the teaching videos those channels published from 2026-09-03 through 2026-12-07. Newer entries are prepended.

## Research method

Checked 2026-12-07. A channel is listed only when its about page links to the team's own site, or its description names that site. Each video below was opened and attributed with YouTube's oEmbed (`author_url` on the official channel) and a published date from the channel's Atom feed. Takeaways are from the spoken content, except where noted. The 2026-11-04 Sentry entry uses the livestream description only. The 2026-11-30 entries are summarized from the video description and chapter titles in the official channels' Atom feeds. For the Stripe talk, the chapter title truncated in the feed was confirmed from the talk as dynamic tools. The 2026-12-07 entries are summarized from the video description and chapter titles in the official channels' Atom feeds, except the Cloudflare Connect sessions, which use the official transcripts published with those sessions. YouTube did not return caption tracks for the other videos in this pass. The Sentry channel (priority) published no new videos from 2026-12-01 to 2026-12-07. The channel previously listed as `@cursor_ai` now presents as Grok Build (`@grok_build`); oEmbed `author_url` for its December videos is that handle, and the channel id is unchanged (`UC6YYHJzM6PhZ2Yey9BQiUaw`). Name-only collisions are excluded, including `@sentryai` (a camera company at smartsentry.ai) and tutorial channels that reuse Amp, OpenCode, or Codeium in the handle. Teams with no verified channel are omitted, including Factory, Cognition, Amp, Cline, Aider, OpenHands, Roo Code, Runloop, Tessl, Magic, Tabnine, Mistral, and Paperclip.

## 2026-12-07

### Warp — Factory Blueprints, and three levels of formal verification

[Factories as code](https://www.youtube.com/watch?v=PV7m8p-fsxc) · [Formal verification](https://www.youtube.com/watch?v=V549brOY5ow) · 2026-12-01 and 2026-12-04

From the descriptions and chapter titles. Factory Blueprints define a software factory as code. The person sets the stages, the worker for each stage, and the human gates, and agents decide how work moves between them. Chapters cover stages, transitions, and gates, YAML, workers and agent sandboxes, and following work through the factory. Docs linked from the description: `docs.warp.dev/factories/blueprints/`.

The December 4 webinar walks through three levels of formal verification for everyday apps: property-based testing with fast-check, sequence model checking with TLA+, and proof-backed code with Bend and Lean. Chapters include a fast-check demo on a Markdown editor, a TLA+ demo of file-sync bugs, and a Q&A on skills and when this is overkill. The description says coding agents are patient enough to uncover bugs before ship if they are given those tools.

**Related:** [Warp](../practitioners/warp.md), [Verification](../patterns/verification/README.md), [Orchestration](../patterns/orchestration/README.md)

### LangChain — traces, goals, retrieval, and Orange's agent stack

[Harness from traces](https://www.youtube.com/watch?v=EoBi4486d24) · [Engine Goals](https://www.youtube.com/watch?v=jQdwBmKmsqo) · [Context retrieval](https://www.youtube.com/watch?v=lpfenT47boI) · [Orange](https://www.youtube.com/watch?v=eCgau90RSq0) · 2026-12-01, 2026-12-03, and 2026-12-07

From the descriptions. On December 1, Harrison Chase says a harness change should be reviewed by a person because it usually propagates to all users. LangSmith Engine clusters issues from traces, proposes fixes, opens pull requests, and adds tests and eval data points. The same day's retrieval video says Deep Agents reads large files about 100 lines at a time and offloads any tool result over about 20,000 tokens to a file. Chapters name three failure modes and a fix for each: search with glob and grep, semantic search, reading a page at a time, returning file paths instead of full results, filtering with subagents, and prompt injection plus out-of-date results.

On December 3, Ben Tannyhill introduces Engine Goals, in public beta. A person states an outcome. Engine turns it into a metric, picks traces, and recommends a change. In the demo, a go-to-market agent's drafted emails need edits. The metric is the share of emails reps send without edits. Engine compares edited drafts with drafts sent as written, finds claims about product capabilities the team does not support yet, and recommends a change to the drafting instructions. Engine is free for new LangSmith Plus users through the end of 2026.

On December 7, Usman Javaid, Group Chief AI Officer at Orange, tells Chase that Orange has more than 400 AI use cases in production. The description says Orange wants to reinvent processes rather than put agents on top of legacy ones, separates employee agents from business agents, standardizes some layers of the stack centrally and builds others bottom-up, and wants to own what it calls its enterprise cortex. His advice in the description is to experiment, and to get governance right before scaling agents.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Harness engineering](../patterns/harness-engineering/README.md), [Memory and knowledge](../patterns/memory-knowledge/README.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Grok Build — the Cursor channel, rewritten Agents Window, and multiplayer Projects

[Cursor is now Grok Build](https://www.youtube.com/watch?v=Yu6zWJ-xh9E) · [Meet Grok Build](https://www.youtube.com/watch?v=UkbI8NI83zg) · 2026-12-02 and 2026-12-06

oEmbed attributes both videos to Grok Build (`https://www.youtube.com/@grok_build`). They were published on the channel previously listed here as `@cursor_ai`. From the descriptions. Michael and Andrew say the Cursor app is now the Grok Build desktop app. The IDE, cloud agents, and model choice work as before. The rewritten Agents Window is built to run dozens of agents in parallel. The terminal UI runs on a new agent harness with third-party models, and the release includes multiplayer Projects.

The December 6 workshop description adds the mechanism. Matthew Shwery rewrote the Agents Window so heavy work is off the main UI thread. Asim Shrestha's unified terminal UI puts the Cursor CLI and the Grok Build CLI on one harness, with Pager Mode for parallel subagents and compatibility with existing sessions. Grok Build learns from usage, runs multi-step workflows through code mode, and tunes skills, plugins, and MCPs with a `/learn` skill. Fredrika Lindh describes team Projects as one shared space with shared memory, shared tasks, and a coordinator every member can message. The description says that is the setup the team used to build the rewrite. A chapter is titled "Q&A: turning agent corrections into enforceable rules."

**Related:** [Cursor](../practitioners/cursor.md), [Orchestration](../patterns/orchestration/README.md), [Memory and knowledge](../patterns/memory-knowledge/README.md), [Harness engineering](../patterns/harness-engineering/README.md)

### Linear — Cal.com's bug pipeline

[Video](https://www.youtube.com/watch?v=oY72PvPbEfc) · 2026-12-02

From the description. Matt Litherland, head of Product at Cal.com, joined with close to 600 small issues in triage. Engineers worked them on a support rotation, and the fixes took more time than the company could justify. Cal.com rebuilt the workflow around Linear Automations and Linear's cloud coding agent. Within a few weeks the backlog was at zero, and the team now gets through hundreds of tickets a week. The video follows one fix from a Slack message to a merged pull request.

**Related:** [Linear agents](../practitioners/linear-agents.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md)

### Kiro — shared crew, and memory that follows the person

[Shared Kiro Crew](https://www.youtube.com/watch?v=dYdiZsKmEOs) · [Memory across surfaces](https://www.youtube.com/watch?v=Fd2FaNBUWMU) · 2026-12-01

From the descriptions. Shared Kiro Crew is one agent workspace with a job that continues, not only a task. The description names a code review crew, a dependency crew, an on-call crew, and a feedback triage crew. A correction one teammate makes becomes a skill the whole crew uses. People decide what is approved and merged.

The memory walkthrough says one memory now carries across Kiro IDE, CLI, Kiro Web, the mobile apps, and Kiro Crew. The example is a pull-request naming convention. Kiro saves it in the IDE, Kiro Crew applies it in a pull request it opens without being told, and Kiro Web shows the same memory. Findings and preferences carry the same way. The description says memories can be brought over from another coding agent.

**Related:** [Kiro](../practitioners/kiro.md), [Memory and knowledge](../patterns/memory-knowledge/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Google Cloud — CodeMender on the agent push path

[Pre-push hooks](https://www.youtube.com/watch?v=__wCl1C8ZYs) · [Secure coding loop](https://www.youtube.com/watch?v=yWZFXxyJ8NI) · 2026-12-01

From the descriptions and chapter titles. Aron Eidelman puts CodeMender on the local loop. Threat-modeling and test-driven skills live in `.agents/skills`. A `PreToolUse` hook in `hooks.json` intercepts `git push`. Fast `cm fix` checks run with local unit tests before code leaves the machine. `cm verify` is the slower path.

The follow-up walks an end-to-end loop. An agent writes a threat model and tests, passes the pre-push scans, and escalates unpatched findings to isolated `cm verify` exploit sandboxes. Work-in-progress branch pushes can use `--no-verify`. A GitHub Action connects the same checks to pull-request review. A chapter is titled "the remediation funnel and human-in-the-loop review."

**Related:** [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md), [Harness engineering](../patterns/harness-engineering/README.md)

### JetBrains — Air, in four minutes

[Video](https://www.youtube.com/watch?v=BRfArTPbVJA) · 2026-12-01

From the description and chapter titles. Kirill Skrygan demos JetBrains Air: any agent in the IDE, including Junie, sessions locally, in a worktree, or in Air Cloud with the laptop closed, a cloud console, and a mobile app. Eco Mode sends simpler tasks to simpler models. The description says that keeps quality and spends 2–3x fewer tokens. Air Teams automations are pipelines that triage issues, fix them, and review the fixes. About 80 teams at JetBrains use them every day. Air Governance shows which agents people use, sets limits per team or role, and supports bring-your-own key.

**Related:** [JetBrains Junie](../practitioners/jetbrains-junie.md), [Orchestration](../patterns/orchestration/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Cloudflare Connect — agents as distributed systems, Figma's sandboxes, and Code Mode

[Distributed systems](https://www.youtube.com/watch?v=yDoGEqXzR9c) · [Figma Nimbus](https://www.youtube.com/watch?v=KdOr3vm_oaM) · [Code Mode](https://www.youtube.com/watch?v=5F23RcxICrs) · 2026-12-04 and 2026-12-05

From the official transcripts. Sunil Pai says a Cloudflare Agents SDK timeout killed a customer run that was approaching two hours, across three deploys, because he had treated a long run as a hang. He says time was the wrong boundary. He personally knows of a customer doing about 200 deploys a day, and has heard of one in the four digits. Project Think, shipped in April, was an opinionated agent loop on Durable Objects. Crash recovery, idempotency, split brain, and waiting days for a person are the old distributed-systems problems. The Agents SDK persists `.state`, SQL, schedules, and alarms across hibernation, and does not persist ordinary JavaScript fields, `setTimeout`, or in-flight fetches. One Durable Object alarm fans out to a SQLite table of tasks. He says the Cloudflare API is 1.17 million tokens of context, which no current inference provider can hold, and that code mode brings that to 1,000 tokens. Dynamic Workers keep the API key out of the agent's reach. His five rules are one agent per Durable Object, idempotency keys, writing work into a database, budgeting work rather than time, and Dynamic Workers for what the agent can touch.

Pratik Agarwal, a founding engineer on Figma's sandbox platform Nimbus, says Figma Make runs the agent, a dev server, and a browser preview as three steps. A namespace is the JSON contract a product team gives the platform: image, CPU, memory, concurrent capacity, ports, environment, and network policy. A routing key ties a user session to one sandbox so concurrent prompts do not split-brain. A Cloudflare Worker routes to a Durable Object, which starts the container. A daemon he calls Sandbox Z supervises processes, proxies, and health. The preview URL is decoded by a Worker back to that Durable Object, for HTTP and WebSockets. Figma runs tens of thousands of sandboxes across 15 or 20 AI workloads. Provisioning on demand was 5 to 12 seconds at p99. A warm pool per namespace, filled before the prompt is submitted once the user starts typing, brings that under a second. A reconciler health-checks the pool. Pool size follows demand, between the minimum and maximum the product team set.

Rhys Sullivan, founder of Executor, says one tool is fine, five is getting there, about half the context window at 100 tools is names and schemas, and 1,000 tools does not fit. A bash tool does not reduce the tool count. It moves search, chaining, and filtering into a shell, and it pulls in a Unix permission model to call an API. Code Mode turns tools into TypeScript the model can search and call. He names three places to run it: OpenCode's interpreter, which does not execute JavaScript, Cloudflare Dynamic Worker Loaders, and QuickJS, which Pi uses. In the demo, a refund under $20 is an approval rule in that code, and skills are defined in the same bundle. A gateway holds tools and permissions outside the harness so every harness sees the same access.

**Related:** [Cloudflare Sandbox](../practitioners/cloudflare-sandbox.md), [Background agents](../patterns/background-agents/README.md), [Harness engineering](../patterns/harness-engineering/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Datadog — Bits Detection is not "send a signal, get a decision"

[Video](https://www.youtube.com/watch?v=Ol7PJwhQUZg) · 2026-12-01

From the description. Samantha Scaglione, product manager for Bits Detection, says the first idea was to send a signal to an LLM and get a decision back. Detecting an anomaly and deciding it is an incident are different problems. Watchdog uses statistical methods for anomalies. Impact needs deployments, dependencies, and user experience. The description says the hard part was the system around the model: evaluations, datasets, and guardrails for reliability and cost, and deterministic rules that filter and enrich context before the LLM reasons. The architecture she describes is a hybrid of those rules and the model, balancing cost, latency, and scale.

**Related:** [Datadog Bits](../practitioners/datadog-bits.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

## 2026-11-30

### Stripe — Making Stripe APIs work for agents

[Video](https://www.youtube.com/watch?v=9ebdbOLm5xs) · 2026-11-25

The description says Stripe's API has more than 500 endpoints, and that handing every one to an agent as an MCP tool did not work. Vincenzo Chianese, an engineer at Stripe, shares what the team learned building mcp.stripe.com. The talk was recorded at the Stripe developer meetup in New York on 2026-10-22. Chapters cover why MCP is not five easy steps, exposing everything, a terminology mismatch, and client tool freezing. The talk names the solution dynamic tools.

**Related:** [Stripe Minions](../practitioners/stripe-minions.md), [Harness engineering](../patterns/harness-engineering/README.md)

### LangChain — Inside LangChain's GTM agent: one agent, 47 use cases

[Inside LangChain's GTM agent](https://www.youtube.com/watch?v=ID6SE3eY3PY) · [Who's Your Agent Acting For?](https://www.youtube.com/watch?v=fMA3UavzbLo) · [We Open Sourced Our Design Brain](https://www.youtube.com/watch?v=emId9_O2sU8) · 2026-11-24

The description says Danny Lambert, who leads GTM engineering, talks with Julia Schottenstein about an agent built on Deep Agents. It started by drafting personalized emails for inbound leads. It is now one central agent with 47 graphs that half the company uses weekly. Requests are routed by role before they reach the harness. LangSmith Engine found a change that made contact enrichment about 40% cheaper. The agent drives about 46 meetings a week at $170 per meeting. Drafted replies go out in under three minutes, against five and a half hours by a rep.

Two videos from 2026-11-23, also from the descriptions: "Who's Your Agent Acting For?" says Managed Deep Agents sets access control by the channel the agent is called from, so personal memories and credentials in a Slack direct message stay out of shared channels, and a missing on-behalf-of token triggers a human-in-the-loop pause to authenticate. "We Open Sourced Our Design Brain" says Content Studio, LangChain's Slack design agent, is now open source, with 3,000+ assets. Graphics are HTML pages and videos are animation timelines, so the work stays editable. It runs on Deep Agents with Managed Deep Agents on LangSmith, and a sandbox per Slack thread.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Memory and knowledge](../patterns/memory-knowledge/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Vercel — Should Agents Get Their Own Message Board? | PTFW Ep. 2

[Video](https://www.youtube.com/watch?v=DPqWxjibwuY) · 2026-11-23

Malte Ubl and Andrew Qu. The description says Malte made Vercel's CI 99.6% faster that week, and that the change had not yet landed. Chapters include "54 PRs to optimize Next.js," "100 subagents on Vercel Sandbox," "Landing the PRs and donating tokens," and "Do agents still need an @-mention?". They also cover device-bound cookies (DBSC) and DPoP for CLIs, and threat models for agents and CLIs.

**Related:** [Vercel](../practitioners/vercel.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

## 2026-11-23

### Stripe — Minions ship 9,000 pull requests a week, and argue before the pull request

[9,000 pull requests a week](https://www.youtube.com/watch?v=Yuo2V3f0ltY) · [Why the agents argue](https://www.youtube.com/watch?v=Ev47nMM5Jf4) · 2026-11-19

A developer-productivity engineer (the first talk does not give a name) says about 5% of Stripe engineers work on developer productivity. Minions are one-prompt-to-pull-request agents with no conversation. Orbit is the in-house web app for agentic engineering, and Explorer is its cloud-hosted harness. Explorer stays online and starts Minion compute, per-branch devboxes treated as cattle, only when it needs to write code. The reasons given for building in-house are that code is already written on VMs, Stripe wants to stay model-agnostic, and every engineer-agent conversation stays inside Orbit. Most services now include a `test.md` that tells an agent how to test that service. With synthetic test data, a Minion can start the service, open the UI in a browser, and return before-and-after screenshots.

Gru is an on-box adversarial reviewer. It argues with the Minion before anything is pushed to CI, which the talk calls expensive because it runs millions of unit tests. Review takes longer up front. At scale, pull requests merge about 20 minutes faster. Orbit is about four months old, used weekly by 92% of engineers, and about 50% of pull requests pass through it. Minions produce about 9,000 pull requests a week, about 20% of all pull requests, up from about 1,000 at the speaker's previous talk. Owning the harness lets the team change behavior overnight across almost 300 million lines. The example is a deterministic "slim down tests" phase after models started writing too many tests. The stated lessons are that one standard path beats ten custom tools, and that review and verification, not code generation, are the bottleneck.

Mark Doyle, in the second talk, says Minions start from events and run until the pull request is complete. They report back only once CI is green, including Stripe's nearly 3 million Ruby unit tests, and once the agent has run the code or opened the UI. Work that needs many rounds, such as front-end design where the idea has to meet reality, stays on interactive harnesses such as Claude Code or Codex. The harness stays thin around the model and still enforces how agents use CI and testing. Doyle says leaving that to chance would give uneven productivity and expensive CI across thousands of engineers. Doyle's account of Gru is that it runs on the same box, looks for defects, cross-service dependencies, and ways to shrink the diff, and the Minion can accept or push back until they agree. He says pull requests then merge about 15–20 minutes faster on average. One Slack investigation of slow tool calls in the Minions harness produced a flame graph and 10–15 optimization pull requests within a week. Stripe also hands Minions long product-level specs for multi-pull-request, multi-codebase work. Tasks have grown from small chores to work that takes a day or several days.

**Related:** [Stripe Minions](../practitioners/stripe-minions.md), [Background agents](../patterns/background-agents/README.md), [Harness engineering](../patterns/harness-engineering/README.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### GitHub — The factory mindset: agentic workflows in production

[Video](https://www.youtube.com/watch?v=TYhsC-S-Fx0) · 2026-11-23

Peli describes the GitHub Agentic Workflows repository as a factory that builds and maintains itself. More than half of its pull requests are started by agentic workflows running in Actions, about 700 issues came from users, and the repository handles thousands of pull requests a month in small, short-lived increments. Workflows are markdown that declares intent, guardrails, and security, then compiled into GitHub Actions. The sandbox runs with zero secrets, filtered egress, and read gating. The app applies the writes. The agent does not write to the repository directly. The pull-request loop runs agentic reviewers for testing, maintenance, and docs, then a "sous chef" finisher that applies their feedback, then a human decision. Daily improvers wake up to fix one category of slop, such as duplicate code, in a small pull request. A central agentic-ops effort is being built to run campaigns across thousands of repositories.

Tim Mason, principal engineer at Marks & Spencer, says a pilot on one repository found 123 issues in a day, solved 77 the same day, and raised test coverage above 90%. Marks & Spencer then built an agentic control plane for about 5,000 repositories: a curated catalog of approved workflows, one-click deploy via pull request, version tracking, OpenTelemetry routing, per-repository config, and a token-exchange endpoint that issues repository-scoped tokens in place of personal access tokens. A CI doctor diagnoses failed pipelines, and the finisher prioritizes that diagnosis. The workflows do not build or run the tests themselves. Reported results: 200+ repositories, 1,000+ deployments, about 4,000 issues raised and 2,000+ addressed, 2,000+ pull requests, and 1,087 review comments, of which 700+ were high or critical. See [Marks & Spencer](../practitioners/marks-and-spencer.md).

Paul Sayda, CTO of Provation, says they lifted an existing developer harness into Actions. It grew to 71 agents, 32 trigger workflows, and six entry points on one governed process. They turned it off briefly when billing moved to usage-based pricing and they could not show the value. OpenTelemetry instrumentation then cut AI pipeline cost by 90%. He also cites 2.5× more customer value.

**Related:** [GitHub Copilot](../practitioners/github-copilot.md), [Marks & Spencer](../practitioners/marks-and-spencer.md), [Background agents](../patterns/background-agents/README.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Cursor — Coordinating agents on large-scale work with Projects

[Video](https://www.youtube.com/watch?v=m1TbcQjPhNw) · 2026-11-17

Ari, a product manager, describes four stages: assistance, then synchronous agents with turns of 30 seconds to 5 minutes, then parallelism with turns of 25–30 minutes or more, where people typically ran 3–5 agents at most and more often 2–3, then orchestration. In a Project the person talks to a coordinator, which spawns workers. Workers report decisions back, and the coordinator pushes a change, such as a schema change, out to the other workers. In a multiplayer Project, several people's coordinators share a context store (docs, plans, decisions, artifacts, memories, and a task board) and can message each other to split work and avoid conflicts. Internal use is described as 5–10× more productive, best in pods of 3–8 people, and coordinators are said to resolve 99% of input-collaboration issues themselves. One internal project had 11 people ship 972 pull requests in 15 days, about 65 a day.

The setup he recommends connects docs (Notion via MCP), a task tracker, Slack or Teams, and data sources (Datadog, Sentry, PagerDuty, Snowflake or Databricks), and defines verification loops up front. Cursor's own loop requires video in the pull request for UI changes, non-draft pull requests, and agents that watch CI for Bugbot or security-review comments and for merge conflicts. Each product area has a skill that confirms a feature works, including one that drives the Cursor UI programmatically in place of computer use. An agentic code-owners policy scores pull-request risk and pulls in a human for changes such as a database schema, while flagged UI changes may skip human review. Coordinators can also start a local agent when credentials exist only locally, and they remember that preference.

**Related:** [Cursor](../practitioners/cursor.md), [Orchestration](../patterns/orchestration/README.md), [Memory and knowledge](../patterns/memory-knowledge/README.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### GitHub — How Copilot is tuned for each new model

[Video](https://www.youtube.com/watch?v=JSC8eVojIWY) · 2026-11-18

Julia, a product manager on GitHub Copilot, defines an agent as a model plus a harness. The harness is the system prompt, which tools are exposed and how their schemas are written, and the agent loop. The same model in a different harness can produce very different quality. Copilot onboarded 25 new models this quarter and treats choice across vendors as core. The team meets model providers weekly. For each model it onboards the model to the Copilot API, tunes the harness, runs offline evals, and dogfoods before launch. Findings go back to the provider, which sometimes returns an updated checkpoint or advice, such as a model being "lazy" about calling a certain tool.

Offline evals run a curated benchmark set against Copilot's harness and against competitors, on a regression cadence, a daily cadence, and a weekly competitive cadence. Two public benchmarks are posted at benchmark.github.com. The talk names one of them as Terminal Bench 4. The transcript leaves the other name unclear, so it is not recorded here. Online experiments start from a hypothesis and a pull request, have to pass offline evals, ship to staff first, and then to the public. They are judged on engagement (including people switching away from a model), task success, latency, and tokens and cost per user. Her conclusions are that the harness is the product and that evaluation never stops.

**Related:** [GitHub Copilot](../practitioners/github-copilot.md), [Harness engineering](../patterns/harness-engineering/README.md), [Verification](../patterns/verification/README.md), [Self-improvement](../patterns/self-improvement/README.md)

### Sentry — Changelog Live: Seer Agent

[Video](https://www.youtube.com/watch?v=wWD-bAu8hyg) · 2026-11-19

Serge, on the developer experience team, and Lazar Nikolov demo Seer. Seer, originally Autofix, now runs as Seer Agent in the Sentry UI and in Slack. In the demo it writes log-filter regular expressions and finds issues to assign, and it asks for approval before it acts. Connectors pull context from Datadog, Google Cloud, Grafana, and Linear. A GitLab integration is in early beta. Autofix still goes from an issue to a root-cause analysis, a plan, code, and a pull request. People can tag Seer in a GitHub pull-request comment to request changes. It keeps watching the pull request and fixes failing checks. The presenters call that a self-healing loop.

Onboarding a project now yields one prompt for any coding agent. That installs a Sentry CLI which bundles an MCP server with persistent auth, and the agent instruments the app. The demo builds a custom autofix agent with Claude Managed Agents and the Sentry MCP, triggered by a webhook on new issues. Its OpenTelemetry traces (duration, tokens, cost, and tool calls) go to Sentry's Explore → Agents view, with filters so collection can be limited for privacy. Seer can query those traces, for example to find frustrated chatbot users over 7 days. The CLI and MCP can also export agent traces to an evals tool.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md), [Self-improvement](../patterns/self-improvement/README.md)

## 2026-11-16

### LangChain — Building Jarvis: JPMC's Agent Building Assembly Line

[Video](https://www.youtube.com/watch?v=VpHYPfvfy0o) · 2026-11-16

David Odomirok, Tony Wu, and Jane Xue describe Jarvis at JPMorgan Chase as an assembly line for agents, not a single agent. The one agent that took months last year now takes minutes. Skills on the line are replaceable across software, agent, and production work, including the harness, the sandbox, and where it is deployed. A new agent starts able to do about 20–30% of the job. Offline evals pair a good case with a boundary the agent must not cross. Online checks look for numbers and claims that are not in the input, and for answers that miss the question. People sample the output and take judge escalations, and that feedback is stored as business skills. The subject-matter expert leads the agent team.

**Related:** [JPMorgan Chase Jarvis](../practitioners/jpmc-jarvis.md), [Harness engineering](../patterns/harness-engineering/README.md), [Verification](../patterns/verification/README.md), [Orchestration](../patterns/orchestration/README.md)

### Warp — How to fix the code review bottleneck (full walkthrough)

[Video](https://www.youtube.com/watch?v=uPCH2axUpbc) · 2026-11-12

The walkthrough is explicit that the goal is not auto-merge. Review runs in a separate context window and sends findings back inside the pipeline, with a cap of about three to five rounds and a way to stop and ask a person, rather than posting every pass on GitHub. On Warp's own benchmark, that loop raised accuracy and cost. On their task the cost was 3x, so the factory lets the agent skip the loop when the change looks low risk. The merge-risk skill checks five things: alignment with the request, blast radius and sensitive paths, whether the change was verified, what a rollback would cost, and how an incident would be detected. Computer use runs in a sandbox the team controls, and the recording is what the reviewer is shown.

**Related:** [Warp](../practitioners/warp.md), [Verification](../patterns/verification/README.md)

### OpenAI — Harness-as-a-Service: Building with the Agents API | DevDay 2026

[Video](https://www.youtube.com/watch?v=b7l_Dhe1h8M) · 2026-11-11

The Agents API is the Codex harness run as a service. The caller sets the tools, the data, the instructions, and the environment, either an OpenAI sandbox or their own, and OpenAI runs the harness. The three problems they walk through are keeping the harness off the machine that executes commands, showing turns for a path the product cannot predict, and resuming after a server is replaced, including not replaying a command whose result was lost. The rebooking demo loads a skill, caps concurrent sub-agents at two, and leaves a ticket hold for a person to confirm. Notion, Rakuten, and Bain are named as users. Bedrock managed agents use the same core inside AWS.

**Related:** [OpenAI Codex](../practitioners/openai-codex.md), [Harness engineering](../patterns/harness-engineering/README.md)

### OpenAI — What Will You Build With Coding Agents That Don't Quit? | DevDay 2026

[Video](https://www.youtube.com/watch?v=U1IVZy9FhVQ) · 2026-11-11

An OpenAI engineer on engineering acceleration describes a Codex agent that watched CI for six weeks, more than 1,000 hours, from a starting prompt of about 200 words that stated the goal and the tradeoffs. After about four days he had the main thread hand the slow debugging to sub-agents. The talk reports more than 100 pull requests a week, more than 1,000 commits, more than 600 Slack messages, and more than 213 fixes the agent merged itself, with just under half a million tool calls and more than 5,800 sub-agent sessions. The cost worked out to about $32 an hour, then about $16 an hour on a later model. It was most productive across a five-day stretch when he sent no messages. When it was unsure about deleting a test, it started another agent to review that change before asking a person.

**Related:** [OpenAI Codex](../practitioners/openai-codex.md), [Verification](../patterns/verification/README.md), [Orchestration](../patterns/orchestration/README.md)

### GitHub — Inside the Microsoft Copilot Harness: Customizing AI Agents

[Video](https://www.youtube.com/watch?v=STVHfSaSw7o) · 2026-11-10

Patrick Nikoletich says the Copilot SDK is used more for non-coding work than for coding, and that a team can replace the default harness, including its identity, prompt sections, tools, permissions, and skills. The demo is a pool of workers in their own containers on a local Docker host. An inference gateway holds the credentials, so the agent does not, and a sandbox can mask credentials and limit the network. Agent Host Protocol tunnels a CLI into that environment. A direct-to-Azure mode does not pass through GitHub. A session is a workspace, not one repository, so the agent can clone more than one repo. Harness 2.0 is described as a Rust rewrite, with the protocol included in the SDK.

**Related:** [GitHub Copilot](../practitioners/github-copilot.md), [Harness engineering](../patterns/harness-engineering/README.md), [Governance and safety](../patterns/governance-safety/README.md)

### Replit — Replit Monitoring Agent | Your On-Call Engineer

[Video](https://www.youtube.com/watch?v=9kd0qQfRwTA) · 2026-11-09

Replit's monitoring agent is turned on with one switch in a project's publishing settings. It reads usage traffic, error messages, publishing logs, and page-load times together, investigates the way an on-call engineer would, and can publish a fix. The person chooses whether to review that change or to turn on auto-publish, which deploys a validated fix to production.

**Related:** [Replit Agent Habitat](../practitioners/replit-agent-habitat.md), [Verification](../patterns/verification/README.md), [Self-improvement](../patterns/self-improvement/README.md)

## 2026-11-09

### Qodo — Qodo Hackathon — Day 5: A Factory That Improves

[Video](https://www.youtube.com/watch?v=sc-Dnzl_VUw) · 2026-11-09

Week one of Qodo's software-factory hackathon covered setup, verification of factory output, and a first self-improvement step that suggests rules. The framing is that a factory needs a mechanism to improve, with a human deciding what counts as improvement. Week two shifts review capabilities left into earlier stages.

**Related:** [Qodo](../practitioners/qodo.md), [Self-improvement](../patterns/self-improvement/README.md)

## 2026-11-08

### GitHub — 17 agents, one SDLC: How Levi Strauss reimagined development on GitHub

[Video](https://www.youtube.com/watch?v=-GpxKKgoWWg) · 2026-11-08

Jenny Patchen (Levi Strauss & Co.) describes rebuilding the SDLC around 17 agents on GitHub. The Back Pocket store-stylist app rebuild took about 2.5 months, compared with 9 months for the legacy app. Specialist agents each push a labeled fix commit with a consolidated summary, and a human approves and merges.

**Related:** [Levi Strauss](../practitioners/levi-strauss.md), [GitHub Copilot](../practitioners/github-copilot.md), [Verification](../patterns/verification/README.md), [Governance and safety](../patterns/governance-safety/README.md)

## 2026-11-06

### Sentry — Agent Trace Investigation with Seer

[Video](https://www.youtube.com/watch?v=Ks51wPYmM3c) · 2026-11-06

Agent tracing in Sentry shows tool and model calls, agent handoffs, and full input and output transcripts. From a checkout failure, Seer follows the user journey to an inventory root cause. Autofix then forms a plan, pushes code changes to the connected repo, and drafts a pull request for team review.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md), [Verification](../patterns/verification/README.md)

## 2026-11-05

### Warp — Warp Factories complete walkthrough

[Video](https://www.youtube.com/watch?v=gdFqUnD19lw) · 2026-11-05

Five out-of-the-box agents are led by a Factory Foreman that orchestrates a task and delegates to sub-agents. Each agent picks harness, model (including bring-your-own inference), host, runner, MCPs, and secrets, and the whole factory is defined as code so its own agents can change that configuration. Automations trigger from Slack, GitHub pull request reviews, schedules, and custom webhooks, and one task is reachable from Slack, Jira, and GitHub with a timeline of artifacts and screen captures. A dashboard score can feed a self-improvement loop that proposes config changes, and benchmarks on the team's own factory work choose models and custom routers.

**Related:** [Warp](../practitioners/warp.md), [Orchestration](../patterns/orchestration/README.md), [Self-improvement](../patterns/self-improvement/README.md)

## 2026-11-04

### Sentry — Where Did My Tokens Go? Tracing Claude Agents with OpenTelemetry and Sentry

[Video](https://www.youtube.com/watch?v=p8kpOePCsAM) · 2026-11-04

The livestream description says agent cost is more than the model call: when a tool call hits a slow or broken backend, the agent retries, and every retry costs tokens, so one connected trace is needed to see spend that starts in an API or database. Anthropic's CJ Avilla sent Claude Platform OpenTelemetry data to Sentry and found an old project still burning tokens.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md), [Agent safety and cost control](../patterns/governance-safety/agent-safety-cost-control.md)

## 2026-11-03

### OpenAI — Qodo brings company context into Codex code review

[Video](https://www.youtube.com/watch?v=yC72iQx6rM0) · 2026-11-03

Qodo positions itself as context and review for Codex across the whole software, including across two Git providers, so review catches P0 bugs. Developers in the video want bug resolution to run as an automatic loop instead of manually invoking agent skills.

**Related:** [Qodo](../practitioners/qodo.md), [OpenAI Codex](../practitioners/openai-codex.md), [Verification](../patterns/verification/README.md)

## 2026-11-02

### Warp — How to build an agentic self improvement loop

[Video](https://www.youtube.com/watch?v=PMRlYAB8kkI) · 2026-11-02

Ben, Warp's DevEx engineering lead, describes an inner factory loop: intake from Slack, GitHub, or Linear, triage (research and dedupe), an optional spec with a human, implementation, verification (computer use or Playwright end to end), adversarial review, ship, and monitoring such as Sentry that files new issues. The outer loop stores factory conversations, scores them (or a sample) with separate agents on 0-to-1 rubrics, and on a cron passes only failures to a self-improvement agent that looks for common failure patterns.

**Related:** [Warp](../practitioners/warp.md), [Self-improvement](../patterns/self-improvement/README.md), [Verification](../patterns/verification/README.md)

## 2026-10-30

### Qodo — Can You Trust What Your Software Factory Ships?

[Video](https://www.youtube.com/watch?v=niH78HK0dUk) · 2026-10-30

On Qodo's show, Momentic's CEO argues that once generation is cheap the factory bottleneck is verification, and that generated tests can be written or edited to pass rather than to specify behavior.

**Related:** [Qodo](../practitioners/qodo.md), [Verification](../patterns/verification/README.md)

## 2026-10-27

### LangChain — How to Build Agents That Improve Over Time: Model, Harness, Context

[Video](https://www.youtube.com/watch?v=xy_7SzwsIjM) · 2026-10-27

An agent is a model, a harness, and context. Improvement can be manual, human-approved, or automated; fully automated improvement is described as not available. `smithtune` pulls LangSmith trajectories for supervised fine-tuning. A harness change read from traces should stay human-reviewed because it applies to every user.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Harness engineering](../patterns/harness-engineering/README.md)

### OpenAI — Getting a Head Start with Codex

[Video](https://www.youtube.com/watch?v=lPZQrVFcz3c) · 2026-10-27

Mitchell Hashimoto describes ending the day by dispatching Codex agents for landscape research and for prototypes of features that are not fully specified, so the next session starts from that output.

**Related:** [OpenAI Codex](../practitioners/openai-codex.md), [Background agents](../patterns/background-agents/README.md)

## 2026-10-26

### LangChain — Inside Managed Deep Agents

[Video](https://www.youtube.com/watch?v=Wb3hQaG_xf0) · 2026-10-26

Deep Agents is a base harness: filesystem plus sandbox, skills and memory, large tool output stored on the filesystem, sub-agents, and human approval. Managed Deep Agents runs that harness on LangSmith Deployment, including durable execution and a task queue, so the team owns the business logic rather than that runtime.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Deep Agents](../patterns/harness-engineering/deep-agents.md)

## 2026-10-23

### Sentry — Powering Warp Factories with Sentry

[Video](https://www.youtube.com/watch?v=Shqcc2aRTGY) · 2026-10-23

Warp's developer-experience lead defines a software factory as one shared cloud sandbox (agreed models, skills, and automations from a backlog or Slack) instead of a per-laptop agent setup. The line is triage, a planning step that can stop for a human, implementation, verification, and adversarial review before the pull request. Verification includes a computer-use agent that records the clicks and cuts them to a short review video. After ship, the agent is supposed to watch Sentry alerts and user-session recordings and propose the next tasks.

**Related:** [Warp](../practitioners/warp.md), [Sentry Seer](../practitioners/sentry-seer.md), [Orchestration](../patterns/orchestration/README.md)

## 2026-10-15

### Sentry — How Sentry debugs its own AI agents

[Video](https://www.youtube.com/watch?v=rUlnhU0de7A) · 2026-10-15

On an issue, Seer Autofix runs a root-cause analysis and a plan, then either edits the code itself or hands the plan to a connected harness (Claude Code, Cursor cloud agents, or GitHub Copilot). That path can run when a new issue arrives. Production traces are an input to Sentry's own evals.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md), [Verification](../patterns/verification/README.md)

## 2026-10-08

### Sentry — Debugging Agents in Different Environments

[Video](https://www.youtube.com/watch?v=0NEWeW0Opfk) · 2026-10-08

Agent traces are span trees, and a failure can be a wrong answer rather than an HTTP error. The walkthroughs are a store chatbot, a Slack agent that opens pull requests, and a CI review agent. Dashboards and alerts are how those regressions, including agent spend, get caught.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md), [Verification](../patterns/verification/README.md)

## 2026-10-07

### Sentry — Seer Agent: Get Answers. Take Action.

[Video](https://www.youtube.com/watch?v=DCH1sQ2S2BQ) · 2026-10-07

From Slack or inside Sentry, Seer Agent answers from deploy data: which pull requests and commits shipped in a release, and which new issues followed. It can then build a dashboard for that error rate, comment, and assign issues. It uses the caller's permissions and asks before it changes anything.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md)

## 2026-09-24

### Sentry — Protecting releases, fixing bugs with Sentry and LaunchDarkly

[Video](https://www.youtube.com/watch?v=uyesTWSDllI) · 2026-09-24

LaunchDarkly's release-automation lead says agents increase the code humans are asked to review, and that review cannot absorb that volume. The session treats feature flags and telemetry as the release path when a change goes wrong. Sentry's page for the same livestream says the walkthrough wires Sentry into a guarded release, rolls back the broken feature, and deploys a Seer Autofix.

**Related:** [Sentry Seer](../practitioners/sentry-seer.md), [Verification](../patterns/verification/README.md)

## 2026-09-14

### Sourcegraph — Introducing Agentic Batch Changes

[Video](https://www.youtube.com/watch?v=kY0_rRtJ8BM) · 2026-09-14

Agentic Batch Changes is described as generally available. In the demo, one request to fix SQL injections is applied across five repositories in Python, TypeScript, Go, and Java, with tests added and a pull request per repo. Existing checks stay in place. If a build breaks, the agent continues. Nothing merges on its own.

**Related:** [Sourcegraph](../practitioners/sourcegraph.md), [Orchestration](../patterns/orchestration/README.md)

## Verified channels

Handles to open for first-party video. **Top signal** marks a channel with an entry in the log above. The who-note is the channel's public role.

### Top signal

[@Sentry-monitoring](https://www.youtube.com/@Sentry-monitoring) (Sentry) · [@warpdotdev](https://www.youtube.com/@warpdotdev) (Warp) · [@LangChain](https://www.youtube.com/@LangChain) (LangChain) · [@OpenAI](https://www.youtube.com/@OpenAI) (OpenAI) · [@Sourcegraph](https://www.youtube.com/@Sourcegraph) (Sourcegraph) · [@QodoAI](https://www.youtube.com/@QodoAI) (Qodo) · [@GitHub](https://www.youtube.com/@GitHub) (GitHub) · [@replit](https://www.youtube.com/@replit) (Replit) · [@grok_build](https://www.youtube.com/@grok_build) (Grok Build; the channel previously listed as @cursor_ai) · [@StripeDev](https://www.youtube.com/@StripeDev) (Stripe Developers) · [@VercelHQ](https://www.youtube.com/@VercelHQ) (Vercel)

### Labs and vendors

[@Sentry-monitoring](https://www.youtube.com/@Sentry-monitoring) (Sentry) **top signal** · [@OpenAI](https://www.youtube.com/@OpenAI) (OpenAI) **top signal** · [@anthropic-ai](https://www.youtube.com/@anthropic-ai) (Anthropic) · [@LangChain](https://www.youtube.com/@LangChain) (LangChain) **top signal** · [@grok_build](https://www.youtube.com/@grok_build) (Grok Build; was @cursor_ai) **top signal** · [@GitHub](https://www.youtube.com/@GitHub) (GitHub) **top signal** · [@Sourcegraph](https://www.youtube.com/@Sourcegraph) (Sourcegraph) **top signal** · [@VercelHQ](https://www.youtube.com/@VercelHQ) (Vercel) **top signal** · [@replit](https://www.youtube.com/@replit) (Replit) **top signal** · [@kirodotdev](https://www.youtube.com/@kirodotdev) (Kiro) · [@warpdotdev](https://www.youtube.com/@warpdotdev) (Warp) **top signal** · [@linear](https://www.youtube.com/@linear) (Linear) · [@JetBrainsTV](https://www.youtube.com/@JetBrainsTV) (JetBrains) · [@windsurf](https://www.youtube.com/@windsurf) (Windsurf) · [@poolsideai](https://www.youtube.com/@poolsideai) (Poolside) · [@lovable](https://www.youtube.com/@lovable) (Lovable) · [@Boltdotnew](https://www.youtube.com/@Boltdotnew) (Bolt.new) · [@googlecloudtech](https://www.youtube.com/@googlecloudtech) (Google Cloud) · [@Grok](https://www.youtube.com/@Grok) (xAI; about page links to x.ai) · [@Databricks](https://www.youtube.com/@Databricks) (Databricks) · [@Composio](https://www.youtube.com/@Composio) (Composio)

### Open-source builders

[@continuedev](https://www.youtube.com/@continuedev) (Continue; the channel says it was acquired by Cursor) · [@Kilo-Code](https://www.youtube.com/@Kilo-Code) (Kilo) · [@goose-oss](https://www.youtube.com/@goose-oss) (goose; links to github.com/block/goose) · [@charmcli](https://www.youtube.com/@charmcli) (Charm) · [@nimbalyst](https://www.youtube.com/@nimbalyst) (Nimbalyst)

### Infra

[@ModalLabs](https://www.youtube.com/@ModalLabs) (Modal) · [@e2b-dev](https://www.youtube.com/@e2b-dev) (E2B) · [@daytonaio](https://www.youtube.com/@daytonaio) (Daytona) · [@browserbase](https://www.youtube.com/@browserbase) (Browserbase) · [@cloudflare](https://www.youtube.com/@cloudflare) (Cloudflare) · [@CloudflareDevelopers](https://www.youtube.com/@CloudflareDevelopers) (Cloudflare Developers) · [@Morphllm](https://www.youtube.com/@Morphllm) (Morph) · [@relace_ai](https://www.youtube.com/@relace_ai) (Relace) · [@Harnessio](https://www.youtube.com/@Harnessio) (Harness)

### Review and eval

[@CodeRabbitAI](https://www.youtube.com/@CodeRabbitAI) (CodeRabbit) · [@greptileai](https://www.youtube.com/@greptileai) (Greptile) · [@withgraphite](https://www.youtube.com/@withgraphite) (Graphite; links to graphite.com) · [@QodoAI](https://www.youtube.com/@QodoAI) (Qodo) **top signal** · [@DatadogHQ](https://www.youtube.com/@DatadogHQ) (Datadog)

### Enterprise engineering

[@StripeDev](https://www.youtube.com/@StripeDev) (Stripe Developers) **top signal** · [@shopifydevs](https://www.youtube.com/@shopifydevs) (Shopify developers) · [@UberEngineering](https://www.youtube.com/@UberEngineering) (Uber Engineering) · [@strongdm](https://www.youtube.com/@strongdm) (StrongDM)
