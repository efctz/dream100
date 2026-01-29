# Phase 2: Workflow Foundation - Context

**Gathered:** 2026-01-29
**Status:** Ready for planning

<domain>
## Phase Boundary

Build functional n8n workflow that reads Dream 25 CSV list and runs on daily schedule. Workflow must integrate with Apify MCP and be triggerable both manually and on schedule. Actual scraping logic and Clay integration are separate phases.

</domain>

<decisions>
## Implementation Decisions

### CSV Structure & Parsing
- CSV file location: `C:\Users\trevo\Projects\Dream100\Dream_25_GTM_AI_with_LinkedIn.csv`
- Columns available: Name, Linkedin, LI Followers, Business, Writeup
- Primary data needed: `Linkedin` column contains profile URLs
- Invalid URL handling: Skip and log — continue processing other rows, log which influencer was skipped
- Data passthrough: All columns preserved and passed through workflow for Clay context (Name, Business, etc. plus scraped data)

### Schedule Timing
- Run time: 7:00 AM Eastern, weekdays only (Monday-Friday)
- Trigger modes: Both scheduled AND manual — can run on-demand for testing or catch-up
- Failure notification: Send email to trevor@thedigitalbranch.com on failed/missed runs
- No weekend runs — skip Saturday and Sunday

### Claude's Discretion
- n8n workflow structure (nodes, connections)
- Specific error logging implementation
- Timezone handling approach in n8n

</decisions>

<specifics>
## Specific Ideas

- Use n8n skills in Claude to help build the workflow
- Use n8n MCP tools to deploy workflow directly to live n8n instance
- Workflow should be testable with manual trigger before relying on schedule

</specifics>

<deferred>
## Deferred Ideas

- Clay webhook integration (Phase 4): https://api.clay.com/v3/sources/webhook/pull-in-data-from-a-webhook-4546ce7a-d1c8-4388-9cc9-6b0b18800720
- Captured for Phase 4 — not in scope for workflow foundation

</deferred>

---

*Phase: 02-workflow-foundation*
*Context gathered: 2026-01-29*
