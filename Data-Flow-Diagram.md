# Data Flow Diagram

The following Data Flow Diagram provides a system-level view of how information moves between the main users, core processes, and data stores of the **JU_FIX Medical Centre Automation System**. It complements the Admin Dashboard workflow shown above and does not replace any existing project flow.

![JU_FIX Medical Centre Automation System Data Flow Diagram](images/ju-fix-data-flow-diagram.png)

*Figure 1: Data Flow Diagram of the JU_FIX Medical Centre Automation System.*

The diagram includes the following major elements:

## External Entities

* Student / Patient
* Doctor
* Pharmacist
* Administrator
* Ambulance / Emergency Staff

## Core Processes

1. User Registration and Authentication
2. Appointment Scheduling
3. Doctor Availability Management
4. Digital Prescription Management
5. Electronic Health Record Management
6. Pharmacy and Inventory Management
7. Emergency Ambulance Coordination
8. Notification Service

## Data Stores

* D1 — User Database
* D2 — Appointment Records
* D3 — Doctor Schedule and Availability
* D4 — Prescription Records
* D5 — Electronic Health Records
* D6 — Pharmacy Inventory Database
* D7 — Emergency Request Records
* D8 — Notification Log

> **Diagram maintenance:** The editable Draw.io source should be stored as `diagrams/ju-fix-data-flow-diagram.drawio`, while the screenshot used in this page should remain at `images/ju-fix-data-flow-diagram.png`. Whenever the system flow changes, both files must be updated together.


<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>DFD Level 0 — Context Diagram</span></h1><p><span>The Level 0 Data Flow Diagram presents the </span><strong><span>JU_FIX Medical Centre Automation System</span></strong><span> as one complete process. It defines the system boundary and shows how the primary external actors exchange information with JU_FIX.</span></p><h2><span>Diagram</span></h2><pre dir="ltr"><code dir="ltr"><span>flowchart LR
    PAT[Student / Faculty / Staff]
    DOC[Doctor]
    PHA[Pharmacy Staff]
    ADM[Administrator / Emergency Staff]
    MSG[Email / SMS Gateway]

    SYS([0.0 JU_FIX Medical Centre Automation System])

    PAT --&gt;|Registration, login, appointment, token, record, certificate, emergency and feedback requests| SYS
    SYS --&gt;|Account status, confirmations, queue updates, prescriptions, records, certificates and notifications| PAT

    DOC --&gt;|Availability, consultation notes, prescriptions, approvals and queue actions| SYS
    SYS --&gt;|Duty roster, appointments, patient history, requests and task notifications| DOC

    PHA --&gt;|Prescription verification, dispensing and inventory updates| SYS
    SYS --&gt;|Prescription details, stock status, low-stock and expiry alerts| PHA

    ADM --&gt;|User approval, roster configuration, emergency coordination, complaint actions and report requests| SYS
    SYS --&gt;|Dashboards, audit logs, emergency status, complaints and reports| ADM

    SYS --&gt;|Notification content| MSG
    MSG --&gt;|Delivery status| SYS</span></code></pre><h2><span>Purpose</span></h2><p><span>The purpose of this diagram is to:</span></p><ul data-spread="false"><li><p><span>Show the complete JU_FIX application as one process.</span></p></li><li><p><span>Identify the system's external actors.</span></p></li><li><p><span>Define the information entering and leaving the system.</span></p></li><li><p><span>Establish the system boundary before internal processes are introduced.</span></p></li></ul><h2><span>External Entities</span></h2>
External entity | Interaction with JU_FIX
-- | --
Student / Faculty / Staff | Registers, logs in, books appointments, obtains tokens, views records and prescriptions, requests certificates, submits emergency requests, and sends feedback or complaints
Doctor | Manages availability, appointments, queues, consultations, EHR updates, prescriptions, and certificate decisions
Pharmacy Staff | Verifies prescriptions, dispenses medicines, updates inventory, and reviews stock alerts
Administrator / Emergency Staff | Manages accounts, duty rosters, emergencies, complaints, configuration, audit logs, and reports
Email / SMS Gateway | Delivers external reminders and alerts and returns delivery status

<h2><span>Main Data Flows</span></h2><h3><span>Patient-related flows</span></h3><p><strong><span>Input to JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Account and authentication data</span></p></li><li><p><span>Appointment and walk-in token requests</span></p></li><li><p><span>Profile updates</span></p></li><li><p><span>Certificate and sick-leave requests</span></p></li><li><p><span>Emergency location and contact details</span></p></li><li><p><span>Feedback and complaint submissions</span></p></li></ul><p><strong><span>Output from JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Login and verification results</span></p></li><li><p><span>Appointment confirmation</span></p></li><li><p><span>Token number and queue position</span></p></li><li><p><span>Digital prescriptions and medical records</span></p></li><li><p><span>Certificate status and downloadable documents</span></p></li><li><p><span>Emergency-response status</span></p></li><li><p><span>Notifications and reminders</span></p></li></ul><h3><span>Doctor-related flows</span></h3><p><strong><span>Input to JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Duty availability</span></p></li><li><p><span>Queue actions</span></p></li><li><p><span>Consultation notes</span></p></li><li><p><span>Diagnoses</span></p></li><li><p><span>Prescription details</span></p></li><li><p><span>Certificate approval or rejection</span></p></li></ul><p><strong><span>Output from JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Assigned roster</span></p></li><li><p><span>Daily appointments and queue</span></p></li><li><p><span>Authorized patient history</span></p></li><li><p><span>Certificate requests</span></p></li><li><p><span>Appointment and emergency notifications</span></p></li></ul><h3><span>Pharmacy-related flows</span></h3><p><strong><span>Input to JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Prescription lookup</span></p></li><li><p><span>Dispensing information</span></p></li><li><p><span>Medicine and batch updates</span></p></li><li><p><span>Inventory corrections</span></p></li></ul><p><strong><span>Output from JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Verified prescription details</span></p></li><li><p><span>Medicine availability</span></p></li><li><p><span>Low-stock and expiry alerts</span></p></li><li><p><span>Dispensing confirmation</span></p></li></ul><h3><span>Administrative flows</span></h3><p><strong><span>Input to JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Account approval and role actions</span></p></li><li><p><span>Doctor roster configuration</span></p></li><li><p><span>Emergency dispatch updates</span></p></li><li><p><span>Complaint responses</span></p></li><li><p><span>Report and analytics requests</span></p></li><li><p><span>System-configuration changes</span></p></li></ul><p><strong><span>Output from JU_FIX</span></strong></p><ul data-spread="false"><li><p><span>Administrative dashboard</span></p></li><li><p><span>User and activity summaries</span></p></li><li><p><span>Emergency and complaint queues</span></p></li><li><p><span>Audit logs</span></p></li><li><p><span>Exportable reports</span></p></li></ul><h2><span>Brief Explanation</span></h2><p><span>This context diagram intentionally hides the internal modules and databases. Every external request enters the single JU_FIX process. The system authenticates the actor, applies the required business rules, stores or retrieves data, and returns the appropriate response.</span></p><blockquote><p><strong><span>DFD rule:</span></strong><span> Data stores are not shown at Level 0. They are introduced in Level 1.</span></p></blockquote><h2><span>Level 0 Boundary</span></h2><h3><span>Inside the system</span></h3><ul data-spread="false"><li><p><span>Authentication and authorization</span></p></li><li><p><span>Doctor roster</span></p></li><li><p><span>Appointments and tokens</span></p></li><li><p><span>Consultation and EHR</span></p></li><li><p><span>Digital prescriptions</span></p></li><li><p><span>Pharmacy and inventory</span></p></li><li><p><span>Certificates and sick leave</span></p></li><li><p><span>Emergency coordination</span></p></li><li><p><span>Notifications</span></p></li><li><p><span>Feedback, complaints, administration, reporting, and audit logging</span></p></li></ul><h3><span>Outside the system</span></h3><ul data-spread="false"><li><p><span>Students, faculty, and staff</span></p></li><li><p><span>Doctors</span></p></li><li><p><span>Pharmacy staff</span></p></li><li><p><span>Administrators and emergency personnel</span></p></li><li><p><span>External email/SMS delivery service</span></p></li></ul><h2><span>Relationship with Level 1</span></h2><p><span>All external entities and major data flows shown in this diagram are preserved in the Level 1 diagram. Level 1 only expands the internal JU_FIX process into smaller processes and data stores.</span></p><!--EndFragment-->
</body>
</html>
