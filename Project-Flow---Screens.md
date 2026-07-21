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