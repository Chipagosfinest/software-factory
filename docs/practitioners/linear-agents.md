# Linear agents

*Refreshed 2026-12-07*

## What they do

Linear documents agents as participants in the issue tracker. A person delegates an issue by assigning it to an agent, which is what starts the agent.

Linear's own cloud coding agent, shown on November 12, 2026, starts a cloud sandbox, clones the repo, and uses the context already on the issue. It runs the app before it returns a draft pull request, with a description and a screenshot. Comments in Linear steer it, and the pull request updates as it edits. The same day, the agent accepts a bring-your-own key for OpenAI, Anthropic, or a compatible gateway, so the team uses its own credits and negotiated rates. Karri Saarinen says it can be started from Slack, from an assigned issue, or as a triage and bug-fixing factory with Loops.

On November 25, 2026, Saarinen described an in-app feedback function that sends feedback to Linear triage. Linear triages it and starts a cloud coding agent, and he reviews the work later ([post](https://x.com/karrisaarinen/status/2125633167545745591)). On November 30 he wrote that a decision made Friday showed up about 20 minutes later in production code. He calls it an accidental software factory for a personal email app: send to Linear triage, and Linear triages and builds. He says he is merging about 15 pull requests a week, "10x" ([post](https://x.com/karrisaarinen/status/2127266538051055896)).

On December 2, 2026, Linear said cal.com fixed 600 bugs in a matter of weeks. The post's timestamps are the line: a Linear agent in Slack files the bug in Triage, an automation rates complexity, a coding agent drafts a pull request, a second automation checks CI, and low-risk pull requests auto-merge while the rest go to an engineer ([post](https://x.com/linear/status/2128146464840798290)). The same day's video description says Matt Litherland, head of Product at Cal.com, found close to 600 small issues in triage, engineers were clearing them on a support rotation, and within a few weeks of Linear Automations plus the cloud coding agent the backlog was at zero. The team now gets through hundreds of tickets a week ([video](https://www.youtube.com/watch?v=oY72PvPbEfc)). On December 6 Saarinen wrote that factories are for low-creativity work: bugs, docs, assets, maintenance, chores, and expanding ([post](https://x.com/karrisaarinen/status/2129481373199343979)). On December 7 he said to call that automation, and to automate what the team understands, what happens at volume, and what a person's effort does not change. He names Linear's own list: triage that investigates over MCP and returns a fix, a report, or a docs update; assets; removing unused flags and code; QA that returns videos and screenshots; performance monitoring; and customer asks. He says 1,000 bugs a week or a month is enough of a target, and that a team should not automate every kind of work at once ([post](https://x.com/karrisaarinen/status/2129737435324260549)).

## What they do well

The tracker is the control plane: the issue, its assignment, and the agent's granted scopes. The page describes that handoff. It does not publish how many agents are installed or how often their work merges.

Saarinen says one customer building a bug-fixing factory on Linear has seen fix times fall, basically to zero. That is his claim about an unnamed customer. Linear Reviews, the same day, can show a team's own risk scores, risk areas, and explanations on each pull request.

## Patterns shown

- [Orchestration](../patterns/orchestration/README.md) — the issue is the assignment that starts an agent
- [Verification](../patterns/verification/README.md) — the agent runs the app before the draft, and a team can attach its own risk scores

## Key numbers

| Figure | Meaning | Source |
|--------|---------|--------|
| basically zero | One unnamed customer's bug-fix time, as Saarinen stated it | [2026-11-12 post](https://x.com/karrisaarinen/status/2120928839882936621) |
| about 20 minutes | Friday decision to production code, his personal email app | [2026-11-30 post](https://x.com/karrisaarinen/status/2127266538051055896) |
| about 15 / week | Pull requests he says he is merging, which he calls "10x" | Same |
| 600 | Bugs Linear says cal.com fixed in a matter of weeks | [2026-12-02 post](https://x.com/linear/status/2128146464840798290) |
| close to 600, then zero | Issues in triage when Litherland joined, and the backlog a few weeks later, as the video description states it | [2026-12-02 video](https://www.youtube.com/watch?v=oY72PvPbEfc) |
| hundreds / week | Tickets the Cal.com team now gets through, same description | Same |
| 1,000 / week or month | Volume Saarinen says is enough to justify automating bugs | [2026-12-07 post](https://x.com/karrisaarinen/status/2129737435324260549) |

## Sources

- [Agents in Linear](https://linear.app/docs/agents-in-linear)
- [Feature overview: Linear cloud coding agent](https://www.youtube.com/watch?v=MBqlLGilgpo) (2026-11-12)
- [Bring your own key, 2026-11-12](https://x.com/linear/status/2120925693177696366)
- [Bug-fixing factory, 2026-11-12](https://x.com/karrisaarinen/status/2120928839882936621)
- [Bring your own risk scores, 2026-11-12](https://x.com/linear/status/2120984092699496619)
- [Feedback to triage, 2026-11-25](https://x.com/karrisaarinen/status/2125633167545745591)
- [Accidental factory, 2026-11-30](https://x.com/karrisaarinen/status/2127266538051055896)
- [cal.com, 600 bugs, 2026-12-02](https://x.com/linear/status/2128146464840798290)
- [How Cal.com automated bug fixing](https://www.youtube.com/watch?v=oY72PvPbEfc) (2026-12-02)
- [Factories for low-creativity work, 2026-12-06](https://x.com/karrisaarinen/status/2129481373199343979)
- [Call it automation, 2026-12-07](https://x.com/karrisaarinen/status/2129737435324260549)
