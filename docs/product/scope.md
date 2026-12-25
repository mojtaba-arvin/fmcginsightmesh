# Product scope and boundaries

## Scope statement

FMCGInsightMesh focuses on customer and channel intelligence for FMCG businesses. Its product concept analyzes retailer purchases, discounts, payments, visits, and distribution patterns to explain account performance and surface potential retention, growth, and commercial opportunities.

The scope below describes capability areas and boundaries to validate. It is not an implementation plan or architecture decision.

## Included capability areas

### Retailer and purchase behavior

- Organize retailer purchase history and relevant account-level trends.
- Understand changes in purchase frequency, volume, and product mix where authorized data is available.
- Relate purchase changes to relevant commercial context without assuming causation.

### Discount and payment context

- Review discount patterns alongside purchase and account performance.
- Surface changes in payment behavior for appropriate commercial review.
- Keep payment observations distinct from creditworthiness or automated credit decisions.

### Visits and field interactions

- Include relevant visit and interaction context where collected and authorized.
- Help teams interpret field activity alongside account behavior.
- Make gaps in visit records or inconsistent reporting visible.

### Distribution and channel patterns

- Understand distribution coverage and changes across retailers, territories, and channels.
- Identify patterns that may warrant follow-up by commercial or trade-marketing teams.
- Keep distribution observations distinct from campaign attribution or consumer-level behavior.

### Account performance and opportunities

- Provide reviewable account-level context across the included signal areas.
- Surface potential retention and growth opportunities for human investigation.
- Make evidence, assumptions, time periods, and uncertainty visible.

## Explicit exclusions and unresolved boundaries

- **CRM/system of record:** whether this product complements, extends, or replaces CRM capabilities is unresolved.
- **Sales-force automation:** field execution, visit scheduling, order capture, and task management are not established as core product scope.
- **Order management and ERP:** transaction processing, invoicing, inventory control, and order fulfillment are not defined as product capabilities.
- **Marketing campaign intelligence:** campaign design, brand tracking, consumer research, and marketing attribution are outside this account/channel scope.
- **Automated commercial decisions:** automatic price, discount, credit, payment-term, or customer-treatment changes are not authorized by this concept.
- **Guaranteed outcomes:** no guaranteed retention, sales growth, margin improvement, or opportunity conversion is claimed.

## Trust, privacy, and data safeguards to validate

- Lawful authority and purpose for retailer, customer, payment, visit, and commercial data.
- Data minimization, retention, deletion, and access boundaries.
- Tenant and account separation where multiple customers or distributors are involved.
- Transparency about source coverage, missing data, and conflicting records.
- Separation of observed payment behavior from credit or risk conclusions.
- Human accountability for pricing, credit, discount, and customer-relationship decisions.

These are requirements to investigate, not claims that a particular control or compliance posture has already been implemented.

## Open boundaries

The initial FMCG segment, retailer types, distribution model, geography, primary workflow, source-data availability, CRM relationship, commercial model, and expected decision cadence remain unresolved. They should be narrowed through direct discovery rather than assumed in product documentation.
