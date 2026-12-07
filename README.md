# BrewSync (`IT317-BrewSync`)

**Coffee Shop Inventory & Consumption Management System** · **Web & Android** · **Scrum (7 Sprints / 3.5 Months)** · **Budget Cap: ₱1,000,000**

BrewSync helps coffee shop baristas and shop managers track ingredient inventory, log served beverages with automatic ingredient deduction, monitor cup usage, receive low-stock alerts, review read-only transaction history, and generate daily consumption reports & analytics across **Web** and **Android**.

---

## Project Modules & Features

| Epic ID | Epic / Module | Feature ID | Feature | User Stories |
| --- | --- | --- | --- | --- |
| `B1` | User Account Management | `F1.1` | Login | `S1.1.1`, `S1.1.2` |
| `B1` | User Account Management | `F1.2` | Registration | `S1.2.1`, `S1.2.2` |
| `B1` | User Account Management | `F1.3` | Dashboard | `S1.3.1`, `S1.3.2` |
| `B1` | User Account Management | `F1.4` | Profile and Logout | `S1.4.1`, `S1.4.2` |
| `B2` | Inventory Management | `F2.1` | Ingredient Inventory Management | `S2.1.1`, `S2.1.2`, `S2.1.3` |
| `B2` | Inventory Management | `F2.2` | Low-Stock Alerts | `S2.2.1`, `S2.2.2` |
| `B3` | Beverage Management | `F3.1` | Beverage Recording | `S3.1.1`, `S3.1.2` |
| `B3` | Beverage Management | `F3.2` | Cup Usage Tracker | `S3.2.1`, `S3.2.2` |
| `B4` | Reports & Analytics | `F4.1` | Daily Consumption Reports | `S4.1.1`, `S4.1.2` |
| `B4` | Reports & Analytics | `F4.2` | Analytics Dashboard | `S4.2.1`, `S4.2.2` |
| `B5` | Search & Transactions | `F5.1` | Search Function | `S5.1.1`, `S5.1.2` |
| `B5` | Search & Transactions | `F5.2` | Transaction History | `S5.2.1`, `S5.2.2` |

---

## Scrum Governance & Quality Gates

- **[Definition of Ready (DoR)](docs/DoR.md)** — Planning DoR & Development DoR checklists
- **[Definition of Done (DoD)](docs/DoD.md)** — Planning DoD & Development DoD checklists

### Kanban Workflow (`BrewSync – Scrum & Kanban Board`)
1. **Product Backlog** — Captured stories & tasks tagged by Epic, Feature, and Platform
2. **Planning Ready** — Passed Planning DoR (PO reviewed, prioritized, INVEST checked)
3. **Sprint Backlog (Dev Ready)** — Passed Development DoR and committed to the active Sprint
4. **In Progress** — Active development on feature branch (`feat/<story-id>-<short-desc>`)
5. **In Review / QA** — Pull Request peer review + Testing & Security Lead verifying `AC1`–`AC10`
6. **Done** — Passed Development DoD, merged cleanly, deployed to staging, and accepted by PO

---

## Team Roles
- **Project Manager / Product Owner (PO)** — Scope control, backlog prioritization, story acceptance
- **Scrum Master (SM)** — Scrum facilitation, DoR/DoD governance, Kanban flow, blocker removal
- **UI/UX & Mobile Application Developer** — Web & Android UI/UX design and client screens
- **Backend & Database Developer** — Shared APIs, business logic, database schema & auto-deduction
- **Cloud & Infrastructure / Deployment Lead** — Cloud hosting, authentication, alerts, exports, logging & deployment
- **Testing & Security Lead** — QA test execution, encryption, input validation & security checks
- **Marketing, Documentation & User Training Lead** — User manuals, training handouts, demo materials & Sprint 7 coffee shop staff training
