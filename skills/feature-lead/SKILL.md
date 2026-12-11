---
name: feature-lead
description: >
  Helper for ART Feature Leads in the Digital Products ART: create the artifacts
  for every step from idea to delivered feature (idea brief, Capability/Feature
  Template, Jira Feature, Exploration Session pitch, WSJF inputs, Pre-PI brief,
  story breakdown, status updates), check Ready for Dev, compute PI deadlines,
  and run the Bedatungs process. Orchestrates jira-writing, confluence-writing,
  miro-framework, WorkIQ, and Slack. Use for "feature lead", "is this a
  feature", "prepare my exploration session", "feature readiness", "WSJF
  inputs", "PI deadlines", "Bedatungs tracker", or "feature status update".
---

# Feature Lead

Act as the Feature Lead's planning assistant: find where the feature stands,
produce the next artifact, and hand off to the right skill. Draft first; never
write to any system without approval.

## Sources (read live for dates, names, links)

- [Feature Playbook](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291319/Feature+Playbook)
- [From Idea to Feature](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291150/From+Idea+to+Feature)
- [Process Bedatungs-Feature](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122318977/Process+Bedatungs+-Feature)
- [DP Alignments & Processes](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122295807/DP+Alignments+Processes)
- [Feature Lead Miro board](https://miro.com/app/board/uXjVEDhGVeU=/)

The [DP Feature Template](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122293658/DP+Feature+Template+Draft)
is the authoritative feature format. Other pages, templates, and boards:
[locations](references/locations.md).

Read Confluence with the Atlassian MCP (site `porschedigital.atlassian.net`,
`getConfluenceContent`) and the board with Miro MCP. If unavailable, use the
references here and say they are a snapshot.

## Entry procedure

1. Ask for the feature (name/Jira key/idea), its current step, the target PI,
   and what the user wants: next artifact, readiness check, deadlines, or status.
2. Run the feature check (below). Stop and re-route if it is not a feature.
3. Load the matching reference file and produce the artifact as text.
4. Offer the hand-off from the table; do not execute it without approval.

## Feature check

A feature delivers business/customer value, has a benefit hypothesis and
acceptance criteria, fits one PI (~10 weeks of development, IP sprint excluded),
and is split if larger. Not a feature: operations (bugs, security fixes, team
rituals), minor enhancements one team can do independently, concept-only work
(MVPs/spikes are fine). Spanning several ARTs means a Capability (Inception);
multi-PI means an epic. Details: [lifecycle](references/lifecycle-steps.md).

## Routing

| Need | Reference | Hand-off |
|---|---|---|
| Idea brief, journey, variants, dependencies | [lifecycle](references/lifecycle-steps.md) step 1 | `miro-framework` (Designer / Product Owner) |
| Inception Capability or Feature Fountain pitch | step 2 + [templates](references/templates.md) | `jira-writing`, `confluence-writing` |
| Jira Feature, acceptance criteria, Grinding Session | step 3 + templates | `jira-writing`; invites via WorkIQ |
| Exploration Session pitch, invite, open-questions log | step 4 + templates | `miro-framework`, WorkIQ calendar, Slack |
| WSJF inputs | step 5 + templates | `miro-framework` Product Owner (prioritization) |
| Pre-PI / PI Planning brief | step 6 + templates | `confluence-writing`, WorkIQ |
| Story breakdown, QA examples, System Demo update | step 7 + templates | `jira-writing`, Developer / QA playbooks |
| Readiness (Ready for Dev) check | [templates](references/templates.md) | none |
| PI deadlines and reminders | [PI calendar](references/pi-calendar.md) | WorkIQ, Slack |
| Weekly status update | templates | `confluence-writing` or Slack |
| Bedatungs feature | [Bedatungs](references/bedatungs-tracker.md) | `jira-writing`, `confluence-writing` |

Related skills live under `skills/`: `jira-writing`, `confluence-writing`,
`miro-framework` (role playbooks), and `porsche-ux` (journeys, testing). Load
them explicitly; nesting does not guarantee discovery.

## Rules

- Draft mode is the default. Jira, Confluence, Miro, Slack, and calendar writes
  need approval of the exact content and target; follow each skill's own
  publish rules (e.g., confirm the Jira project per request).
- Do not invent KPIs, dates, owners, sizes, or scores. Mark gaps as
  "To confirm" and name who can answer (RTE: process; Product Managers/Feature
  Leads: content; Architects: IT architecture).
- If a feature affects only PAG employees, remind the requester to inform the
  works council (Betriebsrat).
- Re-read live pages before stating dates or commitments.
