# Module 2, Step 4: RACI Matrix (Discovery Phase)

**Technique:** RACI (Module 2, slides 36–40).

**Phase:** **Discovery.** We are the vendor's SA (A-01). Discovery runs from the RFP response to the decision to go ahead with delivery (A-38).

- **R (Responsible):** does the work. There can be several per activity.
- **A (Accountable):** owns the result and signs it off; the decision maker. **Exactly one per activity.**
- **C (Consulted):** provides input or expertise. Two-way communication.
- **I (Informed):** is told about progress or the outcome. One-way communication.

## Roles (columns)

| Code | Role | Side | Catalogue ID |
|---|---|---|---|
| SP | Project Sponsor (VP of Operations / Administration) | EPAM | S01 |
| HTD | Head of Travel Department | EPAM | S02 |
| TM | Travel Managers / regional coordinators | EPAM | S03 |
| APR | Approvers / budget owners (project and delivery managers) | EPAM | S06 |
| EMP | Employees (representatives / focus group) | EPAM | S04 |
| FIN | Finance | EPAM | S07 |
| PRC | Procurement | EPAM | S08 |
| CMP | Compliance: Legal / DPO and Information Security | EPAM | S09, S10 |
| CTC | CTC owner and team | EPAM | S12 |
| IT | EPAM IT: UPSA, SSO, IT Support | EPAM | S11, S13, S14 |
| SUP | Suppliers: manual supplier representatives (S16/S17); Uber and the hotel platforms (S18/S19). The footnotes say which is meant in each cell. | External | S16–S19 |
| AM | Account Manager / Presales lead | Vendor | S25 |
| DM | Delivery Manager / PM | Vendor | S26 |
| SA | Solution Architect (us) | Vendor | S27 |
| BA | Business Analyst | Vendor | S28 |
| DA | Data Architect | Vendor | S32 |
| TL | Tech Lead | Vendor | S29 |
| QD | QA and DevOps leads | Vendor | S30, S31 |

## RACI matrix

| # | Activity | SP | HTD | TM | APR | EMP | FIN | PRC | CMP | CTC | IT | SUP | AM | DM | SA | BA | DA | TL | QD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | **Initiation** | | | | | | | | | | | | | | | | | | |
| 1 | Discovery kick-off and plan (scope, timeline, team) | I | C | I | | | | I | | I | | | C | **R/A** | C | C | | | |
| 2 | Stakeholder analysis and engagement plan | | C | | | | | | | | | | C | **A** | R | R | | | |
| | **Business analysis** | | | | | | | | | | | | | | | | | | |
| 3 | Business drivers, goals, objectives and KPIs | **A** | C | | | | C | | | | | | C | I | R | R | | | |
| 4 | As-is process analysis (current manual booking) | | **A** | C | | C | C | | | C | | C¹ | | I | I | R | | | |
| 5 | Requirements elicitation (workshops, interviews, surveys) | | C | C | C | C | C | | C | C | C | C¹ | | **A** | R | R | C | | |
| 6 | To-be process, booking lifecycle and business rules (prioritisation, approvals, merge policy) | | **A** | C | C | | C | | | C | | | | I | C | R | C | | |
| 7a | Booking and supplier reports: requirements and mockups | | **A** | C | | | C | C | | | | | | | I | R | R | | |
| 7b | Financial reports and metric definitions (spend vs budget, committed costs, currencies, cost allocation) | I | C | | | | **A** | | | C | | | | | I | R | R | | |
| 8 | Non-functional requirements (performance, availability, security) | | **A** | | | | | | C | | C | | | I | R | | | C | C |
| | **Integration and data** | | | | | | | | | | | | | | | | | | |
| 9 | CTC integration analysis and data contract (fields, keys, delivery of changes, write-back, data ownership) | | I | C | | | | | | R | | | | I | **A** | C | R | C | |
| 10 | UPSA and SSO integration analysis | | | | | | | | C | | R | | | I | **R/A** | | C | C | |
| 11 | Third-party API feasibility and proof of concept (Uber, hotel platforms) | | I | | | | | C | | | | C² | | I | **A** | | C | R | |
| 12 | Data protection and security review (personal data flows, vendor security assessment) | I | I | | | | | | **A** | | C | | | I | R | | R | | C |
| | **Solution and planning** | | | | | | | | | | | | | | | | | | |
| 13 | High-level solution architecture | | I | | | | | | C | C | C | | | I | **R/A** | C | C | C | C |
| 14 | Functional decomposition (epics) and MVP scope | I | **A** | C | | | | | | | | | | C | C | R | | C | |
| 15 | Estimation and delivery roadmap | | I | | | | | | | | | | I | **R/A** | R | C | C | R | C |
| 16 | RAID log, assumptions and questions for the client | | C | | | | | | | | | | I | **A** | R | R | C | C | |
| 17 | Commercial proposal (pricing, SLA, hosting and support model) | | | | | | | I | | | | | **R/A** | R | C | | | | C |
| | **Closure** | | | | | | | | | | | | | | | | | | |
| 18 | Presentation of discovery results and go/no-go for delivery | **A** | C | I | | | C | C | I | I | I | I³ | C | R | R | I | I | I | |
| 19 | Contract signature for delivery | **A** | | | | | C | R | C | | | | R | C | | | | | |

**SUP footnotes:**
- ¹ **3–5 representative manual suppliers** (for example key hotels near large EPAM offices), contacted **through the Travel Managers**. The goal is to validate A-34 (upload template) and A-35 (onboarding).
- ² **Uber and the hotel platforms:** confirm that our use case is allowed under their terms, and get sandbox access and credentials for the proof of concept (A-15, A-36).
- ³ *Optional:* selected key suppliers are informed about the outcome and the next steps (pilot).

## Checks

- **Exactly one A per activity:** ✅ (20 of 20)
- **At least one R per activity:** ✅
- **Every column has at least one entry:** ✅
- **Where the A sits:** the Sponsor has 3 (goals, go/no-go, contract). The Head of Travel Department has 5: the business content (rows 4, 6, 7a, 8, 14: process, rules, booking and supplier reports, NFRs, scope). **Finance has 1** (financial reports, 7b). Vendor roles own the vendor work: DM 5, SA 4, AM 1. Compliance has 1 (the security review). External parties (SUP) are never A or R, only C or I.

## Deviations from the standard RACI (slides 38–39)

- **The SA takes on additional responsibilities.** Because this is presales/discovery, the SA is Responsible for the stakeholder analysis, the business goals and the RAID log, which a BA or DM would usually own.
- **A Data Architect is added.** The CTC sync, data ownership (A-31) and financial reporting need dedicated data expertise. This is the same case as the slide 39 example.
- **The Tech Lead is only part-time in Discovery:** only for the proof of concept, the architecture review and the estimation. Developers aren't involved yet.
- **Employees and manual suppliers take part only through representatives** (a focus group and surveys for employees; 3–5 key suppliers), not individually.

### Involved through representatives or only in some activities

- **Manual suppliers (S16/S17):** 3–5 representative suppliers are **Consulted** during the as-is analysis and requirements elicitation, contacted through the Travel Managers, to validate A-34 and A-35. Full onboarding and the pilot happen in Delivery and Transition.
- **Uber and the hotel platforms (S18/S19):** **Consulted** only during the API feasibility check and proof of concept: confirming the use case is allowed and getting sandbox access. Procurement handles the commercial agreements (A-36).
- **Approvers (S06):** **Consulted** during requirements elicitation and the design of the approval workflow (rows 5–6), because the exceptions-only approval model (A-05) changes their work directly.

### Not in this RACI

- **HR / Duty of Care (S15):** their requirement (traveller location during disruptions, A-19) is collected through the Head of Travel Department. They'll be involved directly in Delivery.
- **Local travel agencies, EPAM clients, competitors, shareholders, notification providers** (S20–S24): not involved in Discovery activities.
- **Delegates (S05):** covered by the Employees (S04).

## Review decisions

1. **Reporting is split into two activities (7a, 7b).** One A per row would otherwise force a single owner for all reports. **Finance is Accountable for the financial reports and metric definitions (7b)**, because they own the financial numbers (S07). The **Head of Travel Department stays Accountable for the booking and supplier reports (7a)**. The Head of Travel Department keeps 5 A's. That is consistent with their role as the business owner (Key player, A-26), and the work behind each A is done by the vendor's BA and Data Architect.
2. **NFRs (row 8): A = Head of Travel Department, kept as is.** NFRs are the client's requirements, so the client accepts the quality targets. The SA is Responsible for proposing and justifying them.
3. **One phase (Discovery) only.** Slide 40 asks for "a particular project phase". Delivery and Transition are out of scope for this homework.
