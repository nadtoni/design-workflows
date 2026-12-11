# Bedatungs feature tracker

Use only when the feature is a "Bedatungs" feature. Source: Process
"Bedatungs"-Feature (read live; it dates from 2022, so confirm owners).

## Premises
- Requirements go through the DP ART feature process.
- Considered in PI Planning only if all pre-conditions are met by Pre-PI
  Planning.
- Timelines are aligned in PI Planning; implementation is committed only with a
  written delivery-timeline commitment.
- Delays are communicated in the Anlaufmeeting by the RTE and escalated to the
  requester by the Feature Lead.
- Test data specification must be created and ready to use by the partner (or a
  copy template provided).

## Steps (owner, escalation trigger)
1. Create feature with requester: DP ART PM.
2. Breakout with stakeholders (topic, deliveries, AC, timeline): Feature Lead.
   Escalate if alignment is not possible.

Pre-conditions to Pre-PI Planning:
3. Technical enablement for tests: D06/D02 (PSIMCOM).
4. Backend configuration (staging) on PP: D06/D02 (PSIMCOM); LVL must match
   MBB backend, mismatches coordinated by VTC.
5. Country availability list delivered: VTC. Escalate if not before Pre-PI.
6. Check country availability list: Feature Lead.
7. Provide test data: 7.1 copy-paste test data info (D02/requester); 7.2 test
   VINs created by team.
8. Specify E2E test cases for PP: DP ART team.

Considered in PI Planning (only if pre-conditions met):
9. Connect Store configuration PP: technical (Fulfillment), sales (Contract
   Management), product/Hybris (Webshop), content/Contentful (VXO/Marketing).
10. PP tests: 10.1 team level, 10.2 E2E (QA), 10.3 approval by requester.
11. Backend configuration (staging) on P: D06/D02.
12. Connect Store configuration P: technical, sales, content, product (VXO Shop
    Management).
13. P testing: GQX.
14. Overall approval: requester.
15. Go-live: DP ART, VXO.

## Output
A tracker table: step, owner, timeline, status (as planned / delay /
implementing / delivered), comment, escalation to requester. Leave timeline,
status, and names blank or "To confirm" unless provided. Hand to
`confluence-writing` or `jira-writing` for publishing after approval.
