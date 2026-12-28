# Functional Decomposition: Booking Management System (BMS)

The decomposition stops at **epics** (Module 2, slide 75: "just the main epics/functional zones; no need in full WBS").

**Three views, kept apart:**
- **Portals are channels.** They are listed in the channel matrix, not as functional areas.
- **NFRs** (performance, availability and so on) are covered in Module 3.
- **Technical components** come later, in SAD section 7.1.2.

**Sources:** the RFP functional requirements, [business_flows.md](business_flows.md), goals G1–G5 in [05_drivers_goals_objectives.md](05_drivers_goals_objectives.md), and stakeholder concerns in [02_stakeholder_catalog.md](02_stakeholder_catalog.md). The first draft is in [00_my_drafts.md](00_my_drafts.md).

---

## 1. Decomposition tree

```
BMS
├── F01 Trip requirements and change management
│     ├── Receive new trip requirements from CTC
│     ├── Apply changes and cancellations from CTC
│     ├── Amend requirements in the BMS
│     ├── Merge changes by policy and raise conflicts
│     └── Send booking statuses back to CTC
├── F02 Search and prioritisation
│     ├── Search integrated and manually uploaded inventory
│     ├── Rank options by requirements and rules
│     ├── Propose the best option
│     └── Re-propose after a rejection, requirement change or rule change
├── F03 Booking lifecycle and approval
│     ├── Accept or reject a proposal
│     ├── Approve or decline a booking
│     ├── Book automatically or manually
│     ├── Change or cancel a booking
│     └── View and print booking details
├── F04 Transport management
│     ├── Manage pick-up and drop-off locations
│     ├── Book rides automatically (Uber)
│     ├── Book rides manually
│     └── Find and confirm combined rides
├── F05 Supplier and inventory management
│     ├── Onboard manual suppliers
│     ├── Maintain supplier agreements and negotiated rates
│     ├── Upload availability and prices
│     ├── Confirm manual booking requests
│     └── Collect feedback and rate suppliers
├── F06 Rules and configuration
│     ├── Maintain ranking rules and preferred suppliers
│     ├── Maintain price caps and distance limits
│     ├── Maintain approval thresholds and approval steps
│     └── Maintain reference data
├── F07 Notifications and alerts
│     ├── Notify employees about status changes
│     ├── Alert Travel Managers about conflicts and exceptions
│     └── Keep a work queue of bookings needing action
├── F08 Reporting
│     ├── Produce booking reports
│     ├── Produce supplier performance reports
│     ├── Produce financial reports
│     ├── Track KPIs for the business objectives
│     └── Export data to Finance
├── F09 Disruption management
│     ├── Identify affected travellers
│     ├── Rebook in bulk
│     └── Show where travellers are now
├── F10 User and access management
│     ├── Sign in with SSO
│     ├── Load employee data from UPSA
│     ├── Manage roles and access
│     ├── Keep an audit log
│     └── Apply data retention and handle personal data requests
├── F11 Cost and payment tracking
│     ├── Record booking costs, fees and currencies
│     ├── Allocate costs to projects and cost centres
│     ├── Match supplier invoices to bookings
│     ├── Track payment status
│     └── Send actual costs to CTC
└── F12 Support and monitoring
      ├── Provide support tools
      ├── Monitor integrations and background processing
      └── Reprocess failed messages and bookings
```

---

## 2. Functional area cards

### F01 Trip requirements and change management
- **Purpose:** keep the BMS requirements in step with the business trips in CTC.
- **Epics:**
  - Receive new trip requirements from CTC (trip, dates, location, budget limits).
  - Apply changes and cancellations from the frequent CTC updates.
  - Amend requirements in the BMS: an employee in the Employees Portal, or a Travel Manager in the Administration Portal.
  - Merge changes using the merge policy. When a CTC change conflicts with an amendment or with a booking already made, raise a conflict for the Travel Manager.
  - Send booking statuses back to CTC.
- **Actors:** CTC team (S12); Employees (S04); Travel Managers (S03), who amend requirements and resolve conflicts.
- **Channels:** none (background) for the CTC sync. Employees Portal and Administration Portal for amendments. Conflicts reach the Administration Portal through F07.
- **Triggered by:** a CTC update (external system), or a user amendment.
- **Integrations:** CTC.
- **Source:** RFP "Changes Management", "Supplier Search and Prioritization" (requirements "could be amended by appropriate employee… or by Travel Manager"), and the Integration key aspect; Flows 1, 4, 5.
- **Supports goals:** G1, G4.
- **Assumptions:** A-27, A-28, A-29, A-30, A-31.

### F02 Search and prioritisation
- **Purpose:** find the best hotel option for each requirement automatically.
- **Epics:**
  - Search the integrated hotel platforms and the inventory uploaded by manual suppliers.
  - Rank the options by how well they match the requirements and the Travel Manager's rules.
  - Propose the best option to the employee.
  - Re-propose when the employee rejects an option, the requirements change, or the rules change.
- **Actors:** Employees (S04), who receive the proposals; Travel Managers (S03), who own the rules.
- **Channels:** Employees Portal (the proposal); Administration Portal (the ranked options).
- **Triggered by:** a new or changed requirement (F01), a rejection (F03), or a rule change (F06).
- **Integrations:** external hotel booking systems.
- **Source:** RFP "Supplier Search and Prioritization"; Flows 1, 2, 4.
- **Supports goals:** G1, G2.
- **Assumptions:** A-14, A-16.

### F03 Booking lifecycle and approval
- **Purpose:** take a booking from Proposed to Booked or Canceled, whether it is automatic or manual.
- **Epics:**
  - Accept or reject a proposed booking.
  - Approve or decline: automatically within policy, otherwise by the approver.
  - Book automatically with integrated suppliers, or manually: the Travel Manager sends the request through web forms, and the supplier confirms it (F05).
  - Change or cancel a booking, including manually changing the selected hotel.
  - View and print booking details, statuses and confirmations.
- **Actors:** Employees (S04) and delegates; Approvers (S06); Travel Managers (S03).
- **Channels:** Employees Portal and Administration Portal.
- **Triggered by:** a user (accept, approve, change) or the system (automatic approval and booking).
- **Integrations:** external hotel booking systems (booking).
- **Source:** RFP "Approval and Booking", "Changes Management" (manual hotel change), and "Employees Portal" (view, confirm, print); Flows 1, 2, 4.
- **Supports goals:** G1, G5.
- **Assumptions:** A-04, A-05, A-06, A-24.
- **Note:** the "Paid" stage is tracked in F11.

### F04 Transport management
- **Purpose:** organise rides, automatically where Uber operates and manually elsewhere, and combine them where possible.
- **Epics:**
  - Load pick-up and drop-off locations from CTC, and let employees and Travel Managers override them.
  - Book rides automatically with Uber.
  - Book rides manually with local transport suppliers where Uber isn't available.
  - Find combined-ride candidates and confirm them with the Travel Manager.
- **Actors:** Employees (S04); Travel Managers (S03); Uber (S18/S19); manual transport suppliers (S16/S17).
- **Channels:** Employees Portal (location override) and Administration Portal.
- **Triggered by:** a new or changed transport requirement (F01), or a user override.
- **Integrations:** Uber for Business.
- **Source:** RFP "Support Transport Suppliers", "Transport Combining Opportunities", "3rd Party Transport Suppliers"; Flow 3.
- **Supports goals:** G1, G2.
- **Assumptions:** A-15, A-36, A-37, A-44.
- **Note:** transport bookings use the same lifecycle as hotels (F03). F04 holds only what is specific to transport.

### F05 Supplier and inventory management
- **Purpose:** let suppliers that aren't integrated offer their inventory and handle manual bookings, and manage supplier terms and quality.
- **Epics:**
  - Onboard manual suppliers. Each supplier sees only its own data.
  - Maintain supplier agreements and negotiated rates.
  - Upload hotel availability and prices, and transport prices, using the standard template.
  - Receive and confirm manual booking requests.
  - Collect employee feedback per booking and rate suppliers.
- **Actors:** manual hotel and transport suppliers (S16/S17); Travel Managers (S03); Procurement (S08); Employees (S04), who give feedback.
- **Channels:** Suppliers Portal; Administration Portal (onboarding, agreements); Employees Portal (feedback).
- **Triggered by:** a user (a supplier upload or confirmation, an agreement update, or employee feedback).
- **Integrations:** none.
- **Source:** RFP "3rd Party Hotel Suppliers", "3rd Party Transport Suppliers", and "Employees Portal" (feedback); Procurement's concerns; Flows 1 (step 10), 2, 3 (step 5).
- **Supports goals:** G2, G3.
- **Assumptions:** A-16, A-34, A-35, A-36.

### F06 Rules and configuration
- **Purpose:** let the Travel Department change how the system behaves without the vendor changing code.
- **Epics:**
  - Maintain ranking rules and preferred suppliers.
  - Maintain price caps and distance limits per city or office.
  - Maintain approval thresholds and approval steps.
  - Maintain reference data: offices, cities, airports, currencies and exchange rates.
- **Actors:** Travel Managers (S03); Head of Travel Department (S02); Finance (S07), who supplies exchange rates.
- **Channels:** Administration Portal; file import (exchange rates).
- **Triggered by:** a user, or a reference data import.
- **Integrations:** UPSA (office locations, A-47).
- **Source:** RFP "Administration Portal", "Supplier Search and Prioritization" (custom rules), "Approval and Booking" ("ability to change and extend booking process"), and the Flexibility key aspect; Flow 6.
- **Supports goals:** G2, G3.
- **Assumptions:** A-05, A-32, A-41, A-47.
- **Note:** extending the lifecycle with new stages is a modifiability NFR (Module 3). Here only the configurable approval steps are functional.

### F07 Notifications and alerts
- **Purpose:** tell the right person when something changes or needs action.
- **Epics:**
  - Notify employees about booking status changes by email and SMS.
  - Alert Travel Managers about conflicts, failed bookings and exceptions.
  - Keep a work queue of bookings that need manual action.
- **Actors:** Employees (S04); Travel Managers (S03).
- **Channels:** email and SMS; Administration Portal (alerts and work queue).
- **Triggered by:** system events from F01, F03, F04, F09 and F11.
- **Integrations:** SMS and email providers.
- **Source:** RFP "Approval and Booking" (notifications), "Changes Management" (alerts), "Administration Portal" (visibility of statuses); Flows 1, 3, 4, 6.
- **Supports goals:** G1, G5.
- **Assumptions:** A-21.

### F08 Reporting
- **Purpose:** give the Travel Department, Finance and the Sponsor one accurate view of bookings, suppliers, costs and progress against the objectives.
- **Epics:**
  - Produce booking detail reports, including out-of-policy bookings.
  - Produce supplier performance reports (volume, price, feedback rating).
  - Produce financial reports: spend vs budget, committed costs, currencies.
  - Track KPIs for the business objectives: automation rate, cost per room-night and per ride, matching accuracy, issue counts and resolution time.
  - Export data to Finance on a schedule.
- **Actors:** Travel Managers (S03); Head of Travel Department (S02); Finance (S07); Procurement (S08); Sponsor (S01).
- **Channels:** Administration Portal (including the read-only Finance role); scheduled exports.
- **Triggered by:** a user or a schedule.
- **Integrations:** none (the exports are files, A-33).
- **Source:** RFP "Reporting Capabilities" and the Cost Reduction key aspect; objectives A-39 to A-43; Flow 6.
- **Supports goals:** G2, G4. Also measures G1–G5.
- **Assumptions:** A-25, A-32, A-33, A-39 to A-43, A-45.

### F09 Disruption management
- **Purpose:** handle many affected trips at once during a major disruption.
- **Epics:**
  - Identify the travellers affected by a disruption.
  - Rebook hotels and transport in bulk.
  - Provide a list of where travellers are now, for duty of care.
- **Actors:** Travel Managers (S03); HR (S15).
- **Channels:** Administration Portal.
- **Triggered by:** a burst of CTC changes, or a Travel Manager declaring a disruption.
- **Integrations:** CTC (through F01), the hotel platforms and Uber (through F03 and F04).
- **Source:** RFP Performance key aspect ("major disruption situations"); Flow 5.
- **Supports goals:** G5.
- **Assumptions:** A-19, A-49.
- **Note:** the performance itself is an NFR (Module 3).

### F10 User and access management
- **Purpose:** control who can use the system, what they can do, and how their personal data is handled.
- **Epics:**
  - Sign in with SSO.
  - Load employee data from UPSA.
  - Manage roles and access: employees, delegates, approvers, Travel Managers, Finance, support and suppliers.
  - Keep an audit log of administrative actions.
  - Apply data retention rules, and handle personal data requests (export or delete one person's data).
- **Actors:** all users; SSO and UPSA owners (S13, S14); Information Security (S10); Legal / DPO (S09).
- **Channels:** all portals (sign-in); Administration Portal (administration).
- **Triggered by:** a user, a UPSA data update, or a schedule (retention).
- **Integrations:** SSO, UPSA.
- **Source:** RFP "Employees Portal" (SSO), the Integration key aspect (UPSA, SSO), the Data Security NFR (Data Protection Act); Legal and InfoSec concerns.
- **Supports goals:** G3, G5.
- **Assumptions:** A-02, A-11, A-12, A-24, A-45, A-48.

### F11 Cost and payment tracking
- **Purpose:** keep an accurate, reconcilable record of what every booking costs, who pays for it and whether it has been paid.
- **Epics:**
  - Record booking costs, cancellation and change fees, currencies and VAT.
  - Allocate costs to projects and cost centres, including costs rebilled to clients.
  - Match supplier invoices to bookings and flag differences.
  - Track payment status: "Paid" is set by Finance manually or by file import.
  - Send actual costs to CTC.
- **Actors:** Finance (S07); Travel Managers (S03); CTC team (S12).
- **Channels:** Administration Portal (Finance role); file import (invoices, payment status); background (CTC write-back).
- **Triggered by:** a booking or cancellation (F03), a user or file import (invoices, Paid), or a schedule (write-back).
- **Integrations:** CTC.
- **Source:** RFP "Approval and Booking" (the Paid stage) and the Cost Reduction key aspect ("financial budgeting"); Finance's concerns; Flows 1 (step 9), 4 (cancellation fee).
- **Supports goals:** G4.
- **Assumptions:** A-09, A-17, A-28, A-32, A-33, A-42, A-46.

### F12 Support and monitoring
- **Purpose:** notice problems before users do, and help support teams resolve them.
- **Epics:**
  - Provide support tools for EPAM IT L1 and the vendor's L2/L3, for example looking up a booking or seeing integration errors.
  - Monitor integrations and background processing, and alert support. For example: no CTC update within the expected interval, failed bookings, undelivered notifications, a failed UPSA load.
  - Reprocess failed integration messages and bookings once the cause is fixed.
- **Actors:** EPAM IT Support (S11); vendor support (L2/L3).
- **Channels:** Administration Portal (support role); alerts to support.
- **Triggered by:** a system event (a failure or a missing update), or a user (support staff).
- **Integrations:** all (monitored).
- **Source:** the context diagram ("Admin and Support"); Flow 7; DD-6.
- **Supports goals:** G1, G5.
- **Assumptions:** A-13.

---

## 3. Channel × functional area matrix

| Area | Employees Portal | Administration Portal | Suppliers Portal | Background (no screens) |
|---|---|---|---|---|
| F01 Trip requirements and change management | ✓ (amend) | ✓ (amend, conflicts) | | ✓ |
| F02 Search and prioritisation | ✓ | ✓ | | ✓ |
| F03 Booking lifecycle and approval | ✓ | ✓ | | ✓ (automatic approval and booking) |
| F04 Transport management | ✓ | ✓ | | ✓ |
| F05 Supplier and inventory management | ✓ (feedback) | ✓ | ✓ | |
| F06 Rules and configuration | | ✓ | | ✓ (rates import) |
| F07 Notifications and alerts | | ✓ | | ✓ (email, SMS) |
| F08 Reporting | | ✓ | | ✓ (scheduled exports) |
| F09 Disruption management | | ✓ | | |
| F10 User and access management | ✓ (sign-in) | ✓ | ✓ (sign-in) | ✓ (UPSA load, retention) |
| F11 Cost and payment tracking | | ✓ (Finance role) | | ✓ (imports, CTC write-back) |
| F12 Support and monitoring | | ✓ (support role) | | ✓ (monitoring) |

---

## 4. Traceability

### 4.1 RFP requirement → area

| RFP requirement | Area(s) |
|---|---|
| Supplier Search and Prioritization | F02, F06 (rules), F01 (amend requirements) |
| Approval and Booking | F03, F06 (approval steps), F07, F11 (Paid) |
| Approval and Booking: "ability to change and extend booking process" | F06 (approval steps); NFR modifiability (Module 3) |
| Changes Management | F01, F03 (manual hotel change), F07 |
| 3rd Party Hotel Suppliers | F05 |
| Support Transport Suppliers | F04 |
| Transport Combining Opportunities | F04 |
| 3rd Party Transport Suppliers | F05 (prices), F04 (manual booking) |
| Employees Portal: view details and status | F03 |
| Employees Portal: confirm reservations | F03 |
| Employees Portal: view and print | F03 |
| Employees Portal: SSO | F10 |
| Employees Portal: feedback | F05 |
| Administration Portal | channel for F01, F03–F09, F11, F12 |
| Reporting Capabilities | F08 |
| Key aspect Cost Reduction ("financial budgeting") | F08, F11 |
| Key aspect Integration (CTC, UPSA, SSO) | F01, F10, F11 |
| Key aspect Flexibility | F06 |
| Key aspect Performance (major disruption) | F09 (function); NFR (Module 3) |
| NFR Data Security (Data Protection Act) | F10 (retention, personal data requests); the rest is NFR |

### 4.2 Business flow step → area

| Flow | Steps → area |
|---|---|
| 1 Automatic hotel booking | 1 outside the BMS (CTC) · 2 F01 · 3–4 F02 (rules F06) · 5 F02, F07 · 6 F03 (sign-in F10) · 7–8 F03 · 9 F11 · 10 F05 |
| 2 Manual hotel | 1 F05 · 2 F02, F03 · 3 F03, F05 (supplier confirms) · 4 F11 |
| 3 Transport | 1 F01, F04 · 2–3 F04 · 4 F04, F07 · 5 F05 (prices), F04 (manual booking) |
| 4 Trip change | 1 outside the BMS (CTC) · 2–3 F01 (re-proposal F02, alert F07) · 4 F03, F11 (cancellation fee) · 5 F07 |
| 5 Major disruption | 1 F01 · 2 NFR (performance) · 3–4 F09 |
| 6 Administration and reporting | 1 F06 · 2 F07 · 3 F08 |
| 7 Support | 1 F10 (SSO; L1 support itself is outside the BMS) · 2 F12 |

### 4.3 Context diagram flow → area

| # | Diagram flow | Area(s) |
|---|---|---|
| 1 | CTC → BMS: hotel and transport requirements | F01 |
| 2 | Employees → CTC: review and update trip details | outside the BMS |
| 3 | Employees → Employees Portal: review and accept bookings | F03 |
| 4 | Administration Portal → Travel Department: alerts and notifications | F07 |
| 5 | Travel Department → Administration Portal: manage bookings | F03, F04, F09 |
| 6 | Travel Department → Administration Portal: configuration and rules | F06 |
| 7 | Administration Portal → Travel Department: reports | F08 |
| 8 | Admin and Support → IT Support | F10, F12 |
| 9 | BMS → External Hotel Booking Systems | F02 (search), F03 (booking) |
| 10 | BMS → External Transport Booking Systems | F04 |
| 11 | Hotel suppliers → Suppliers Portal: upload availability | F05 |
| 12 | Transport suppliers → Suppliers Portal: upload prices | F05 |

**What the diagram doesn't show:**
- the inside of the BMS box: F01, F02, F07, F09, F11 and F12 have no box of their own;
- the BMS → CTC write-back (F01, F11, A-28);
- UPSA and SSO (F10);
- the SMS and email providers (F07);
- Finance as a user (F08, F11).

### 4.4 Goal → area

| Goal | Delivered by | Measured by (F08 KPIs) |
|---|---|---|
| G1 Automated search, booking and change handling | F01, F02, F03, F04, F07, F12 | Share of bookings with no manual work (A-39) |
| G2 Lower travel spend | F02, F04 (combined rides), F05 (rates, rating), F06, F08 | Cost per room-night and per ride (A-40) |
| G3 Configurable without the vendor | F05 (supplier onboarding), F06, F10 | Rule changes made without a change request; bookings per Travel Manager (A-41) |
| G4 Single source of truth and reporting | F08, F11 | Report availability; share of costs matching invoice and CTC (A-42) |
| G5 Employee experience and safety | F03, F07, F09, F12 | Feedback score, issue count and resolution time (A-43) |

### 4.5 Stakeholder concern → area

| Stakeholder | Main concern (from the catalogue) | Area(s) |
|---|---|---|
| S01 Sponsor | Measurable cost reduction, ROI | F08 (KPIs) |
| S02 Head of Travel Department | Policy compliance, growth without more staff | F06, F08 (out-of-policy report) |
| S03 Travel Managers | Less manual work, see all statuses, quick conflict handling | F02, F03, F07, F09 |
| S04 Employees | Valid booking on arrival, timely notifications, no double entry | F01, F03, F07 |
| S06 Approvers | Few, clear approval requests | F03, F06 (thresholds) |
| S07 Finance | Reliable, reconcilable numbers, right cost centres, currencies and VAT | F08, F11 |
| S08 Procurement | Supplier contracts and negotiated rates | F05, F08 |
| S09 Legal / DPO | Data protection, how long data is kept | F10 (retention, personal data requests) |
| S10 InfoSec | Access control, audit logging | F10 |
| S11 EPAM IT Support | Clear support process, few tickets | F12 |
| S12 CTC team | Stable interface, CTC stays master | F01 |
| S15 HR | Where travellers are during disruptions | F09 |
| S16/S17 Manual suppliers | Easy upload, confidential prices, clear requests | F05, F10 (own data only) |
| S18/S19 Integrated suppliers | API used according to their terms | F02, F03, F04 (integrations); NFR |

---

## 5. Design decisions

| # | Question | Decision | Why |
|---|---|---|---|
| DD-1 | A Travel Manager swaps the hotel: is that change management (F01) or booking lifecycle (F03)? | **F03** | Ask what changed: the **need** or the **booking** that meets it. F01 handles changes to the need, which come from CTC, the master for requirements (A-31). Swapping the hotel changes the booking, not the trip. The RFP lists it under "Changes Management" because it groups by business topic, not by function. |
| DD-2 | Should Uber have its own area? | **No.** Uber is an integration under F04 "Book rides automatically". | Areas must stay stable when suppliers or technology change (BABOK: *what*, not *how*, *who* or *where*). A second taxi provider then adds an integration but no new area. |
| DD-3 | Are the portals functional areas? | **No.** They are channels (section 3). | The RFP sections "Employees Portal" and "Administration Portal" were redistributed into the functional areas. |
| DD-4 | Search and ranking: one area or two? | **One** (F02). | They are one RFP requirement and always run together. Whether they become one service or two is a design decision for SAD 7.1.2. |
| DD-5 | Does transport need its own booking lifecycle? | **No.** Transport uses F03. | F04 holds only what is specific to transport: locations, combining, and providers with no inventory. |
| DD-6 | How do we notice when a background function stops? | A **monitoring epic** in F12, with alerts to support. | Several areas have no screens (section 3), so a failure is silent and the data goes stale. The time to detect a failure becomes a reliability NFR in Module 3. |
| DD-7 | Does a team role (for example the Data Architect) belong to a functional area? | **No.** Roles are assigned in the RACI. | Areas describe what the system does. Asking "what does each stakeholder need the system to do?" is a useful check, though: it found F11, reference data, data protection and KPI tracking (section 4.5). |
| DD-8 | Should cost tracking be part of the booking lifecycle (F03)? | **No.** It is its own area, F11. | Finance's concerns (cost allocation, invoice matching, currencies, rebilling) and the G4 objective are a separate responsibility from booking. F03 stays about the booking itself. |
| DD-9 | Support and access in one area? | **No.** They are split into F10 (access) and F12 (support and monitoring). | Combined, the area would have 8 epics. Access belongs to security and compliance (InfoSec, DPO). Support belongs to operations (L1, L2/L3). |

---

## 6. Assumptions used

A-02, A-04, A-05, A-06, A-09, A-11, A-12, A-13, A-14, A-15, A-16, A-17, A-19, A-21, A-24, A-25, A-27, A-28, A-29, A-30, A-31, A-32, A-33, A-34, A-35, A-36, A-37, A-39 to A-43, A-44 (ride combining), A-45 (Finance access), **A-46** (invoice matching in the BMS), **A-47** (reference data sources), **A-48** (data retention and personal data), **A-49** (disruption management is functional). All are listed in [assumptions.md](../../assumptions.md).
