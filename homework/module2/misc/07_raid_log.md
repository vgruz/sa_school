# Module 2, Step 7: RAID Log

**Purpose:** a log of what came up while we analysed the stakeholders and requirements, so that nothing gets lost. The RAID log is a living document, updated through Discovery and delivery.

| Letter | What it is | How it differs |
|---|---|---|
| **R**isks | A possible event with a negative effect on the solution | It may happen in the future |
| **A**ssumptions | Something accepted as true so that work can go on | If it's wrong, the impact is negative, so each one is checked with the client |
| **I**ssues | A problem that exists today | A risk that has already happened |
| **D**ependencies | Work or input from another party that we need | It's outside our control |

**Scale:** Probability (P) and Impact (I) are rated **H**igh, **M**edium or **L**ow.

**Owners:**
- **EPAM:** HTD = Head of Travel Department, SP = Sponsor, PRC = Procurement, CMP = Legal/DPO and InfoSec, CTC = CTC team, IT = UPSA, SSO and IT Support teams, FIN = Finance.
- **Vendor:** DM = Delivery Manager, SA = Solution Architect, BA = Business Analyst.

---

## Risks

| ID | Risk | P | I | Mitigation | Owner | Related |
|---|---|---|---|---|---|---|
| R-01 | The CTC API lacks the change feed and the write-back, or the CTC team has no capacity to build them. Without requirements there are no bookings. | M | H | Data contract workshop early in Discovery. Agree the CTC roadmap and funding before the delivery contract. Fallback: poll the CTC for changes. | SA | A-29, A-30, DP-01 |
| R-02 | CTC and BMS changes conflict, and a traveller arrives without a valid booking. | M | H | Agree the merge policy with HTD. Send conflict alerts to the Travel Manager. Monitor the sync (F12). | BA | A-27, A-31 |
| R-03 | Background processes fail silently: the sync, notifications, automatic booking. | M | H | Monitoring and alerts for support, and reprocessing of failures (F12). A reliability NFR in Module 3. | SA | F12 |
| R-04 | The terms or API of Uber or the hotel platforms don't allow our use case (booking on behalf of employees, combining rides), or the fees are too high. | M | H | Proof of concept and terms check in Discovery (RACI row 11). Procurement confirms the commercial terms. | SA | A-14, A-15, A-36 |
| R-05 | Manual suppliers don't use the Suppliers Portal, so there is little inventory and the manual work stays. G1 is missed. | M | H | One simple upload template, a pilot with 3–5 suppliers, onboarding by the Travel Department. | HTD | A-16, A-34, A-35 |
| R-06 | Employees keep booking outside the BMS. They have low power individually, but medium power together. | M | H | A survey and pilot group, champions in each region, mobile access, SSO. | HTD | S04, G5 |
| R-07 | Travel Managers resist the change, fearing for their jobs. | M | M | Involve them in workshops and UAT. Present the BMS as relief from routine work. | HTD | A-20 |
| R-08 | Legal or InfoSec block go-live over data protection or data location. | M | H | Data flow and hosting location reviewed early (RACI row 12). EU hosting. | SA | A-11, A-12, DP-06, DP-07 |
| R-09 | Objectives turn out to be unrealistic or can't be measured, because there are no baselines. | H | M | Measure baselines in Discovery. Measure G2 against the options the BMS found for the same search, not against market prices. | SA | A-39 to A-43, I-02 |
| R-10 | The scope grows when open assumptions are rejected: an approval workflow, payment, ERP integration, disruption functions. | M | H | Validate the key assumptions in Discovery. Price the rest as risk. Use change control after the contract. | DM | A-04, A-09, A-33, A-49 |
| R-11 | Uber isn't available in some locations, and EPAM expects a second transport integration. | M | M | Manual transport suppliers cover the gaps. Confirm with the client. | BA | A-37 |
| R-12 | The Sponsor withdraws funding or changes priorities. | L | H | Show progress against the objectives at steering meetings and at the go/no-go decision. | DM | A-08 |
| R-13 | The system is overloaded during a major disruption, with many travellers rebooked at once. | M | M | A peak-load NFR in Module 3. Bulk rebooking (F09). | SA | A-49 |

---

## Assumptions

All **49 assumptions** are logged in [assumptions.md](../../assumptions.md), with the basis for each guess, its impact if wrong, and its status. Every assumption has a matching client question, so a question comes first, and an assumption is logged only while there is no answer. The short, prioritised version for the client is [questions_for_client.md](../../questions_for_client.md).

**Key assumptions:** if one of these is wrong, the scope or the architecture changes the most.

| ID | Assumption | If wrong | Linked risk |
|---|---|---|---|
| A-04, A-05 | The trip is approved in CTC. The BMS approves bookings only by exception. | A full trip-approval workflow in the BMS | R-10 |
| A-09, A-33 | Payment happens outside the BMS, with no ERP integration. | Payment and ERP integration, PCI DSS | R-10 |
| A-29, A-30 | The CTC API exists, and EPAM funds its extensions. Changes arrive close to real time. | Bigger scope, delays, late reaction to changes | R-01 |
| A-31 | CTC is the master for trips, and the BMS is the master for bookings. | A two-way sync with conflict handling on both sides | R-02 |
| A-36 | EPAM signs the agreements with Uber and the hotel platforms. | The commercial model and liability change | R-04 |
| A-38 | A separate Discovery phase, with a go/no-go decision, comes before delivery. | A fixed price straight from the RFP, with the assumptions priced in as risk | R-10 |
| A-49 | Disruption management is a function, not only peak load. | F09 is removed | R-13 |

---

## Issues

| ID | Issue (exists today) | Impact | Action | Owner | Related |
|---|---|---|---|---|---|
| I-01 | The RFP names no people. We can't plan interviews or name stakeholders. | Discovery can't start on time | Ask EPAM for a contact list at kick-off | DM | Section 2 |
| I-02 | The RFP gives no targets or baseline figures. | All objectives are assumptions | Client question 26, and baseline measurement in Discovery | SA | A-39 to A-43 |
| I-03 | Key business rules aren't defined: approval, payment, and the CTC merge policy. | The booking lifecycle can't be finalised | Client questions 2, 5 and 13 | BA | A-04, A-09, A-27 |
| I-04 | The context diagram shows data going only from CTC to the BMS, but cost tracking needs actual costs to go back. | An integration may be missing from scope | Client question 14 | SA | A-28 |
| I-05 | "Major disruption situations" is ambiguous: it may mean only performance, or also functions. | F09 may be out of scope | Client question 32 | BA | A-49 |
| I-06 | The RFP names the Data Protection Act from 2016, but GDPR now applies. | Compliance requirements may be out of date | Confirm the regimes and regions with Legal | SA | A-11 |

---

## Dependencies

| ID | We depend on | Who provides it | Needed for | Needed by | Related |
|---|---|---|---|---|---|
| DP-01 | CTC API extensions (change feed, write-back), funded by EPAM | CTC team | F01, F11 | Integration build | A-29, R-01 |
| DP-02 | UPSA API documentation and test access | IT (UPSA) | F10 | Discovery | A-02 |
| DP-03 | SSO onboarding of the BMS | IT (SSO) | F10 | Integration build | S14 |
| DP-04 | Uber for Business agreement and sandbox | PRC, Uber | F04 | Discovery (proof of concept) | A-36, R-04 |
| DP-05 | Hotel platform agreements and sandbox | PRC, platforms | F02, F03 | Discovery (proof of concept) | A-14, A-36, R-04 |
| DP-06 | Vendor security assessment | CMP (InfoSec) | Go-live | Before go-live | A-12, R-08 |
| DP-07 | Data processing agreement, and a decision on retention versus erasure | CMP (Legal) | F10, contract | Before the contract | A-11, A-48, R-08 |
| DP-08 | Financial report definitions and monthly exchange rates | FIN | F08, F11 | Discovery (definitions), go-live (rates) | A-47, RACI row 7b |
| DP-09 | Supplier onboarding and negotiated rates | HTD, PRC | F05 | Before the pilot | A-35, R-05 |
| DP-10 | Baseline data for the objectives | HTD, FIN | G1 to G5 | Discovery | I-02, R-09 |
| DP-11 | Email and SMS providers | Vendor (third party) | F07 | Integration build | A-21 |
| DP-12 | Go/no-go decision and delivery contract | SP, PRC | The delivery phase | End of Discovery | A-38, RACI rows 18–19 |
