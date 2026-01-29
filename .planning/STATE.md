# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2025-01-29)

**Core value:** Automatically capture engaged LinkedIn users who comment on influencer posts — these are warm leads showing intent by participating in relevant discussions.
**Current focus:** Phase 3 - LinkedIn Scraping (in progress)

## Current Position

Phase: 3 of 4 in progress (LinkedIn Scraping)
Plan: 1 of 2 complete
Status: In progress
Last activity: 2026-01-29 — Completed 03-01-PLAN.md (Posts Scraping)

Progress: [██████░░░░] 60%

## Performance Metrics

**Velocity:**
- Total plans completed: 3
- Average duration: 8 min
- Total execution time: 0.42 hours

**By Phase:**

| Phase | Plans | Total Time | Avg/Plan |
|-------|-------|------------|----------|
| 01 Research & Tool Selection | 1 | 5min | 5min |
| 02 Workflow Foundation | 1 | 15min | 15min |
| 03 LinkedIn Scraping | 1 | 5min | 5min |

**Recent Trend:**
- Last 5 plans: 01-01 (5min), 02-01 (15min), 03-01 (5min)
- Trend: Cloud-based n8n changes execute faster than initial setup

*Updated after each plan completion*

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- Local CSV over Google Sheets for MVP simplicity
- Send all comments (no filtering) to let Clay handle ICP/quality scoring
- Single-level scrape (comments only) to avoid extra API calls
- Daily schedule for fresh engagement and manageable volume
- **01-01:** Use harvestapi/linkedin-post-comments (scrapes comments ON posts) instead of apimaestro/linkedin-profile-comments (scrapes comments BY user)
- **01-01:** Use "short" profile mode (includes position field, no extra cost) vs "main" mode
- **01-01:** Apply 24h time filter at scraper level via postedLimit parameter
- **02-01:** Embed CSV data in Code node (n8n on Render cannot access local files)
- **02-01:** Use weeks interval with weekday selection instead of cron expression for Schedule Trigger
- **03-01:** Use run-sync-get-dataset-items for synchronous Apify execution
- **03-01:** 120s timeout for LinkedIn scraping (generous to avoid premature failures)
- **03-01:** Filter posts in Code node (Apify actor lacks built-in time filtering)

### Key Findings from Phase 1

- **Posts scraper:** `apimaestro/linkedin-profile-posts` (99.98% success, $0.005/post)
- **Comments scraper:** `harvestapi/linkedin-post-comments` (99.99% success, $0.002/comment)
- **Critical field:** `actor.linkedinUrl` contains commenter profile URL for Clay
- **Cost estimate:** ~$3.75/day for 25 influencers (~$112.50/month)
- **Workflow chain:** Profile URL → Posts → Post URLs → Comments → Profile URLs → Clay

### Key Artifacts from Phase 2

- **n8n Workflow ID:** tbnk76YNHm8nwMc1
- **Workflow Name:** Dream25 LinkedIn Lead Gen
- **Workflow URL:** https://n8n-1tdr.onrender.com (find in workflows list)
- **Status:** Deployed, inactive (ready to activate)

### Key Artifacts from Phase 3 (Plan 01)

- **Scrape Posts node:** HTTP Request calling apimaestro~linkedin-profile-posts
- **Filter Recent Posts node:** Code node with 24h filtering and empty handling
- **Output per post:** postUrl, postedAt, commentsCount, influencerUrl, influencerName

### Pending Todos

- Configure error email notifications in n8n (deferred - can add later)
- Activate workflow when ready for scheduled runs
- Set APIFY_TOKEN environment variable in n8n before testing

### Blockers/Concerns

None.

## Session Continuity

Last session: 2026-01-29 (phase 3 execution)
Stopped at: Plan 03-01 complete, ready for Plan 03-02 (Comments Scraping)
Resume file: None
