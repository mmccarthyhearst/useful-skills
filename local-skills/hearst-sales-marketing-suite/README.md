# Hearst Sales & Marketing Suite

A 19-skill collection for Hearst Newspapers sales reps covering the full deal lifecycle — from lead discovery through closing and performance analysis. Every skill uses free web search and LLM analysis instead of paid vendor APIs. All skills chain together into end-to-end workflows.

## Skills

### Prospecting & Lead Discovery

| Skill | What It Does |
|---|---|
| **Dawn Patrol** | Overnight lead discovery — runs on a schedule, delivers a triage-ready briefing by morning |
| **Video Ad Intel** | Finds businesses already spending on video ads (broadcast, YouTube, OTT/CTV, social) |
| **Free Prospect** | Describe your ICP in plain English, get a ranked lead table with DISC profiles |
| **Prep and Plan** | Pre-meeting business research and digital presence audit with DISC-profiled discovery questions |
| **Persona Vision** | Maps prospects to detailed buyer persona profiles with empathy maps and P&L pressure zones |

### Call Prep & Practice

| Skill | What It Does |
|---|---|
| **Call Block Planner** | Benefit-driven phone scripts with gatekeeper variations and data-driven call timing |
| **Sales Simulator** | Interactive role-play — Cold Call Simulator with hang-up risk, Pitch Challenge with skeptical buyer scoring |
| **Sales Coach** | Transcript evaluation across three modes: Cold Call Eval, Meeting Eval, and Flag It (red/yellow/green) |

### Discovery & Deal Progression

| Skill | What It Does |
|---|---|
| **ROI Calculator** | Builds ROI models through discovery coaching, transcript analysis, and adaptive complexity tiers |
| **Closing Coach** | Deal analysis with DISC mapping, Black Swan insights, tactical scripts, and close readiness scoring |
| **Hearst Outreach Composer** | DISC-adapted email composition with spam-safe subject lines and multi-step sequences |

### Campaign & Creative

| Skill | What It Does |
|---|---|
| **Creative Briefs** | Generates briefs with customer profile, target audience, DISC messaging, and HEX color palettes |
| **Ad Creative Auditor** | Scores ad creatives 1–10 across six criteria with actionable recommendations |
| **SEO GEO Copilot** | SEO/GEO/SEM/Reputation strategy with Hearst package pricing and content optimization mode |

### Market Intelligence

| Skill | What It Does |
|---|---|
| **Trend Analyzer** | Forward-looking business intelligence with quarterly outlooks and SWOT analysis |
| **AnyScreen Sales Copilot** | OTT/CTV consultative sales assistant with Hearst Anyscreen pricing, DMA avails, and targeting data |

### Performance & Forecasting

| Skill | What It Does |
|---|---|
| **Gap to Goal** | Revenue gap calculator with multi-step funnel analysis and team scoreboards |
| **Ad Campaign Analyst** | Campaign performance analysis with industry benchmarks and positive-spin talk-tracks |
| **Case Study Hero** | Turns campaign wins into shareable case studies with case-study-worthiness evaluation |

## Shared Components

All skills share two reference frameworks in `skills/_shared/references/`:

- **DISC Communication Framework** — Personality profiling for adapting outreach, discovery, and closing by behavioral style
- **Discovery Questions Framework** — Structured business discovery across five dimensions (People, Process, Data, Policy, Technology) plus the BIA Five Building Blocks

## Workflow Chains

The skills are designed to flow together. Typical sequences:

- **Research → Prospect → Outreach**: Prep and Plan a company → find more decision-makers with Free Prospect → draft DISC-adapted emails with Outreach Composer
- **Analyze → Recommend → Pitch**: Review campaign data with Ad Campaign Analyst → recommend SEO/OTT additions → draft the pitch email
- **Forecast → Strategize → Sell**: Run Trend Analyzer on an industry → use insights to inform Prep and Plan → close with tailored outreach
- **Discover → Qualify → Close**: Dawn Patrol finds leads overnight → Prep and Plan enriches top picks → Closing Coach builds the strategy

## How to Trigger

Just talk naturally. Examples:

- "Research acmeplumbing.com before my meeting"
- "Find VP Marketing at mid-size SaaS companies in Texas"
- "Write a follow-up email to Jane Smith at Acme Corp"
- "How does this campaign compare to benchmarks?"
- "Help me pitch OTT to a car dealership"
- "What are the SEO opportunities for this business?"
- "Give me a 2026 forecast for the restaurant industry"
- "Build an ROI model for this prospect"
- "Practice a cold call with me"
- "Score my last sales call transcript"

## Setup

### Dawn Patrol Configuration

Dawn Patrol uses per-rep configuration files. To set up your own:

1. Copy `skills/dawn-patrol/references/rep-configs/_template.json`
2. Rename it to `your-name.json`
3. Fill in your DMA, verticals, sourcing angles, and exclusions
4. Dawn Patrol will use your config automatically on scheduled runs

### Installing Individual Skills

Each skill in the `skills/` folder is self-contained. To install a single skill:

```
cp -r skills/<skill-name> ~/.claude/skills/
```

To use all skills together (recommended — they're designed to chain), copy the entire `skills/` directory.

## Dependencies

- Web search access (all skills use web search instead of paid APIs)
- No paid vendor APIs required (Apollo, ZoomInfo, etc. are not needed)

## Author

Michael McCarthy — Hearst Newspapers
