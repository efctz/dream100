# Roadmap: Dream 25 LinkedIn Lead Generation Pipeline

## Overview

This n8n automation will scrape LinkedIn posts and comments from 25 target influencers daily, capturing engaged prospects and pushing their data to Clay for enrichment. The roadmap moves from research and tool selection through workflow setup, scraping implementation, and finally Clay integration to deliver a fully automated lead generation pipeline.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Research & Tool Selection** - Research and validate Apify scrapers for LinkedIn
- [x] **Phase 2: Workflow Foundation** - Build n8n workflow with CSV input and scheduling
- [x] **Phase 3: LinkedIn Scraping** - Implement post and comment scraping logic
- [x] **Phase 4: Clay Integration** - Push commenter data to Clay webhook

## Phase Details

### Phase 1: Research & Tool Selection
**Goal**: Identify and validate the best Apify scrapers for LinkedIn posts and comments
**Depends on**: Nothing (first phase)
**Requirements**: SCRP-07
**Success Criteria** (what must be TRUE):
  1. Specific Apify actor identified for scraping LinkedIn posts from profiles
  2. Specific Apify actor identified for scraping comments from posts
  3. Both actors validated to return required data fields (profile URL, name, headline, company)
**Plans**: 1 plan

Plans:
- [x] 01-01-PLAN.md - Evaluate and validate Apify scrapers for LinkedIn posts and comments

### Phase 2: Workflow Foundation
**Goal**: Build functional n8n workflow that reads Dream 25 list and runs on schedule
**Depends on**: Phase 1
**Requirements**: AUTO-01, AUTO-02, AUTO-03, DS-01, DS-02
**Success Criteria** (what must be TRUE):
  1. n8n workflow exists and can be triggered manually
  2. Workflow reads Dream 25 CSV file and extracts LinkedIn profile URLs
  3. Workflow triggers on daily schedule automatically
  4. Apify MCP integration works within n8n workflow
**Plans**: 1 plan

Plans:
- [x] 02-01-PLAN.md - Create n8n workflow with schedule trigger, CSV reading, and error handling

### Phase 3: LinkedIn Scraping
**Goal**: Scrape posts and comments from influencers, handling edge cases gracefully
**Depends on**: Phase 2
**Requirements**: SCRP-01, SCRP-02, SCRP-03, SCRP-04, SCRP-05, SCRP-06
**Success Criteria** (what must be TRUE):
  1. Workflow scrapes last 24 hours of posts from each influencer profile
  2. Workflow scrapes all comments on discovered posts (up to 100 per post)
  3. Commenter data captured includes profile URL, name, headline, and company
  4. Influencers with no recent posts are skipped without errors
  5. Low-engagement comments prioritized when limiting to 100 per post
**Plans**: 2 plans

Plans:
- [x] 03-01-PLAN.md - Add posts scraping with 24h filtering and empty-post handling
- [x] 03-02-PLAN.md - Add comments scraping and transform data for Clay

### Phase 4: Clay Integration
**Goal**: Push all commenter data to Clay webhook with source context
**Depends on**: Phase 3
**Requirements**: OUT-01, OUT-02
**Success Criteria** (what must be TRUE):
  1. Workflow sends commenter data to Clay webhook successfully
  2. Each record includes source context (which influencer, which post)
  3. Complete end-to-end run captures commenters and delivers to Clay
**Plans**: 1 plan

Plans:
- [x] 04-01-PLAN.md - Add batching and Clay webhook integration

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Research & Tool Selection | 1/1 | Complete | 2026-01-29 |
| 2. Workflow Foundation | 1/1 | Complete | 2026-01-29 |
| 3. LinkedIn Scraping | 2/2 | Complete | 2026-01-29 |
| 4. Clay Integration | 1/1 | Complete | 2026-01-29 |
