---
name: confluence-writing
description: >
  Draft, create, and revise Confluence pages using confirmed space guidance
  and source material. Supports text-only drafts and explicitly approved
  Confluence MCP writes. Use for "write a Confluence page", "document this
  process", "create a feature page", or "revise this wiki page".
---

# Confluence Writing

Create clear, maintainable Confluence documentation grounded in the user's
requirements and the target space's guidance. Preserve existing meaning and
rich content; never publish or overwrite content without approval.

## Modes and scope

- **Draft mode is the default.** Return paste-ready content without changing
  Confluence.
- For a create or edit request, confirm the Confluence site, target space, page
  or parent, audience, purpose, and whether the result should remain a draft or
  be published. Do not assume a default site, space, parent, visibility, or
  status.
- For edits, inspect the current draft and preserve relevant content, links,
  macros, embeds, and page structure. Do not replace a page wholesale merely
  to apply a small change.
- A request to create or revise a page is not approval to publish it. Before a
  write, show the title, complete content, location, and draft/publish state;
  for visibility changes, show the intended access explicitly. Get approval of
  the exact change.
- Use the connected Atlassian Confluence MCP. Discover current tool schemas and
  report access or write failures plainly. Do not ask for credentials or
  fabricate successful results.

## Sources and Digital Products feature pages

Use source material supplied by the user or read from an authorized
Confluence/Jira connection. Distinguish requirements, existing policy,
decisions, assumptions, and proposals. Cite or link source pages when useful;
do not copy unrelated private content into a new page.

When documenting a feature in the Digital Products ART context, use the
[Feature Playbook](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291319/Feature+Playbook)
and [From Idea to Feature](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122291150/From+Idea+to+Feature)
as the process references. Keep the content appropriate to its lifecycle
stage: preparation, inception/Feature Fountain, feature preparation,
exploration, scoring, Pre-PI/PI planning, or implementation.

For feature or capability documentation, cover relevant information from the
source template, such as:

- Problem or opportunity and intended outcome.
- Target users and customer journey.
- Benefit hypothesis and measurable business/customer value.
- Relevant strategic alignment, risks, urgency, and dependencies.
- Acceptance criteria, open questions, and decisions needed to proceed.

Do not treat the Capability template as a universal Feature template. Confirm
the requested Jira issue type, Confluence template, and lifecycle stage, and use
only applicable sections. Do not invent KPIs, WSJF scores, owners, milestones,
deadlines, commitments, or decisions.

Apply the
[Bedatungs feature process](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122318977/Process+Bedatungs+-Feature)
only when the user explicitly identifies that process as relevant. Its roles,
partner inputs, test-data requirements, and gates do not apply to ordinary
feature pages. For PI alignment, use
[DP Alignments & Processes](https://porschedigital.atlassian.net/wiki/spaces/DPA/pages/7122295807/DP+Alignments+Processes)
as a reference and verify dates against the current cycle rather than copying
historical dates.

## Create or edit with MCP

Before creating or editing:

1. Read the relevant source page, if any, and confirm the destination space and
   parent. Load the space's authoring instructions before writing unless a page
   read confirms that no space instructions are configured.
2. Read the current page draft in full before editing. Preserve the existing
   content format and rich elements. If a read exposes macros instead of visible
   content, resolve the relevant macros before changing that content.
3. Load the Confluence format guidance for the operation, choose the content
   type that matches the request, and use a supported format. Prefer Confluence
   HTML when rich page structure is needed; do not assume arbitrary HTML or
   Markdown will preserve macros, layouts, media, or embeds.
4. Prepare a focused draft and preview the exact title, body, destination,
   visibility, and draft/publish state for approval.
5. On edits, use the latest page snapshot/version token. If it is stale, reread
   the latest draft and reapply the approved change; do not resend a stale
   payload unchanged.
6. Publish only after explicit approval of the exact payload. If material
   changes after approval, request approval again.
7. Read the result back and verify the saved title, content, location, and
   status. Report partial or unverified outcomes instead of implying success.

Do not delete or move existing content unless the user approves the exact
operation and its impact. Do not make unrelated style or structure changes
during a focused edit.

## Quality gate

Before returning a draft or requesting approval, check:

- The page has a clear audience, purpose, and appropriate level of detail.
- Claims are supported by supplied requirements or linked sources; open
  questions and assumptions are labeled.
- Process steps, roles, dates, and commitments are not guessed or generalized
  beyond their source context.
- The content follows the target space's instructions and any confirmed
  template without dropping useful existing information.
- Links, headings, tables, macros, and embedded content are preserved or
  intentionally changed.
- The exact destination and publish state are visible before any write.
- The result is described accurately as a draft, saved draft, published page,
  partial write, or unverified outcome.
