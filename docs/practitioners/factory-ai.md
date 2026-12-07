# Factory.ai

*Refreshed 2026-12-07*

## What they do

Factory's docs index describes a product surface for coding agents: Missions, Droids, computers and environments, and remote control, plus harness customization and model independence. This profile does not repeat leaderboard ranks from other notes in this repo.

On October 30, 2026, Factory said it acquired Typedef, a context layer that helps agents understand enterprise data, so Droids have clearer lineage and evidence for migrations, pipeline debugging, and model refactors. The same day, @matanSF wrote: "People often over-index on the code generation step. Enterprise agents live or die by the data."

On November 4, 2026, Factory said HumanLayer is joining, with Dex Horthy (@dexhorthy) and @0xblacklight. HumanLayer is a multiplayer coding-agent IDE and cloud for running agents locally or in the background.

On November 6, 2026, Eno Reyes defined a software factory as the same stages for every piece of work, standardizing the process rather than the output. Work starts from a signal, a person picks it up with Droid or a workstream triages it, every change gets the same checks regardless of author, and validation hill-climbs a regret-free merge rate, with production breaks traced back to the causing PR as new signals.

On December 6, 2026, Dex Horthy posted software-factory advice that starts at item 2. He says the data suggests models cannot maintain a codebase over time, so a team should maintain system understanding. Thirty minutes of planning up front saves hours in review, and specs have diminishing returns because some decisions only happen against the code ([post](https://x.com/dexhorthy/status/2129689840921006381)). On December 7, Matan Grinberg wrote that codifying requirements and institutional knowledge into specs, linters, tests, docs, skills, and sandboxes strictly improves the software, and that those artifacts and the workflow are the software factory ([post](https://x.com/matanSF/status/2129804680884871360)). On December 5, Harrison Chase described Factory workstreams as agents driving long-running goals by spawning subagents, with a ticketing system the agents use so the plan is not kept only in context ([article](https://x.com/i/article/2129254598766628864)).

On November 17, 2026, Factory introduced Chained Automations. One automation can trigger the next, pass its outputs in as context, and start from a schedule, Slack, a webhook, or a GitHub event. On November 18, Factory said NVIDIA post-trained Nemotron with Factory inside NVIDIA's own air-gapped network, and that Factory was the only commercially supported harness NVIDIA deployed there. Researchers in that environment got long-running agents and full execution traces.

## What they do well

The docs present Missions and Droids as the way work is packaged, with environments the agent runs in and a remote-control path. Autonomy and safety are a documented section, which is the harness boundary rather than a measured outcome.

## Patterns shown

- [Background agents](../patterns/background-agents/README.md) — Droids, environments, and remote control
- [Orchestration](../patterns/orchestration/README.md) — Missions as a named workflow surface; chained automations pass outputs downstream
- [Governance and safety](../patterns/governance-safety/README.md) — an air-gapped NVIDIA deployment, with execution traces kept inside that network

## Key numbers

No quantitative claim is repeated here. The sources describe the system without a figure this profile uses.

## Sources

- [Docs](https://docs.factory.ai)
- [Typedef acquisition, 2026-10-30](https://x.com/factory/status/2116214422779953574)
- [@matanSF, 2026-10-30](https://x.com/matanSF/status/2116215162898436176)
- [HumanLayer joins Factory, 2026-11-04](https://x.com/factory/status/2118033889772155121)
- [Software factory definition, 2026-11-06](https://x.com/EnoReyes/status/2118767454721851680)
- [Chained Automations, 2026-11-17](https://x.com/factory/status/2122745039445180478)
- [NVIDIA air-gapped deployment, 2026-11-18](https://x.com/factory/status/2123106207997247855)
- [Dex Horthy on factories, 2026-12-06](https://x.com/dexhorthy/status/2129689840921006381)
- [Codifying requirements, 2026-12-07](https://x.com/matanSF/status/2129804680884871360)
- [Workstreams as tickets, Harrison Chase, 2026-12-05](https://x.com/hwchase17/status/2129260263098679585)
