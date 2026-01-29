---
phase: 01-research-tool-selection
plan: 01
subsystem: research
tags: [apify, linkedin, scraping, apimaestro, harvestapi, lead-generation]

# Dependency graph
requires:
  - phase: 00-roadmap
    provides: Phase 1 objectives and success criteria
provides:
  - Validated Apify actors for LinkedIn posts scraping (apimaestro/linkedin-profile-posts)
  - Validated Apify actors for LinkedIn comments scraping (harvestapi/linkedin-post-comments)
  - Input/output schemas documented for both actors
  - Live test confirming critical data fields (commenter profile URLs)
  - Cost estimates for 25 influencer workflow ($3.75/day)
affects: [02-n8n-workflow, 03-clay-integration]

# Tech tracking
tech-stack:
  added: [apimaestro/linkedin-profile-posts, harvestapi/linkedin-post-comments]
  patterns: [REST API integration, Apify actor chaining, time-based filtering]

key-files:
  created:
    - .planning/phases/01-research-tool-selection/01-RESEARCH.md
  modified: []

key-decisions:
  - "Selected harvestapi/linkedin-post-comments over apimaestro/linkedin-profile-comments (latter scrapes comments BY user, not ON posts)"
  - "Confirmed 'short' profile mode sufficient - includes position field without extra cost"
  - "24h time filter validated for capturing fresh, recent engagers"

patterns-established:
  - "Profile URL → Posts Scraper → Post URLs → Comments Scraper → Profile URLs → Clay workflow chain"
  - "Time-based filtering at scraper level (postedLimit parameter) for recency control"

# Metrics
duration: 5min
completed: 2026-01-29
---

# Phase 01 Plan 01: LinkedIn Scraper Research Summary

**Validated Apify actors for LinkedIn posts and comments scraping with confirmed commenter profile URL field availability**

## Performance

- **Duration:** 5 minutes
- **Started:** 2026-01-29T16:41:00Z
- **Completed:** 2026-01-29T16:46:00Z
- **Tasks:** 3 (research-based, single atomic commit)
- **Files modified:** 1

## Accomplishments

- Validated apimaestro/linkedin-profile-posts actor for scraping influencer posts with 99.98% success rate
- Discovered and selected harvestapi/linkedin-post-comments (correct actor for comments ON posts vs BY users)
- Executed live test with Adam Grant profile (5.4M followers) confirming all critical data fields
- Documented complete input schemas, output fields, and pricing for both actors
- Calculated cost estimates: ~$3.75/day for 25 influencers (~$112.50/month)

## Task Commits

Research tasks executed as single atomic commit:

1. **Task 1-3: Complete Apify Actor Research & Validation** - `f1c70aa` (feat)
   - Evaluated LinkedIn posts scraper (apimaestro/linkedin-profile-posts)
   - Evaluated LinkedIn comments scraper (harvestapi/linkedin-post-comments)
   - Ran live validation test with real data
   - Documented schemas, outputs, pricing, and recommendations

## Files Created/Modified

- `.planning/phases/01-research-tool-selection/01-RESEARCH.md` - Complete research documentation including actor details, input/output schemas, live test results, and implementation notes

## Decisions Made

**1. Actor Selection for Comments Scraping**
- **Decision:** Use `harvestapi/linkedin-post-comments` instead of originally suggested `apimaestro/linkedin-profile-comments`
- **Rationale:** Original actor scrapes comments MADE BY a specific user profile, not comments ON posts. HarvestAPI actor correctly scrapes all comments on given post URLs, which is our use case.
- **Impact:** Ensures workflow captures all engagers on influencer posts, not just activity by a single person

**2. Profile Scraper Mode**
- **Decision:** Start with "short" mode (default, no extra cost)
- **Rationale:** Live test confirmed "short" mode includes `actor.position` field (job title/headline), which meets requirements. "main" mode adds $0.002 per comment for profile pictures, unnecessary for MVP.
- **Impact:** Reduces cost by 50% ($0.002 vs $0.004 per comment)

**3. Time Filtering Strategy**
- **Decision:** Use `postedLimit: "24h"` parameter in comments scraper
- **Rationale:** Validated in live test - successfully filters to fresh, recent engagers within last 24 hours
- **Impact:** Captures warm leads with recent engagement, reduces noise from stale comments

## Deviations from Plan

**Actor Discovery Deviation:**
- **Found during:** Task 2 (Evaluate LinkedIn Comments Scraper)
- **Issue:** Plan specified `apimaestro/linkedin-profile-comments`, which scrapes comments MADE BY a user, not comments ON posts
- **Resolution:** Searched Apify store, found `harvestapi/linkedin-post-comments` (4.9★, 99.99% success rate, open source)
- **Verification:** Live test confirmed correct functionality - scraped comments ON Adam Grant's post
- **Classification:** Necessary correction for correct workflow functionality (aligns with Deviation Rule 3 - blocking issue)

This was an essential discovery that prevented building workflow with wrong actor.

## Issues Encountered

None - Both actors performed as expected with 99%+ success rates. Live test completed in 37 seconds total.

## User Setup Required

None - Apify API key already configured in `.mcp.json`. No additional external service configuration needed for research phase.

## Next Phase Readiness

**Ready for Phase 2 (n8n Workflow Implementation):**
- ✅ Posts scraper actor identified: `apimaestro/linkedin-profile-posts`
- ✅ Comments scraper actor identified: `harvestapi/linkedin-post-comments`
- ✅ Input schemas documented for n8n node configuration
- ✅ Output field mapping documented (especially critical `actor.linkedinUrl` field)
- ✅ Cost estimates calculated for budget planning
- ✅ Time filtering validated (24h window confirmed working)

**No blockers.** Phase 2 can proceed with building n8n workflow using documented actor specifications.

**Implementation Notes for Phase 2:**
1. Chain actors: Profile URL → Posts → Post URLs → Comments → Profile URLs
2. Use `postedLimit: "24h"` for fresh engagers
3. Use `profileScraperMode: "short"` to minimize cost
4. Extract `actor.linkedinUrl` field from comments output for Clay
5. Budget for ~$3.75/day operational cost (25 influencers)

---
*Phase: 01-research-tool-selection*
*Completed: 2026-01-29*
