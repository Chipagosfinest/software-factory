# Cloudflare Sandbox

*Refreshed 2026-12-07*

## What they do

Cloudflare's sandbox docs describe an isolated place to run code, including untrusted or generated code, on the Workers paid plan. The sandbox cannot read the calling application's memory. The docs also describe a container runtime, sessions, and preview URLs.

## What they do well

The boundary is the isolation claim: the Worker decides what the sandbox may do. No customer count is taken from this page.

At Cloudflare Connect 2026, Sunil Pai said an Agents SDK timeout killed a customer run approaching two hours because a clock treated it as a hang, and that the boundary should be a work budget. His five rules, from the official transcript, are one agent per Durable Object, idempotency keys, writing work into a database, budgeting work rather than time, and Dynamic Workers so the API key is not in the agent's reach. He says the Cloudflare API is 1.17 million tokens of context and that code mode brings that to 1,000 ([transcript](https://www.cloudflare.com/connect/2026/session/your-ai-agent-is-a-distributed-system)).

Pratik Agarwal, on Figma's Nimbus platform, says Figma runs tens of thousands of sandboxes across 15 or 20 AI workloads. On-demand provisioning was 5 to 12 seconds at p99. A warm pool per namespace, started when the user begins typing, brings that under a second. A routing key keeps one user session on one sandbox. A Worker decodes the preview URL back to the Durable Object that owns the container ([transcript](https://www.cloudflare.com/connect/2026/session/how-figma-runs-ai-generated-code-on-cloudflare/)).

## Patterns shown

- [Background agents](../patterns/background-agents/README.md) — isolated containers beside Workers

## Key numbers

| Figure | Meaning | Source |
|--------|---------|--------|
| about 2 hours | Customer Agents SDK run a timeout killed, across three deploys | [Pai, Connect 2026](https://www.cloudflare.com/connect/2026/session/your-ai-agent-is-a-distributed-system) |
| 1.17 million → 1,000 tokens | Cloudflare API as tools, then via code mode, as Pai states it | Same |
| tens of thousands | Sandboxes Figma runs, across 15 or 20 AI workloads | [Agarwal, Connect 2026](https://www.cloudflare.com/connect/2026/session/how-figma-runs-ai-generated-code-on-cloudflare/) |
| 5–12 seconds, then under 1 | p99 provision on demand, then from the warm pool | Same |

## Sources

- [Sandboxes](https://developers.cloudflare.com/sandbox/)
- [Your AI agent is a distributed system](https://www.youtube.com/watch?v=yDoGEqXzR9c) (2026-12-05)
- [Official transcript](https://www.cloudflare.com/connect/2026/session/your-ai-agent-is-a-distributed-system)
- [How Figma runs AI-generated code on Cloudflare](https://www.youtube.com/watch?v=KdOr3vm_oaM) (2026-12-04)
- [Figma transcript](https://www.cloudflare.com/connect/2026/session/how-figma-runs-ai-generated-code-on-cloudflare/)
