# 2. The merge gate

## Context

With dozens of agent branches a day, "CI is green" is not enough. The gate also has to answer: is this agent allowed to touch this file, what do we keep from a branch that is half right, and which of twenty branches broke the build?

The generalized implementation is open source: [agent-merge-gate](https://github.com/iishnik/agent-merge-gate).

## Design

```mermaid
flowchart TB
    Q[queued branches] --> T{target green?<br/>cached per commit}
    T -- red --> WAIT[branches wait,<br/>incident to the fixer role]
    T -- green --> S[stage each branch<br/>in a disposable worktree]
    S --> P{policy}
    P -- secret or deleted tests --> REF[refuse whole branch<br/>archive + lesson]
    P -- forbidden files --> DROP[drop those files,<br/>keep the rest + lesson]
    P -- clean --> B
    DROP --> B[one gate run for the batch]
    B -- green --> ADV[advance main]
    B -- red --> BIS[bisect the batch]
    BIS --> ADV
    BIS --> REF
```

- **Policy by role kind.** Code roles may change most of the repository; content roles only content and notes; analysis roles only notes. A few files (crawler rules, sitemap, build config) have exactly one owner role. Tests, CI, the gate and its policy are humans-only. A trusted fixer role may repair tests but may not remove test functions.
- **Partial merges.** A branch with ten good files and one forbidden edit merges the ten.
- **Fatal findings.** A credential in the diff refuses the whole branch: dropping the file would still leave it in history.
- **Heavy and light paths.** A full build of 13,000+ pages takes many minutes. Branches that only touch notes the build never reads run tests only.
- **Batch with bisection.** One gate run for the whole batch; if red, split in halves until the culprit is found.
- **Red target means wait, not refuse.** The target is gated separately (cached per commit), so branches are not blamed for a failure already on `main`.
- **Refused branches are archived, never deleted**, and every refusal writes a one-line lesson to the role's lessons file.

## Numbers

From the gate journal, mid-November to early December 2026:

- 404 agent branches merged.
- 87 branches refused in full or in part since refusal logging started. Of 99 logged refusals, 64 were merge conflicts an automatic rebase could not resolve.
- 16 branches trimmed by path rules. Four of those were false positives: the rule matched a word inside a file name ("sitemap", "robots") instead of an exact path.
- Refusals fell from 35 on the worst day to 1–3 a day, with merges steady at about 20 a day, after lessons were introduced.

## What broke (in the gate itself)

- **The orphan build.** A build that hit its timeout was not really stopped: the gate killed `npm`, but the actual build process kept writing into the same output folder while the next gate started its own build. Gate results stopped meaning anything. Fix: every gate runs in its own process group and the whole group is killed; and only one full build may run on the machine at a time, through a shared build slot.
- **The false red alarm.** The coordinator escalated "main is broken". It was not: several tests read the built site, and in a fresh worktree there was no built site yet, so they failed instead of skipping. Fix: tests skip when their input does not exist; the target's health is checked separately and cached; and the coordinator's brief says to check whether a failure is real before escalating.
- **Word matching.** See the four false positives above. Fix: exact paths and globs only.

## Rules that survived

1. Merging is a separate program with its own rules, never the agent.
2. Test the gate. Bugs in plain Python scaffolding mislead every agent downstream.
3. Kill process groups, not processes.
4. Partial merge beats all-or-nothing when the author is a machine.
5. Every refusal is a lesson the author reads next time.
