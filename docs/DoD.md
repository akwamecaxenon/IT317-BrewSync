# BrewSync – Definition of Done (DoD)
**Coffee Shop Inventory & Consumption Management System · Web and Android · Scrum, 7 sprints · Budget cap ₱1,000,000**

## What "Done" means for us
A Definition of Done (DoD) is the team's shared standard for deciding whether a planning deliverable, user story, feature, or development task is genuinely complete. An item that fails any check is not marked **Done**. It stays open (or moves back to **In Progress** / **Rework** on the GitHub Kanban board) with the missing items written down and an owner assigned to close them.

BrewSync uses **two sets of Definition of Done**, matching the two stages of our project:
- **Planning DoD:** defines the conditions that must be satisfied before a planning task, artifact, or backlog deliverable is considered complete. Nothing here requires working application code or executed software tests.
- **Development DoD:** defines the quality, verification, security, integration, and documentation standards that must be satisfied before a developed user story, feature, or technical task is considered complete and shippable.

All core planning deliverables must satisfy the **Planning DoD** before development sprints rely on them, and every developed item must satisfy the **Development DoD** before it can be moved to **Done** and demoed in a Sprint Review.

**Terms used.** Deliverable = a planning document, backlog sheet, user story, feature, or WBS task. **PO** = Project Manager / Product Owner. **SM** = Scrum Master. Team roles follow the BrewSync Cost Estimate and Gantt Chart: UI/UX & Mobile Application Developer, Backend & Database Developer, Cloud & Infrastructure / Deployment Lead, Testing & Security Lead, and Marketing, Documentation & User Training Lead.

---

## A. PLANNING DoD
*Question answered: Is this planning task or deliverable complete, consistent with the rest of the project plan, reviewed, and agreed by the team so planning work can be closed?*

### A1. Completeness of documented requirements
- Every functional requirement is documented in plain language and mapped to the five BrewSync modules: **User Account Management (`B1`)**, **Inventory Management (`B2`)**, **Beverage Management (`B3`)**, **Reports & Analytics (`B4`)**, and **Search & Transactions (`B5`)**.
- Scope boundaries (what is in scope vs. out of scope for the 7-sprint release and the Week 8 MVP demo) are explicitly written so no hidden assumptions remain.
- Platform coverage (Web, Android, or both) is stated for every feature and task, with Web and Android work separated consistently across planning documents.
- Core business rules and domain definitions are finalized and documented without gaps (for example: how "low stock" is evaluated `<= minimum threshold`, how beverages link to ingredient recipes for automatic deduction, supported cup sizes, and which user roles — barista, shop manager, or admin — can perform each action).
- Non-functional requirements (HTTPS transport, password encryption/hashing, input validation/sanitization, cross-platform data sync, read-only transaction audit trail, and busy-counter usability) are documented alongside functional requirements.

### A2. Reviewed and organized product backlog
- The product backlog contains all 5 Epics (`B1`–`B5`), all 12 Features (`F1.1`–`F5.2`), and all 25+ User Stories (`S1.1.1`–`S5.2.2`), plus any newly identified prerequisite stories (such as Beverage Recipe Management or cloud/repository setup).
- Every backlog item uses one consistent ID scheme (`B#` → `F#.#` → `S#.#.#` → WBS `#. #.#.#`) and matching titles across the WBS, Gantt Chart, Backlog Grooming sheet, User Story List, and GitHub Project board.
- Items are cleanly structured, deduplicated (no duplicate entries such as repeated `Implement encryption` rows without distinction), and grouped by module, feature, and target sprint (Sprints 1–7).
- Backlog items are sized using one agreed estimation scale (story points mapped consistently to man-hours), and oversized items exceeding one sprint or > 8 story points are split before the backlog deliverable is closed.
- The backlog has been groomed with the team, ordered from highest to lowest value, and set up on the team's GitHub Project Kanban board (`IT317-BrewSync`).

### A3. Defined user stories and acceptance criteria
- Every user story follows the standard format — *"As a [role], I want [goal] so that [benefit]"* — using consistent, agreed BrewSync user roles.
- Every user story passes all six **INVEST** checks (Independent, Negotiable, Valuable, Estimable, Small, Testable), recorded in `6_BrewSync_User_Story_List`.
- Every user story has clear, testable **Given / When / Then** acceptance criteria covering the happy path, input validation, error messages, empty/loading states, edge cases, security rules, and Web/Android parity (for example, `AC1`–`AC10` on each story).
- The **Testing & Security Lead** has reviewed the acceptance criteria and confirmed they are unambiguous enough to derive test cases for the matching WBS Test tasks (for example `1.1.5 Test Login Function` and `2.1.5 Test Ingredient Inventory Function`).
- The **Product Owner** has completed the review columns (`PO: Decision (Approved / Rework)`, `PO: Value comment`, and `Date`) with formal **Approved** status on every story entering planning baseline.

### A4. Identified priorities and dependencies
- Every epic, feature, and user story has a **MoSCoW priority** (`Must`, `Should`, `Could`, `Won't`) assigned by the PO with a brief justification aligned to the Week 8 MVP demo and final Sprint 7 release.
- All task predecessors and successors are explicitly recorded and logically valid across sprints (for example, Login testing finishes inside Sprint 1 rather than waiting on later modules; `3.1.3 Automatic Inventory Deduction` follows `3.1.2 Beverage Recording` and recipe setup).
- The **Critical Path** is identified and verified in the Network Diagram (currently 30 working days across Features 2.0 and 3.0 on the Backend & Database Developer chain), with float/slack documented for non-critical paths.
- External dependencies (cloud hosting, managed database, authentication service, SSL/domain, Google Play Developer account, 2 physical Android test devices, pilot coffee shop input) and key constraints (₱1,000,000 budget cap, 3.5-month timeline, 7-role team capacity) are documented with owners and risk mitigations.

### A5. Completed planning documentation
- All required planning artifacts are complete, formatted cleanly, and free of placeholder text or broken formulas/dates:
  - Project Charter & Scope / Requirements documentation
  - Work Breakdown Structure (WBS)
  - Gantt Chart (with valid, uniform date formats and zero `end date < start date` errors)
  - Network Diagram & Critical Path Analysis
  - Cost Estimate (within the ₱1,000,000 budget cap including the 10% contingency reserve)
  - Product Backlog & Sprint 1–7 Backlog Grooming sheet
  - User Story List (`6_BrewSync_User_Story_List`) with metadata (`Team`, `Prepared by`, `Date`) filled in
  - Definition of Ready (DoR) and Definition of Done (DoD)
- Every document uses matching names, IDs, roles, and dates so there are no contradictions between files.
- Finalized planning documents are stored in the team's shared repository/drive (`IT317-BrewSync` and shared Google Drive folder) with version/date noted so everyone works from the latest baseline.

### A6. Team review and agreement
- The **Product Owner**, **Scrum Master**, and all technical/functional leads (UI/UX, Backend, Cloud, Testing & Security, and Marketing/Docs/Training) have reviewed the planning deliverables together in a planning/grooming review session.
- Open questions, clarifications, and review comments raised by team members or the instructor/sponsor have been resolved and recorded (no blocking TBD items remain unassigned).
- Each role-holder confirms their assigned tasks, capacity, and hand-offs are realistic for the 7-sprint schedule.
- The PO and SM formally sign off that the planning deliverable is complete and ready to serve as the baseline for Sprint 1 execution.

### A7. Other relevant planning completion criteria
- **Budget alignment verified:** Any tool, cloud service, hardware (test devices), or training/printing expense implied by the planning deliverable is accounted for in the Cost Estimate without exceeding the **₱1,000,000** cap (respecting the tight **₱1,992** headroom).
- **Governance & workflow ready:** The GitHub repository (`akwamecaxenon/IT317-BrewSync`), GitHub Project Kanban board, issue/PR templates, labels, branch naming rules, and sprint milestones are configured so the team can immediately track execution.
- **Traceability verified:** Every planned requirement can be traced end-to-end across `Epic → Feature → User Story → WBS Task → Gantt Row → GitHub Issue`.

### Planning DoD quick checklist
- [ ] All functional, non-functional, platform (Web/Android), and business-rule requirements documented with no scope gaps
- [ ] Product backlog organized, deduplicated, consistently numbered (`B#` / `F#.#` / `S#.#.#`), estimated on one scale, and loaded into GitHub Kanban
- [ ] All user stories follow standard format, pass INVEST, have testable Given/When/Then ACs, and are marked **Approved** by the PO
- [ ] MoSCoW priorities, logical predecessors/successors, critical path, external dependencies, and risks documented
- [ ] WBS, Gantt Chart (clean dates), Network Diagram, Cost Estimate, Backlog Grooming, User Story List, DoR, and DoD are complete, consistent, and versioned
- [ ] Full team review completed; open questions resolved; PO and SM formally signed off
- [ ] Cost impact checked against the ₱1,000,000 cap; GitHub workflow and end-to-end traceability established

---

## B. DEVELOPMENT DoD
*Question answered: Is this developed user story, feature, or task completely built, reviewed, tested, bug-free, integrated, documented, and shippable so it can be moved to **Done**?*

### B1. Completed implementation
- All functional scope of the user story and linked WBS subtask (Web and/or Android, backend API, database schema, cloud config) is fully implemented — no stubbed actions, hardcoded mock data, or skipped edge cases.
- UI/UX implementation matches the approved Figma/design files across **all states**: default, empty (e.g., *"No data yet"*, *"No transactions yet"*), loading (disabled submit buttons with loading indicators), error (consistent wording across Web and Android), and success.
- Web views are responsive (including narrow viewports where the navigation menu collapses cleanly), and Android screens render legibly without layout clipping or unintended horizontal scrolling on mid-range test devices.
- Code compiles and builds cleanly for Web and/or Android with zero build errors and no new critical linter/compiler warnings.
- Security requirements applicable to the item are implemented: HTTPS-only communication, encrypted/hashed password storage (never plain text), input validation & XSS/injection sanitization, protected route/session enforcement, server-side timestamps on logs, and zero hardcoded secrets or credentials in the repository.

### B2. Code review
- Work is committed on a properly named feature branch referencing the Story/Issue ID (for example `feat/S1.1.1-login-web`) and submitted via a **Pull Request (PR)** in `IT317-BrewSync`.
- The PR description links the GitHub issue, summarizes the changes, notes any database/config updates, and includes screenshots or evidence for UI changes.
- At least **one peer reviewer** (another developer or the Testing & Security Lead) has reviewed the code for correctness, readability, maintainability, adherence to coding standards, and security risks.
- All reviewer comments and requested changes are addressed and resolved, and the PR is cleanly merged into the target integration branch (`develop` / `main`) with no unresolved merge conflicts.

### B3. Successful testing
- Developer **unit tests** (and API/component tests where applicable) are written for new business logic — especially critical calculations such as ingredient auto-deduction (`S3.1.2`), cup stock updates (`S3.2.2`), threshold checks (`S2.2.1`–`S2.2.2`), and report/analytics aggregation (`S4.1.1`, `S4.2.2`) — and all tests pass.
- The **Testing & Security Lead** (someone other than the developer who wrote the code) executes the matching WBS Test task (for example `1.1.5 Test Login Function` or `2.1.5 Test Ingredient Inventory Function`) against the test/staging build.
- Testing covers happy paths, boundary conditions (0, negative, decimals, empty fields, duplicates), error/offline recovery (no app crashes), and security checks (session invalidation on logout, masked passwords, XSS rejection).
- Cross-platform verification is passed on both **Web browsers** and **physical Android test devices** when the story spans both platforms.
- Regression testing confirms that merging the item has not broken any previously completed BrewSync features.

### B4. Acceptance criteria satisfied
- **100% of the approved Acceptance Criteria** (`AC1`–`AC10` in `6_BrewSync_User_Story_List`) for the user story are verified as **Pass** with clear yes/no evidence (test log, checklist, or screenshots attached to the GitHub issue/PR).
- Data integrity rules specified in the ACs are verified end-to-end: for example, failed beverage records deduct zero ingredients and create zero transactions (`S3.1.2` AC4–AC5, `S5.2.1` AC7), and saved transactions are strictly read-only (`S5.2.1` AC8, `S5.2.2` AC8).
- Cross-platform consistency ACs pass: records created, updated, or deleted on Web immediately show identical values on Android, and vice versa.
- The **Product Owner** has reviewed the working feature on staging (or during demo check) and confirmed it satisfies the user story's intent and business value.

### B5. Bug identification and resolution
- All defects found during development, code review, or QA testing are logged as GitHub Issues with clear reproduction steps, platform (Web/Android), expected vs. actual results, and severity (`Critical`, `High`, `Medium`, `Low`).
- **Zero Critical or High severity defects** remain open on the story or feature before it can be marked Done.
- All **Medium** defects tied to the story's acceptance criteria are fixed, re-tested, and closed by the Testing & Security Lead.
- Any deferred **Low** cosmetic defect is explicitly agreed with the PO and tracked as a separate backlog issue (never left undocumented).

### B6. Documentation updated
- **Technical documentation** is updated in the repository when code changes affect architecture, setup steps, environment variables, database schema/migrations, or API contracts shared by Web and Android.
- **Test documentation** (test cases, test execution status, and defect summary) is updated by the Testing & Security Lead.
- **User-facing & training documentation** (user manual sections, barista/manager quick guides, or demo materials) is updated — or a linked documentation task is handed off and tracked for the **Marketing, Documentation & User Training Lead** — whenever user workflows or screens change.
- **Project tracking** is updated: GitHub issue linked to its PR, labels/sprint fields accurate, actual hours logged, and Kanban card moved to **Done**.

### B7. Integration with other components, when applicable
- Web and Android clients integrate cleanly with the shared backend APIs and cloud database using the agreed API contracts (no platform-specific hacks or divergent data models).
- Dependent modules interact cleanly end-to-end — for example:
  - Login/Logout (`B1`) protects all other modules (`B2`–`B5`).
  - Beverage Recording (`S3.1.1`) triggers Automatic Inventory Deduction (`S3.1.2`), which updates Ingredient Inventory (`B2`), triggers Low-Stock Alerts (`S2.2.2`), logs an immutable Transaction (`S5.2.1`), and feeds Daily Reports (`S4.1.1`) and Analytics (`S4.2.1`–`S4.2.2`).
- Database migrations run cleanly on the shared **staging environment**, and the integrated build is deployed and smoke-tested on staging (not only on a developer's local machine).
- Items that are standalone (for example an isolated static UI component before backend hookup) explicitly state *"Integration: not applicable at this subtask"* and link to the integration subtask that completes the flow.

### B8. Other relevant development completion criteria
- **Demo-ready for Sprint Review:** The completed item can be demonstrated live on the staging Web URL and/or Android build without developer workarounds.
- **Sprint-level closure:** At the end of each sprint (Sprints 1–7), all completed stories form one integrated working increment, any unfinished work is returned to the backlog with PO agreement, cloud/tool spend is checked against the **₱1,000,000** budget cap, and a Sprint Retrospective action item is logged.
- **Release / MVP readiness (Week 8 MVP & Sprint 7 Final Handover):** Before release closure, production hosting/HTTPS/database and the Android release build are live and backed up, a full security audit is signed off by the Testing & Security Lead, pilot coffee shop staff training & evaluation (Sprint 7) are completed, and the 2-month post-deployment maintenance handover plan is ready.

### Development DoD quick checklist
- [ ] Full story/subtask scope implemented cleanly (Web & Android states, responsive/mobile UI, zero build errors)
- [ ] Security controls implemented (HTTPS, hashed passwords, input sanitization, session protection, no committed secrets)
- [ ] PR opened from feature branch, peer-reviewed, comments resolved, and merged cleanly
- [ ] Unit tests pass and independent QA/security testing completed by Testing & Security Lead (including regression & real Android device checks)
- [ ] 100% of story Acceptance Criteria (`AC1`–`AC10`) verified as Pass and accepted by the PO
- [ ] Zero open Critical/High/AC-blocking bugs; any deferred Low bugs logged as separate GitHub issues
- [ ] Technical docs (API/DB/README), test evidence, user/training doc updates, and GitHub Kanban tracking updated
- [ ] Integrated cleanly with shared backend/dependent modules and deployed & smoke-tested on staging
- [ ] Ready for live Sprint Review demo and aligned with budget/release gates

---

## How the team uses the DoD
- **Planning closure:** Before the team locks a planning artifact or begins Sprint 1, the Scrum Master and Product Owner verify each planning deliverable against the **Planning DoD**. Anything with gaps (such as missing PO sign-off or broken Gantt dates) stays open until fixed.
- **During the sprint (Kanban gate):** When a developer finishes coding and opens a PR, the card moves to **In Review / QA**. It can only move to **Done** once every applicable item in the **Development DoD** is verified by peer review, the Testing & Security Lead, and the PO.
- **Sprint Review:** Only items that fully meet the **Development DoD** are counted in sprint velocity and demonstrated as completed work. Partially finished work is never marked "Done."
- **Sprint Retrospective:** The Scrum Master reviews the DoD with the team at each retrospective and refines it whenever recurring bugs, integration slips, or rework show a gap in our quality standard.

## Gaps in the current planning deliverables that the Planning DoD already catches
Applying the **Planning DoD** to the current BrewSync files immediately surfaces items that must be closed before planning is considered **Done**:
1. **Unapproved User Stories (fails A3 & A6):** In `6_BrewSync_User_Story_List`, all 25 stories (`S1.1.1`–`S5.2.2`) have blank `PO: Decision`, `PO: Value comment`, and `Date` cells, and the sheet header (`Team`, `Prepared by`, `Date`) is blank.
2. **Missing Beverage Recipe Management requirement (fails A1 & A2):** Stories `S3.1.2` and `S2.1.3` depend on beverage ingredient recipes, yet neither the WBS/Gantt nor the User Story List includes a story or task to create/manage recipes.
3. **Corrupted Gantt Chart dates & sprint-breaking dependencies (fails A4 & A5):** Mixed `DD/MM` vs. `MM/DD` date parsing flipped ~40 dates (for example `1.1.3.2` starts Nov 9 and ends Sept 14), and `1.1.5 Test Login Function` is scheduled in October after `3.1.4 Test Beverage Recording Function`.
4. **Incomplete & inconsistent Backlog Grooming (fails A2 & A5):** Only Login and Register are groomed (500 hours total), story points do not map consistently to hours (`1 pt = 4h` vs `8 pts = 80h`), assignees are placeholders (`A`/`B`), and names do not match the WBS or User Story List.
5. **ID, module name & user role mismatches (fails A1 & A2):** Feature IDs appear as `S1.1`–`S5.2` in the Epic CSV vs. `F1.1`–`F5.2` in the User Story List; Module 1 has three different names; and the DoR mentions an `admin` role that does not exist in the 25 user stories.
6. **Uninitialized GitHub repository & Kanban board (fails A2 & A7):** `https://github.com/akwamecaxenon/IT317-BrewSync` currently has zero commits, zero governance docs (`DoR.md`/`DoD.md`/`README.md`), zero issues, and no GitHub Project Kanban board.
