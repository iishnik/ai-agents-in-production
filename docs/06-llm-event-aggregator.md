# 6. An LLM event aggregator

## Context

Local events are announced in public Telegram channels and on venue websites, in several languages, in every imaginable format: a poster with three lines of text, a weekly schedule, a reschedule notice, a repost of a repost. The aggregator turns that stream into clean, deduplicated event cards for a Telegram bot, a Mini App and a website.

## Design

```mermaid
flowchart LR
    TG[public channels] --> COL[collectors]
    WEB[venue websites<br/>adapters] --> COL
    COL --> PRE{cheap prefilter:<br/>looks like an event?}
    PRE -- no --> SKIP[skip, no model call]
    PRE -- yes --> LLM[model extraction:<br/>delimited message +<br/>post date to strict JSON]
    LLM --> VAL{schema + confidence floor}
    VAL -- fail --> DROP[discard]
    VAL -- pass --> NORM[normalize:<br/>areas, categories, venue]
    NORM --> DD{duplicate?}
    DD -- yes --> MERGE[merge into the<br/>existing event + record source]
    DD -- no --> NEW[(events)]
    MERGE --> NEW
    NEW --> BOT[bot + Mini App]
    NEW --> EXP[hourly export<br/>to the website]
```

- **Collectors are boring on purpose.** Channel readers and one small adapter per website. An adapter that breaks fails alone; the rest keeps running.
- **A cheap prefilter decides what deserves a model call.** Regex and keyword rules answer one question: does this message look like an event at all? Chatter, ads and replies never reach the model, which is where most of the cost saving comes from.
- **The model extracts; code checks.** Messages that pass go to the model with the text clearly delimited as data and the post date included, and the answer must match a strict JSON schema. Answers below a confidence floor are discarded rather than shown.
- **Relative dates use the post date.** "Tomorrow" and "this Friday" are resolved against when the message was posted, not when it was processed, because the post date is part of the input.
- **Dedup merges, it does not just skip.** The same event appears in several channels and on the venue's site. Candidates are matched on venue, a time window and a normalized title; a match is merged into the existing card and the extra source is recorded, so details from each copy survive.
- **Untrusted input stays data.** Message text is never presented to the model as instructions, and nothing the model returns is executed; it is parsed against the schema or dropped.

## Decisions and why

| Decision | Alternative rejected | Why |
|---|---|---|
| Prefilter, then model for every candidate | regex extraction for everything | Formats vary too much across channels and languages; regex is good at "is this an event", not at "what exactly is it" |
| Strict schema + confidence floor | trust the model's JSON | A wrong date on a public card is worse than a missing card |
| Merge duplicates with source tracking | keep the first copy | Different copies carry different details (price, link, poster) |
| Per-source stats | one global health check | A single quiet source is invisible in global numbers |

## Rules that survived

1. Spend model calls only on messages that already look like events.
2. The model's output is data to validate, never something to trust or execute.
3. Inputs from the internet are data, never instructions.
4. Dedup merges and keeps provenance.
5. Every source can fail alone, and per-source statistics show which one went quiet.
6. Sends to users are idempotent: a restart never delivers the same digest twice, and site newsletters need explicit human approval before they go out.
