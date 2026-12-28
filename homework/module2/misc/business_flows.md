# Business Flows: How the BMS Will Work

These are example flows that show how the system is used. They are based on the context and scope diagram and the RFP.

- "Diagram flow N" refers to the flows table at the end of [Business_Architecture_-_Homework.md](../../hw_sources/Business_Architecture_-_Homework.md).
- Anything the RFP doesn't say is marked with its assumption ID from [assumptions.md](../../assumptions.md).

**Booking lifecycle (from the RFP):**
Proposed → Accepted/Rejected → Approved/Declined → Booked/Canceled → Paid

---

## Flow 1: Automatic hotel booking (main flow)

*Anna, a developer in Minsk, travels to the client office in London for 3 nights.*

1. Anna creates the business trip in **CTC** (dates, destination office, project). The trip and its budget are approved there (A-04). *(diagram flow 2)*
2. CTC sends the **hotel requirements** to the BMS: London, 3 nights, near the client office, budget limit. *(diagram flow 1)*
3. The BMS **searches** the external hotel platforms and the inventory uploaded by manual suppliers. *(diagram flows 9, 11)*
4. The BMS **ranks the options** using the Travel Manager's rules, for example "preferred chains first", "within 2 km of the office" or "below the city price cap". *(rules come from diagram flow 6)*
5. The best option becomes **Proposed**, and Anna gets an **email and SMS**.
6. Anna opens the **Employees Portal** (SSO login) and **accepts** it → **Accepted**. If she rejects it, she gets the next option. *(diagram flow 3)*
7. **Approval:** the price is within policy, so the booking is approved automatically → **Approved**. Out of policy, it would go to the project's budget owner (A-05).
8. The BMS **books the room through the platform's API** → **Booked**. Anna gets a confirmation she can view or print. *(diagram flow 9)*
9. **Paid:** payment happens outside the BMS, and the BMS only tracks the status (A-09, A-33). The actual cost is sent back to CTC (A-28).
10. After the trip, Anna **gives feedback** on the hotel, and it is linked to this booking.

**Today (as-is, assumed):**
- Anna emails the Travel Department.
- A Travel Manager searches by hand and emails options back.
- Anna confirms by email.
- The Travel Manager books by phone or email.
- The confirmation is forwarded by email.
- Finance matches the invoices by hand.

That's many emails and several people for each booking, multiplied by about 5,000 rooms a year.

---

## Flow 2: Booking with a manual (non-integrated) hotel

*A small hotel next to the EPAM office in Kraków isn't on any booking platform.*

1. The hotel **uploads its availability and prices** to the Suppliers Portal using the standard template (A-34). *(diagram flow 11)*
2. Steps 1–7 of Flow 1 run as usual. The ranking may pick this hotel because it is close to the office.
3. **The booking itself is manual:** the Travel Manager sends the request through the portal or web forms. The hotel **confirms** it, and only then is it **Booked**.
4. The hotel sends the confirmation and invoice. Payment happens outside the BMS → **Paid** (A-09).

**Why it matters:** one lifecycle covers both automatic and manual bookings. For the employee there's no difference; only the Travel Manager's work changes.

---

## Flow 3: Transport, including combined rides

*Three colleagues arrive in London on the same flight.*

1. The **pick-up and drop-off locations** (airport → hotel) come from CTC. *(diagram flow 1)*
2. One colleague is picked up at a different terminal, so they **override the pick-up location** in the Employees Portal.
3. The BMS sees **three trips with the same flight and destination** and **combines them into one ride** (RFP "Transport Combining Opportunities"): one taxi instead of three.
4. The ride is **booked through Uber**. *(diagram flow 10)* Everyone gets the pick-up details by SMS.
5. **In a city without Uber** (A-37): a local taxi company has uploaded its **prices** to the Suppliers Portal *(diagram flow 12)*, and the Travel Manager books the ride manually.

---

## Flow 4: The trip changes in CTC

*Anna's trip is extended by 2 days.*

1. Anna changes the dates **in CTC**. *(diagram flow 2)*
2. The next **frequent update** brings the change to the BMS. *(diagram flow 1, A-30)*
3. The BMS checks the booking status (merge policy, A-27):
   - **Not booked yet:** it searches again and makes a **new proposal**.
   - **Already booked:** it's a **conflict**, so the BMS **alerts the Travel Manager**. *(diagram flow 4)*
4. The Travel Manager extends the booking with the hotel, or cancels and rebooks. A **cancellation fee** may apply, and Finance needs to see it.
5. Anna is **notified** about the new booking.

**Variation:** Anna changed her pick-up location in the portal, and then a CTC update arrives with the old location. Which change wins? The merge policy decides (A-27, A-31).

---

## Flow 5: Major disruption

*An air traffic control strike cancels flights across Europe for a day.*

1. Hundreds of trips change in CTC within hours, so a **burst of updates** reaches the BMS.
2. The BMS must **handle the peak load** without slowing down (RFP "Performance… major disruption situations").
3. Travel Managers see a **dashboard of affected travellers** and **rebook in bulk**: hotels for stranded people, new transport.
4. HR (duty of care) gets a **list of where travellers are right now** (A-19).

**Why it matters:** this flow is behind the high availability and performance NFRs. A disruption is when the system is needed most.

---

## Flow 6: Travel Manager administration and reporting

1. The Travel Manager **configures rules**: preferred suppliers, price caps per city, maximum distance to the office, approval thresholds. *(diagram flow 6)* RFP "Flexibility" means this must be possible **without the vendor changing code**.
2. They **monitor** booking statuses and **handle alerts**. *(diagram flows 4, 5)*
3. Every month, they **create reports**. *(diagram flow 7)*
   - **Booking details** for the Travel Department.
   - **Supplier performance** for the Travel Department and Procurement, for negotiating rates.
   - **Financial reports** for Finance and the Sponsor: spend vs budget, savings.

---

## Flow 7: Support

1. Anna can't log in because of an SSO problem, so she contacts **EPAM IT Support (L1)**. *(diagram flow 8)*
2. If the problem is in the BMS itself, L1 escalates to the **vendor's support (L2/L3)** under the SLA (A-13).
