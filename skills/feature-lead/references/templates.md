# Templates

Fill only from facts the user gave. Use "To confirm: <who>" for gaps. The
official Jira Feature and Feature Template are authoritative; these are
working drafts to paste into them.

## Feature Template draft (mirrors the official DP Feature Template)
Source: [DP Feature Template](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122293658/DP+Feature+Template+Draft)
(re-read it first; it changes). Sections in order, mandatory ones marked (M);
red fields should be filled before the first Grinding Session:
- Jira Feature link and ART Feature Lead.
- Hypothesis: "As a <user>, I want <goal> so that <benefit>", plus impact on
  the vision "your digital key / easily unlock / exclusive / car experiences".
- Key Facts: goals and purpose; business outcome, customer value and KPIs
  (external/internal); risks (incl. cost of not doing it); deadlines (all
  committed, delivery-effective milestones, Go-Live); involved stakeholders
  (topic/department, name); team setup (estimation, contact, solution-concept
  checkbox per team); Roadmap link; Slack channel.
- Current State (M): behavior, process, pain points, screenshots.
- Target State and Customer Journey: target behavior, journey, mockups.
- Acceptance Criteria: ART level, then per team.
- Dependencies and due dates of other teams/ARTs: what, team/ART, delivery,
  contact, notes, impact, status (DELIVERED / AS PLANNED / AT RISK / DELAY).
  Escalate missed dates to RTEs and D-Team lead.
- Technical Information (solution concept if required): system context,
  technical dependencies, possible solution design, processes, and (M) data,
  security and risks: confidential/personal data check and security/Prisma
  Cloud check, documented even if no risk.
- Open Points (question, owner, date) and Meeting Notes (date, outcome).
T-shirt sizes: XS <= 5 PT, S <= 10, M <= 25, L <= 40, XL <= 75, XXL > 75.
Team columns in the template (e.g., Rambo, Omega, Conan, Content) may change;
use the live page's teams.

## Capability draft (Inception, multi-ART)
Problem statement; user journey/target group; benefit hypothesis ("We believe
that if we do X then Y will happen. We are right if Z changes."); impact on
strategic themes; customer/business value, time criticality, risk
reduction/opportunity enablement (WSJF inputs); acceptance criteria; questions
(priority markets, dependencies, personal data).

## Exploration Session pitch (5-7 min outline)
1. Purpose: what must we achieve, why now.
2. Value and KPIs (external/internal).
3. Risks and cost of delay.
4. Journey visual.
5. Variants, dependencies, impact on teams.
6. Open questions and what decision/input is needed.
Plus: agenda entry text and invitation draft; deadlines for relevant PI.

## WSJF inputs
Business Value, Time Criticality, Risk Reduction/Opportunity Enablement, each
with evidence, source, and confidence; plus job size from team T-shirt sizes.
Scoring is done by PM, Feature Lead, Business Owner; do not assign numbers.

## Readiness (Ready for Dev) check
Mark each Met / Gap / To confirm: feature check passed; benefit hypothesis with
KPIs; acceptance criteria; journey; dependencies and owners; delivery deadline;
affected teams and T-shirt sizes; Feature Lead assigned; Exploration Session
done; WSJF inputs; architecture questions answered; Betriebsrat relevance.
Output: verdict, gaps, owner and next action per gap.

## Pre-PI brief for Business Owner
Feature, value, scope in/out, timing and deadlines, dependencies, risks, open
decisions, who attends PI Planning.

## Story breakdown (hand to `jira-writing`)
Vertical slices small enough for one iteration; each with acceptance criteria;
dependencies and order; spike for unknowns.

## Status update
Feature, PI, status (as planned / delay / implementing / delivered), progress
since last update, risks and delays with escalation, next steps, asks.
