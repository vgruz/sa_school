# Module 2, Step 3: Prioritise Stakeholders (Power/Interest Matrix)

**Technique:** Power/Interest matrix (Module 2, slides 31–32).

- **Power (influence):** the ability to influence the project or its outcome (budget, sign-off, blocking, critical dependency).
- **Interest (impact):** how much the project and its outcome affect them.

Positions come from [02_stakeholder_catalog.md](02_stakeholder_catalog.md).

## Matrix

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
    │  S21 Local travel agencies (monitor)   │  S03 Travel Managers (involve actively) ◄─ borderline
    │  S23 Competitors (monitor)             │  S07 Finance (involve in reports)       ◄─ borderline
 Low│  S22 EPAM clients                      │  S06 Approvers / budget owners
    │  S24 EPAM shareholders                 │  S16/S17 Manual suppliers
    │  S20 Notification providers            │  S04 Employees
    │                                        │  S15 HR / Duty of Care
    │                                        │  S11 EPAM IT Support (L1)
    └────────────────────────────────────────┴───────────────────────────────────────► INTEREST (Impact)
                      Low                                        High
```

Within each quadrant, stakeholders are listed from the highest power down.

<details>
<summary>The same matrix as a Mermaid chart (renders on GitHub, or in VS Code with a Mermaid extension)</summary>

```mermaid
quadrantChart
    title Power / Interest Matrix - Booking Management System
    x-axis Low Interest --> High Interest
    y-axis Low Power --> High Power
    quadrant-1 Key players - Engage
    quadrant-2 Keep satisfied - Communicate high level
    quadrant-3 Minimal effort - Inform
    quadrant-4 Keep informed - Communicate low level
    S01 Sponsor: [0.45, 0.92]
    S02 Head of Travel Dept: [0.85, 0.88]
    S03 Travel Managers: [0.9, 0.45]
    S04 Employees: [0.8, 0.2]
    S06 Approvers: [0.58, 0.38]
    S07 Finance: [0.68, 0.45]
    S08 Procurement: [0.35, 0.65]
    S09 Legal DPO: [0.18, 0.76]
    S10 InfoSec: [0.28, 0.78]
    S11 IT Support L1: [0.55, 0.15]
    S12 CTC team: [0.44, 0.84]
    S13 UPSA team: [0.25, 0.55]
    S14 SSO team: [0.15, 0.6]
    S15 HR Duty of Care: [0.6, 0.22]
    S16-17 Manual suppliers: [0.75, 0.3]
    S18-19 Uber and platforms: [0.12, 0.86]
    S20 Notification providers: [0.1, 0.08]
    S21 Local travel agencies: [0.38, 0.12]
    S22 EPAM clients: [0.25, 0.2]
    S23 Competitors: [0.3, 0.08]
    S24 Shareholders: [0.08, 0.28]
    S25-32 Vendor team: [0.95, 0.95]
```

</details>

## Engagement strategy per quadrant

### Key players: Engage (manage closely)

- **S02 Head of Travel Department:** steering and status meetings, requirements workshops, milestone demos, sign-off of requirements and user acceptance testing.
- **S25–S32 Vendor delivery team:** daily work, plus workshops, demos and status reports with EPAM.

### Keep satisfied: Communicate (high level)

- **S01 Sponsor:** monthly steering committee, go/no-go reviews, short KPI summaries, escalation path. **Moves to "Engage" at decision points.**
- **S12 CTC team:** early involvement, interface and data-contract workshops, regular integration syncs. **Managed closely during the integration phase.**
- **S18/S19 Uber and the hotel platforms:** their standard partner programmes, early check that our use case is allowed, monitoring their API changes.
- **S09 Legal / DPO and S10 InfoSec:** involve early with the data flows and security architecture. Formal reviews before go-live. They can block go-live.
- **S08 Procurement:** commercial proposal, contract, SLA and total-cost-of-ownership discussions.
- **S13 UPSA team and S14 SSO team:** interface and authentication specifications, short integration syncs.

### Keep informed: Communicate (low level)

- **S03 Travel Managers:** process workshops, wireframe reviews, user acceptance testing, regional key users. **Involve actively.**
- **S07 Finance:** workshop on reporting requirements and metric definitions, report mockups, user acceptance testing of the financial reports.
- **S06 Approvers:** a short description of the approval flow, the notification list, release notes.
- **S16/S17 Manual suppliers:** onboarding guide, pilot with key hotels, support channel.
- **S04 Employees:** surveys, a focus group, the pilot group, rollout communication, user guide.
- **S15 HR / Duty of Care:** updates on disruption handling and traveller-location reports.
- **S11 EPAM IT Support:** support model, runbooks, release notes.

### Minimal effort: Inform

- **S21 Local travel agencies** and **S23 Competitors:** monitor only.
- **S22 EPAM clients, S24 Shareholders, S20 Notification providers:** no active engagement. The vendor manages notification providers as a technical dependency.

## Borderline decisions (open for review)

| # | Stakeholder | Placed in | Alternative | Reasoning for the current choice |
|---|---|---|---|---|
| 1 | S01 Sponsor | Keep satisfied | Key player | High power, but little interest in daily details. The Head of Travel Department acts as their delegate. |
| 2 | S12 CTC team | Keep satisfied | Key player | High power (critical path), but interest only in the integration. It isn't their project. |
| 3 | S03 Travel Managers | Keep informed | Key player | High interest, but medium power. Sign-off sits with the Head of Travel Department. As a group they drive adoption. |
| 4 | S07 Finance | Keep informed | Keep satisfied | Medium power (they can refuse to accept the reports and escalate to the CFO), medium-high interest. |
| 5 | S21 Local travel agencies | Minimal effort | Keep informed | Highly *impacted* (they lose business), but EPAM, not the vendor, manages that relationship. |
