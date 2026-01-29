# Phase 4: Clay Integration - Context

**Gathered:** 2026-01-29
**Status:** Ready for planning

<domain>
## Phase Boundary

Push all scraped commenter data from the LinkedIn pipeline to a Clay webhook for enrichment and processing. Each commenter becomes a lead record in Clay with full source context.

</domain>

<decisions>
## Implementation Decisions

### Webhook payload structure
- Send individual records (one webhook call per commenter), not batched arrays
- Include ALL available scraped data — don't filter fields, send everything
- Let Clay handle field mapping on their end
- Payload format: `JSON.stringify($json)` — spread JSON directly
- No added timestamp (rely on existing `scrapedAt` from Transform node)

### Deduplication approach
- No deduplication in n8n — Clay handles dedup on their end
- Profile URL (`commenterProfileUrl`) is the dedup key
- Include `commentText` in payload so user can Ctrl+F to find comments on post page
- Note: LinkedIn comments don't have direct URLs — post URL + comment text is the locator

### Batching & rate limits
- Use proven pattern from Job Board workflow
- Batch size: 5 records per batch
- Wait: 1 second between batches
- Use `splitInBatches` node → HTTP Request → Wait node → loop back
- Continue on error — don't stop workflow if some batches fail

### Clay webhook
- URL: `https://api.clay.com/v3/sources/webhook/pull-in-data-from-a-webhook-3e2b415a-79d6-4f4a-9b3e-9066872dd0e6`
- No authentication required (URL contains token)

### Claude's Discretion
- Exact node positioning in workflow canvas
- Error logging format
- Whether to add summary node at end showing records sent

</decisions>

<specifics>
## Specific Ideas

- Reference workflow: Job Board Scraper → Clay (`RrDMZB84tbCcv2CA`) — copy the batching pattern
- Payload includes `commentText` so user can quickly find the comment on the post page using Ctrl+F

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 04-clay-integration*
*Context gathered: 2026-01-29*
