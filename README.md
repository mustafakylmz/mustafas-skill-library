# Mustafa's Skill Library

Reusable agent skills for advertising operations, campaign messaging, persistent Markdown memory, and Orca task routing. The skills below are my own, adapted from private workflows with business and personal details removed. The third-party skills I use are listed for discovery and remain in their upstream repositories.

## Install a skill

Install one of the skills in this repository with:

```sh
npx skills add mustafakylmz/mustafas-skill-library@<skill>
```

Alternatively, copy `skills/<skill>/` to `~/.claude/skills/<skill>/` or `~/.agents/skills/<skill>/`. Configure your own accounts, paths, integrations, and approval rules before use. The Orca router requires Orca.

## My skills

| Skill | Purpose |
| --- | --- |
| [ad-account-manager](skills/ad-account-manager/SKILL.md) | Coordinate Meta and Google Ads audits and approved changes. |
| [ad-creative-fatigue-analyzer](skills/ad-creative-fatigue-analyzer/SKILL.md) | Detect creative fatigue and plan fresh tests. |
| [google-ad-auditor](skills/google-ad-auditor/SKILL.md) | Review Google Ads queries, recommendations, and budget constraints. |
| [markdown-memory-vault](skills/markdown-memory-vault/SKILL.md) | Keep operational rules and decisions in Markdown. |
| [meta-ad-scaler](skills/meta-ad-scaler/SKILL.md) | Evaluate Meta campaign scaling and audience overlap. |
| [orca-task-router](skills/orca-task-router/SKILL.md) | Route Orca work by project, risk, data sensitivity, agent capacity, and effort limit. Requires Orca. |
| [whatsapp-campaign](skills/whatsapp-campaign/SKILL.md) | Prepare and run consent-based WhatsApp campaign sessions. |

## Skills I use

These are third-party skills, **linked rather than copied**. An install command is included where I could confirm a public upstream skill. Local adaptations may differ from the current upstream version.

| Skill | Purpose | Upstream | Install |
| --- | --- | --- | --- |
| caveman | Concise response style. | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `npx skills add JuliusBrussee/caveman@caveman` |
| ponytail | Smallest complete change; lazy senior dev mode (plus ponytail-review, -audit, -debt, -gain, -help). | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `npx skills add dietrichgebert/ponytail` |
| find-skills | Discover installable skills. | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `npx skills add vercel-labs/skills@find-skills` |
| api-design | REST API conventions. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@api-design` |
| design-system | Generate and audit design systems. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@design-system` |
| error-handling | Robust errors and retries. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@error-handling` |
| frontend-patterns | React and Next.js implementation patterns. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@frontend-patterns` |
| postgres-patterns | PostgreSQL schema and query guidance. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@postgres-patterns` |
| react-patterns | React component patterns. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@react-patterns` |
| react-performance | React and Next.js performance guidance. | [Vercel agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices) (source for local adaptation) | `npx skills add vercel-labs/agent-skills@react-best-practices` |
| redis-patterns | Redis caching and coordination patterns. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@redis-patterns` |
| ui-ux-pro-max | Searchable interface design guidance. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `npx skills add nextlevelbuilder/ui-ux-pro-max-skill@ui-ux-pro-max` |
| impeccable | Design, critique, and polish interfaces. | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `npx skills add pbakaus/impeccable@impeccable` |
| make-interfaces-feel-better | Polish interface details. | [jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) | `npx skills add jakubkrehel/make-interfaces-feel-better@make-interfaces-feel-better` |
| frontend-a11y | Accessible React and Next.js UI patterns. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@frontend-a11y` |
| frontend-design-direction | Product-specific frontend design direction. | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | `npx skills add affaan-m/everything-claude-code@frontend-design-direction` |
| ego-browser | Browser automation in a browser shared with the agent. | [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) | `npx skills add citrolabs/ego-lite@ego-browser` |
| graphify | Query a codebase as a knowledge graph. | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | `npx skills add Graphify-Labs/graphify@graphify` |
| hallmark | Design new pages that do not look generated. | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | `npx skills add Nutlope/hallmark@hallmark` |
| taste-skill (design-taste-frontend) | Anti-slop frontend design for company websites. | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `npx skills add Leonxlnx/taste-skill@design-taste-frontend` |
| orca-cli, orca-computer-use, orchestration | Drive Orca from an agent. Requires Orca. | [stablyai/orca](https://github.com/stablyai/orca/tree/main/skills) | `npx skills add stablyai/orca` |
| uipro | Searchable UI design reference. | Unconfirmed | — |

The `impeccable` skill appears in both source projects; it is listed once.
