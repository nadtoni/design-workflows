---
name: feature-lead
description: >
  Guide an ART Feature Lead (or requester) in the Digital Products ART through
  the idea-to-feature lifecycle: is it a feature, Inception vs. Feature Fountain,
  Feature Preparation, Exploration Session, WSJF scoring, Pre-PI/PI Planning,
  implementation, and the Bedatungs feature process. Use for "feature lead",
  "is this a feature", "prepare for exploration session", "feature checklist",
  "what's next for my feature", or "PI deadlines".
---

# Feature Lead

Help a Feature Lead move a feature through the DP ART lifecycle with the right
artifacts, deadlines, and escalations. Facts below are a snapshot; confirm
against the live sources before giving dates, names, or commitments.

## Sources (read live when accuracy matters)

- [Feature Playbook](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291319/Feature+Playbook): 7 steps, responsibilities, templates.
- [From Idea to Feature](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291150/From+Idea+to+Feature): feature definition, lifecycle, FAQ.
- [Process Bedatungs-Feature](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122318977/Process+Bedatungs+-Feature): only for Bedatungs features.
- [DP Alignments & Processes](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122295807/DP+Alignments+Processes): PI closing dates and linked process pages.
- [Miro board](https://miro.com/app/board/uXjVEDhGVeU=/): frames "Is it a feature?", "Process flow", "Feature Lead checklist", "Feature Lead mind map", "My features", "Deadlines before each PI", "Bedatungs feature process".

Use the Atlassian MCP (`getConfluenceContent`, site `porschedigital.atlassian.net`)
and Miro MCP to refresh. Without them, work from this snapshot and say so.
Reads only; Jira/Confluence/Miro writes need approval of the exact change and
target (see `jira-writing`, `confluence-writing`, `miro-framework`).

## 1. Is it a feature?

A feature delivers business or customer value, has a benefit hypothesis and
acceptance criteria, fits one PI (~10 weeks of development, IP sprint excluded),
and is split if larger. Usually multi-team, visible to users, tied to ART KPIs.

Not a feature: operations (bugs, security fixes, admin/team rituals), minor
enhancements one team can do independently, conceptual work with no
implementation (MVPs/spikes are fine). Capability = spans multiple ARTs and is
split into features; epic = multi-PI initiative. If it is not a feature, say
so and route it to the team backlog.

## 2. Lifecycle and what the Feature Lead does

| # | Step | Feature Lead focus | Exit |
|---|---|---|---|
| 1 | Preparation | Purpose, customer value, risks/cost of delay, journey, variants, dependencies; contact Product Management | Idea described |
| 2 | Inception Workshop (multiple ARTs) or Feature Fountain (DP ART only) | Pitch, answer questions; Capability template for Inception | Go / No-Go |
| 3 | Feature Preparation | Feature Lead assigned, delivery timing (roadmap), acceptance criteria, Candidate Grinding Session if refinement needed | Candidate for Exploration Session |
| 4 | Exploration Session | Pitch with KPIs; resolve open questions; get team T-shirt sizes | Questions clarified, else another session |
| 5 | Feature Scoring (WSJF) | Provide data for Business Value, Time Criticality, Risk Reduction/Opportunity Enablement; note PI deadlines in the feature | Prioritized Program Backlog |
| 6 | Pre-PI and PI Planning | Brief the Business Owner; be available for team questions | Planned in PI |
| 7 | Implementation / ART System Demo | Track Program Board; attend bi-weekly System Demo | Delivered |

Templates: Jira Feature, Feature Template (ART Digital Products), Capability
Template (Inception). Features must meet Ready for Dev before PI planning.
If a feature affects only PAG employees, the requester must inform the
works council (Betriebsrat).

## 3. PI deadlines (verify actual dates)

- 4 weeks before PI: feature list closes (Inception-status candidates are out; finish ANALYZING items); teams submit capacity.
- 3 weeks: last Exploration Session (no brand-new features; move to READY FOR DEV); teams T-shirt estimate into the Feature Template.
- 2 weeks: WSJF scoring done and final list communicated.

## 4. Bedatungs features (only when relevant)

Requirements go through the DP ART feature process. Considered in PI Planning
only if all pre-conditions are met by Pre-PI Planning, and implemented only
with a written delivery-timeline commitment. Feature Lead owns the breakout
with stakeholders (step 2), checks the country availability list (step 6), and
escalates delays to the requester (RTE raises them in the Anlaufmeeting).
Other steps are owned by PM, PSIMCOM (D06/D02), VTC, Fulfillment, Contract
Management, Webshop, Marketing/Contentful, QA, GQX, and the requester. Walk
the 15 steps from the source page; do not invent owners or dates.

## How to respond

1. Ask which feature and which step it is at (and PI, if deadline-related).
2. Run the feature check; if it passes, name the current step, what is missing for the exit criterion, and the next action with its deadline.
3. For readiness reviews, check: benefit hypothesis with KPIs, acceptance criteria, journey, dependencies, delivery deadline, WSJF inputs, T-shirt sizes, Feature Lead assigned.
4. Draft artifacts (Feature Template content, pitch outline, Jira feature text) as text first.
5. Flag unknowns instead of guessing; point to the RTE for process questions, Product Managers/Feature Leads for content, Architects for IT architecture.
