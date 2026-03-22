# How to Add This Plugin to the useful-skills Repo

Step-by-step guide for contributing the Hearst Sales & Marketing Suite as a local skill collection.

## Prerequisites

- Git installed and configured
- Access to the `octo-source/useful-skills` private repo
- GitHub CLI (`gh`) installed (optional but helpful for creating the PR)

## Step 1: Clone the Repo

If you haven't already:

```bash
git clone --recurse-submodules git@github.com:octo-source/useful-skills.git
cd useful-skills
```

If you already have it cloned:

```bash
cd useful-skills
git pull origin main
git submodule update --init --recursive
```

## Step 2: Create a Feature Branch

```bash
git checkout -b add-hearst-sales-marketing-suite
```

## Step 3: Copy the Clean Export

Copy the contents of this export folder into the repo's `local-skills/` directory:

```bash
# From the repo root
cp -r /path/to/this/export-folder local-skills/hearst-sales-marketing-suite
```

Your repo should now look like:

```
useful-skills/
├── local-skills/
│   ├── product-shaping/          # existing
│   └── hearst-sales-marketing-suite/
│       ├── README.md
│       ├── .gitignore
│       └── skills/
│           ├── _shared/
│           ├── ad-campaign-analyst/
│           ├── ad-creative-auditor/
│           ├── anyscreen-sales-copilot/
│           ├── call-block-planner/
│           ├── case-study-hero/
│           ├── closing-coach/
│           ├── creative-briefs/
│           ├── dawn-patrol/
│           ├── free-prospect/
│           ├── gap-to-goal/
│           ├── hearst-outreach-composer/
│           ├── persona-vision/
│           ├── prep-and-plan/
│           ├── roi-calculator/
│           ├── sales-coach/
│           ├── sales-simulator/
│           ├── seo-geo-copilot/
│           ├── trend-analyzer/
│           └── video-ad-intel/
├── ...other submodules and files...
```

## Step 4: Update the Repo's Root README

Open the root `README.md` and add the suite to the **Local Skills** section. Find the table that currently lists `product-shaping` and add this row:

```markdown
| __hearst-sales-marketing-suite__ | 19-skill sales and marketing suite for Hearst reps — prospecting, call prep, discovery, campaign analysis, and closing. All skills chain together and use free web search instead of paid vendor APIs. |
```

Also add a new entry to the **Industry Verticals > Media & Journalism** section:

```markdown
* __hearst-sales-marketing-suite__ (local) — 19 chained sales and marketing skills for Hearst Newspapers reps covering the full deal lifecycle
```

## Step 5: Verify Before Committing

Run through this checklist:

- [ ] All 19 skill folders present under `local-skills/hearst-sales-marketing-suite/skills/`
- [ ] `_shared/references/` contains `disc-framework.md` and `discovery-questions.md`
- [ ] Dawn Patrol has only `_template.json` in rep-configs (no personal configs)
- [ ] Dawn Patrol output folder has only `.gitkeep` (no generated HTML briefings)
- [ ] `.gitignore` is in place
- [ ] Root README updated with the new entry
- [ ] No `.claude-plugin/` or `.mcpb-cache/` directories included

## Step 6: Stage, Commit, and Push

```bash
# Stage the new skill folder and the updated README
git add local-skills/hearst-sales-marketing-suite
git add README.md

# Commit
git commit -m "Add hearst-sales-marketing-suite: 19-skill local sales & marketing collection

Adds a 19-skill suite for Hearst Newspapers sales reps covering the full
deal lifecycle from lead discovery through closing and performance analysis.
Organized into six workflow sequences: Prospecting & Lead Discovery,
Call Prep & Practice, Discovery & Deal Progression, Campaign & Creative,
Market Intelligence, and Performance & Forecasting. All skills chain
together and use free web search instead of paid vendor APIs."

# Push the branch
git push -u origin add-hearst-sales-marketing-suite
```

## Step 7: Open the Pull Request

Using GitHub CLI:

```bash
gh pr create \
  --title "Add hearst-sales-marketing-suite local skill collection" \
  --body "$(cat <<'EOF'
## Summary

- Adds 19 chained sales & marketing skills for Hearst Newspapers reps to `local-skills/`
- Covers the full deal lifecycle: prospecting, call prep, discovery, campaign analysis, closing, and performance tracking
- All skills use free web search — no paid vendor APIs (Apollo, ZoomInfo, etc.) required
- Includes shared DISC communication and discovery question frameworks
- Dawn Patrol supports per-rep configuration via template JSON files

## Skills Added

**Prospecting & Lead Discovery:** Dawn Patrol, Video Ad Intel, Free Prospect, Prep and Plan, Persona Vision
**Call Prep & Practice:** Call Block Planner, Sales Simulator, Sales Coach
**Discovery & Deal Progression:** ROI Calculator, Closing Coach, Hearst Outreach Composer
**Campaign & Creative:** Creative Briefs, Ad Creative Auditor, SEO GEO Copilot
**Market Intelligence:** Trend Analyzer, AnyScreen Sales Copilot
**Performance & Forecasting:** Gap to Goal, Ad Campaign Analyst, Case Study Hero

## Validation

- [x] All 19 SKILL.md files have valid YAML frontmatter (name + description)
- [x] No absolute paths
- [x] No secrets, tokens, or API keys
- [x] No personal data (rep configs sanitized, only template included)
- [x] No runtime output files committed
- [x] All referenced files exist and resolve correctly
- [x] .gitignore covers generated output and personal configs

## How to Test

1. Copy any skill folder to `~/.claude/skills/` (or use the full suite)
2. Start a Claude session and try a trigger phrase (e.g., "Research acmeplumbing.com before my meeting")
3. Verify the skill activates and produces structured output

## Author

Michael McCarthy — Hearst Newspapers (michael.mccarthy@hearst.com)
EOF
"
```

Or create the PR through the GitHub web interface using the description above.

## Step 8: Notify the Repo Maintainer

Reach out to Peter Goldstein (peter.goldstein@hearst.com) via Microsoft Teams or email to let him know the PR is up for review.
