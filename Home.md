![alt](url)# Team Information

## Team Name

**JU\_FIX**

## Team Members

|Name|Student ID|
|-|:-:|
|Mir Mohaiminul Islam|350|
|Amlan Dutta Rahul|360|
|Sher Ali|364|
|Oywon Islam|370|
|Ziad Muhammad Tahzeeb Rahman|375|
|Shadman Rahman|376|

## Overview

The JU Medical Centre Automation System is a comprehensive digital healthcare management platform designed to modernize and automate the daily operations of the Jahangirnagar University Medical Centre. The project aims to replace the existing manual processes with an efficient, secure, and user-friendly system that improves healthcare service delivery for students, faculty members, doctors, pharmacists, and administrative staff.

The system focuses on streamlining patient management, appointment scheduling, doctor availability, digital prescriptions, electronic health records, pharmacy inventory management, emergency ambulance coordination, and notification services within a single integrated platform.

By digitizing medical centre operations, the platform reduces paperwork, minimizes waiting time, enhances communication among stakeholders, and provides quick access to critical medical information while maintaining data security and privacy.

# Project Flow / Screens

The following flow diagram represents the workflow of the **Admin Dashboard & Reporting** module in the JU_FIX Medical Center Automation System. It illustrates how an administrator securely accesses the dashboard, manages user accounts, monitors system activities, generates reports, and reviews audit logs. Validation and authorization checks are included to ensure secure system operation.

```mermaid
flowchart TD
    A([Start]) --> B[Admin Login]
    B --> C{Authenticated?}
    C -- No --> D[Show Login Error] --> B
    C -- Yes --> E[Admin Dashboard]

    E --> F[User Management]
    E --> G[System Dashboard]
    E --> H[Reports]
    E --> I[Audit Logs]
    E --> J([Logout])

    F -->|Create / Update / Deactivate / Delete User| F1[Perform Action] --> E

    G -->|View Students / Doctors / Appointments / Pending / Activities| G1[Display Data] --> E

    H --> H1[Select Report Type & Date Range]
    H1 --> H2{Valid Input?}
    H2 -- No --> H3[Show Validation Error] --> H1
    H2 -- Yes --> H4[Generate Report]
    H4 -->|View / Export PDF / Export Excel| H5[Deliver Report] --> E

    I -->|View / Filter / Search / Download| I1[Show Logs] --> E

    J --> K([End])
```


## 3. Data Flow Diagram

The following Data Flow Diagram provides a system-level view of how information moves between the main users, core processes, and data stores of the **JU_FIX Medical Centre Automation System**. It complements the Admin Dashboard workflow shown above and does not replace any existing project flow.

![JU_FIX Medical Centre Automation System Data Flow Diagram](images/ju-fix-data-flow-diagram.png)

*Figure 1: Data Flow Diagram of the JU_FIX Medical Centre Automation System.*

The diagram includes the following major elements:

### External Entities

* Student / Patient
* Doctor
* Pharmacist
* Administrator
* Ambulance / Emergency Staff

### Core Processes

1. User Registration and Authentication
2. Appointment Scheduling
3. Doctor Availability Management
4. Digital Prescription Management
5. Electronic Health Record Management
6. Pharmacy and Inventory Management
7. Emergency Ambulance Coordination
8. Notification Service

### Data Stores

* D1 — User Database
* D2 — Appointment Records
* D3 — Doctor Schedule and Availability
* D4 — Prescription Records
* D5 — Electronic Health Records
* D6 — Pharmacy Inventory Database
* D7 — Emergency Request Records
* D8 — Notification Log

> **Diagram maintenance:** The editable Draw.io source should be stored as `diagrams/ju-fix-data-flow-diagram.drawio`, while the screenshot used in this page should remain at `images/ju-fix-data-flow-diagram.png`. Whenever the system flow changes, both files must be updated together.


## 4. User Interface

This section describes the visual details, states, and feedback (visual + sound) for each core screen.

**Initial mockup — Patient Dashboard**

![Patient Dashboard initial mockup](images/patient-dashboard-mockup.png)

*Low-fidelity wireframe: top nav (logo, notifications, avatar), quick-action cards (Book Appointment, My Token, Prescriptions, Certificate), always-visible Emergency banner, and a Recent Activity feed. Colour and spacing shown here are placeholders for the final visual pass.*

### 4.1 Login / Register Screen
- **Visual:** Centered card on a soft-teal gradient background, JU crest at top, tabs for "Student/Staff Login" vs "Doctor/Admin Login". Input fields have inline validation (red outline + helper text on error).
- **Sound:** None on load; a short "error tick" (150 ms) on failed login.

### 4.2 Patient Dashboard
- **Visual:** Top nav bar (logo, notification bell, profile avatar). Below it, quick-action cards: "Book Appointment", "My Token", "Prescriptions", "Request Certificate", "Emergency" (red-accented card, always visible). A vertical activity feed shows recent visits.
- **Visual change:** Emergency card pulses subtly (slow opacity animation) to stay noticeable without being distracting.

### 4.3 Doctor Duty Roster Screen
- **Visual:** Weekly calendar grid; each doctor's shift is a colored block (color = department). Currently "on duty now" doctors are marked with a green dot + "Available" badge; off-duty greyed out.
- **Interaction:** Hovering/tapping a block shows a popover with doctor name, chamber/room number, and remaining slot count.

### 4.4 Appointment Booking Screen
- **Visual:** Step form — (1) choose department → (2) choose doctor/slot from live roster → (3) confirm. Selected slot highlighted in the same green used on the roster screen for visual consistency.
- **Sound:** Soft confirmation chime (single rising tone) on successful booking; a toast "Appointment Confirmed" slides in from the top-right.

### 4.5 Token / Queue Screen
- **Visual:** Large token number display (e.g. "Now Serving: B-014", "Your Token: B-021"), progress bar showing estimated wait, auto-refreshing every 15s (spinner icon during refresh).
- **Sound:** Distinct two-tone "ding-dong" chime plays when the patient's own token is called, alongside a colour flash (card border flashes green) — this is the most important feedback moment in the whole flow.

### 4.6 Digital Prescription View
- **Visual:** Document-style card mimicking a real prescription pad (doctor's letterhead, patient info block, medicine table with dosage/frequency/duration columns, doctor's digital signature image). "Download PDF" and "Share" buttons pinned to the bottom.
- **Sound:** None (silent, read-focused screen).

### 4.7 Pharmacy / Medicine Inventory Screen (Pharmacist role)
- **Visual:** Searchable/sortable stock table; rows below reorder threshold are highlighted amber, out-of-stock rows highlighted red with a "Reorder" button.
- **Sound:** Short alert tone when a scanned/dispensed item drops below the reorder threshold.

### 4.8 EHR (Electronic Health Record) Viewer
- **Visual:** Timeline layout — each past visit is a collapsible entry (date, doctor, diagnosis, prescription link). Doctor-only edit mode shows an "Add Note" pencil icon.
- **Sound:** None.

### 4.9 Medical Certificate & Sick Leave Request
- **Visual:** Simple form (reason, date range, supporting note) → status badge afterward: *Pending* (grey), *Approved* (green), *Rejected* (red).
- **Sound:** Notification chime when status changes (delivered via the Notification Panel, 4.11).

### 4.10 Emergency Request & Ambulance Coordination
- **Visual:** Full-screen red-accented takeover (deliberately different from the rest of the calm UI, to signal urgency) with one large "Request Ambulance Now" button, live status stepper: *Requested → Dispatched → Arriving → Arrived*.
- **Sound:** Urgent repeating alert tone while status = Requested/Dispatched, distinct from all other in-app sounds; stops once status reaches "Arriving".

### 4.11 Notification & Reminder Panel
- **Visual:** Slide-out panel from the bell icon; unread items have a teal dot; grouped by "Today" / "Earlier".
- **Sound:** Single soft "pop" per new notification while the app is open.

### 4.12 Feedback & Complaint Screen
- **Visual:** Star rating + free-text box + optional category tag (Doctor, Pharmacy, Facility, Other). Submission collapses into a thank-you state in place (no page reload).
- **Sound:** Light confirmation tick on submit.

### 4.13 Admin Dashboard & Reporting
- **Visual:** KPI tiles at top (today's appointments, tokens served, low-stock items, open complaints), charts below (weekly patient volume, top complaint categories). Consistent card/tile style shared with the Patient Dashboard for visual continuity across roles.
- **Sound:** None (data-dense, non-transactional screen).

## 5. Usage (System Mechanics and Flow)

This section describes the main user interactions and the sequence of events that occur within the JU Medical Centre Automation System.

### User Login

Users log in using their university credentials. After successful authentication, the system verifies the user's role (Student, Doctor, Pharmacist, or Administrator) and redirects them to the appropriate dashboard. If authentication fails, an error message is displayed.

### Appointment Booking

Students select an available doctor and consultation time. The system checks the doctor's availability before confirming the appointment. After a successful booking, an appointment confirmation is generated and a notification is sent to the student.

### Doctor Consultation and Prescription

During a consultation, the doctor reviews the patient's medical history and creates a digital prescription. The prescription is securely stored in the patient's electronic medical record and becomes available to the pharmacy for medicine dispensing.

### Medical Record Management

Each consultation updates the patient's electronic health record. Authorized users can view previous diagnoses, prescriptions, and uploaded medical reports while maintaining data privacy and security.

### Pharmacy Workflow

Pharmacists receive digital prescriptions, verify medicine availability, and update the medicine inventory. The system displays stock status and generates alerts when medicine quantities become low or unavailable.

### Emergency Ambulance Request

In emergency situations, users can submit an ambulance request through the system. The request is forwarded to the responsible staff, emergency information is displayed, and the ambulance service is notified.

### Notification System

The system automatically sends notifications for appointment reminders, prescription availability, emergency updates, medicine stock alerts, and administrative announcements to keep users informed.

### Error and Success Handling

Successful operations, such as appointment booking or profile updates, generate confirmation messages. Invalid actions or system failures display appropriate error messages to guide the user.


## 6. Assets

This section lists the basic assets needed for the JU Medical Centre Automation System. These assets will support the main screens, user actions, medical workflows, pharmacy services, ambulance requests, and notification features.

### Required Image Assets

* JU Medical Centre logo
* Jahangirnagar University logo
* Homepage or welcome screen banner
* Default user profile image
* Dashboard illustrations for students, doctors, pharmacists, and administrators
* Empty state image for pages with no records
* Success and error message icons

### Required UI Icons

* Dashboard icon
* Patient profile icon
* Appointment icon
* Doctor availability icon
* Prescription icon
* Medical record icon
* Pharmacy icon
* Medicine stock icon
* Ambulance icon
* Emergency alert icon
* Notification icon
* Search, edit, delete, and logout icons

### Required Document Assets

* Digital prescription template
* Appointment confirmation slip template
* Patient medical record template
* Emergency case form template
* Medical report upload placeholder
* Doctor signature placeholder

### Required Pharmacy Assets

* Medicine item icon
* Medicine category icons, such as tablet, syrup, injection, and first aid
* Stock available icon
* Low stock warning icon
* Out of stock icon

### Required Emergency and Notification Assets

* Ambulance request icon
* Emergency contact icon
* Location marker icon
* Appointment reminder icon
* Prescription ready notification icon
* Medicine stock alert icon
* General announcement icon

### Optional Sound Assets

* Notification sound
* Appointment confirmation sound
* Emergency alert sound
* Error sound

### Asset Notes

* Actual image, icon, or sound files are not required at this stage.
* Assets should be simple, professional, and suitable for a university medical centre system.
* Icons should be clear enough for students, doctors, pharmacists, and administrative staff to understand quickly.
* Emergency-related assets should be visually noticeable.


## 7. Coding Standards and Documentation Guidelines

Based on everyone's suggestions, here's the finalized draft. If there are no objections, I'll start transferring this into the Git Wiki.

### General Standards

* Write clean, modular, and reusable code.
* Follow the **DRY** (Don't Repeat Yourself) and **KISS** (Keep It Simple, Stupid) principles.
* Keep each function focused on a single responsibility.
* Avoid hard-coded values; use constants, configuration files, or environment variables.

### Naming Conventions

* Use meaningful and descriptive names.
* **camelCase** → JavaScript/TypeScript variables & functions.
* **PascalCase** → React components, classes, and TypeScript interfaces.
* **snake_case** → Python files, variables, functions, modules, database tables, and columns (PEP 8).
* **UPPER_SNAKE_CASE** → Constants and environment variables.
* Keep file and folder naming consistent throughout the project.

### Code Formatting

* **Python:** Follow PEP 8 with 4-space indentation.
* **JavaScript/TypeScript:** Use **Prettier** (2-space indentation).
* Keep consistent spacing, braces, and blank lines for readability.
* Remove unused imports, variables, and dead code before committing.

### Documentation

* Document all public modules, classes, and functions.
* **Python:** Use **PEP 257 + Google-style docstrings**.
* **JavaScript/TypeScript:** Use **JSDoc/TSDoc** where appropriate.
* Write comments only when the logic is not immediately obvious.
* Project documentation will be maintained using **MkDocs** with Markdown and hosted through the Git Wiki/Pages.

### Error Handling

* Use try/catch (JS/TS) or try/except (Python) where appropriate.
* Validate all user input.
* Return consistent API responses:

  ```json
  {
    "success": true,
    "data": {},
    "error": null
  }
  ```
* Use standard HTTP status codes (400, 401, 403, 404, 409, 500).
* Log unexpected errors without exposing sensitive information.

### Security Practices

* Never log passwords, authentication tokens, or EHR/patient information.
* Never commit `.env` files; keep a `.env.example` in the repository.
* Store secrets in environment variables.
* Use parameterized queries/ORMs to prevent SQL injection.
* Perform authorization checks on the backend for every protected endpoint.

### Frontend (React)

* Build reusable functional components using Hooks.
* Keep UI and business logic separated.
* Follow a feature-based folder structure.
* Reuse components whenever possible.

### Backend (Node.js / FastAPI)

* Use a modular architecture (Controllers/Services/Routes or Routers/Services).
* Prefer async/await for asynchronous operations.
* Keep API response formats consistent.
* Use ISO 8601 for all date/time values.

### Version Control

* Use feature branches.
* Write clear and descriptive commit messages.
* Merge through Pull Requests after review.

### Pull Request Checklist

Before approving a PR, verify:

* Naming conventions and formatting are followed.
* Documentation is updated if needed.
* Error handling is implemented.
* No hardcoded secrets or sensitive data.
* Tests pass successfully.

### Testing

* Write unit tests for core business logic and important API endpoints.
* Test frontend features before merging.
* Ensure all tests pass before code is merged into the main branch.

If everyone's okay with this version, I'll start organizing it into the Git Wiki so we have proper project documentation from the beginning.


## 8. Documentation Tools and Strategy

The JU_FIX documentation will be maintained as a scalable, searchable, and team-friendly knowledge base suitable for students, doctors, pharmacy staff, administrators, developers, and future contributors.

### Tools and Technology Stack

| Purpose | Selected Tool / Standard |
|---|---|
| Documentation platform | **MkDocs** |
| Documentation theme | **Material for MkDocs** |
| Documentation format | **Markdown (`.md`)** |
| Diagram creation | **diagrams.net / Draw.io** |
| Diagram screenshot format | **PNG** |
| Python documentation | **PEP 257 + Google-style docstrings** |
| JavaScript / TypeScript documentation | **JSDoc / TSDoc** |
| API documentation | **OpenAPI / Swagger** |
| Version control | **Git and GitHub** |
| Review process | **GitHub Pull Requests** |
| Hosting | **GitHub Pages** |

### Font and Visual Consistency

The documentation must use one consistent font configuration through `mkdocs.yml`. Individual Markdown pages should not contain manually assigned font families, font sizes, or text colours.

Recommended theme configuration:

```yaml
theme:
  name: material
  font:
    text: Roboto
    code: Roboto Mono
```

This keeps headings, body text, tables, code blocks, and navigation visually consistent throughout the documentation website.

### Documentation Structure

To keep the documentation easy to navigate and reduce merge conflicts, content should be divided into dedicated pages:

```text
docs/
├── index.md
├── project-overview.md
├── installation-and-setup.md
├── architecture-and-api.md
├── data-flow-diagram.md
├── user-guides/
│   ├── student-guide.md
│   ├── doctor-guide.md
│   ├── pharmacy-staff-guide.md
│   └── admin-guide.md
├── developer-and-contributor-guide.md
├── coding-standards.md
├── future-improvements.md
├── images/
│   └── ju-fix-data-flow-diagram.png
└── diagrams/
    └── ju-fix-data-flow-diagram.drawio
```

The main documentation sections will cover:

* Project Overview
* Installation and Setup
* Architecture and API Documentation
* Data Flow Diagram
* User Guides for Students, Doctors, Pharmacy Staff, and Administrators
* Developer and Contributor Guide
* Coding Standards
* Future Improvements

### Writing and Formatting Guidelines

#### File Naming

Use lowercase, hyphen-separated filenames.

Examples:

```text
getting-started.md
data-flow-diagram.md
coding-standards.md
student-user-guide.md
```

#### Page Layout

Every documentation page should contain:

1. A clear title
2. A two- or three-line overview of the page
3. A proper heading hierarchy
4. Clear instructions or explanations
5. Screenshots, diagrams, examples, or references where relevant

#### Writing Style

* Write clearly, concisely, and practically.
* Use active voice.
* Prefer short lists over large walls of text.
* Focus on how the user completes a task.
* Use the same terminology throughout the project.
* Define technical terms when they first appear.

#### Code Blocks

Always use fenced code blocks and specify the programming language.

````markdown
```python
print("JU_FIX")
```
````

Code examples must be correct, complete, and ready to copy and paste.

#### Screenshots and Diagrams

* Store screenshots in the `docs/images/` directory.
* Store editable Draw.io files in the `docs/diagrams/` directory.
* Use clear, descriptive filenames.
* Include meaningful alternative text.
* Add a figure caption below important diagrams.
* Keep screenshots readable and free from unrelated desktop content.
* Never expose passwords, tokens, authentication data, or patient information.
* Update the screenshot and editable diagram together whenever the workflow changes.

#### Alerts and Important Notes

Use Material for MkDocs admonitions instead of plain inline warning text.

```markdown
!!! note
    Additional project information.

!!! tip
    A recommended practice.

!!! warning
    An action that requires attention.

!!! danger
    A serious security or privacy warning.
```

### Documentation Maintenance

Whenever a project feature is added, changed, or removed:

1. Update the related documentation page.
2. Update API request and response examples when necessary.
3. Update screenshots and diagrams if the workflow changed.
4. Preview the documentation locally.
5. Include the documentation update in the same Pull Request as the code change.
6. Request review before merging.

Preview the documentation locally with:

```bash
mkdocs serve
```

Check the complete documentation build with:

```bash
mkdocs build --strict
```

### Hosting and Deployment

The `mkdocs.yml` file will be configured with:

* Site name
* Repository URL
* JU_FIX logo
* Navigation structure
* Material theme
* Search
* Dark mode
* Markdown extensions
* Required plugins

The documentation can be published to GitHub Pages using:

```bash
mkdocs gh-deploy
```

The repository's Markdown documentation will remain the single source of truth. GitHub Pages will display the generated MkDocs site, while Git and Pull Requests will preserve the revision history and review process.