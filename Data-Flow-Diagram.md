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


