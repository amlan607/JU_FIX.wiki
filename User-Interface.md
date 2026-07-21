#

This section describes the visual details, states, and feedback (visual + sound) for each core screen.

**Initial mockup — Patient Dashboard**

![Patient Dashboard initial mockup](images/patient-dashboard-mockup.png)

*Low-fidelity wireframe: top nav (logo, notifications, avatar), quick-action cards (Book Appointment, My Token, Prescriptions, Certificate), always-visible Emergency banner, and a Recent Activity feed. Colour and spacing shown here are placeholders for the final visual pass.*

## 4.1 Login / Register Screen
- **Visual:** Centered card on a soft-teal gradient background, JU crest at top, tabs for "Student/Staff Login" vs "Doctor/Admin Login". Input fields have inline validation (red outline + helper text on error).
- **Sound:** None on load; a short "error tick" (150 ms) on failed login.

## 4.2 Patient Dashboard
- **Visual:** Top nav bar (logo, notification bell, profile avatar). Below it, quick-action cards: "Book Appointment", "My Token", "Prescriptions", "Request Certificate", "Emergency" (red-accented card, always visible). A vertical activity feed shows recent visits.
- **Visual change:** Emergency card pulses subtly (slow opacity animation) to stay noticeable without being distracting.

## 4.3 Doctor Duty Roster Screen
- **Visual:** Weekly calendar grid; each doctor's shift is a colored block (color = department). Currently "on duty now" doctors are marked with a green dot + "Available" badge; off-duty greyed out.
- **Interaction:** Hovering/tapping a block shows a popover with doctor name, chamber/room number, and remaining slot count.

## 4.4 Appointment Booking Screen
- **Visual:** Step form — (1) choose department → (2) choose doctor/slot from live roster → (3) confirm. Selected slot highlighted in the same green used on the roster screen for visual consistency.
- **Sound:** Soft confirmation chime (single rising tone) on successful booking; a toast "Appointment Confirmed" slides in from the top-right.

## 4.5 Token / Queue Screen
- **Visual:** Large token number display (e.g. "Now Serving: B-014", "Your Token: B-021"), progress bar showing estimated wait, auto-refreshing every 15s (spinner icon during refresh).
- **Sound:** Distinct two-tone "ding-dong" chime plays when the patient's own token is called, alongside a colour flash (card border flashes green) — this is the most important feedback moment in the whole flow.

## 4.6 Digital Prescription View
- **Visual:** Document-style card mimicking a real prescription pad (doctor's letterhead, patient info block, medicine table with dosage/frequency/duration columns, doctor's digital signature image). "Download PDF" and "Share" buttons pinned to the bottom.
- **Sound:** None (silent, read-focused screen).

## 4.7 Pharmacy / Medicine Inventory Screen (Pharmacist role)
- **Visual:** Searchable/sortable stock table; rows below reorder threshold are highlighted amber, out-of-stock rows highlighted red with a "Reorder" button.
- **Sound:** Short alert tone when a scanned/dispensed item drops below the reorder threshold.

## 4.8 EHR (Electronic Health Record) Viewer
- **Visual:** Timeline layout — each past visit is a collapsible entry (date, doctor, diagnosis, prescription link). Doctor-only edit mode shows an "Add Note" pencil icon.
- **Sound:** None.

## 4.9 Medical Certificate & Sick Leave Request
- **Visual:** Simple form (reason, date range, supporting note) → status badge afterward: *Pending* (grey), *Approved* (green), *Rejected* (red).
- **Sound:** Notification chime when status changes (delivered via the Notification Panel, 4.11).

## 4.10 Emergency Request & Ambulance Coordination
- **Visual:** Full-screen red-accented takeover (deliberately different from the rest of the calm UI, to signal urgency) with one large "Request Ambulance Now" button, live status stepper: *Requested → Dispatched → Arriving → Arrived*.
- **Sound:** Urgent repeating alert tone while status = Requested/Dispatched, distinct from all other in-app sounds; stops once status reaches "Arriving".

## 4.11 Notification & Reminder Panel
- **Visual:** Slide-out panel from the bell icon; unread items have a teal dot; grouped by "Today" / "Earlier".
- **Sound:** Single soft "pop" per new notification while the app is open.

## 4.12 Feedback & Complaint Screen
- **Visual:** Star rating + free-text box + optional category tag (Doctor, Pharmacy, Facility, Other). Submission collapses into a thank-you state in place (no page reload).
- **Sound:** Light confirmation tick on submit.

## 4.13 Admin Dashboard & Reporting
- **Visual:** KPI tiles at top (today's appointments, tokens served, low-stock items, open complaints), charts below (weekly patient volume, top complaint categories). Consistent card/tile style shared with the Patient Dashboard for visual continuity across roles.
- **Sound:** None (data-dense, non-transactional screen).