---
name: free-prospect
description: "Free ICP-to-leads pipeline — no Apollo or paid tools required. Describe your ideal customer in plain English and get a ranked table of leads with company intel and DISC profiles. Use this skill when the user wants to build a lead list, find prospects matching an ICP, identify decision-makers at target companies, prospect for new business, or do account targeting. Triggers on: 'find leads', 'prospect for [role]', 'build a lead list', 'who should I target', 'find [title] at [company type]', 'ICP search', 'target accounts', 'find decision-makers', or any request to identify potential customers without paid enrichment tools."
---

# Free Prospect

Go from a plain-English ICP description to a ranked, researched lead list with DISC profiles — using only web search.

## What This Skill Does

Takes an ideal customer profile description and produces:
1. A list of 10-15 matching companies with key firmographics
2. Decision-maker identification at each company
3. DISC personality profile for each contact
4. ICP Fit scoring (Strong / Good / Partial)
5. A formatted table ready for outreach or export

This is the free replacement for Apollo's `prospect` skill.

## Workflow

### Step 1: Parse the ICP

Ask the user to describe their ideal customer in plain English. At minimum, you need:
- **Title/role** of the person they want to reach
- **Industry or company type**

Nice-to-haves that improve results:
- Company size (employee count or revenue range)
- Geography (city, state, region)
- Funding stage (seed, Series A-C, public)
- Tech stack or tools they use
- Specific pain points or use cases

If the description is too vague (e.g., just "marketing people"), ask 1-2 clarifying questions before proceeding. Don't over-ask — get moving quickly.

### Step 2: Company Discovery

Run targeted web searches to find matching companies:

1. `best [industry] companies [geography] [size range]`
2. `[industry] startups [funding stage] [geography] 2025 2026`
3. `top [industry] companies [employee range] employees`
4. `[industry] companies hiring [related roles]` (growth signal)
5. Crunchbase/industry list searches: `site:crunchbase.com [industry] [geography]`

For each promising company, do a quick validation search:
- `[company name] employee count revenue`
- `[company name] leadership team`

### Step 3: Decision-Maker Identification

For each of the top 10-15 companies, find the right person:

1. `[company name] [target title] LinkedIn`
2. `[company name] [target department] team leadership`
3. If no exact match, search adjacent titles (e.g., if looking for "VP Marketing" also try "CMO", "Head of Marketing", "Director of Marketing")

Collect for each contact:
- Full name
- Actual title
- LinkedIn URL (if findable)
- Email pattern guess based on company domain

### Step 4: DISC Profiling

For each contact, assign a DISC profile based on:
- Their role (use role-based assumptions from the DISC framework)
- Their industry
- Any behavioral signals from their LinkedIn or online presence

Read the shared framework:
→ `../_shared/references/disc-framework.md`

### Step 5: ICP Fit Scoring

Score each lead against the user's stated criteria:

- **Strong** — title, seniority, company size, and industry all match
- **Good** — 3 of 4 criteria match
- **Partial** — 2 of 4 criteria match

### Step 6: Output the Lead Table

Present results in this format:

| # | Name | Title | Company | Industry | Est. Size | Location | DISC | Email Pattern | ICP Fit |
|---|------|-------|---------|----------|-----------|----------|------|---------------|---------|
| 1 | Jane Smith | VP Marketing | Acme Corp | SaaS | ~300 emp | SF, CA | D/I | jane.smith@acme.com | **Strong** |

Follow the table with a summary line:
"Found X leads across Y companies via web research. No credits consumed."

### Step 7: Next Steps

Offer these follow-up actions:
1. **Deep-dive a company** — "Want me to run a full Prep and Plan on any of these?" → chains to prep-and-plan
2. **Draft outreach** — "Want personalized outreach for any of these leads?" → chains to hearst-outreach-composer
3. **Export** — "Want this as a CSV you can import into your CRM or outreach tool?"
4. **Refine** — "Want me to adjust the criteria and find more?"
5. **Expand** — "Want me to find additional contacts at any of these companies?"

## Trade-offs vs. Paid Tools

Be transparent with the user:
- Email patterns are guesses, not verified (Apollo verifies). Suggest the user validate with a tool like Hunter.io or by checking LinkedIn
- Phone numbers are not available through web search
- Volume is lower (10-15 solid leads vs. Apollo's 50+) but research depth per lead is higher
- No credits consumed, no vendor dependency

## Important Rules
- Default context: the user works for Hearst Media
- Be honest about confidence levels — if a firmographic is uncertain, say "estimated"
- Don't fabricate contact details — only report what you actually find
- If a search returns weak results for a particular company, skip it and find a better one rather than padding the list
