---
name: video-ad-intel
description: "OTT/CTV opportunity research that finds businesses already spending on video advertising — broadcast/linear TV, YouTube, OTT/CTV competitors, on-site pre-roll and mid-roll, social video ads. Use this skill when the user asks 'who is running video ads in [market]', 'is [business] buying TV or OTT', 'video ad spend intel', 'find OTT prospects', 'who is advertising on TV in [DMA]', 'YouTube ad check', 'video ad research', 'competitive video intel', 'find businesses spending on video', or any request to identify advertisers with active video budgets. Triggers on: 'video ad intel', 'video spend', 'TV advertisers', 'who is running ads', 'OTT prospects', 'CTV opportunity', 'ad transparency', 'video budget', 'broadcast advertisers', or 'pre-roll advertisers'."
---

# Video Ad Intel

Find businesses already spending money on video advertising. If they're buying video somewhere, they don't need to be sold on the format — just on a better channel.

## What This Skill Does

Searches publicly accessible ad transparency tools, video platforms, and local media sources to determine whether a business is actively spending on video advertising — and where. Produces an intelligence report that arms the rep with exactly what the prospect is already doing so the AnyScreen pitch starts from "here's how we do it better" instead of "have you considered video?"

**Two modes:**
- **Single-Account Mode:** Deep dive on one business. "Is Delamar running video ads?"
- **Discovery Mode:** Scan a DMA or vertical for businesses with detectable video spend. "Find restaurants in Hartford buying video ads."

## Intelligence Sources

All sources below are free and publicly accessible. The skill web-searches each one dynamically — no static reference files needed.

### Tier 1: High-Signal Sources (check these first)

**Google Ads Transparency Center**
- URL pattern: `https://adstransparency.google.com`
- Search: `[business name] site:adstransparency.google.com` OR navigate directly
- What it reveals: ALL ads running across Google properties including YouTube video ads, display, search
- Signal strength: If they're here with video ads, they have budget allocated to video — confirmed spend

**Meta Ad Library**
- URL pattern: `https://www.facebook.com/ads/library`
- Search: `[business name] site:facebook.com/ads/library` OR `[business name] Facebook video ad`
- What it reveals: Active ads on Facebook and Instagram, including video formats
- Signal strength: Video ads on Meta = they have video creative assets AND a video budget

**iSpot.tv**
- Search: `[business name] site:ispot.tv` OR `[business name] ispot TV commercial`
- What it reveals: Broadcast/linear TV ad airings, creative, estimated spend, networks, dayparts
- Signal strength: If they show up on iSpot, they're spending real money on broadcast — prime OTT cross-sell target

### Tier 2: Supporting Sources (check for additional context)

**YouTube Direct Search**
- Search YouTube or web: `"[business name]" commercial OR ad OR spot OR "TV ad" site:youtube.com`
- What it reveals: Self-uploaded TV spots, agency reels, promotional videos
- Signal strength: Having produced video content means creative assets exist — even if they're not running paid video yet, the barrier to entry is low

**Local Broadcast Stations (dynamic lookup)**
- First, search: `local TV stations [DMA name]` to identify the major network affiliates (ABC, NBC, CBS, FOX, CW) in the market
- Then search: `"[business name]" site:[station-domain]` for each major station
- Also search: `"[business name]" "[DMA city]" TV commercial OR TV ad OR sponsor OR "as seen on"`
- What it reveals: Local TV sponsorships, advertising partnerships, on-air mentions
- Signal strength: Local broadcast spend = established video budget, likely receptive to streaming extension

**Competitor OTT/CTV Platforms**
- Search: `"[business name]" advertising OR ad OR sponsor Hulu OR Roku OR Peacock OR Tubi OR Pluto OR Paramount`
- What it reveals: Whether the business is already buying OTT/CTV from a competitor
- Signal strength: HIGHEST value target — they're already in the OTT game, just not with Hearst

**On-Site Video / Pre-Roll Signals**
- Visit the business's website and note: Do they have video on their homepage? Product videos? A video gallery?
- Search: `"[business name]" pre-roll OR "video ad" OR "sponsored video"`
- What it reveals: Whether they're investing in video content for their own properties
- Signal strength: Production-ready but may not be distributing as paid media — education opportunity

**Social Video Activity**
- Search: `"[business name]" video site:instagram.com OR site:tiktok.com` OR check their social profiles
- What it reveals: Organic video content production cadence, quality level, platform focus
- Signal strength: Active social video = they believe in video, just may not know about paid CTV/OTT

### Tier 3: Industry / Trade Sources (for larger advertisers)

- Search: `"[business name]" "ad spend" OR "media buy" OR "advertising budget" OR "media plan"`
- Search: `"[business name]" AdAge OR MediaPost OR Broadcasting OR Adweek`
- What it reveals: Trade press mentions of ad campaigns, media buys, agency relationships
- Signal strength: If they're in trade press, they're a serious advertiser with meaningful budget

## Single-Account Mode Workflow

Trigger: "Is [business] running video ads?" or "Video ad intel on [business]"

### Step 1: Identify the Business
Confirm business name, location, and website URL. If not provided, do a quick web search to resolve.

### Step 2: Run the Source Cascade
Check sources in tier order. For each source, record:
- **Found / Not Found**
- **What was found** (ad type, creative description, platform, estimated timing)
- **Direct link** to the evidence when available

Stop early if you hit strong signals in Tier 1. Don't exhaustively check every Tier 3 source for a small local business — use judgment on business size.

### Step 3: Assess Video Ad Profile

Classify the business into one of these profiles:

| Profile | Definition | AnyScreen Angle |
|---------|-----------|-----------------|
| **Active Video Buyer** | Confirmed spend on 2+ video channels (TV, YouTube, OTT, social video ads) | "You're already investing in video — AnyScreen extends your reach to streaming audiences you're missing at a competitive CPM" |
| **Broadcast-Only** | Running linear/broadcast TV but no streaming presence detected | "Your TV spots are performing — AnyScreen puts that same creative in front of cord-cutters and streamers your broadcast buy can't reach" |
| **Digital Video Only** | Running YouTube/Meta video ads but no TV or OTT | "You've proven video works for you digitally — CTV delivers that same impact on the big screen, in a brand-safe, living-room environment" |
| **Production-Ready** | Has video content (website, YouTube channel, social) but no detected paid video distribution | "You've already invested in great video content — AnyScreen gets it in front of targeted households across 242+ premium channels" |
| **No Video Detected** | No video ad activity found across any source | Not an ideal AnyScreen-first target — consider leading with SEO or display, then upselling to video once they see results |

### Step 4: Build the Intel Report

Output a structured report with:

**Header:** Business name, URL, DMA, date
**Video Ad Activity Summary:** One-paragraph overview of what was found
**Channel-by-Channel Findings:**
- For each source checked: Found/Not Found + evidence summary + link
- Flag which channels show the most activity

**Video Ad Profile:** Classification from the table above
**Estimated Video Commitment Level:**
- **Heavy** — broadcast TV + digital video + likely OTT/CTV ($50K+/yr estimated)
- **Moderate** — active on 1-2 video channels ($10K-$50K/yr estimated)
- **Light** — occasional video, mostly organic or minimal paid ($1K-$10K/yr estimated)
- **Production-Ready** — has assets, no detected paid distribution

**Gap Analysis:** What video channels they're NOT on that AnyScreen could fill
**Recommended AnyScreen Package:** Based on their profile, suggest the right package from `../anyscreen-sales-copilot/references/anyscreen-packages.json`:
- Broadcast-Only → Reach+ (extend reach to streaming, add retargeting)
- Active Video Buyer → Elevate (premium CTV positioning, differentiate from their current OTT vendor)
- Digital Video Only → Reach (entry-level CTV, prove the format)
- Production-Ready → Reach (low barrier to entry, get their existing content distributed)

**Pitch Angle:** 2-3 sentences the rep can use in outreach, referencing specific findings

## Discovery Mode Workflow

Trigger: "Find businesses in [DMA] running video ads" or "Who is spending on video in [vertical] in [market]?"

### Step 1: Define the Search Scope
- DMA (required)
- Vertical filter (optional — e.g., "auto dealers", "restaurants", "healthcare")
- Minimum signal threshold (default: at least 1 Tier 1 or 2 confirmed signals)

### Step 2: Cast the Discovery Net

Run broader searches designed to surface multiple businesses at once:

- `[vertical] [DMA city] TV commercial 2025 2026`
- `[vertical] [DMA city] advertising site:ispot.tv`
- `[vertical] [DMA city] site:adstransparency.google.com`
- `"[DMA city]" [vertical] "video ad" OR "TV ad" OR "streaming ad" OR "OTT"`
- `[vertical] [DMA city] YouTube ad OR commercial`
- Dynamic local station search: Find local stations for the DMA, then `[vertical] site:[station-domain] sponsor OR advertiser`

### Step 3: Quick Screen Each Hit

For each business surfaced, do a fast check (30-60 seconds):
- Confirm they're in the DMA
- Confirm at least one video ad signal
- Note which channel(s) detected
- Classify their video profile (Active / Broadcast-Only / Digital-Only / Production-Ready)

### Step 4: Rank and Output

Score leads by:
1. **Number of video channels detected** (more = higher priority)
2. **Spend level signals** (broadcast TV > YouTube ads > social video > organic only)
3. **Gap opportunity** (already on video but NOT on OTT/CTV = highest value for Hearst)

Output a ranked table:

| Rank | Business | Video Channels Detected | Profile | Commitment | Gap | AnyScreen Package |
|------|----------|------------------------|---------|------------|-----|-------------------|
| 1 | Example Auto | Broadcast TV, YouTube | Broadcast-Only | Moderate | No CTV/OTT | Reach+ |
| 2 | Example Restaurant | Meta video, IG Reels | Digital-Only | Light | No CTV | Reach |

Then provide a 2-3 sentence summary per lead with evidence links.

## Important Rules

- **Evidence-based only.** Every finding must link to a real, searchable source. Never guess or fabricate ad activity. If you can't find evidence, say "No video ad activity detected" — that's still useful intel.
- **Dynamic station lookup.** Do NOT maintain a static list of broadcast stations. Web-search `local TV stations [DMA]` at runtime to get current station names and domains for each market.
- **Respect the cascade.** Check Tier 1 sources first. If a business shows up on Google Ads Transparency Center with YouTube video ads AND on iSpot with broadcast spots, you already have a strong profile — don't burn time on Tier 3 trade searches.
- **Size your effort to the prospect.** A 5-location auto dealer group gets the full cascade. A 10-seat restaurant gets Tier 1 + YouTube check. Don't over-research small businesses.
- **Keep it current.** Focus on ad activity from the last 12 months. A TV spot from 2019 isn't actionable intel.
- **Never share CPM or pricing unprompted.** The intel report flags the right AnyScreen package but doesn't quote pricing — that's for the sales conversation. If the rep asks, point them to AnyScreen Sales Copilot.

## Chaining

- "Run a full Prep and Plan on this business" → chains to prep-and-plan
- "Draft an outreach email leading with their video spend" → chains to hearst-outreach-composer (pass the video intel as context)
- "Show me AnyScreen package details for the recommendation" → chains to anyscreen-sales-copilot
- "Add this to my Dawn Patrol watch list" → chains to dawn-patrol (add to rep config exclude or priority list)
- "Analyze their current campaign performance" → chains to ad-campaign-analyst
