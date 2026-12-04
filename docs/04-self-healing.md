# 4. Self-healing without self-harm

## Context

The owner of the system is away from the computer most of the day. Every failure that waits for a human costs hours. The goal: the system repairs common failures itself, quickly, and does not make things worse when it meets an unknown one.

## Design

```mermaid
flowchart TB
    W[watchdog<br/>every 5 minutes] --> C{known symptom?}
    C -- yes --> P[deterministic playbook]
    P --> V{check passes<br/>on re-run?}
    V -- yes --> OK[log + note in daily report]
    V -- no, 3 attempts --> E
    C -- no --> E[repair agent]
    E --> V2{check passes?}
    V2 -- no --> H[alert a human<br/>with what was tried]
    V2 -- yes --> OK
```

- **Watchdog first, model second.** A small deterministic watchdog runs every five minutes and walks a list of checks: a scheduled service not running, a hosted service that needs a redeploy, a local checkout out of sync with its remote, a pipeline paused by a condition that has since cleared. A separate, slower health pass runs every ten minutes.
- **Playbooks are code.** Each known symptom maps to an idempotent action: restart the service, trigger a redeploy, sync git (fast-forward when possible; when branches have diverged, merge and run the tests before accepting), clear a pause whose cause is gone. No model call.
- **Verified by the same check.** A playbook is successful only if the check that detected the problem passes when it runs again. "The command exited 0" is not success.
- **Bounded.** Three failed attempts, or a symptom with no playbook, go to a repair agent; if that does not clear the check either, a human gets an alert with what was observed and what was tried.
- **Singleton, scheduled from outside.** The watchdog is started on an interval by the operating system's scheduler and holds a file lock, so a slow run and the next start can never overlap.
- **Every new failure becomes a playbook.** When something new is fixed by hand, the follow-up is a check and a playbook, so the same failure fixes itself next time.

## Decisions and why

| Decision | Why |
|---|---|
| Deterministic playbooks before any agent | Known failures need speed and predictability, not creativity |
| Pause flags have kinds | A flag raised for a condition (low disk) is cleared automatically once the condition is gone; a flag that needs a human decision is never touched by the healer |
| Tests on diverged merges, not on fast-forwards | A fast-forward adds nothing that has not already been through the merge gate; a real merge creates a new tree that has not been tested |
| Interval start + lock instead of a long-running daemon | A crashed run simply ends; the next interval starts clean |

## Rules that survived

1. Deterministic playbooks for known failures; a model only for unknown ones.
2. Verify by re-running the check that found the problem.
3. Retry a bounded number of times, then escalate with evidence.
4. A fixed failure is not done until the system can fix it alone next time.
5. The healer never clears a stop that a human set.
