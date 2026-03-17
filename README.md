# Claude Skills Collection

A curated collection of Claude Code / Claude Desktop skill repositories, organized as git submodules for easy management and updates.

Each submodule is a repository containing `SKILL.md` files (or a `skills/` directory of them) conforming to the Claude skills specification.

## Submodules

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

### AI & Agents
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `agent-skills-context-engineering` | [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Skills for context engineering and multi-agent patterns |
| `model-hierarchy-skill` | [zscole/model-hierarchy-skill](https://github.com/zscole/model-hierarchy-skill) | Skill for model hierarchy and orchestration |
| `superpowers-skills` | [obra/superpowers](https://github.com/obra/superpowers) | General-purpose agent skills collection — see repo README for full skill list |

### Marketing
| Submodule folder | Repo | Description |
|-----------------|------|-------------|
| `marketing-skills` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Marketing skills (CRO, copywriting, SEO audit, and more) |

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

### Installing a skill

Once cloned, copy the skill folder you want into Claude's skills directory:

```bash
cp -r anthropics-skills/docx ~/.claude/skills/
```

For repos with many skills (like `alirezarezvani-claude-skills` or `superpowers-skills`), check the repo's own README to find the specific skill folder you want before copying. For single-skill repos like `homeassistant-skill`, the SKILL.md is at the root — copy the whole submodule folder.

For full documentation on installing and using skills, see the [Claude skills documentation](https://docs.claude.com).

---

## Additional Sources

The following curated lists and skill aggregators from the [AI Coding & Dev Tools](https://github.com/stars/petergoldstein/lists/ai-coding-dev-tools) starred list are good places to discover more skills to add as submodules:

| Repo | Description |
|------|-------------|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 33+ ready-to-use skill implementations (changelog generator, content writer, skill creator, and more) |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Curated index of community-built Claude agent skills |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | Curated list of Claude Code subagent definitions |
| [jackculpan/claude-skills-curated](https://github.com/jackculpan/claude-skills-curated) | Hand-picked collection of Claude skills across domains |

---

## Source

Submodules were sourced from the [AI Coding & Dev Tools](https://github.com/stars/petergoldstein/lists/ai-coding-dev-tools) GitHub starred list.
