---
phase: 03-linkedin-scraping
plan: 01
subsystem: n8n-workflow
tags: [n8n, apify, linkedin, scraping, http-request, code-node]

# Dependency graph
requires:
  - phase: 02-workflow-foundation
    provides: n8n workflow with Dream25 influencer data (workflow ID tbnk76YNHm8nwMc1)
provides:
  - HTTP Request node calling Apify posts scraper (apimaestro/linkedin-profile-posts)
  - Code node filtering posts to last 24 hours
  - Post URLs with influencer context for downstream comments scraping
affects: [03-02-comments-scraping, 04-clay-integration]

# Tech tracking
tech-stack:
  added: [n8n-nodes-base.httpRequest, apify-apimaestro-linkedin-profile-posts]
  patterns: [apify-sync-api-pattern, graceful-empty-handling, influencer-context-preservation]

key-files:
  created:
    - n8n workflow tbnk76YNHm8nwMc1 (added Scrape Posts and Filter Recent Posts nodes)
  modified: []

key-decisions:
  - "Use run-sync-get-dataset-items endpoint for synchronous Apify execution (simpler than polling)"
  - "120 second timeout for HTTP Request (LinkedIn scraping can take time)"
  - "continueRegularOutput error handling to gracefully handle influencers with no posts"
  - "Filter posts in Code node (Apify actor lacks built-in time filtering)"
  - "Preserve influencer context (name, profileUrl) through pipeline for Clay integration"

patterns-established:
  - "Apify sync pattern: POST to run-sync-get-dataset-items for blocking execution"
  - "Graceful empty pattern: Return [] for missing/empty data instead of errors"
  - "Context preservation: Map influencer fields through scraping chain"

# Metrics
duration: 5min
completed: 2026-01-29
---

# Phase 03 Plan 01: Posts Scraping Summary

**Added Apify LinkedIn posts scraper to n8n workflow with 24-hour time filtering and graceful empty handling**

## Performance

- **Duration:** 5 minutes
- **Started:** 2026-01-29T17:38:27Z
- **Completed:** 2026-01-29T17:42:49Z
- **Tasks:** 2
- **Nodes modified:** 2 (added Scrape Posts, Filter Recent Posts)

## Accomplishments

- Added HTTP Request node calling Apify apimaestro/linkedin-profile-posts actor
- Added Code node filtering posts to last 24 hours using posted_at timestamp
- Configured graceful error handling (continueRegularOutput) for influencers with no posts
- Preserved influencer context (name, profileUrl) for downstream Clay integration
- Extracted post URLs ready for comments scraping in next plan

## Workflow Structure

```
Schedule Trigger ─────┐
                      ├──▶ Load Dream 25 ──▶ Scrape Posts ──▶ Filter Recent Posts
Manual Trigger ───────┘    Influencers      (HTTP Request)    (Code Node)
                           (25 items)        (Apify API)      (24h filter)
```

## Node Details

### Scrape Posts (HTTP Request)
- **URL:** `https://api.apify.com/v2/acts/apimaestro~linkedin-profile-posts/run-sync-get-dataset-items?token={{ $env.APIFY_TOKEN }}`
- **Method:** POST
- **Body:** `{ "username": "{{ $json.profileUrl }}", "limit": 100 }`
- **Timeout:** 120 seconds
- **Error handling:** continueRegularOutput (graceful failure)

### Filter Recent Posts (Code)
- **Input:** Array of posts from Apify
- **Filter:** `posted_at` > 24 hours ago
- **Output per post:** postUrl, postedAt, commentsCount, influencerUrl, influencerName
- **Empty handling:** Returns [] for missing/error/empty responses

## Files Created/Modified

- `n8n workflow tbnk76YNHm8nwMc1` - Added 2 nodes (Scrape Posts, Filter Recent Posts)

## Decisions Made

1. **Synchronous API pattern** - Used `run-sync-get-dataset-items` endpoint for blocking execution, simpler than polling for completion
2. **120s timeout** - LinkedIn scraping can take significant time, generous timeout prevents premature failures
3. **continueRegularOutput** - HTTP Request continues on error to handle influencers with no accessible posts
4. **Code-based filtering** - Apify actor lacks built-in time filtering, implemented 24h filter in n8n Code node

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None - both nodes added successfully via n8n API.

## User Setup Required

**APIFY_TOKEN environment variable must be set in n8n.**

Before running the workflow:
1. Go to n8n Settings > Variables
2. Add variable `APIFY_TOKEN` with your Apify API token
3. Token available at: https://console.apify.com/account/integrations

The workflow will fail with 401 errors if APIFY_TOKEN is not configured.

## Next Phase Readiness

**Ready for Plan 02 (Comments Scraping):**
- Posts scraping chain complete
- Post URLs available in Filter Recent Posts output
- Influencer context preserved for final Clay output
- Graceful empty handling ensures no workflow failures

**Implementation Notes for Plan 02:**
1. Connect comments scraper after Filter Recent Posts node
2. Use postUrl from output as input to harvestapi/linkedin-post-comments
3. Output should include actor.linkedinUrl for commenter profiles
4. Final output feeds into Clay HTTP Request in Phase 04

---
*Phase: 03-linkedin-scraping*
*Completed: 2026-01-29*
