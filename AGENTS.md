# Agent routing

Skills live in `skills/`. Load a skill's `SKILL.md` only when the task matches; don't preload.

## Route by intent

| Intent | Skill |
|---|---|
| Feature lead work: idea → feature, WSJF, Pre-PI, Ready for Dev, Bedatungs | `feature-lead` (orchestrates the rows below) |
| Jira ticket/story drafting, AC, breakdown | `jira-writing` |
| Confluence page drafting/revising | `confluence-writing` |
| Miro board work (any role) | `miro-framework` → role skill (`miro-scrum-master`, `-product-owner`, `-designer`, `-developer`, `-qa`) |
| Porsche UX: overview, setup, "which skill?", prefix `pux` | `porsche-ux-workflow` |
| Porsche brand/tone/on-brand check | `porsche-di` |
| Porsche mobile app screens (Figma) | `porsche-mobile-ds` |
| Review a Porsche design | `porsche-ux-design-review` |
| Apply an approved Figma change | `porsche-ux-figma-edit` |
| React prototype from Figma URL | `porsche-ux-prototype` |
| HTML presentation/dashboard/report | `porsche-pds-html-presentation` |
| UX KPIs, funnels, Fullstory/Qualtrics | `porsche-ux-measurement` |
| porsche-ux bug/feature issue | `porsche-ux-github` |

## Global rules

- Figma → Jira: read Figma via MCP (metadata + screenshot), follow `jira-writing`, get approval of the exact payload, create a PIKACHU Story with no sprint, then read it back.
- Never write to Jira, Confluence, Miro, Slack, or Figma without explicit approval of the exact content.
- Any Porsche-facing output: consult `porsche-di` first.
- Replies concise; ask one clarifying question only when blocked.
- Keep this file thin: routing and cross-skill rules only. Details belong in the skills.
