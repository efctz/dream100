---
phase: 04-clay-integration
plan: 01
subsystem: n8n-workflow
tags: [n8n, clay, webhook, batching, lead-enrichment]

# Dependency graph
requires:
  - phase: 03-linkedin-scraping
    plan: 02
    provides: Clay-ready comment data with commenter profile URLs and source context
provides:
  - Split In Batches node for rate-limited webhook delivery
  - HTTP Request node sending data to Clay webhook
  - Wait node for rate limiting between batches
  - Complete end-to-end LinkedIn lead gen pipeline
affects: []

# Tech tracking
tech-stack:
  added: [clay-webhook-integration]
  patterns: [n8n-batch-loop, webhook-delivery, rate-limiting]

key-files:
  created:
    - n8n workflow tbnk76YNHm8nwMc1 (added Batch for Clay, Send to Clay, Rate Limit nodes)
  modified: []

key-decisions:
  - "Batch size of 5 records per Clay webhook request"
  - "1 second wait between batches for rate limiting"
  - "Continue on error to prevent single failures from stopping workflow"

patterns-established:
  - "n8n batch loop pattern: splitInBatches -> HTTP Request -> Wait -> loop back"
  - "Webhook delivery: POST with JSON body containing all item fields"

# Metrics
duration: 15min
completed: 2026-01-29
---

# Phase 04 Plan 01: Clay Webhook Integration Summary

**Added batched Clay webhook delivery to n8n workflow completing the LinkedIn-to-Clay lead gen pipeline**

## Performance

- **Duration:** 15 minutes
- **Started:** 2026-01-29
- **Completed:** 2026-01-29
- **Tasks:** 3 (2 auto + 1 checkpoint)
- **Nodes added:** 3 (Batch for Clay, Send to Clay, Rate Limit)

## Accomplishments

- Added Split In Batches node for controlled webhook delivery (5 records per batch)
- Added HTTP Request node sending data to Clay webhook URL
- Added Wait node with 1-second delay for rate limiting
- Completed loop pattern connecting Wait back to Split In Batches
- User verified data arrived correctly in Clay dashboard

## Workflow Structure

```
Schedule Trigger ─────┐
                      ├──> Load Dream 25 ──> Scrape Posts ──> Filter Recent ──> Scrape Comments ──> Transform Data ──> Batch for Clay ──> Send to Clay ──> Rate Limit ──┐
Manual Trigger ───────┘    Influencers      (1 post each)    Posts (24h)       (100 max/post)      (Clay format)      (5 per batch)      (webhook POST)    (1 second)    │
                           (25 items)        (Apify)          (Code)            (Apify)             (Code)             (splitInBatches)   (HTTP Request)    (Wait)        │
                                                                                                                                                                          │
                                                                                                     └────────────────────────────────────────────────────────────────────┘
```

## Node Details

### Batch for Clay (Split In Batches)
- **Type:** splitInBatches
- **Batch Size:** 5 records
- **Purpose:** Control delivery rate to Clay webhook

### Send to Clay (HTTP Request)
- **Method:** POST
- **URL:** `https://api.clay.com/v3/sources/webhook/pull-in-data-from-a-webhook-3e2b415a-79d6-4f4a-9b3e-9066872dd0e6`
- **Content-Type:** application/json
- **Body:** All fields from Transform Comment Data node
- **Error Handling:** Continue on error (workflow doesn't stop on individual failures)

### Rate Limit (Wait)
- **Wait Time:** 1 second
- **Purpose:** Prevent overwhelming Clay API
- **Connection:** Loops back to Batch for Clay for next batch

## Test Results

- Workflow executed end-to-end successfully
- Comments scraped from LinkedIn influencer posts
- Data delivered to Clay in batches of 5
- User confirmed records visible in Clay dashboard with all expected fields:
  - commenterProfileUrl (primary identifier for enrichment)
  - commenterName, commenterHeadline, commenterCompany
  - sourceInfluencer, sourcePostUrl (attribution context)
  - commentText (for reference)

## Files Created/Modified

- `n8n workflow tbnk76YNHm8nwMc1` - Added 3 nodes (Batch for Clay, Send to Clay, Rate Limit)

## Decisions Made

1. **Batch size of 5** - Balance between efficiency and not overwhelming Clay API
2. **1 second delay** - Conservative rate limiting between batches
3. **Continue on error** - Single record failures don't stop entire workflow

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None - nodes added and connected successfully, data delivered to Clay on first execution.

## User Verification

User confirmed data arrived correctly in Clay:
- Records visible in Clay dashboard
- All expected fields present (commenterProfileUrl, name, headline, company, source context)
- Ready for Clay enrichment workflows

## Next Phase Readiness

**Pipeline Complete:**
- Full LinkedIn lead gen pipeline operational
- Daily scheduled scraping configured
- Data flows automatically to Clay for enrichment
- Workflow can be activated for production use

**Optional Future Enhancements:**
- Error notification emails (deferred)
- Adjust batch size based on Clay rate limits
- Add deduplication logic if needed

---
*Phase: 04-clay-integration*
*Completed: 2026-01-29*
