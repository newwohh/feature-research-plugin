---
description: Research whether a product feature exists in the current app or market, compare competitors, cite evidence, and recommend build, differentiate, validate first, or do not build.
---

# Feature Research

Research: $ARGUMENTS

## Method

1. Inspect the current app first: UI, routes, APIs, data model, docs, changelog, feature flags, tests, and issues. Mark findings **observed**, **inferred**, or **unknown**.
2. Search direct competitors and adjacent substitutes. Verify feature existence, user flow, limitation, availability/pricing, and a direct evidence URL.
3. Compare user, workflow, integration, quality, speed, privacy, pricing, and edge cases. Recommend the smallest testable next step: `build`, `differentiate`, `validate first`, or `do not build`.

## Tools and sources

- Inspect code with available file search, `rg`, Git history, issues, docs, routes, APIs, schemas, tests, and feature flags. Use the browser for the live app and public docs; trace a user flow rather than trusting component names.
- Use web search, then open the cited result. Search primary sources first (product pages, help centers, API docs, release notes, pricing, app stores), then GitHub repositories/issues/discussions, then user evidence (Reddit, Hacker News, Product Hunt, Stack Overflow, G2, Capterra, public forums).
- Use these query patterns:

```text
"[competitor]" "[feature]"
site:reddit.com "[competitor]" "[feature]"
site:reddit.com "[feature]" (missing OR request OR workaround OR frustrating)
site:news.ycombinator.com "[competitor]" "[feature]"
site:github.com "[competitor]" "[feature]" (issues OR discussions)
```

- Start with a 12-month recency filter; use 24 months for mature or slow-moving products. Treat one forum post as an anecdote; seek repeated signals across independent sources.

## Rules

- Do not claim a market feature without a direct source URL. Cite sources beside the relevant claim, never a search-result page.
- Separate facts, assumptions, and unknowns. If app material is unavailable, say so.
- Do not write code, alter external systems, or contact people unless explicitly asked.
- Omit generic market commentary and irrelevant competitors.

## Output

# [Feature] research

> **Verdict:** `build | differentiate | validate first | do not build`  
> **Why:** one sentence  
> **Confidence:** high / medium / low — why

## 1. Current app

| Status | Finding | Evidence |
|---|---|---|
| Observed | | |
| Inferred | | |
| Unknown | | |

## 2. Market evidence

| Product | Exists? | User flow / limitation | Evidence |
|---|---|---|---|

## 3. Opportunity

- **Table stakes:**
- **Differentiated angle:**
- **Risks / dependencies:**

## 4. Next move

- **Smallest validation or MVP:**
- **Success signal:**
- **Decision after test:**

*Researched: YYYY-MM-DD · Include only sources used above.*
