# Module 2 Homework: Business Architecture

**Project:** Booking Management System (BMS) for EPAM: hotel and transport bookings
**Role:** Solution Architect on the vendor side, responding to EPAM's RFP of June 10, 2016
**Author:** [Viktoryia Gruzitskaya] · **Version:** 1.0 · **Date:** December 2026

**Homework tasks** and where each is answered:

| # | Task | Section |
|---|---|---|
| 1 | Identify and list stakeholders (name, role, group, main concerns, views) | [2](#2-stakeholders) |
| 2 | Classify the stakeholders and create a power/interest matrix | [3](#3-classification-and-powerinterest-matrix) |
| 3 | Identify the stakeholders' responsibilities and create a RACI | [4](#4-responsibilities-raci) |
| 4 | Identify business drivers, goals and objectives | [5](#5-business-drivers-goals-and-objectives) |
| 5 | Functional decomposition (main epics / functional zones) | [6](#6-functional-decomposition) |

---

## 1. Scenario and approach

EPAM wants a vendor to build, host and support a **SaaS Booking Management System**. It will be the **single source of accurate hotel and transport bookings**. The system has three portals:
- an **Employees Portal**;
- an **Administration Portal**, for the Travel Department;
- a **Suppliers Portal**, for suppliers that aren't integrated.

It integrates with:
- **CTC** (Cost Tracking Center), the source of trips and booking requirements;
- **UPSA** (employee data) and **SSO**;
- external hotel booking systems and **Uber**.

Example business flows showing how the system will be used are in [business_flows.md](misc/business_flows.md).

**Approach:**
- **Path:** identify the stakeholders → classify them → collect concerns and requirements → define viewpoints → build the catalogue and map. Then come the RACI, drivers, goals and objectives, and the functional decomposition.
- **Gaps in the RFP:** make an educated guess, based on similar projects, industry practice and public sources, and log it as an **assumption (A-xx)**. Important assumptions are confirmed with the client. Section 7 lists the key ones.

---

## 2. Stakeholders

| ID | Name | Role | Group | Main concerns | Views |
|---|---|---|---|---|---|
| S01 | Project Sponsor | VP of Operations / Administration (A-08) | EPAM executive management | Measurable cost reduction (travel spend and manual effort); ROI and payback; total cost of ownership; spend visibility; scaling with growth without more staff; risks: vendor lock-in, data protection, duty of care | Business case; drivers → goals → objectives; roadmap; KPI dashboard; top risks |
| S02 | Head of Travel Department | Business owner of the travel process (A-26) | EPAM Travel Department | Meeting cost targets; travel policy compliance; handling growth without more staff; service quality; smooth transition for the team; rules changeable without the vendor | Context diagram; as-is vs to-be process; functional decomposition; booking lifecycle; KPI mockups; roadmap; RACI |
| S03 | Travel Managers | Daily operators of bookings, central and regional (A-07) | EPAM Travel Department | Less manual work; accurate bookings from one source; rules they configure themselves; quick handling of conflicts and disruptions; all statuses at a glance; adoption by employees and suppliers | Booking lifecycle; process flows; Admin Portal wireframes; report mockups; business rules catalogue; notification matrix |
| S04 | Employees | Business travellers; users of the Employees Portal | All business units, 26+ countries | The booking is valid on arrival; accurate status; timely notifications; access from a phone; SSO; no double data entry | Employee journey; simple status flow; Employees Portal prototype; notification list; user guide |
| S06 | Approvers | Project and delivery managers who own the budget | EPAM delivery units | Few approvals (exceptions only); approving quickly from email or a phone; clear cost and policy information; budget not exceeded | Approval flow; notification list |
| S07 | Finance | Accounts Payable, FP&A, cost accounting, billing; CFO as escalation point | EPAM Finance | Reports on time that are reliable and reconcilable; costs on the right projects and cost centres; suppliers paid correctly; audit trail; currencies and VAT | Report mockups; metric glossary; data lineage of cost figures; cost-relevant lifecycle; roles and permissions |
| S08 | Procurement | Commercial owner of the vendor and supplier contracts | EPAM Procurement | Fair vendor selection; contract, SLA and total cost of ownership; supplier contracts and negotiated rates | Commercial proposal; SLA; supplier onboarding process |
| S09 | Legal / DPO | Data protection and contracts | EPAM Legal | Data Protection Act / GDPR; data processing agreement; where data is stored; how long it is kept | Personal data flow; hosting location; retention policy |
| S10 | Information Security | Security approval of the vendor and the solution (A-12) | EPAM InfoSec | TLS 1.2+; SSO and access control; vendor security assessment; penetration tests; audit logging | Security architecture; deployment and network view; roles and permissions |
| S11 | EPAM IT Support | First-line support (A-13) | EPAM IT | A clear support process and escalation to the vendor; runbooks; few tickets | Support model; runbooks; SLA |
| S12 | CTC owner and team | Owners of the Cost Tracking Center | EPAM IT | Extra work that must be funded (A-29); CTC stability under frequent calls; a stable, versioned interface; CTC stays the master for trips | Interface specification; data flow; merge-conflict flow; integration test plan |
| S13 | UPSA owner and team | Owners of the employee data system (A-02) | EPAM IT | Load on their API; security of personal data; a stable interface | Interface specification; data mapping |
| S14 | SSO / Identity team | Owners of single sign-on | EPAM IT | A standard sign-in protocol; security; low onboarding effort | Authentication flow; role mapping |
| S15 | HR / Duty of care | Responsible for traveller safety (A-19) | EPAM HR | Knowing where travellers are during a disruption | Traveller location report |
| S16/S17 | Manual suppliers | Small or local hotels and transport providers without an API (A-16) | External | Easy upload with no IT skills; fair selection rules; paid on time; prices kept confidential; clear booking requests | Suppliers Portal mockups; simplified lifecycle; upload template; onboarding guide |
| S18/S19 | Integrated suppliers | Uber for Business and hotel booking platforms (A-14, A-15) | External | API used according to their terms; a commercial agreement (A-36); booking volume; correct payment | Their API documentation; our interface specification; sequence diagrams |
| S25–S32 | Vendor delivery team (us) | Account Manager, Delivery Manager, SA, BA, Tech Lead, QA, DevOps, Data Architect | Vendor | Clear, stable scope; timely access to EPAM people and systems; a realistic timeline and budget; third-party API dependencies; achievable NFRs | Per role: roadmap and RAID log (DM); context, component and deployment views (SA, TL); data model and lineage (DA); test strategy (QA) |

**Minor stakeholders** (minimal effort): local travel agencies that lose business (S21, A-18); EPAM clients, who get travel costs rebilled (S22, A-17); competitors (S23); shareholders (S24); SMS and email providers (S20, A-21). Delegates who book for others (S05) are covered by the Employees (S04).

*The full catalogue, with responsibilities, stakeholder requirements and engagement for each stakeholder, is in [02_stakeholder_catalog.md](misc/02_stakeholder_catalog.md). The identification questionnaire is in [01_stakeholder_identification.md](misc/01_stakeholder_identification.md).*

---

## 3. Classification and power/interest matrix

### 3.1 Classification

Categories: Customer · End user · Sponsor · SME · Supplier · Project team.

| ID | Stakeholder | Classification | Power | Interest | Quadrant |
|---|---|---|---|---|---|
| S01 | Project Sponsor | Sponsor | High | Medium | Keep satisfied (engage at decision points) |
| S02 | Head of Travel Department | Customer (business owner), SME | High | High | **Key player** |
| S03 | Travel Managers | End user, SME | Medium | High | Keep informed (involve actively) |
| S04 | Employees | End user | Low (individually) | High | Keep informed |
| S06 | Approvers | End user | Medium | Medium | Keep informed |
| S07 | Finance | End user, SME | Medium | Medium-High | Keep informed (involve in reporting) |
| S08 | Procurement | Customer (commercial) | Medium-High | Low-Medium | Keep satisfied |
| S09 | Legal / DPO | SME | High (can block go-live) | Low | Keep satisfied |
| S10 | Information Security | SME | High (can block go-live) | Low-Medium | Keep satisfied |
| S11 | EPAM IT Support | End user | Low | Medium | Keep informed |
| S12 | CTC owner and team | SME, internal supplier | High | Medium | Keep satisfied (manage closely during integration) |
| S13 | UPSA owner and team | SME, internal supplier | Medium | Low | Keep satisfied |
| S14 | SSO / Identity team | Internal supplier | Medium | Low | Keep satisfied |
| S15 | HR / Duty of care | End user (reports) | Low | Medium | Keep informed |
| S16/S17 | Manual suppliers | Supplier, end user | Low individually | High | Keep informed |
| S18/S19 | Integrated suppliers | Supplier | High | Low | Keep satisfied |
| S25–S32 | Vendor delivery team | Project team | High | High | **Key player** |
| S20–S24 | Minor stakeholders | Various | Low | Low | Minimal effort |

### 3.2 Power/interest matrix

```
  POWER (Influence)
    ▲
    │  KEEP SATISFIED                        │  KEY PLAYERS
    │  → Communicate (high level)            │  → Engage (manage closely)
    │                                        │
High│  S18/S19 Uber and hotel platforms      │  S02 Head of Travel Department
    │  S09 Legal / DPO                       │  S25–S32 Vendor delivery team
    │  S10 Information Security              │
    │  S12 CTC owner and team  ──────────────┼─► (closely during integration)
    │  S01 Sponsor  ─────────────────────────┼─► (at decision points)
    │  S08 Procurement                       │
    │  S14 SSO / Identity team               │
    │  S13 UPSA owner and team               │
    ├────────────────────────────────────────┼────────────────────────────────────────
    │  MINIMAL EFFORT                        │  KEEP INFORMED
    │  → Inform                              │  → Communicate (low level)
    │                                        │
    │  S21 Local travel agencies (monitor)   │  S03 Travel Managers (involve actively)
    │  S23 Competitors (monitor)             │  S07 Finance (involve in reports)
 Low│  S22 EPAM clients                      │  S06 Approvers / budget owners
    │  S24 EPAM shareholders                 │  S16/S17 Manual suppliers
    │  S20 Notification providers            │  S04 Employees
    │                                        │  S15 HR / Duty of Care
    │                                        │  S11 EPAM IT Support (L1)
    └────────────────────────────────────────┴───────────────────────────────────────► INTEREST (Impact)
                      Low                                        High
```

### 3.3 Engagement strategy

| Quadrant | Stakeholders | How we engage |
|---|---|---|
| **Key players: Engage** | S02, vendor team | Steering and status meetings, requirements workshops, milestone demos, sign-off of requirements and UAT |
| **Keep satisfied: Communicate (high level)** | S01, S12, S18/S19, S09, S10, S08, S13, S14 | Sponsor: monthly steering committee and go/no-go reviews. CTC: data-contract workshops and integration syncs. Legal and InfoSec: early review of data flows and security, formal review before go-live. Procurement: proposal, contract, SLA. Platforms: check that our use case is allowed, and get sandbox access. |
| **Keep informed: Communicate (low level)** | S03, S07, S06, S16/S17, S04, S15, S11 | Travel Managers: process workshops, wireframe reviews, UAT, regional key users. Finance: reporting workshop and report mockups. Employees: survey, focus group, pilot. Suppliers: 3–5 representatives, onboarding guide, pilot. |
| **Minimal effort: Inform** | S20–S24 | Monitor only (local agencies, competitors), or no active engagement |

**Borderline decisions:**
- **Sponsor (S01):** Keep satisfied rather than Key player. They have high power but little interest in daily details, and the Head of Travel Department acts as their delegate.
- **CTC (S12):** Keep satisfied. They are on the critical path but interested only in the integration.
- **Travel Managers (S03):** Keep informed rather than Key player. They have high interest, but sign-off sits with the Head of Travel Department.

*Details: [03_power_interest_matrix.md](misc/03_power_interest_matrix.md).*

---

## 4. Responsibilities (RACI)

**Phase:** Discovery, from the RFP response to the go/no-go decision for delivery (A-38).

**R** = Responsible (does the work) · **A** = Accountable (owns and signs off; exactly one per activity) · **C** = Consulted · **I** = Informed

**Roles:**
- **EPAM:**
  - **SP** Sponsor · **HTD** Head of Travel Department · **TM** Travel Managers · **APR** Approvers · **EMP** Employees (representatives) · **FIN** Finance
  - **PRC** Procurement · **CMP** Legal/DPO and InfoSec · **CTC** CTC team · **IT** UPSA, SSO and IT Support
- **External:** **SUP** suppliers (see the footnotes).
- **Vendor:** **AM** Account Manager · **DM** Delivery Manager · **SA** Solution Architect · **BA** Business Analyst · **DA** Data Architect · **TL** Tech Lead · **QD** QA and DevOps leads

| # | Activity | SP | HTD | TM | APR | EMP | FIN | PRC | CMP | CTC | IT | SUP | AM | DM | SA | BA | DA | TL | QD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | **Initiation** | | | | | | | | | | | | | | | | | | |
| 1 | Discovery kick-off and plan | I | C | I | | | | I | | I | | | C | **R/A** | C | C | | | |
| 2 | Stakeholder analysis and engagement plan | | C | | | | | | | | | | C | **A** | R | R | | | |
| | **Business analysis** | | | | | | | | | | | | | | | | | | |
| 3 | Business drivers, goals, objectives and KPIs | **A** | C | | | | C | | | | | | C | I | R | R | | | |
| 4 | As-is process analysis | | **A** | C | | C | C | | | C | | C¹ | | I | I | R | | | |
| 5 | Requirements elicitation | | C | C | C | C | C | | C | C | C | C¹ | | **A** | R | R | C | | |
| 6 | To-be process, booking lifecycle, business rules | | **A** | C | C | | C | | | C | | | | I | C | R | C | | |
| 7a | Booking and supplier reports | | **A** | C | | | C | C | | | | | | | I | R | R | | |
| 7b | Financial reports and metric definitions | I | C | | | | **A** | | | C | | | | | I | R | R | | |
| 8 | Non-functional requirements | | **A** | | | | | | C | | C | | | I | R | | | C | C |
| | **Integration and data** | | | | | | | | | | | | | | | | | | |
| 9 | CTC integration analysis and data contract | | I | C | | | | | | R | | | | I | **A** | C | R | C | |
| 10 | UPSA and SSO integration analysis | | | | | | | | C | | R | | | I | **R/A** | | C | C | |
| 11 | Third-party API feasibility and proof of concept | | I | | | | | C | | | | C² | | I | **A** | | C | R | |
| 12 | Data protection and security review | I | I | | | | | | **A** | | C | | | I | R | | R | | C |
| | **Solution and planning** | | | | | | | | | | | | | | | | | | |
| 13 | High-level solution architecture | | I | | | | | | C | C | C | | | I | **R/A** | C | C | C | C |
| 14 | Functional decomposition and MVP scope | I | **A** | C | | | | | | | | | | C | C | R | | C | |
| 15 | Estimation and delivery roadmap | | I | | | | | | | | | | I | **R/A** | R | C | C | R | C |
| 16 | RAID log, assumptions, client questions | | C | | | | | | | | | | I | **A** | R | R | C | C | |
| 17 | Commercial proposal | | | | | | | I | | | | | **R/A** | R | C | | | | C |
| | **Closure** | | | | | | | | | | | | | | | | | | |
| 18 | Discovery results and go/no-go | **A** | C | I | | | C | C | I | I | I | I³ | C | R | R | I | I | I | |
| 19 | Contract signature for delivery | **A** | | | | | C | R | C | | | | R | C | | | | | |

**Supplier footnotes:**
- ¹ 3–5 representative manual suppliers, contacted through the Travel Managers.
- ² Uber and the hotel platforms: confirm the use case and provide sandbox access.
- ³ Optional.

*Details and review decisions: [04_raci.md](misc/04_raci.md).*

---

## 5. Business drivers, goals and objectives

**Definitions:**
- **Driver:** what motivates the change.
- **Goal:** the end state to achieve.
- **Objective:** a measurable target with a date.

The RFP gives no targets, so all numbers are assumptions (A-39 to A-43). We will check them against baselines measured in Discovery.

```mermaid
flowchart LR
    D1["D1 Manual booking is slow and expensive"] --> G1["G1 Automated search, booking and change handling"]
    D1 --> G2["G2 Lower travel spend"]
    D2["D2 EPAM's growth"] --> G3["G3 Configurable without the vendor"]
    D3["D3 No single accurate view of bookings and costs"] --> G4["G4 Single source of truth and central reporting"]
    D4["D4 Employee experience and safety"] --> G5["G5 Simple self-service and support in disruptions"]
```

| Driver | Goal | Objectives |
|---|---|---|
| **D1. Manual booking is slow and expensive:** about 5,000 rooms and 1,000 taxis a year, booked mostly by hand | **G1.** Automated search, booking and change handling | By the end of the first year after go-live, **80%** of hotel bookings are completed without manual work by a Travel Manager. *(A-39)* |
| | **G2.** Lower travel spend through policy rules, preferred suppliers and combined rides | By the end of the first year after go-live, the average cost per room-night and per ride is **15% lower** than the 2015 baseline. *(A-40)* |
| **D2. EPAM's growth:** 19,000 employees in 26 countries, and the system must "support EPAM's evolution" | **G3.** A system the Travel Department can configure without the vendor | From go-live, booking rules are changed by the Travel Department **within 1 working day**, without a vendor change request. The department handles **10–20%** yearly growth in bookings **without adding staff**. *(A-41)* |
| **D3. No single accurate view of bookings and costs** (the RFP's "sole source of accurate bookings") | **G4.** A single source of truth, with central reporting | From go-live, financial reports are **available on demand**, instead of being compiled by hand over several days. Within 6 months, **at least 98%** of booking costs match the supplier invoice and CTC. *(A-42)* |
| **D4. Employee experience and safety while travelling** | **G5.** Simple self-service, and reliable support during disruptions | Within 6 months of go-live, employee satisfaction reaches **at least 4 out of 5**, from a baseline survey run in Discovery. Travel issues **fall by 50%**, and **90%** are resolved within 4 hours. *(A-43)* |

**Owners of the objectives:**
- **Head of Travel Department:** G1, G2, G3, G5.
- **Finance:** G4.
- **Sponsor:** reviews all of them at the go/no-go decision.

*Details: [05_drivers_goals_objectives.md](misc/05_drivers_goals_objectives.md).*

---

## 6. Functional decomposition

**What the decomposition covers:**
- What the system does, down to epics only.
- NFRs and technical components are out of scope.

```
BMS
├── F01 Trip requirements and change management
├── F02 Search and prioritisation
├── F03 Booking lifecycle and approval
├── F04 Transport management
├── F05 Supplier and inventory management
├── F06 Rules and configuration
├── F07 Notifications and alerts
├── F08 Reporting
├── F09 Disruption management
├── F10 User and access management
├── F11 Cost and payment tracking
└── F12 Support and monitoring
```

| ID | Functional area | Epics | Channels |
|---|---|---|---|
| F01 | Trip requirements and change management | Receive new requirements from CTC · apply changes and cancellations · amend requirements in the BMS · merge by policy and raise conflicts · send statuses back to CTC | Background; Employees and Admin portals (amend) |
| F02 | Search and prioritisation | Search integrated and uploaded inventory · rank by requirements and rules · propose the best option · re-propose after a rejection or change | Background; Employees and Admin portals |
| F03 | Booking lifecycle and approval | Accept or reject · approve (automatically within policy) · book automatically or manually · change or cancel · view and print | Employees and Admin portals |
| F04 | Transport management | Pick-up and drop-off locations with override · book with Uber · book manually where there is no Uber · combine rides | Employees and Admin portals |
| F05 | Supplier and inventory management | Onboard suppliers · agreements and negotiated rates · upload availability and prices · confirm manual requests · feedback and supplier rating | Suppliers Portal; Admin and Employees portals |
| F06 | Rules and configuration | Ranking rules and preferred suppliers · price caps and distance limits · approval thresholds and steps · reference data (offices, currencies, rates) | Admin Portal |
| F07 | Notifications and alerts | Status updates by email and SMS · conflict and exception alerts · work queue for the Travel Manager | Background; Admin Portal |
| F08 | Reporting | Booking reports · supplier performance · financial reports · KPIs for the objectives · exports to Finance | Admin Portal; exports |
| F09 | Disruption management | Identify affected travellers · rebook in bulk · list where travellers are now | Admin Portal |
| F10 | User and access management | SSO sign-in · employee data from UPSA · roles and access · audit log · data retention and personal data requests | All portals |
| F11 | Cost and payment tracking | Costs, fees and currencies · allocation to projects and cost centres · invoice matching · payment status · actual costs to CTC | Admin Portal (Finance); background |
| F12 | Support and monitoring | Support tools · monitoring of integrations and background processing · reprocessing of failures | Admin Portal (support); background |

**Coverage:** every RFP functional requirement, every step of the 7 business flows, all 12 context diagram flows, goals G1–G5 and the main concerns of each stakeholder map to at least one area.

**Key design decisions:**
- **Portals are not areas.** The RFP's "Employees Portal" and "Administration Portal" sections were split across the areas they describe.
- **Areas are named by function, not by supplier.** Uber is an integration inside F04, so a second taxi provider adds an integration but no new area.
- **A Travel Manager swapping the hotel belongs to F03, not F01.** The booking changed, but the trip (the need) didn't.
- **Cost tracking (F11) and support and monitoring (F12) are separate areas.** They came from Finance's concerns and from areas that have no screens: without monitoring, a failure there is silent.

*Area cards, the channel matrix, full traceability and all design decisions are in [06_functional_decomposition.md](misc/06_functional_decomposition.md).*

---

## 7. Key assumptions and open questions

**Key assumptions** (the top ones, out of 49):
1. The trip and its budget are approved in CTC. The BMS approves bookings only by exception: within policy, approval is automatic. *(A-04, A-05)*
2. CTC is the master for trips, requirements and budgets, and the BMS is the master for bookings. *(A-31)*
3. The CTC API exists but needs extensions, which EPAM funds. *(A-29)*
4. UPSA provides employee data through its API. *(A-02)*
5. Payment happens outside the BMS. The BMS tracks "Paid" and matches invoices to bookings, with no accounting-system integration. *(A-09, A-33, A-46)*
6. EPAM signs the agreements with Uber and the hotel platforms. Uber isn't available everywhere, and manual suppliers cover the rest. *(A-36, A-37)*
7. A separate Discovery phase, ending with a go/no-go decision, comes before delivery. *(A-38)*

**Open questions:** 15 prioritised questions for EPAM, grouped by topic, are in [questions_for_client.md](../questions_for_client.md). The most important ones are:
- the sponsor and the success metrics;
- where trips and bookings are approved;
- how payment works;
- the CTC API and data ownership.

*The full log of 49 assumptions and 32 questions is in [assumptions.md](../assumptions.md).*

---

## Appendix: working files

| File | Content |
|---|---|
| [00_my_drafts.md](misc/00_my_drafts.md) | My first drafts, before review |
| [01_stakeholder_identification.md](misc/01_stakeholder_identification.md) | Answers to the stakeholder identification questionnaire |
| [02_stakeholder_catalog.md](misc/02_stakeholder_catalog.md) | Full stakeholder catalogue |
| [03_power_interest_matrix.md](misc/03_power_interest_matrix.md) | Matrix, engagement strategy, borderline decisions |
| [04_raci.md](misc/04_raci.md) | RACI with checks, deviations and review decisions |
| [05_drivers_goals_objectives.md](misc/05_drivers_goals_objectives.md) | Drivers, goals and objectives |
| [06_functional_decomposition.md](misc/06_functional_decomposition.md) | Functional decomposition: cards, matrix, traceability, design decisions |
| [business_flows.md](misc/business_flows.md) | 7 example business flows |
| [../questions_for_client.md](../questions_for_client.md) | Prioritised questions and key assumptions for the client |
| [../assumptions.md](../assumptions.md) | Full assumption log |
| [../Business_Architecture_-_Homework.md](../hw_sources/Business_Architecture_-_Homework.md) | RFP text |
