# Dream 25 LinkedIn Lead Generation Pipeline

## What This Is

An n8n automation that scrapes LinkedIn posts from 25 target influencers daily, captures all commenters' data, and pushes it to Clay for enrichment and ICP scoring. The goal is to identify engaged prospects who are actively participating in relevant industry conversations.

## Core Value

Automatically capture engaged LinkedIn users who comment on influencer posts — these are warm leads showing intent by participating in relevant discussions.

## Current State (v1 Shipped)

**Workflow ID:** tbnk76YNHm8nwMc1
**Workflow URL:** https://n8n-1tdr.onrender.com
**Status:** Deployed, inactive (toggle Active when ready for scheduled runs)

**Architecture:**
- 10-node n8n workflow
- Dual triggers: Schedule (7 AM Mon-Fri Eastern) + Manual
- Apify integration via HTTP Request nodes
- Clay webhook delivery with batched rate limiting

**Performance (tested):**
- 25 influencers processed
- 16 posts found (last 24h)
- 222 comments captured
- All data delivered to Clay dashboard

**Cost:** ~$3.75/day (~$112.50/month)

## Requirements

### Validated

- ✓ Daily scheduled trigger runs the automation — v1
- ✓ Read Dream 25 influencer list (embedded in workflow) — v1
- ✓ Scrape posts from each influencer (last 24 hours) — v1
- ✓ Scrape all comments on discovered posts — v1
- ✓ Capture commenter data: profile URL, name, headline, company — v1
- ✓ Push all commenter data to Clay webhook — v1
- ✓ Handle cases where influencer has no posts gracefully — v1

### Active

(None — v1 complete, defining v1.1 requirements next)

### Out of Scope

- Comment quality filtering — Clay handles this downstream
- ICP scoring and enrichment — Clay handles this
- Full profile scraping (second-level) — not needed for MVP, comment data sufficient
- ~~Google Sheets integration~~ — possible v1.1 enhancement
- ~~Deduplication across runs~~ — possible v1.1 enhancement

## Context

**Technical environment:**
- n8n workflow automation (deployed on Render)
- Apify for LinkedIn scraping (apimaestro/linkedin-profile-posts, harvestapi/linkedin-post-comments)
- Clay.com as destination (webhook integration)

**Data flow (implemented):**
1. Trigger → Load 25 embedded influencer profiles
2. Scrape Posts (Apify) → Filter to last 24h
3. Scrape Comments (Apify) → Transform to Clay format
4. Batch (5 per batch) → Send to Clay → Rate limit (1s) → Loop

**LinkedIn scraping notes:**
- Apify handles LinkedIn's anti-scraping measures (99%+ success rate)
- Comment data includes: actor.linkedinUrl, actor.name, actor.position
- Posts filtered to last 24 hours via Code node timestamp comparison

## Constraints

- **Tech stack**: n8n + Apify + Clay webhook — no other tools
- **Scraping scope**: Last 24 hours of posts only
- **Workflow location**: n8n hosted on Render (cannot access local files)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Embedded data over file reading | n8n on Render cannot access local paths | ✓ Good |
| harvestapi/linkedin-post-comments | Correct actor for comments ON posts (not BY users) | ✓ Good |
| Send all comments (no filtering) | Let Clay handle ICP/quality scoring | ✓ Good |
| Single-level scrape (comments only) | Comment data has profile URL + basic info, avoid extra API calls | ✓ Good |
| Daily schedule (Mon-Fri) | Fresh engagement, manageable volume from 25 influencers | ✓ Good |
| HTTP Header Auth for Apify | User's existing credential, cleaner than query param | ✓ Good |
| Batch size of 5 | Balance between efficiency and Clay API rate limits | ✓ Good |
| $input.all() pattern | Critical for Code nodes to process all items | ✓ Good |

---
*Last updated: 2026-01-29 after v1 milestone*
