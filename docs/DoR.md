# BrewSync – Definition of Ready (DoR)
**Coffee Shop Inventory & Consumption Management System · Web and Android · Scrum, 7 sprints · Budget cap ₱1,000,000**

## What "Ready" means for us
A Definition of Ready (DoR) is the team's checklist for deciding whether an item is prepared enough to move to the next stage of work. An item that fails the checklist is not rejected. It goes back to the backlog with the gaps written down and an owner assigned to close them.

BrewSync has two stages of readiness, because the project is currently in the planning stage: the WBS, Gantt Chart, Network Diagram, Cost Estimate and Sprint 1 backlog grooming exist, but no development has started.

- **Planning DoR:** is the item prepared well enough to be groomed, estimated, prioritized and placed in the sprint plan?
- **Development DoR:** is the item prepared well enough that a developer can pick it up on day one of a sprint and finish it without waiting on anyone?

An item must pass the Planning DoR before it can be considered for the Development DoR.

**Terms used.** Item = a user story, feature or WBS task. PO = Project Manager / Product Owner. SM = Scrum Master. Roles follow the project team: UI/UX & Mobile Application Developer, Backend & Database Developer, Cloud & Infrastructure / Deployment Lead, Testing & Security Lead, and Marketing, Documentation & User Training Lead.

---

## A. PLANNING DoR
*Question answered: Is this item well enough understood to be planned? Nothing here requires code, a working build or executed tests.*

### A1. Clarity of requirements
- The item has a unique ID that matches the WBS numbering (for example `2.2.2 Implement Minimum Stock Threshold Setting`) and sits under the correct module: User Account Management, Inventory Management, Beverage Management, Reports & Analytics, or Search & Transactions.
- The business need is stated in plain language: which coffee shop problem it solves (for example, preventing stock-outs of ingredients and cups) and which user it serves.
- The scope is written as what is in and what is out, so that no one has to guess the boundaries.
- Platform coverage is stated: Web, Android, or both. If both, the Web and Android variants are listed separately, as in the Gantt Chart.
- Terms and business rules are defined (for example, what counts as "low stock", how a beverage maps to ingredient quantities, what a "cup" unit is).
- The Product Owner has reviewed the item and confirmed it is a real requirement and not an assumption.

### A2. Completeness of the user story
- The story follows the format *"As a [barista / shop manager / admin], I want [goal] so that [benefit]"*, with a named role.
- The story is small enough to be completed in one sprint. If it is larger, it is split before it is considered ready. The same rule already applies to features that are broken into Design, Implement and Test tasks.
- The story is independent enough to be planned on its own, and its relationship to other stories is written down (see A5).
- Non-functional needs that apply to the story are noted: for example security (encryption, input validation), performance, and usability for staff working at a busy counter.

### A3. Acceptance criteria
- There are at least 2–3 acceptance criteria, each written as a testable statement, preferably Given / When / Then.
- Criteria cover the normal flow, at least one error or edge case (for example invalid login, negative stock quantity, empty search results), and any data validation rule.
- Each criterion can be checked by someone other than the author, with a clear yes or no result.
- The Testing & Security Lead has read the criteria and agrees the matching Test task in the WBS (for example `2.1.5 Test Ingredient Inventory Function`) can be written from them.

### A4. Identified priorities
- The item has a priority (for example MoSCoW: Must, Should, Could, Won't) assigned by the Product Owner, with a one-line reason.
- Priority is consistent with the MVP plan. Items needed for the MVP demo, such as login, ingredient inventory, beverage recording and automatic inventory deduction, are marked as such.
- The item has a position in the product backlog relative to other items, so the order of work is clear.

### A5. Dependencies and constraints
- Predecessors and successors are recorded and match the Gantt Chart and Network Diagram (for example, `3.1.3 Automatic Inventory Deduction` depends on `3.1.2 Beverage Recording`).
- It is stated whether the item lies on the critical path. Critical-path items get extra scrutiny, because any delay moves the end date.
- External dependencies are named: cloud services, authentication provider, Google Play Developer account, test devices, or input from the pilot coffee shop.
- Known constraints are listed: the ₱1,000,000 budget cap and the small headroom in the Cost Estimate, the fixed project timeline, team capacity, and the Web plus Android scope.
- Known risks and assumptions are recorded with an owner.

### A6. Availability of necessary information
- The sources of information are identified and reachable: the Project Charter, stakeholder or coffee shop interview notes, sample inventory and beverage recipes, and sample reports the shop wants.
- Open questions are written down, each with an owner and a due date. No question that blocks the item is left unassigned.
- Any needed stakeholder (for example the shop owner or the instructor/sponsor) is available for clarification during the planning window.

### A7. Other planning requirements
- **Estimable:** the team understands the item well enough to give a rough size. A story point estimate or man-hour estimate is proposed during backlog grooming, and the item is flagged if it is too uncertain to estimate.
- **Assigned to a role:** the responsible role is named (UI/UX, Backend, Cloud, Testing, or Documentation).
- **Cost aligned:** the labor and tool cost the item implies is covered by the Cost Estimate. Anything new is flagged to the PO before it is accepted.
- **Traceable:** the item links back to a WBS entry, a Gantt row and a backlog entry, so all three documents agree on the item's name, owner and dependencies.
- **Reviewed:** the PO and Scrum Master have reviewed the item, and the whole team has had a chance to ask questions in grooming.

### Planning DoR quick checklist
- [ ] ID, module and platform (Web / Android) stated
- [ ] Business need and in/out of scope written
- [ ] User story is complete: role, goal, benefit
- [ ] Story fits in one sprint or has been split
- [ ] 2–3 or more testable acceptance criteria, including an error case
- [ ] Priority set by the PO and backlog order clear
- [ ] Predecessors, successors and critical-path status recorded
- [ ] External dependencies, constraints and risks listed
- [ ] Information sources and open questions assigned
- [ ] Rough size proposed and role assigned
- [ ] Cost covered by the estimate
- [ ] WBS, Gantt and backlog entries agree

---

## B. DEVELOPMENT DoR
*Question answered: Can a developer start this item now and finish it in the sprint without being blocked? An item must already satisfy the Planning DoR before these criteria are checked.*

### B1. Approved and clearly defined requirements
- The Product Owner has approved the final wording of the story, and the version is recorded so that the requirement does not silently change mid-sprint.
- Business rules are final and unambiguous. Examples: the minimum stock threshold is set per ingredient; automatic deduction uses a fixed recipe per beverage; the daily report covers a defined period.
- Scope is final. Anything out of scope has been moved to a separate backlog item.
- Both the developer and the tester have read the story and confirmed they understand it. Questions raised have answers on record.

### B2. Complete acceptance criteria
- Acceptance criteria are final, approved by the PO and agreed by the Testing & Security Lead.
- Criteria cover the happy path, validation rules, error messages and edge cases, for Web and Android where both apply.
- Test cases or test scenarios are drafted from the criteria, so the Test task (for example `1.1.5 Test Login Function`) is ready to run as soon as the code is done.
- Security-related criteria are present where relevant: password handling, encryption, input validation, and role-based access.

### B3. UI/UX designs or references, when applicable
- For any screen-facing item, the Design task (for example `1.1.1 Design Login Interface`) is finished and approved before the Implement task starts, as the Gantt Chart sequences them. The Web design is done before the Android design.
- The design covers all states: default, empty, loading, error and success. It includes field labels, button actions, navigation and messages.
- The design file or link is attached to the item (for example the Figma frame), and design components follow the shared style so screens stay consistent.
- Items with no UI (for example `Configure User Authentication` or `Implement Transaction Logging Function`) are marked "UI: not applicable" so that no one waits on a design that does not exist.

### B4. Identified technical requirements
- The technical approach is agreed by the responsible developers: how the function is built, which APIs are used, and how Web and Android share the same backend.
- API contracts are written down: endpoint, request, response, and error codes. Frontend and backend agree on them before work starts, so Web and Android can be built against the same contract.
- Database changes are identified: tables or collections, fields, types, relationships and validation rules (for example ingredient, beverage, cup stock, transaction and user records).
- Security and data requirements are stated: authentication method, encryption of sensitive data, input validation, and access rules.
- Required tools, libraries and services are chosen, and their cost is covered in the Cost Estimate.

### B5. Dependencies and resources
- Predecessor tasks are done. Every predecessor in the Gantt Chart is complete and accepted, or a stub or mock has been agreed so work is not blocked. For example, `2.1.3 Stock Quantity Update` is not started until `2.1.2 Add and Edit Ingredient` is done.
- External dependencies are available: cloud project and hosting set up, authentication service configured, database provisioned, API keys obtained.
- The development, test and staging environments work, and each developer has access to the repository, design files and test data.
- Test devices (Android phones) and sample data are available for testing.
- The people needed are available for the sprint. Planned leave or conflicting tasks have been checked against the Gantt Chart assignments.
- Cross-role hand-offs are identified: UI/UX to Backend, Backend to Cloud, and any item that goes to the Testing & Security Lead.

### B6. Task estimation and development readiness
- The item is estimated by the team (story points and man-hours) in a grooming or sprint planning session, not by one person.
- The estimate follows one agreed scale. A story point value always maps to the same range of hours.
- The item is small enough to be finished in the sprint. A rule of thumb is that items above 8 story points, or above about one developer-week, are split into subtasks (for example Web and Android subtasks) before they are accepted.
- Work is broken into tasks that each have one owner and a clear end: design, implement, test, and where needed documentation.
- The item fits the sprint capacity once the estimate is compared with the available hours of the assignee, with a buffer for bug fixes.
- The item is placed in the correct sprint (Sprint 1 to Sprint 7), and its dates in the Gantt Chart match the sprint plan.
- The Sprint Goal is clear, and the item supports it.

### B7. Other development requirements
- **Definition of Done is known:** the developer knows the Definition of Done the item must meet (code reviewed, unit tested, acceptance criteria passed, merged, documented).
- **Risks:** risks specific to the item are known and have a mitigation, especially for critical-path items.
- **Version control:** a branch naming and merge rule exists, and code review is assigned.
- **Documentation:** it is clear whether the item needs user manual or training content that the Documentation & User Training Lead will write.
- **Demo:** the item is described well enough to be shown in the sprint review.
- **Commitment:** the assigned developer has said "yes, I can start this now" during sprint planning.

### Development DoR quick checklist
- [ ] Planning DoR already passed
- [ ] Requirements approved by the PO and version recorded
- [ ] Acceptance criteria final, with test scenarios drafted
- [ ] UI design approved and linked, or marked "UI: not applicable"
- [ ] Technical approach, API contract and data changes agreed
- [ ] Security and encryption needs stated
- [ ] Predecessor tasks complete (or mocked by agreement)
- [ ] Environments, accounts, tools, devices and test data available
- [ ] Team-estimated in story points and hours using the agreed scale
- [ ] Split into Web and Android tasks and sized within the sprint limit
- [ ] Fits sprint capacity and the Sprint Goal
- [ ] Definition of Done understood and developer committed

---

## How the team uses the DoR
- **Backlog grooming:** the Scrum Master and Product Owner check each item against the Planning DoR. Items that pass are marked Planning Ready.
- **Before sprint planning:** Planning Ready items are finished against the Development DoR. Items that pass are marked Development Ready and can be pulled into the sprint.
- **During the sprint:** if an item is found to be not ready after it was pulled in, the developer raises it right away. The Scrum Master helps resolve it, or the item goes back to the backlog.
- **Review:** the DoR is checked at each sprint retrospective and the team improves it if items keep arriving unready.

The DoR is a team agreement and can be updated by the team whenever it stops working.

## Gaps in the current plan that the DoR would catch
While reading the project files, a few things were noticed that this DoR is designed to prevent. They are worth fixing before development starts.
1. **Story point and hour values do not follow one scale.** In the Backlog Grooming sheet, 2 points equals 8 hours, 1 point equals 4 hours, 5 points equals 40 hours and 8 points equals 80 hours, so the ratio keeps changing. This breaks the "agreed scale" rule in B6.
2. **Some items are too large for one sprint.** Test Login Function and the Web Implement Login Function are 8 points (80 and 40–80 hours). This matches the B6 rule to split large items.
3. **Dates in the Gantt Chart mix formats.** Some cells are real dates and some are plain numbers or text, and a few end dates fall before their start dates (for example task `1.1.3.2`). This breaks the "WBS, Gantt and backlog agree" rule in A7 and the dates rule in B6.
4. **Backlog item names differ from WBS names.** For example, the backlog has "Integrate Login API" and "Implement Login UI", which are not in the WBS or Gantt Chart. This breaks the traceability rule in A7.
5. **Budget headroom is only ₱1,992.** Any new tool or extra effort accepted into a sprint must pass the cost check in A7.
