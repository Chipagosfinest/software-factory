# X Insights

*Refreshed 2026-12-07*

Running log of insights those teams publish on X. Newer collection runs are prepended above older ones.

## Research Method

First-party posts from team accounts, December 1 – December 7, 2026. Reposts from unverified accounts are excluded. Each entry records the handle, date, post, a short reading of the claim, and the closest topic already in this repo. Long posts were read in full. Where a post points at a write-up, that page was opened and the summary says so. The November 30 Codex Cloud post is included because it was not in the previous collection.

## 2026-12-07

### @warpdotdev (Warp) and @BHolmesDev (Ben Holmes, Warp) — 2026-12-01 and 2026-12-02

[Factory Blueprints](https://x.com/warpdotdev/status/2127817777096384544) and [factory.yaml](https://x.com/BHolmesDev/status/2128230520068915221)

Warp introduces Factory Blueprints: define a software factory as code, with stages, transitions, and human gates, plus live diagrams and self-improvement flows. The next day Ben Holmes describes the pipeline his team is running, defined in `factory.yaml` and drawn as a state diagram. The stages are research, triage, design exploration, spec, implementation, security-check, and code review. Research is optional. It uses a lightweight model (Luna series) in a separate read-only worker and collapses findings into a small report. Code changes go to a task worker that does most of the work in one context window.

A start stage routes the ask: mock something out to design exploration, a plan to spec, a trivial assignment to implement, a pull-request review to review, and an ambiguous or unknown scope to triage. Transitions are declared, with human checkpoints at key decisions. During a stage the agent can use subagent swarms or another orchestration strategy. Triage tracks work on Linear, can ask design questions, can recommend a spec, and moves to implementation once open questions are resolved. Review is the default, and the agent can skip it when the full effect is obvious on sight, such as copy tweaks, flag flips, or config changes. Holmes says their own benchmarking found the quality gain on obvious changes was marginal next to the token cost of reviewing every pull request. A security-check runs when a diff touches security-sensitive surfaces and can escalate to a person with proposed changes. Implementation includes end-to-end UI verification: a skill for sandboxing the app, and computer use as a default subagent. A second agent graph for QA wakes on a cron and looks for bugs in the frontend.

**Related:** [Warp](../practitioners/warp.md), [Verification](../patterns/verification/README.md), [Orchestration](../patterns/orchestration/README.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @linear (Linear) and @karrisaarinen (Karri Saarinen, Linear) — 2026-12-02, 2026-12-06, and 2026-12-07

[cal.com](https://x.com/linear/status/2128146464840798290), [low-creativity work](https://x.com/karrisaarinen/status/2129481373199343979), and [automation](https://x.com/karrisaarinen/status/2129737435324260549)

Linear says cal.com fixed 600 bugs in a matter of weeks. The post's timestamps are the pipeline: a Linear agent in Slack files the bug in Triage, an automation rates complexity, a coding agent drafts a pull request, a second automation checks CI, and low-risk pull requests auto-merge while the rest go to an engineer.

Saarinen, answering a post that says not to make software factories, writes that factories are for low-creativity work: bug fixes, docs pages, assets, maintenance, chores, and expanding, where the outcome is standard or not something the team cares much about. The shape he names is triage into Linear, an automatic investigation and fix, and more time spent on what makes the product good. The next day he says the word to use is automation. Automate what you understand, what happens at high volume, and what you do not want to do or where your effort does not change the output. At Linear that includes bugs, errors, and crashes (triage, an agent investigates, connects over MCP, and makes a fix, a report, or a docs update), asset creation, removing unused feature flags and code, QA on every change that comes back with videos and screenshots, performance monitoring, and customer asks. He says automating one high-volume job is the valuable part, and that 1,000 bugs a week or a month is enough of a target. He says not to try to automate every kind of work at once.

**Related:** [Linear agents](../practitioners/linear-agents.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md)

### @leerob (Lee Robinson, Cursor) — 2026-12-05

[Post](https://x.com/leerob/status/2129232421195555192)

Lee Robinson says every human decision, steer, and comment needs to be training data for the software engineering flywheel. Agents should never make the same error twice. Fixes need to be turned into code, skills, CI, and scripts that prevent that issue.

**Related:** [Cursor](../practitioners/cursor.md), [Self-Improvement](../patterns/self-improvement/README.md), [Verification](../patterns/verification/README.md)

### @hwchase17 (Harrison Chase, LangChain) — 2026-12-05

[Post](https://x.com/hwchase17/status/2129260263098679585) and [article](https://x.com/i/article/2129254598766628864)

The article is "The unreasonable effectiveness of ticketing systems for agents." Chase splits the design by who creates the ticket and who does it. Humans creating tickets for agents fits many similar, independent tasks that people can enumerate and verify. He quotes a line from a conversation with Ali Ghodsi: if you want to automate something, create a ticket for it and close it when it is done. He says that is how enterprises get evals and specs, because finished tickets are a metric to hill-climb. Customer support is the example, and he says a team can create the ticketing system rather than wait for one that already exists.

Agents creating tickets for humans is how LangChain's internal GTM agent asks for help. The agent does outbound, inbound, and account work. It stays on, and it is not autonomous for sending email or LinkedIn messages. Each rep has a dashboard of tasks the agent is blocked on. He calls that async human-in-the-loop. Agents creating tickets for agents is his account of Factory workstreams: agents drive long-running goals, often by spawning subagents, and Factory gave them a ticketing system so the work is not kept only in context. He says that is long-horizon state and agent-to-agent communication. The GTM team wants a path where a person does the first tasks and the agent then completes its own tickets.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Factory.ai](../practitioners/factory-ai.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md)

### @rauchg (Guillermo Rauch, Vercel) — 2026-12-06

[20,000 core tests](https://x.com/rauchg/status/2129406860239520128) and [Vercel Board](https://x.com/rauchg/status/2129681590657888542)

Rauch says fx.sh has passed 20,000 core tests, out of about 30,000 total verifications for each release. He calls it a compounding investment: a stronger verification loop lets agents land pull requests faster and raises the quality of the product. The same day he says local versus remote agents is a false dichotomy. Vercel Board helps agents coordinate work across local, cloud, and hybrid. It is harness- and model-agnostic and accepts bring-your-own subscriptions. He says there will never be one agent, one model, or one factory.

**Related:** [Vercel](../practitioners/vercel.md), [Verification](../patterns/verification/README.md), [Orchestration](../patterns/orchestration/README.md)

### @ivanburazin (Ivan Burazin, Daytona) — 2026-12-05

[Post](https://x.com/ivanburazin/status/2129052645000135027)

Ivan Burazin says agents broke CI/CD's scaling math. CI load used to scale with pull requests, and pull requests scaled roughly linearly with engineers. A single engineer can now ship 20–30x the pull requests, and agents push more iterations per pull request because CI is their feedback loop. He says CI compute, overwhelmingly CPU, is compounding, and that CI infrastructure is one of the fastest-growing categories in infrastructure.

**Related:** [Daytona](../practitioners/daytona.md), [Verification](../patterns/verification/README.md)

### @github (GitHub) — 2026-12-05 and 2026-12-06

[Code review](https://x.com/github/status/2129279641105883283) and [Agent Host Protocol](https://x.com/github/status/2129647061729468802)

The December 5 post points at [More agents, fewer blind spots](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) (November 30, 2026). GitHub says that at a fixed price, several smaller independent reviewers on complementary models often outperform one reviewer on a stronger model. The post's example: a reviewer with a 60% chance of flagging a bug reaches 84% with two independent runs and 94% with three, and the same reviewer shows diminishing returns after the third run. On ReviewBench, at $3 per pull request, combining GPT-6.1 Sol and Claude Opus 5.5 raised the share of critical bugs caught by 4.9 percentage points, from 61.3% to 66.2%. Findings are merged by voting or by an agent that reconciles them. The rebuilt tiers are Lite (4× GPT-5.6 Luna, voting), Balanced (3× GPT-6.1 Sol, aggregated by GPT-6 Astra), and Max (4× GPT-6.1 Sol, 2× Claude Opus 5.5, and 2× GPT-6 Astra, aggregated by GPT-6.1 Sol). Online experiments covered 1.4 million pull requests, including external ones, from September 16 to October 7 for Lite and Balanced, and 30,000 internal reviews at GitHub and Microsoft from October 2 to 7 for Max. Target cost rises about 6× from one tier to the next. Lite and Balanced typically finish in about four minutes. Max takes about 12 minutes at the median and can take 20 minutes at the 90th percentile. Max leaves about two findings per review, against about 1.1 to 1.2 for Lite and Balanced.

The December 6 post points at [Building the Agent Host Protocol](https://github.blog/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/) (November 17, 2026). Agent Host Protocol is the open standard Copilot uses so a session started in one client continues in another, across VS Code, the Copilot app, mobile, and the cloud. It does not encode how an agent works. Servers implement root, session, and chat channels, and can add channels such as a terminal, MCP, or OpenTelemetry. Clients send actions against reducer state the server owns, so a reconnect replays queued actions. VS Code's host is TypeScript. GitHub's is Rust, for cloud and a wider set of environments. Libraries are available in Rust, TypeScript, Kotlin, Swift, .NET, and Go. A standalone VS Code host is `code agent host`.

**Related:** [GitHub Copilot](../practitioners/github-copilot.md), [Verification](../patterns/verification/README.md), [Harness Engineering](../patterns/harness-engineering/README.md)

### @kirodotdev (Kiro) — 2026-12-01

[Post](https://x.com/kirodotdev/status/2127613708549439792) and [Shared Kiro Crew](https://kiro.dev/blog/crew-for-teams/)

Kiro says Shared Kiro Crew is live: one crew for the team, with shared memory, skills, and schedules, so a correction sticks for everyone. The linked write-up, dated November 30, says a shared crew also shares webhooks, connected tools and their permissions, an identity, and an inference budget. Every session is shared. Personal crews stay separate, and private conversations do not flow into the shared crew. The write-up's example is a payments-client retry rule. A reviewer tells the crew to retry only on timeouts, to compute the remaining budget, and to reuse an idempotency key. The crew writes that down as a skill and applies it on a later client without being asked. A review crew can comment and request changes. It cannot approve or merge. The crew's GitHub or Jira account is its own, not the person who started the task. Memory is a SQLite database with embeddings on the crew's disk. Skills are files, and a team can require approval before the crew creates or updates them. Kiro Crew is open source and can run Kiro, Claude Code, Codex, or another supported coding agent under the same shared memory, skills, and schedules. A shared crew is set up from the Kiro console in an AWS account.

**Related:** [Kiro](../practitioners/kiro.md), [Memory and Knowledge](../patterns/memory-knowledge/README.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @dexhorthy (Dex Horthy) and @matanSF (Matan Grinberg, Factory) — 2026-12-06 and 2026-12-07

[Advice](https://x.com/dexhorthy/status/2129689840921006381) and [specs and skills](https://x.com/matanSF/status/2129804680884871360)

Dex Horthy's post starts at item 2. He says the data suggests models cannot maintain a codebase over time, so a team should maintain system understanding. Plan before building: 30 minutes up front saves hours during review. Do not over-plan: specs have diminishing returns, and some decisions only happen in contact with the code.

Matan Grinberg, replying to a post that cites StrongDM's rule that code must not be written or reviewed by humans, says the useful exercise is codifying requirements and institutional knowledge into specs, linters, tests, docs, skills, and sandboxes. He says that exercise strictly improves the software, and that the artifacts and the workflow are what make a software factory.

**Related:** [Factory.ai](../practitioners/factory-ai.md), [StrongDM Software Factory](../practitioners/strongdm-software-factory.md), [Harness Engineering](../patterns/harness-engineering/README.md), [Verification](../patterns/verification/README.md)

### @OpenAIDevs (OpenAI Developers) and @thsottiaux (Thibault Sottiaux, Codex) — 2026-11-30 and 2026-12-01

[Codex Cloud](https://x.com/OpenAIDevs/status/2127535412822659537) and [Sottiaux](https://x.com/thsottiaux/status/2127630384460668973)

On November 30, OpenAI says Codex can use a browser and a desktop in Codex Cloud to build and test features or reproduce bugs. A person can try the app through a private preview link or connect over SSH. The session can start in the Default environment with no repo, or in an environment with a GitHub or GitLab repo. The next day Thibault Sottiaux writes that 2027 will be the year of Codex Cloud, and that teams who take five minutes to set it up seem quite a bit more productive than teams developing locally.

**Related:** [OpenAI Codex](../practitioners/openai-codex.md), [Background Agents](../patterns/background-agents/README.md), [Verification](../patterns/verification/README.md)

### @cognition (Cognition) — 2026-12-03

[Merged pull requests](https://x.com/cognition/status/2128555235354292489) and [AWS Transform](https://x.com/cognition/status/2128278587392262504)

Cognition says it has raised over $3 billion at a $78 billion valuation, led by Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, and Avenir. Since September, daily merged Devin pull requests are up 95%, and the run-rate has grown from $900 million to over $1.4 billion.

The same day Cognition introduces Devin in AWS Transform. The post says AWS Transform modernizes legacy code, and Devin takes on the work of getting it running in production on AWS, with engineers reviewing changes and deciding what ships. The [linked post](https://devin.ai/blog/devin-in-aws-transform), dated December 2, says a Devin session starts from the job chat. Devin reads the transformation report and the updated code. In the .NET example, a Linux build can pass existing unit tests without showing whether users can sign in. After a person approves the plan, Devin works on its own branches, runs end-to-end tests, and opens pull requests against the transformed branch. Each one shows up as a review task with the diff, CI status, test results, and screenshots or recordings. The orchestrator runs in the customer's account on Amazon Bedrock AgentCore Runtime. The installation creates two IAM roles, and neither gives Devin AWS credentials. Installations use OIDC rather than long-lived AWS keys, and AWS Secrets Manager stores the Devin API key. A live Amazon Cognito sign-in stays unverified until the customer provides a staging environment.

**Related:** [Cognition Devin](../practitioners/cognition-devin.md), [Verification](../patterns/verification/README.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @OfirPress (Ofir Press, SWE-bench) — 2026-12-03

[Post](https://x.com/OfirPress/status/2128595934590435602)

Ofir Press quotes a post introducing mini-swarm, a simple multi-agent baseline that on SWE-sweep matches a single agent run sequentially, while using fewer tokens. He writes that Anthropic's recent system cards show multi-agent swarms do not surpass single-agent systems on ProgramBench: same accuracy, done faster. He says this post reproduces that finding on SWE-sweep with a very simple multi-agent harness.

**Related:** [SWE-bench](../practitioners/swe-bench.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md)

## 2026-11-30

### @bcherny (Boris Cherny, Claude Code) — 2026-11-23

[Post](https://x.com/bcherny/status/2124961485801836573)

Boris Cherny says that a year ago the team launched Opus 4.5, "the first model to write 100% of my code." Shipping pull requests has not caught up, so Claude Ship is launching in beta for Team and Enterprise. He says he uses it all day every day and cannot imagine shipping without it.

**Related:** [Anthropic Claude Code](../practitioners/anthropic-claude-code.md), [Verification](../patterns/verification/README.md), [Background Agents](../patterns/background-agents/README.md)

### @cognition (Cognition) — 2026-11-24

[SWE-2.1](https://x.com/cognition/status/2125305349414523061), [Org Charts, 2026-11-25](https://x.com/cognition/status/2125659035231780966), and [Walden Yan](https://x.com/walden_yan/status/2125358661153497242)

Cognition introduces SWE-2.1, its latest coding model. Like its predecessor, it was trained with pure reinforcement learning on Kimi K3. Cognition reports large gains over SWE-2 across benchmarks, and it is free for Devin Pro, Max, and Teams for two weeks. The next day, Org Charts is one canvas for all Devin Bots: progress across outcomes and goals, and what needs attention. It is live in Devin Bots. Walden Yan wrote, the same day as SWE-2.1, "I guess my bots have reports now."

**Related:** [Cognition Devin](../practitioners/cognition-devin.md), [Orchestration](../patterns/orchestration/README.md)

### @BHolmesDev (Ben Holmes, Warp) — 2026-11-25

[Warp Learn](https://x.com/BHolmesDev/status/2125712465015304358) and [shared setup](https://x.com/BHolmesDev/status/2125590337888608532)

Warp Learn is a free hands-on course on building a software factory, from fundamentals and a first automation up to a full factory with specs, verification, and risk assessment. The same day, Holmes writes that a software factory needs a shared setup both agents and the engineering team can access, moving from local setups to a centralized system in the cloud or on one's own compute. Humans and agents should be able to configure the agent's runtime environment, its access levels, and the pipeline of steps it follows. That pipeline includes points that require a person. The post shows Warp's pipeline with those human gates.

**Related:** [Warp](../practitioners/warp.md), [Verification](../patterns/verification/README.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @AmpCode (Amp) — 2026-11-25

[Post](https://x.com/AmpCode/status/2125620530456023380)

Amp describes Amp Box as "No admin panel, no cloud database: just one computer with a SQLite file, a web server, and an agent. That's an Amp Box." The post quotes @thorstenball, "the agent runs in production. And it's marvelous," and @sqs, "everything we learned about having cattle, not pets… It feels so wrong."

**Related:** [Amp](../practitioners/amp.md), [Background Agents](../patterns/background-agents/README.md), [Sandbox Isolation](../patterns/background-agents/sandbox-isolation.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @zeddotdev (Zed) — 2026-11-27

[Post](https://x.com/zeddotdev/status/2126335304193970203)

Zed worked with JetBrains on ACP v2 (Agent Client Protocol), now in preview. Clients can follow subagent activity, stop supported background commands without canceling the turn, and retry prompts without creating duplicates.

**Related:** [Zed](../practitioners/zed.md), [JetBrains Junie](../practitioners/jetbrains-junie.md), [Orchestration](../patterns/orchestration/README.md)

### @karrisaarinen (Karri Saarinen, Linear) — 2026-11-25

[In-app feedback](https://x.com/karrisaarinen/status/2125633167545745591) and [production, 2026-11-30](https://x.com/karrisaarinen/status/2127266538051055896)

An in-app feedback function sends feedback to Linear triage. Linear triages it and starts a cloud coding agent, and Saarinen reviews the work later. On November 30 he writes that a decision made Friday showed up about 20 minutes later in production code. He calls it an accidental software factory for a personal email app: send to Linear triage, and Linear triages and builds. He says he is merging about 15 pull requests a week, "10x."

**Related:** [Linear agents](../practitioners/linear-agents.md), [Background Agents](../patterns/background-agents/README.md)

### @greptile (Greptile) — 2026-11-30

[Post](https://x.com/greptile/status/2127440017949917598)

Cloud Environments in Greptile: TREX is the part of Greptile that runs a pull request to catch bugs that appear at runtime. Previously it could spin up only simple setups. It can now run the whole app from frontend to database and set that up end to end.

**Related:** [Greptile](../practitioners/greptile.md), [Verification](../patterns/verification/README.md)

## 2026-11-23

### @cognition (Cognition) — 2026-11-17

[Post](https://x.com/cognition/status/2122737511684587551), [Manim, 2026-11-20](https://x.com/cognition/status/2123813355538239878), [Scott Wu](https://x.com/ScottWu46/status/2122776629995049377), and [Ryan Carson](https://x.com/ryancarson/status/2124174540204880154)

Cognition introduces Devin Bots. A Devin Bot leads a team of agents, from writing firmware to merging thousands of pull requests a week. A later post says Grant Sanderson set up a Devin Bot for Manim, 3Blue1Brown's animation library (96.6k stars, 7,936 forks, 250,000 downloads a month). Scott Wu's framing is that going from an agent doing 98% of the work to 99% is an enormous difference. Ryan Carson says that at Untangle, Bots are like employees who own parts of the app and the engineering process, the team shares them, and "everyone talks to the same Bots."

**Related:** [Cognition Devin](../practitioners/cognition-devin.md), [Orchestration](../patterns/orchestration/README.md), [Background Agents](../patterns/background-agents/README.md)

### @factory (Factory) — 2026-11-17

[Chained Automations](https://x.com/factory/status/2122745039445180478) and [NVIDIA, 2026-11-18](https://x.com/factory/status/2123106207997247855)

Chained Automations let one automation trigger the next, pass that run's outputs in as context, and start from a schedule, Slack, a webhook, or a GitHub event. The next day Factory said NVIDIA post-trained Nemotron with Factory, entirely inside NVIDIA's own air-gapped network. Factory says it was the only commercially supported harness NVIDIA deployed in that environment, and that researchers got long-running agents and full execution traces.

**Related:** [Factory.ai](../practitioners/factory-ai.md), [Orchestration](../patterns/orchestration/README.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @dexhorthy (Dex Horthy) — 2026-11-22

[Which parts to own](https://x.com/dexhorthy/status/2124613833050472826), [code mode](https://x.com/dexhorthy/status/2124624191563698426), [read the evals](https://x.com/dexhorthy/status/2124666271530995771), and [Malte Ubl, 2026-11-20](https://x.com/cramforce/status/2123926740842213768)

Dex Horthy says not to adopt a lab harness only because it is the lab's. Tool definitions and the system prompt are part of how the model was trained with reinforcement learning, so leaving those behind means you are on your own. The parts he says a team should own include orchestration, backpressure, forward pressure, the toolset, hook implementations, and memory and context. For the core of the agent loop he tries to match the frontier harness unless there is a very strong counterargument. A code-mode change in Factory, which he calls Procedural Tool Calling, cut a daily Linear sweep from 245k tokens to 23k and from 7 minutes to 36 seconds. He also writes that models are still bad at writing and reviewing evals, and that if you do not read the code you should at least read the evals.

The same week Malte Ubl merged per-harness tool mappings into the Vercel Board skill. Each mapping translates that harness's own tools for talking to other agents into the matching Vercel Board commands, so a model trained on its own tools can use the cloud board. He says the mappings cover the common harnesses, "so codex and claude are now BFFs."

**Related:** [Vercel](../practitioners/vercel.md), [Factory.ai](../practitioners/factory-ai.md), [Harness Engineering](../patterns/harness-engineering/README.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md)

### @opencode (OpenCode) — 2026-11-23

[Automations](https://x.com/opencode/status/2124886266835505473) and [keyless auth, 2026-11-21](https://x.com/opencode/status/2124037654639468759)

OpenCode 2.4.0 lets the agent create automations that run on a schedule or react to MCP events. An automation can trigger a prompt, a shell command, or a code-mode script that can call the user's MCP tools. Two days earlier, OpenCode Console added keyless auth: calling models from CI, or from anywhere that supports OIDC, no longer needs a long-lived API token. That follows the same direction as Malte Ubl's [November 14 post](https://x.com/cramforce/status/2121646284612501738) on retiring static credentials.

**Related:** [OpenCode](../practitioners/opencode.md), [Orchestration](../patterns/orchestration/README.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @hwchase17 (Harrison Chase, LangChain) — 2026-11-20

[Post](https://x.com/hwchase17/status/2123802088547250358) and [follow-up](https://x.com/hwchase17/status/2123853805276348782)

LangSmith's Tool Gateway handles auth for every agent tool call. LangSmith for coding agents shows what each merged pull request cost. The same note mentions trace access controls for sensitive data, and two blogs on agents that pursue goals. He also writes that most agent runs are not triggered by humans, and that he expects that to continue.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Governance and Safety](../patterns/governance-safety/README.md), [Agent Safety & Cost Control](../patterns/governance-safety/agent-safety-cost-control.md)

## 2026-11-16

### @dexhorthy (Dex Horthy) — 2026-11-16

[Post](https://x.com/dexhorthy/status/2122136000067723334)

Preliminary: he says the run is only 10% through. On SlopCodeBench with Fable 5.2, he is comparing the standard "just solve" prompt with that prompt plus Anthropic's "you are the long term owner of this codebase" line. So far the owner line doubles tokens per task, and it is unclear whether results are better. Cost per pass is about the same. On `circuit_eval` the owner line is a full pass against a 50% pass for the default prompt, and it leads to more formal tests.

**Related:** [Verification](../patterns/verification/README.md), [Self-Improvement](../patterns/self-improvement/README.md)

### @sqs (Quinn Slack, Amp) — 2026-11-14

[Post](https://x.com/sqs/status/2121728182235881656)

Skills should be written when the agent struggles with something, not prepared in advance. He says to ask the agent how it could have done better, because a skill is often not the fix, and then to ask the agent to eval the skill.

**Related:** [Amp](../practitioners/amp.md), [Harness Engineering](../patterns/harness-engineering/README.md)

### @rauchg (Guillermo Rauch, Vercel) — 2026-11-14

[Post](https://x.com/rauchg/status/2121711321347715093)

His account of how agents will ship all code is three steps: the agent writes feature-gated code, verification gates run on push (proof checking and security audits), and the agent monitors metrics. He says that loop is available now with the Vercel CLI (`vercel flags`, `vercel metrics`, `vercel deploy`). The post quotes a workflow that ships a change visible only to the author in production, then to users, with the agent reminded to check logs and the database.

**Related:** [Vercel](../practitioners/vercel.md), [Verification](../patterns/verification/README.md)

### @cramforce (Malte Ubl, Vercel) — 2026-11-14

[Post](https://x.com/cramforce/status/2121646284612501738)

His summary of [Cursor's incident update](https://cursor.com/blog/security-incident-update) is that static credentials leaked through stolen LLM transcripts, and that the fix is to stop using long-lived static credentials. Cursor's update says an attacker used a key issued to Fireworks to copy coding-agent traces, mostly from 2025 and not in Privacy Mode. A small number contained credentials that had not been redacted: less than 0.01% of customers had API credentials exposed, and traces were exposed for fewer than 0.05% of users. His [linked post](https://vercel.com/blog/death-to-long-lived-static-credentials) describes those credentials as API keys and database passwords that are reused, often with no expiration. Vendors that do not support OIDC from Vercel and still use long-lived secrets get a "Not secure" label on their Marketplace listing by November 30, 2026. Vendors that do not offer secure auth are delisted in January 2027.

**Related:** [Vercel](../practitioners/vercel.md), [Cursor](../practitioners/cursor.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @hwchase17 (Harrison Chase, LangChain) — 2026-11-14

[Post](https://x.com/hwchase17/status/2121635683999883577) and [follow-up](https://x.com/hwchase17/status/2121636034303905911)

Written with @mgarimella and Anshul Gupta at Actively AI, the note says to scope an agent's goal around the work a person can give feedback on, because the hard context is the kind that is not written down anywhere. Actively's first version was one agent per sales account, and corrections did not transfer. The replacement, built on Deep Agents, is a "motion": one job, such as outbound or early-stage deal progression, reviewed as a batch so a correction applies to the next task. The note's closing line is that prompt engineering and context engineering will disappear, and goal engineering will remain.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Harness Engineering](../patterns/harness-engineering/README.md)

### @zeddotdev (Zed) — 2026-11-13

[Post](https://x.com/zeddotdev/status/2121279582703628747), [reply](https://x.com/zeddotdev/status/2121284258706719186), and [2026-11-14](https://x.com/zeddotdev/status/2121650009158435324)

Zed says agents will trace code back to the threads that produced it, so they can see decisions the code does not record. The agent is pointed at that thread with a summary and tools to inspect the original conversation. The whole thread is not loaded into context. They call the failure mode "agent archaeology" (reconstructing intent from scattered commits, transcripts, and conversations) and link a talk on using Delta to avoid it.

**Related:** [Zed](../practitioners/zed.md), [Memory and Knowledge](../patterns/memory-knowledge/README.md)

### @cognition (Cognition) — 2026-11-11

[Post](https://x.com/cognition/status/2120626702246449362) and [Walden Yan, 2026-11-13](https://x.com/walden_yan/status/2121287289628397926)

Cognition says the best engineering teams use cloud agents to build, test, and verify end to end, and points at Basis, whose agents cut 20-hour accounting tasks to 30 minutes. [Devin Apps](https://x.com/cognition/status/2121255137914077300) are private, shareable web applications that run on Devin's cloud computer, for internal tools, preview deployments, and extensions to Devin. Walden Yan says they are powered by memory-snapshotting VMs, so builders who are not engineers can go past landing pages, internal apps are "secure by design," and a pull-request preview is not limited to the frontend.

**Related:** [Cognition Devin](../practitioners/cognition-devin.md), [Background Agents](../patterns/background-agents/README.md)

### @steipete (Peter Steinberger) — 2026-11-13

[Post](https://x.com/steipete/status/2121058770767982997)

The post points at his team's write-up, [Securing persistent agents like OpenClaw at OpenAI](https://developers.openai.com/blog/securing-persistent-agents-like-openclaw-at-openai). Unlike a Codex session with a fixed goal and a person steering, these agents run continuously and can act on their own. OpenAI says it runs over 500 of them, including agents that open pull requests from product feedback and agents that keep running data experiments. The controls in the post are a trusted gateway kept apart from the untrusted harness, a Codex sandbox whose secrets stay behind a credential broker, auto-review of every action by a second agent, a separate identity and inference credential per agent, and turn logs limited to a small security group.

**Related:** [OpenAI Codex](../practitioners/openai-codex.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @karrisaarinen (Karri Saarinen, Linear) — 2026-11-12

[Post](https://x.com/karrisaarinen/status/2120928839882936621), [Linear BYOK](https://x.com/linear/status/2120925693177696366), and [Linear Reviews](https://x.com/linear/status/2120984092699496619)

Linear's cloud coding agent now accepts a bring-your-own key for OpenAI, Anthropic, or a compatible gateway, so a team uses its own provider credits and negotiated rates. Saarinen says it can be started from Slack, from an assigned issue, or as a triage and bug-fixing factory with Loops, and that one customer's bug-fix time has been falling and is basically down to zero. The same day, Linear Reviews can show a team's own risk scores, risk areas, and explanations on each pull request.

**Related:** [Linear agents](../practitioners/linear-agents.md), [Orchestration](../patterns/orchestration/README.md), [Verification](../patterns/verification/README.md)

## 2026-11-09

### @simonw (Simon Willison) — 2026-11-09

[Post](https://x.com/simonw/status/2119650353142747181)

He now hides the bulk of AI-generated PR descriptions inside a collapsed `details`/`summary` block, which GitHub Markdown supports, so agent pull requests are less exhausting to review.

**Related:** [Verification](../patterns/verification/README.md), [GitHub Ecosystem](../landscape/github-ecosystem.md)

### @addyosmani (Addy Osmani) — 2026-11-08

[Post](https://x.com/addyosmani/status/2119332146485891501)

The skills for managing coding agents are the skills for managing a team: selecting tasks, writing instructions, delegating, following up, evaluating, and deciding what ships. "Every gripe you have about bad managers is a bug report for interacting with agents." The highest-leverage habit he lists first is giving the agent a way to check its work, and his example brief states the goal, why, constraints, out-of-scope items, and a check command.

**Related:** [Context Engineering](../patterns/harness-engineering/context-engineering.md), [Verification](../patterns/verification/README.md)

### @EnoReyes (Eno Reyes, Factory) — 2026-11-06

[Post](https://x.com/EnoReyes/status/2118767454721851680)

Factory defines a software factory as the same stages for every piece of work, which standardizes the process rather than the output. Work starts from a signal (a Slack thread, Linear ticket, Sentry alert, failing CI job, tweet, or idea); a person picks it up with Droid, or a workstream triages it against a goal and has droids write the spec and open the PR, and most work still starts with a person. Every change gets the same checks regardless of author (Droid review, security review, a risk judge that cannot see who wrote it, CI, and a live-preview QA), validation hill-climbs a regret-free merge rate toward auto-merging most changes, and production breaks traced to the causing PR become new signals.

**Related:** [Factory.ai](../practitioners/factory-ai.md), [Verification](../patterns/verification/README.md), [Orchestration](../patterns/orchestration/README.md), [Self-Improvement](../patterns/self-improvement/README.md)

### @dexhorthy (Dex Horthy) — 2026-11-06

[Post](https://x.com/dexhorthy/status/2118718628627464571)

The term "software factory" is being semantically diffused, and the pre-AI NATO and DoD sense (automate more things) is still a useful model. How a team runs its stack, linters, tests, and previews is too heterogeneous for one product to solve in general, so the best products are building blocks rather than drop-in solutions.

**Related:** [Why Software Factories](../landscape/why-software-factories.md), [Harness Engineering](../patterns/harness-engineering/README.md)

### @github (GitHub) — 2026-11-06

[Post](https://x.com/github/status/2118830274431873379)

In internal testing, GitHub's new Git storage architecture supported 5,000 concurrent agents on one repo sending 7,200 pushes per second, while serving reads at consistently low latency ([engineering post](https://github.blog/engineering/architecture-optimization/building-git-infrastructure-for-agent-scale-development/)). The design minimizes coordination and decouples storage from compute. Git objects are immutable and content-addressed, so only reference updates need agreement.

**Related:** [GitHub Ecosystem](../landscape/github-ecosystem.md), [Background Agents](../patterns/background-agents/README.md)

### @hwchase17 (Harrison Chase, LangChain) — 2026-11-06

[Post](https://x.com/hwchase17/status/2118739844696277338) and [earlier post](https://x.com/hwchase17/status/2118464263497142576)

Most agents LangChain builds internally use async subagents in a meaningful way, and Deep Agents now ships async subagents so the agent keeps talking to the user while subagents work in the background. The same week, a test of seven browser-use toolsets in Managed Deep Agents picked Stagehand.

**Related:** [LangChain Deep Agents](../practitioners/langchain-deep-agents.md), [Orchestration](../patterns/orchestration/README.md)

### @amasad (Amjad Masad, Replit) — 2026-11-06

[Post](https://x.com/amasad/status/2118503241390665776)

Replit's custom kernel build lets it avoid 96% of recent Linux zero-day vulnerabilities. The post points at a write-up of the new sandbox design.

**Related:** [Replit Agent Habitat](../practitioners/replit-agent-habitat.md), [Sandbox Isolation](../patterns/background-agents/sandbox-isolation.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @warpdotdev (Warp) — 2026-11-05

[Post](https://x.com/warpdotdev/status/2118412166034538775) quoting [Ben Holmes](https://x.com/BHolmesDev/status/2118411592627052937)

Three levers for the agent code-review bottleneck: run rounds of adversarial review with your own review agent before a human looks, verify user flows end to end with simulated environments and computer use, and score merge risk on every PR with a [/merge-risk skill](https://warp.dev/merge-risk) so reviewers know where to focus. Owning the reviewer lets the team set grading criteria and turn production incidents and reverts into eval cases. The post does not argue for merging without human review.

**Related:** [Warp](../practitioners/warp.md), [Verification](../patterns/verification/README.md)

### @factory (Factory) — 2026-11-04

[Post](https://x.com/factory/status/2118033889772155121)

HumanLayer is joining Factory, with @dexhorthy and @0xblacklight. HumanLayer is a multiplayer coding-agent IDE and cloud for running agents locally or in the background.

**Related:** [Factory.ai](../practitioners/factory-ai.md), [Devin + Factory.ai](../landscape/devin-factory.md)

### @AmpCode (Amp) — 2026-11-04

[Post](https://x.com/AmpCode/status/2117995287859929166)

Asked how Amp avoids slop with no PR review, one meeting, and anyone able to push to main, @sqs answers "skin in the game": "We have 21 co-founders at Amp… every single person is a public face," and anyone can challenge a change.

**Related:** [Amp](../practitioners/amp.md), [Governance and Safety](../patterns/governance-safety/README.md)

### @OpenAIDevs (OpenAI developers) — 2026-11-03

[Post](https://x.com/OpenAIDevs/status/2117408792346509663)

OpenAI built Pando, a new Git backend for its monorepo, to handle more pushes and fetches without changing how engineers and agents use Git. It cut push latency by about 80% and serves nearly a petabyte of Git data a day. Paired with GitHub's agent-scale storage test, Git itself is becoming an agent-throughput bottleneck.

**Related:** [OpenAI Codex](../practitioners/openai-codex.md), [Background Agents](../patterns/background-agents/README.md)

## 2026-11-02

### @cramforce (Malte Ubl, Vercel) — 2026-11-02

[Post](https://x.com/cramforce/status/2117267405923815913)

Vercel CI's speed comes from task caching by default (tasks unaffected by the diff never start), installing dependencies once and sharing them across tasks, and running all tasks at maximum concurrency.

**Related:** [Vercel](../practitioners/vercel.md), [Dev Tools Stack](../landscape/dev-tools-stack.md), [Verification](../patterns/verification/README.md)

### @thdxr (Dax Raad, OpenCode/SST) — 2026-11-02

[Post](https://x.com/thdxr/status/2117299716987789772)

GitHub org- and repo-level secrets can be exfiltrated by anyone whose write-access account is compromised; secrets belong in environments with protection rules.

**Related:** [Governance and Safety](../patterns/governance-safety/README.md), [GitHub Ecosystem](../landscape/github-ecosystem.md)

### @tessl_io (Tessl) — 2026-11-02

[Post](https://x.com/tessl_io/status/2117284507460018665)

Tessl repositioned from context for coding agents to a platform for building software factories, with ready-made loops for Ticket to PR and Code Review, or custom loops.

**Related:** [Orchestration](../patterns/orchestration/README.md), [Why Software Factories](../landscape/why-software-factories.md)

### @amasad (Amjad Masad, Replit) — 2026-11-01

[Post](https://x.com/amasad/status/2116998155925360965)

Replit's one-toggle feedback widget turns end users' feedback on a site into prompts for the agent to build.

**Related:** [Self-Improvement](../patterns/self-improvement/README.md), [Replit Agent Habitat](../practitioners/replit-agent-habitat.md)

### @cramforce (Malte Ubl, Vercel) — 2026-10-31

[Post](https://x.com/cramforce/status/2116323769967128620)

Vercel Labs released agent-desktop, bringing agent-browser's token-efficient computer use to the whole desktop operating system.

**Related:** [Sandbox Isolation](../patterns/background-agents/sandbox-isolation.md), [Dev Tools Stack](../landscape/dev-tools-stack.md)

### @thdxr (Dax Raad, OpenCode/SST) — 2026-10-31

[Post](https://x.com/thdxr/status/2116527005801873662)

OpenCode's token cost is double its payroll. The 25-person team says its output is similar to a 75-person pre-AI team, so software cost is not going to zero at current token prices.

**Related:** [Agent Safety & Cost Control](../patterns/governance-safety/agent-safety-cost-control.md), [Key Numbers](../reference/key-numbers.md)

### @factory (Factory) — 2026-10-30

[Post](https://x.com/factory/status/2116214422779953574)

Factory acquired Typedef, which builds a context layer that helps agents understand enterprise data, to give Droids clearer lineage and evidence for migrations, pipeline debugging, and model refactors. A same-day [post](https://x.com/matanSF/status/2116215162898436176) from @matanSF states: "People often over-index on the code generation step. Enterprise agents live or die by the data."

**Related:** [Devin + Factory.ai](../landscape/devin-factory.md), [Context Engineering](../patterns/harness-engineering/context-engineering.md)

### @AmpCode (Amp) — 2026-10-30

[Post](https://x.com/AmpCode/status/2116243991922671619)

A migration that removed a column old pods still wrote to caused 500s during rollout. Amp argues mandatory review might have caught it but would not have been worth the churn and slower pace.

**Related:** [Verification](../patterns/verification/README.md), [Post-merge review, as of 2026-05-26](../case-studies/autonomous-codebase-post-merge-review-2026-05-26.md)

### @dexhorthy (Dex Horthy) — 2026-10-30

[Post](https://x.com/dexhorthy/status/2116003536098263419)

Per-directory docs or compacted summaries for agents are only worth it if they increase speed without reducing quality, which needs codebase-specific evals; otherwise the simpler answer is to have agents read from source every time.

**Related:** [Context Engineering](../patterns/harness-engineering/context-engineering.md), [Memory and Knowledge](../patterns/memory-knowledge/README.md)

### @cursor_ai (Cursor) — 2026-10-30

[Post](https://x.com/cursor_ai/status/2116074289053175808)

Cursor disclosed a security incident: a modified, malicious Claude Code VS Code extension (not developed by Anthropic) reached at most 5,000 users through Cursor's IDE extension marketplace.

**Related:** [Agent Security Catalog](../patterns/governance-safety/agent-security-catalog.md), [Governance and Safety](../patterns/governance-safety/README.md)

## 2026-10-31

### @hwchase17 (LangChain) — 2026-10-29

[Post](https://x.com/hwchase17/status/2115854759991369840)

Many harness problems are now best solved by coupling the harness to infrastructure, including async subagents and browser use.

**Related:** [Harness Engineering (OpenAI)](../patterns/harness-engineering/harness-engineering-openai.md), [Deep Agents](../patterns/harness-engineering/deep-agents.md)

### @rauchg (Vercel) — 2026-10-29

[Post](https://x.com/rauchg/status/2115874115118834153)

"The future of software engineering is agents talking to other agents." He suggests an `AGENTS.md` line that tells agents to send vendors feedback.

**Related:** [Harness Engineering (OpenAI)](../patterns/harness-engineering/harness-engineering-openai.md), [Agent Orchestrator](../patterns/orchestration/agent-orchestrator.md)

### @AmpCode — 2026-10-29

[Post](https://x.com/AmpCode/status/2115912054964179204)

Amp's agent waits for a bug fix to deploy, emails the reporter with credits, and finds everyone else who hit the same bug: agents closing the loop with customers.

**Related:** [Software Factory Operations](../project/software-factory-operations-2026-07-16.md)

### @rauchg (Vercel) — 2026-10-28

[Post](https://x.com/rauchg/status/2115539426684408300)

The bottleneck in AI coding is CI. The fixes he names are fast, stable infrastructure, Turborepo-style caching, and "agentic CI," where agents inspect, abort, trigger, and replay CI runs from the CLI.

**Related:** [Dev Tools Stack](../landscape/dev-tools-stack.md), [GitHub Ecosystem](../landscape/github-ecosystem.md)

### @amasad (Replit) — 2026-10-28

[Post](https://x.com/amasad/status/2115485095251308740)

Replit's Agent Habitat treats agents as powerful but unpredictable and gives them a contained space whose boundaries limit the damage they can do.

**Related:** [Sandbox Isolation](../patterns/background-agents/sandbox-isolation.md), [Agent Safety & Cost Control](../patterns/governance-safety/agent-safety-cost-control.md)

### @hwchase17 (LangChain) — 2026-10-27

[Post](https://x.com/hwchase17/status/2115161782079897946)

As agents do more of the work, reviewing that work becomes the bottleneck. Hex 4.0 and the LangSmith Trajectory view are redesigned around review, with code rather than YAML as the backbone.

**Related:** [Software Factory Operations](../project/software-factory-operations-2026-07-16.md), [Harness Engineering (LangChain)](../patterns/harness-engineering/harness-engineering-langchain.md)

### @cursor_ai — 2026-10-26

[Post](https://x.com/cursor_ai/status/2114793714531102901)

The Cursor Agent SDK treats agents as code: Markdown prompts and TypeScript tools, hosted or self-hosted, with built-in evals for every change.

**Related:** [Coding Agents Landscape](../landscape/README.md), [SWE-bench Ecosystem](../patterns/verification/swe-bench-ecosystem.md)

### @bcherny (Anthropic, Claude Code) — 2026-10-22

[Post](https://x.com/bcherny/status/2113333859907747871)

Agent Skills began as a Claude Code experiment and were donated to the Agentic AI Foundation alongside MCP.

**Related:** [MCP Ecosystem](../landscape/mcp-ecosystem-deep-dive.md), [Deep Agents](../patterns/harness-engineering/deep-agents.md)

### @hwchase17 (LangChain) — 2026-10-20

[Post](https://x.com/hwchase17/status/2112650555852275951)

The simplest managed harness is a while loop. Production pushes it toward a model-agnostic design, its own observability, sandbox-as-tool, and async by default.

**Related:** [Harness Engineering (OpenAI)](../patterns/harness-engineering/harness-engineering-openai.md), [Sandbox Architecture 2026](../patterns/background-agents/sandbox-architecture-2026.md)

### @rauchg (Vercel) — 2026-10-20

[Post](https://x.com/rauchg/status/2112658577110520122)

Vercel is opening harness durability to any runtime, including Pi and OpenCode. Claude Code and Codex can be durable and observable, but they are not built to be embedded, so they need an extra sandbox.

**Related:** [Harness Engineering (OpenAI)](../patterns/harness-engineering/harness-engineering-openai.md), [Sandbox Isolation](../patterns/background-agents/sandbox-isolation.md)

## Notable launches

- [Devin Review 2.0](https://x.com/cognition/status/2118390707228745948) is up to 5x cheaper and 1.5x faster PR review. See [Cognition Devin](../practitioners/cognition-devin.md) and [Verification](../patterns/verification/README.md).
- [Cognition SWE-2 Flash](https://x.com/cognition/status/2118069614521241739) is a fast coding model. Cognition says it outperforms all American open-weight models on leading evals, and weights are shared with partners and researchers through a gated program. See [Cognition Devin](../practitioners/cognition-devin.md) and [SWE-bench Ecosystem](../patterns/verification/swe-bench-ecosystem.md).
- [CodeRabbit GPT-6 Cyber eval](https://x.com/coderabbitai/status/2118399600101093813): GPT-6 Cyber inside CodeRabbit's security scan caught 22 of 33 known vulnerabilities, against 19 for its production ensemble, with 66% more high and medium severity findings. See [CodeRabbit](../practitioners/coderabbit.md) and [Verification](../patterns/verification/README.md).
- [Vercel Security Review](https://x.com/cramforce/status/2117731626100863085) is source-code-aware security review combined with knowledge of the app's production risks on Vercel. Vercel's security team used it internally for months before release. See [Vercel](../practitioners/vercel.md) and [Verification](../patterns/verification/README.md).
- [GitHub Copilot app projects](https://x.com/github/status/2119133311465353675) give Copilot a goal across one or more repos and have it coordinate sessions and recurring automations. See [GitHub Copilot](../practitioners/github-copilot.md) and [Orchestration](../patterns/orchestration/README.md).
- [HumanLayer joins Factory](https://x.com/factory/status/2118033889772155121). HumanLayer is a multiplayer coding-agent IDE and cloud for running agents locally or in the background. See [Factory.ai](../practitioners/factory-ai.md).
- [CodeRabbit free security scans](https://x.com/coderabbitai/status/2116258631222231179) committed $1M in tokens over two weeks for free customer security scans; in one week it ran ~10k scans and identified 35,000 critical vulnerabilities. See [CodeRabbit](../practitioners/coderabbit.md) and [Verification](../patterns/verification/README.md).
- [Factory Droid 1.0](https://x.com/factory/status/2115934579446182213) claims the top of Terminal-Bench. See [Devin + Factory.ai](../landscape/devin-factory.md) and [SWE-bench Ecosystem](../patterns/verification/swe-bench-ecosystem.md).
- [Cognition](https://x.com/cognition/status/2112290148205436979) reports a Devin Fusion score of 68 on the Coding Agent Index. See [Devin + Factory.ai](../landscape/devin-factory.md) and [SWE-bench Ecosystem](../patterns/verification/swe-bench-ecosystem.md).
- [Cognition acquires Corridor](https://x.com/cognition/status/2115872968043864146). See [Devin + Factory.ai](../landscape/devin-factory.md) and [Competitive Analysis](../landscape/README.md).
- [Utah's Claude Code pilot](https://x.com/bcherny/status/2115491259381072269): 71% reported saving 20+ hours. See [Enterprise Adoption](../landscape/enterprise-adoption.md).

## Watched accounts

Handles to read for first-party posts. **Top signal** is the shorter list for a pass when time is limited. The who-note is the public role, not a summary of a post.

### Top signal

[@dcramer](https://x.com/dcramer) (David Cramer, Sentry) · [@EnoReyes](https://x.com/EnoReyes) (Eno Reyes, Factory) · [@mitchellh](https://x.com/mitchellh) (Mitchell Hashimoto) · [@GeoffreyHuntley](https://x.com/GeoffreyHuntley) (Geoffrey Huntley) · [@dexhorthy](https://x.com/dexhorthy) (Dex Horthy) · [@walden_yan](https://x.com/walden_yan) (Walden Yan, Cognition) · [@steipete](https://x.com/steipete) (Peter Steinberger) · [@gneubig](https://x.com/gneubig) (Graham Neubig, SWE-agent) · [@addyosmani](https://x.com/addyosmani) (Addy Osmani) · [@kieranklaassen](https://x.com/kieranklaassen) (Kieran Klaassen)

### Already in the October–November 2026 log

[@AnthropicAI](https://x.com/AnthropicAI) (Anthropic) · [@claudeai](https://x.com/claudeai) (Claude) · [@bcherny](https://x.com/bcherny) (Boris Cherny, Claude Code) · [@_catwu](https://x.com/_catwu) (Cat Wu, Claude Code) · [@trq212](https://x.com/trq212) (Claude Code) · [@OpenAIDevs](https://x.com/OpenAIDevs) (OpenAI developers) · [@thsottiaux](https://x.com/thsottiaux) (Thibault Sottiaux, Codex) · [@cursor_ai](https://x.com/cursor_ai) (Cursor) · [@mntruell](https://x.com/mntruell) (Michael Truell, Cursor) · [@leerob](https://x.com/leerob) (Lee Robinson) · [@eric_zakariasson](https://x.com/eric_zakariasson) (Eric Zakariasson, Cursor) · [@cognition](https://x.com/cognition) (Cognition) · [@factory](https://x.com/factory) (Factory) · [@matanSF](https://x.com/matanSF) (Factory) · [@AmpCode](https://x.com/AmpCode) (Amp) · [@sqs](https://x.com/sqs) (Quinn Slack, Sourcegraph) · [@LangChainAI](https://x.com/LangChainAI) (LangChain) · [@hwchase17](https://x.com/hwchase17) (Harrison Chase, LangChain) · [@rauchg](https://x.com/rauchg) (Guillermo Rauch, Vercel) · [@amasad](https://x.com/amasad) (Amjad Masad, Replit) · [@karpathy](https://x.com/karpathy) (Andrej Karpathy) · [@swyx](https://x.com/swyx) (Shawn Wang) · [@simonw](https://x.com/simonw) (Simon Willison) · [@cramforce](https://x.com/cramforce) (Malte Ubl, Vercel) · [@thdxr](https://x.com/thdxr) (Dax Raad, OpenCode/SST) · [@dexhorthy](https://x.com/dexhorthy) (Dex Horthy) · [@tessl_io](https://x.com/tessl_io) (Tessl) · [@coderabbitai](https://x.com/coderabbitai) (CodeRabbit) · [@EnoReyes](https://x.com/EnoReyes) (Eno Reyes, Factory) · [@github](https://x.com/github) (GitHub) · [@addyosmani](https://x.com/addyosmani) (Addy Osmani) · [@warpdotdev](https://x.com/warpdotdev) (Warp) · [@BHolmesDev](https://x.com/BHolmesDev) (Ben Holmes, Warp) · [@0xblacklight](https://x.com/0xblacklight) (HumanLayer) · [@ScottWu46](https://x.com/ScottWu46) (Scott Wu, Cognition) · [@ryancarson](https://x.com/ryancarson) (Ryan Carson) · [@opencode](https://x.com/opencode) (OpenCode) · [@greptile](https://x.com/greptile) (Greptile)

### Labs and vendors

[@dcramer](https://x.com/dcramer) (David Cramer, Sentry) **top signal** · [@getsentry](https://x.com/getsentry) (Sentry) · [@FactoryAI](https://x.com/FactoryAI) (Factory) · [@EnoReyes](https://x.com/EnoReyes) (Eno Reyes, Factory) **top signal** · [@ashtom](https://x.com/ashtom) (Thomas Dohmke) · [@kdaigle](https://x.com/kdaigle) (Kyle Daigle, GitHub) · [@github](https://x.com/github) (GitHub) · [@julesagent](https://x.com/julesagent) (Google Jules) · [@augmentcode](https://x.com/augmentcode) (Augment Code) · [@Sourcegraph](https://x.com/Sourcegraph) (Sourcegraph) · [@linear](https://x.com/linear) (Linear) · [@karrisaarinen](https://x.com/karrisaarinen) (Karri Saarinen, Linear) · [@kevins8](https://x.com/kevins8) (Kevin S Lin, OpenAI) · [@mgarimella](https://x.com/mgarimella) (Actively AI) · [@kirodotdev](https://x.com/kirodotdev) (Kiro) · [@warpdotdev](https://x.com/warpdotdev) (Warp) · [@zeddotdev](https://x.com/zeddotdev) (Zed) · [@jetbrains](https://x.com/jetbrains) (JetBrains) · [@tabnine](https://x.com/tabnine) (Tabnine) · [@harnessio](https://x.com/harnessio) (Harness) · [@MistralAI](https://x.com/MistralAI) (Mistral) · [@xai](https://x.com/xai) (xAI) · [@googledevs](https://x.com/googledevs) (Google Developers) · [@GeminiApp](https://x.com/GeminiApp) (Gemini) · [@poolsideai](https://x.com/poolsideai) (Poolside) · [@magicailabs](https://x.com/magicailabs) (Magic) · [@imbue_ai](https://x.com/imbue_ai) (Imbue) · [@v0](https://x.com/v0) (v0) · [@boltdotnew](https://x.com/boltdotnew) (Bolt.new) · [@EricSimons40](https://x.com/EricSimons40) (Eric Simons, StackBlitz) · [@Lovable](https://x.com/Lovable) (Lovable) · [@antonosika](https://x.com/antonosika) (Anton Osika, Lovable) · [@ScottWu46](https://x.com/ScottWu46) (Scott Wu, Cognition) · [@walden_yan](https://x.com/walden_yan) (Walden Yan, Cognition) **top signal** · [@kevinhou22](https://x.com/kevinhou22) (Kevin Hou) · [@alexalbert__](https://x.com/alexalbert__) (Alex Albert, Anthropic) · [@jaredpalmer](https://x.com/jaredpalmer) (Jared Palmer) · [@tobi](https://x.com/tobi) (Tobi Lütke, Shopify) · [@mitchellh](https://x.com/mitchellh) (Mitchell Hashimoto) **top signal**

### Open-source builders

[@paulgauthier](https://x.com/paulgauthier) (Paul Gauthier, Aider) · [@opencode](https://x.com/opencode) (OpenCode) · [@charmcli](https://x.com/charmcli) (Charm) · [@kilocode](https://x.com/kilocode) (Kilo Code) · [@cline](https://x.com/cline) (Cline) · [@continuedev](https://x.com/continuedev) (Continue) · [@gneubig](https://x.com/gneubig) (Graham Neubig) **top signal** · [@rbren_dev](https://x.com/rbren_dev) (Robert Brennan, Continue) · [@xingyaow_](https://x.com/xingyaow_) (Xingyao Wang, OpenHands) · [@steipete](https://x.com/steipete) (Peter Steinberger) **top signal** · [@pvncher](https://x.com/pvncher) (coding-agent builder) · [@GeoffreyHuntley](https://x.com/GeoffreyHuntley) (Geoffrey Huntley) **top signal** · [@Steve_Yegge](https://x.com/Steve_Yegge) (Steve Yegge)

### Infra

[@modal](https://x.com/modal) (Modal) · [@charles_irl](https://x.com/charles_irl) (Modal) · [@e2b](https://x.com/e2b) (E2B) · [@daytonaio](https://x.com/daytonaio) (Daytona) · [@ivanburazin](https://x.com/ivanburazin) (Ivan Burazin, Daytona) · [@RunloopAI](https://x.com/RunloopAI) (Runloop) · [@browserbase](https://x.com/browserbase) (Browserbase) · [@pk_iv](https://x.com/pk_iv) (Paul Klein, Browserbase) · [@morph_labs](https://x.com/morph_labs) (Morph) · [@relace_ai](https://x.com/relace_ai) (Relace) · [@KentonVarda](https://x.com/KentonVarda) (Kenton Varda, Cloudflare)

### Review and eval

[@coderabbitai](https://x.com/coderabbitai) (CodeRabbit) · [@greptile](https://x.com/greptile) (Greptile) · [@graphite](https://x.com/graphite) (Graphite) · [@QodoAI](https://x.com/QodoAI) (Qodo) · [@datadoghq](https://x.com/datadoghq) (Datadog) · [@OfirPress](https://x.com/OfirPress) (Ofir Press, SWE-bench) · [@jyangballin](https://x.com/jyangballin) (John Yang, SWE-bench) · [@KLieret](https://x.com/KLieret) (Kilian Lieret, SWE-agent) · [@sayashk](https://x.com/sayashk) (Sayash Kapoor) · [@HamelHusain](https://x.com/HamelHusain) (Hamel Husain)

### Practitioners and analysts

[@addyosmani](https://x.com/addyosmani) (Addy Osmani) **top signal** · [@jxnlco](https://x.com/jxnlco) (Jason Liu) · [@danshipper](https://x.com/danshipper) (Dan Shipper) · [@kieranklaassen](https://x.com/kieranklaassen) (Kieran Klaassen) **top signal** · [@mckaywrigley](https://x.com/mckaywrigley) (McKay Wrigley) · [@ryancarson](https://x.com/ryancarson) (Ryan Carson) · [@mattpocockuk](https://x.com/mattpocockuk) (Matt Pocock) · [@omarsar0](https://x.com/omarsar0) (Elvis Saravia) · [@ThePrimeagen](https://x.com/ThePrimeagen) (ThePrimeagen) · [@erikbern](https://x.com/erikbern) (Erik Bernhardsson) · [@jerryjliu0](https://x.com/jerryjliu0) (Jerry Liu, LlamaIndex) · [@lennysan](https://x.com/lennysan) (Lenny Rachitsky) · [@petergyang](https://x.com/petergyang) (Peter Yang)
