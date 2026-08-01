# Level 1 — System Overview

![Level 1 DFD](images/dfd/dfd-level1.png)

Decomposes the system into its 10 major processes (Authentication, Student/Doctor Management, Appointment Management, Duty Roster, Prescription Management, Inventory, Medical History, Notifications, Reporting) and shows how they interact with shared data stores and external entities.

- Introduces the 9 core data stores (D1–D9) that persist system state, forming the backbone referenced by every Level 2 diagram.
- Reveals inter-process dependencies invisible at Level 0 — e.g., Appointment Management depends on Duty Roster data before a booking can be validated.
- Split into "Core Clinical" and "Administrative & Inventory" sub-views when density becomes unreadable, while keeping numbering identical across both.
