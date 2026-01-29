# Dream25 LinkedIn Lead Gen Workflow

**Workflow ID:** tbnk76YNHm8nwMc1
**n8n Instance:** https://n8n-1tdr.onrender.com
**Status:** Created (inactive)

## Workflow Structure

### Nodes

1. **Schedule Trigger**
   - Cron: `0 7 * * 1-5` (7 AM Eastern, weekdays only)
   - Timezone: America/New_York

2. **Manual Trigger**
   - Allows on-demand execution for testing

3. **Load Dream 25 Influencers** (Code node)
   - Embedded JSON data for all 25 influencers
   - Output fields: profileUrl, name, business, writeup, liFollowers

### Data Source

The workflow uses embedded influencer data from `Dream_25_GTM_AI_with_LinkedIn.csv`.

Since n8n is hosted on Render.com and cannot access local file paths, the CSV data has been converted to JSON and embedded in a Code node. This ensures the workflow can execute without external dependencies.

### Influencer Count

Total: 25 influencers (as per Dream 25 list)

### Error Handling

**Note:** Email notification on workflow failure needs to be configured in the n8n UI:
1. Go to Workflow Settings
2. Set Error Workflow or add Error Trigger node
3. Configure email to: trevor@thedigitalbranch.com

This requires either:
- Creating a separate Error Workflow and linking it in settings
- Adding an Error Trigger node with email notification

### Activation

The workflow must be activated via n8n UI to enable the schedule trigger:
1. Open workflow in n8n: https://n8n-1tdr.onrender.com/workflow/tbnk76YNHm8nwMc1
2. Click "Active" toggle in top right
3. Verify Schedule Trigger shows next execution time

## Next Steps

- Activate workflow in n8n UI
- Configure error handling/email notifications
- Test manual execution
- Verify schedule trigger
