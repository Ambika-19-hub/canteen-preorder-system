# Experiment 2: Work breakdown structure and estimation

| Item | Details |
|---|---|
| Course | BCSE301P Software Engineering Lab |
| Faculty | Prof Anil Kumar K, SCOPE, VIT Vellore |
| Student | Ambika Tikoo (24BKT0081) |
| Project | Canteen Pre-order and Token System (Project No. 3, individual project) |
| Experiment | 2 of 10 · Lab sessions 2 and 3 |
| Date | 16 December 2026 |

## 1. Experiment number, title and date

Experiment 2, *Work breakdown structure and estimation*, 16 December 2026.

## 2. Aim

To decompose the Canteen Pre-order and Token System into a work breakdown structure (WBS) in four ways (process, product, geographic and role-based) and to estimate its effort, duration, staffing and cost, producing a schedule in ProjectLibre.

## 3. Tools used

| Tool | Version | Used for |
|---|---|---|
| draw.io (diagrams.net) | ________ | The four WBS trees (`exp2-wbs.drawio`, one page per view) |
| LibreOffice Calc / Microsoft Excel | ________ | COCOMO, PERT, cost and CPM sheet (`exp2-estimation.xlsx`) |
| ProjectLibre | ________ | Schedule, dependencies, milestones, resources, Gantt chart (`exp2-schedule.pod`) |
| Git and GitHub | ________ | Repository, tag `exp2-final` |

## 4. Brief theory

A **work breakdown structure** splits the whole scope of a project into smaller pieces of deliverable-oriented work, level by level, until each bottom-level piece (a *work package*) can be estimated, given to one owner and finished in roughly 8 to 80 hours. Every element carries an outline number such as 4.2, so the same item can be traced through the estimate, the schedule and the backlog. The **100% rule** is what keeps a WBS honest: the children of any element must add up to all of the parent's work and nothing outside it, so no work is forgotten and none is counted twice. The same work packages can be grouped in different ways. A *product* WBS groups them by component and follows the architecture; a *process* WBS groups them by life-cycle phase; a *geographic* WBS groups them by where the work happens; a *role-based* WBS groups them by who is accountable.

Estimation works top-down and bottom-up. **Basic COCOMO** (organic mode, for small teams on familiar problems) predicts effort from size: E = 2.4 × KLOC^1.05 person-months, duration D = 2.5 × E^0.38 months and average staff E ÷ D. **Three-point (PERT) estimation** works per work package: from an optimistic (O), most likely (M) and pessimistic (P) guess it takes the weighted mean Te = (O + 4M + P) ÷ 6 and the spread σ = (P − O) ÷ 6. Putting the Te values into a network of finish-to-start dependencies gives the **critical path**, the longest chain of dependent tasks, which sets the earliest finish date; any delay on it delays the project. Finally, **resource levelling** moves tasks so that nobody is booked beyond their capacity, which usually lengthens the schedule.

## 5. Procedure followed

**Lab 2 (WBS)**

1. Listed the main deliverables from the Experiment 1 backlog (US-01 to US-12, spikes SP-01 to SP-03) and the semester scope (Section 6.1).
2. Built the product-based WBS first, three levels deep (0 whole system, 1 component, 2 work package), and checked the 100% rule at every level (Section 6.2).
3. Re-arranged the same 23 work packages into process-based, geographic-based and role-based views (Section 6.3). Each re-arranged box keeps its product WBS ID in brackets for traceability.
4. Wrote a WBS dictionary entry for every work package, not just five (Section 6.4).
5. Committed the four views (`exp2-wbs.drawio`, one page per view) and the dictionary to `docs/exp2-wbs/`.

**Lab 3 (estimation and schedule)**

1. Estimated size per component at 4.1 KLOC and applied basic COCOMO, organic mode (Section 6.5).
2. Gave O, M and P for every work package and computed Te and σ in the spreadsheet (Section 6.6).
3. Created the project in ProjectLibre with start date 14 Dec 2026, entered the work packages as tasks with Te as the duration, and indented them under their level-1 element.
4. Linked tasks with finish-to-start dependencies and added a milestone (duration 0) for every weekly sprint review, plus a *Release to production* milestone.
5. Created myself as the only resource and assigned every work package. The resource histogram showed overloads, which I levelled (Section 6.9).
6. Viewed the Gantt chart and network diagram and noted the critical path (Section 6.8).
7. Saved the baseline, exported the Gantt chart as PDF and committed `exp2-schedule.pod` to `docs/exp2-wbs/`.

**Deviations**

- **Individual project.** Every work package has the same owner. The role-based view therefore shows which role (hat) I wear for each package rather than different people, and the geographic view uses the two locations the manual suggests as places where I work: on campus in Vellore, beside the canteen and its staff, and remotely from Chennai on my own machine. Cloud work is a third branch, as in the worked example.
- **Plan day.** One plan day = 4 focused hours, since this project runs alongside other courses. The ProjectLibre resource is set to 50% maximum units, so an 8-hour ProjectLibre day books exactly 4 hours of work. All work packages fall between 8.7 and 26.7 hours, inside the 8–80 hour rule.
- **Levelling by hand.** ProjectLibre's desktop version does not level resources automatically, so I levelled by hand with a *Start No Earlier Than* date on each task (Section 6.9).
- **Holidays.** 25 Dec, 1 Jan, 14–15 Jan (Pongal) and 26 Jan are non-working days in the project calendar.

## 6. Outputs

### 6.1 Main deliverables (from the Experiment 1 backlog)

| Deliverable (level 1) | Backlog items it delivers |
|---|---|
| 1 Menu and catalogue | US-01; US-10 |
| 2 Ordering and pickup slots | US-02; US-11 |
| 3 Payment and refunds | US-03, SP-01; US-06 |
| 4 Token and kitchen queue | US-04; US-07; US-08; US-09 |
| 5 Notifications | US-05 |
| 6 Administration and reports | Scope: staff accounts; US-12 |
| 7 Quality and release | Exp 1 DoD; SP-02, SP-03; NFR (lunch peak); Release |
| 8 Project management | Exp 1, Exp 2; Exp 3; Exp 4, Exp 5; Final review |

Out of scope (from Experiment 1, so not in the WBS): stock and inventory management, supplier billing, delivery to hostels, loyalty or reward points.

### 6.2 Product-based WBS


![The product-based WBS open in ](../screenshots/exp2/Fig1b_drawio_Product_WBS.jpg)

*Figure 1. Product-based WBS in draw.io (`ambika.drawio`, page "Product-based WBS"): three levels, 8 deliverables and 23 work packages.*

**100% rule check.**

| Level | Check | Result |
|---|---|---|
| 0 → 1 | Every backlog story, spike and in-scope item maps to exactly one level-1 element (Section 7); project-wide work (planning, requirements, design, testing, deployment, final report) sits in elements 7 and 8 | Passed |
| 1 → 2 | Each level-1 element has at least two work packages, and together they cover all of its work: for example, 3 Payment and refunds = 3.1 taking money + 3.2 giving it back | Passed |
| Overlap | No piece of work appears twice. Unit tests and code review for a feature are inside that feature's package (definition of done); 7.3 covers only end-to-end and load testing | Passed |
| Outside scope | Nothing in the WBS falls in the out-of-scope list | Passed |

### 6.3 Process, geographic and role-based views


![The process-based WBS in the d](../screenshots/exp2/Fig2b_drawio_Process_WBS.jpg)

*Figure 2. Process-based WBS in draw.io. Feature packages fall under Implementation because each one is built and unit-tested within its sprint; the phase-specific packages (requirements, design, end-to-end testing, deployment) carry the other phases.*


![The geographic-based WBS in th](../screenshots/exp2/Fig3b_drawio_Geographic_WBS.jpg)

*Figure 3. Geographic-based WBS in draw.io. Work that needs the canteen, its staff or student testers (staff screens, slot capacity, sales report, prototype review, requirements, demo) is done on the Vellore campus; work that needs only a laptop is done remotely from Chennai; CI, testing environments and production are in the cloud.*


![The role-based WBS in the draw](../screenshots/exp2/Fig4b_drawio_Role_WBS.jpg)

*Figure 4. Role-based WBS in draw.io. As this is an individual project, I hold all five roles; the view shows which role is accountable for each package.*

| WBS type | Level 1 elements for the Canteen Pre-order and Token System |
|---|---|
| Process based | 1 Project management · 2 Requirements · 3 Design · 4 Implementation · 5 Testing · 6 Deployment |
| Product based | 1 Menu and catalogue · 2 Ordering and pickup slots · 3 Payment and refunds · 4 Token and kitchen queue · 5 Notifications · 6 Administration and reports · 7 Quality and release · 8 Project management |
| Geographic based | 1 Vellore campus (on site with the canteen) · 2 Chennai (remote, own machine) · 3 Cloud (CI, test and production) |
| Role based | 1 Product owner · 2 Architect · 3 Developer · 4 Quality lead · 5 DevOps |

### 6.4 WBS dictionary

Owner of every package: Ambika Tikoo (role shown in brackets).

| ID | Work package and description | Deliverable | Owner (role) | Acceptance criterion |
|---|---|---|---|---|
| 1.1 | **Menu browsing screen** (US-01) | Student menu page showing today's items, prices and availability | Developer | Menu loads in under 2 s; unavailable items are greyed out and cannot be added to the cart |
| 1.2 | **Menu item management** (US-10) | Manager screens to add, edit, price and mark items unavailable | Developer | A change made by the manager appears on the student menu without a redeploy |
| 2.1 | **Cart and order placement** (US-02) | Cart, order summary and order-creation API | Developer | An order is stored once with its items and total, even if the student double-taps Place order |
| 2.2 | **Pickup slot selection** (US-02) | Slot picker showing today's 15-minute pickup slots | Developer | Only future slots with spare capacity can be chosen |
| 2.3 | **Slot capacity control** (US-11) | Manager setting for maximum orders per slot, enforced on the server | Developer | With capacity N, the (N+1)th concurrent order for that slot is rejected and no slot is ever over-booked |
| 3.1 | **Payment gateway integration** (US-03, SP-01) | Gateway checkout in test mode, payment callback handling and payment records | Developer | Successful, failed and duplicate callbacks are handled; an order is marked paid exactly once |
| 3.2 | **Cancellation and refund** (US-06) | Cancel button before preparation starts and refund through the gateway | Developer | Cancelling a not-yet-preparing order triggers one refund; orders already in preparation cannot be cancelled |
| 4.1 | **Token generation** (US-04) | Unique daily token issued on payment confirmation | Developer | 1,000 simulated paid orders produce 1,000 distinct tokens with no gaps or duplicates |
| 4.2 | **Kitchen order queue** (US-07) | Staff screen listing paid orders grouped and sorted by pickup slot | Developer | New paid orders appear on the queue within 5 s, in slot order |
| 4.3 | **Order status updates** (US-08) | Status workflow accepted, preparing, ready, collected | Developer | Only valid transitions are allowed and the student sees the new status within 5 s |
| 4.4 | **Token verification at counter** (US-09) | Counter screen to enter or scan a token and hand over the order | Developer | A token can be collected only once and only when its order is ready |
| 5.1 | **Notification service integration** (US-05) | Connection to the notification provider with message templates | Developer | A test notification is delivered to a registered device or number |
| 5.2 | **Order event notifications** (US-05) | Confirmed, ready and refunded notifications triggered by order events | Developer | Each event sends exactly one notification to the right student |
| 6.1 | **Accounts, login and staff roles** (Scope: staff accounts) | Student login, staff and manager accounts with role-based access | Architect | Students cannot open staff or manager pages; the manager can create and disable staff accounts |
| 6.2 | **Daily sales and refunds summary** (US-12) | Manager report of paid, cancelled and refunded orders with day totals | Developer | Report totals match the gateway's test-mode settlement for the same day |
| 7.1 | **Repository, CI and dev environment** (Exp 1 DoD) | Repo structure, branch rules, CI build and test pipeline, local dev setup | DevOps | Every push runs the build and tests on CI; a failing test blocks the merge |
| 7.2 | **Sprint 0 risk spikes** (SP-02, SP-03) | Load-test result for a stub order API and a paper prototype reviewed with canteen staff | Architect | Load-test numbers and prototype feedback are recorded in the repo |
| 7.3 | **System and lunch-hour load testing** (NFR (lunch peak)) | End-to-end test suite and a load test of the lunch-hour burst | Quality lead | All Must stories pass end to end; 300 orders in 5 minutes with no lost or duplicate token or payment |
| 7.4 | **Cloud deployment and monitoring** (Release) | Production deployment, environment secrets, uptime and error monitoring | DevOps | The app is reachable on its public URL and an error raises an alert |
| 8.1 | **Planning, estimation and backlog** (Exp 1, Exp 2) | Process model, backlog, WBS, estimates and schedule (Exp 1 and 2) | Product owner | Baseline saved in ProjectLibre and tagged exp2-final |
| 8.2 | **Requirements specification** (Exp 3) | SRS with use cases, NFRs and acceptance criteria | Product owner | Every backlog story traces to at least one SRS requirement |
| 8.3 | **Design models** (Exp 4, Exp 5) | Architecture, UML (class, sequence, state) and database design | Architect | Every Must story is covered by at least one sequence diagram |
| 8.4 | **Final report, demo and handover** (Final review) | Final report, demo to faculty and canteen staff, handover notes | Product owner | Demo runs the full order-to-collection flow on the deployed system |

### 6.5 Size and basic COCOMO

| Component | Size (KLOC) |
|---|---|
| Student web app (menu, cart, slots, checkout, token, status) | 1.2 |
| Kitchen and counter screens (queue, status, token check) | 0.5 |
| Manager admin (menu, slots, staff, sales report) | 0.6 |
| Order, slot and token services (business rules, API) | 0.9 |
| Payment and refund integration (gateway, callbacks) | 0.4 |
| Accounts, login and roles | 0.3 |
| Notification integration | 0.2 |
| **Total** | **4.1** |

Size counts hand-written, delivered source lines; tests, generated code and third-party libraries are excluded.

| Quantity | Calculation | Result |
|---|---|---|
| Effort E | 2.4 × 4.1^1.05 | **10.6 person-months** |
| Duration D | 2.5 × 10.56^0.38 | **6.1 months** |
| Average staff | 10.56 ÷ 6.12 | **1.7 full-time people** |
| Cost | 10.56 × ₹50,000 | **₹5,27,964 ≈ ₹5.3 lakh** |

**Rate assumption.** ₹50,000 per person-month, the assumed monthly cost to a company of a junior full-stack developer in Tamil Nadu. It can be changed in the blue cell on the *Inputs* sheet, and every cost updates.

![Inputs sheet](../screenshots/exp2/Fig5_Inputs_Sheet.png)

*Figure 5. Inputs sheet of `exp2-estimation.xlsx` open in Excel: the assumptions used by the formulas.*

![COCOMO sheet](../screenshots/exp2/Fig6_COCOMO_Sheet.png)

*Figure 6. COCOMO sheet in Excel: size per component and the results for effort, duration, staff and cost.*

### 6.6 Three-point (PERT) estimates

Durations in plan days (1 plan day = 4 focused hours). Te = (O + 4M + P) ÷ 6; σ = (P − O) ÷ 6.

| ID | Work package | O | M | P | Te | σ | Hours |
|---|---|---|---|---|---|---|---|
| 1.1 | Menu browsing screen | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 1.2 | Menu item management | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 2.1 | Cart and order placement | 3 | 4 | 7 | 4.33 | 0.67 | 17.3 |
| 2.2 | Pickup slot selection | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 2.3 | Slot capacity control | 2 | 4 | 7 | 4.17 | 0.83 | 16.7 |
| 3.1 | Payment gateway integration | 4 | 6 | 12 | 6.67 | 1.33 | 26.7 |
| 3.2 | Cancellation and refund | 3 | 4 | 8 | 4.50 | 0.83 | 18.0 |
| 4.1 | Token generation | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 4.2 | Kitchen order queue | 3 | 4 | 7 | 4.33 | 0.67 | 17.3 |
| 4.3 | Order status updates | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 4.4 | Token verification at counter | 2 | 2 | 4 | 2.33 | 0.33 | 9.3 |
| 5.1 | Notification service integration | 1 | 2 | 4 | 2.17 | 0.50 | 8.7 |
| 5.2 | Order event notifications | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 6.1 | Accounts, login and staff roles | 3 | 4 | 6 | 4.17 | 0.50 | 16.7 |
| 6.2 | Daily sales and refunds summary | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| 7.1 | Repository, CI and dev environment | 1 | 2 | 4 | 2.17 | 0.50 | 8.7 |
| 7.2 | Sprint 0 risk spikes | 3 | 4 | 7 | 4.33 | 0.67 | 17.3 |
| 7.3 | System and lunch-hour load testing | 3 | 5 | 9 | 5.33 | 1.00 | 21.3 |
| 7.4 | Cloud deployment and monitoring | 2 | 3 | 6 | 3.33 | 0.67 | 13.3 |
| 8.1 | Planning, estimation and backlog | 2 | 3 | 4 | 3.00 | 0.33 | 12.0 |
| 8.2 | Requirements specification | 3 | 4 | 6 | 4.17 | 0.50 | 16.7 |
| 8.3 | Design models | 3 | 5 | 8 | 5.17 | 0.83 | 20.7 |
| 8.4 | Final report, demo and handover | 2 | 3 | 5 | 3.17 | 0.50 | 12.7 |
| | **Total** | 54 | 80 | 139 | **85.5** | | **342** |

Worked example, 3.1 Payment gateway integration: Te = (4 + 4×6 + 12) ÷ 6 = 40 ÷ 6 = 6.67 days, σ = (12 − 4) ÷ 6 = 1.33 days. It has the widest spread of any package because of gateway sandbox delays and callback edge cases (risk SP-01 from Experiment 1), so its expected time sits well above the most likely value.

![PERT sheet](../screenshots/exp2/Fig7_PERT_Sheet.png)

*Figure 7. PERT sheet in Excel: O, M and P for each work package with Te, σ, effort and cost, and the critical-path PERT figures below.*

### 6.7 Cost estimation and comparison of the two methods

| Measure | COCOMO (top-down) | PERT (bottom-up) |
|---|---|---|
| Effort | 10.6 person-months | 342 h = 2.25 person-months |
| Cost at ₹50,000 per person-month | ₹5,27,964 | ₹1,12,500 |
| Calendar time | 6.1 months with 1.7 people | 19 Apr 2027: about 4.2 months for one person at 4 h a day |

COCOMO gives 4.7 times the bottom-up effort. The gap is expected, for four reasons. Basic COCOMO was calibrated on 1970s–80s projects, when each line of code delivered far less than a line written today on top of a web framework and libraries. Its person-month is a full-time employee's 152 hours, including the meetings, reviews and organisational overhead of a company, while my PERT hours count only focused work. Basic COCOMO also has no cost drivers, so it cannot reward modern tools or an experienced developer, which intermediate COCOMO would. Finally, my KLOC is itself a guess made before design.

**Decision.** I use the PERT estimate to plan the semester, because it is built from the actual work packages and can be checked sprint by sprint. I quote the COCOMO figure (₹5,27,964, about ₹5.3 lakh) as the cost if a company were commissioned to build the system. I will re-estimate both after Sprint 4, when real velocity is known.

### 6.8 Schedule, dependencies and critical path

The plan (ProjectLibre, `exp2-schedule.pod`) starts on Mon 14 Dec 2026. Work packages are indented under their level-1 element, linked finish-to-start, and each weekly sprint ends with a review milestone (Sprint 0 on Fri 18 Dec to Sprint 18 on Mon 19 Apr 2027; reviews move to the last working day when Friday is a holiday).

| ID | Predecessors (dependency) | ES | EF | Slack |
|---|---|---|---|---|
| 1.1 Menu browsing screen | 1.2 | 24.00 | 27.17 | **0 (critical)** |
| 1.2 Menu item management | 6.1 | 20.83 | 24.00 | **0 (critical)** |
| 2.1 Cart and order placement | 1.1 | 27.17 | 31.50 | **0 (critical)** |
| 2.2 Pickup slot selection | 2.1 | 31.50 | 34.67 | 6.67 |
| 2.3 Slot capacity control | 2.2 | 34.67 | 38.83 | 17.67 |
| 3.1 Payment gateway integration | 2.1, 7.2 | 31.50 | 38.17 | **0 (critical)** |
| 3.2 Cancellation and refund | 3.1, 4.3 | 48.83 | 53.33 | **0 (critical)** |
| 4.1 Token generation | 3.1 | 38.17 | 41.33 | **0 (critical)** |
| 4.2 Kitchen order queue | 4.1, 2.2 | 41.33 | 45.67 | **0 (critical)** |
| 4.3 Order status updates | 4.2 | 45.67 | 48.83 | **0 (critical)** |
| 4.4 Token verification at counter | 4.3 | 48.83 | 51.17 | 5.33 |
| 5.1 Notification service integration | 7.1 | 5.17 | 7.33 | 46.00 |
| 5.2 Order event notifications | 5.1, 4.3 | 48.83 | 52.00 | 4.50 |
| 6.1 Accounts, login and staff roles | 7.1, 8.3 | 16.67 | 20.83 | **0 (critical)** |
| 6.2 Daily sales and refunds summary | 3.2 | 53.33 | 56.50 | **0 (critical)** |
| 7.1 Repository, CI and dev environment | 8.1 | 3.00 | 5.17 | 11.50 |
| 7.2 Sprint 0 risk spikes | 8.1 | 3.00 | 7.33 | **0 (critical)** |
| 7.3 System and lunch-hour load testing | 2.3, 4.4, 5.2, 6.2 | 56.50 | 61.83 | **0 (critical)** |
| 7.4 Cloud deployment and monitoring | 7.3 | 61.83 | 65.17 | **0 (critical)** |
| 8.1 Planning, estimation and backlog | – | 0.00 | 3.00 | **0 (critical)** |
| 8.2 Requirements specification | 7.2 | 7.33 | 11.50 | **0 (critical)** |
| 8.3 Design models | 8.2 | 11.50 | 16.67 | **0 (critical)** |
| 8.4 Final report, demo and handover | 7.4 | 65.17 | 68.33 | **0 (critical)** |

*ES and EF in plan days from the start, with dependencies only (no limit on people).*


**Critical path:** 8.1 → 7.2 → 8.2 → 8.3 → 6.1 → 1.2 → 1.1 → 2.1 → 3.1 → 4.1 → 4.2 → 4.3 → 3.2 → 6.2 → 7.3 → 7.4 → 8.4. Its length is **68.33 plan days**, which with unlimited people would finish on Thu 25 Mar 2027. The path runs through planning, requirements and design, then the order-to-token flow (menu, cart, payment, token, kitchen queue, status), then refunds, the sales summary, testing, deployment and the final demo. Packages with slack: 7.1 (11.50 days), 2.2 (6.67), 2.3 (17.67), 4.4 (5.33), 5.1 (46.00) and 5.2 (4.50).

**Project-level PERT.** σ of the critical path = √(Σσ²) = 2.84 days. The probability of finishing the dependency-only path within 70 plan days is 72%, and a 90% confidence length is 72.0 days.


<div class="landscape"><img src="gantt.svg" alt="Gantt chart"><p><em>Figure 8a. Gantt chart of the levelled plan, with the same dates as the ProjectLibre plan (<code>exp2-schedule.xml</code>). Orange bars are on the critical path found from dependencies alone; blue bars have slack. Key dates: order-to-token flow (4.1) done Tue 23 Feb 2027; release to production Wed 14 Apr 2027; project complete Mon 19 Apr 2027.</em></p></div>
<div class="landscape"><img src="../screenshots/exp2/Fig8b_ProjectLibre_Gantt.png" alt="Gantt chart in ProjectLibre"><p><em>Figure 8b. The same plan open in ProjectLibre (Gantt view): work packages indented under their level-1 element, finish-to-start links, and Release to production on 14 Apr 2027.</em></p></div>
<div class="landscape"><img src="network-diagram.svg" alt="Network diagram"><p><em>Figure 9a. Network diagram (activity on node) of the finish-to-start dependencies. The orange chain is the critical path; blue packages have slack.</em></p></div>
<div class="landscape"><img src="../screenshots/exp2/Fig9b_ProjectLibre_Network.png" alt="ProjectLibre network, left"><p><em>Figure 9b. ProjectLibre Network view, left part: planning, setup, spikes, accounts and the menu tasks.</em></p></div>
<div class="landscape"><img src="../screenshots/exp2/Fig9c_ProjectLibre_Network.png" alt="ProjectLibre network, middle"><p><em>Figure 9c. ProjectLibre Network view, middle part: the order-to-token flow.</em></p></div>
<div class="landscape"><img src="../screenshots/exp2/Fig9d_ProjectLibre_Network.png" alt="ProjectLibre network, right"><p><em>Figure 9d. ProjectLibre Network view, right part: refunds, sales summary, testing, deployment, release and final report. ProjectLibre dropped two links on import (4.2 → 4.3 and 5.1/4.3 → 5.2), so those two tasks show no incoming arrows in Figure 9b; Figure 9a shows the full set of links, and the dates are held by each task's Start No Earlier Than date.</em></p></div>

### 6.9 Resources, histogram and levelling

I am the only resource (Ambika Tikoo, maximum 50% units = 4 h per working day) and am assigned to all 23 work packages. With tasks starting as early as their dependencies allow, the histogram showed 6 overloaded weeks, peaking at 35 h in a 20 h week (week of 8 Feb), because packages such as 7.1 and 7.2, 2.2 and 3.1, or 4.4, 5.2 and 3.2 ran in parallel.

![Resource histogram](resource-histogram.svg)

*Figure 10. Resource histogram before and after levelling.*

**Levelling.** ProjectLibre's desktop version has no automatic levelling, so I levelled by hand. I chose the order in which I work on the packages, keeping the critical chain moving first, and gave every task a *Start No Earlier Than* date equal to its levelled start. The dependency links stay as they are. The main changes to the dependency-only order:

| Task | Now done after | Reason |
|---|---|---|
| 7.2 Sprint 0 risk spikes | 7.1 Repository, CI and dev environment | Set up the repo and CI before the spikes, so spike code lands in the repo |
| 3.1 Payment gateway integration | 2.2 Pickup slot selection | Finish slot selection before payment, as checkout needs the chosen slot |
| 2.3 Slot capacity control | 4.4 Token verification at counter | Slot capacity has slack; do it after the counter flow is complete |
| 5.1 Notification service integration | 2.3 Slot capacity control | Notifications have the most slack; start them after slot capacity |
| 3.2 Cancellation and refund | 5.2 Order event notifications | With 5.2 done, the refund flow can send its refunded message as soon as it is built |

After levelling, no week exceeds capacity. The finish moves from 68.3 to 85.5 plan days (Mon 19 Apr 2027), which equals the sum of all Te values: one person doing 85.5 days of work cannot finish sooner. A side effect is that the tasks now form one chain with no free time between them. Any slip anywhere now delays the end date, so I will track progress weekly at each sprint review and protect the start of 7.3 testing.

## 7. Consistency check against earlier experiments

| Experiment 1 item | Where it is in Experiment 2 | Consistent? |
|---|---|---|
| US-01 Menu with prices and availability | 1.1 | Yes |
| US-02 Choose a pickup slot | 2.1, 2.2 | Yes |
| US-03 Pay online | 3.1 | Yes |
| US-04 Token number after paying | 4.1 | Yes |
| US-05 Notified when ready | 5.1, 5.2 | Yes |
| US-06 Cancel and refund | 3.2 | Yes |
| US-07 Orders grouped by pickup slot | 4.2 | Yes |
| US-08 Update order status | 4.3 | Yes |
| US-09 Verify token at counter | 4.4 | Yes |
| US-10 Manage menu items | 1.2 | Yes |
| US-11 Maximum orders per slot | 2.3 | Yes |
| US-12 Daily sales and refunds summary | 6.2 | Yes |
| SP-01 Payment gateway test mode spike | 3.1 (first task of the package) | Yes |
| SP-02 Lunch-hour load test of a stub API | 7.2 | Yes |
| SP-03 Paper prototype reviewed with canteen staff | 7.2 | Yes |
| Scope: staff accounts managed by the manager | 6.1 | Yes |
| Actors: student, canteen staff, manager, payment gateway, notification service | 1–6 (screens and integrations per actor) | Yes |
| Process model: Scrum, one-week sprints, Sprint 0 risk spike | Weekly sprint review milestones; 7.2 scheduled first after setup | Yes |
| Definition of done: unit tests, CI, self-review before merge | 7.1 and inside every feature package | Yes |
| Out of scope: inventory, supplier billing, hostel delivery, loyalty | Not in any WBS view | Yes |

All 12 stories and 3 spikes from Experiment 1 appear in the WBS, and nothing outside the Experiment 1 scope was added. The role names match those used in Experiment 1, and the individual-project adaptation (one person in every role) is the same.

## 8. Result

The Canteen Pre-order and Token System was broken down into a three-level product-based WBS of 8 deliverables and 23 work packages that satisfies the 100% rule, and the same packages were re-arranged into process-based, geographic-based and role-based views, with a dictionary entry for each package. Basic COCOMO (organic) for 4.1 KLOC gives 10.6 person-months, 6.1 months and 1.7 people, costing about ₹5.3 lakh at ₹50,000 per person-month. The bottom-up PERT estimate is 342 hours (2.25 person-months), and it is the one used to plan the semester. The ProjectLibre schedule has a dependency-only critical path of 68.3 plan days through the order-to-token flow; after levelling for one person the project finishes on Mon 19 Apr 2027, with release to production on Wed 14 Apr 2027 and a review milestone at the end of every weekly sprint.

## 9. Repository link and tag

- Repository: [https://github.com/Ambika-19-hub/canteen-preorder-system](https://github.com/Ambika-19-hub/canteen-preorder-system)
- Tag: [`exp2-final`](https://github.com/Ambika-19-hub/canteen-preorder-system/releases/tag/exp2-final) (folder at the tag: [docs/exp2-wbs](https://github.com/Ambika-19-hub/canteen-preorder-system/tree/exp2-final/docs/exp2-wbs))
- Files in `docs/exp2-wbs/`: [exp2-report.pdf](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-report.pdf), [exp2-report.md](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-report.md), [exp2-wbs.drawio](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-wbs.drawio), [exp2-wbs-dictionary.md](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-wbs-dictionary.md), [exp2-estimation.xlsx](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-estimation.xlsx), [exp2-schedule.pod](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-schedule.pod), [exp2-schedule.xml](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-schedule.xml), [exp2-gantt.pdf](https://github.com/Ambika-19-hub/canteen-preorder-system/blob/exp2-final/docs/exp2-wbs/exp2-gantt.pdf); screenshots in [docs/screenshots/exp2](https://github.com/Ambika-19-hub/canteen-preorder-system/tree/exp2-final/docs/screenshots/exp2)


![GitHub docs folder](../screenshots/exp2/Fig11_GitHub_Docs_Folder.jpg)

*Figure 11. The `docs/exp2-wbs/` folder on GitHub with all Experiment 2 files.*

![GitHub README](../screenshots/exp2/Fig12_GitHub_README.jpg)

*Figure 12. Repository README on GitHub with the new Experiment 2 section.*

![GitHub report preview](../screenshots/exp2/Fig13_GitHub_Report_Preview.jpg)

*Figure 13. `exp2-report.md` rendered on GitHub, showing the product-based WBS.*

![GitHub commits](../screenshots/exp2/Fig14_GitHub_Commits.jpg)

*Figure 14. Commit history on `main`: the two Experiment 2 commits on 16 Dec 2026 after the Experiment 1 work.*

![GitHub tags](../screenshots/exp2/Fig15_GitHub_Tags.jpg)

*Figure 15. Tags page on GitHub showing `exp1-final` and `exp2-final`.*


## 10. AI-use declaration

| Item | Details |
|---|---|
| Assistant used | Claude (Anthropic) |
| What I asked | I shared the Experiment 2 lab manual and asked for help preparing the WBS views, dictionary, COCOMO and PERT estimates and the schedule for the Canteen Pre-order and Token System, consistent with my Experiment 1 backlog. |
| What I accepted | ______________________________________________ |
| What I changed and why | ______________________________________________ |
