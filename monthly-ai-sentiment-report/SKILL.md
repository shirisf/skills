---
name: monthly-ai-sentiment-report
description: Produce Metabase's monthly "AI sentiment" competitive-intelligence report from Octolens social listening and publish it to Notion under "Competitive Report - Community & Beyond". Use when asked for the monthly AI sentiment report, AI sentiment for a given month, or community sentiment on Metabase vs. competitors around AI.
---

# Monthly AI sentiment report

Produce Metabase's monthly "AI sentiment" competitive-intelligence report and publish it to Notion. Follow the same format, sourcing and rigor as the existing reports under the **Competitive Report - Community & Beyond** Notion page.

- Parent page ID: `39d69354c9018019b114f70db6c0913c`
- Parent page URL: https://app.notion.com/p/39d69354c9018019b114f70db6c0913c

## 1. Read the template first

1. Fetch the parent page with the Notion fetch tool. It has the full methodology (what the report is, and important caveats).
2. Fetch the two most recent monthly report sub-pages linked from it (titled like "November 2026 - AI sentiment (Full Month)"). Use them as the exact structural template. Don't reinvent the format; replicate it.

## 2. Reporting window

The report covers the **full previous calendar month**, inclusive. Compute it from today's date at run time. For example, if today is August 1, the window is `2026-07-01T00:00:00Z` to `2026-07-31T23:59:59Z`.

If the user names a specific month, report on that month instead.

## 3. Data source: Octolens

Use the Octolens social-listening connector tools (for example `list_mentions`, `list_keywords`, `list_tags`, `workspace`). If they're deferred, load them with ToolSearch in one call.

1. Call `list_keywords` first and resolve the numeric keyword ID for the keyword literally named **"metabase"**. Don't hardcode the ID; it may change. This is the base population for the report.
2. Also note the IDs for **"superset"**, **"thoughtspot"** and **"embedded analytics"** if they're tracked.

### Gathering data

- `list_mentions` results are large. Use small `limit` values (10–25) and paginate with `cursor` across the full month.
- If a result is spooled to a file, inspect it with `jq` or Bash rather than dumping raw JSON into context.
- This data-heavy step is a good candidate for a general-purpose subagent. Have it return only the finished structured analysis, not raw dumps.

## 4. Competitor buckets

Of the total Metabase-tagged posts in the window, compute co-mention counts and sentiment splits for:

Sigma, Tableau, Power BI, Looker, Hex, Omni, Lightdash, Preset, Databricks, Claude, LLMs / ChatGPT (general).

Octolens has no per-competitor keywords, so build the buckets by reading the title and body of each mention and flagging genuine mentions. Don't rely on a blind substring match. Spot-check for false positives, for example:

- "sigma" as a statistics term
- "hex" as a color code
- Looker Studio vs. enterprise Looker

Report buckets with zero or thin volume as such; don't omit them.

## 5. Hard gaps

Separately pull mentions tagged `bug_report`, `product_question`, `user_feedback` (or similar tags returned by `list_tags`) in the same window. Build a severity-rated table (🔴 High / 🟡 Medium / ⚪ Low) of product gaps, bugs and unmet needs, each with a real quote, source and link.

## 6. Report structure

Use this exact order. The methodology note goes at the **bottom**, not the top.

1. Blockquote header: `**Window:** [start] to [end] (full calendar month) · **Source:** Octolens social listening · **Prepared:** [today's date]`
2. `## What changed vs. the prior period ([prior window label])` — a few bullets comparing this month with the most recent prior report: volume changes, sentiment shifts, new vs. resolved themes. Put this directly after the header.
3. `## [Month Year] - TLDR` — a 3–5 sentence synthesis of the dominant AI-related patterns, plus 3–4 pull quotes with real sources.
4. `## Quant: co-mentions & sentiment, by competitor` — table with columns: Competitor, Co-mentions, Positive, Neutral, Negative, % Positive, % Negative. Follow it with a `**Read, by competitor:**` bullet list, one short paragraph per bucket.
5. `## Qualitative highlights, by competitor` — table with columns: Competitor, Sentiment, Date, Source, Quote, Link. Several rows per competitor where available.
6. `## Hard gaps surfaced on Octolens ([Month Year])` — the severity-rated gaps table.
7. `## AI positioning synthesis` — 4–5 numbered insights, grounded in this month's data, about Metabase's AI positioning vs. competitors.
8. `## Methodology note` — total posts in the window, volume or skew caveats, competitor text-matching caveats, and a note that all figures and quotes can be reproduced from the linked source URLs.

**Every quote and link must come from mention data pulled in this run.** Never fabricate quotes, and never reuse quotes from prior reports as if they were from this period.

## 7. Publish to Notion

Create a new page with the Notion create-pages tool:

- Parent: `{"type": "page_id", "page_id": "39d69354c9018019b114f70db6c0913c"}`
- Title: `[Month Year] - AI sentiment (Full Month)`, using the month being reported on, not the run date (for example, "August 2026 - AI sentiment (Full Month)").
- Icon: an emoji, for example 🗓️.
- Content: Notion-flavored markdown with real newline characters. Don't use literal `\n` escape sequences; they've rendered incorrectly in this workspace's Notion connector. Use standard pipe-syntax markdown tables for all tables.

After creating the page, fetch the parent page to confirm the new page appears as a sub-page. Don't add a manual link or paragraph pointing to it; that has caused duplicate or malformed links before.

Also publish the report to companyOS: https://comos.corp.metabase.com/

## 8. Verify

Fetch the new page back and confirm:

- Tables and sections rendered correctly, with no stray escape characters and no missing sections.
- "What changed vs. the prior period" is at the top and "Methodology note" is at the bottom.

Finish by reporting completion with a link to the new page.
