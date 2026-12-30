# Clément Deust

**Founder & Solutions Architect at [ai-architect.tools](https://ai-architect.tools)**

I’ve taken my open-source tools from software architecture to production, including the code, CI pipelines and DevOps work behind them. With clients, I work as a Forward Deployed Engineer alongside the people who will use the software.

Before I propose a pilot, I spend time with the people doing the work. We follow a real request, see where the team loses time and agree on what a good result looks like. Sometimes a simpler form or a CI check solves the problem. Sometimes it’s worth testing AI.

I design, build and deploy the solution with the team. We compare similar cases against the same quality requirements, counting the time spent reviewing and correcting the output. If a draft takes an hour less to write but an extra hour to check, nobody has saved any time.

For teams budgeting a migration, I start with a paid pilot on a representative module. That gives me a basis for a fixed price per deliverable.

[Describe a task your team wants to improve](https://ai-architect.tools/contact) · [How I work](https://ai-architect.tools/services)

## What I check before a change ships

**A build that stopped.** [Seven checks passed](https://ai-architect.tools/blog/seven-green-checks) on an earlier Architect OS build. The test and its expected answer could both point to the wrong repository. A separate review caught the problem. [The archived record](https://github.com/cdeust/architect-os/blob/14352fe76d649f2b26f9ea503d71d528d21ceb1f/steps/git-env-b/record.json) shows why the change stopped.

**A change I approved.** On 30 December 2026, [Architect OS](https://github.com/cdeust/architect-os) completed its first full cycle on GitHub. A launcher found the repository root when run from source, but picked the `packages` directory after compilation. Claude Sonnet wrote the fix. A separate Claude Opus session reviewed it. I approved the intent, specification, plan and final pull request.

[Intent #454](https://github.com/cdeust/architect-os/pull/454) → [Spec #455](https://github.com/cdeust/architect-os/pull/455) → [Plan #457](https://github.com/cdeust/architect-os/pull/457) → [Build and review](https://github.com/cdeust/architect-os/actions/runs/52777686136) → [Gate](https://github.com/cdeust/architect-os/actions/runs/52780013866) → [Merged PR #458](https://github.com/cdeust/architect-os/pull/458)

The [review report](https://github.com/cdeust/architect-os/blob/0cff64213b2bafbc0063847578c7978e840a9672/steps/launcher-root-delivered/report.md) records all seven acceptance criteria as met. Two were assessed by reading the code. Both examples come from my own open-source project. The journal shows [how the workflow evolved](https://ai-architect.tools/blog).

## Engineering background

I’ve spent about 15 years in software delivery, including native mobile development and legacy modernisation. A tool I built became part of the daily work of technical analysts. They used it to trace the impact of a business request before handing the spec to developers.

- [AI Architect Spec](https://github.com/cdeust/ai-architect-mcp-spec) turns a request into acceptance criteria and checks the plan against them.
- [AI Architect Codebase](https://github.com/cdeust/ai-architect-mcp-codebase) maps symbols and dependencies to help trace what a change could affect.
- [Cortex](https://github.com/cdeust/Cortex) gives coding agents local-first memory. My [archived retrieval benchmark](https://github.com/cdeust/harness-comparison) led to merged contributions to [Claude Mem](https://github.com/thedotmack/claude-mem/pull/3693) and [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp/pull/1832).
- [When passing tests weren’t enough](https://github.com/cdeust/architect-os/blob/561edd24f2cfb66fce64abebc17c5ee379ff2532/docs/design/journal/389.md) shows how mutation testing exposed gaps in our checks.

[Engineering notes](https://ai-architect.tools/notes) · [Zetetic Agents](https://github.com/cdeust/zetetic-team-subagents)
