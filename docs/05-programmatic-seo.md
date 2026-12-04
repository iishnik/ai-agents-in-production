# 5. Programmatic SEO at 13,000 pages without thin content

## Context

An events site generates pages from data: events, venues, areas, dates, categories, in 10 languages. Generating 100,000 pages is easy. The hard part is that search engines are explicit about scaled content made mainly to rank, whoever or whatever writes it. The question for every page type is not "can we generate it" but "does it deserve to exist".

## Design

```mermaid
flowchart LR
    DB[(events database<br/>export)] --> V{viability per page type:<br/>backed by real data?}
    V -- no --> MERGE[not built]
    V -- yes --> T[template with<br/>data-driven blocks]
    T --> Q{content gates:<br/>length, real data,<br/>overlap check}
    Q -- fail --> X[not built]
    Q -- pass --> B[static build, every hour]
    B --> LC[link check:<br/>no orphans, no broken links]
    LC --> SM[sitemaps by page type<br/>+ hreflang across languages]
```

- **Viability before templates.** A page type exists only if its pages can be backed by real data from the database (upcoming events, schedules, venue details), not just a swapped place name. Page types that cannot be backed by data are not built at all.
- **Numbers come from the latest export, never from the model's memory.** Guides that cite counts or dates read them from the data at build time.
- **Content gates in tests.** Guides must meet a minimum length, use real data, and pass a text-overlap check against each other; a separate check looks for pages competing for the same query.
- **The link checker runs on every heavy merge.** One run checked 12,133 pages and found zero orphans and zero broken links; it stays that way because the check is a gate, not a report.
- **Languages are first-class.** Every page links its translations with reciprocal hreflang; sitemaps are split by page type so each stays well under size limits.
- **Hourly rebuild.** Pages rebuild every hour from fresh data.

## Limits and edge cases

- **File-count limits.** The build output grows toward the hosting platform's file-count limit. A file-count check with headroom is part of the merge gate, so growth fails a merge instead of a deploy.
- **Pages for past events.** Past event URLs that search engines already know redirect permanently to the closest living hub; other past pages stay reachable but are marked noindex for a transition period.

## Rules that survived

1. Every page type needs real data behind it. If the only difference between pages is a swapped name, it is one page, not many.
2. Numbers come from data at build time.
3. Content quality is a build gate, not a dashboard.
4. Link integrity is checked on every heavy merge.
5. Limits of the platform (file count, build time) are gates too.
