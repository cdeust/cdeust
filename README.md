# Clément Deust

**Solutions architect and founder building [ai-architect.tools](https://ai-architect.tools).**

I work with engineering teams on the parts of AI-assisted delivery that are hardest to trust: figuring out what a change will touch, deciding what needs to be checked, and showing what actually passed before it ships.

I’ve spent about 15 years in software delivery, including native mobile and legacy modernization. One tool I built for a team became a daily step for technical analysts: they used it to trace the impact of a business request before handing the spec to developers. That’s the work I want to do more of: start with a real workflow, build alongside the people using it, and measure what gets easier to verify.

## What I’m building

- **[Architect OS](https://github.com/cdeust/architect-os)** is my main project. It’s an open-source system for coordinating AI-assisted software changes with human approval, sandboxed execution, and evidence tied to the exact commit.
- **[Spec](https://github.com/cdeust/ai-architect-mcp-spec)** turns a request into explicit acceptance criteria and checks that the plan covers them.
- **[Codebase](https://github.com/cdeust/ai-architect-mcp-codebase)** maps symbols, dependencies, and likely impact in an existing repository.
- **[Cortex](https://github.com/cdeust/Cortex)** gives coding agents local-first persistent memory with reproducible retrieval benchmarks.

## How I test the work

- **[Verification journal: when passing tests weren’t enough](https://github.com/cdeust/architect-os/blob/561edd24f2cfb66fce64abebc17c5ee379ff2532/docs/design/journal/389.md).** Mutation testing exposed checks the suite wasn’t proving. The journal records what changed and which checks caught it afterward.
- **[Memory retrieval A/B benchmark](https://github.com/cdeust/harness-comparison)** (archived). I published the misses as well as the wins. The work led to two merged upstream contributions: [date context in Claude Mem search](https://github.com/thedotmack/claude-mem/pull/3693) and [documentation references in Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp/pull/1832).

If your team is trying to make AI-assisted changes auditable on an existing codebase, I’d like to hear which check still sends you back to the diff even when CI is green.

[ai-architect.tools](https://ai-architect.tools) · [Engineering notes](https://ai-architect.tools/notes) · [Zetetic Agents](https://github.com/cdeust/zetetic-team-subagents)
