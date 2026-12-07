# Kiro

*Refreshed 2026-12-07*

## What they do

Kiro is AWS's coding agent. The docs index lists specs, steering, hooks, MCP, custom agents, and cloud sessions. Specs are the path "plan a feature with requirements, design, and tasks."

## What they do well

The spec is the artifact before implementation. Hooks and a local command sandbox are separate documented controls. No internal-adoption figure is on the docs home.

On December 1, 2026, Kiro said Shared Kiro Crew is live: one crew, shared memory, skills, and schedules, so a correction sticks for the team ([post](https://x.com/kirodotdev/status/2127613708549439792)). The [November 30 write-up](https://kiro.dev/blog/crew-for-teams/) says the crew also shares webhooks, tool permissions, an identity, and an inference budget. Personal crews stay separate. A review crew can comment and request changes and cannot approve or merge. The crew acts as its own GitHub or Jira account. Memory is SQLite with embeddings on the crew's disk. Skills are files, and a team can require approval before the crew writes them. The crew can run Kiro, Claude Code, Codex, or another supported agent. It is set up from the Kiro console in an AWS account. A same-day walkthrough, from its description, says one memory carries across the IDE, CLI, web, mobile apps, and Kiro Crew. The example is a pull-request naming convention the crew applies without being asked ([video](https://www.youtube.com/watch?v=Fd2FaNBUWMU)).

## Patterns shown

- [Harness engineering](../patterns/harness-engineering/README.md) — specs that split requirements, design, and tasks
- [Verification](../patterns/verification/README.md) — hooks and a local command sandbox around the agent
- [Memory and knowledge](../patterns/memory-knowledge/README.md) — one crew memory and skill set for the team, separate from a personal crew

## Key numbers

No quantitative claim is repeated here. The sources describe the system without a figure this profile uses.

## Sources

- [Docs](https://kiro.dev/docs)
- [Shared Kiro Crew, 2026-12-01](https://x.com/kirodotdev/status/2127613708549439792)
- [Shared Kiro Crew write-up, 2026-11-30](https://kiro.dev/blog/crew-for-teams/)
- [Memory across IDE, CLI, web, mobile, and Crew](https://www.youtube.com/watch?v=Fd2FaNBUWMU) (2026-12-01)
