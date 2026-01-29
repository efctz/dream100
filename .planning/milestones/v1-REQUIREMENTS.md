# Requirements Archive: v1 Dream 25 LinkedIn Lead Gen

**Archived:** 2026-01-29
**Status:** ✅ SHIPPED

This is the archived requirements specification for v1.
For current requirements, see `.planning/REQUIREMENTS.md` (created for next milestone).

---

# Requirements: Dream 25 LinkedIn Lead Generation Pipeline

**Defined:** 2025-01-29
**Core Value:** Automatically capture engaged LinkedIn users who comment on influencer posts — warm leads showing intent by participating in relevant discussions.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Data Source

- [x] **DS-01**: Read Dream 25 influencer list from local CSV file — delivered via embedded Code node
- [x] **DS-02**: CSV contains LinkedIn profile URLs (one per row) — 25 profiles embedded with full metadata

### Scraping

- [x] **SCRP-01**: Scrape posts from each influencer (last 24 hours only) — via apimaestro/linkedin-profile-posts
- [x] **SCRP-02**: Scrape all comments on discovered posts — via harvestapi/linkedin-post-comments
- [x] **SCRP-03**: Capture commenter profile URL from comment data — actor.linkedinUrl field
- [x] **SCRP-04**: Capture commenter name, headline, company (if available from comment data) — all fields captured
- [x] **SCRP-05**: Handle influencers with no recent posts gracefully (skip, no errors) — continueRegularOutput
- [x] **SCRP-06**: Limit to ~100 comments per post, prioritizing low-engagement comments (few/no replies) — maxItems: 100, scrapeReplies: false
- [x] **SCRP-07**: Research and select best Apify scrapers for LinkedIn posts and comments — validated with live tests

### Automation

- [x] **AUTO-01**: Workflow triggers on daily schedule — 7 AM Mon-Fri Eastern
- [x] **AUTO-02**: Build workflow using n8n (via n8n MCP server) — workflow ID tbnk76YNHm8nwMc1
- [x] **AUTO-03**: Use Apify for LinkedIn scraping (via Apify MCP server) — HTTP Request nodes to Apify API

### Output

- [x] **OUT-01**: Push all commenter data to Clay webhook — batched delivery (5 per batch)
- [x] **OUT-02**: Include source context (which influencer, which post) with each commenter record — sourceInfluencer, sourcePostUrl fields

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Enhancements

- **ENH-01**: Google Sheets integration for Dream 25 list (instead of local CSV)
- **ENH-02**: Deduplication across runs (skip already-captured commenters)
- **ENH-03**: Second-level profile scrape for high-priority commenters
- **ENH-04**: Slack/email notifications on workflow completion

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Comment quality filtering | Clay handles ICP scoring and filtering downstream |
| Full profile scraping | Comment data provides sufficient info; avoid extra API costs |
| Engagement/reply automation | Out of scope — this is data capture only |
| LinkedIn authentication/cookies | Apify handles this |
| Multi-account rotation | Apify handles this |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| DS-01 | Phase 2 | Complete |
| DS-02 | Phase 2 | Complete |
| SCRP-01 | Phase 3 | Complete |
| SCRP-02 | Phase 3 | Complete |
| SCRP-03 | Phase 3 | Complete |
| SCRP-04 | Phase 3 | Complete |
| SCRP-05 | Phase 3 | Complete |
| SCRP-06 | Phase 3 | Complete |
| SCRP-07 | Phase 1 | Complete |
| AUTO-01 | Phase 2 | Complete |
| AUTO-02 | Phase 2 | Complete |
| AUTO-03 | Phase 2 | Complete |
| OUT-01 | Phase 4 | Complete |
| OUT-02 | Phase 4 | Complete |

**Coverage:**
- v1 requirements: 14 total
- Mapped to phases: 14
- Unmapped: 0

---

## Milestone Summary

**Shipped:** 14 of 14 v1 requirements
**Adjusted:**
- DS-01 adapted — embedded CSV data in Code node instead of reading file (n8n on Render cannot access local paths)
**Dropped:** None

---
*Archived: 2026-01-29 as part of v1 milestone completion*
