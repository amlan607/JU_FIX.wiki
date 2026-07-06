# JU_FIX — Project Flow Design Document

**Project:** JU_FIX — Digitalization of Jahangirnagar University Medical Center
**Repository:** https://github.com/amlan607/JU_FIX

---

## 1. Team and Title Details

**Project Title:** JU_FIX — JU Medical Center Digitalization Platform

| Name | Role |
|---|---|
| Ziad Muhammad Tahzeeb Rahman | UI / Design Flow |
| _(teammate)_ | _(role — fill in)_ |
| _(teammate)_ | _(role — fill in)_ |
| _(teammate)_ | _(role — fill in)_ |
| _(teammate)_ | _(role — fill in)_ |
| _(teammate)_ | _(role — fill in)_ |

> Team members: replace the placeholder rows above with your name and assigned task (1 of 6).

---

## 2. Overview of the Project

JU_FIX is a web-based healthcare management platform that digitalizes the manual, paper-based operations of the Jahangirnagar University Medical Center. It gives students, faculty, officers, and staff a single portal to book appointments, take a digital queue token, receive e-prescriptions, request medical certificates, and raise emergencies — while doctors and admins get real-time rosters, EHR access, inventory tracking, and reporting dashboards.

- **Target platform:** Responsive web app (desktop + mobile browser), role-based access (Patient, Doctor, Pharmacist, Admin).
- **Visual style:** Clean clinical UI — white/light-blue background, JU institutional green/teal accent, card-based layouts, high-contrast status badges (e.g. token status, prescription status).
- **Audio style:** Short, non-intrusive notification chimes only — for new token call, appointment confirmation, and emergency alert (no background audio/music, this is a utility app not a game).

---

## 3. Project Flow — Screens and Flow

Basic screen states and the triggers that move a user between them:

```
                [Login / Register]
                        |
                 (successful login)
                        v
                 [Role Router]
        -----------------------------------
        |            |            |       |
   [Patient       [Doctor      [Pharmacist [Admin
    Dashboard]    Dashboard]   Dashboard]  Dashboard]
        |              |            |         |
   click "Book"   click "Roster" click "Stock" click "Reports"
        v              v            v         v
 [Appointment    [Duty Roster  [Inventory  [Analytics /
  Booking]        Editor]       Management] User Mgmt]
        |
   (confirm slot)
        v
 [Token / Queue
  Screen]  <---- "clicked refresh" / auto-poll ----
        |
 (token called)
        v
 [Consultation - Doctor issues]
        |
        v
 [Digital Prescription View] --"download/print"--> [PDF Export]
        |
        v
 [Feedback / Complaint Form] --"submit"--> [Confirmation Toast]

 From any dashboard:
   "clicked Emergency button" -> [Emergency Request / Ambulance Coordination]
   "clicked Certificate" -> [Medical Certificate & Sick Leave Request]
   "clicked Bell icon" -> [Notifications Panel]
   "clicked Logout" -> [Login / Register]
```

---

## 4. User Interface *(individual contribution — Ziad, UI)*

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

---

## 5. Usage

- **Booking flow:** selecting a slot locks it optimistically in the UI, then confirms against the server; on conflict (slot taken), the UI reverts and re-highlights the roster for a new pick.
- **Token flow:** a token is issued only after a confirmed appointment or a valid walk-in check-in; calling the "next" token updates every connected patient's queue screen in real time (poll or websocket).
- **Prescription flow:** a prescription is only generated after a doctor closes a consultation; once generated it is immutable (edits create a new versioned entry, not an overwrite) to preserve the EHR audit trail.
- **Certificate flow:** every state change (Pending → Approved/Rejected) fires a notification to the requesting user.
- **Emergency flow:** an emergency request is the only action accessible without going through the normal dashboard "menu" depth — it must always be reachable in at most one tap/click from anywhere in the app.

---

## 6. Assets Needed

**Images**
- JU institutional logo / crest
- Role icons: Patient, Doctor, Pharmacist, Admin
- Quick-action icons: appointment/calendar, token/queue, prescription/document, certificate, ambulance/emergency, feedback/star, notification bell
- Status badge icon set: pending / approved / rejected / available / unavailable / low-stock / out-of-stock
- Doctor signature placeholder graphic (for prescription template)
- Department icons (Medicine, Dental, Gynae, Emergency, etc.)
- Empty-state illustrations (no appointments, no notifications, empty queue)

**Sounds**
- Success/confirmation chime (booking, certificate submit, feedback submit)
- Error tick (failed login/validation)
- Token-called two-tone chime
- Low-stock alert tone (pharmacist view)
- Notification "pop"
- Emergency repeating alert tone (distinct, higher urgency than all others)

---

## Change Log

| Date | Author | Change |
|---|---|---|
| 2026-07-06 | Ziad Muhammad Tahzeeb Rahman | Created page; added Section 4 (User Interface) — screens, visual states, and sounds for all core JU_FIX flows; drafted Section 3 flow diagram and Section 6 asset list |

> Each teammate: add a row here every time you edit the page, so individual contribution is traceable for grading.
