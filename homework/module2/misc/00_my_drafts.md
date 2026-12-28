# My Drafts (before review)

My own first versions, kept as a reference. The reviewed stakeholder versions are in [02_stakeholder_catalog.md](02_stakeholder_catalog.md).

---

## Sponsor

*Fully assumed: no such person in the RFP.*

**Category:** Sponsor

**Main concerns:**
- The project is finished on time and the budget is not overspent

**Power / Interest:**
- High power
- Low interest in day-to-day activities

---

## Travel Manager

**Who they are:**
- End user of the Admin Portal
- Part of the Travel Department

**Category:** End user, SME, customer representative (?)

**Responsibilities:**
- Manages hotel and transport bookings
- Maintains rules
- Analyses the reports
- Handles bookings with suppliers who aren't integrated (?)
- Changes pick-up/drop-off locations

**Main concerns:**
- Easy handling of conflicts with CTC *(RFP)*
- Less manual communication with employees and suppliers *(RFP)*
- Ability to change rules and processes themselves *(RFP: "Flexibility" and configurability)*

**Power / Interest:** Key player: high interest and high power
- The service changes their work the most
- They are the travel process owners and seem to be the key users
- They don't finance the project
- They will most likely sign off and approve

**Viewpoints** *(assumption)***:**
- Booking lifecycle
- Admin Portal: use case diagram, UI mockups, report mockups
- Alerts system
- Reports: booking details, suppliers

**Open questions:**
- Are Travel Managers a local role for different EPAM locations?
- Is there a Head of the Travel Department as a main stakeholder?
- Does the Travel Manager approve bookings? If not, who does?

---

## Employees

**Who they are:**
- End users of the Employees Portal
- Users of CTC (existing system)

**Classification:** End user

**Responsibilities:**
- Review and update the business trip in CTC
- Review and accept bookings in the Employees Portal
- Confirm hotel and transport reservations, or reject a proposed option
- Change pick-up/drop-off locations
- Change booking requirements in the Employees Portal
- Give feedback on a specific booking

**Main concerns:**
- The system is highly available (for example, from a phone), so there are no surprises during the trip
- Booking information and status are accurate, so the reservation is valid when the employee arrives
- Booking confirmation is easy to get
- Conflicts with CTC are handled: if I change a trip in CTC, the bookings follow automatically
- Timely notifications
- Little effort: a few clicks, not a long process

**Power / Interest:**
- Power is low individually (there are too many employees), but their collective feedback is important
- Some employees (for example, VPs) may have more power
- Interest is high or moderately high (travelling becomes easier)

**Viewpoints** *(assumption)***:**
- Employee journey (from the trip request in CTC to check-in) and booking status flow
- Employees Portal: UI mockup, prototype
- Notification list
- FAQ

---

## CTC Team

*Partially assumed. Integration with CTC is required, so we need a stakeholder from their side. The exact team is not mentioned in the RFP.*

**Who they are:**
- Owners of CTC
- EPAM employees

**Classification:** SME (how CTC works), supplier (internal, API)

**Responsibilities:**
- Provide the API logic and documentation
- Provide test data
- Provide the format for the export (fields, keys, format of changes)
- Build new features on their side

**Main concerns:**
- We notify them about the requirements for the API and integration early in the project and communicate the timing with them
- Extra work that isn't on their roadmap (should be prioritised and funded by EPAM)
- CTC stability and performance
- Changes in our system shouldn't force changes in CTC
- Support after go-live: who handles incidents at the integration?
- Who is responsible if CTC sends wrong data? (This question should be cleared up at the start.)

**Power / Interest:**
- Power is high: they need to be engaged for the integration, and they are the source of truth for trip/booking data. If they are reluctant to be involved, they can affect the project's success.
- Interest is moderate: they are interested in the integration part

**Viewpoints** *(assumption)***:**
- Context diagram (for example, the one from the RFP, but finalised)
- Interface specification: API contract, data mapping
- Data flow (how our systems interact)
- Integration test plan

**Engagement:**
- Involve them early in discovery
- Share requirements early and agree the timeline with them

---

## Finance Department

*Assumed. Financial reports are mentioned in the RFP. There are some people responsible for budgeting, invoicing clients and auditing.*

**Who they are** *(assumed)***:**
- Accounting team
- Billing team (invoices clients for travel costs)
- Accounts Payable (handles invoices with suppliers and clients)
- Finance department people who use the reports for data analysis and business decisions
- CFO (??)

**Classification:** SME (finance-related), end user of financial reporting

**Responsibilities:**
- Analyse the costs and financial reports
- Pay hotel and transport suppliers (AP) and confirm the "Paid" status (??)
- Assign travel costs to clients
- Define what the reports should contain

**Main concerns:**
- Reports are delivered in a timely manner, the numbers are credible, and it's clear how to validate them
- Suppliers and clients are satisfied (paid on time and billed correctly)
- Audit is correct
- Costs can be allocated to the right projects

**Power / Interest:**
- Not fully clear
- If CFO: power is high, interest is low
- If Billing team: power and interest are moderate

**Viewpoints** *(assumption)***:**
- Report mockups
- Booking lifecycle
- Data flow (to trace back the numbers)

---

## Manual Suppliers

**Who they are:**
- Transport and hotel providers
- Users of the Suppliers Portal

**Classification:** Supplier + end user of the Suppliers Portal

**Responsibilities:**
- Upload prices to the portal (transport suppliers)
- Upload available bookings (hotel providers)
- Accept a unified format for providing updates (both)
- Keep availability and prices up to date
- Confirm or reject booking requests quickly (booking will be done manually, RFP)
- Notify about changes and cancellations quickly
- Once the booking or trip happens, provide us with confirmations and invoices

**Main concerns:**
- Easy to upload data
- Easy to onboard
- No overbooking
- They are given equal chances to be selected/booked (assumption)
- They are paid on time

**Power / Interest:**
- Power is moderate: they are not our clients in the first place, but without their availability and pricing we have nothing to offer
- Interest is high for small suppliers (for them EPAM can be a big client) and moderate for others

**Viewpoints** *(assumption)***:**
- Suppliers Portal mockups
- Booking lifecycle
- Upload template / data format specification

**Not clear:**
- Who onboards them? (probably EPAM)

---

## Business Drivers, Goals and Objectives

**What I identified:**
- **Cost reduction:** less Travel Department work, because there are fewer manual bookings (automatic transport and hotel search)
- **Automation:** enhanced automation to remove existing manual processes
- **Employee satisfaction:** easy booking and changes for business trips, no issues during the trip
- **Finance satisfaction:** easier cost handling, plus analysis of cost savings

**Objectives (one per goal):**
- **G1:** By the end of the first year after go-live, 80% of hotel bookings are completed without manual work by a Travel Manager.
- **G2:** Total travel spend is reduced by 30% thanks to policy rules, preferred suppliers and combined rides.
- **G3:**
  - 10–20% yearly growth does not cause any system interruptions.
  - A growing number of manual suppliers does not cause interruptions in the Suppliers Portal.
- **G4:**
  - Getting financial reports takes seconds instead of days.
  - There are 80% fewer inaccuracies.
- **G5:**
  - Employee satisfaction rises by 50%. To measure this, an initial questionnaire rates the current process.
  - There are 80% fewer issues during travel, and when issues happen, they are resolved 50% faster.

---

## Functional Decomposition

- **Supplier search and ranking:** BMS should receive the requirements from CTC (trigger: CTC update) (trip, dates, location, budget limits) and the rules from the Admin Portal (updated by the Travel Department), search across external and manual suppliers, rank them and return the proposed option.
- **Approval and booking:** The approver should be able to approve the booking. The user should be able to accept the offer or change the booking via the Employees Portal.
- **Changes management:** The system should support frequent integration with CTC to update booking requirements. New requirements, changes to existing requirements and cancellations are driven by the content of these frequent updates. New changes should be merged according to a defined policy; in case of any conflicts, appropriate alerts should be sent to the parties. The system should support the ability to manually change the selected hotel for various reasons as required.
- **3rd party suppliers:** should upload available bookings, pricing and other details via the Suppliers Portal.
- **Support transport supplier (Uber):** integration.
- **Transport combining opportunity:** be able to combine trips.
  - Should the request come from CTC or from the Employees Portal?
  - Should the BMS identify the trips to combine itself?
- **3rd party transport suppliers:**
  - Upload pricing details.
  - Keep track of manual bookings (save the info in the system, include it in reporting).
- **Employees Portal:**
  - Ability to view details of each booking along with its status. All necessary booking information is available and accurate.
  - Ability to confirm hotel and transport reservations.
  - View and print confirmed reservations.
  - Seamless access to the portal via SSO.
- **Feedback system**
- **Configuration:** Travel managers should interact with the system configuration through the Admin Portal.
- **Reporting:**
  - Travel managers should request reporting through the Admin Portal.
  - Finance should request the financial reporting through the Admin Portal?
  - Suppliers reporting.
- **Notification system:** Should be able to send updates on booking status, and notify about any changes or cancellations.
