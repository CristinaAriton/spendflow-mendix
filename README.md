# SpendFlow — Expense Request Management

A role-based expense request application built with **Mendix Studio Pro 10.24 (LTS)** as a portfolio project.

It started from the Mendix Academy learning path *Create an App with Advanced Page Building* (use case: the finance team of a shipbuilding company). I rebuilt it on Studio Pro 10.24 and made my own design decisions where the tutorial and a realistic corporate setting differ. These are documented below under [Key engineering decisions](#key-engineering-decisions).

**Live demo:** [SpendFlow on Mendix](https://spendflowportfolio-sandbox.mxapps.io/) (hosted on a Mendix Free App; see [Hosted demo](#hosted-demo)).

## Status

| User story | Scope | Status |
|---|---|---|
| US1 | Team member management (administrator) | Complete |
| US2 | Self-registration with transactional email | Complete |
| US3 | Expense request wizard and request overview (Requestor) | Complete |
| US4 | Approver review and dashboard | Planned |
| US5 | In-app notifications | Planned |
| US6 | Multi-language support (EN / NL) | Planned |

## Tech stack

- **Platform:** Mendix Studio Pro 10.24 (LTS), Atlas UI
- **Widgets:** Data Grid 2 (Data Widgets module), Combo Box
- **Modules:** `Expenses` (core), `MailIntegration` (Mailtrap REST client); `Notifications` is planned for US5
- **Database:** built-in HSQLDB for local development
- **Email:** Mailtrap email API (REST)
- **Hosting:** Mendix Free App (demo)

## Roles and security

| Role | Purpose |
|---|---|
| Administrator | Manages team members, their roles and the project master data |
| Requestor | Creates expense requests through the wizard and follows their own requests in an overview |
| Approver | Reviews submitted requests (US4); has read access only until then |
| Anonymous | Can only reach the login and registration pages |

**Security configuration**

- Application security level is **Production**, with security checks and strict page URL checking switched on.
- Access is granted per module role on pages, microflows, nanoflows and entities. Each role only gets the flows it uses. Flows that are only called from other flows get no direct access.
- Anonymous users work with a **non-persistable** `Registration` entity, so they never get access to persistent data.
- `TeamMember` has a before-commit event that rejects any user that does not have exactly one role.
- Status changes go through microflows. Neither the Requestor nor the Approver can write `Status` directly, so a request cannot be approved from the client.
- Hiding a page or menu item is not security. Access is enforced by the entity access rules and the allowed roles on flows, so a client API call cannot bypass a missing page.
- The Mailtrap token is not stored in the model. Its default value is empty, the constant is not exposed to the client, and the real value is a private value in the local run configuration.
- `MailIntegration` has its own module role (`MailIntegration.User`) with minimal access to its non-persistable entities, mapped to Anonymous and Administrator. The app security status is **Complete**.

**Entity access**

| Entity | Administrator | Requestor | Approver |
|---|---|---|---|
| `Request` | read | create; read and write own requests (no delete); `Status` read-only | read |
| `RequestLine` | none | create, read, write and delete own lines | read |
| `Project` | create, edit, delete | read | read |
| `TeamMember` | create, delete, full read and write | none | none |
| `ProfilePicture` | create, delete, limited write | none | none |

"Own" means `[System.owner = '[%CurrentUser%]']`.

## Domain model

```mermaid
erDiagram
    Project ||--o{ Request : "has"
    Request ||--o{ RequestLine : "contains"
    TeamMember ||--o| ProfilePicture : "has"
```

| Entity | Key attributes | Notes |
|---|---|---|
| `Request` | `RequestID` (AutoNumber), `Title`, `Status`, `Location`, `TotalAmount` | Owner, created and changed system members are stored |
| `RequestLine` | `Description`, `Quantity`, `UnitPrice`, `Amount` | `Amount` = `Quantity` x `UnitPrice` |
| `Project` | `Number` (AutoNumber), `Name` | Master data, seeded at startup |
| `TeamMember` | inherits `Administration.Account` | Application users |
| `ProfilePicture` | inherits `System.Image` | One per team member |
| `Registration` | `FullName`, `UserName`, `EmailAddress`, `Password`, `ConfirmPassword` | Non-persistable |

**Enumerations**

- `ENUM_Status`: `Draft`, `Submitted`, `Approved`, `Rejected`
- `ENUM_Location`: `Limassol`, `Larnaca`, `Rotterdam`

```mermaid
stateDiagram-v2
    [*] --> Draft : wizard started
    Draft --> Submitted : Finalize request
    Submitted --> Approved : Approver (US4)
    Submitted --> Rejected : Approver (US4)
```

## Features

### US1 — Team member management
- Administrator overview, create and edit pages for team members, with profile picture and role assignment.
- Single-role rule enforced in the domain model (`BCO_TeamMember_CheckUserRoleSelection`).

### US2 — Self-registration and welcome email
- Anonymous registration page backed by the non-persistable `Registration` entity.
- `VAL_Registration` normalizes input (trim, lower case), checks that the username is unique and validates the email against a company-domain regular expression.
- `ACT_Registration_CreateTeamMember` creates the account.
- `MailIntegration` module: a JSON structure and export mapping built on non-persistable entities, and `SUB_SendEmail`, which sends an authenticated POST to the Mailtrap email API. Credentials are constants (`MailtrapToken`, `MailtrapFromEmail`); the token is not exposed to the client.
- Sending the email is not allowed to block registration: if the REST call fails (for example `401 Unauthorized`), the error is logged at error level and the account is still created.

### US3 — Expense request wizard

| Step | Page | What happens | Runs on |
|---|---|---|---|
| 1 | `Request_Wizard_Step_1` | Title, location and project (Combo Box). `Val_Request_Wizard_Step_1` validates before moving on | Client (nanoflow) |
| 2 | `Request_Wizard_Step_2` | Data Grid 2 over the `RequestLine_Request` association, with New, Edit and Delete per line in the `RequestLine_NewEdit` popup. `OVC_RequestLine_CalculateAmount` updates `Amount` on change | Client (nanoflow) |
| 3 | `Request_Wizard_Step_3` | Read-only review. `ACT_Request_Wizard_ShowPage_3` requires at least one line and calculates the total | Client (nanoflow) |
| Finalize | `ACT_Request_Save` | Checks, server-side recalculation, status change, explicit commit | Server (microflow) |

`ACT_Request_Save` in order:

1. Check: the request must still be a `Draft` (otherwise log a warning, inform the user and close the page).
2. Validations: title, location and project are present.
3. Validation: at least one request line exists.
4. Loop over the lines and recalculate each `Amount` and the total, without committing inside the loop.
5. Set `TotalAmount` and `Status = Submitted` on the request, then commit the request and its lines explicitly.
6. Confirm to the user and close the page.

**Request overview (Requestor)**
- Data Grid 2 (`requestGrid`) on the Requestor home page `Request_Overview_Requestor`, constrained with XPath to the requests the current user owns.
- A **Show Request Details** link in each row opens the `Request_Details_Requestor` popup with the request and its lines in read-only mode.

### Layout, navigation and current user
- Own layout `Atlas_Custom` in the `Expenses` module. The Marketplace module `Atlas_Core` is not edited, so it can be updated safely.
- The `CurrentUser_Info` snippet in that layout shows the signed-in user and role on every page. It is fed by the data source microflow `DS_Account_GetCurrent`.
- The menu and the home page depend on the user role through the app navigation.

### US4–US6 (planned)
- **US4:** Data Grid 2 dashboard with tabs per status, a read-only review popup and approve/reject microflows that record audit data.
- **US5:** `Notifications` module with entity access limited to the current user.
- **US6:** English with a Dutch translation layer using batch translation.

## Key engineering decisions

1. **The server is the source of truth.** The client calculates amounts and the total for display only. `ACT_Request_Save` recalculates both and sets the status, so tampered client data cannot change what is stored.
2. **Nanoflow or microflow.** Nanoflows handle navigation and field-level checks that only need client state. Microflows handle everything that must be authoritative and transactional: status changes, commits and, later, notifications and email.
3. **Pass the root object, follow associations.** Wizard pages receive only the `Request`. Request lines are reached through the `RequestLine_Request` association instead of being passed as extra parameters.
4. **Master data governance.** `Project` is seeded by the after-startup microflow `ASU_InitializeProjects`, which creates default projects only if none exist. Requestors have read-only access to projects, enforced in the entity access rules.
5. **Validation in layers.** Field rules live in the domain model (`Quantity` ≥ 1, `UnitPrice` ≥ 0.01, `Description` required), so they apply on every write path. Wizard-step rules (such as "at least one line") live in flows. Widget-level validation is not used for rules the domain model already covers.
6. **Early validation checks.** Each check in `ACT_Request_Save` tells the user why the flow stopped. Unexpected cases (a second submit) are also logged.
7. **Status names.** `New` is a reserved word in Mendix enumeration names, and the values should describe business states. The lifecycle is therefore `Draft` → `Submitted` → `Approved` / `Rejected`.
8. **Combo Box for the project.** `Request` → `Project` is many-to-one, so a single-selection Combo Box is the right widget.
9. **Decoupled and resilient email module.** `MailIntegration` has no dependency on business logic or Marketplace connectors and can be reused. A failed email never blocks the business transaction.
10. **Least privilege.** Access is granted per role on pages, flows and entities, and state changes go through microflows instead of direct attribute writes.
11. **Secrets stay out of the model.** The Mailtrap token has an empty default value, so it is not stored in the app model or in version control.
12. **Own layout instead of editing the Marketplace module.** The user bar lives in `Atlas_Custom` in `Expenses`, so `Atlas_Core` stays untouched and can be upgraded.
13. **One role per user.** Menu visibility is the union of a user's roles, so a user with several roles would see every menu item. `TeamMember` enforces exactly one role, and each demo user has a single role.
14. **Read-only `Status` for every client role.** Even a role with read access to `Request` (Approver) cannot write `Status`. The future approve and reject actions will be microflows.

## Naming conventions

| Prefix | Meaning |
|---|---|
| `ACT_` | Action triggered from a page |
| `SUB_` | Sub-microflow |
| `VAL_` / `Val_` | Validation |
| `DS_` | Data source |
| `BCO_` / `ACO_` | Before / after commit event |
| `OVC_` | On value change |
| `ASU_` | After startup |

Pages follow `Entity_PageType` or `Entity_PageType_UserRole`.

Folder structure in the `Expenses` module: one folder per entity (for example `Request`, `TeamMember`), each with its pages and a `Microflow` subfolder for the flows of that entity.

## Tested scenarios (manual)

| Scenario | Expected result |
|---|---|
| Finalize with an empty title, location or project | Error message, request stays a draft |
| Finalize with no request lines | "Add at least one request line." |
| Finalize a request that was already submitted | Warning in the log, information message, page closes |
| Quantity 0 or unit price 0 on a line | Domain validation message under the field |
| Finalize, sign out, sign in | The submitted request is still in the database |
| Register while Mailtrap rejects the token (401) | Account is created, the error is logged, no email is sent |
| Sign in as one Requestor, then as another | Each sees only their own requests, in both directions |
| Sign in as `demo_approver` | Only the home page, sign out and the user bar are available |
| Sign in as `demo_administrator`, open Team Members | Cards show name, username and role; the user bar shows on all Team Member pages |

There are no automated tests yet. Adding the Unit Testing module is on the roadmap.

## Known limitations

- **Abandoned drafts.** Saving the first request line commits the unsaved `Request` implicitly (Mendix autocommit), so it exists as a `Draft` while the wizard is open. Mendix removes autocommitted objects when the session ends unless they were committed explicitly, which `ACT_Request_Save` does. In local development, drafts from interrupted sessions can remain. A scheduled cleanup is planned.
- Single currency; amounts are not tied to the location.
- The Approver has no review page until US4. The Administrator and Approver home pages still use the template `Home_Web`.
- No rate limiting on registration.
- The hosted demo does not send emails (see below).
- No automated tests yet.

## Hosted demo

The demo runs on a Mendix Free App.

- Free Apps cannot set environment constants, so the Mailtrap token is not available there and **the demo does not send emails**. Registration still works. The welcome email is shown in a [screenshot of the received message](docs/screenshots/mailtrap-welcome-email.png) instead.
- On a Free App the user selector (demo users) is available on the right side of the page. Use `demo_requestor` to create requests. Each demo user has a single role (`demo_administrator`, `demo_requestor`, `demo_approver`).
- The first request after a period of inactivity can be slow.

## Getting started

1. Open the `.mpr` file in **Mendix Studio Pro 10.24**.
2. In *App → Settings → Configurations → Constants*, set `MailIntegration.MailtrapToken` as a **private** value. Set `MailtrapFromEmail` to a sender address that is verified in your Mailtrap account. Do not commit real values.
3. Run the app locally (`F5`). On the first start `ASU_InitializeProjects` creates the default projects.
4. Sign in with a demo account: `demo_administrator`, `demo_requestor` or `demo_approver`.

## Git commit conventions

Format: `US<number> - <type>: <short description>`

Work that is not tied to a user story: `<type>: <short description>` (for example `docs: update live demo URL in README`).

| Type | Use |
|---|---|
| `feat` | New feature or user story work |
| `fix` | Bug fix |
| `refactor` | Structure or logic improvement without behavior change |
| `docs` | Documentation |

Examples:
- `US3 - feat: finalize request with server-side validation and total`
- `US3 - fix: install Data Widgets module to restore Data Grid 2 styling`
- `US2 - fix: remove Mailtrap token default value from the model`

## Roadmap

- [x] Request overview for Requestors, with owner-based access verified for two Requestors
- [ ] Request overview for Approvers (with US4)
- [ ] Replace the template `Home_Web` for Administrator and Approver
- [ ] US4: approver dashboard and approve/reject flow
- [ ] US5: in-app notifications
- [ ] US6: Dutch translation
- [ ] Scheduled cleanup of abandoned drafts
- [ ] Unit tests for the request microflows
- [ ] Admin page for project master data

<!--
Screenshots (store in docs/screenshots/):
![Request overview](docs/screenshots/request-overview.png)
![Request details](docs/screenshots/request-details.png)
![Team members](docs/screenshots/team-members.png)
![Wizard step 2](docs/screenshots/wizard-step-2.png)
![Wizard step 3](docs/screenshots/wizard-step-3.png)
![Welcome email](docs/screenshots/mailtrap-welcome-email.png)
-->
