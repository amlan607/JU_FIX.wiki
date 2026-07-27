<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>Data Flow Diagram</span></h1><p><span>The following Data Flow Diagram provides a system-level view of how information moves between the main users, core processes, and data stores of the </span><strong><span>JU_FIX Medical Centre Automation System</span></strong><span>. It complements the Admin Dashboard workflow shown above and does not replace any existing project flow.</span></p><p></p><p><em><span>Figure 1: System-level Data Flow Diagram of the JU_FIX Medical Centre Automation System.</span></em></p><p><span>The diagram includes the following major elements.</span></p><h2><span>External Entities</span></h2><ul data-spread="false"><li><p><span>Student / Patient</span></p></li><li><p><span>Doctor</span></p></li><li><p><span>Pharmacist</span></p></li><li><p><span>Administrator</span></p></li><li><p><span>Ambulance / Emergency Staff</span></p></li></ul><h2><span>Core Processes</span></h2><ol data-spread="false" start="1"><li><p><span>User Registration and Authentication</span></p></li><li><p><span>Appointment Scheduling</span></p></li><li><p><span>Doctor Availability Management</span></p></li><li><p><span>Digital Prescription Management</span></p></li><li><p><span>Electronic Health Record Management</span></p></li><li><p><span>Pharmacy and Inventory Management</span></p></li><li><p><span>Emergency Ambulance Coordination</span></p></li><li><p><span>Notification Service</span></p></li></ol><h2><span>Data Stores</span></h2><ul data-spread="false"><li><p><strong><span>D1 — User Database</span></strong></p></li><li><p><strong><span>D2 — Appointment Records</span></strong></p></li><li><p><strong><span>D3 — Doctor Schedule and Availability</span></strong></p></li><li><p><strong><span>D4 — Prescription Records</span></strong></p></li><li><p><strong><span>D5 — Electronic Health Records</span></strong></p></li><li><p><strong><span>D6 — Pharmacy Inventory Database</span></strong></p></li><li><p><strong><span>D7 — Emergency Request Records</span></strong></p></li><li><p><strong><span>D8 — Notification Log</span></strong></p></li></ul><blockquote><p><strong><span>Diagram maintenance:</span></strong><span> The editable Draw.io source should be stored as </span><code dir="ltr"><span>diagrams/ju-fix-data-flow-diagram.drawio</span></code><span>, while the screenshot used on this page should remain at </span><code dir="ltr"><span>images/ju-fix-data-flow-diagram.png</span></code><span>. Whenever the system flow changes, both files must be updated together.</span></p></blockquote><div><hr></div><h1><span>DFD Level 0 — Context Diagram</span></h1><p><span>The Level 0 Data Flow Diagram represents the complete </span><strong><span>JU_FIX Medical Centre Automation System</span></strong><span> as one process. It defines the system boundary and shows the major information exchanged between JU_FIX and its external users.</span></p><p><span>This context diagram uses the same five external entities as the system-level diagram above. The eight internal processes and D1–D8 data stores are hidden inside the single system process because Level 0 focuses only on external interaction.</span></p><h2><span>Level 0 Diagram</span></h2><pre dir="ltr"><code dir="ltr"><span>flowchart LR
    SP[Student / Patient]
    DR[Doctor]
    PH[Pharmacist]
    AD[Administrator]
    ES[Ambulance / Emergency Staff]

    SYS([0.0 JU_FIX Medical Centre Automation System])

    SP --&gt;|Registration, login, appointment, record, prescription, certificate, emergency and feedback requests| SYS
    SYS --&gt;|Account status, doctor availability, appointment confirmation, medical information, emergency status and notifications| SP

    DR --&gt;|Login, availability, consultation, prescription and EHR updates| SYS
    SYS --&gt;|Duty schedule, appointments, patient history, certificate requests and alerts| DR

    PH --&gt;|Login, prescription verification, dispensing and inventory updates| SYS
    SYS --&gt;|Verified prescription, medicine availability, stock status and alerts| PH

    AD --&gt;|User, role, roster, report, complaint and system-management actions| SYS
    SYS --&gt;|Dashboard, user status, schedules, reports, audit information and operational alerts| AD

    ES --&gt;|Emergency acknowledgement, dispatch, arrival and completion updates| SYS
    SYS --&gt;|Emergency request, patient contact, location and current response information| ES</span></code></pre><h2><span>Purpose of DFD Level 0</span></h2><p><span>The Level 0 diagram is used to:</span></p><ul data-spread="false"><li><p><span>Show JU_FIX as one complete system.</span></p></li><li><p><span>Define what is inside and outside the system.</span></p></li><li><p><span>Identify the main external entities.</span></p></li><li><p><span>Present only the major input and output data flows.</span></p></li><li><p><span>Provide the foundation for DFD Level 1 and Level 2.</span></p></li></ul><h2><span>External Entity Descriptions</span></h2>
External entity | Main interaction with JU_FIX
-- | --
Student / Patient | Registers, logs in, checks doctor availability, books appointments, accesses prescriptions and EHR, requests certificates, submits emergency requests, and receives notifications
Doctor | Manages availability, appointments, consultations, prescriptions, EHR updates, and certificate decisions
Pharmacist | Verifies prescriptions, dispenses medicines, manages stock, and receives inventory alerts
Administrator | Manages users, roles, schedules, reports, complaints, notifications, and system operations
Ambulance / Emergency Staff | Receives emergency details and updates acknowledgement, dispatch, arrival, and completion status

<p><span>The Level 2 diagram introduces no unrelated functionality. All subprocesses belong to Appointment Scheduling.</span></p><div><hr></div><h1><span>DFD Consistency Summary</span></h1><h2><span>Level 0</span></h2><ul data-spread="false"><li><p><span>Shows JU_FIX as one process.</span></p></li><li><p><span>Shows five external entities.</span></p></li><li><p><span>Does not show internal data stores.</span></p></li></ul><h2><span>Level 1</span></h2><ul data-spread="false"><li><p><span>Expands JU_FIX into the same eight core processes used in the original diagram.</span></p></li><li><p><span>Introduces D1–D8.</span></p></li><li><p><span>Preserves all major Level 0 interactions.</span></p></li></ul><h2><span>Level 2</span></h2><ul data-spread="false"><li><p><span>Decomposes Process </span><code dir="ltr"><span>2.0 Appointment Scheduling</span></code><span>.</span></p></li><li><p><span>Uses D1, D2, and D3.</span></p></li><li><p><span>Sends appointment events to Process </span><code dir="ltr"><span>8.0 Notification Service</span></code><span>.</span></p></li><li><p><span>Preserves the parent process inputs and outputs.</span></p></li></ul><h2><span>Final Maintenance Rule</span></h2><p><span>The following artifacts must remain synchronized:</span></p><pre dir="ltr"><code dir="ltr"><span>diagrams/ju-fix-data-flow-diagram.drawio
images/ju-fix-data-flow-diagram.png
DFD Level 0 Mermaid diagram
DFD Level 1 Mermaid diagram
DFD Level 2 Mermaid diagram</span></code></pre><p><span>Whenever a user role, process, data store, or major workflow changes, update the Draw.io source, exported screenshot, and all affected Mermaid diagrams in the same documentation update.</span></p><!--EndFragment-->
</body>
</html>