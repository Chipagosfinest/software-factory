# Daytona

*Refreshed 2026-12-07*

## What they do

Daytona's docs organize sandboxes, snapshots, and warm pools as first-class sections, along with isolation and persistence. The pages are the agent execution environment, not a coding model.

## What they do well

Warm pools and snapshots are both in the docs navigation, which is the claim this profile makes. No cold-start millisecond figure is stated on the introduction that was fetched.

On December 5, 2026, Ivan Burazin wrote that agents broke CI/CD's scaling math. CI used to scale with pull requests, and pull requests scaled roughly linearly with engineers. One engineer can now ship 20–30x the pull requests, and agents run more iterations per pull request because CI is the feedback loop. He says the compute is overwhelmingly CPU and is compounding, and that CI infrastructure is one of the fastest-growing infrastructure categories ([post](https://x.com/ivanburazin/status/2129052645000135027)).

## Patterns shown

- [Background agents](../patterns/background-agents/README.md) — sandboxes with snapshots and warm pools

## Key numbers

| Figure | Meaning | Source |
|--------|---------|--------|
| 20–30x | Pull requests one engineer can now ship, as Burazin states it | [2026-12-05 post](https://x.com/ivanburazin/status/2129052645000135027) |

## Sources

- [Docs](https://www.daytona.io/docs)
- [Agents broke CI scaling, 2026-12-05](https://x.com/ivanburazin/status/2129052645000135027)
