# Milestone v1: Dream 25 LinkedIn Lead Gen

**Status:** ✅ SHIPPED 2026-01-29
**Phases:** 1-4
**Total Plans:** 5

## Overview

This n8n automation scrapes LinkedIn posts and comments from 25 target influencers daily, capturing engaged prospects and pushing their data to Clay for enrichment. The roadmap moved from research and tool selection through workflow setup, scraping implementation, and finally Clay integration to deliver a fully automated lead generation pipeline.

## Phases

### Phase 1: Research & Tool Selection

**Goal**: Identify and validate the best Apify scrapers for LinkedIn posts and comments
**Depends on**: Nothing (first phase)
**Requirements**: SCRP-07
**Plans**: 1 plan

Plans:
- [x] 01-01-PLAN.md - Evaluate and validate Apify scrapers for LinkedIn posts and comments

**Success Criteria (achieved):**
1. ✅ Specific Apify actor identified for scraping LinkedIn posts from profiles (apimaestro/linkedin-profile-posts)
2. ✅ Specific Apify actor identified for scraping comments from posts (harvestapi/linkedin-post-comments)
3. ✅ Both actors validated to return required data fields (profile URL, name, headline, company)

### Phase 2: Workflow Foundation

**Goal**: Build functional n8n workflow that reads Dream 25 list and runs on schedule
**Depends on**: Phase 1
**Requirements**: AUTO-01, AUTO-02, AUTO-03, DS-01, DS-02
**Plans**: 1 plan

Plans:
- [x] 02-01-PLAN.md - Create n8n workflow with schedule trigger, CSV reading, and error handling

**Success Criteria (achieved):**
1. ✅ n8n workflow exists and can be triggered manually
2. ✅ Workflow reads Dream 25 data and extracts LinkedIn profile URLs (embedded in Code node)
3. ✅ Workflow triggers on daily schedule automatically (7 AM Mon-Fri Eastern)
4. ✅ Apify integration works within n8n workflow

### Phase 3: LinkedIn Scraping

**Goal**: Scrape posts and comments from influencers, handling edge cases gracefully
**Depends on**: Phase 2
**Requirements**: SCRP-01, SCRP-02, SCRP-03, SCRP-04, SCRP-05, SCRP-06
**Plans**: 2 plans

Plans:
- [x] 03-01-PLAN.md - Add posts scraping with 24h filtering and empty-post handling
- [x] 03-02-PLAN.md - Add comments scraping and transform data for Clay

**Success Criteria (achieved):**
1. ✅ Workflow scrapes last 24 hours of posts from each influencer profile
2. ✅ Workflow scrapes all comments on discovered posts (up to 100 per post)
3. ✅ Commenter data captured includes profile URL, name, headline, and company
4. ✅ Influencers with no recent posts are skipped without errors
5. ✅ Low-engagement comments prioritized (scrapeReplies: false)

### Phase 4: Clay Integration

**Goal**: Push all commenter data to Clay webhook with source context
**Depends on**: Phase 3
**Requirements**: OUT-01, OUT-02
**Plans**: 1 plan

Plans:
- [x] 04-01-PLAN.md - Add batching and Clay webhook integration

**Success Criteria (achieved):**
1. ✅ Workflow sends commenter data to Clay webhook successfully
2. ✅ Each record includes source context (which influencer, which post)
3. ✅ Complete end-to-end run captures commenters and delivers to Clay

---

## Milestone Summary

**Decimal Phases:** None (straightforward linear execution)

**Key Decisions:**
- Use harvestapi/linkedin-post-comments (scrapes comments ON posts, not BY users)
- Embed CSV data in Code node (n8n on Render cannot access local files)
- Use HTTP Header Auth credential for Apify API
- Batch size of 5 records per Clay webhook request
- $input.all() pattern critical for Code nodes processing multiple items

**Issues Resolved:**
- Discovered correct comments scraper (original suggestion scraped wrong direction)
- Fixed Schedule Trigger configuration (weeks interval instead of cron)
- Fixed Code node batch processing ($input.all() instead of $input.first())

**Issues Deferred:**
- Error email notifications (optional enhancement for future)

**Technical Debt Incurred:**
- Workflow currently inactive (user activates when ready)
- Influencer data embedded in workflow (updates require workflow edit)

---

*For current project status, see .planning/PROJECT.md*
*Archived: 2026-01-29 as part of v1 milestone completion*
