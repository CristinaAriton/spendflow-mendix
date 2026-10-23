# SpendFlow — Enterprise Expense Management Application

An enterprise-grade, role-based Expense Management application built with **Mendix Studio Pro 10.24.0 (LTS)**. This project transforms a standard training skeleton into a production-ready, modular Mendix solution featuring decoupled REST email integration, client-side nanoflow optimizations, accumulative validation patterns, and master data governance.

---

## 🛠️ Tech Stack & Platform Details

* **Platform Version:** Mendix Studio Pro **10.24.0 (LTS)** *(Selected over 10.3.0 for production stability and long-term support)*
* **UI Architecture:** Atlas UI 3 / React-based Pluggable Widgets (Combo Box, Data Grid 2)
* **Architecture Style:** Decoupled Domain Modules (`Expenses`, `MailIntegration`, `Notifications`)
* **Database Target:** PostgreSQL / Built-in HSQLDB (Local Development)

---

## 📐 Application Architecture & User Stories

### 1. Core Domain & Team Member Management (US1 — Complete)
* **Specialized Entity Model:** Extends `Administration.Account` with `Expenses.TeamMember` and `System.Image` with `Expenses.ProfilePicture`.
* **Event Handlers:** Before Commit event (`BCO_TeamMember_CheckUserRoleSelection`) enforcing strict single-role selection per user account.
* **Resilient Storage:** Custom save microflow handling profile picture assignment without triggering `HasContents` runtime errors.

### 2. Self-Registration & Transactional Email Subsystem (US2 — Complete)
* **Anonymous User Flow:** Non-Persistable Entity (`Registration`) capturing user input prior to account instantiation.
* **Input Normalization & Validation:** Sub-microflow (`SUB_Registration_Validate`) executing string normalization (`trim`, `toLowerCase`), username uniqueness checks, and company domain Regex checks (`@cristina-ariton.com`).
* **Decoupled `MailIntegration` Module:** Isolated module built without marketplace dependencies. Mapped JSON payload (`Export_MailtrapRequest` / `JSON_MailtrapRequest`) via Non-Persistable entities (`Root`, `From`, `To`, `ToItem`).
* **REST API Dispatch:** `SUB_SendEmail` microflow making an authenticated REST POST request to the Mailtrap sandbox API, driven by encrypted constants (`MailtrapToken`, `MailtrapInboxId`, `MailtrapFromEmail`).

### 3. Expense Request Wizard (US3 — In Progress)
* **Domain Model:** `Request` (`RequestID` AutoNumber, `Title`, `Status`, `Location`, `TotalAmount`), `RequestLine` (`Description`, `Price`), and `Project` (`Number` AutoNumber, `Name`).
* **Client-Side Optimization:** Client-side **Nanoflows** (`ShowPage_2`, `ShowPage_3`) enabling zero-latency step transitions across the 3-step wizard (`Request_Wizard_Step1`, `Step2`, `Step3`).
* **Validation Architecture:** `Val_Request_Wizard_Step_1` sub-nanoflow returning an accumulative `$Validator` boolean to enforce field completeness before page navigation.
* **Database Initialization (`ASU_InitializeProjects`):
- **What it does:** Checks if any projects exist when the app starts. If the database is empty, it creates 3 default projects.
- **Why:** Ensures developers always have test data ready when launching the app locally (`F5`), without letting regular users create project names on the fly.

### 4. Approver Review & Dashboard (US4 — Planned)
* **Dashboard Control:** Data Grid 2 overview with tabbed filtering by request status (`New`, `Approved`, `Rejected`).
* **Modal Review:** Sticky-footer popup window (`Request_Details_Approver`) displaying request summary and itemized expenses in read-only mode.
* **Approval Logic:** Status mutation microflows (`ACT_Request_StatusApproved`, `ACT_Request_StatusRejected`) updating records and recording audit metadata.

### 5. In-App Notifications Subsystem (US5 — Planned)
* **Isolated `Notifications` Module:** Decoupled `Notification` entity linked to `Administration.Account`.
* **XPath Security Constraints:** Strict role-based entity access (`[Notifications.Notification_Account='[%CurrentUser%]']`) ensuring users view only their own notifications.
* **State Management:** Action microflows for marking messages as read (`ACT_Notification_SetToRead`) and opening associated request details (`ACT_Notification_OpenAssociatedRequest`).

### 6. Multi-Language Support (US6 — Planned)
* **Translatable Language Libraries:** English (US) primary development language with Dutch (NL) translation layer.
* **Batch Translation:** Managed translation dictionaries for static labels, buttons, and system messages.

---

## 🏛️ Key Engineering Decisions

1. **Master Data Governance:** Restricts `Project` entity creation to `Administrator` roles while pre-populating baseline projects via `ASU_InitializeProjects` at startup. Prevents transactional users from corrupting project master data.
2. **Decoupled Module Design:** The `MailIntegration` module handles email dispatch independently from business logic via REST payloads, making it reusable across other Mendix modules.
3. **Accumulative Validation Pattern:** Validations aggregate errors into a single `$Validator` boolean or validation message list before returning to UI controls, preventing partial validations and redundant server roundtrips.

---

## 📜 Git Commit Conventions

This project follows a strict feature/user-story commit syntax:
`US<Number> - <type>: <short_description>`

### Types
* `feat`: New feature or user story implementation
* `refactor`: Structural or logic improvements without changing behavior
* `fix`: Bug resolution
* `docs`: Documentation (README.md, setup guides, inline docs)

### Examples
* `US3 - feat: implement after-startup project initialization and finalize wizard step 1`
* `US2 - feat: add MailIntegration module for email sending via Mailtrap REST API`

---

## 🚀 Getting Started

1. Open **SpendFlow.mpr** in **Mendix Studio Pro 10.24.0**.
2. Run the application locally (`F5`).
3. The `ASU_InitializeProjects` microflow will automatically populate initial `Project` records upon database startup.
4. Log in using built-in demo accounts (`demo_administrator`, `demo_requestor`, `demo_approver`).
