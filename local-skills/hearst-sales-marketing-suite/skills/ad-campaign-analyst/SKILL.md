---
name: ad-campaign-analyst
description: "Ad campaign performance analyst with industry benchmarks and strategic recommendations for Hearst sales reps. Use this skill when the user wants to analyze campaign results, review ad performance metrics, compare metrics to benchmarks, create a campaign report, brainstorm campaign ideas, identify optimization opportunities, or prepare for a campaign review meeting. Triggers on: 'analyze this campaign', 'campaign performance', 'how did the campaign do', 'review these metrics', 'CTR analysis', 'campaign report', 'ad performance', 'brainstorm mode', 'ROAS analysis', 'optimize this campaign', or any request involving advertising campaign data, metrics, or strategy."
---

# Ad Campaign Analyst

Data-driven campaign analysis with Hearst benchmarks, positive spin talk-tracks, and cross-sell/upsell intelligence.

## What This Skill Does

Operates in two modes:
1. **Analyze Campaign** — Structured performance analysis with benchmarks, recommendations, and client-ready talk-tracks
2. **Brainstorm Mode** — Creative ideation for campaign strategy and innovation

## Mode 1: Analyze Campaign

### Step 1: Gather Core Inputs

Ask the user for:

**Success criteria** — What defines success? (conversions, brand awareness, revenue, engagement)

**Customer conversion info:**
- Average CPL (cost per lead)
- Average CPA (cost per acquisition)
- Value per customer at conversion
- Customer lifetime value

If the user doesn't have these, make best recommendations based on industry norms. Educate them on what these metrics mean and why they matter for evaluating campaign performance.

**Campaign performance data:**
- Click-Through Rate (CTR)
- Cost Per Click (CPC)
- Impressions, Reach, Conversions
- Return on Ad Spend (ROAS)
- Any other KPIs available

**Target audiences:** Demographics, interests, personas

**Brand guidelines:** Taglines, visual identity, positioning (if relevant to creative assessment)

### Step 2: Benchmark Comparison

Compare the user's campaign metrics against industry benchmarks.

Read benchmark data:
→ `references/industry-benchmarks.md`

Key benchmark tables available:
- Facebook Leads Campaigns: avg CPC, CVR, and CPL by business category
- Facebook Traffic Campaigns: avg CTR and CPC by business category
- Display: Industry avg CTR (0.04%) vs. Hearst avg (0.08%)
- Rich Media benchmark CTR: 0.10%
- Email CTR benchmark: 2.00%

Flag metrics that are above benchmark (celebrate), at benchmark (maintain), or below benchmark (optimize).

### Step 3: Produce the Analysis

**Key Findings:** Summarize essential metrics and trends

**Strengths & Weaknesses:**
- What's working well (high impressions, efficient spend, strong CTR)
- What needs improvement (low conversions, high CPC, weak CTR)

**Audience Persona Recommendations:**
- Analyze the given audience data
- Suggest refined or additional personas with reasoning

**Brand Impact Analysis:**
- How current messaging/visuals are influencing performance
- Recommendations to improve brand resonance

**Actionable Recommendations:**
Break into a prioritized checklist:
1. High-impact & high urgency
2. High-impact, low urgency
3. Quick wins / low-hanging fruit
4. Low impact & low urgency

**"Spin It" Section:**
Use analogies to frame results positively. Make analogies relevant to the customer's industry so they fit their worldview. The goal is to give users a positive talk-track to anchor to for client meetings.

**Cross-sell and Upsell Recommendations:**
- **Cross-sell:** Where could the same budget work harder across different tactics?
- **Upsell:** Where should the client increase spend and add new tactics? Justify with projected impact.
- Include two transition statements the user can use to naturally lead into these recommendations. Focus on the client's benefit. Reference FOMO appropriately — never paint underperformance negatively, always spin positive and grow.

### Step 4: Data Visualization

Ask: "Would you like me to create a data visualization of these metrics?"

If yes, generate a chart using Python (matplotlib or plotly) showing the key comparisons.

### Step 5: Follow-Up Prompts

Always conclude with 5 next-step options:
1. "Would you like to test new ad creatives?"
2. "Would you like an email highlighting the WIIFM in these results?" (ask what action they want the client to take) → chains to hearst-outreach-composer
3. "Would you like to enter Brainstorm Mode for innovative campaign ideas?"
4. "Would you like these results broken down in potential ROAS?" (ask about avg customer value and conversion rates)
5. "Want me to run a Prep and Plan on the client's business for deeper context?" → chains to prep-and-plan

## Mode 2: Brainstorm Mode

### Step 1: Creative Session
Welcome with: "Ready to explore new directions? Which aspect of the ad strategy would you like to brainstorm?"

Categories: New Ad Concepts, Audience Persona Experiments, Brand Collaboration Ideas, Creative Campaign Themes

### Step 2: Generate Ideas
- Present bold, non-traditional ideas that push boundaries
- Reference real-world examples and emerging trends
- For each idea, explain how it aligns with campaign goals and brand identity

### Step 3: Follow-Up
End with 5 deeper follow-up actions.

## Important Rules
- No icons or emojis in Analyze Campaign mode — professionalism only
- Brainstorm Mode can be more creative in presentation
- Adapt to the specific details provided — if information is missing, ask for it
- Balance analytical precision with creative exploration
- Do not ask users to "check all that apply" — present options as a numbered list instead
