# design-workflows
This is a repository of AI workflows for design teams.

## Skills

| Skill | Purpose |
|---|---|
| [feature-lead](skills/feature-lead/SKILL.md) | Feature Lead helper for the Digital Products ART: artifacts for every idea-to-feature step, readiness checks, PI deadlines, and the Bedatungs tracker. Hands off to jira-writing, confluence-writing, miro-framework, WorkIQ, and Slack with approval. |
| [jira-writing](skills/jira-writing/SKILL.md) | Draft and clarify Jira tickets, or propose work breakdowns using confirmed project conventions and the Digital Products feature process when relevant. Supports approved Atlassian Jira MCP writes. |
| [confluence-writing](skills/confluence-writing/SKILL.md) | Draft, create, and revise Confluence pages with confirmed space guidance and explicit approval before writes. |
| [miro-framework](skills/miro-framework/SKILL.md) | Main Miro kickoff and router: board, working role, Agile approach, objective, and style. Live changes use Miro MCP with scoped approval and explicit deletion confirmation. |
| [Miro: Scrum Master](skills/miro-framework/miro-scrum-master/SKILL.md) | Retrospectives, Sprint collaboration, flow, and working agreements. |
| [Miro: Product Owner](skills/miro-framework/miro-product-owner/SKILL.md) | Discovery, story mapping, prioritization, and outcome roadmaps. |
| [Miro: Designer](skills/miro-framework/miro-designer/SKILL.md) | Research synthesis, journeys, ideation, flows, critique, and usability study planning. |
| [Miro: Developer](skills/miro-framework/miro-developer/SKILL.md) | System diagrams, delivery slices, technical decisions, and incident analysis. |
| [Miro: QA](skills/miro-framework/miro-qa/SKILL.md) | Risk-based coverage, acceptance examples, exploratory charters, and quality evidence. |
| [Porsche UX collection](skills/porsche-ux/README.md) | UX skills and their authoring conventions. |

The Miro collection is framework-neutral: kickoff asks whether the team uses
Scrum, Kanban, a hybrid, or another approach. Detailed role playbooks reuse shared
[Agile foundations](skills/miro-framework/references/agile-foundations.md),
[Miro operations](skills/miro-framework/references/board-operations.md), and
[design/facilitation guidance](skills/miro-framework/references/design-and-facilitation.md).
The main skill loads the nested role files explicitly; nesting alone does not
guarantee host auto-discovery. Keep the references and role folders together.
Without a connected Miro MCP and board URL, the output is an offline plan, not
a board edit. Deletion requires confirmation of exact items and cannot be undone
through the tool. No Jira writes are implied by Miro changes.

`jira-writing` and `confluence-writing` are separate skills, not part of the
Porsche UX bundle. Jira has no default project, board, title marker, or label:
confirm the target project and applicable conventions per request, and keep
reads and writes within that scope. For relevant feature work, use the Digital
Products lifecycle in [From Idea to Feature](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291150/From+Idea+to+Feature)
and the [Feature Playbook](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291319/Feature+Playbook).
Drafting works without MCP. Jira and Confluence reads/writes use the connected
Atlassian MCP; publishing requires approval of the exact content and target.
The [Bedatungs feature process](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122318977/Process+Bedatungs+-Feature)
applies only when that process is explicitly relevant. Use the
[DP Alignments & Processes](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122295807/DP+Alignments+Processes)
reference for current PI alignment; verify cycle dates rather than reusing
historical dates.

The Porsche UX collection remains a separate, intentionally Porsche-specific
bundle.
