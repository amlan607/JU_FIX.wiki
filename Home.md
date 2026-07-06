# Team Information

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
