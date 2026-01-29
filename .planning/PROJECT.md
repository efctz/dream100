# Dream 25 LinkedIn Lead Generation Pipeline

## What This Is

An n8n automation that scrapes LinkedIn posts from 25 target influencers daily, captures all commenters' data, and pushes it to Clay for enrichment and ICP scoring. The goal is to identify engaged prospects who are actively participating in relevant industry conversations.

## Core Value

Automatically capture engaged LinkedIn users who comment on influencer posts — these are warm leads showing intent by participating in relevant discussions.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Daily scheduled trigger runs the automation
- [ ] Read Dream 25 influencer list from local CSV file
- [ ] Scrape posts from each influencer (last 24 hours)
- [ ] Scrape all comments on discovered posts
- [ ] Capture commenter data: profile URL, name, headline, company (if available from comment data)
- [ ] Push all commenter data to Clay webhook
- [ ] Handle cases where influencer has no posts in last 24 hours (skip gracefully)

### Out of Scope

- Comment quality filtering — Clay handles this downstream
- ICP scoring and enrichment — Clay handles this
- Full profile scraping (second-level) — not needed for MVP, comment data sufficient
- Google Sheets integration — using local CSV for MVP simplicity
- Deduplication across runs — Clay can handle this

## Context

**Technical environment:**
- n8n workflow automation (building via n8n MCP server)
- Apify for LinkedIn scraping (via Apify MCP server)
- Clay.com as destination (webhook integration)
- User has existing Apify scraper experience

**Data flow:**
1. Dream 25 list (local CSV) → n8n reads profiles
2. n8n triggers Apify → scrapes posts from last 24 hours
3. n8n triggers Apify → scrapes comments on posts
4. n8n transforms data → pushes to Clay webhook

**LinkedIn scraping considerations:**
- Apify handles LinkedIn's anti-scraping measures
- Comment data typically includes: commenter profile URL, name, headline, company
- Posts from last 24 hours keeps data fresh and limits API costs

## Constraints

- **Tech stack**: n8n + Apify + Clay webhook — no other tools
- **MCP servers**: Must use n8n MCP and Apify MCP for building
- **Scraping scope**: Last 24 hours of posts only
- **MVP approach**: Local CSV over Google Sheets for simplicity

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Local CSV over Google Sheets | MVP simplicity, faster to build | — Pending |
| Send all comments (no filtering) | Let Clay handle ICP/quality scoring | — Pending |
| Single-level scrape (comments only) | Comment data has profile URL + basic info, avoid extra API calls | — Pending |
| Daily schedule | Fresh engagement, manageable volume from 25 influencers | — Pending |

---
*Last updated: 2025-01-29 after initialization*
