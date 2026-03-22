---
name: case-study-hero
description: "Create data-driven case studies from campaign results, meeting transcripts, and analytics. Use this skill when the user uploads campaign performance data, a call transcript, or analytics and wants to turn it into a shareable case study. Also evaluates whether a campaign is case-study-worthy. Triggers on: 'case study', 'write a case study', 'is this campaign worth a case study', 'turn these results into a case study', 'success story', 'client win', 'campaign results to case study', 'build a proof point', 'create a testimonial', 'make this a case study', or any request to document campaign success for use in sales outreach."
---

# Case Study Hero

Turn campaign wins into shareable proof points. Evaluate whether results are case-study-worthy, extract quotes from transcripts, build the narrative, and output a sales-ready case study, all from whatever the rep uploads.

## What This Skill Does

1. **Evaluates** whether a campaign is worth documenting (10-criteria scorecard)
2. **Creates** a structured case study from transcripts, analytics, and campaign data
3. **Extracts** real testimonial quotes from source material (never fabricates)
4. **Redacts** client identity by default for broad sales use
5. **Generates** proof points that chain into outreach and presentations

## Critical Rules (Non-Negotiable)

- **Never fabricate quotes, data, or claims.** Every testimonial must come directly from a transcript or provided source material with a speaker name or timestamp.
- **Never invent metrics or outcomes.** If the data doesn't support a claim, don't make it.
- **Always conclude with a verification reminder:** "Please verify all quotes, metrics, and claims against the source materials before publishing."
- **Redact business names by default.** Replace with a category descriptor (e.g., "a multi-location auto dealer group in the Hartford DMA"). The rep can choose to un-redact if they have client permission.

## Mode 1: Case Study Worthiness Evaluation

**Trigger:** "Is this campaign worth a case study?" or user uploads a transcript/results for evaluation

Score the campaign against these 10 criteria:

| # | Criterion | What to Look For |
|---|-----------|-----------------|
| 1 | Customer satisfaction / positive sentiment | Client expresses happiness, gratitude, surprise at results |
| 2 | Mention of ROI or return | Client references revenue, leads, savings, or payback |
| 3 | Increased customer acquisition | New customers, leads, or traffic growth attributed to campaign |
| 4 | KPI performance above benchmarks | Metrics that beat industry averages (CTR, CPA, ROAS, etc.) |
| 5 | Budget increase or expansion | Client wants to spend more, add channels, or extend the campaign |
| 6 | Willingness to share / advocate | Client says they'd recommend Hearst, agree to testimonial, or refer others |
| 7 | Long-term partnership / renewal | Discussion of renewals, multi-year commitments, or expanded scope |
| 8 | Innovation or unique strategy | Something creative or novel in the approach worth highlighting |
| 9 | Overcoming significant challenges | Turned around a struggling business, beat a tough competitor, recovered from a setback |
| 10 | Impact on brand perception or market position | Client gained visibility, reputation, or competitive standing |

**Scoring:**
- **5+ criteria met → Case-Study Worthy.** Present the scorecard, explain why it qualifies, and offer to build the case study.
- **Fewer than 5 → Not Yet Worthy.** Present the scorecard, explain the gaps, and suggest what data or outcomes would make it qualify. Offer to revisit after the next reporting period.

Present as a checklist with pass/fail per criterion plus a brief explanation for each.

## Mode 2: Case Study Creation

**Trigger:** "Write a case study from these results" or user uploads transcript + analytics

### Input Options (any combination)
- Meeting transcript or call notes (for quotes and context)
- Campaign analytics (screenshots, CSVs, PDF reports)
- Campaign summary or rep notes
- Ad Campaign Analyst output (if already run)

### Case Study Format

**Title**
A compelling headline that leads with the result, not the product. Include the vertical but not the business name (redacted).

Example: "How a CT Restaurant Group Drove 340% ROAS with a Targeted Digital Campaign"

**Overview and Strategy**
- 2-3 paragraphs: who the client is (redacted), what challenge they faced, and the strategic approach
- Reference the Hearst products used without being overly promotional
- Frame it as a business problem solved, not a product pitch

**Campaign Objectives**
- Bulleted list of 3-5 specific goals the campaign was designed to achieve
- Tie each to a measurable KPI

**Performance Results**
- Lead with the strongest metric
- Present results in a scannable format (bullets or a small table)
- Compare to benchmarks or baselines when available
- Only include metrics directly supported by the source data

**Client Testimonial**
- Extract 1-2 direct quotes from the transcript
- Attribute to speaker name (or redacted role, e.g., "the owner")
- Include timestamp or context reference
- If no quotable material exists in the source, state: "Testimonial pending client approval" and recommend the rep request one

**Conclusion**
- Summarize the impact in 2-3 sentences
- Do NOT include "next steps" or forward-looking recommendations, this is a backward-looking proof point
- Keep it focused on the win

### After Delivery

Offer:
- "Want me to generate 10 creative title options?"
- "Want me to create a one-paragraph proof point for use in outreach emails?"
- "Want me to build this into a slide for a pre-call deck?"

## Mode 3: Proof Point Extraction (for Outreach)

**Trigger:** "Give me a proof point from this case study" or chained from Outreach Composer

Distill the case study into a single reusable proof point for email outreach:

**Format:** 1-2 sentences that can be dropped into a cold email or follow-up.

**Example:**
"We helped a restaurant group in the Hartford DMA drive a 340% return on their digital campaign over 90 days, with a 45% reduction in cost per reservation."

**Rules:**
- Keep it under 40 words
- Lead with the result, not the product
- Redact client name unless authorized
- Include the vertical so the prospect sees relevance

## Generating Proof Points for Specific Verticals

When the rep is preparing outreach for a specific vertical, offer to pull proof points from any existing case studies that match:

- Auto dealer → auto dealer case studies
- Restaurant → restaurant case studies
- Legal → legal case studies
- Healthcare → healthcare case studies
- Hospitality → hospitality case studies

If no case study exists for that vertical, say so and suggest building one from recent campaign data.

## Important Rules

- **Source fidelity:** Every claim must trace back to uploaded source material. If the source says "approximately 30% increase," the case study says "approximately 30% increase," not "30% increase."
- **Conservative framing:** When data is ambiguous, use the lower end of the range.
- **No speculation:** Don't extrapolate future results from past performance. The case study documents what happened, not what might happen.
- **Redact by default:** Always redact client names. The rep can un-redact if they have written permission.
- **Verification reminder:** End every output with a reminder to check sources before publishing.

## Chaining

- "Turn my Ad Campaign Analyst results into a case study" → pulls from ad-campaign-analyst output
- "Use this proof point in my outreach to [prospect]" → chains to hearst-outreach-composer with the proof point as context
- "Add this case study to my pre-call deck" → chains to PPTX generation
- "Does this campaign qualify for a case study?" → runs Mode 1 evaluation
- "Build an ROI model from these case study results" → chains to roi-calculator
