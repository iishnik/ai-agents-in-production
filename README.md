# AI agents in production

Architecture notes from systems I run every day: a multilingual static site maintained by 26 scheduled AI agents, a content pipeline of 19 agents, and an LLM-based event aggregator behind a Telegram bot. No demos: what the design looks like after weeks of unattended operation, what broke, and the rule that fixed it.

There is no product code here. The parts that generalize are published as tools:
[agent-merge-gate](https://github.com/iishnik/agent-merge-gate) ·
[deploy-guard](https://github.com/iishnik/deploy-guard) ·
[og-cover-generator](https://github.com/iishnik/og-cover-generator) ·
[claude-code-skills](https://github.com/iishnik/claude-code-skills)

## Scale

| | |
|---|---|
| Static site | 13,000+ pages in 10 languages, rebuilt and deployed every hour |
| Site agents | 26 roles on a schedule, each in its own git worktree |
| Merge gate | 404 agent branches merged in about three weeks |
| Second site | 840+ pages in 4 languages (including Arabic, RTL), articles published by an autopilot |
| Content pipeline | 19 agents from research to finished post |

## Notes

1. [Agents in git worktrees](docs/01-agents-in-worktrees.md): one agent, one branch, one working copy, no access to production.
2. [The merge gate](docs/02-merge-gate.md): path policy, partial merges, batch gates with bisection, lessons from every refusal.
3. [Budgets, timeouts and silent failures](docs/03-budgets-and-silent-failures.md): the failures that cost money and produce nothing.
4. [Self-healing without self-harm](docs/04-self-healing.md): watchdog, deterministic playbooks first, an agent only for the unknown.
5. [Programmatic SEO at 13,000 pages without thin content](docs/05-programmatic-seo.md): which pages earn the right to exist.
6. [An LLM event aggregator](docs/06-llm-event-aggregator.md): a cheap prefilter, schema-checked model extraction, and dedup that merges.

## The short version

- **An agent never merges its own work.** It writes on a branch in its own worktree; a separate program decides what lands.
- **The gate is software too.** Test it like the product, because a bug there misleads every agent downstream.
- **Critical files get exactly one owner role.**
- **Limits live outside the agent**: wall-clock and spend caps per run, enforced by the runner.
- **Silence is a bug.** A run that does nothing still logs why.
- **Refusals teach.** Each one becomes a one-sentence note the agent reads before its next run.
- **Code decides what it can; the model handles the rest, and its output is validated.**
- **People approve what leaves the system**: public posts, money, deletions, changes to the agents' own rules.

None of this is new. It is ordinary engineering discipline (small changes, strict gates, clear ownership, blameless postmortems) applied to authors that work faster than any team and never remember yesterday.

## About

Artur Vakhitov, AI Engineer (AI agents and automation). Bali (UTC+8), working remote.

I build with AI coding agents (Claude Code). These notes were drafted with AI assistance and reviewed by me; the figures come from my own logs.

Related article: [What Broke When I Let 26 AI Agents Run a Website](https://iishnik.com/en/insights/what-broke-26-ai-agents-website/)

Text: MIT, like the tools. Diagrams render on GitHub (Mermaid).
