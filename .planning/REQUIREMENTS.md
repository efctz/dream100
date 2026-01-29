# Requirements: Dream 25 LinkedIn Lead Generation Pipeline

**Defined:** 2025-01-29
**Core Value:** Automatically capture engaged LinkedIn users who comment on influencer posts — warm leads showing intent by participating in relevant discussions.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Data Source

- [ ] **DS-01**: Read Dream 25 influencer list from local CSV file
- [ ] **DS-02**: CSV contains LinkedIn profile URLs (one per row)

### Scraping

- [ ] **SCRP-01**: Scrape posts from each influencer (last 24 hours only)
- [ ] **SCRP-02**: Scrape all comments on discovered posts
- [ ] **SCRP-03**: Capture commenter profile URL from comment data
- [ ] **SCRP-04**: Capture commenter name, headline, company (if available from comment data)
- [ ] **SCRP-05**: Handle influencers with no recent posts gracefully (skip, no errors)
- [ ] **SCRP-06**: Limit to ~100 comments per post, prioritizing low-engagement comments (few/no replies)
- [ ] **SCRP-07**: Research and select best Apify scrapers for LinkedIn posts and comments

### Automation

- [ ] **AUTO-01**: Workflow triggers on daily schedule
- [ ] **AUTO-02**: Build workflow using n8n (via n8n MCP server)
- [ ] **AUTO-03**: Use Apify for LinkedIn scraping (via Apify MCP server)

### Output

- [ ] **OUT-01**: Push all commenter data to Clay webhook
- [ ] **OUT-02**: Include source context (which influencer, which post) with each commenter record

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
| DS-01 | Phase 2 | Pending |
| DS-02 | Phase 2 | Pending |
| SCRP-01 | Phase 3 | Pending |
| SCRP-02 | Phase 3 | Pending |
| SCRP-03 | Phase 3 | Pending |
| SCRP-04 | Phase 3 | Pending |
| SCRP-05 | Phase 3 | Pending |
| SCRP-06 | Phase 3 | Pending |
| SCRP-07 | Phase 1 | Complete |
| AUTO-01 | Phase 2 | Pending |
| AUTO-02 | Phase 2 | Pending |
| AUTO-03 | Phase 2 | Pending |
| OUT-01 | Phase 4 | Pending |
| OUT-02 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 14 total
- Mapped to phases: 14
- Unmapped: 0

---
*Requirements defined: 2025-01-29*
*Last updated: 2025-01-29 after roadmap creation*
