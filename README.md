# AI Agent Skills

Collection of reusable, platform-independent agent skills maintained by Macbay Digital.

## Skill index

| ID | Skill | Purpose |
| --- | --- | --- |
| 001 | [WordPress Ability Routing](001-wordpress-ability-routing/SKILL.md) | Provider selection, overlap management and safe WordPress AI workflows |
| 004 | [Webdesigner & Senior Art Director MAIN](004-webdesigner-senior-art-director-main/SKILL.md) | Branding, UX, web design, responsive layouts and design systems |

## Repository convention

Keep each skill in its own root-level directory named `<three-digit-id>-<descriptive-slug>`.

- `SKILL.md`: canonical skill instructions with YAML front matter (`name`, `description`).
- `references/`: optional supporting instructions and reference material.
- `assets/`: optional reusable assets.
- `agents/`: optional platform-specific agent metadata.

Preserve skill IDs and existing file paths. Maintain the index when adding or renaming skills. Use Git history to track changes. Avoid duplicate authoritative copies.

## Usage

In ChatGPT or another agent with authorized GitHub access, specify the repository and skill ID or link to its `SKILL.md`. The agent should read the current file and relevant supporting references before working. Repository access alone does not install a native ChatGPT or Devin skill.

Example: "Use skill 004 from macbaydigital/ai-agent-skills for the design review."

For WordPress projects, load skill 001 before selecting or configuring WordPress abilities. Also combine the relevant design skill with the applicable WordPress implementation and relaunch SOPs. The design skill defines design intent; project requirements and technical SOPs define the permitted implementation workflow.

## Privacy

This repository is currently public. Do not commit credentials, private client information, confidential instructions, or other non-public material. Review visibility before adding sensitive skills.
