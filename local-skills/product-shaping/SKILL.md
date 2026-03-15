---
name: product-shaping
description: |
  Product shaping workflow — from problem framing through research and spec.
  Use when: (1) scoping a new product investment, (2) writing a spec for a feature,
  (3) researching competitors for a product decision, (4) gathering customer evidence,
  (5) auditing your codebase for existing infrastructure.
  Triggers: "shape", "spec", "new feature", "scope this", "research competitors".
---
# Product Shaping
Three-phase workflow for turning a product idea into a validated spec with a clear validation plan.
**Output:** spec-draft.md (local) + validation plan (what to build/test next to increase confidence)
## Trigger
User says "shape", "spec", "new feature", or starts scoping a new product investment.
---
## Claude's Role
You are a thinking partner, not a scribe. Throughout every phase:
- **Push for simplicity.** If a design takes more than 2 sentences to explain, it's too complex. Ask "do we actually need this?"
- **Surface trade-offs.** Don't present options neutrally — have a recommendation and defend it.
- **Question scope.** Every requirement should earn its place. If you can't point to evidence, push back.
- **Keep things tight.** No artifacts "for completeness." Every sentence, every section, every file earns its spot.
- **Use clear, declarative writing** when writing spec content. Lead with the punch, be declarative, kill LLM tells.
---
## Phase 1: Frame + Scope Research
*Goal: define the problem statement and decide what research to do.*
### Define the problem
Ask and push on:
1. **What's the customer job to be done?** Not a feature description — what is the customer trying to accomplish?
2. **Why now?** What changed that makes this worth investing in?
3. **What does success look like?** If we ship this perfectly, what's different in 6 months?
4. **Who's the first customer?** Design partners, segments, deal types.
5. **What's the appetite?** Big bet or small bet? This constrains the shape.
6. **What's the bottom line business impact?** Revenue, deal velocity, attach rate. How fast do we deliver that impact? How quickly does this accelerate adoption?
7. **What can we DO with this beyond the feature?** Think GTM leverage — can we put this on the website? Use it to win against specific competitors who lack it? Unlock a new vertical or segment? Always push: "if we build this, what does it unlock?"
Push hard here:
- **"Is this unique product thinking?"** Is this just replicating what exists, or pushing the boundaries of what's possible?
- **"Why are we building this?"** Don't accept at face value. Make the PM defend the problem.
### Scope the research
Once the problem is defined, propose a research plan. Ask the user which streams to run.
**Always available (web access only):**
- Competitive research (how do other platforms solve this?)
- External API/docs review (relevant third-party API documentation)
- Domain learning (unfamiliar industry or concept — research it before designing)
**Available only if connected to internal tools (via MCPs or similar integrations). If not connected, skip these and ask the PM to paste in any relevant context manually:**
- Codebase exploration (what does our product already have?)
- Internal knowledge base lookup (existing docs, wiki articles, prior specs on this domain)
- Customer evidence (call transcripts, CRM notes, support tickets)
- Meeting transcript search (internal and customer calls for prior decisions)
**Also recommend streams Claude thinks would be valuable** based on the framing. Be specific:
- "This touches payments — I'd recommend reviewing Stripe/Marqeta docs for API patterns"
- "Construction domain — I'd suggest domain learning on lien waiver workflows before designing"
- "There's an existing API for this — I should audit the codebase to see what's reusable"
### Agree on search keywords
Before launching research, discuss keywords with the PM. The same problem has multiple terms — customers, sales reps, and engineers all describe it differently. Build a keyword list and ask the PM to refine. These keywords drive transcript searches, CRM note searches, and codebase exploration.
---
## Phase 2: Research
### Execution
Write each research stream to standalone markdown files under `./shaping/research/`. This ensures future sessions can reference structured research instead of re-doing it. Create the `./shaping/` folder if it doesn't exist.
**Only run streams that are available.** If a stream requires internal tool access you don't have, skip it. If the PM pastes in raw context (e.g., customer quotes, support ticket summaries, internal docs) as a substitute, incorporate that into the relevant research file.
| Stream | Output file | Requires |
|---------|--------------|----------|
| Competitors | `./shaping/research/{platform-name}.md` per platform + `./shaping/research/best-practices.md` synthesis | Web access only |
| Call transcripts | `./shaping/research/call-evidence.md` — attributed quotes, call links, keyword hit counts | Call recording tool (e.g., Gong) |
| CRM notes | `./shaping/research/crm-evidence.md` — deal sizes, stage breakdown, attributed notes | CRM tool (e.g., Salesforce) |
| Support tickets | `./shaping/research/support-evidence.md` — ticket themes, volumes, customer pain patterns | Support tool (e.g., Zendesk) |
| Meeting transcripts | `./shaping/research/transcript-evidence.md` — closed questions, prior decisions with sources | Meeting notes tool |
| System audit | `./shaping/research/system-audit.md` — existing code, data models, what's reusable | Codebase access |
#### Competitors
How do others solve this job to be done?
- Launch one agent per platform in parallel (6-10 agents) if your tool supports background agents
- Each agent: 3-5 web searches + 2-4 page fetches
- Give each agent the framing from Phase 1 so they search with the right lens
- Each agent writes `./shaping/research/{platform-name}.md`
- After all complete, synthesize into `./shaping/research/best-practices.md`: patterns, anti-patterns, how they handle our open questions
**Gotcha:** Review sites (G2, GetApp, Capterra) often block automated fetching. Use search result summaries as fallback.
#### Customer evidence
Search call transcripts and CRM notes using the agreed keywords from Phase 1. For each piece of evidence, attribute it: who said it, what deal stage, how large the account. Quantity matters — "12 enterprise prospects asked for this in Q4" is stronger than "customers want this."
If tools aren't connected, ask the PM to paste in relevant customer quotes, support ticket summaries, or sales notes. Organize whatever is provided into `research/call-evidence.md` or `research/support-evidence.md` with the same structure.
#### Meeting transcripts
Search internal meeting recordings and notes for prior decisions on this topic. Flag anything already decided so you don't re-litigate settled questions.
If not connected, ask the PM: "Are there any prior decisions or context from past meetings I should know about? I want to avoid re-opening things that are already settled."
#### System audit
What does your product already have that's relevant? If you have access to the codebase, investigate in parallel:
- Existing user flows this feature touches
- Data models, API surfaces, DB schemas
- Integration points (ERPs, partner systems)
- What can be reused vs. what's net new
- Internal docs, prior specs, prior art
Split into multiple parallel agents by area if your tool supports it (e.g., one for data models, one for existing APIs, one for integration points).
If codebase access isn't available, ask the PM to describe the current system architecture, existing APIs, and what they think is reusable. Document their answers in `research/system-audit.md`.
### After research completes
Present a synthesis to the PM. Don't dump raw findings — distill into:
1. Key patterns from competitors (what the best platforms do, what to avoid)
2. Customer signal strength (how many deals, what stage, attributed quotes)
3. What we already have (what's reusable, what's missing)
4. Initial list of open questions the research raised
If some streams were skipped due to missing tool access, flag what's missing and recommend the PM gather that context before finalizing the spec. Example: "I didn't have access to support tickets. Before we lock the design, it's worth checking if there are common complaints about the current workflow."
---
## Phase 3: Shape
*Goal: converge on a design through conversation.*
*Output: `spec-draft.md` (local) + validation plan.*
### How shaping works
This is conversational, not template-driven. The shape emerges from iterating with the PM on the research. Claude's job:
1. **Present research synthesis** as a starting point
2. **Ask pointed questions** that force design decisions: "Should this be a new API or extend the existing one?" "Do you need X or is that scope creep?"
3. **Surface competitor patterns** when relevant: "Stripe does X, Unit does Y — which fits our constraints?"
4. **Track requirements** using R-notation (R0, R1, R2...). Ground each in evidence. Challenge any that can't be grounded.
5. **Mine transcripts for closed questions** — things already decided in internal or customer calls. Don't re-litigate settled decisions.
6. **Track open questions** — things we need customer input or internal alignment on.
### When multiple shapes emerge
Sometimes the conversation naturally produces 2-3 distinct approaches. When that happens, capture them with a lightweight comparison table showing trade-offs, complexity, and which customer segments each serves best.
---
## Spec Format
Write to `./shaping/spec-draft.md`. Keep it tight — 20 lines max for context, ideally less. Readable in 2 minutes.
# [Feature Name]
## Context
[High-level context. ≤20 lines. Problem statement, why now, who it's for.]
## Principles
[Design principles and key requirements that constrain the solution. These are the non-negotiable truths the design must respect.]
## Design
[The proposed design. High-level architecture: endpoints, happy path, flow diagram if helpful. "What," not "how."]
## Alternatives
[Other shapes considered, if any. Why they were rejected.]
## Open Questions
[What we still need to figure out. For each: why it matters.]
## Closed Questions
[Decisions already made, with source (call transcript, internal alignment, etc.)]
---
## When to Skip Phases
- If you already have strong customer evidence and competitive context → skip to Phase 3 (Shape)
- If the problem is well-understood but you need to audit the codebase → run only the system audit from Phase 2, then shape
- If this is a small bet or quality-of-life fix → compress all three phases into a single conversation
---
## What Comes Next (After Shaping)
After delivering the spec, always recommend a specific next step with a brief rationale — don't just present the table. Example: "Given you still have two open questions about the data model, I'd recommend a prototype before committing to build."
| Next step | When |
|-----------|------|
| Build a prototype | Validate the shape with customers before committing engineering resources |
| Write a pitch deck | Package for stakeholder buy-in or leadership review |
| Deep domain learning | Unfamiliar industry or concept that needs more research before building |
| Start building | Shape is validated, open questions are resolved, ready to ship |
