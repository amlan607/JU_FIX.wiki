# UI Design Documentation

This page documents the UI designs developed for the assigned JU_FIX features.

---

# Feature 1 (Oywon): Create Account & Login

## Overview

The Create Account & Login module allows users to register, verify, authenticate, and recover access to their JU_FIX accounts, with role-based routing to the appropriate dashboard after login.

---

## 1. Create Account

### Description

Allows new users to register for a JU_FIX account using their university ID and personal information.

### UI Preview of Create account

<img width="1440" height="900" alt="01-create-account" src="https://github.com/user-attachments/assets/b5eb741b-1cad-4f24-84de-9760b5b6f8aa" />


### UI Overview board

<img width="1372" height="796" alt="01-oywon-islam-ui-overview-board" src="https://github.com/user-attachments/assets/532088dd-ecb7-4bd0-94a0-dcaf5de72328" />



### Key Functionalities

1. Register using university ID, full name, email, and/or phone number.
2. Validate that the university ID is genuine and not already registered.
3. Enforce password strength requirements.
4. Select account type (Student, Faculty/Staff); Doctor/Pharmacist registration routed for admin approval.
5. Submit registration for verification.

---

## 2. Account Verification

### Description

Confirms a newly registered account through email link or SMS OTP before activation.

### UI Preview of account verification

<img width="1440" height="900" alt="02-account-verification" src="https://github.com/user-attachments/assets/69e2a51a-8c79-47de-9284-b16f2f140455" />




### Key Functionalities

1. Send verification email link or OTP.
2. Allow OTP entry and resend option.
3. Confirm successful verification.
4. Activate the account upon success.
5. Redirect to login after verification.

---

## 3. Login

### Description

Authenticates existing users and routes them to their role-specific dashboard.

### UI Preview of login


<img width="1440" height="900" alt="03-login" src="https://github.com/user-attachments/assets/362391d9-3113-4083-9ffb-09e195fbdcf8" />
<img width="1440" height="900" alt="01-create-account" src="https://github.com/user-attachments/assets/6eddaa56-5e12-4ae3-9f96-656f86920089" />




### Key Functionalities

1. Authenticate via university ID/email and password.
2. Display error messages for incorrect credentials.
3. Lock/throttle account after multiple failed attempts.
4. Issue a secure session token upon success.
5. Redirect users to their role-based dashboard.

---

## 4. Password Recovery

### Description

Allows account holders to securely reset a forgotten password.

### UI Preview of password recovery


<img width="1440" height="900" alt="04-password-recovery" src="https://github.com/user-attachments/assets/59ce8d80-58ae-47f6-a034-437ef0af1758" />



### Key Functionalities

1. Request password reset via verified email/phone.
2. Send secure reset link or OTP.
3. Validate new password against strength rules.
4. Confirm password update.
5. Redirect to login after reset.

---

# Feature 2 (Oywon): Notification & Reminder

## Overview

The Notification & Reminder module keeps patients, doctors, and administrators informed of appointments, medicine schedules, and important account/system activity.

---

## 1. Notification Centre

### Description

Displays a centralized, in-app feed of all notifications received by the user.

### UI Preview of Notification centre



<img width="1440" height="900" alt="05-notification-centre" src="https://github.com/user-attachments/assets/282e539e-f5e9-482a-9c1c-d18389041c0e" />



### Key Functionalities

1. View all notifications in one place.
2. Mark notifications as read/unread.
3. Filter notifications by type (appointment, medicine, alert, admin).
4. View notification history.
5. Clear or archive notifications.

---

## 2. Reminder Preferences

### Description

Allows users to configure how and when they receive reminders and alerts.

### UI Preview of Reminder Preference


<img width="1440" height="900" alt="06-reminder-preferences" src="https://github.com/user-attachments/assets/694ac7b4-a1de-467e-ad9e-83e54e812d3a" />


### Key Functionalities

1. Enable/disable appointment reminders.
2. Enable/disable medicine reminders.
3. Choose delivery channel (in-app, email, SMS).
4. Set reminder timing (e.g., 24 hrs / 1 hr prior).
5. Save and update preferences.





# Feedback & Complaint Management and Digital Prescription Management
**Md Sher Ali**  


Final page-layout designs for the assigned JU_FIX features.

## Shared UI Standard

**Architecture:** Monolithic MVC · React frontend · Node.js/Express backend · REST JSON APIs · one relational DB · JWT auth · backend-enforced RBAC · Routes → Controllers → Services/Models → DB.

**Colours:** Primary teal `#0F766E` (hover `#115E59`) · JU blue `#1E3A8A` · Background `#F8FAFC` · Surface `#FFFFFF` · Text `#0F172A` / `#475569` · Border `#CBD5E1` · Success `#15803D` · Warning `#B45309` · Error `#B91C1C` · Info `#1D4ED8`

**Typography (Roboto):** Page title 32px/700 · Section 24px/700 · Card title 18px/600 · Body 16px/400 · Label 14px/600 · Supporting 14px/400 · Button 15–16px/600 · Table header 13–14px/600 · Chip 12–13px/600

**Layout baseline:** Desktop canvas 1440×900 · Sidebar 240px · Top nav 64px · Page padding 32px · Inputs/buttons 44–48px high, 8px radius · Cards 12px radius, 24px padding · Spacing in multiples of 8px · Mobile touch targets ≥44×44px

**Shared interaction rules:** Every input labeled, required fields marked with inline validation, status shown via text+icon+colour, destructive actions confirmed, every screen covers loading/empty/error/disabled/success/permission-denied states, mobile is single-column, wide tables collapse to cards, sensitive medical data excluded from notifications/logs/public pages.

## Complete Member Overview

![Md Sher Ali complete UI overview](images/06-md-sher-ali-ui-overview-board.png)

---

## 1. Submit Feedback or Complaint
`/feedback/new` · **Student/Patient** · Submit structured feedback or a complaint.

![Submit Feedback or Complaint](images/md-sher-ali/01-submit-feedback-or-complaint.png)

- **Components:** type · category · subject · description · rating · attachment · privacy option
- **Buttons:** Save Draft, Submit (secondary) · Cancel (primary)
- **States:** invalid input, unsupported attachment, draft saved, submission success/failure
- **Mobile:** stacked form, sticky Submit button
- **API:** `POST /api/feedback`
- **Rule:** authenticated owner required; content and attachments validated

---

## 2. My Feedback and Complaints
`/feedback` · **Student/Patient** · Track submitted feedback, complaints, and responses.

![My Feedback and Complaints](images/md-sher-ali/02-my-feedback-and-complaints.png)

- **Components:** status tabs · search/filter · reference · category/date/status · latest response
- **Buttons:** New Submission, View Detail (secondary) · Add Reply (primary)
- **States:** empty, under review, resolved, closed, loading/error
- **Mobile:** rows become cards
- **API:** `GET /api/feedback/me`
- **Rule:** owner-only list

---

## 3. Feedback / Complaint Detail
`/feedback/:id` · **Owner/Authorized Administrator** · View content, replies, attachment, and status history.

![Feedback Complaint Detail](images/md-sher-ali/03-feedback-complaint-detail.png)

- **Components:** reference/status · original content · attachment · conversation · timeline · assigned office
- **Buttons:** Add Reply, Download Attachment (secondary) · Close Conversation (danger)
- **States:** restricted content, reply failure, closed, attachment unavailable, loading/error
- **Mobile:** messages and timeline stack vertically
- **API:** `GET /api/feedback/:id`, `POST /api/feedback/:id/replies`
- **Rule:** owner/admin authorization and safe attachment delivery required

---

## 4. Admin Feedback Management
`/admin/feedback` · **Administrator** · Search, assign, respond, moderate, and close submissions.

![Admin Feedback Management](images/md-sher-ali/04-admin-feedback-management.png)

- **Components:** search/filter · priority/status/assignee · table/cards · detail drawer · response · internal note · audit
- **Buttons:** Assign, Respond, Change Status, Moderate (secondary) · Close (danger)
- **States:** no result, concurrent update, response failure, restricted attachment, loading/error
- **Mobile:** list first, details open full screen
- **API:** `GET /api/admin/feedback`, `PATCH /api/admin/feedback/:id`, reply/moderation endpoints
- **Rule:** every assignment, moderation, and status change requires reason and audit

---

## 5. Doctor Prescription Editor
`/doctor/consultations/:consultationId/prescription` · **Authorized Doctor** · Create a prescription linked to a valid consultation.

![Doctor Prescription Editor](images/md-sher-ali/05-doctor-prescription-editor.png)

- **Components:** patient/consultation context · allergy warning · diagnosis · medicine rows · advice/follow-up
- **Buttons:** Add Medicine, Save Draft, Preview (secondary) · Issue Prescription (primary)
- **States:** missing dosage, allergy warning, duplicate medicine, invalid consultation, draft/success/failure
- **Mobile:** medicine rows become cards, actions stay sticky
- **API:** `GET /api/consultations/:id`, `POST/PUT /api/prescriptions`, `POST /api/prescriptions/:id/issue`
- **Rule:** only an authorized doctor; consultation/patient relationship validated by server

---

## 6. Prescription Preview and Issue
`/doctor/prescriptions/:id/preview` · **Authorized Doctor** · Review the final document before issuing.

![Prescription Preview and Issue](images/md-sher-ali/06-prescription-preview-and-issue.png)

- **Components:** document preview · patient/doctor · diagnosis · medicine table · advice · signature declaration
- **Buttons:** Back to Edit (secondary) · Issue Prescription (primary)
- **States:** incomplete, invalid consultation, issuing, duplicate issue, success
- **Mobile:** readable document, full-width issue button
- **API:** `GET /api/prescriptions/:id`, `POST /api/prescriptions/:id/issue`
- **Rule:** issued prescriptions are immutable or versioned; duplicate issue blocked

---

## 7. Patient Prescription List
`/prescriptions` · **Student/Patient** · View personal issued prescriptions.

![Patient Prescription List](images/md-sher-ali/07-patient-prescription-list.png)

- **Components:** search/date filter · prescription cards · number/date/doctor/status · safe summary
- **Buttons:** View, Download PDF (secondary) · View Related Visit (primary)
- **States:** empty, download failure, loading/error, corrected/versioned status
- **Mobile:** one-column cards
- **API:** `GET /api/prescriptions/me`
- **Rule:** owner-only access

---

## 8. Patient Prescription Detail
`/prescriptions/:id` · **Patient Owner/Authorized Doctor/Limited Pharmacist** · Display the issued prescription safely.

![Patient Prescription Detail](images/md-sher-ali/08-patient-prescription-detail.png)

- **Components:** metadata · role-safe patient/doctor details · medicine table · advice · signature/reference
- **Buttons:** Download PDF, Print (secondary) · View Related Visit (primary)
- **States:** permission denied, PDF failure, corrected/versioned record, loading/error
- **Mobile:** document card, controlled table scrolling
- **API:** `GET /api/prescriptions/:id`, `GET /api/prescriptions/:id/pdf`
- **Rule:** pharmacist receives dispensing-required fields only

---

## 9. Pharmacist Verification and Dispensing
`/pharmacy/prescriptions` · **Pharmacist** · Verify a prescription and record medicine dispensing.

![Pharmacist Verification and Dispensing](images/md-sher-ali/09-pharmacist-verification-and-dispensing.png)

- **Components:** search · validity status · patient confirmation · medicine availability · dispense quantity · stock preview
- **Buttons:** Search, Confirm Dispensing (secondary) · Print Receipt (primary)
- **States:** not found, invalid/unissued, already dispensed, expired/out of stock, concurrent update, success/failure
- **Mobile:** medicine rows become cards, sticky Confirm Dispensing
- **API:** `GET /api/pharmacy/prescriptions/:reference`, `POST /api/prescriptions/:id/dispense`
- **Rule:** dispensing and stock deduction use one transaction; no complete EHR access

---

## Member Completion Checklist

- [ ] Every screen matches the shared colour/typography system
- [ ] All buttons use documented labels and sizes
- [ ] Desktop, tablet, and mobile behaviour implemented
- [ ] Backend RBAC and ownership checks tested
- [ ] Loading, empty, error, success, disabled, permission-denied states implemented
- [ ] Screenshots and implementation notes added to the Wiki
- [ ] Code follows Prettier, ESLint, JSDoc/TSDoc, DRY, KISS, single-responsibility rules



# Appointment Booking & Scheduling and Doctor Duty Roster & Availability
**Mir Mohaiminul Islam**
**Class roll:** 350

Final page-layout designs for the assigned JU_FIX features.

## Shared UI Standard

**Architecture:** Monolithic MVC · React frontend · Node.js/Express backend · REST JSON APIs · one relational DB · JWT auth · backend-enforced RBAC · Routes → Controllers → Services/Models → DB.

**Colours:** Primary teal `#0F766E` (hover `#115E59`) · JU blue `#1E3A8A` · Background `#F8FAFC` · Surface `#FFFFFF` · Text `#0F172A` / `#475569` · Border `#CBD5E1` · Success `#15803D` · Warning `#B45309` · Error `#B91C1C` · Info `#1D4ED8`

**Typography (Roboto):** Page title 32px/700 · Section 24px/700 · Card title 18px/600 · Body 16px/400 · Label 14px/600 · Supporting 14px/400 · Button 15–16px/600 · Table header 13–14px/600 · Chip 12–13px/600

**Layout baseline:** Desktop canvas 1440×900 · Sidebar 240px · Top nav 64px · Page padding 32px · Inputs/buttons 44–48px high, 8px radius · Cards 12px radius, 24px padding · Spacing in multiples of 8px · Mobile touch targets ≥44×44px

**Shared interaction rules:** Every input labeled, required fields marked with inline validation, status shown via text+icon+colour, destructive actions confirmed, every screen covers loading/empty/error/disabled/success/permission-denied states, mobile is single-column, wide tables collapse to cards, sensitive medical data excluded from notifications/logs/public pages.

## Complete Member Overview

<img width="1372" height="1121" alt="02-mir-mohaiminul-islam-ui-overview-board" src="https://github.com/user-attachments/assets/9ade3bf1-0397-4169-9c41-8ab1138fb4af" />

---

## 1. Appointment Search
`/appointments/book` · **Student/Patient** · Select department, date, visit type, and reason.

<img width="1440" height="900" alt="01-appointment-search" src="https://github.com/user-attachments/assets/8917e295-734e-47b2-8b40-5c209dff2674" />


- **Components:** 4-step progress · department/service · date · visit type · reason · eligibility notice
- **Buttons:** Continue (secondary) · Cancel (primary)
- **States:** missing/invalid values, no department, incomplete profile, loading/error
- **Mobile:** stacked controls, full-width Continue
- **API:** `GET /api/departments`, `GET /api/doctors?departmentId=&date=`
- **Rule:** only authenticated, eligible patients may book

---

## 2. Doctor and Slot Selection
`/appointments/book/select-slot` · **Student/Patient** · Choose a doctor and an available slot.

<img width="1440" height="900" alt="02-doctor-and-slot-selection" src="https://github.com/user-attachments/assets/dbcfc166-9471-4fb0-8936-11c6055f2b17" />


- **Components:** doctor filters/cards · date strip · available/disabled slot chips · selected summary
- **Buttons:** Select Doctor, Change Date, Continue (secondary) · Back (primary)
- **States:** no doctor, no slot, slot changed, doctor off duty, loading/error
- **Mobile:** doctor cards first, date chips scroll horizontally
- **API:** `GET /api/doctors/:id/availability?date=`, `GET /api/appointment-slots?doctorId=&date=`
- **Rule:** availability comes from the published roster + current appointments

---

## 3. Review and Confirm
`/appointments/book/review` · **Student/Patient** · Review details and create the booking.

<img width="1440" height="900" alt="03-review-and-confirm" src="https://github.com/user-attachments/assets/9633fc30-dc22-467c-aa05-19553fe8ad3c" />


- **Components:** patient summary · doctor/date/time/chamber · reason · reminder · policy note
- **Buttons:** Back and Edit (secondary) · Confirm Appointment (primary)
- **States:** slot conflict at confirmation, session expired, duplicate submit, saving/failure/success
- **Mobile:** one summary card, sticky Confirm button
- **API:** `POST /api/appointments`
- **Rule:** recheck availability in one transaction/constraint before saving

---

## 4. Appointment Success
`/appointments/:id/success` · **Student/Patient** · Confirm booking and show next actions.
<img width="1440" height="900" alt="04-appointment-success" src="https://github.com/user-attachments/assets/253a726e-fcc2-416d-bac6-17720404d7f9" />


- **Components:** success state · appointment ID/summary · reminder state · calendar action
- **Buttons:** View Appointment, Add to Calendar (secondary) · Return to Dashboard (primary)
- **States:** loaded, notification pending/failed, calendar failure
- **Mobile:** full-width buttons ordered by importance
- **API:** `GET /api/appointments/:id`
- **Rule:** only owner, assigned doctor, and authorized staff can retrieve it

---

## 5. My Appointments
`/appointments` · **Student/Patient** · View, reschedule, or cancel appointments; review history.

<img width="1440" height="900" alt="05-my-appointments" src="https://github.com/user-attachments/assets/34607559-149d-44db-9b62-cae9164cc858" />

- **Components:** status tabs · search/date filter · cards/table · status chip · pagination
- **Buttons:** Book Appointment, View, Reschedule (secondary) · Cancel (primary)
- **States:** empty, cancellation blocked, no reschedule slots, loading/error, status changed
- **Mobile:** rows become cards, actions in a bottom sheet
- **API:** `GET /api/appointments`, `PATCH /api/appointments/:id/reschedule`, `DELETE /api/appointments/:id`
- **Rule:** backend ownership + timing policy decide allowed changes

---

## 6. Patient Doctor Roster
`/doctors/roster` · **Student/Patient** · View published schedules and doctor availability.

<img width="1440" height="900" alt="06-patient-doctor-roster" src="https://github.com/user-attachments/assets/91e0620d-db28-45b2-bdc8-46953100fd88" />


- **Components:** filters · doctor cards/table · Available/In Session/Off Duty/On Leave labels · published shift
- **Buttons:** View Slots, Book Appointment (secondary) · Clear Filters (primary)
- **States:** no roster, on leave, roster updated, no result, loading/error
- **Mobile:** one-column cards, filter drawer
- **API:** `GET /api/rosters/published?departmentId=&date=`
- **Rule:** patients see the published roster only

---

## 7. Doctor Weekly Schedule
`/doctor/schedule` · **Doctor** · Review assigned duty and request leave or shift change.

<img width="1440" height="900" alt="07-doctor-weekly-schedule" src="https://github.com/user-attachments/assets/42ab3e03-cd26-413e-8a2f-8af29fd43d50" />


### Components
- Weekly calendar
- Today marker
- Shift cards
- Upcoming shifts
- Request history

### Buttons
- **Request Leave**
- **Request Shift Change** *(Secondary)*
- **View Shift** *(Primary)*

### States
- No shift assigned
- Pending request
- Approved request
- Rejected request
- Schedule conflict
- Schedule updated
- Loading
- Error

### Mobile
- Horizontal day strip
- Stacked shift cards

---

## 8. Admin Roster Builder
`/admin/rosters` · **Administrator** · Create, validate, save, and publish doctor rosters.

<img width="1440" height="900" alt="08-admin-roster-builder" src="https://github.com/user-attachments/assets/7e00d948-d901-4b0a-bb2f-3af5e1b84dab" />


- **Components:** week/department controls · calendar · shift editor · draft/published state · conflict panel · leave/shift review · change summary
- **Buttons:** Create Shift, Save Draft, Publish Roster (secondary) · Approve/Reject Request (danger)
- **States:** overlap, approved leave, existing appointment impact, concurrent edit, save/publish failure/success
- **Mobile:** day list, full-screen shift editor
- **API:** `GET/POST /api/admin/rosters`, `PUT /api/admin/rosters/:id`, `POST /api/admin/rosters/:id/publish`, `PATCH /api/admin/roster-requests/:id`
- **Rule:** admin actions require RBAC and audit logging

---

## Member Completion Checklist

- [ ] Every screen matches the shared colour/typography system
- [ ] All buttons use documented labels and sizes
- [ ] Desktop, tablet, and mobile behaviour implemented
- [ ] Backend RBAC and ownership checks tested
- [ ] Loading, empty, error, success, disabled, permission-denied states implemented
- [ ] Screenshots and implementation notes added to the Wiki
- [ ] Code follows Prettier, ESLint, JSDoc/TSDoc, DRY, KISS, single-responsibility rules

# Amlan Dutta Rahul — UI Interface Designs

## Assigned Features

- Admin Dashboard and Reporting
- Medicine Inventory and Pharmacy Stock Management

---

## 1. Admin Dashboard

`/admin/dashboard` · Administrator · Monitor the overall operational status of JU Medical Centre.

**Admin Dashboard**

Components: KPI cards · date range · operational trends · doctor workload · medicine/stock overview · complaints/emergencies · recent activity  
Buttons: Generate Report · Export Summary · View Details · Review Urgent Items  
States: partial widget failure, no data, loading, unauthorized metric, export failure  
Mobile: two-column then one-column KPI cards; complex charts become accessible cards  
API: `GET /api/admin/dashboard?from=&to=`  
Rule: display only necessary aggregated data and avoid patient-level clinical content

<img width="1440" height="900" alt="01-admin-dashboard" src="images/amlan-dutta-rahul/01-admin-dashboard.png" />

---

## 2. Report Builder

`/admin/reports` · Administrator · Build filtered operational reports.

**Report Builder**

Components: report type · date range · department/status · optional doctor/medicine filters · preview/export · recent reports  
Buttons: Generate Report · Preview · Export PDF · Export Spreadsheet  
States: invalid range, no records, generating, export failure, ready  
Mobile: one-column filters with a separate report preview  
API: `POST /api/admin/reports` · `GET /api/admin/reports/:id` · `GET /api/admin/reports/:id/download?format=`  
Rule: backend validates filters and data scope

<img width="1440" height="900" alt="02-report-builder" src="images/amlan-dutta-rahul/02-report-builder.png" />

---

## 3. Report Detail

`/admin/reports/:id` · Administrator · Review report summaries, records, and export information.

**Report Detail**

Components: metadata · summary cards · searchable/sortable table · pagination · export status  
Buttons: Export PDF · Export Spreadsheet · Duplicate Report · Back  
States: generating, failed/retry, expired file, empty, ready  
Mobile: summary cards first; table rows become cards  
API: `GET /api/admin/reports/:id` · `POST /api/admin/reports/:id/regenerate`  
Rule: minimize identifiable clinical data in operational reports

<img width="1440" height="900" alt="03-report-detail" src="images/amlan-dutta-rahul/03-report-detail.png" />

---

## 4. Inventory Dashboard and List

`/pharmacy/inventory` · Pharmacist/Administrator · Search medicines and monitor pharmacy stock.

**Inventory Dashboard and List**

Components: KPI cards · search/filter/sort · inventory table/cards · status labels · pagination · export  
Buttons: Add Medicine · Edit · View Transactions · Adjust Stock · Export  
States: empty, no search result, expired/out of stock, loading/error, export failure  
Mobile: two-column KPI cards; medicine rows become cards  
API: `GET /api/medicines` · `GET /api/inventory/summary`  
Rule: expired medicines remain blocked regardless of the UI

<img width="1440" height="900" alt="04-inventory-dashboard-and-list" src="images/amlan-dutta-rahul/04-inventory-dashboard-and-list.png" />

---

## 5. Add or Edit Medicine

`/pharmacy/inventory/new` · Pharmacist/Administrator · Create or update medicine and batch information.

**Add or Edit Medicine**

Components: medicine details · batch · quantity/unit · threshold · expiry · storage note · duplicate warning  
Buttons: Save Medicine · Save and Add Another · Cancel  
States: invalid/missing fields, duplicate batch, past expiry, negative quantity, saving/success/failure  
Mobile: one-column full-screen form with sticky Save button  
API: `POST /api/medicines` · `PUT /api/medicines/:id`  
Rule: backend validates all fields and audits changes

<img width="1440" height="900" alt="05-add-or-edit-medicine" src="images/amlan-dutta-rahul/05-add-or-edit-medicine.png" />

---

## 6. Stock Adjustment and History

`/pharmacy/inventory/:id/transactions` · Pharmacist/Administrator · Adjust stock quantities and review transaction history.

**Stock Adjustment and History**

Components: medicine summary · current quantity · filters · immutable transactions · adjustment modal  
Buttons: Adjust Stock · Export Transactions · Back  
States: negative-result prevention, concurrent change, no history, loading/export failure  
Mobile: transaction history cards with a full-screen adjustment sheet  
API: `GET /api/medicines/:id/transactions` · `POST /api/medicines/:id/adjustments`  
Rule: every adjustment requires identity, reason, timestamp, and an audit record

<img width="1440" height="900" alt="06-stock-adjustment-and-history" src="images/amlan-dutta-rahul/06-stock-adjustment-and-history.png" />

---

## 7. Low-Stock and Expiry Alerts

`/pharmacy/inventory/alerts` · Pharmacist/Administrator · Prioritize low-stock, expired, and near-expiry medicine actions.

**Low-Stock and Expiry Alerts**

Components: alert tabs · severity · days to expiry · review status · urgency sorting  
Buttons: Adjust Stock · Mark Reviewed · View Medicine · Export  
States: no alerts, new alert, review failure, expired locked, loading/error  
Mobile: urgency-sorted alert cards  
API: `GET /api/inventory/alerts` · `PATCH /api/inventory/alerts/:id/review`  
Rule: reviewing an alert never makes expired stock dispensable

<img width="1440" height="900" alt="07-low-stock-and-expiry-alerts" src="images/amlan-dutta-rahul/07-low-stock-and-expiry-alerts.png" />

---

## 8. Pharmacy Report

`/pharmacy/reports` · Pharmacist/Administrator · Generate reports on pharmacy stock, usage, dispensing, and expiry.

**Pharmacy Report**

Components: report filters · summary cards · preview table · export  
Buttons: Generate · Export PDF · Export Spreadsheet  
States: invalid range, no data, generating, export failure, complete  
Mobile: stacked filters with the report preview below  
API: `POST /api/pharmacy/reports` · `GET /api/pharmacy/reports/:id`  
Rule: do not expose unnecessary patient clinical details

<img width="1440" height="900" alt="08-pharmacy-report" src="images/amlan-dutta-rahul/08-pharmacy-report.png" />



# Feature 1 (Ziad): Walk-In Queue / Token System 

## Overview

The Walk-In Queue / Token System enables patients to join consultation queues without prior appointments while providing real-time queue tracking and management for patients, doctors, and administrators.

---

## 1. Walk-In Check-In

### Description

Allows patients to register for a walk-in consultation by selecting a department and joining the active queue.

### UI Preview

<img width="1440" height="900" alt="01-walk-in-check-in" src="https://github.com/user-attachments/assets/11384630-f7f2-4e22-a871-64c7e49aab53" />

### Key Functionalities

1. Select a department or service.
2. Display current queue availability.
3. Prevent duplicate active tokens.
4. Validate patient eligibility.
5. Generate a queue token.

---

## 2. Patient Token Status

### Description

Displays the patient's current queue status after a token has been issued.

### UI Preview


<img width="1440" height="900" alt="02-patient-token-status" src="https://github.com/user-attachments/assets/76f28612-2363-471e-a8b3-de6137ab4e7b" />

### Key Functionalities

1. Display assigned token number.
2. Show currently serving patient.
3. Display estimated waiting time.
4. Track consultation progress.
5. Allow patients to leave the queue.

---

## 3. Doctor Queue Console

### Description

Provides doctors with controls to manage and operate their consultation queue.

### UI Preview

![Doctor Queue Console](images/ziad-muhammad-tahzeeb-rahman/03-doctor-queue-console.png)

### Key Functionalities

1. View all waiting patients.
2. Call the next patient.
3. Start and complete consultations.
4. Mark patients as no-show.
5. Pause or resume the queue.

---

## 4. Admin Queue Monitor

### Description

Allows administrators to monitor all active queues and manage queue operations.

### UI Preview

![Admin Queue Monitor](images/ziad-muhammad-tahzeeb-rahman/04-admin-queue-monitor.png)

### Key Functionalities

1. Monitor department queues.
2. View queue statistics.
3. Pause or resume queues.
4. Reassign queue operations.
5. Record administrative interventions.

---

# Feature 2 (Ziad): Electronic Health Records (EHR)

## Overview

The Electronic Health Records module provides secure management of patient medical records with role-based access for patients, doctors, and administrators.

---

## 1. Patient EHR Timeline

### Description

Allows patients to securely access and review their personal medical history.

### UI Preview

![Patient EHR Timeline](images/ziad-muhammad-tahzeeb-rahman/05-patient-ehr-timeline.png)

### Key Functionalities

1. View medical history chronologically.
2. Filter records by date or visit type.
3. Access prescriptions.
4. Download permitted medical records.
5. View consultation summaries.

---

## 2. Doctor EHR Detail

### Description

Provides doctors with comprehensive patient medical records during consultation.

### UI Preview

![Doctor EHR Detail](images/ziad-muhammad-tahzeeb-rahman/06-doctor-ehr-detail.png)

### Key Functionalities

1. Review patient summary.
2. View allergies and medications.
3. Access previous consultations.
4. Review laboratory reports.
5. View version history.

---

## 3. Add Clinical Record

### Description

Allows doctors to create and update patient consultation records.

### UI Preview

![Add Clinical Record](images/ziad-muhammad-tahzeeb-rahman/07-add-clinical-record.png)

### Key Functionalities

1. Record symptoms and diagnosis.
2. Document treatment plans.
3. Upload supporting medical reports.
4. Save consultation drafts.
5. Finalize patient records.

---

## 4. EHR Version & Access History

### Description

Maintains a complete audit trail of medical record revisions and access history.

### UI Preview

![EHR Version & Access History](images/ziad-muhammad-tahzeeb-rahman/08-ehr-version-and-access-history.png)

### Key Functionalities

1. View previous record versions.
2. Compare historical revisions.
3. Review access logs.
4. Export audit metadata.
5. Maintain record accountability.
---

# Feature 1 (Shadman): Medical Certificate & Sick Leave Request

## Overview

The Medical Certificate & Sick Leave Request module allows students to request medical certificates or sick leave documents, track request progress, and verify issued certificates through a secure workflow involving patients, doctors, and administrators.

---

## 1. Certificate / Sick Leave Request

### Description

Allows patients to submit a medical certificate or sick leave request for an eligible consultation.

### UI Preview

![Certificate Request](images/shadman-rahman/01-certificate-sick-leave-request.png)

### Key Functionalities

1. Select an eligible consultation.
2. Choose request type.
3. Specify leave duration and reason.
4. Attach supporting documents.
5. Submit or save the request as a draft.

---

## 2. My Certificate Requests

### Description

Enables patients to monitor submitted certificate requests and download approved documents.

### UI Preview

![My Certificate Requests](images/shadman-rahman/02-my-certificate-requests.png)

### Key Functionalities

1. View all submitted requests.
2. Track approval status.
3. View doctor's remarks.
4. Open request details.
5. Download approved certificates.

---

## 3. Doctor Certificate Review

### Description

Allows doctors to review, approve, or reject certificate and sick leave requests.

### UI Preview

![Doctor Certificate Review](images/shadman-rahman/03-doctor-certificate-review.png)

### Key Functionalities

1. Review pending requests.
2. View consultation details.
3. Approve and digitally sign certificates.
4. Reject requests with remarks.
5. Request additional clarification if required.

---

## 4. Public Certificate Verification

### Description

Allows authorized users to verify the authenticity of issued medical certificates without exposing confidential medical information.

### UI Preview

![Public Certificate Verification](images/shadman-rahman/04-public-certificate-verification.png)

### Key Functionalities

1. Verify certificates using a reference ID.
2. Display verification status.
3. Show issuing doctor's information.
4. Display certificate issue date.
5. Protect confidential medical records.

---

# Feature 2 (Shadman): Emergency Request & Ambulance Coordination

## Overview

The Emergency Request & Ambulance Coordination module enables users to submit emergency assistance requests while allowing responders to manage dispatch operations and monitor emergency progress in real time.

---

## 1. Emergency Request

### Description

Allows users to quickly submit an emergency assistance request with essential details.

### UI Preview

![Emergency Request](images/shadman-rahman/05-emergency-request.png)

### Key Functionalities

1. Submit emergency location.
2. Specify emergency type.
3. Provide emergency contact information.
4. Include optional notes.
5. Request immediate assistance.

---

## 2. Emergency Confirmation

### Description

Confirms emergency details before the request is submitted to prevent accidental activation.

### UI Preview

![Emergency Confirmation](images/shadman-rahman/06-emergency-confirmation.png)

### Key Functionalities

1. Review submitted information.
2. Display privacy notice.
3. Return to edit information.
4. Confirm emergency request.
5. Prevent duplicate submissions.

---

## 3. Live Emergency Status

### Description

Provides real-time updates on the progress of an emergency request.

### UI Preview

![Live Emergency Status](images/shadman-rahman/07-live-emergency-status.png)

### Key Functionalities

1. View emergency request status.
2. Track response progress.
3. Display timestamps.
4. View assigned responder information.
5. Contact emergency support if required.

---

## 4. Dispatcher / Admin Console

### Description

Provides emergency coordinators with tools to manage, prioritize, and dispatch emergency requests.

### UI Preview

![Dispatcher Console](images/shadman-rahman/08-dispatcher-admin-console.png)

### Key Functionalities

1. View active emergency requests.
2. Prioritize critical incidents.
3. Assign emergency responders.
4. Update emergency status.
5. Record operational notes.

---

## 5. Emergency History

### Description

Maintains a historical record of completed emergency requests for reporting and analysis.

### UI Preview

![Emergency History](images/shadman-rahman/09-emergency-history.png)

### Key Functionalities

1. Browse completed emergency requests.
2. Filter historical records.
3. Review response timelines.
4. View responder information.
5. Export authorized summaries.
