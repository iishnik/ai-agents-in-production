# 3. Budgets, timeouts and silent failures

## Context

The worst failures did not crash anything. They spent money and produced nothing, and from the outside they looked exactly like "the agent ran".

## Three examples

- **The coordinator that waited politely.** For two days the coordinator ran long sessions and merged nothing, because `main` was red and its brief had no instruction for that case. Its daily plan file sat a full day out of date, because nothing told it to refresh the plan when it decided to skip.
- **The run that never started.** One run failed before the agent started, with an `exec format error` from the launcher. The scheduler saw a finished job.
- **The platform cap.** A hosted service behind the Telegram bot was stopped by the hosting provider when a monthly compute cap was reached. Every process-level health check was green, because there was no process left to check.

## Design

```mermaid
flowchart LR
    R[runner] -->|wall clock| K[kill process group<br/>on timeout]
    R -->|spend per run| C[cap per run]
    A[agent] -->|every run| LOG[(run log:<br/>start, end, result, reason)]
    LOG --> REP[morning report:<br/>runs, merges, refusals, reasons]
    EXT[external probe] -->|public URL| H{health}
    H -- down --> ALERT[alert + playbook]
```

- **A cap per run, not per month.** A per-run budget turns a runaway loop into a small, visible cost instead of a surprise at the end of the month. Typical runs have a 45 to 60 minute wall-clock limit.
- **Every run leaves a trace.** Start, end, exit status, and a reason. A run that decides to do nothing writes one line saying why. Silence must look different from "nothing to do".
- **A morning report with numbers, not adjectives.** Runs, merges, refusals and the reason for each. It takes two minutes to read and catches most problems before users do.
- **Probe from the outside.** The lesson of the platform cap: health has to be checked through the public URL the users hit, not by asking a process if it is alive, and platform limits (compute caps, disk quotas) deserve alerts of their own.
- **Disk is a dependency.** A daily backup silently failed for days because uncompressed manual copies filled the volume. Fix: compressed copies, and watching disk usage well before it reaches 100 percent.

## Rules that survived

1. Limits live in the runner, outside the agent.
2. "Did nothing" is a result that must be logged with a reason.
3. Every brief has an explicit branch for "the world is broken" (red main, missing input, no network): what to log, whom to tell, when to stop.
4. Health checks go through the same door as users.
5. Read the numbers daily. Trends catch what single alerts miss.
