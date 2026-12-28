# Booking Management System: Questions for EPAM

We reviewed the RFP of June 10, 2016. Answers to these questions let us confirm scope, architecture and estimates.

- Where we already have a working assumption, it is shown, so you can simply confirm or correct it.
- The most important questions come first.
- References such as (A-09) point to our detailed assumption log, which is available on request.

---

## 1. Goals and success

**1. Who is the executive sponsor, and which success metrics matter most?**
We assume the sponsor is the VP of Operations / Administration. Please pick the **top 3 metrics** and, if available, give today's figure:
- share of bookings completed without manual work by the Travel Department
- average cost per room-night and per taxi ride
- Travel Department time spent per booking
- time to produce financial reports, and their accuracy
- employee satisfaction with booking
- number of travel issues, and the time to resolve them

*(A-08, A-39 to A-43)*

**2. Who in the Travel Department owns the booking process and will accept the solution?** How is the department organised across countries? *(A-07, A-26)*

## 2. Approval and payment

**3. Where is a business trip approved: in CTC or in BMS? Who approves a specific booking?**
*Our assumption:* the trip and its budget are approved in CTC. In BMS, bookings within policy are approved automatically, and the budget owner approves the rest. *(A-04, A-05)*

**4. How should payment work? Is it part of BMS, or does it happen outside it, with BMS only tracking the "Paid" status?** Is integration with EPAM's accounting system expected?
*Our assumption:* payment happens outside BMS, with no accounting system integration. Finance sets "Paid" manually or by file import, and BMS matches supplier invoices to bookings. *(A-09, A-33, A-46)*

**5. What do financial reports need?**
- Which currency, and which exchange-rate source?
- Is VAT tracked separately?
- Are travel costs rebilled to clients?
- How should Finance get reports: in the portal, as scheduled exports, or both?

*Our assumption:* reports are in USD and use Finance's monthly exchange rates. *(A-17, A-32, A-45, A-47)*

## 3. Integrations

**6. CTC API:**
- Does it already exist?
- Which extensions are needed, and who builds and funds them?
- How are changes delivered (events, a change API or batch), and how often?

*Our assumption:* the API exists but needs extensions, funded by EPAM. *(A-29, A-30)*

**7. CTC and BMS data ownership:**
- When a CTC update conflicts with a change made in BMS, which one wins, and who resolves the conflict?
- Should BMS send actual costs and statuses back to CTC?

*Our assumption:* CTC is the master for trips, requirements and budgets, and BMS is the master for bookings. The latest change wins, unless the booking is already confirmed. In that case, the Travel Manager resolves it. *(A-27, A-28, A-31)*

**8. UPSA and SSO:** can EPAM provide the UPSA API documentation, the SSO documentation and test access? Which employee data may BMS read? *(A-02)*

## 4. Suppliers

**9. Hotel platforms and Uber:**
- Which hotel booking platforms are preferred or already contracted?
- Who signs the agreements and pays any API fees or commissions?

*Our assumption:* EPAM signs the agreements, through Procurement. *(A-14, A-36)*

**10. Transport:**
- Where Uber isn't available, are manual local taxi suppliers enough?
- Should BMS find ride-combining candidates automatically? This needs flight details from CTC.

*(A-37, A-44)*

**11. Manual suppliers:** is one standard upload template acceptable? Who onboards and checks new suppliers? *(A-34, A-35)*

## 5. Compliance, support and scope

**12. Data protection:** which regulations and regions apply? How long must booking records be kept? *(A-11, A-48)*

**13. Support:** how is support split between EPAM IT (first line) and the vendor? *(A-13)*

**14. Disruptions:** does "major disruption situations" mean only performance under peak load, or also functions such as bulk rebooking and a list of where travellers are? *(A-49)*

**15. Engagement:** is a separate Discovery phase, ending with a go/no-go decision, acceptable before the delivery contract? *(A-38)*

---

## Key assumptions

Unless you tell us otherwise, we plan on the following:

1. Trips and budgets are approved in CTC. BMS approves bookings only by exception. *(A-04, A-05)*
2. CTC is the master for trips, requirements and budgets, and BMS for bookings. *(A-31)*
3. The CTC API exists but needs extensions, which EPAM funds. *(A-29)*
4. UPSA provides employee data through its API. *(A-02)*
5. Payment happens outside BMS, and accounting system integration is out of scope. *(A-09, A-33)*
6. EPAM signs the commercial agreements with Uber and the hotel platforms. *(A-36)*
7. Uber isn't available everywhere. Manual local suppliers cover the rest. *(A-37)*
8. Reports are in USD. *(A-32)*
9. Booking records are kept for 7 years. After that, personal data is anonymised. *(A-48)*
10. EPAM IT provides first-line support, and the vendor provides second and third line. *(A-13)*
11. A Discovery phase with a go/no-go decision comes before delivery. *(A-38)*
