# Module 2, Step 1: Identify Stakeholders (Questionnaire)

**Technique:** Survey/Questionnaire (Module 2, slide 28). We answer each question using three sources:

- **[D]**: the context and scope diagram in the RFP
- **[R]**: the RFP text
- **[A-xx]**: an assumption from [../assumptions.md](../../assumptions.md). These are educated guesses that still need confirmation.

**Our position:** we are the vendor's Solution Architect responding to EPAM's RFP (A-01).

---

## 1. Who is directly involved with the project?

People who build, use, run or decide about the system day to day.

- **Travel Department / Travel Manager** [D][R]: manages bookings, rules and configuration, receives alerts, builds reports. Main admin user (A-07).
- **Employees (business travellers)** [D][R]: review, accept, confirm and print bookings, and give feedback.
- **IT Support (EPAM)** [D]: L1 support for users (A-13).
- **Hotel suppliers** and **transport suppliers** (manual) [D][R]: upload available bookings and prices through the Suppliers Portal (A-16).
- **CTC system owner and team** [D][R]: must provide the API for booking requirements and their frequent updates (A-03).
- **UPSA system owner and team** [R]: provide the employee data API (A-02).
- **SSO / Identity team (EPAM IT)** [R]: SSO integration for the Employees Portal.
- **Vendor delivery team** (us): Delivery Manager/PM, SA, BA, Tech Lead, Developers, QA, DevOps, Support (A-22).
- **Project Sponsor** (EPAM executive) (A-08).
- **Procurement** (EPAM): runs the RFP and the vendor contract (A-10).

## 2. Who is indirectly involved with the project?

People who are not daily users but whose input, approval or systems are needed.

- **Approvers / budget owners** (project and delivery managers): approve out-of-policy bookings (A-05).
- **Finance / Accounting**: supplier payments ("Paid" stage), financial reports, budgeting (A-09).
- **Legal / Data Protection Officer**: Data Protection Act compliance [R], supplier and vendor contracts (A-11).
- **Information Security**: TLS 1.2+ [R], SaaS security assessment (A-12).
- **Uber** [R]: the only integrated transport provider (A-15).
- **External hotel booking system providers** [D]: platform or GDS APIs (A-14).
- **Notification providers** (SMS gateway, email service) (A-21).
- **Delegates / trip coordinators**: book or amend on behalf of travellers (A-24).

## 3. Who may be affected by the project?

People affected *while the project runs*: changes to their work, their time and their systems.

- **Travel Department staff**: their processes change from manual to automated, and they must define rules and policies. They may resist (A-20).
- **CTC and UPSA teams**: extra API work, integration testing, possible changes to their data quality and update frequency.
- **EPAM IT / SSO team**: onboarding a new SaaS application into SSO.
- **Hotel and transport suppliers**: must adopt a new way of working (Suppliers Portal instead of email or phone).
- **Employees**: must learn the new portal and process.

## 4. Who may be affected by the project's outcome?

People affected *after go-live* by how the system works.

- **Employees**: faster booking, statuses they can see, SMS and email notifications. During disruptions they are rebooked faster (A-19).
- **Travel Department**: less routine communication, more control, reports on demand.
- **Finance**: central spend data, better budgeting [R], easier reconciliation, project and client cost allocation (A-17).
- **Approvers**: approve by exception instead of approving everything (A-05).
- **Suppliers**: integrated suppliers (Uber, platforms) gain volume. Manual and local suppliers must stay competitive through the portal.
- **Local travel agencies (TMCs)** currently used: lose volume (A-18).
- **EPAM clients** (where costs are rebilled): more accurate travel cost reporting (A-17).
- **HR / Duty of Care**: can see where travellers are during disruptions (A-19).

## 5. Who gains or loses from the project's success?

| Gains | Loses |
|---|---|
| **Sponsor / EPAM management**: cost reduction and visibility [R] | **Local travel agencies (TMCs)** that EPAM uses today (A-18) |
| **Travel Department**: less manual work, more control | **Hotel and transport suppliers not integrated or not prioritised**: lose EPAM volume when ranking rules favour others |
| **Employees**: self-service, transparency, fewer email threads | **Travel Department staff**, *potentially*: roles may shrink due to automation (A-20) |
| **Finance**: centralised and accurate financial reporting | **Competing bidders**: lose the contract (A-23) |
| **Uber and integrated platforms**: guaranteed channel and volume | **Employees used to choosing freely**: rules enforcement limits their choice |
| **Vendor (us)**: contract, long-term hosting and support revenue | |

## 6. Who wants to complete the project successfully and who doesn't?

**Want success:**
- Sponsor and EPAM management: cost reduction, automation.
- Travel Manager and Travel Department leadership: control, efficiency, reports.
- Finance: budgeting and reporting.
- Employees: easier travel.
- The vendor delivery team and account management.
- Uber and the integrated platforms: more volume.

**May not want it, or may resist:**
- **Travel Department staff** who fear losing their role (A-20).
- **Incumbent local travel agencies** (A-18).
- **Suppliers who don't want to use the portal** (extra effort for them).
- **CTC/UPSA teams**, *passively*: extra work outside their priorities, which risks delays rather than active opposition.
- **Competing vendors** (A-23).

## 7. Who are the suppliers?

**EPAM's suppliers in this project:**
- **Us (the vendor)**: build, host and support the SaaS [R].

**Travel service suppliers (in the system):**
- Hotel suppliers, manual through the Suppliers Portal [D][R] (A-16)
- External hotel booking systems, automatic [D] (A-14)
- **Uber**, automatic [R] (A-15)
- Other transport suppliers, manual [D][R]

**Technology suppliers to us:**
- SMS and email providers (A-21)
- Hosting / cloud provider (to be decided in later modules)

## 8. Who is the user of the end result of the project?

| User group | Portal | Source |
|---|---|---|
| Employees (business travellers) and delegates | Employees Portal | [D][R], A-24 |
| Travel Manager / Travel Department (incl. regional coordinators) | Administration Portal | [D][R], A-07 |
| Approvers / budget owners | Approval actions (email, SMS or portal) | A-05 |
| Hotel and transport suppliers | Suppliers Portal | [D][R], A-16 |
| IT Support (EPAM L1) and vendor Support (L2/L3) | Admin & Support | [D], A-13 |
| Finance (report consumers) | Reports | [R], A-09 |

## 9. Who are the competitors?

- **For the vendor (us):** other software vendors bidding on this RFP (A-23).
- **For the "build" option:** off-the-shelf corporate travel SaaS such as SAP Concur or Egencia, and travel management companies (TMCs) offering managed booking (A-23).
- **Inside the system:** suppliers compete with each other through prioritisation rules (hotels against hotels, Uber against manual transport suppliers).

## 10. Who are the shareholders?

- **EPAM Systems shareholders** (NYSE: EPAM) [R]. They are affected only indirectly, through lower overhead (travel cost) and better margins. They have low interest and no direct involvement, so we monitor them only.
- **The vendor's shareholders**: indirectly, through contract revenue. They are out of scope for stakeholder management.

## 11. Is any local community impacted by the project or its outcome?

The impact is minimal.

- **Local hotels and taxi companies near EPAM and client offices** may gain or lose bookings as volume moves to integrated or prioritised suppliers.
- **EPAM offices hosting visitors** (the destination office) get more predictable arrivals.

There is no meaningful impact on a community beyond that.

## 12. Who has the authority to influence the project or its outcome?

- **Project Sponsor**: budget, scope, priorities (A-08).
- **Travel Manager / Travel Department leadership**: business process owner who defines rules, policies and acceptance (A-07).
- **Procurement**: contract terms and vendor selection (A-10).
- **Legal / DPO** and **Information Security**: can impose compliance and security requirements (A-11, A-12).
- **Finance**: budget control, reporting requirements (A-09).
- **CTC and UPSA owners**: control the main data sources and API design (A-02, A-03).
- **Uber and the external platforms**: their API capabilities and terms limit what we can do (A-14, A-15).

## 13. Who has the authority to make the project succeed?

- **Project Sponsor**: funding and organisational backing (A-08).
- **Travel Manager / Travel Department**: process ownership, adoption, rule configuration (A-07).
- **Vendor Delivery Manager and SA**: delivery and solution quality.
- **CTC team**: a timely and reliable API. CTC is the source of all booking requirements, so the system cannot work without it (A-03).

## 14. Who can make your project fail?

| Who | How it could fail | Source |
|---|---|---|
| Project Sponsor | Withdraws funding or changes priorities | A-08 |
| CTC owner/team | API not delivered, unstable, or poor data quality. No requirements means no bookings | A-03 |
| UPSA / SSO teams | Integration delays block user access and approvals | A-02, [R] |
| Travel Department | Rejects the new process, or doesn't define rules and policies | A-07, A-20 |
| Employees | Low adoption: keep booking outside the system | [R] |
| Hotel and transport suppliers | Don't use the Suppliers Portal, so there is little inventory | A-16 |
| Uber / external platforms | API restrictions, contract terms, API changes | A-14, A-15 |
| Information Security / Legal | Block go-live over security or data protection non-compliance | A-11, A-12 |
| Procurement | Contract delays or disputes | A-10 |
| Vendor team (us) | Poor architecture, missed NFRs (<2s screen load, high availability), delays | [R], A-22 |

---

## Result: consolidated stakeholder candidates

Deduplicated list that feeds the next step: the stakeholder catalogue (Name, Role, Group, Concerns, Views).

| # | Stakeholder | Side | Source | Assumptions |
|---|---|---|---|---|
| S01 | Project Sponsor (VP of Operations / Administration) | EPAM | Assumed | A-08 |
| S02 | Head of Travel Department (business owner) | EPAM | Assumed | A-07, A-26 |
| S03 | Travel Managers / regional travel coordinators | EPAM | D, R | A-07 |
| S04 | Employees (business travellers) | EPAM | D, R | A-06 |
| S05 | Delegates / trip coordinators | EPAM | Assumed | A-24 |
| S06 | Approvers / budget owners (PM, DM) | EPAM | Assumed | A-05 |
| S07 | Finance / Accounting | EPAM | R (implied) | A-09, A-17 |
| S08 | Procurement | EPAM | Assumed | A-10 |
| S09 | Legal / Data Protection Officer | EPAM | R (implied) | A-11 |
| S10 | Information Security | EPAM | R (implied) | A-12 |
| S11 | EPAM IT Support (L1) | EPAM | D | A-13 |
| S12 | CTC system owner and team | EPAM | D, R | A-03 |
| S13 | UPSA system owner and team | EPAM | R | A-02 |
| S14 | SSO / Identity team | EPAM | R | n/a |
| S15 | HR / Duty of Care | EPAM | Assumed | A-19 |
| S16 | Hotel suppliers (manual) | External | D, R | A-16 |
| S17 | Transport suppliers (manual) | External | D, R | A-16 |
| S18 | Uber | External | R | A-15 |
| S19 | External hotel booking system providers | External | D | A-14 |
| S20 | Notification providers (SMS, email) | External | Assumed | A-21 |
| S21 | Local travel agencies (incumbent TMCs) | External | Assumed | A-18 |
| S22 | EPAM clients (cost rebilling) | External | Assumed | A-17 |
| S23 | Competing vendors / off-the-shelf SaaS | External | Assumed | A-23 |
| S24 | EPAM shareholders | External | R | n/a |
| S25 | Vendor Account Manager / Presales lead | Vendor | Assumed | A-22 |
| S26 | Vendor Delivery Manager / PM | Vendor | Assumed | A-22 |
| S27 | Vendor Solution Architect (us) | Vendor | Assumed | A-01 |
| S28 | Vendor Business Analyst | Vendor | Assumed | A-22 |
| S29 | Vendor Tech Lead and Developers | Vendor | Assumed | A-22 |
| S30 | Vendor QA | Vendor | Assumed | A-22 |
| S31 | Vendor DevOps / Support (L2/L3) | Vendor | R (host and support) | A-13, A-22 |
| S32 | Vendor Data Architect | Vendor | Assumed (slide 39 example) | A-22 |

**Result:** S01–S32 were turned into the stakeholder catalogue ([02_stakeholder_catalog.md](02_stakeholder_catalog.md)) and placed on the power/interest matrix ([03_power_interest_matrix.md](03_power_interest_matrix.md)). Minor parties are grouped at the end of the catalogue.
