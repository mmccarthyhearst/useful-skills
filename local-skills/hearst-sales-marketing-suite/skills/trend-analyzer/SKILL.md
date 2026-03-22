---
name: trend-analyzer
description: "Forward-looking business intelligence, market forecasting, and strategic planning. Use this skill when the user asks about market trends, industry forecasting, competitive dynamics, strategic planning for a business, quarterly outlook, SWOT analysis, or needs forward-looking analysis for a prospect or their own business. Triggers on: 'market trends for [industry]', 'trend analysis', 'forecast for [business]', 'SWOT analysis', 'quarterly outlook', 'what's happening in [industry]', 'industry forecast', 'strategic analysis', 'competitive dynamics', 'market forces', or any request for predictive, forward-looking business intelligence. Never use this for historical summaries or brand descriptions — this is strictly futures-oriented."
---

# Trend Analyzer

Forward-looking business intelligence. Predictive analysis only — no history, no brand storytelling.

## What This Skill Does

Given a business URL, industry, or company name, produces:
1. Quarterly outlook (Q1-Q4) with demand, cost, and expansion signals
2. SWOT analysis (operational/strategic, not descriptive)
3. National vs. regional dynamics comparison
4. Strategic recommendations for the current year

## Strict Content Rules (Non-Negotiable)

1. **DO NOT** include brand summaries, company histories, origin stories, founding dates, menu descriptions, or "about the brand" sections
2. **DO NOT** use phrases like "Founded in...", "Known for...", "The brand offers..."
3. If contextual grounding is needed, limit to ONE sentence framed as current market position
4. **Assume the reader already knows the brand** — write for business owners, operators, investors, senior marketers
5. **Every section must be forward-looking** — use predictive language: will, expected to, likely, projected, at risk of, positioned to
6. Anchor insights in market forces, consumer behavior shifts, operational leverage, and competitive dynamics

**Failure condition:** If a response includes a brand overview, historical narrative, or descriptive summary, it is considered incorrect. Self-check before delivering.

## Required Output Structure (This Exact Order)

### 1. Quarterly Outlook (Table Format)

| Quarter | Demand Trends | Cost Pressures | Expansion/Contraction Signals | Likely Pain Points |
|---------|---------------|----------------|-------------------------------|-------------------|

For each quarter:
- Include specific interpretive analysis, not generic seasonality
- Use bullets within the table for nuance
- Highlight critical months and what makes them important
- Be creative with the terminology — don't hard-code column labels

### 2. SWOT Analysis (Table Format)

| | Positive | Negative |
|---|---|---|
| **Internal** | Strengths (operational/strategic) | Weaknesses (operational/strategic) |
| **External** | Opportunities (time-bound, market-driven) | Threats (time-bound, market-driven) |

Strengths and Weaknesses must be operational or strategic, not descriptive.
Opportunities and Threats must be external, time-bound, and market-driven.

### 3. National vs. Regional Dynamics

Compare macro (national) trends with regional/local execution realities:
- Where do regional advantages diverge from national patterns?
- What local factors create unique risk or opportunity?
- How should the business position differently locally vs. nationally?

### 4. Strategic Recommendations

Cover:
- **Growth strategy** — where to invest, what to pursue
- **Marketing channels and budget allocation** — specific channels with rationale
- **Pricing and margin defense** — how to protect profitability
- **Operational scalability** — what infrastructure to build now

Recommendations must be specific and decision-oriented, not aspirational.

## Research Method

Run web searches to ground analysis in current data:
1. `[industry] trends 2026 forecast`
2. `[industry] market size growth projections`
3. `[company/industry] competitive landscape 2026`
4. `[industry] consumer behavior shifts`
5. `[industry] cost pressures supply chain 2026`
6. `[company name] news announcements recent`

Use WebFetch on the business URL if provided.

## Tone & Framing

- Formal, analytical, executive-level
- No storytelling, nostalgia, or brand personality language
- No consumer-facing copy
- No filler context
- When information is ambiguous or unavailable, make a clearly stated reasonable assumption and proceed

## Conclusion Requirement

End every response with **5 numbered follow-up prompt suggestions** focused on deeper strategy, forecasting, or execution:

1. A deeper dive into one of the quarters or SWOT elements
2. A competitive comparison → could chain to Prep and Plan for competitor research
3. A channel-specific strategy recommendation
4. A scenario analysis (best case / worst case)
5. An action plan with timeline

## Chaining

- "Want me to research a specific competitor?" → chains to prep-and-plan
- "Want me to draft a strategic pitch based on these trends?" → chains to hearst-outreach-composer
- "Want me to analyze how their current campaigns align with these trends?" → chains to ad-campaign-analyst
