# Clément Deust

**I help engineering teams budget a code migration by migrating one representative module first.**

I’m a solutions architect and the founder of [AI Architect](https://ai-architect.tools). We start with a short paid pilot on your own code. Together we agree on the behaviour to preserve, review the migrated code and measure the work. I use that evidence to quote a fixed price per deliverable.

[Discuss a migration](https://ai-architect.tools/contact) · [See how the pilot works](https://ai-architect.tools/services#migrations)

## Two examples from my own repositories

**Porting a Swift engine to TypeScript.** I built a [Swift prototype](https://github.com/cdeust/ai-prd-builder), reworked the engine in a private Swift codebase, then [ported it to TypeScript](https://github.com/cdeust/ai-architect-mcp-spec/commit/a7660827c6ee5dac64731ca39e6e456e8ba0ad3d). The port became [AI Architect Spec](https://github.com/cdeust/ai-architect-mcp-spec). The first commit includes the validation rules I carried over.

**Taking a change all the way through review with Claude.** On 30 December 2026, [Architect OS](https://github.com/cdeust/architect-os) completed its first full cycle on GitHub. A launcher found the repository root when run from source, but picked the `packages` directory after compilation. Claude Sonnet wrote the fix. A separate Claude Opus session reviewed it. I approved the intent, specification, plan and final pull request.

[Intent #454](https://github.com/cdeust/architect-os/pull/454) → [Spec #455](https://github.com/cdeust/architect-os/pull/455) → [Plan #457](https://github.com/cdeust/architect-os/pull/457) → [Build and review](https://github.com/cdeust/architect-os/actions/runs/52777686136) → [Gate](https://github.com/cdeust/architect-os/actions/runs/52780013866) → [Merged PR #458](https://github.com/cdeust/architect-os/pull/458)

The [review report](https://github.com/cdeust/architect-os/blob/0cff64213b2bafbc0063847578c7978e840a9672/steps/launcher-root-delivered/report.md) records all seven acceptance criteria as met. Two were assessed by reading the code. That distinction matters when you decide what to ship.

## Engineering background

I’ve spent about 15 years in software delivery, including native mobile development and legacy modernisation. A tool I built became part of the daily work of technical analysts. They used it to trace the impact of a business request before handing the spec to developers.

- [AI Architect Codebase](https://github.com/cdeust/ai-architect-mcp-codebase) maps symbols and dependencies to help trace what a change could affect.
- [Cortex](https://github.com/cdeust/Cortex) gives coding agents local-first memory. My [archived retrieval benchmark](https://github.com/cdeust/harness-comparison) led to merged contributions to [Claude Mem](https://github.com/thedotmack/claude-mem/pull/3693) and [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp/pull/1832).
- [When passing tests weren’t enough](https://github.com/cdeust/architect-os/blob/561edd24f2cfb66fce64abebc17c5ee379ff2532/docs/design/journal/389.md) shows how mutation testing exposed gaps in our checks.

[Engineering journal](https://ai-architect.tools/blog) · [Notes](https://ai-architect.tools/notes) · [Zetetic Agents](https://github.com/cdeust/zetetic-team-subagents)
