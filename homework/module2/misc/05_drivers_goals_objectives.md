# Business Drivers, Goals and Objectives

Definitions follow Module 2 (slides 45 and 47):
- **Driver:** something that creates, motivates and fuels the change.
- **Goal:** an end state a stakeholder intends to achieve.
- **Objective:** a measurable target with a date.

All targets are educated guesses (A-39 to A-43). Baselines are measured in Discovery (A-38, client question 26).

---

## D1. Manual booking is slow and expensive

*About 5,000 hotel rooms and 1,000 taxis a year, booked mostly by hand with a lot of communication (RFP Executive Summary). See Flow 1 in [business_flows.md](business_flows.md).*

**G1. Automated search, booking and change handling**
- By the end of the first year after go-live, 80% of hotel bookings are completed without manual work by a Travel Manager. (A-39)

**G2. Lower travel spend through policy rules, preferred suppliers and combined rides**
- By the end of the first year after go-live, the average cost per room-night and per ride is 15% lower than the 2015 baseline. (A-40)

## D2. EPAM's growth

*19,000 employees in 26 countries, frequent travel, and a system that must "support EPAM's evolution" (RFP Flexibility).*

**G3. A configurable system the Travel Department can change without the vendor**
- From go-live, the Travel Department changes booking rules (price caps, preferred suppliers, approval thresholds) itself, within 1 working day, without a vendor change request. (A-41)
- The Travel Department handles 10–20% yearly growth in bookings without adding staff. (A-41)

*System scalability and availability under growth are NFRs (RFP Scalability, Disaster Recovery), not business objectives.*

## D3. No single accurate view of bookings and costs

*The RFP's high-level objective: "the sole source of accurate Hotel and Transport bookings", plus centralized reporting and financial budgeting.*

**G4. A single source of truth for bookings, with central reporting**
- From go-live, financial reports (spend vs budget, committed costs) are available on demand in the Administration Portal, instead of being compiled by hand over several days. (A-42)
- Within 6 months of go-live, at least 98% of booking costs match the supplier invoice and CTC without manual correction. (A-42)

## D4. Employee experience and safety while travelling

*Simple and intuitive booking, and support during disruptions (RFP key aspects; Flows 4 and 5).*

**G5. Simple self-service for employees, and reliable support during disruptions**
- Within 6 months of go-live, employee satisfaction with booking rises from the Discovery baseline to at least 4 out of 5. (A-43)
- Travel issues (support tickets plus feedback in the BMS) fall by 50% compared with the Discovery baseline, and 90% are resolved within 4 hours. (A-43)

---

## Objective owners

Taken from the RACI ([04_raci.md](04_raci.md)):

- **Head of Travel Department:** G1, G2, G3, G5
- **Finance:** G4
- **Sponsor:** reviews all objectives at the go/no-go decision and after go-live
