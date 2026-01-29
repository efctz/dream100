---
phase: 02-workflow-foundation
plan: 01
subsystem: n8n-workflow
tags: [n8n, workflow, automation, schedule-trigger, linkedin]

# Dependency graph
requires:
  - phase: 01-research-tool-selection
    provides: Validated Apify actors for LinkedIn scraping
provides:
  - Deployed n8n workflow "Dream25 LinkedIn Lead Gen" (ID: tbnk76YNHm8nwMc1)
  - Schedule trigger for 7 AM Eastern, Monday-Friday
  - Manual trigger for on-demand testing
  - 25 influencer profiles with LinkedIn URLs and metadata
affects: [03-linkedin-scraping, 04-clay-integration]

# Tech tracking
tech-stack:
  added: [n8n-nodes-base.scheduleTrigger, n8n-nodes-base.manualTrigger, n8n-nodes-base.code]
  patterns: [embedded-data-pattern, dual-trigger-workflow]

key-files:
  created:
    - n8n workflow tbnk76YNHm8nwMc1 (Dream25 LinkedIn Lead Gen)
  modified: []

key-decisions:
  - "Embedded CSV data in Code node instead of file reading (n8n hosted on Render cannot access local paths)"
  - "Used 'weeks' interval type with weekday selection instead of cron expression for Schedule Trigger"
  - "Simplified to 3-node workflow: Schedule Trigger + Manual Trigger → Code node"

patterns-established:
  - "Dual-trigger pattern: Schedule + Manual triggers both connect to same processing chain"
  - "Embedded data pattern: Store static data in Code node when external file access unavailable"

# Metrics
duration: 15min
completed: 2026-01-29
---

# Phase 02 Plan 01: n8n Workflow Foundation Summary

**Created n8n workflow with schedule/manual triggers and Dream 25 influencer data for downstream LinkedIn scraping**

## Performance

- **Duration:** 15 minutes
- **Started:** 2026-01-29T17:15:00Z
- **Completed:** 2026-01-29T17:30:00Z
- **Tasks:** 3 (2 auto + 1 human-verify checkpoint)
- **Workflow ID:** tbnk76YNHm8nwMc1

## Accomplishments

- Created n8n workflow "Dream25 LinkedIn Lead Gen" with dual triggers
- Configured Schedule Trigger for 7:00 AM Eastern, Monday-Friday
- Added Manual Trigger for on-demand testing and debugging
- Embedded all 25 influencer profiles with complete metadata
- Each record includes: profileUrl, name, business, writeup, liFollowers
- User verified workflow executes correctly with 25 items output

## Task Commits

1. **Tasks 1-2: Create n8n workflow with triggers and data** - `5c8cf72` (feat)
   - Created workflow via n8n MCP
   - Added Schedule Trigger (weekdays 7 AM Eastern)
   - Added Manual Trigger
   - Embedded Dream 25 influencer data in Code node
   - Fixed Schedule Trigger configuration (changed from invalid cronExpression to weeks interval)

2. **Task 3: Human verification checkpoint** - User approved
   - Verified workflow loads without errors
   - Confirmed 25 items output on execution
   - Validated data structure (profileUrl, name, business, etc.)

## Workflow Structure

```
┌─────────────────────┐     ┌──────────────────────────────┐
│  Schedule Trigger   │────▶│                              │
│  (7 AM Mon-Fri)     │     │  Load Dream 25 Influencers   │
└─────────────────────┘     │  (Code node - 25 items)      │
                            │                              │
┌─────────────────────┐     │  Output per item:            │
│  Manual Trigger     │────▶│  - profileUrl                │
│  (on-demand)        │     │  - name                      │
└─────────────────────┘     │  - business                  │
                            │  - writeup                   │
                            │  - liFollowers               │
                            └──────────────────────────────┘
```

## Deviations from Plan

**CSV Reading Approach Changed:**
- **Planned:** Read CSV file from local path using Read Binary File + Spreadsheet nodes
- **Actual:** Embedded CSV data directly in Code node
- **Reason:** n8n is hosted on Render.com and cannot access local file paths on user's Windows machine
- **Impact:** Simplified workflow from 4+ nodes to 3 nodes; data updates require workflow edit instead of CSV file edit
- **Classification:** Necessary adaptation for deployment environment (Deviation Rule 3 - blocking issue)

**Schedule Trigger Configuration Fixed:**
- **Initial attempt:** Used `field: "cronExpression"` which caused "Could not find property option" error
- **Resolution:** Changed to `field: "weeks"` with `triggerAtDay: [1,2,3,4,5]` for Mon-Fri
- **Impact:** None - same scheduling behavior achieved

## Issues Encountered

1. **"Could not find property option" error** - Schedule Trigger node had invalid configuration. Fixed by using weeks interval type instead of cron expression.
2. **Nodes not visible in UI** - User initially only saw Code node. Repositioned all nodes and instructed to refresh/fit-to-screen.

## Pending Items

1. **Error email notifications** - Not yet configured. Requires creating separate Error Workflow or adding Error Trigger node. Can be added in future iteration.
2. **Workflow activation** - Currently inactive. User should toggle "Active" when ready for scheduled runs.

## Next Phase Readiness

**Ready for Phase 3 (LinkedIn Scraping):**
- ✅ Workflow foundation deployed and tested
- ✅ 25 influencer profile URLs available as workflow output
- ✅ All metadata columns preserved for Clay context
- ✅ Manual trigger available for testing scraping logic
- ✅ Schedule trigger ready for production activation

**Implementation Notes for Phase 3:**
1. Connect scraping nodes after "Load Dream 25 Influencers" node
2. Each item already has `profileUrl` field for Apify posts scraper input
3. Workflow outputs 25 items sequentially for iteration
4. Use `apimaestro/linkedin-profile-posts` for posts, `harvestapi/linkedin-post-comments` for comments

---
*Phase: 02-workflow-foundation*
*Completed: 2026-01-29*
