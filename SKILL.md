---
name: influencer-sourcing
description: Find, score, and rank influencer/creator candidates from Instagram and TikTok for brand partnerships. Use when user asks to "find influencers", "source creators", "influencer search", "creator sourcing", "find UGC creators", "brand ambassador search", or provides a brand brief asking for creator recommendations. Handles scraping via Apify, AI scoring via Gemini, personalized outreach generation, and CSV export.
metadata:
  author: mikefutia
  version: 1.0.0
---

# Influencer Sourcing

Find, score, and rank influencer/creator candidates from Instagram and TikTok based on a brand brief.

## Prerequisites

Environment variables required:
- `APIFY_TOKEN` — Apify API key for scraping Instagram/TikTok profiles
- `GEMINI_API_KEY` — Google Gemini API key for AI scoring and outreach generation

Install dependencies once:
```bash
pip install requests
```

## Instructions

### Step 1: Collect the Brand Brief

Ask the user for these details (if not already provided):

1. **Niche/keywords** — What space? (e.g., "clean beauty", "fitness supplements", "pet food")
2. **Platform** — Instagram, TikTok, or both
3. **Follower range** — Min and max (e.g., 10K-250K)
4. **Minimum engagement rate** — As a percentage (e.g., 2.5%)
5. **Number of results** — How many creators to return (10-50)
6. **Brand context** (optional but recommended) — Brand name, target demographic, brand voice/aesthetic, product details, campaign goals. The more context, the better the AI scoring and outreach messages.

If the user gives a loose brief like "find beauty influencers on TikTok", fill in reasonable defaults:
- Followers: 10,000 - 250,000
- Min engagement: 2.0%
- Results: 20
- Platform: whatever they specified, or "both"

### Step 2: Source Creators via Apify

Run the sourcing script:

```bash
python scripts/source_creators.py \
  --niche "clean beauty skincare" \
  --platform both \
  --min-followers 10000 \
  --max-followers 250000 \
  --min-engagement 2.0 \
  --max-results 20
```

This script:
- **TikTok**: Uses `clockworks~tiktok-scraper` with `/user` search to find creators posting about the niche. Extracts unique authors from video results with follower counts, engagement, bios.
- **Instagram**: Uses `apify~instagram-hashtag-scraper` to find creators posting relevant hashtags, then `apify~instagram-profile-scraper` to get full profile data (followers, engagement, bios, latest posts).
- Filters by follower range and minimum engagement rate.
- Outputs a JSON file at `output/raw_creators.json`.

Expected output: A JSON array of creator objects with handle, platform, followers, engagement rate, bio, profile URL, avatar URL, and sample content link.

If the script returns fewer results than requested, inform the user and explain that niche-specific searches may return fewer candidates. Offer to broaden the search (wider follower range, lower engagement minimum, or additional keywords).

### Step 3: AI Scoring and Outreach Generation

Run the scoring script with the brand brief context:

```bash
python scripts/score_creators.py \
  --input output/raw_creators.json \
  --brand-name "GlowVita" \
  --brand-context "Clean beauty supplement brand targeting women 25-40. Premium positioning, wellness-focused. Looking for creators who authentically discuss skincare routines, wellness, and clean living." \
  --campaign-goal "Product seeding for new collagen supplement launch"
```

This script:
- Sends creator profiles to Gemini in batches
- Gemini scores each creator's niche fit (1-10) based on the brand brief
- Generates a personalized outreach DM for each creator referencing their actual content/bio
- Outputs `output/scored_creators.json`

### Step 4: Present Results

Display the scored creators as a ranked table (sorted by niche fit score, descending):

| Rank | Handle | Platform | Followers | Engagement | Niche Fit | Profile |
|------|--------|----------|-----------|------------|-----------|---------|
| 1 | @example | TikTok | 85.9K | 4.2% | 9/10 | [link] |

For each creator, also show:
- **Bio excerpt** (first 100 chars)
- **Suggested outreach DM**

### Step 5: Export

Run the export script to generate a CSV:

```bash
python scripts/export_csv.py --input output/scored_creators.json --output output/influencer_report.csv
```

The CSV includes: rank, handle, platform, display_name, follower_count, engagement_rate, niche_fit_score, bio, profile_url, sample_content_link, outreach_message.

Tell the user where the file was saved.

## Examples

### Example 1: Quick TikTok Search
User says: "Find me 15 TikTok creators in the fitness space, 50K-500K followers"

Actions:
1. Set defaults: min engagement 2.0%, platform TikTok
2. Run source_creators.py with --niche "fitness" --platform tiktok --min-followers 50000 --max-followers 500000 --max-results 15
3. Run score_creators.py with generic fitness brand context
4. Present ranked table
5. Export CSV

### Example 2: Full Brand Brief
User says: "I need influencers for Jones Road Beauty. We're launching a new tinted moisturizer. Looking for clean beauty creators on Instagram and TikTok, 10K-100K followers, at least 3% engagement. Find 30 candidates."

Actions:
1. Run source_creators.py with --niche "clean beauty makeup skincare" --platform both --min-followers 10000 --max-followers 100000 --min-engagement 3.0 --max-results 30
2. Run score_creators.py with full brand context about Jones Road Beauty, tinted moisturizer launch, clean beauty positioning
3. Present ranked table with outreach DMs
4. Export CSV

## Troubleshooting

### Error: Apify actor failed
Cause: Invalid actor ID or API token issue.
Solution: Verify APIFY_TOKEN is set. Check Apify dashboard for account status.

### Error: Few or no results returned
Cause: Niche too specific, follower range too narrow, or engagement threshold too high.
Solution: Broaden the search — try wider follower range, lower engagement minimum, or more general keywords.

### Error: Gemini scoring failed
Cause: Invalid API key or rate limiting.
Solution: Verify GEMINI_API_KEY is set. If rate limited, the script automatically retries with backoff.
