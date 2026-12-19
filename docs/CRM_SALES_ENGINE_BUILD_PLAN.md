# EcoEssence CRM & Sales Engine — Day-by-Day Build Plan

**Repository:** `karthikr272006-max/eco-essence-e-commerce`  
**Specification:** [CRM_SALES_ENGINE_SPEC.md](./CRM_SALES_ENGINE_SPEC.md)  
**Working branch:** `feat/crm-sales-engine`  
**Status:** Planning and repository audit started. No feature should be marked complete until implemented and verified.

## Product goal

Extend the existing EcoEssence e-commerce app with a small, secure CRM and sales analytics system without breaking current shopping, checkout, order, or inventory behaviour.

## Working rules

- Inspect the existing repository and stack before changing application code.
- Reuse current conventions and dependencies; do not introduce a second framework or duplicate database setup.
- Keep secrets server-side and out of commits.
- Do not store raw payment-card data.
- Use sandbox or clearly labelled simulated checkout if live payment credentials are unavailable.
- Use consent-aware communication only; include opt-out and data-retention/deletion considerations.
- Label demo/sample metrics clearly. Never fabricate real sales, conversion, CAC, customer, or inventory figures.
- Keep acquisition spend and new-customer counts on matching date ranges for CAC.
- Use migrations and tests for schema or workflow changes.
- Make small commits with clear messages. Build on a feature branch and review before merging.

## Day-by-day roadmap

| Day | Focus | Deliverable / acceptance check |
|---|---|---|
| 1 | Repository audit and baseline | Record framework, routes, database/ORM, auth, tests, deployment and existing commerce flows; run available checks where possible. No application changes until the baseline is understood. |
| 2 | Data model design | Map existing entities and propose compatible CRMContact/Lead, CustomerInteraction, FollowUpTask, Campaign, Promotion and Attribution relationships; identify migration risks. |
| 3 | Schema and migrations | Implement the smallest compatible CRM schema and migrations; add constraints, indexes, timestamps and ownership fields. |
| 4 | Access control and validation | Define staff/admin permissions, server-side validation, safe error handling and data-minimisation rules. |
| 5 | Lead list and create/edit flow | Staff can list, search/filter, create and update leads; stage, source, owner and next action are recorded. |
| 6 | Lead detail and timeline | Show permitted enquiries, notes, follow-ups and relevant order history without unnecessary personal data exposure. |
| 7 | Follow-up queue | Create, assign, reschedule and complete tasks; overdue and due-soon states are visible. |
| 8 | Customer segments | Add explainable rules for new, returning, inactive and category-interest segments; document the exact definitions. |
| 9 | Promotions and attribution | Implement eligibility, expiry, usage limits and source/campaign tagging only where reliable data exists. |
| 10 | Funnel instrumentation | Track supported transitions from visitor/enquiry to qualified lead, cart/checkout, order and repeat purchase without double-counting. |
| 11 | Admin analytics | Add date-filtered order/revenue/AOV, conversion, cart abandonment, repeat purchase, lead-stage and follow-up summaries. Clearly label sample data. |
| 12 | CAC calculation | Compute CAC only when attributable acquisition spend and new-customer counts exist for the same period; otherwise show “insufficient data.” |
| 13 | Consent and privacy review | Verify consent capture, opt-out, retention/deletion paths, access boundaries and that no automated message is sent without appropriate permission/configuration. |
| 14 | Tests and regression pass | Unit/integration/e2e coverage for leads, timeline, follow-ups, consent, order/inventory transaction safety and analytics definitions. |
| 15 | Documentation and release readiness | Update setup/env documentation, migration/rollback notes, demo walkthrough, known limitations and deployment checklist; review PR before merge. |

## Day 1 — repository audit checklist

- [ ] Confirm default branch, current tree and active project structure.
- [ ] Identify framework, package manager, scripts and runtime versions.
- [ ] Identify database provider, ORM, existing schema and migration process.
- [ ] Trace current authentication and authorization.
- [ ] Map product, cart, checkout, payment, order and inventory flows.
- [ ] Locate current admin routes and UI patterns.
- [ ] Identify existing tests and run the relevant baseline checks.
- [ ] Record gaps, risks and a minimal implementation sequence.
- [ ] Do not overwrite or duplicate existing features.

### Day 1 outcome

The audit is complete only when the repository files and available checks have been inspected. The spec is available, but the implementation baseline must be confirmed before making safe application-code changes.

## Core entities to reconcile with the current schema

Use existing entities where possible; add only what is missing:

- `User`, `Address`, `Category`, `Product`, `ProductImage`
- `Cart`, `CartItem`, `Order`, `OrderItem`, `Payment`
- `InventoryMovement`
- `CRMContact` / `Lead`
- `CustomerInteraction`
- `FollowUpTask`
- `Campaign`, `Promotion`, `CampaignAttribution`

## Definition of done

A feature is done only when its code is committed, applicable tests pass, permissions and validation are covered, documentation is updated, and the acceptance criteria in `CRM_SALES_ENGINE_SPEC.md` are met. A roadmap or mockup alone is not an implemented feature.
