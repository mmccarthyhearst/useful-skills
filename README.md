# Claude Skills Collection

A curated collection of Claude Code / Claude Desktop skill repositories, organized as git submodules for easy management and updates.

Each submodule is a repository containing `SKILL.md` files (or a `skills/` directory of them) conforming to the Claude skills specification.

## Submodules

| Repo | Description |
|------|-------------|
| [anthropics/skills](https://github.com/anthropics/skills) | Official Anthropic skills (docx, pdf, pptx, xlsx, and more) |
| [Dimillian/Skills](https://github.com/Dimillian/Skills) | Swift/SwiftUI-focused skills (iOS debugging, SPM, performance) |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Skills for context engineering and multi-agent patterns |
| [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | Product management skills (prioritization, user stories, etc.) |
| [zscole/model-hierarchy-skill](https://github.com/zscole/model-hierarchy-skill) | Skill for model hierarchy and orchestration |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Skill for summarizing recent activity/context |
| [pzep1/xcode-build-skill](https://github.com/pzep1/xcode-build-skill) | Skill for building iOS/macOS projects with Xcode CLI |
| [eugenepyvovarov/obsidian-agent-skill](https://github.com/eugenepyvovarov/obsidian-agent-skill) | Skill for interacting with Obsidian vaults |
| [komal-SkyNET/claude-skill-homeassistant](https://github.com/komal-SkyNET/claude-skill-homeassistant) | Skill for Home Assistant integration |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | UI-focused skills (accessibility, metadata, motion performance) |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Marketing skills (CRO, copywriting, SEO audit, and more) |
| [obra/superpowers](https://github.com/obra/superpowers) | General-purpose agent skills collection |
| [rjs/shaping-skills](https://github.com/rjs/shaping-skills) | Skills for Shape Up methodology (shaping, breadboarding, etc.) |
| [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) | Safety skill guarding against destructive shell commands |
| [bentossell/visualise](https://github.com/bentossell/visualise) | Skill for generating visual diagrams and visualizations |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 177 persona-based skills across engineering, product, marketing, C-suite, regulatory/compliance, and more |

## Local Skills

Skills tracked directly in this repo (not submodules) live in `local-skills/`. Each skill follows the standard `skill-name/SKILL.md` structure.

| Skill | Description |
|-------|-------------|
| [product-shaping](local-skills/product-shaping/SKILL.md) | Three-phase workflow for turning a product idea into a validated spec — problem framing, research, and shaping |

## Usage

Clone with submodules:

```bash
git clone --recurse-submodules <repo-url>
```

Or after cloning:

```bash
git submodule update --init --recursive
```

Update all submodules to latest:

```bash
git submodule update --remote --merge
```

## Additional Sources

The following curated lists and skill aggregators from the [AI Coding & Dev Tools](https://github.com/stars/petergoldstein/lists/ai-coding-dev-tools) starred list are good places to discover more skills to add as submodules:

| Repo | Description |
|------|-------------|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 33+ ready-to-use skill implementations (changelog generator, content writer, skill creator, and more) |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Curated index of community-built Claude agent skills |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | Curated list of Claude Code subagent definitions |
| [jackculpan/claude-skills-curated](https://github.com/jackculpan/claude-skills-curated) | Hand-picked collection of Claude skills across domains |

## Source

Submodules were sourced from the [AI Coding & Dev Tools](https://github.com/stars/petergoldstein/lists/ai-coding-dev-tools) GitHub starred list.
