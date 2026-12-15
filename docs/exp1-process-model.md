# Experiment 1: Analysis and identification of suitable process models

| Item | Details |
|---|---|
| Course | BCSE301P Software Engineering Lab |
| Faculty | Prof Anil Kumar K, SCOPE, VIT Vellore |
| Experiment | 1 of 10 |
| Date | 9 December 2026 (Lab session 1) |
| Project | Canteen Pre-order and Token System (Project No. 3) |
| Student | Ambika Tikoo |
| Register number | 24BKT0081 |

## 1. Aim

To analyse the characteristics of the Canteen Pre-order and Token System and select, with written justification, the software process model that suits it best.

## 2. Tools used

| Tool | Version | Used for |
|---|---|---|
| LibreOffice Calc / Microsoft Excel | __________ | Weighted decision matrix (`docs/exp1-decision-matrix.xlsx`) |
| Markdown editor / MS Word | __________ | Writing this report |
| Git and GitHub | GitHub web interface | Repository, tag `exp1-final` |
| GitHub Projects | Web | Scrum board and product backlog |

## 3. Brief theory

A process model fixes which activities are carried out, in what order, and what each one produces. Plan-driven models such as Waterfall and the V-Model do each phase once and in sequence. They suit projects whose requirements are stable and well understood, and they produce strong documentation, but users see nothing until late and a change found late is expensive. Evolutionary models deliver the system in pieces. Incremental development delivers planned slices of features. Prototyping builds a quick version to find out what users actually want. Spiral repeats cycles of planning, risk analysis, engineering and evaluation, so the riskiest parts are tackled first. Agile models assume that requirements will change. Scrum works in fixed-length sprints with a product backlog, a daily stand-up, a sprint review and a retrospective, and delivers a working increment every sprint. XP adds engineering practices such as test-first development and continuous integration. Kanban drops sprints and limits work in progress on a visual board.

No model is best everywhere. The choice depends on how clear and stable the requirements are, how risky the project is, how soon a working version is needed, how often users can give feedback, and how much formal documentation is required. A weighted decision matrix turns this into a number: each criterion gets a weight, each model gets a score from 1 to 5 against each criterion, and the weighted score of a model is Σ(weight × score) ÷ 100.

## 4. Procedure followed

1. Described the project in one paragraph (Section 6.2).
2. Rated the project on the six factors given in the manual (Section 6.3).
3. Shortlisted six models: Waterfall, Incremental, Prototyping, Spiral, Scrum and Kanban (Section 6.4).
4. Chose six selection criteria and their weights. The weights add up to 100.
5. Scored each model from 1 to 5 against each criterion for this project.
6. Calculated the weighted scores in a spreadsheet using `SUMPRODUCT(weights, scores)/100` (Section 6.5).
7. Selected the top-scoring model and combined it with one practice from the runner-up (Section 6.6).
8. Tailored the model to a one-person project: sprint length, ceremonies, artefacts and tools (Section 6.7).
9. Committed this report and the spreadsheet to the repository and tagged the state as `exp1-final`.

## 5. Deviations from the manual

- **Individual project.** The manual describes a four-person team with rotating roles. This project is done individually, so I hold all four roles (product owner, architect, quality lead, Scrum master). The criterion "Fits a 4-person student team" from the worked example was changed to "Fits one student working alone with weekly lab deadlines", and the scores were set for a single developer.
- **Higher weight on risk.** "Risk control" was given a weight of 20 instead of 15, because payments and the lunch-hour rush are the two main risks in this project.
- **Kanban added to the shortlist.** A canteen order queue is itself a continuous flow, so I tested whether the same idea fits the development process.

## 6. Outputs

### 6.1 Project title, student and roles

**Project:** Canteen Pre-order and Token System

**Student:** Ambika Tikoo, 24BKT0081 (individual project)

| Role from the manual | How it is covered in an individual project |
|---|---|
| Product owner | I keep the scope and the backlog order. The faculty and canteen staff act as stakeholders in reviews. |
| Architect | I build the models in Modelio and draw.io. |
| Quality lead | I review every diagram against the earlier ones using a written checklist before merging. |
| Scrum master and repository owner | I run the board, manage the Git repository and submit on time. |

### 6.2 Project description

The Canteen Pre-order and Token System lets students order food from the campus canteen ahead of time instead of queuing at the counter. A student browses the day's menu, picks a pickup slot, pays online through a payment gateway and receives a digital token. Canteen staff see incoming orders in a kitchen queue ordered by pickup slot, mark them as being prepared and ready, and the student is notified to collect the order by showing the token. A canteen manager maintains the menu, prices, item availability and the number of orders each pickup slot can take. The design challenge is the lunch-hour peak, when hundreds of orders arrive within minutes: the system must cap orders per slot, keep the queue fair, and never lose or duplicate a token or a payment.

**Actors**

| Actor | What they do |
|---|---|
| Student | Browses the menu, places a pre-order with a pickup slot, pays, receives a token, tracks status, cancels within the allowed window |
| Canteen staff | Views the order queue, updates order status (accepted, preparing, ready, collected), verifies the token at pickup |
| Canteen manager | Manages menu items, prices, availability and pickup-slot capacity; views daily sales |
| Administrator | Manages user accounts and roles so that system access is controlled |
| Payment gateway (external system) | Processes payments and refunds and confirms them through a callback |

**Scope for the semester:** online food ordering with a pickup slot, menu management, online payment, digital token generation, order status tracking, peak-hour queue management (slot capacity limits) and user account management.

**Out of scope:** stock and inventory management, supplier billing, delivery to hostels, loyalty or reward points.

### 6.3 Project characteristics

| Factor | Rating (1–5) | Reason |
|---|---|---|
| Requirement clarity | 3 | The core flow (menu, order, pay, token) is clear, but slot rules, the cancellation and refund policy and the kitchen screen layout are not yet agreed with the canteen. |
| Expected requirement change | 4 | Menu items, prices, combos and slot capacity will change once the canteen trials the system. |
| Technical risk | 4 | Payment callbacks and refunds, plus a burst of orders at lunch that the queue must absorb without losing or duplicating tokens. |
| Need for early delivery | 4 | A basic order-and-token flow is needed early so it can be load-tested and shown to canteen staff. |
| Availability of users for feedback | 4 | Students are classmates and easy to reach; canteen staff are free only outside peak hours. |
| Need for formal documentation or compliance | 2 | No regulator is involved and card data stays with the gateway; an audit trail of payments and refunds is still needed. |

**Reading of the profile.** Requirements are only partly clear and will change, technical risk is high in two specific places, and users are available. This points towards an iterative model with explicit risk handling, not a plan-driven one.

### 6.4 Models considered

| Model | Short description | Expected fit for this project |
|---|---|---|
| Waterfall | Requirements, design, code, test and deploy, each done once in sequence | Poor: menu and slot rules will change, and the canteen would see nothing until the end |
| Incremental | Planned increments, each adding features to a working system | Good for one developer, but the increments are planned up front and are hard to re-plan |
| Prototyping | A quick prototype, often of the UI, to clarify what users want | Good for the ordering and kitchen screens, but does nothing about payment or load risk |
| Spiral | Repeated cycles of planning, risk analysis, engineering and evaluation | Strong on risk, but too heavy for one student on weekly deadlines |
| Scrum | Fixed-length sprints, product backlog, daily stand-up, review and retrospective | Strong: absorbs change, delivers early and matches the lab's sprint-per-experiment rhythm; its ceremonies need scaling down for one person |
| Kanban | Continuous flow with work-in-progress limits on a visual board | Simple for one person and handles change, but has no fixed release points while the lab has fixed submission dates |

V-Model, Unified Process and XP were not shortlisted. The V-Model's strength is traceability for regulated systems, which this project does not need. RUP is heavy for a single developer. XP's practices (test-first, continuous integration) are useful and are partly adopted in Section 6.7, but XP alone says little about planning and risk, and pair programming is not possible alone.

### 6.5 Weighted decision matrix

Scores are from 1 (poor fit) to 5 (excellent fit) for this project. The spreadsheet with live formulas is `docs/exp1-decision-matrix.xlsx`.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum | Kanban |
|---|---|---|---|---|---|---|---|
| Handles changing requirements (menu, prices, slot rules) | 20 | 1 | 3 | 4 | 4 | 5 | 5 |
| Early working release | 15 | 1 | 4 | 2 | 2 | 5 | 3 |
| Frequent feedback from students and canteen staff | 15 | 1 | 3 | 5 | 3 | 4 | 3 |
| Risk control (payment gateway, lunch-hour peak) | 20 | 2 | 3 | 2 | 5 | 4 | 2 |
| Fits one student working alone with weekly lab deadlines | 15 | 3 | 5 | 3 | 2 | 3 | 3 |
| Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 2 | 2 |
| **Weighted score (out of 5)** | **100** | **2.10** | **3.45** | **3.00** | **3.45** | **3.90** | **3.05** |
| **Rank** | | 6 | 2 (tie) | 5 | 2 (tie) | 1 | 4 |

**Calculation.** Weighted score = Σ(weight × score) ÷ 100.

| Model | Σ(weight × score) | ÷ 100 |
|---|---|---|
| Waterfall | 20×1 + 15×1 + 15×1 + 20×2 + 15×3 + 15×5 = 20 + 15 + 15 + 40 + 45 + 75 = 210 | 2.10 |
| Incremental | 20×3 + 15×4 + 15×3 + 20×3 + 15×5 + 15×3 = 60 + 60 + 45 + 60 + 75 + 45 = 345 | 3.45 |
| Prototyping | 20×4 + 15×2 + 15×5 + 20×2 + 15×3 + 15×2 = 80 + 30 + 75 + 40 + 45 + 30 = 300 | 3.00 |
| Spiral | 20×4 + 15×2 + 15×3 + 20×5 + 15×2 + 15×4 = 80 + 30 + 45 + 100 + 30 + 60 = 345 | 3.45 |
| Scrum | 20×5 + 15×5 + 15×4 + 20×4 + 15×3 + 15×2 = 100 + 75 + 60 + 80 + 45 + 30 = 390 | 3.90 |
| Kanban | 20×5 + 15×3 + 15×3 + 20×2 + 15×3 + 15×2 = 100 + 45 + 45 + 40 + 45 + 30 = 305 | 3.05 |

**Why some scores are not obvious.**

- Scrum gets only 3 for fitting one student, because Scrum is designed for a team: its three roles and daily stand-up have to be scaled down when one person does everything.
- Incremental gets 5 on the same criterion, because a single developer can simply build one planned slice after another with no coordination overhead.
- Scrum gets 4, not 5, for feedback because canteen staff can only join reviews outside peak hours.
- Scrum gets 4 for risk control: sprints surface risk early, but Scrum has no formal risk-analysis step the way Spiral does.
- Prototyping gets 2 for risk control because a UI prototype tells us nothing about payment callbacks or peak load.

### 6.6 Selected model and justification

**Decision: Scrum with one-week sprints, scaled down for one developer, starting with a risk-driven Sprint 0 borrowed from the Spiral model.**

Scrum scored 3.90, ahead of Incremental and Spiral (both 3.45) by 0.45. Scrum already delivers the system incrementally, one working increment per sprint, so the strength of the Incremental model is kept. Spiral's advantage, explicit risk analysis, matters for this project, so it is added to Scrum:

- **Sprint 0 (risk spike, one week).** Before any feature sprint, I (a) integrate the payment gateway's test mode end to end, including a failed payment and a refund, and (b) write a simple load test that fires a lunch-hour burst of orders at a stub order API. A paper prototype of the student ordering screen and the kitchen queue screen is also shown to two canteen staff and a few students.
- **Risk review in every sprint planning.** The top three risks are re-rated at the start of each sprint, as a short Spiral-style risk analysis.

**Reasons tied to this project:**

1. **The requirements will change.** Menu items, prices, combos and slot capacity will be adjusted once the canteen uses the system. Scrum's product backlog lets me reorder work every week without redoing a fixed plan, which the Incremental model does not allow as easily.
2. **An ordering flow is needed early.** Scrum delivers a working increment every sprint. A basic "browse, order, pay, get token" flow can be shown at the end of Sprint 1 and then load-tested, which Waterfall would only allow at the end.
3. **The two main risks are attacked first.** Sprint 0 tests the payment gateway and the peak-load behaviour before the rest of the system is built on top of them. Pure Scrum would not guarantee this, which is why the Spiral practice is added.
4. **Users are reachable.** Students are classmates and canteen staff can join a short review after the lunch rush, so a one-week review cycle with real feedback is realistic.
5. **It matches how the lab runs.** The manual already treats each experiment as a sprint with a board, so Scrum's rhythm fits the timetable even for one person.

### 6.7 Tailoring for an individual project

| Aspect | Decision |
|---|---|
| Sprint length | One week, lab session to lab session, so each experiment is one sprint. Sprint 0 is the risk spike described above. |
| Roles | I act as product owner, Scrum master and developer. The faculty is the main stakeholder; canteen staff and classmates are users giving feedback. |
| Sprint planning | First 15 minutes of each lab: pick the experiment tasks and stories for the week, set a sprint goal, re-rate the top three risks. |
| Daily stand-up | Replaced by a short daily log (done, next, blocked) on the board, three days a week. |
| Sprint review | End of each lab: show the experiment output to the faculty. Every second sprint, show the working increment to canteen staff between 3 pm and 5 pm. |
| Retrospective | 10 minutes after the review, written in `docs/retro.md`: one thing to keep, one to change. |
| Product backlog | GitHub Projects board with columns Backlog, Sprint, In progress, Review, Done. The first 11 user stories (US01–US11) are listed in Appendix A. |
| Definition of done | Work done on a branch and merged through a pull request; self-review checklist completed (notation correct, consistent with earlier experiments, files exported); UML and data models updated if affected; tests pass in CI; experiment tagged `expN-final`. |
| Engineering practices (from XP) | Branch per backlog item, small pull requests, unit tests written alongside code for payment and slot-capacity logic, continuous integration with GitHub Actions. |
| Tools | GitHub (repository, Projects, Actions), ProjectLibre, MySQL Workbench, draw.io, Modelio, JUnit, Selenium, JMeter, as named in the manual. |

**Artefacts to be produced in Experiments 2–10**

| Exp | Artefact | Link to the process |
|---|---|---|
| 2 | Work breakdown structure and Gantt chart (ProjectLibre) | Sprints and Sprint 0 appear as phases; release plan for the backlog |
| 3 | ER model and `schema.sql` (MySQL Workbench) | Orders, order items, slots, tokens, payments, refunds |
| 4 | Data flow diagrams and data dictionary (draw.io) | Order, payment and token flows |
| 5 | State and activity diagrams | Order life cycle: placed → paid → preparing → ready → collected, or cancelled → refunded |
| 6 | Use case and class diagrams (Modelio) | One use case per backlog epic |
| 7 | Sequence and communication diagrams | Payment callback and token generation |
| 8 | Architecture diagram | Order queue and slot-capacity component designed for the lunch peak |
| 9 | Test plan, JUnit, Selenium and JMeter tests | JMeter reuses the Sprint 0 load test |
| 10 | UI design | Student ordering screens and kitchen queue screen, refined from the Sprint 0 paper prototype |

### 6.8 Risks of the chosen model and how I will reduce them

| Risk | Effect | Mitigation |
|---|---|---|
| No second person to review work | Mistakes in diagrams or code go unnoticed | Written self-review checklist before every merge; CI runs tests automatically; faculty feedback at each review is recorded as backlog items |
| Scope creep from new menu or feature ideas | Core features slip | Out-of-scope list kept in the README; new ideas go to the backlog, not the current sprint |
| Scrum produces thin documentation | Later experiments lack consistent models | Updating the UML and data models is part of the definition of done |
| Payment integration fails late | Ordering flow unusable | Payment test mode integrated in Sprint 0, including failure and refund paths; payment callbacks handled so a repeated callback cannot create a second order |
| Peak-load problems found only at the end | Lost or duplicated tokens at lunch | Load test written in Sprint 0 and re-run every sprint once the order API exists; slot capacity enforced in the database, not only in the UI |
| Canteen staff not available for reviews | Kitchen screen does not match how staff work | Reviews scheduled between 3 pm and 5 pm; classmates act as stand-ins for the ordering side |
| One person's capacity drops in exam weeks | Sprint goals missed | Lighter sprints during CAT and FAT weeks; each sprint goal limited to one experiment plus at most two stories |

### 6.9 Screenshots

![Weighted decision matrix](screenshots/Fig1_Decision_Matrix.png)

*Figure 1: Weighted decision matrix in the spreadsheet (`docs/exp1-decision-matrix.xlsx`). Blue cells are inputs; scores are computed with SUMPRODUCT.*

![Repository README](screenshots/Fig2_Repository_README.jpg)

*Figure 2: Team repository `canteen-preorder-system` with the project README.*

![Docs folder](screenshots/Fig3_Docs_Folder.jpg)

*Figure 3: Experiment 1 files committed to the `docs` folder.*

![Project board](screenshots/Fig4_Project_Board.jpg)

*Figure 4: GitHub Projects board with the five workflow columns: Backlog, Sprint, In progress, Review and Done.*

![Backlog table](screenshots/Fig5_Backlog_Table.jpg)

*Figure 5: Product backlog (table view) with user stories US01–US11.*

![Status groups](screenshots/Fig6_Backlog_Table_Status.jpg)

*Figure 6: Experiment 1 task issues assigned to Ambika-19-hub, grouped by status.*

![Issues list](screenshots/Fig7_Issues_List.jpg)

*Figure 7: Repository issues for the user stories and Experiment 1 tasks.*

## 7. Consistency check against earlier experiments

This is the first experiment, so there are no earlier outputs to check against. It sets the baseline for later experiments: the actor list, the scope and out-of-scope list in Section 6.2, and the backlog in Appendix A. The actor list matches the project README in the repository. From Experiment 2 onward, every new model is checked against these.

## 8. Result

The Canteen Pre-order and Token System was rated on six project factors, and six process models were scored against six weighted criteria. Scrum came first with a weighted score of 3.90 out of 5, ahead of Incremental and Spiral at 3.45. The project will use Scrum scaled down for one developer, with one-week sprints aligned to the lab sessions and a Spiral-style risk spike (Sprint 0) on payment integration and lunch-hour load. The ceremonies, definition of done and the artefacts for Experiments 2–10 are fixed, and the first product backlog of 11 user stories is on the GitHub Projects board (Figures 4–7).

## 9. Repository link and tag

- Repository: https://github.com/Ambika-19-hub/canteen-preorder-system
- Project board: https://github.com/users/Ambika-19-hub/projects/1
- Tag: `exp1-final`
- Files: `docs/exp1-process-model.md`, `docs/exp1-decision-matrix.xlsx`, `docs/screenshots/`

## 10. AI-use declaration

| Item | Details |
|---|---|
| Assistant used | Claude (Anthropic) |
| What I asked | I shared the Experiment 1 lab manual and asked for help preparing the process-model report, decision matrix and backlog for the Canteen Pre-order and Token System, adapted to an individual project. I also asked it to add user stories US07–US11 and the three EXP1 task issues to my GitHub board, set their statuses, and take the screenshots in Section 6.9. |
| What I accepted | ______________________________________________ |
| What I changed and why | ______________________________________________ |

## Appendix A. Initial product backlog

These are the user stories on the GitHub Projects board (Figures 4–7), each created as an issue in the repository.

| ID | User story | Issue |
|---|---|---|
| US01 | As a student, I want to log in so that I can access the system. | #1 |
| US02 | As a student, I want to view the menu so that I can select food. | #2 |
| US03 | As a student, I want to place an order so that I can avoid waiting in queues. | #4 |
| US04 | As a student, I want to pay online so that I can complete my purchase. | #5 |
| US05 | As a student, I want to receive a digital token so that I can collect my food. | #6 |
| US06 | As a student, I want to track my order so that I know when my food is ready. | #7 |
| US07 | As canteen staff, I want to view incoming orders so that I can prepare food. | #8 |
| US08 | As canteen staff, I want to update order status so that students are informed. | #9 |
| US09 | As a canteen manager, I want to update the menu so that students can see available food items. | #10 |
| US10 | As an administrator, I want to manage user accounts so that system access is controlled. | #11 |
| US11 | As canteen staff, I want to manage the order queue so that peak-hour congestion is reduced. | #12 |

**Experiment 1 task issues on the board:** #13 EXP1 – Weighted Decision Matrix (Done), #14 EXP1 – Process Model Report (In progress), #15 EXP1 – GitHub Project Board (Done).
