# EcoEssence CRM and Sales Engine — Website Enhancement Specification

## Purpose
Extend the EcoEssence e-commerce application with a lightweight CRM engine, a sales-conversion engine, and business analytics. These features are intended to help measure and improve acquisition efficiency; they do not guarantee lower customer acquisition cost (CAC). CAC improvement must be measured against a defined baseline.

## Website and customer experience
- Responsive product catalogue, category browsing, search, filters, product details, and related-product suggestions.
- Cart, checkout, order confirmation, order history, and order status.
- Transparent consent and communication-preference controls.
- Enquiry or newsletter capture only with clear consent and an opt-out path.

## CRM engine (authorised admin / staff)
- Customer timeline for orders, enquiries, consented interactions, and support notes.
- Lead records with acquisition source, stage, owner, next action, and follow-up date.
- Follow-up queue and reminders.
- Rule-based segments such as new, returning, inactive, or category-interest customers.
- Role-based access, data minimisation, retention, and deletion controls.

## Sales engine
- Funnel: visitor/enquiry -> qualified lead -> cart/checkout -> order -> repeat purchase.
- Promotion and coupon rules with eligibility, expiry, and usage limits.
- Consent-aware abandoned-cart follow-up where permitted.
- Related-product/cross-sell suggestions using explainable rules.
- Campaign/source tagging where reliable attribution data exists.

## Admin analytics and CAC
- Orders, revenue, average order value, conversion rate, cart abandonment, repeat purchase, and stock alerts.
- Leads by stage, follow-ups due, source performance, and campaign outcomes.
- CAC = attributable acquisition spend / new customers acquired during the same defined period.
- Show date range, definitions, and data limitations. Clearly label sample/demo values; never fabricate live metrics.

## Suggested data entities
User, Address, Category, Product, ProductImage, Cart, CartItem, Order, OrderItem, Payment, InventoryMovement, Lead/CRMContact, CustomerInteraction, FollowUpTask, Campaign, Promotion, CampaignAttribution.

## Acceptance criteria
1. Authorised staff can create and update leads and schedule follow-ups.
2. Customer history shows permitted interactions and orders without exposing unnecessary personal data.
3. Order and inventory changes are transaction-safe.
4. Funnel and CAC reports include a date range and explain source-data limitations.
5. Communication respects consent and opt-out.
6. Unit, integration, and end-to-end tests cover core commerce and CRM workflows.
7. Demo figures are visibly labelled as sample data.

## Implementation notes
- First reconcile this specification with the existing repository structure and current stack.
- Keep API keys and provider secrets server-side.
- Never store raw payment-card data.
- Use a payment sandbox or clearly labelled simulated checkout if live credentials are unavailable.
- Start with a minimum viable CRM: lead list, lead detail/timeline, follow-up task queue, and summary analytics. Add automated messaging only after consent, provider configuration, and compliance are addressed.
