# AI Skills Collection

This is a curated library of **skills** — add-ons that give AI tools specialized knowledge and structured workflows for specific tasks — collected for use by Hearst employees and teams across the company's subsidiaries. Skills can help with drafting contracts, analyzing financial data, producing editorial content, working with health records, and much more.

## What is a skill?

A skill is a set of instructions — packaged as a plain-text `SKILL.md` file — that teaches an AI tool how to handle a particular type of work consistently. Once installed, the AI can apply a skill automatically when it's relevant, or you can invoke it by name. The `SKILL.md` format is an open standard supported by Claude (Code and Desktop), ChatGPT Enterprise, and other AI tools, so the skills in this repo are broadly compatible. Skills are community-built and open-source; this repo collects the ones most likely to be useful across Hearst's business units.

## Navigating this README

**If you know your business area**, start with the [Industry Verticals](#industry-verticals) section just below — it groups the most relevant skills by domain (Media & Journalism, Health Information Services, Financial Services, etc.) so you can quickly find what fits your team.

**If you want to browse everything**, the [Submodules](#submodules) section has the full catalog organized by functional category, with a one-line description of each skill collection.

## Installing skills

### Claude Code and Claude Desktop

Once you have this repository cloned locally, installing a skill takes one command. Copy the skill folder you want into Claude's skills directory:

```bash
# Claude Code (terminal / IDE)
cp -r <submodule-folder>/<skill-name> ~/.claude/skills/

# Claude Desktop (macOS)
cp -r <submodule-folder>/<skill-name> ~/Library/Application\ Support/Claude/skills/
```

For example, to install the `journalism` skill from the `journalism-skills` collection:

```bash
cp -r journalism-skills/journalism ~/.claude/skills/
```

Some submodules contain a single skill at their root (no subfolder needed) — for those, copy the whole submodule folder. Check each submodule's own README if you're unsure of the folder structure.

After copying, restart Claude or reload skills for the change to take effect. For the full official guide, see the [Claude skills documentation](https://docs.claude.com).

### ChatGPT Enterprise

ChatGPT Enterprise (and Edu, Business, Healthcare, and Teachers plans) supports the same `SKILL.md` open standard, so these skills can be uploaded and used in ChatGPT directly. Note that **skills are turned off by default** in Enterprise and Edu workspaces — a workspace admin must enable them first (see Admin setup below).

**To access the Skills page:**

Click your **profile icon** in the bottom-left of ChatGPT, then select **Skills** from the pop-up menu. Here you can see skills that are Installed, Created by you, and Shared with you.

**To upload a skill from this repo:**

1. On the Skills page, click **New skill**.
2. Select **Upload from your computer**.
3. Upload the `SKILL.md` file from the skill folder you want (along with any supporting files included in that folder).
4. Give the skill a name and description — ChatGPT uses these to recognize when the skill is relevant to a conversation and apply it automatically.

**Using an installed skill:**

Once installed, ChatGPT will automatically apply a skill when it's helpful — you don't need to invoke it explicitly. You can also install skills your colleagues have shared by going to the **Shared with you** tab, hovering over a skill, clicking the menu icon, and selecting **Install**.

**To share a skill with your team:**

1. On the Skills page, hover over the skill you want to share and click the menu icon.
2. Select **Share**.
3. Search for people or groups in your workspace, or copy the link to share directly. You can set access permissions to control who can see and use the skill.

**Admin setup (for workspace admins):**

Skills are off by default for Enterprise workspaces. In your **Permissions & roles** settings, enable:
- **Enable skills** — allows members to create and use skills
- **Enable skills publishing** — allows members to share skills across the workspace
- **Enable skills installing** — allows admins to push skills to all members automatically

By default, data shared with a skill is not used to train OpenAI's models on ChatGPT business plans. Enterprise admins can also access audit logs (when skills are created, shared, updated, or installed) via the Compliance API Logs Platform.

For full details, see the [ChatGPT skills documentation](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

---

## Industry Verticals

Quick-reference index for enterprise users. Each skill links to its full entry in the Submodules tables below.

### Media & Journalism
- 👉 **Start here:** [journalism-skills](#media--content) — Structured workflows for investigative reporting, fact-checking, and editorial production
- **[generative-media-skills](#media--content)** — AI-assisted media generation for images, audio, and video content pipelines
- **[head-of-content-skill](#media--content)** — Strategic content planning, editorial calendar management, and team coordination
- **[marketing-skills](#marketing)** — CRO, copywriting, SEO audit, and marketing campaign skills
- **[visualise-skill](#ui--design)** — Generate visual diagrams and data visualizations from text descriptions
- **[hearst-sales-marketing-suite](#local-skills)** (local) — 19 chained sales and marketing skills for Hearst Newspapers reps covering the full deal lifecycle

### Health Information Services
- 👉 **Start here:** [health-skillz](#health--clinical-data) — Clinical data workflows and health information management skills
- **[request-my-ehi-skill](#health--clinical-data)** — Automates patient requests for electronic health information under HIPAA/21st Century Cures Act
- **[rcm-skills](#health--clinical-data)** — Revenue cycle management skills for healthcare billing and claims workflows
- **[hl7-healthcare-skill](#health--clinical-data)** — HL7 FHIR parsing, mapping, and healthcare interoperability skills
- **[tuva-connector-skill](#health--clinical-data)** — Connects claims and clinical data to the Tuva open-source health data platform

### Transportation & Logistics
*No dedicated submodule yet — these cross-cutting skills are the best current options:*
- **[deep-research-skill](#research--intelligence)** — Deep multi-source research for regulatory and market intelligence
- **[alirezarezvani-claude-skills](#large-multi-domain-collections)** — Includes regulatory/compliance personas applicable to transportation
- **[gstack-skills](#large-multi-domain-collections)** — Multi-specialist ops workflows (plan, review, QA, ship, retro) adaptable to logistics operations

### Financial Services
- 👉 **Start here:** [finance-skills](#finance--investment) — Financial modeling, portfolio analysis, and investment research skills
- **[excel-analyst-pro-skill](#finance--investment)** — Advanced Excel analysis with financial modeling and data transformation
- **[clarity-finance-skill](#finance--investment)** — Personal and corporate finance clarity: budgeting, forecasting, and reporting
- **[lpm-skills](#legal--compliance)** — Legal project management skills for matter budgeting and outside counsel coordination
- **[legal-skill](#legal--compliance)** — Contract review, legal research, and compliance analysis skills

---

## Submodules

_Skills in this collection follow the open SKILL.md standard and are broadly compatible with Claude (Code and Desktop), ChatGPT Enterprise, Cursor, Codex, and other AI tools that support the format. Installation paths vary by tool — see the [Installing Skills](#installing-skills) section above for details._

### Document & File Creation
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `anthropics-skills` | [anthropics/skills](https://github.com/anthropics/skills) | Official Anthropic skills (docx, pdf, pptx, xlsx, and more) |

### Product & Strategy
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `product-manager-skills` | [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | Product management skills (prioritization, user stories, etc.) |
| `shaping-skills` | [rjs/shaping-skills](https://github.com/rjs/shaping-skills) | Skills for Shape Up methodology (shaping, breadboarding, etc.) |

### Engineering & Dev Tools
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `dimillian-skills` | [Dimillian/Skills](https://github.com/Dimillian/Skills) | Swift/SwiftUI-focused skills (iOS debugging, SPM, performance) |
| `xcode-build-skill` | [pzep1/xcode-build-skill](https://github.com/pzep1/xcode-build-skill) | Skill for building iOS/macOS projects with Xcode CLI |
| `destructive-command-guard-skill` | [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) | Safety skill guarding against destructive shell commands |
| `api2cli-skill` | [alexknowshtml/api2cli](https://github.com/alexknowshtml/api2cli) | Turns any API (docs page, live URL, or network capture) into a dual-mode Commander.js CLI and a ready-to-use SKILL.md — so Claude can drive the API in future sessions without reading source code |

### AI & Agents
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `agent-skills-context-engineering` | [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Skills for context engineering and multi-agent patterns |
| `model-hierarchy-skill` | [zscole/model-hierarchy-skill](https://github.com/zscole/model-hierarchy-skill) | Skill for model hierarchy and orchestration |
| `superpowers-skills` | [obra/superpowers](https://github.com/obra/superpowers) | General-purpose agent skills collection — see repo README for full skill list |
| `evals-skills` | [hamelsmu/evals-skills](https://github.com/hamelsmu/evals-skills) | Skills for AI evaluation workflows: error analysis, RAG evaluation, synthetic data generation, judge prompts, and more |

### Marketing
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `marketing-skills` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Marketing skills (CRO, copywriting, SEO audit, and more) |
| `stop-slop-skill` | [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | Removes AI writing patterns from prose — catches filler phrases, structural clichés, passive voice, and other tells before publication |

### Media & Content
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `journalism-skills` | [jamditis/claude-skills-journalism](https://github.com/jamditis/claude-skills-journalism) | Structured workflows for investigative reporting, fact-checking, and editorial production |
| `generative-media-skills` | [SamurAIGPT/Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills) | AI-assisted media generation for images, audio, and video content pipelines |
| `head-of-content-skill` | [bradautomates/head-of-content](https://github.com/bradautomates/head-of-content) | Strategic content planning, editorial calendar management, and team coordination |

### Health & Clinical Data
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `health-skillz` | [jmandel/health-skillz](https://github.com/jmandel/health-skillz) | Clinical data workflows and health information management skills |
| `request-my-ehi-skill` | [jmandel/request-my-ehi](https://github.com/jmandel/request-my-ehi) | Automates patient requests for electronic health information under HIPAA/21st Century Cures Act |
| `rcm-skills` | [davidjelinekk/rcm-skills](https://github.com/davidjelinekk/rcm-skills) | Revenue cycle management skills for healthcare billing and claims workflows |
| `hl7-healthcare-skill` | [AleDeclerk/hl7-healthcare](https://github.com/AleDeclerk/hl7-healthcare) | HL7 FHIR parsing, mapping, and healthcare interoperability skills |
| `tuva-connector-skill` | [KeywellAI/tuva-connector](https://github.com/KeywellAI/tuva-connector) | Connects claims and clinical data to the Tuva open-source health data platform |

### Finance & Investment
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `finance-skills` | [JoelLewis/finance_skills](https://github.com/JoelLewis/finance_skills) | Financial modeling, portfolio analysis, and investment research skills |
| `excel-analyst-pro-skill` | [jeremylongshore/excel-analyst-pro](https://github.com/jeremylongshore/excel-analyst-pro) | Advanced Excel analysis with financial modeling and data transformation |
| `clarity-finance-skill` | [cooragent/ClarityFinance](https://github.com/cooragent/ClarityFinance) | Personal and corporate finance clarity: budgeting, forecasting, and reporting |

### Legal & Compliance
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `legal-skill` | [evolsb/claude-legal-skill](https://github.com/evolsb/claude-legal-skill) | Contract review, legal research, and compliance analysis skills |
| `legal-assistant-skills` | [zh-xx/legal-assistant-skills](https://github.com/zh-xx/legal-assistant-skills) | Legal assistant skills for drafting, research, and document review |
| `lpm-skills` | [legalopsconsulting/lpm-skills](https://github.com/legalopsconsulting/lpm-skills) | Legal project management skills for matter budgeting and outside counsel coordination |
| `terminalskills-skills` | [TerminalSkills/skills](https://github.com/TerminalSkills/skills) | Large multi-domain skill library; compliance-relevant skills: `soc2-compliance`, `hipaa-compliance`, `pci-dss-compliance`, `gdpr-compliance`, `ccpa-compliance`, `sox`, `security-audit`, `audit-logging` |

### Research & Intelligence
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `deep-research-skill` | [standardhuman/deep-research-skill](https://github.com/standardhuman/deep-research-skill) | Deep multi-source research for regulatory, market, and competitive intelligence |

### Productivity & Knowledge
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `last30days-skill` | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Skill for summarizing recent activity/context |
| `obsidian-agent-skill` | [eugenepyvovarov/obsidian-agent-skill](https://github.com/eugenepyvovarov/obsidian-agent-skill) | Skill for interacting with Obsidian vaults |

### UI & Design
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `ui-skills` | [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | UI-focused skills (accessibility, metadata, motion performance) |
| `visualise-skill` | [bentossell/visualise](https://github.com/bentossell/visualise) | Skill for generating visual diagrams and visualizations |
| `frontend-slides-skill` | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Creates zero-dependency, animation-rich HTML presentations from scratch or by converting PPTX files; includes style presets, viewport rules, and inline editing |
| `make-interfaces-feel-better-skill` | [jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) | UI polish principles — concentric border radius, stagger animations, font smoothing, micro-interactions, and 15+ actionable rules for making interfaces feel production-quality |

### Home & Integrations
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `homeassistant-skill` | [komal-SkyNET/claude-skill-homeassistant](https://github.com/komal-SkyNET/claude-skill-homeassistant) | Skill for Home Assistant integration |

### Large Multi-Domain Collections
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `alirezarezvani-claude-skills` | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 177 persona-based skills across engineering, product, marketing, C-suite, regulatory/compliance, and more — see repo README for the full skill index organized by domain folder |
| `gstack-skills` | [garrytan/gstack](https://github.com/garrytan/gstack) | Multi-specialist workflow system (plan, review, QA, ship, retro, and more) — each skill has its own folder; see repo README |

---

## Local Skills

Skills tracked directly in this repo (not submodules) live in `local-skills/`. Each skill follows the standard `skill-name/SKILL.md` structure.

| Skill | Description |
|-------|-------------|
| [product-shaping](local-skills/product-shaping/SKILL.md) | Three-phase workflow for turning a product idea into a validated spec — problem framing, research, and shaping |
| [hearst-sales-marketing-suite](local-skills/hearst-sales-marketing-suite/README.md) | 19-skill sales and marketing suite for Hearst reps — prospecting, call prep, discovery, campaign analysis, and closing. All skills chain together and use free web search instead of paid vendor APIs. |

---

## Usage

### Cloning

```bash
git clone --recurse-submodules <repo-url>
```

Or after a plain clone:

```bash
git submodule update --init --recursive
```

### Updating submodules to latest

```bash
git submodule update --remote --merge
git add .
git commit -m "Update submodules to latest"
```

---

## Additional Sources

The following curated lists and skill aggregators from the [AI Coding & Dev Tools](https://github.com/stars/petergoldstein/lists/ai-coding-dev-tools) starred list are good places to discover more skills to add as submodules:

| Repo | Description |
|------|-------------|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 33+ ready-to-use skill implementations (changelog generator, content writer, skill creator, and more) |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Curated index of community-built Claude agent skills |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | Curated list of Claude Code subagent definitions |
| [jackculpan/claude-skills-curated](https://github.com/jackculpan/claude-skills-curated) | Hand-picked collection of Claude skills across domains |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | Comprehensive categorized list covering testing, automation, and development skills |
| [lawvable/awesome-legal-skills](https://github.com/lawvable/awesome-legal-skills) | Curated agent skills for automating legal, compliance, and contract workflows |

---

## Internal Resources

For broader guidance on AI tools and their use at Hearst, visit the internal AI hub at http://genai.hearst.com.

---

## Contributing

Have a skill to suggest or a Hearst-specific use case to discuss? Reach out to Peter Goldstein (peter.goldstein@hearst.com) via Microsoft Teams or email.
