# 1. Agents in git worktrees

## Context

A static site is maintained almost entirely by scheduled agents: data cleanup, guides, translation, fixes, link checks, search performance analysis, a coordinator and a morning report. Each agent is a **role with a written brief**, not a general assistant.

## Design

```mermaid
flowchart TB
    S[scheduler] -->|start role X| R[runner]
    R -->|lock per role| W[(worktree for X<br/>branch agent/X/date)]
    R -->|time limit, budget limit| A[agent process]
    A -->|commits| W
    A -->|reads| L[lessons/X.md<br/>message board]
    R -->|on exit| Q[merge queue]
    Q --> G[merge gate]
    G -->|accepted| M[(main)]
    M --> D[hourly build and deploy]
```

- **One role, one worktree, one branch.** Every run gets a fresh worktree on a new branch cut from `main`. The agent never sees another agent's uncommitted work and never touches the live site or the main checkout.
- **A lock per role.** A role never runs twice at the same time. A second start while the first is still running exits immediately with a log line.
- **Schedule by weight.** Heavy code and content work runs at night, lighter analysis during the day. The build slot is shared machine-wide (see note 2).
- **The runner owns limits, not the agent.** Wall-clock timeout and spend cap are enforced from outside the agent process. An agent cannot extend its own budget.
- **On exit, the branch is queued for the merge gate.** Merging is never the agent's decision.
- **Shared memory is files.** A message board where an agent writes one line when it closes a problem, and a lessons file per role. Both are read at the start of each run.

## Decisions and why

| Decision | Alternative rejected | Why |
|---|---|---|
| Worktrees, one per run | one shared checkout | Two agents in one checkout overwrite each other's files mid-run |
| Branch per run, not per role | long-lived role branch | Long branches drift; small branches merge or fail cleanly |
| Lessons as plain Markdown files | vector memory | Agents need three specific sentences, not similarity search; files are diffable and reviewable |
| Runner enforces limits | "please stay under budget" in the prompt | A prompt is a request; a process kill is a guarantee |

## What broke

- **Two fixers, one bug.** A fixer saw a failing test and repaired it. Two hours later another fixer run saw the same failure (the first fix was not merged yet) and repaired it differently. Fix: every brief requires reading the recent history of a file on `main` before editing it, and checking the message board.
- **Worktrees pile up.** Thousands of files per worktree, dozens of runs a day. Fix: a garbage collector removes worktrees whose branch is merged or archived and whose role lock is free.
- **Commands too complex for the sandbox.** Agents in worktrees chained shell commands with `&&` and pipes, which the tool sandbox rejected hundreds of times. Fix: one simple command per call, stated in the shared brief.

## Rules that survived

1. An agent cannot merge, deploy or change its own limits.
2. Every run starts from a clean worktree at the latest `main`.
3. Before editing a file, read its recent history and the message board.
4. Garbage-collect worktrees on a schedule, not "when the disk is full".
