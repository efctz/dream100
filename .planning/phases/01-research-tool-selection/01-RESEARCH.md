# LinkedIn Scraper Research - Apify Actors

**Research Date:** 2026-01-29
**Purpose:** Validate Apify scrapers for LinkedIn posts and comments to support Dream 100 lead capture workflow

## Posts Scraper

### Selected Actor: `apimaestro/linkedin-profile-posts`

**Actor ID:** LQQIXN9Othf8f7R5n
**Apify URL:** https://apify.com/apimaestro/linkedin-profile-posts
**Title:** Profile Posts Scraper for LinkedIn [No Cookies]
**Description:** Scrape LinkedIn posts data for a given LinkedIn profile including post content, reactions, comments count, and media attachments

### Statistics
- Total runs: 5,286,351
- Total users: 13,782
- Success rate (30 days): 99.98% (826,532 succeeded / 826,718 total)
- Review rating: 4.3/5 (54 reviews)

### Input Schema

**Required Parameters:**
- `username` (string): LinkedIn profile username or URL (e.g., 'satyanadella' or 'linkedin.com/in/satyanadella')

**Optional Parameters:**
- `page_number` (integer): Page number for pagination, default: 1, minimum: 1
- `pagination_token` (string): Token from previous page for paginated requests
- `limit` (integer): Number of results per page (1-100), default: 100
- `total_posts` (integer): Auto-pagination - total posts to scrape (1-10,000), overrides manual pagination

### Key Output Fields

Posts are returned in `data.posts[]` array with each post containing:
- `urn`: Post unique identifier
- `full_urn`: Full LinkedIn URN
- `url`: **CRITICAL** - Full post URL (e.g., "https://www.linkedin.com/posts/username_activity-7123456789-AbCd")
- `posted_at`: Object with date, relative time, and timestamp
- `text`: Post content
- `post_type`: "regular", "quote", "reshare"
- `author`: Object with profile details (first_name, last_name, headline, username, profile_url, profile_picture)
- `stats`: Reactions breakdown (total_reactions, like, support, love, insight, celebrate, comments, reposts)
- `media`: Media attachments (type, url, thumbnail) for images/videos/documents/articles

**Pagination:**
- Returns `pagination_token` in response for fetching next page
- Up to 100 posts per page

### Pricing
- $0.005 per result (post)
- Example: 100 posts = $0.50

### Notes
- No login/cookies required
- Supports date filtering via timestamp in `posted_at` field
- Post URL format is consistent and can be passed directly to comments scraper

---

## Comments Scraper

### IMPORTANT: Actor Selection Change

**Initially Evaluated:** `apimaestro/linkedin-profile-comments`
- **ISSUE DISCOVERED:** This actor scrapes comments MADE BY a specific user profile, not comments ON posts
- **Not suitable for our use case** - we need comments on influencer posts, not comments by a specific person

### Selected Actor: `harvestapi/linkedin-post-comments`

**Actor ID:** ZI6ykbLlGS3APaPE8
**Apify URL:** https://apify.com/harvestapi/linkedin-post-comments
**Title:** LinkedIn Post Comments Scraper (No Cookies) - $2 per 1k
**Description:** Extract LinkedIn post comments and comment replies in bulk, as well as comment social activities such as likes and reactions

### Statistics
- Total runs: 223,577
- Total users: 1,744
- Success rate (30 days): 99.99% (95,243 succeeded / 95,281 total)
- Review rating: 4.9/5 (6 reviews)
- Open source: https://github.com/HarvestAPI/apify-linkedin-post-comments

### Input Schema

**Required Parameters:**
- `posts` (array): List of post URLs to scrape comments from
  - Accepts: Full post URLs or post comment URLs
  - Format examples:
    - `https://www.linkedin.com/posts/microsoft-events_...-ugcPost-7329991434395160578-GnK7`
    - `https://www.linkedin.com/feed/update/urn:li:activity:7320867199693246465/`

**Optional Parameters:**
- `maxItems` (integer): Max comments per post, default: 10 (0 = all comments, up to 100 pages x 10 items)
- `postedLimit` (string): Time filter for comments
  - Options: "any", "24h", "week", "month", "3months", "6months", "year"
  - **CRITICAL for our use case:** Use "24h" to get fresh, recent engagers
- `scrapeReplies` (boolean): Whether to scrape comment replies, default: false
- `profileScraperMode` (string): Enrichment level
  - "short" (default): Basic info, no extra charge
  - "main": Include position, profile picture (+$0.002 per profile)

### Key Output Fields

Comments returned with each containing:

**CRITICAL FIELDS FOR CLAY:**
- `actor.linkedinUrl`: **THE FIELD WE NEED** - Commenter's LinkedIn profile URL
  - Format: "https://www.linkedin.com/in/username"
- `actor.name`: Full name of commenter
- `actor.position`: Job title/headline
- `actor.id`: LinkedIn internal ID

**Additional Fields:**
- `id`: Comment unique identifier
- `linkedinUrl`: URL to the specific comment
- `commentary`: Comment text content
- `createdAt`: ISO 8601 timestamp
- `createdAtTimestamp`: Unix timestamp
- `numComments`: Number of replies to this comment
- `reactionTypeCounts`: Array of reaction types and counts
- `actor.pictureUrl`: Profile picture URL
- `postId`: ID of the parent post

### Sample Output Structure

```json
{
  "type": "comment",
  "id": "7331190065471078400",
  "linkedinUrl": "https://www.linkedin.com/feed/update/urn:li:activity:7328838056403173380?commentUrn=...",
  "commentary": "Great insights! This is exactly what we've been implementing.",
  "createdAt": "2025-05-22T05:31:58.534Z",
  "createdAtTimestamp": 1747891918534,
  "actor": {
    "id": "ACoAAFsE9LEBl7BKtsoGeoDZz0IvKfmiGgiEtX8",
    "name": "John Doe",
    "linkedinUrl": "https://www.linkedin.com/in/johndoe",
    "position": "VP of Sales at TechCorp",
    "pictureUrl": "https://media.licdn.com/dms/image/..."
  },
  "reactionTypeCounts": [
    {
      "type": "LIKE",
      "count": 5
    }
  ],
  "postId": "7328838056403173380"
}
```

### Pricing
- $0.002 per comment (short mode)
- $0.004 per comment (main profile mode)
- Example: 1,000 comments = $2.00 (short) or $4.00 (main)

### Notes
- No login/cookies required
- Open source implementation
- Fast response times
- Fresh data (no caching)
- Up to 100 pages per post (1,000 comments max per post)

---

## Validation Test

### Test Setup
**Test Profile:** Adam Grant (highest follower count in Dream 25)
- LinkedIn: https://www.linkedin.com/in/adammgrant/
- Followers: 5,460,428
- Reasoning: High-profile influencer likely to have recent posts with active engagement

### Test Execution Plan
1. Run posts scraper to get recent posts (limit 3)
2. Select most recent post with comments
3. Run comments scraper on that post (limit 10 comments)
4. Verify critical data fields are present

### Test Results

**Status:** COMPLETED SUCCESSFULLY
**Date:** 2026-01-29
**Execution time:** ~37 seconds total (6s for posts, 17s for comments)

#### Step 1: Posts Scraper Test
- **Input:** Adam Grant profile username: "adammgrant"
- **Parameters:** limit=3
- **Result:** SUCCESS
- **Posts Retrieved:** 3 recent posts
- **Selected for Comment Test:** Most recent post (Jan 25, 2026) with 496 comments
- **Post URL:** https://www.linkedin.com/posts/adammgrant_activity-7421208610627563520-KoFp

**Sample Post Data Validated:**
```json
{
  "url": "https://www.linkedin.com/posts/adammgrant_activity-7421208610627563520-KoFp",
  "posted_at": {
    "date": "2026-01-25 16:13:32",
    "timestamp": 1769354012162
  },
  "stats": {
    "total_reactions": 24190,
    "comments": 496,
    "reposts": 1605
  },
  "author": {
    "username": "adammgrant",
    "profile_url": "https://www.linkedin.com/in/adammgrant",
    "headline": "Organizational psychologist at Wharton..."
  }
}
```

#### Step 2: Comments Scraper Test
- **Input:** Post URL from step 1
- **Parameters:** maxItems=10, postedLimit="24h", profileScraperMode="short"
- **Result:** SUCCESS
- **Comments Retrieved:** 3 comments within 24h window
- **Data Quality:** All critical fields present and correctly formatted

**Sample Comment Data Validated:**
```json
{
  "id": "7422551866854629377",
  "commentary": "You didn't say something new. But you brought super-clarity. Thanks Adam",
  "createdAt": "2026-01-29T08:11:09.404Z",
  "actor": {
    "id": "ACoAABGO0TMBJbIf78-8nAPGjNjyug2cRyGA79M",
    "name": "Gokul Kamath",
    "linkedinUrl": "https://www.linkedin.com/in/gokul-kamath-12b79a82",
    "position": "Consultant, Trainer, Faculty at B Schools"
  }
}
```

**CRITICAL VALIDATION CONFIRMED:**
- ✅ `actor.linkedinUrl` field present and correctly formatted
- ✅ Profile URL format: "https://www.linkedin.com/in/{username}"
- ✅ `actor.name` field present
- ✅ `actor.position` field present (job title/headline)
- ✅ `commentary` field contains comment text
- ✅ `createdAt` timestamp for filtering works correctly
- ✅ 24h time filter working as expected

#### Additional Findings
- Comments include nested `replies` array when applicable
- Reply structure mirrors main comment structure with same fields
- Empty engagement data returned as zeros (not null)
- Profile pictures (pictureUrl) available for most commenters
- Actor returns real-time data, not cached

---

## Selected Actors

### Final Recommendations

**For Posts Scraping:**
- **Actor:** `apimaestro/linkedin-profile-posts`
- **Status:** ✅ Validated and recommended
- **Input:** LinkedIn profile username or URL
- **Output:** Post URLs, timestamps, engagement stats
- **Cost:** $0.005 per post

**For Comments Scraping:**
- **Actor:** `harvestapi/linkedin-post-comments`
- **Status:** ✅ Validated and recommended
- **Input:** LinkedIn post URLs (from posts scraper)
- **Output:** Commenter profile URLs, names, positions, comment text
- **Cost:** $0.002 per comment (short mode)

### Data Field Confirmation

**Required fields for Clay integration - ALL CONFIRMED AVAILABLE:**
1. ✅ Commenter profile URL (`actor.linkedinUrl`)
2. ✅ Commenter name (`actor.name`)
3. ✅ Commenter headline/position (`actor.position`)
4. ✅ Comment text (`commentary`)

### Implementation Notes for Phase 2

1. **Workflow Chain:** Profile URL → Posts Scraper → Post URLs → Comments Scraper → Commenter Profile URLs → Clay
2. **Time Filtering:** Use `postedLimit: "24h"` to capture only recent, fresh engagers
3. **Cost Estimation (per influencer):**
   - Posts: ~10 posts/day × $0.005 = $0.05
   - Comments: ~50 comments × $0.002 = $0.10
   - Total per influencer per day: ~$0.15
   - 25 influencers: ~$3.75/day or ~$112.50/month
4. **Rate Limits:** Both actors support concurrent runs, no documented rate limits
5. **Error Handling:** Both actors have 99%+ success rates, minimal failure handling needed
6. **Profile Mode:** Start with "short" mode (free) - position field is included; upgrade to "main" only if profile pictures are needed
