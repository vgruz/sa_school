# Module 2, Step 2: Stakeholder Catalogue

We build the catalogue one stakeholder at a time. The path we follow (Module 2, slide 25): **identify → classify → concerns and requirements → viewpoints → catalogue and map**.

The candidate stakeholders come from [01_stakeholder_identification.md](01_stakeholder_identification.md). Assumptions are logged in [../assumptions.md](../../assumptions.md).

**Classification categories** (slide 29): Customer · End user · Sponsor · Subject matter expert (SME) · Supplier · Project team
**Power/interest quadrants** (slide 31): Key player (manage closely) · Keep satisfied · Keep informed · Minimal effort

## Summary

| ID | Stakeholder | Group | Classification | Power | Interest | Quadrant |
|---|---|---|---|---|---|---|
| S01 | Project Sponsor: VP of Operations / Administration | EPAM executive management | Sponsor (customer decision maker) | High | Medium | Keep satisfied (manage closely at decision points) |
| S02 | Head of Travel Department | EPAM Travel Department | Customer (business owner), SME | High | High | Key player |
| S03 | Travel Managers / regional travel coordinators | EPAM Travel Department | End user, SME | Medium | High | Keep informed+ (involve actively) |
| S04 | Employees (business travellers) | All EPAM business units | End user | Low (individually) | High | Keep informed |
| S06 | Approvers / budget owners (project and delivery managers) | EPAM delivery units | End user (approvals) | Medium | Medium | Keep informed |
| S07 | Finance department | EPAM Finance (CFO organisation) | End user (reports), SME | Medium | Medium-High | Keep informed (involve in reporting requirements) |
| S08 | Procurement | EPAM Procurement | Customer (commercial) | Medium-High | Low-Medium | Keep satisfied |
| S09 | Legal / Data Protection Officer | EPAM Legal | SME (compliance) | High (can block go-live) | Low | Keep satisfied |
| S10 | Information Security | EPAM InfoSec | SME (security) | High (can block go-live) | Low-Medium | Keep satisfied |
| S11 | EPAM IT Support (L1) | EPAM IT | End user (Admin & Support) | Low | Medium | Keep informed |
| S12 | CTC system owner and team | EPAM IT (CTC product team) | SME, internal supplier | High | Medium | Keep satisfied (manage closely during integration) |
| S13 | UPSA system owner and team | EPAM IT | SME, internal supplier | Medium | Low | Keep satisfied (lighter than CTC) |
| S14 | SSO / Identity team | EPAM IT | Internal supplier | Medium | Low | Keep satisfied |
| S16/S17 | Manual suppliers (hotels and transport providers) | External: small or local suppliers | Supplier, end user | Low individually (significant collectively) | High (local) / Medium | Keep informed |
| S18/S19 | Integrated suppliers: Uber and external hotel booking systems | External: large platforms | Supplier (API provider) | High | Low | Keep satisfied |
| S25–S32 | Vendor delivery team (us) | Vendor (Supplier company) | Project team | High | High | Key player |
| S05, S15, S20–S24 | Minor stakeholders (see the end of the catalogue) | Various | Various | Low | Low–Medium | Minimal effort / Keep informed |

---

## S01: Project Sponsor

| Field | Value |
|---|---|
| **Name** | TBD (fully assumed; the RFP names no sponsor) |
| **Role** | Project Sponsor: VP of Operations / Administration (A-08) |
| **Group** | EPAM executive management. The Travel Department reports to them. |
| **Classification** | Sponsor (also a customer decision maker) |
| **Responsibilities** | Approve the budget and the business case. Sign the contract (with Procurement). Make go/no-go decisions at milestones. Handle escalations. **Remove organisational blockers** (for example, get the CTC and UPSA teams to prioritise the integration work). Champion the change across the company. |
| **Main concerns** | **Measurable cost reduction:** travel spend and manual effort. **ROI and payback period.** **Total cost of ownership** of the SaaS: subscription and support over the years, not only the build. Spend visibility and budgeting. **Scales with company growth** without adding staff. **Risks:** vendor lock-in and vendor reliability, data protection compliance, duty of care during disruptions. **Adoption**, otherwise the investment is wasted. Delivered on time and within budget. |
| **Stakeholder requirements** | A business case with KPIs and targets (savings, automation rate, adoption). KPI and spend reporting. A transparent total-cost-of-ownership and pricing model. SLA commitments from the vendor. Steering-level status reporting. |
| **Power / Interest** | **High / Medium: Keep satisfied**, managed closely at decision points. They have high stakes in the outcome but little interest in daily details. The Head of Travel Department (S02) acts as their delegate. |
| **Engagement** | Monthly steering committee. Milestone and go/no-go reviews. A short KPI and status summary. Escalation path. No operational detail. |
| **Viewpoints** | Business case. Business motivation diagram (drivers → goals → objectives). Context and scope diagram. High-level roadmap. KPI dashboard. Total-cost-of-ownership / budget overview. Summary of the top risks. |
| **Assumptions** | A-08, A-26 |

> The Sponsor's concerns overlap heavily with the **business drivers and goals**. We reuse them in the drivers → goals → objectives section.

## S02: Head of Travel Department

| Field | Value |
|---|---|
| **Name** | TBD |
| **Role** | Head of the Travel Department. Business owner of the travel process on EPAM's side (A-26). |
| **Group** | EPAM Travel Department (management) |
| **Classification** | Customer (business owner / product owner on the client side), SME for travel policy and processes |
| **Responsibilities** | Owns the travel policy and the to-be booking process. Signs off business requirements and user acceptance testing (UAT). Reports travel KPIs and savings to the Sponsor. Leads the department through the change (A-26). |
| **Main concerns** | Meeting the **cost reduction** targets set by the Sponsor. **Travel policy compliance.** A department that is efficient and **handles volume growth without more staff.** Service quality and employee satisfaction. Smooth transition for the team: training, roles, resistance (A-20). Configurability, so policy changes don't need change requests to the vendor. Resilience in **major disruptions.** Vendor delivering on time and within budget. |
| **Stakeholder requirements** | KPI reporting: spend, savings, policy compliance, automation rate, booking turnaround time, satisfaction. Travel policy expressed as configurable rules. Role and permission management for the department. Audit trail of changes and decisions. A transition plan: training, rollout by region. |
| **Power / Interest** | **High / High: Key player (manage closely).** Signs off requirements and acceptance, is the Sponsor's main delegate, and their buy-in drives the department's adoption. |
| **Engagement** | Regular steering and status meetings, requirements workshops, demos at milestones, early involvement in prioritisation. |
| **Viewpoints** | Context and scope diagram. As-is vs to-be business process. Functional decomposition / capability map. Booking lifecycle (state diagram). KPI dashboard mockups. Roadmap / release plan. RACI. Transition and rollout plan. |
| **Assumptions** | A-07, A-20, A-26 |

## S03: Travel Managers / regional travel coordinators

| Field | Value |
|---|---|
| **Name** | TBD (role held by several people, central and regional) |
| **Role** | Daily operators of the travel booking process (A-07) |
| **Group** | EPAM Travel Department (central team and regional/office coordinators) |
| **Classification** | End user (Administration Portal), SME for day-to-day booking operations |
| **Responsibilities** | Manage hotel and transport bookings, both automatic and **manual (web forms)**. Maintain **prioritisation rules** and configuration. Handle **CTC update conflicts and alerts**. Change the selected hotel and **pick-up/drop-off locations** when needed. Work with suppliers who aren't integrated. Analyse reports. Possibly **approve bookings** (A-05). |
| **Main concerns** | **Less manual work** and communication with employees and suppliers. **Accurate bookings** from a single source, with no conflicting versions. Rules they can **configure themselves**, without the vendor or IT. **Quick handling** of conflicts and disruptions. **Seeing all booking statuses** at a glance. **Employees and suppliers adopting the system** (otherwise the manual work comes back). Usable, fast UI (<2s). Possibly worry about their **own role** (A-20). |
| **Stakeholder requirements** | Configure prioritisation rules in the Admin Portal. Dashboard of booking statuses with filters. Alerts on conflicts and status changes (email and SMS). Manual booking forms. Reports on bookings, suppliers and finances (A-25). Bulk or quick rebooking during disruptions. |
| **Power / Interest** | **Medium / High: Keep informed, with active involvement.** They don't fund the project or sign it off (the Head of Travel Department does). Their influence comes from domain expertise, UAT feedback and adoption. As a group, their resistance could derail the rollout. |
| **Engagement** | Process workshops (as-is and to-be), wireframe reviews, UAT participants, key users / champions in each region, regular demos. |
| **Viewpoints** | Booking lifecycle (state diagram). Business process flows: automatic booking, manual booking, change/conflict handling. Admin Portal use cases. UI wireframes / prototypes. Report mockups. Business rules catalogue: prioritisation rules, merge policy. Notification matrix (event → recipient → channel). |
| **Assumptions** | A-05, A-07, A-20, A-25, A-27 |

## S04: Employees (business travellers)

| Field | Value |
|---|---|
| **Name** | TBD (a large group; personas could be used: frequent traveller, occasional traveller, executive) |
| **Role** | Business travellers. Users of the Employees Portal, and of CTC as an existing system. |
| **Group** | All EPAM business units across 26+ countries. Segments: frequent travellers, occasional travellers, executives. |
| **Classification** | End user |
| **Responsibilities** | Review and update trip details in CTC. Review and **accept or reject** proposed bookings (A-06). **Confirm** hotel and transport reservations. **View and print** confirmed reservations. Change booking requirements and **pick-up/drop-off locations** in the Employees Portal (A-24). **Give feedback** on bookings. |
| **Main concerns** | **The booking is valid when I arrive** (hotel and taxi actually ready). Accurate, up-to-date booking status. **Timely notifications** about changes and cancellations. **Access from a phone while travelling**; confirmations can be printed. Easy access through SSO. **No double data entry**: CTC changes flow into bookings automatically. Reasonable comfort and convenience, with the right to reject an option and give feedback. **Help during the trip** when something goes wrong. **Privacy** of personal data. Little effort, few clicks. |
| **Stakeholder requirements** | Self-service portal with booking details and status. Accept, reject and confirm in one click (also from a notification). Email and SMS notifications. Mobile-friendly UI. Printable confirmations. Feedback form linked to the booking. SSO login. |
| **Power / Interest** | **Low (individually) / High: Keep informed.** As a group they have real influence through **adoption**: if they book outside the system, the cost-reduction goals fail. Executives who travel have more influence. Interest is highest for frequent travellers. |
| **Engagement** | Surveys and interviews with frequent travellers during discovery. A focus group of representatives. Prototype reviews. Pilot group. Rollout communication and a user guide. |
| **Viewpoints** | Employee journey (from the trip request in CTC to check-in). Simplified booking status flow. Employees Portal wireframes or prototype. Notification list (what I receive and when). User guide / FAQ. |
| **Assumptions** | A-06, A-24, A-27 |

## S12: CTC system owner and team

| Field | Value |
|---|---|
| **Name** | TBD (partially assumed: the RFP requires a CTC API integration but doesn't name the team) |
| **Role** | Owners of the Cost Tracking Center (CTC): the **product/business owner** (decides the CTC roadmap) and the **CTC development and support team** |
| **Group** | EPAM internal: the team that owns the CTC system |
| **Classification** | SME (CTC processes and data); **internal supplier** (supplies the data and the API we depend on) |
| **Responsibilities** | Provide the CTC API logic and documentation. Agree the **data contract** with us: fields, keys, how changes and cancellations are represented, and how updates are delivered (A-30). Provide a test environment and **test data**; take part in integration testing. **Build any new features** needed on the CTC side: change notifications or a change feed, and receiving actual booking data from us (A-28, A-29). Own the quality of the data at the source. Warn us early about changes to the CTC API. Support the integration on their side after go-live. |
| **Main concerns** | **Extra work that isn't on their roadmap**: it must be prioritised and funded by EPAM (A-29). **CTC stability and performance** under frequent integration calls. A **stable, versioned interface contract**: changes in our system shouldn't force changes in CTC. Clear requirements with enough lead time. **Data ownership:** CTC stays the master for trips, requirements and budgets (A-31). **Security** of employee and trip data shared with an external SaaS. **Clear responsibility for data quality and for incidents at the integration** after go-live. |
| **Power / Interest** | **High / Medium: Keep satisfied**, managed closely during the integration. They are on the critical path: CTC is the **only source of trips and booking requirements**, and without it there is no automated booking. If they are reluctant or short of capacity, the project is delayed. Their interest is limited to the integration; it isn't their project. |
| **Engagement** | Involve them early in discovery. Share requirements early and agree the timeline with them. Joint workshops on the interface and the data contract. Regular integration syncs. Escalate capacity or priority conflicts through the Sponsor (S01). |
| **Viewpoints** | Context diagram (the RFP's, finalised). Interface specification: API contract, data mapping. Data flow diagram (how the systems interact). **Merge conflict resolution flow**: what CTC sends, and what it gets back. Integration test plan. *Later modules:* sequence diagrams of the sync and write-back; security and network view. |
| **Assumptions** | A-03, A-27, A-28, A-29, A-30, A-31 |

> **Data engineering notes for later modules:** idempotent updates, the order in which changes arrive, a reconciliation job between CTC and our system, versioning of the data contract, replaying past updates.

## S16/S17: Manual suppliers (hotels and transport providers)

| Field | Value |
|---|---|
| **Name** | TBD (many external companies) |
| **Role** | Hotels and transport providers that aren't integrated by API, mostly small or local (A-16). Users of the Suppliers Portal. |
| **Group** | External suppliers |
| **Classification** | Supplier; end user of the Suppliers Portal |
| **Responsibilities** | Upload availability and prices: hotels send availability, prices and details; transport providers send prices. Use the portal's form or **template** (A-34). **Keep availability and prices up to date.** Confirm or reject manual booking requests quickly. Tell us about changes and cancellations on their side. Send **confirmations and invoices** for manually handled bookings. |
| **Main concerns** | Upload is easy and quick, with **no IT skills needed**. **Transparent, fair selection rules**, and enough EPAM volume to justify the effort. **Paid on time**, and cancellation terms respected. **Their prices stay confidential** from other suppliers (A-35). Clear booking requests and notifications. Managing **overbooking across several sales channels**. Simple onboarding and login, outside EPAM SSO. |
| **Power / Interest** | **Low individually, significant collectively / High for local suppliers, Medium for others: Keep informed.** Any single supplier can be replaced, but without enough suppliers there's nothing to offer. EPAM can't mandate that they use the portal; it can only offer incentives (volume, fast payment). |
| **Engagement** | **Discovery:** 3–5 representative suppliers are consulted, through the Travel Managers, during the as-is analysis and requirements elicitation (validating A-34 and A-35). **Delivery and Transition:** the Travel Department or Procurement onboards them (A-35). A pilot with key hotels near large EPAM offices. An onboarding guide and FAQ. A support channel. |
| **Viewpoints** | Suppliers Portal mockups. Simplified booking lifecycle: request → confirm or reject → booked → cancelled → paid. Upload template / data format specification. Notification list: booking requests, cancellations, payment status. Onboarding guide. |
| **Assumptions** | A-16, A-34, A-35 |

## S07: Finance department

| Field | Value |
|---|---|
| **Name** | TBD (assumed: the RFP mentions financial reporting and budgeting but names no finance people) |
| **Role** | **Accounts Payable**: pays suppliers. **FP&A / Controlling**: budgets, forecasts, analysis. **Project / cost accounting**: assigns costs to projects. **Billing / Accounts Receivable**: bills travel costs on to clients. **CFO**: head of Finance and escalation point, not actively involved (A-08). |
| **Group** | EPAM Finance (the CFO organisation) |
| **Classification** | End user (financial reports and data); SME (finance processes, cost allocation, accounting and tax rules) |
| **Responsibilities** | Define what the financial reports contain and how the metrics are defined. Analyse travel costs and spend vs budget. Set travel budgets and limits together with the Travel Department. Pay suppliers and confirm the "Paid" status (A-09, A-33). Assign travel costs to projects and cost centres. Bill travel costs on to clients where that applies (A-17). Reconcile booking data with invoices and the ledger; month-end close. Audit and tax compliance. |
| **Main concerns** | Reports are **on time**, the numbers are **reliable and reconcilable**, and it's clear how to validate them. Costs are assigned to the **right projects and cost centres**. Suppliers are **paid on time and correctly**, and clients are billed accurately. **A complete audit trail**, with invoices and supporting documents kept. **Multiple currencies and VAT** handled correctly (A-32). **Cancellation fees** and **committed (unpaid) costs** are visible. Spend vs budget and out-of-policy spend are visible. |
| **Power / Interest** | **Medium / Medium-High: Keep informed**, actively involved in the reporting requirements. They can't stop the project alone, but they can refuse to accept the financial reports and escalate to the CFO. The CFO personally: high power, low interest, reached only through escalation. |
| **Engagement** | A workshop on the reporting requirements and metric definitions. Reviews of the report mockups. User acceptance testing of the financial reports, including reconciliation against real invoices. Periodic updates. |
| **Viewpoints** | Report mockups. Glossary of financial metrics. Data lineage / data flow for the cost figures. Booking lifecycle focused on cost-relevant states (Booked → Cancelled (fee?) → Paid). Roles and permissions matrix (access to cost data). Description of the audit trail. |
| **Assumptions** | A-08, A-09, A-17, A-25, A-32, A-33 |

## S18/S19: Integrated suppliers: Uber and external hotel booking systems

| Field | Value |
|---|---|
| **Name** | Uber (Uber for Business); hotel platforms / GDS such as Booking.com, Expedia or Amadeus. The exact list is to be decided (A-14). |
| **Role** | Suppliers whose search and booking are **automated through their APIs** |
| **Group** | External: large travel platforms |
| **Classification** | Supplier (API provider) |
| **Responsibilities** | Provide API access, credentials, a sandbox and documentation. Process bookings and cancellations made through the API. Return confirmations and status updates. Invoice and bill according to their terms. Announce API changes and deprecations. |
| **Main concerns** | Their API is used **according to their terms**: rate limits, data-use rules. A **commercial agreement** is in place: corporate account, commissions (A-36). Booking volume. Correct and timely payment. Little support effort on their side. API keys are kept secure. |
| **Power / Interest** | **High / Low: Keep satisfied.** We can't change their APIs, terms or prices. Their changes or outages break our integration. EPAM is a small customer for them. **Risk:** Uber doesn't operate in every EPAM location (A-37). |
| **Engagement** | Through their standard partner or developer programmes. Procurement signs the agreements (A-36). Confirm early that our use case is allowed. Monitor their API changelogs. |
| **Viewpoints** | Mostly **we** use **their** artefacts (API documentation). On our side: interface specification (their API mapped to our model), sequence diagrams for search → book → cancel, context diagram. |
| **Assumptions** | A-14, A-15, A-36, A-37 |

## S25–S32: Vendor delivery team (us)

| Field | Value |
|---|---|
| **Name** | TBD (our team) |
| **Role** | **Account Manager / Presales lead**: the client relationship and the commercial proposal. **Delivery Manager / PM**: plan, budget, status, risks. **Solution Architect (us)**: architecture, NFRs, integration design, technical risks. **Business Analyst**: requirements, processes, business rules. **Tech Lead and Developers**: build the system. **QA**: test strategy, integration and acceptance testing. **DevOps / Support (L2/L3)**: hosting, deployments, monitoring, SLA. **Data Architect**: data model, CTC sync and data ownership, reporting. This role is added as in the slide 39 example. |
| **Group** | Vendor (the "Supplier" in the RFP) |
| **Classification** | Project team (the vendor as a company is also a Supplier to EPAM) |
| **Responsibilities** | Analyse, design, build, test, deploy, **host and support** the SaaS (RFP). Manage the RAID log and assumptions. Run the integrations with CTC, UPSA, SSO, Uber and the hotel platforms. Meet the NFRs. |
| **Main concerns** | **Clear and stable scope:** many open assumptions. **Timely access** to EPAM people and systems (CTC, UPSA and SSO sandboxes). A realistic timeline and budget. **Dependencies on third-party APIs.** NFRs that can be achieved (<2s screen loads, high availability). Profitable SaaS hosting and support over the years. A good reference client. |
| **Power / Interest** | **High / High: Key player.** They build and run the system, and their decisions shape it. |
| **Engagement** | Daily inside the team. With EPAM: workshops, demos, status reports, steering committee. |
| **Viewpoints** | Each role sees its own views (slide 34). **DM:** roadmap, WBS, RAID. **SA and Tech Lead:** context, component, deployment and integration views. **Developers:** component and class diagrams. **Data Architect:** data model, data flow and lineage. **QA:** test strategy. **DevOps:** deployment and monitoring views. |
| **Assumptions** | A-01, A-22 |

## Short entries

| ID | Stakeholder | Classification | Main concerns | Power / Interest → Quadrant | Viewpoints | Assumptions |
|---|---|---|---|---|---|---|
| S06 | Approvers / budget owners (project and delivery managers whose budget pays) | End user (approvals) | Few approval requests (exceptions only). Approve quickly from email or a phone. Clear information on the cost and why it's out of policy. Budget not exceeded. | Medium / Medium → **Keep informed** | Approval flow, notification list | A-05 |
| S08 | Procurement | Customer (commercial) | Fair vendor selection. Contract terms, SLA, pricing and total cost of ownership. Supplier contracts and negotiated rates. | Medium-High / Low-Medium → **Keep satisfied** | Commercial proposal, SLA, total cost of ownership, supplier onboarding process | A-10, A-35, A-36 |
| S09 | Legal / Data Protection Officer | SME (compliance) | Compliance with the Data Protection Act / GDPR. A data processing agreement with the vendor. Where data is stored. How long data is kept. Contracts. | High (can block go-live) / Low → **Keep satisfied** | Data flow showing personal data, data inventory, retention policy | A-11 |
| S10 | Information Security | SME (security) | TLS 1.2+. SSO and access control. Vendor security assessment. Penetration tests. Audit logging. Secrets management. | High (can block go-live) / Low-Medium → **Keep satisfied** | Security architecture, deployment / network view, roles and permissions matrix | A-12 |
| S11 | EPAM IT Support (L1) | End user (Admin & Support) | A clear support process and escalation to the vendor. Runbooks and FAQ. Few tickets. | Low / Medium → **Keep informed** | Support model (RACI), runbooks, SLA | A-13 |
| S13 | UPSA system owner and team | SME, internal supplier (the same pattern as CTC, smaller) | Extra work. Load on their API. Security of personal data. A stable interface contract. | Medium / Low → **Keep satisfied** | Interface specification, data mapping | A-02 |
| S14 | SSO / Identity team | Internal supplier | A standard sign-in protocol. Security. Low onboarding effort. | Medium (no SSO, no login) / Low → **Keep satisfied** | Authentication flow (sequence diagram), mapping of roles | n/a |

## Minor stakeholders (one line each)

- **S05 Delegates / trip coordinators:** merged into **Employees (S04)** (A-24).
- **S15 HR / Duty of Care:** need to know where travellers are during disruptions. **Keep informed** (A-19).
- **S20 Notification providers (SMS, email):** a technical dependency that the vendor manages. **Minimal effort** (A-21).
- **S21 Local travel agencies (incumbent):** they lose business, and may be needed during the transition. **Minimal effort, monitor** (A-18).
- **S22 EPAM clients:** affected only indirectly, through travel costs billed on to them. **Minimal effort** (A-17).
- **S23 Competitors** (other bidders, off-the-shelf SaaS): **Minimal effort, monitor** (A-23).
- **S24 EPAM shareholders:** only an indirect effect on margin. **Minimal effort**, no engagement.

---

## Notes

- **Reports:** the expected report content (A-25) also implies a star schema. **Facts:** bookings and costs. **Dimensions:** time, traveller, project/cost centre, office/location, supplier, booking type, status. **Sources:** CTC (project, budget), UPSA (traveller, office, manager) and the booking system itself (bookings, suppliers, feedback). This will be useful in later modules.
