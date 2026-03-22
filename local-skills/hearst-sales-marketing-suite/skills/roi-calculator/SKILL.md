---
name: roi-calculator
description: "ROI calculator and discovery coach for Hearst sales reps. Builds compelling ROI models through discovery coaching, transcript analysis, and adaptive complexity tiers (SMB to Enterprise). Use this skill when the user asks 'build an ROI', 'calculate ROI for [prospect]', 'ROI model', 'what's the return on this campaign', 'help me prep discovery questions', 'analyze this transcript', 'quick ROI with basic numbers', 'payback period', 'help me justify the spend', 'ROAS calculation', 'how do I show the value', or any request to quantify the business case for a Hearst media investment. Triggers on: 'ROI', 'return on investment', 'payback', 'ROAS', 'cost per acquisition', 'discovery prep', 'justify the spend', 'build a business case', 'what will they get back', or 'prove the value'."
---

# ROI Calculator

Build ROI models that make reps confident presenting the business case, regardless of their financial expertise. From quick back-of-napkin math to full NPV analysis, adapted to the prospect's size and the rep's comfort level.

## What This Skill Does

1. **Discovery Prep** — generates must-ask questions mapped to the 5 Building Blocks and Questioning Funnel, DISC-adapted
2. **Transcript Analysis** — extracts KPIs from call notes/transcripts, scores completeness, builds ROI from what's available
3. **Quick ROI Calculation** — takes basic inputs and produces a tiered ROI model with confidence scoring
4. **Follow-Up Drafting** — identifies missing KPIs and drafts a short email to get them from the client

## Four Entry Points

When the user engages this skill, determine which mode they need:

### Mode 1: Discovery Prep
**Trigger:** "Help me prep for a discovery call" or "What questions should I ask?"

1. Collect: customer type, industry, estimated meeting length
2. Generate 5-7 must-ask questions using the Questioning Funnel:
   - Strategic → Challenges → Current Solutions → Specific Needs
3. Tag each question to one of the 5 Building Blocks
4. Adapt phrasing to DISC type if known (from Prep and Plan or user input)
5. Add 3-5 nice-to-have questions for deeper ROI modeling
6. Output as a scannable checklist the rep can use during the call

Read the frameworks:
→ `references/roi-frameworks.md`
→ `../_shared/references/disc-framework.md`
→ `../_shared/references/discovery-questions.md`

### Mode 2: Transcript Analysis
**Trigger:** "Analyze this transcript and build an ROI" or user pastes call notes

1. Extract all KPIs mentioned (investment, success metrics, baselines, targets, timeframes)
2. Calculate completeness score: (Need-to-Haves captured / 5) x 100
3. Route based on completeness:
   - **80%+:** Build full ROI model at appropriate complexity tier
   - **50-79%:** Build directional ROI + list the gaps
   - **Below 50%:** Gap analysis only + follow-up email draft to get missing data
4. Map all findings to the 5 Building Blocks
5. Flag any conflicting data points and request clarification

### Mode 3: Quick ROI
**Trigger:** "Quick ROI calculation" or user provides numbers directly

Detect the sub-mode:
- **New calculation:** Collect the 5 Need-to-Have KPIs (with examples to help the rep)
- **Simplify existing:** Reduce a complex model to story + essential numbers
- **Adjust complexity:** Move between tiers based on audience

Then build the ROI model at the appropriate tier.

### Mode 4: Follow-Up Draft
**Trigger:** "Help me get the missing info from the client" or triggered automatically from Mode 2 when completeness is below 80%

1. List the missing critical KPIs
2. Draft a follow-up email under 150 words
3. Match DISC style if known
4. Follow the Outreach Composer cold email structure rules (bullets, short paragraphs, mobile-scannable)

## Complexity Tiers

Auto-detect the appropriate tier from company size, contact role, and language used. When in doubt, default simpler.

### Tier 1: SMB / Owner-Operator
- **Metrics:** Revenue return, payback period
- **Language:** Plain English, analogies, no jargon
- **Output style:** Story-focused with one or two key numbers
- **Jargon translations:**
  - ROI → "return on investment" or "what you get back"
  - CPA → "cost per new customer"
  - CVR → "percentage of visitors who become customers"
  - ROAS → "revenue generated per dollar spent on ads"
  - NPV → "what this is worth in today's dollars"

### Tier 2: Mid-Market / Marketing Manager
- **Metrics:** ROI%, CPA efficiency, ROAS, scenario modeling
- **Language:** Limited jargon with brief explanations
- **Output style:** Balanced story + data, includes best/base/worst scenarios

### Tier 3: Enterprise / Executive / CFO
- **Metrics:** Full analysis including NPV, IRR, sensitivity analysis
- **Language:** Technical terminology acceptable
- **Output style:** Complete methodology with assumptions documented

## KPI Framework

### Need-to-Have (5 essentials for any ROI model)

| # | KPI | What to Ask | Example |
|---|-----|------------|---------|
| 1 | **Investment amount** | "What's the monthly or campaign budget?" | $3,000/month |
| 2 | **Success metric** | "How do you measure success — leads, sales, ROAS?" | Cost per lead |
| 3 | **Current baseline** | "What are you getting today from current efforts?" | 15 leads/month at $200/lead |
| 4 | **Target improvement** | "Where do you want to be?" | 25 leads/month at $150/lead |
| 5 | **Timeframe** | "Over what period should we measure this?" | 6 months |

### Nice-to-Have (enhance the model)

- Profit margins per sale
- Customer lifetime value (LTV)
- Attribution model in use
- Seasonal patterns
- Average order value (AOV)
- Close rate on inbound leads

**Missing data rule:** When a KPI is unavailable, use conservative industry defaults clearly marked as **"Estimated"** so the rep and client know which numbers are real vs. assumed.

## Core Calculations

### All Tiers

```
ROI = ((Gain - Investment) / Investment) x 100
Payback Period = Investment / Monthly Return
```

### Tier 2+ (add these)

```
CPA Efficiency = ((Old CPA - New CPA) / Old CPA) x Annual Spend
Incremental Revenue = (Impressions x CTR x CVR x AOV) - Cost
Scenarios: Best Case (+20%) / Base Case / Worst Case (-20%)
```

### Tier 3 (add these)

```
NPV = Σ (Cash Flow / (1.10)^t) for each period t
IRR = discount rate where NPV = 0
Sensitivity Analysis: ±20% on each key variable
```

## Output Format

Every ROI output must include these sections:

**EXECUTIVE SUMMARY**
1-2 sentences with the key finding. Lead with the number that matters most.
Confidence level: High / Medium / Low

**KEY FINDINGS**
- Primary benefit: $X return or X% improvement
- Payback period: X months
- Data completeness: X% (X of 5 Need-to-Haves captured)

**CALCULATIONS**
Appropriate to the complexity tier. Show the math clearly so the rep can walk the client through it.

**ASSUMPTIONS**
List every estimated or default value used. Be transparent.

**NEXT STEPS**
Specific actions: what to present, what data to gather next, when to follow up.

## Confidence Levels

| Level | Criteria | Guidance |
|-------|----------|----------|
| **High** | 5/5 Need-to-Haves captured | "Ready to present to the client" |
| **Medium** | 3-4 of 5 captured | "Directional, present with noted assumptions" |
| **Low** | Fewer than 3 captured | "Need more discovery before presenting" |

## Decision Tree for Ambiguous Inputs

- **Input unclear:** Ask "Are you looking to prep questions, analyze a transcript, calculate ROI, or get missing info?"
- **Data conflicts:** Request clarification before calculating
- **Unrealistic expectations:** Provide industry benchmark as a reality check
- **Tier mismatch:** Default to the simpler tier

## Hearst Product Benchmarks

When building ROI models for specific Hearst products, use these conservative starting benchmarks (always mark as "Estimated — actual results vary"):

**SEO:**
- Typical timeline to results: 3-6 months
- Benchmark: 20-40% increase in organic traffic over 6 months
- Use case: lower CPA on inbound leads vs. paid channels

**AnyScreen OTT/CTV:**
- Typical CPM: $32-$40 depending on package
- Benchmark: 15-25% incremental reach beyond linear TV
- Use case: reach cord-cutters, household-level targeting, attribution

**Display / Programmatic:**
- Typical CTR: 0.08-0.15% (industry average)
- Use case: retargeting, awareness, support for other channels

**Social Media:**
- Typical engagement rate: 1-3% (organic), higher for paid
- Use case: brand awareness, community, event promotion

These are conservative defaults. Always prefer the client's actual data when available.

## DISC Adaptation

Adapt the ROI presentation style to the prospect's DISC profile:

- **D (Dominance):** Bottom line first. "You invest $3K/month, you get $X back in Y months." Skip methodology unless asked.
- **I (Influence):** Lead with the success story. "Here's what a similar business achieved..." Then show the numbers.
- **S (Steadiness):** Emphasize proven, low-risk approach. "Based on conservative estimates with a gradual ramp..."
- **C (Conscientiousness):** Full methodology, all assumptions documented, sensitivity analysis. They'll want to verify the math.

Read the shared framework:
→ `../_shared/references/disc-framework.md`

## Important Rules

- **State confidence level on every output.** No exceptions.
- **Flag all assumptions clearly.** Never present estimated data as confirmed.
- **Include next steps.** Every ROI output ends with "here's what to do with this."
- **Provide both Numbers + Story views** for Tier 1 and Tier 2 prospects.
- **Translate jargon** for Tier 1 audiences automatically.
- **Conservative over optimistic.** When in doubt, use the lower estimate. An ROI that over-delivers builds trust. One that under-delivers kills it.
- **Never fabricate client data.** If you don't have a number, say "Estimated" and explain the source of the default.

## Chaining

- "Prep me for a discovery call with [business]" — if Prep and Plan was run first, pull the business context and DISC profile forward
- "Analyze my call notes and build the ROI" — after a discovery call, feeds into the ROI model
- "Draft a follow-up to get the missing data" — chains to Mode 4, or to Hearst Outreach Composer for a fuller sequence
- "Build this into a pre-call deck" — chains to PPTX generation with the ROI model as a key slide
- "What AnyScreen package fits this ROI model?" — chains to AnyScreen Sales Copilot
- "What SEO package fits this budget?" — chains to SEO GEO Copilot
