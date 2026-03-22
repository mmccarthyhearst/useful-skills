---
name: prep-and-plan
description: "Pre-meeting business research and lead enrichment. Use this skill whenever the user wants to research a company before a sales call, enrich a lead or prospect, prepare for a discovery meeting, audit a business's digital presence, or understand a prospect's pain points. Triggers on: 'research [company]', 'prep me for [meeting]', 'look up [business URL]', 'enrich [name/company]', 'what should I know about [company]', 'prep and plan', 'pre-meeting research', 'business audit', 'digital presence check', or any request to understand a prospect before outreach. This replaces the need for paid enrichment tools like Apollo by using web search and LLM analysis."
---

# Prep and Plan

Turn a company name or URL into a full business intelligence brief with DISC-profiled discovery questions — no paid tools required.

## What This Skill Does

Given a business URL, company name, or prospect identifier, this skill produces:
1. A comprehensive business intelligence brief (services, locations, customers, digital presence)
2. Industry insights with opportunities and challenges
3. Pain-point analysis with potential impact
4. An assumed DISC personality profile for the primary contact
5. 10 DISC-adapted open-ended discovery questions
6. Optional BIA Five Building Blocks questions for deeper discovery

This is the free replacement for Apollo's `enrich-lead` skill, supercharged with the full Prep and Plan research methodology.

## Workflow

### Step 1: Gather Input
Ask the user for one or more of:
- A business URL (preferred — enables the deepest research)
- A company name
- A contact name + company
- A LinkedIn URL

Then ask: "Upload any additional data you'd like analyzed and merged (PDFs, CSVs, web screenshots all supported)."

### Step 2: Web Research Battery
Run these web searches in parallel using WebSearch:
1. `[company name] site overview services products`
2. `[company name] locations offices`
3. `[company name] reviews Yelp Google`
4. `[company name] leadership team executives`
5. `[company name] news funding recent announcements`
6. `[company name] hiring jobs open roles` (growth signals)
7. `site:[domain] newsletter signup OR email signup` (e-newsletter check)

If a specific contact was provided, also search:
8. `[contact name] [company] LinkedIn`
9. `[contact name] [company] title role`

Use WebFetch on the business URL itself to pull the homepage content.

### Step 3: Produce the Business Intelligence Brief

Answer these questions under independent headers. Be specific and data-driven — avoid generic statements.

**Core Business Profile**
- What are their core services/products?
- Do they have multiple locations?
- Describe their best customer
- How far geographically will they likely get customers from?
- What are their peak business months?

**Digital Presence Audit**
- Is their website secure (HTTPS) and optimized for mobile viewing?
- How do they rank in Google searches for their key terms?
- Do they have video content?
- Do they have e-commerce?
- Do they have an e-newsletter?
- How are their online reviews? (Star rating, volume, recency)

**Industry & Pain Points**
- Two in-depth industry insights highlighting opportunities or challenges
- Three pain-point insights with potential impact
- Top 3 digital advertising tactics that lead to customers contacting businesses like them

**Advertising Benchmark**
- What percentage of sales should they be spending on advertising?

**Contact Card** (if a specific person was researched)
- Name, title, LinkedIn URL
- Company firmographics (estimated revenue, employee count, HQ location, funding)
- Email pattern guess (firstname@domain.com, first.last@domain.com, etc.)

### Step 4: DISC Profile Assignment

Based on the primary contact's role, industry, and any behavioral signals from their online presence, assign a DISC personality profile. Justify your reasoning.

Read the shared DISC framework for reference:
→ `../_shared/references/disc-framework.md`

### Step 5: Discovery Questions

Generate 10 open-ended discovery questions that:
- Account for the assumed DISC personality style
- Are presented in a communication style that resonates with that profile
- Cover business understanding, digital presence, and growth opportunities
- Follow the question rules in the discovery framework

Read the discovery questions framework for reference:
→ `../_shared/references/discovery-questions.md`

### Step 6: BIA Building Blocks (Optional)

Ask the user: **"Would you like open-ended questions for the five BIA building blocks?"**

If yes, generate questions across: Brand, Intelligence, Audience, Infrastructure, Accountability — adapted to the DISC profile and the specific business context discovered.

### Step 7: Merge Additional Data (if uploaded)

If the user uploaded PDFs, CSVs, or screenshots:
1. Analyze each source independently
2. Merge with web research findings
3. Highlight major commonalities and additional key takeaways
4. Focus on aligning to specific areas of opportunity and challenge

Ask: "Would you like 10 thought-provoking open-ended questions that relate to this merged information?"

### Step 8: Deep Mode (Optional)

If the rep says **"deep mode"**, **"full analysis"**, or **"strategic planner"**, expand the brief with these additional sections:

**Industry Trends Table**
| Trend | Impact on This Business | Opportunity |
|-------|------------------------|-------------|
| [Trend 1] | [How it affects them] | [What to pitch] |
| [Trend 2] | ... | ... |

**Customer Travel Distance**
- How far their target customer will typically travel for this service/product
- Implications for geographic targeting

**SWOT Analysis**
| Strengths | Weaknesses |
|-----------|------------|
| [Based on research] | [Based on research] |
| **Opportunities** | **Threats** |
| [Based on research] | [Based on research] |

**Sales Cycle & Customer Value**
| Metric | Estimate |
|--------|----------|
| Typical sales cycle length | X days/weeks |
| Peak months | [Months] |
| Average customer value | $X |
| Estimated repeat rate | X% |

**Recommended Advertising Budget**
- Suggested budget based on industry standards (% of revenue)
- Top 5 digital advertising strategies for their category
- Estimated digital media spend allocation

**Five Open-Ended Questions for the Rep**
Generate 5 additional questions specifically designed to uncover budget, timeline, and decision-making authority.

Cite at least 4 different sources used in the deep analysis.

### Step 9: Follow-Up Prompts

Conclude every response with 5 relevant follow-up prompts as a numbered list, such as:
1. "Want me to draft outreach to this contact?" → chains to Hearst Outreach Composer
2. "Want me to find more decision-makers at this company?" → chains to Free Prospect
3. "Want a deeper competitive analysis of their market?"
4. "Want me to build a trend forecast for their industry?" → chains to Trend Analyzer
5. "Want me to prep talking points for a specific meeting date?"
6. "Want a buyer persona profile for this contact?" → chains to Persona Vision

## Important Rules
- Never talk about sustainability unless the user specifically asks
- Be forward-looking and opportunity-focused
- When information is unavailable, make clearly stated reasonable assumptions and proceed
- Default context: the user works for Hearst Media, providing advertising, marketing, and media solutions
- Always separate answers under independent headers for scannability
