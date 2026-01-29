---
phase: 03-linkedin-scraping
plan: 02
subsystem: n8n-workflow
tags: [n8n, apify, linkedin, comments, scraping, clay-integration]

# Dependency graph
requires:
  - phase: 03-linkedin-scraping
    plan: 01
    provides: Posts scraping with filtered post URLs and influencer context
provides:
  - HTTP Request node calling Apify comments scraper (harvestapi/linkedin-post-comments)
  - Code node transforming comment data to Clay-ready format
  - Complete end-to-end LinkedIn scraping workflow
affects: [04-clay-integration]

# Tech tracking
tech-stack:
  added: [apify-harvestapi-linkedin-post-comments]
  patterns: [batch-item-processing, context-pairing, clay-output-format]

key-files:
  created:
    - n8n workflow tbnk76YNHm8nwMc1 (added Scrape Comments and Transform Comment Data nodes)
  modified: []

key-decisions:
  - "Use HTTP Header Auth credential instead of query parameter token for Apify API"
  - "Limit to 1 post per influencer (limit: 1) to control costs"
  - "Use $input.all() pattern for Code nodes to process all items (not just first)"
  - "100 comments max per post with 24h filter and no replies (scrapeReplies: false)"
  - "Extract company from position field using ' at ' delimiter"

patterns-established:
  - "Batch processing pattern: Use $input.all() in Code nodes to process multiple items"
  - "Context pairing: Match items across nodes using pairedItem or URL matching"
  - "Clay output format: commenterProfileUrl, commenterName, commenterHeadline, commenterCompany, sourceInfluencer"

# Metrics
duration: 25min
completed: 2026-01-29
---

# Phase 03 Plan 02: Comments Scraping Summary

**Added Apify LinkedIn comments scraper to n8n workflow with Clay-ready data transformation**

## Performance

- **Duration:** 25 minutes (including debugging and user verification)
- **Started:** 2026-01-29T18:00:00Z
- **Completed:** 2026-01-29T18:35:00Z
- **Tasks:** 3 (2 auto + 1 checkpoint)
- **Nodes modified:** 2 (added Scrape Comments, Transform Comment Data)

## Accomplishments

- Added HTTP Request node calling Apify harvestapi/linkedin-post-comments actor
- Added Code node transforming comments to Clay-ready format
- Configured HTTP Header Auth for Apify API (user's existing credential)
- Fixed batch processing to handle all items using $input.all() pattern
- User verified end-to-end workflow execution with 222 comments captured

## Workflow Structure

```
Schedule Trigger ─────┐
                      ├──▶ Load Dream 25 ──▶ Scrape Posts ──▶ Filter Recent ──▶ Scrape Comments ──▶ Transform Data
Manual Trigger ───────┘    Influencers      (1 post each)    Posts (24h)       (100 max/post)      (Clay format)
                           (25 items)        (Apify)          (Code)            (Apify)             (Code)
```

## Node Details

### Scrape Comments (HTTP Request)
- **URL:** `https://api.apify.com/v2/acts/harvestapi~linkedin-post-comments/run-sync-get-dataset-items`
- **Auth:** HTTP Header Auth (Apify header auth credential)
- **Method:** POST
- **Body:** `{ posts: [postUrl], maxItems: 100, postedLimit: "24h", profileScraperMode: "short", scrapeReplies: false }`
- **Timeout:** 120 seconds
- **Error handling:** continueRegularOutput

### Transform Comment Data (Code)
- **Input:** All comment items from Scrape Comments
- **Processing:** Uses $input.all() to batch process all items
- **Output fields:**
  - commenterProfileUrl (from actor.linkedinUrl)
  - commenterName (from actor.name)
  - commenterHeadline (from actor.position)
  - commenterCompany (extracted from position)
  - commentText, commentDate
  - sourceInfluencer, sourceInfluencerUrl, sourcePostUrl, sourcePostDate
  - scrapedAt (timestamp)

## Test Results

- **Execution ID:** 24808
- **Filter Recent Posts:** 16 posts from last 24h
- **Scrape Comments:** 222 comments captured
- **Transform Comment Data:** 222 Clay-ready records

## Files Created/Modified

- `n8n workflow tbnk76YNHm8nwMc1` - Added 2 nodes (Scrape Comments, Transform Comment Data)

## Decisions Made

1. **HTTP Header Auth** - Used user's existing Apify credential instead of env var token
2. **Limit 1 post per influencer** - Changed from 100 to 1 to control API costs
3. **$input.all() pattern** - Critical fix for n8n Code nodes to process all items, not just first
4. **24h comment filter** - Only fresh engagement, up to 100 comments per post
5. **No replies** - scrapeReplies: false to focus on direct engagement with influencer

## Deviations from Plan

1. **Auth method changed** - Switched from `$env.APIFY_TOKEN` query param to HTTP Header Auth credential per user request
2. **Post limit reduced** - Changed limit from 100 to 1 per influencer to control costs
3. **Code node pattern** - Had to fix both Filter Recent Posts and Transform Comment Data to use $input.all() instead of $input.first()

## Issues Encountered

1. **$input.first() bug** - Initial code only processed first item. Fixed by using $input.all() pattern in both Code nodes
2. **Timestamp comparison** - Initial code tried to parse object as date string. Fixed to use post.posted_at.timestamp directly

## User Verification

User confirmed end-to-end workflow execution:
- 25 influencers processed
- 16 recent posts found (last 24h)
- 222 comments scraped and transformed
- Clay-ready output format verified

## Next Phase Readiness

**Ready for Phase 4 (Clay Integration):**
- Complete LinkedIn scraping pipeline working
- Output format ready for Clay webhook:
  - commenterProfileUrl (primary identifier)
  - commenterName, commenterHeadline, commenterCompany
  - Source context for attribution
- Workflow can be activated for scheduled daily runs

---
*Phase: 03-linkedin-scraping*
*Completed: 2026-01-29*
