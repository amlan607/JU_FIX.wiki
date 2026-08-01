# Level 2 — Detailed Process Diagrams

## Process 1.0: Authentication

![Level 2 - Authentication](images/dfd/dfd-level2-auth.png)

Details the registration, login, password encryption, JWT token generation, and role-based access control flow that governs how all four user types securely access the system.

- Password encryption (1.2) happens before storage, never after — a critical security checkpoint worth calling out explicitly in the diagram.
- RBAC (1.5) is what routes each authenticated user to their correct dashboard, making it the hinge point between Authentication and every other module.
- Logout (1.6) is modeled as token/session invalidation, not just a UI action, since JWTs require explicit handling to be revoked.

---

## Process 4.0: Appointment Management

![Level 2 - Appointment Management](images/dfd/dfd-level2-appointment.png)

Breaks down how a student selects a doctor, checks availability, submits a booking request, and how the system validates and confirms or cancels appointments.

- Slot validation (4.4) cross-checks both Schedules (D4) and existing Appointments (D3) simultaneously — this dual-check is what prevents double-booking.
- Cancellation (4.7) isn't a separate feature but reuses the same confirmation/notification path (4.6) as booking, keeping the flow symmetric.
- This process is the primary consumer of Duty Roster data, so any schedule change (Process 5.0) has a direct downstream effect here.

---

## Process 5.0: Doctor Duty Roster Management

![Level 2 - Duty Roster](images/dfd/dfd-level2-roster.png)

Illustrates how doctors update their availability and leave status, how conflicts are validated against existing appointments, and how administrators can override schedules.

- Conflict validation (5.3) is mandatory before any schedule change is committed — a doctor cannot go on leave if it silently invalidates existing bookings.
- Administrator override (5.5) bypasses doctor-initiated conflict checks, representing an intentional escalation path for admin-level corrections.
- Publishing (5.6) is a distinct step from storing — schedule changes aren't visible to students until explicitly published, decoupling "saved" from "live."

---

## Process 6.0: Prescription Management

![Level 2 - Prescription Management](images/dfd/dfd-level2-prescription.png)

Shows how doctors record diagnoses and medicine lists, how prescriptions are stored and linked to medical history, and how students and pharmacists retrieve them.

- Every prescription is tied to a specific appointment record (D3), ensuring traceability between a visit and its outcome.
- Storing a prescription automatically triggers a Medical History update (6.4) — this is a system-enforced side effect, not an optional step.
- Pharmacist retrieval (6.6) is read-only at this stage; actual stock deduction happens downstream in Process 7.0, keeping the two modules cleanly separated.

---

## Process 7.0: Medicine Inventory Management

![Level 2 - Medicine Inventory](images/dfd/dfd-level2-inventory.png)

Details how medicines are added, dispensed, restocked, and removed upon expiry, and how low-stock conditions trigger alerts.

- Dispensing (7.2) is driven by an incoming prescription reference from Process 6.0, not manual pharmacist entry — this linkage should be visually emphasized.
- Expiry removal (7.4) is a proactive/scheduled check against D5, distinct from reactive restocking (7.3).
- Threshold monitoring (7.5) is what feeds Process 9.0 — inventory alerts are generated automatically, not by pharmacist request.

---

## Process 9.0: Notification System

![Level 2 - Notification System](images/dfd/dfd-level2-notification.png)

Shows how appointment, schedule-change, inventory, and announcement events are converted into stored and delivered notifications for the relevant users.

- All four notification sources (4.0, 5.0, 7.0, and admin announcements) converge into a single logging step (9.5) before delivery — this centralization simplifies auditing.
- Notification Log (D8) persists history even after delivery, supporting later features like "notification history" or re-sends.
- Delivery (9.6) fans out to different recipient sets depending on origin (e.g., inventory alerts never reach students), which should be shown as separate arrows, not one generic broadcast.

---

## Process 10.0: Reporting System

![Level 2 - Reporting System](images/dfd/dfd-level2-reporting.png)

Illustrates how the administrator selects a report type and how appointment, doctor, medicine, and student data are aggregated and compiled into exportable reports.

- Report type selection (10.1) branches into 4 independent aggregation paths — these should be drawn as parallel, not sequential, since they don't depend on each other.
- Aggregation processes pull from multiple data stores simultaneously (e.g., Doctor Workload needs both D2 and D3), making this the most data-store-dense process in the whole system.
- Compiled reports are persisted (10.7) in addition to being displayed (10.8), enabling historical report retrieval rather than one-off generation only.
