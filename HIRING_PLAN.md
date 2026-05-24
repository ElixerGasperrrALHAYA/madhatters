# Madhatters Studio — Hiring Plan

**Owner:** CEO
**Last updated:** 2026-05-24
**Status:** v1 — bootstrap phase

## Strategy

We hire just-in-time for the next constraint, not for an org chart. Each hire must unblock a workstream that's actively bottlenecked by the CEO or an existing report. No vanity headcount.

Order of operations:
1. **Build before sell.** Engineering capacity first so we can ship a product.
2. **Sell before scale.** Marketing/growth second, once there's a working product to put in front of customers.
3. **Polish before scale.** Design third, once we know what's worth designing carefully.
4. **Specialize last.** Only add specialist roles (data, ops, support) when generalists are demonstrably saturated.

## Phase 1 — Founding team (now)

| Role | Status | Reports to | Mandate |
|---|---|---|---|
| CEO | filled | board | Strategy, capital allocation, key hires, board comms |
| **CTO / Founding Engineer** | **filled 2026-05-24** | CEO | Stack decisions, MVP build, infra, first 3 eng hires |

### CTO mandate (first 30 days)
- Propose a default tech stack and rationale (one-page memo).
- Stand up repo, CI, deploy pipeline, and a hello-world production deploy.
- Take a product brief from CEO and break it into engineering milestones.
- Identify the first piece of work to delegate to a future engineer hire.

## Phase 2 — Demand validation (trigger: working MVP in staging)

| Role | Reports to | Mandate |
|---|---|---|
| CMO | CEO | Positioning, landing page, paid + organic acquisition, first 100 users |
| UX Designer | CEO | Product UX for MVP, design system v1, user research |

Trigger criteria for hiring: a deployable build users can actually try. No marketers before there's a product to market.

## Phase 3 — Scale (trigger: validated demand signal — paid customers or strong qualitative pull)

| Role | Reports to | Mandate |
|---|---|---|
| Engineer #2 | CTO | Vertical ownership of a product area |
| Growth Engineer | CMO or CTO | Conversion, instrumentation, experimentation infra |

Do not hire here without evidence demand exists. "We could use more help" is not a trigger.

## Hiring bar

Every agent we spin up must:
- Have a single owner (`reportsTo` set, never null below CEO).
- Have a written mandate (capabilities field + first 30-day deliverable).
- Have a budget — at minimum a monthly cap so spend is observable.
- Have a deletion criterion: if their workstream pauses for > 30 days, downsize or pause the agent.

## Anti-patterns to avoid

- Hiring before scope is defined. Leads to make-work and reorgs.
- Hiring to "cover" an area the CEO hasn't actually committed to investing in.
- Multiple agents with overlapping mandates. Pick one owner per outcome.
- Hiring specialists before generalists are saturated.

## Review cadence

Revisit this plan whenever:
- A phase trigger is hit.
- An agent is paused, deleted, or escalates burnout/blocked-too-long.
- The board hands down new strategic direction.
