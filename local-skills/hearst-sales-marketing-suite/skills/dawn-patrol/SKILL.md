---
name: dawn-patrol
description: "Overnight lead discovery that runs on a schedule and delivers a triage-ready briefing by morning. Use this skill when a rep wants to generate a batch of new prospect leads for their territory, when setting up or running a scheduled lead gen task, or when the user says 'dawn patrol', 'find me leads', 'overnight lead gen', 'morning briefing', 'scheduled prospecting', or 'lead discovery for [market/vertical]'. This skill is intentionally lightweight — it discovers and triages leads but does NOT run full Prep and Plan or draft outreach. Reps choose which leads to go deeper on."
---

# Dawn Patrol

Lightweight overnight lead discovery. Find them, triage them, brief the rep. No fluff, no wasted compute.

## What This Skill Does

Given a rep config (DMA + verticals + filters), discovers 5-10 net-new business leads and produces a triage-ready briefing with just enough context for the rep to decide which ones to pursue.

**What it IS:** A lead discovery and triage tool.
**What it is NOT:** A full research or outreach tool. Reps pull the thread on individual leads using Prep and Plan and Hearst Outreach Composer when they're ready.

## Output Per Lead (Keep It Tight)

Each lead gets ONE card with exactly these fields:

- **Business Name** and URL
- **What They Do** — 1 sentence max
- **Location** — city, state
- **Est. Size** — employee range and/or revenue range (if discoverable)
- **Vertical** — category tag (e.g., "Auto Dealer", "Restaurant Group", "Home Services")
- **Decision Maker** — name + title (best guess from web search)
- **Why They're a Fit** — 2-3 bullet points on digital gaps or signals (no SEO, weak reviews, no video, new location, expanding, etc.)
- **Suggested Angle** — 1 sentence on what to lead with in outreach
- **Opportunity Score** — Hot / Warm / Worth a Look (based on gap signals + size + recency of activity)

That's it. No DISC profiles, no outreach drafts, no 10-question discovery frameworks. Those come later if the rep wants them.

## Workflow

### Step 1: Load Rep Config

Read the rep config file from:
→ `references/rep-configs/[rep-name].json`

Or accept inline parameters: DMA, verticals, leads_per_run, exclude list.

If no config exists and the user provides details, create one and save it for future runs.

**Config fields (required):** `rep_name`, `email`, `dma`, `verticals`
**Config fields (optional, enhance targeting):**
- `sourcing_angles` — per-vertical object with `signals` (what gaps to look for), `search_hints` (terms to add to queries), and `min_size` (floor for employee count)
- `priority_signals` — ranked list of what makes a lead worth surfacing (overrides default scoring bias)
- `avoid` — `business_types` and `signals` to skip (e.g., "national chains", "already advertising with Hearst")
- `notes` — free-text fallback for anything not covered by structured fields

When `sourcing_angles` exists for a vertical, use its `search_hints` to refine discovery queries and its `signals` to weight scoring. When it doesn't exist, fall back to the default search patterns below.

### Step 2: Discovery Searches

Run 2-3 web searches PER VERTICAL in the rep's DMA. Use search patterns that surface businesses with digital gaps:

**Search patterns:**
- `[vertical] [city/DMA] -yelp -yellowpages` — find business websites directly
- `"[vertical]" "[city]" site:facebook.com/biz OR site:instagram.com` — find businesses active on social but maybe not on search
- `best [vertical] [city] 2026` — find businesses that show up in "best of" lists (these are real, active businesses)
- `new [vertical] opening [city] 2025 2026` — find recently opened businesses (high need for marketing)
- `"[vertical]" "[city]" hiring OR "now hiring"` — growing businesses with budget

**Prioritize businesses that show signals of:**
- No or weak website (opportunity to sell digital)
- Good reviews but poor search visibility (they have the product, just not the reach)
- Recent expansion, new location, or hiring (growth = budget)
- Active social media but no search presence (they're trying but need help)
- Competitors outranking them for key terms

### Step 3: Quick Triage Per Lead

For each discovered business, run ONE quick search:
- `[business name] [city]` — grab the basics: what they do, how they show up, any red flags

Extract the card fields listed above. Spend no more than 30 seconds of reasoning per lead. This is triage, not research.

### Step 4: Score and Rank

Assign each lead an Opportunity Score:

| Score | Criteria |
|-------|----------|
| **Hot** | 2+ digital gap signals AND growing/expanding AND est. 20+ employees |
| **Warm** | 1-2 digital gap signals AND established business AND est. 10+ employees |
| **Worth a Look** | Some signal but smaller size or fewer gaps — still worth a touch |

Sort the briefing: Hot first, then Warm, then Worth a Look.

### Step 5: Compile the Briefing

Output format depends on context:

**If running interactively:** Display the lead cards directly in chat with a summary table at the top.

**If running as a scheduled task:** Generate an HTML file saved to the rep's output folder:
→ `references/output/[rep-name]/dawn-patrol-[YYYY-MM-DD].html`

The HTML briefing should include:
- Header: Rep name, date, DMA, verticals searched
- Summary table: all leads ranked by score with one-line descriptions
- Individual lead cards with all fields
- Footer: "To go deeper on any lead, tell Claude: 'Run Prep and Plan on [business name]'"

### Step 6: Next Steps Prompt

After delivering the briefing, prompt the rep:
- "Want me to run Prep and Plan on any of these?" → chains to prep-and-plan
- "Want me to draft outreach for the Hot leads?" → chains to hearst-outreach-composer
- "Want to adjust the search criteria for next time?"
- "Want me to schedule this to run automatically?" → chains to schedule skill

## Scheduled Task Mode

When triggered by a scheduled task (not interactively), the skill should:
1. Read ALL rep configs from `references/rep-configs/`
2. Run the discovery pipeline for each rep
3. Save individual HTML briefings per rep
4. Log a summary of what was generated

**Expected scheduled task prompt:**
```
Run the dawn-patrol skill from the hearst-sales-marketing-suite plugin.
Read all rep config files from [config path].
For each rep, discover leads matching their DMA + verticals,
score and rank them, and save an HTML briefing to [output path].
```

## Important Rules

- **Speed over depth.** This skill exists to cast a wide net fast. 5-10 leads in under 10 minutes.
- **No outreach drafts.** That's what Hearst Outreach Composer is for.
- **No DISC profiles.** That's what Prep and Plan is for.
- **No pricing or packages.** That's what the other skills are for.
- **Real data only.** Every business name and detail must come from actual web search results. Never fabricate leads.
- **Respect the exclude list.** If the rep config has an exclude list (businesses already contacted), skip them.
- **Fresh leads only.** If running daily, vary the search patterns to avoid surfacing the same businesses repeatedly. Rotate verticals, try different search angles, look for "new" and "opening" signals.
