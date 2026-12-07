# JetBrains Junie

*Refreshed 2026-12-07*

## What they do

Junie is JetBrains' coding agent, with a local product, a CLI, and a web app mentioned on the product page. The page lists tasks such as Spring Boot upgrades and adding test coverage, and it says guidelines and skills teach Junie a team's conventions.

On November 27, 2026, Zed said it worked with JetBrains on ACP v2 (Agent Client Protocol), now in preview. Clients can follow subagent activity, stop supported background commands without canceling the turn, and retry prompts without creating duplicates ([Zed](https://x.com/zeddotdev/status/2126335304193970203)).

On December 1, 2026, JetBrains CEO Kirill Skrygan demoed JetBrains Air, from the video description. Air runs any agent in the IDE, including Junie, locally, in a worktree, or in Air Cloud with the laptop closed. Eco Mode sends simpler tasks to simpler models. The description says that keeps quality and spends 2–3x fewer tokens. Air Teams automations triage issues, fix them, and review the fixes. About 80 teams at JetBrains use them every day. Governance shows which agents people use, sets limits per team or role, and supports a bring-your-own key ([video](https://www.youtube.com/watch?v=BRfArTPbVJA)).

## What they do well

The verifiable claim from this page is that Junie is positioned to change code and to add tests under team guidelines. The page does not describe running the IDE's inspection engine as a gate, so this profile does not claim that.

## Patterns shown

- [Harness engineering](../patterns/harness-engineering/README.md) — an agent inside JetBrains IDEs
- [Verification](../patterns/verification/README.md) — the product page points at test coverage as a task
- [Orchestration](../patterns/orchestration/README.md) — Air Teams pipelines that triage, fix, and review
- [Governance and safety](../patterns/governance-safety/README.md) — per-team limits and a bring-your-own key

## Key numbers

| Figure | Meaning | Source |
|--------|---------|--------|
| 2–3x fewer tokens | Eco Mode, as the description states it, with quality kept | [Air in 4 minutes](https://www.youtube.com/watch?v=BRfArTPbVJA) |
| about 80 teams | JetBrains teams using Air Teams automations every day, same description | Same |

## Sources

- [Junie](https://www.jetbrains.com/junie/)
- [ACP v2 with Zed, 2026-11-27](https://x.com/zeddotdev/status/2126335304193970203)
- [JetBrains Air in 4 minutes](https://www.youtube.com/watch?v=BRfArTPbVJA) (2026-12-01)
