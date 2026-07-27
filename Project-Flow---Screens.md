## 3. Project Flow Screens and Flow — Student Role

*Contributed by: Shadman Rahman (Roll 376)*

This section describes the primary screens available to a **Student** user of the JU Medical
Center Automation System and the events that move them between screens.

### 3.1 Flow Diagram

```mermaid
flowchart TD
    A[Login / Register Screen] -->|"Valid credentials entered, JWT issued"| B[Student Dashboard]
    A -->|"Clicks 'Create Account'"| A1[Registration Form]
    A1 -->|"Email/SMS OTP verified"| A

    B -->|"Clicks 'Book Appointment'"| C[Book Appointment Screen]
    C -->|"Selects doctor, date & time slot"| C1[Appointment Confirmation Screen]
    C1 -->|"Clicks 'Confirm'"| B
    C1 -->|"Clicks 'Cancel'"| C

    B -->|"Clicks 'Walk-in Token'"| D[Walk-in Token Screen]
    D -->|"Token generated"| D1[Live Queue Position Screen]
    D1 -->|"Token called / consultation served"| B

    B -->|"Clicks 'Medical History'"| E[EHR / Medical History Screen]
    E -->|"Clicks 'Prescriptions' tab"| F[Prescriptions Screen]
    F -->|"Clicks 'Download'"| F1[PDF Download]
    F -->|"Clicks 'Back'"| B

    B -->|"Clicks 'Medical Certificate'"| G[Certificate Request Screen]
    G -->|"Submits request"| G1[Certificate Status Screen]
    G1 -->|"Doctor approves"| G2[Download Certificate Screen]
    G2 -->|"Clicks 'Back'"| B

    B -->|"Clicks 'Emergency' button"| H[Emergency Request Screen]
    H -->|"Submits location & details"| H1[Ambulance Status Tracking Screen]
    H1 -->|"Request resolved"| B

    B -->|"Clicks 'Logout'"| A
```

### 3.2 Screen Descriptions and Triggers

| # | Screen | Purpose | Entry Trigger |
|---|--------|---------|----------------|
| 1 | Login / Register | Authenticate an existing student or start registration | App launch / "Create Account" click |
| 2 | Student Dashboard | Central hub with quick links to all student functions | Successful login (JWT issued) |
| 3 | Book Appointment | Select a doctor, date, and available time slot | "Book Appointment" click from dashboard |
| 4 | Appointment Confirmation | Confirms slot before it is booked, prevents double-booking | Slot selected on Book Appointment screen |
| 5 | Walk-in Token | Request a queue token for a same-day, no-appointment visit | "Walk-in Token" click from dashboard |
| 6 | Live Queue Position | Shows real-time position and estimated wait | Token generated |
| 7 | Medical History (EHR) | View past visits, diagnoses, allergies | "Medical History" click from dashboard |
| 8 | Prescriptions | View and download digital prescriptions | "Prescriptions" tab inside Medical History |
| 9 | Medical Certificate Request | Submit a request for a sick-leave / medical certificate | "Medical Certificate" click from dashboard |
| 10 | Certificate Status | Track approval status of a submitted request | Certificate request submitted |
| 11 | Emergency Request | Submit an urgent request with location and details | "Emergency" button click from dashboard |
| 12 | Ambulance Status Tracking | Real-time status: Requested → Dispatched → Arrived | Emergency request submitted |

### 3.3 Notes
- All screens are reachable from the **Student Dashboard**, which acts as the central hub, consistent with the role-based access described in the SRS (Section 3.1, FR-A7).
- Every transition is triggered by either an explicit user action (button/tab click) or a system event (OTP verified, token generated, request approved).



## 4. Project Flow Screens and Flow — Admin Role

*Contributed by: Amlan Dutta (Roll 360)*

This section describes the primary screens available to an **Admin** user of the JU Medical
Center Automation System and the events that move them between screens. The Admin role is
responsible for managing system users, monitoring system activities, generating reports, and
reviewing audit logs.

### 4.1 Flow Diagram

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

### 4.2 Screen Descriptions and Triggers

| # | Screen | Purpose | Entry Trigger |
|---|--------|---------|----------------|
| 1 | Admin Login | Authenticate an administrator before granting access to administrative functions | App launch / Admin login access |
| 2 | Login Error | Display an authentication error when invalid credentials are entered | Failed authentication |
| 3 | Admin Dashboard | Central hub with quick access to user management, system monitoring, reports, and audit logs | Successful authentication |
| 4 | User Management | Create, update, deactivate, or delete student and doctor user accounts | "User Management" click from dashboard |
| 5 | User Action Processing | Perform the selected user account operation and apply the requested changes | Create / Update / Deactivate / Delete action |
| 6 | System Dashboard | Monitor students, doctors, appointments, pending requests, and recent system activities | "System Dashboard" click from dashboard |
| 7 | System Data Display | Display the selected system information and activity data for administrative monitoring | Data category selected |
| 8 | Reports | Generate administrative reports based on a selected report type and date range | "Reports" click from dashboard |
| 9 | Report Filter Selection | Select the report type and date range required for report generation | Reports screen opened |
| 10 | Report Validation | Validate the selected report type and date range before generating the report | Report criteria submitted |
| 11 | Generated Report | Generate the requested report after successful validation | Valid report criteria |
| 12 | Report Delivery | View the generated report or export it as a PDF or Excel file | Report generation completed |
| 13 | Audit Logs | Review system activity records for monitoring and accountability | "Audit Logs" click from dashboard |
| 14 | Audit Log Results | View, filter, search, and download recorded system activity logs | Audit log action selected |
| 15 | Logout | End the administrator session and securely exit the admin module | "Logout" click from dashboard |

### 4.3 Notes

- All administrative functions are accessible from the **Admin Dashboard**, which acts as the central hub for user management, system monitoring, reporting, and audit log review.
- Authentication is required before an administrator can access the dashboard and its protected functions.
- Invalid login credentials result in a login error and return the administrator to the login screen.
- Report generation requires valid report criteria, including a report type and date range.
- The system supports viewing and exporting generated reports in **PDF** and **Excel** formats.
- Audit logs provide filtering, searching, viewing, and downloading capabilities to support system monitoring and accountability.
- Every transition is triggered by either an explicit administrator action (button/menu click) or a system event (authentication result, validation result, or report generation completion).