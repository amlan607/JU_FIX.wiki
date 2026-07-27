# Md Sher Ali — Complete Product UI Design

 
**Assigned feature 1:** Feedback and Complaint Management  
**Assigned feature 2:** Digital Prescription Management

This page presents the final page-layout designs and detailed visual specifications for the assigned JU_FIX features.

## Shared Product UI Standard

All screens use the same JU_FIX visual and engineering rules.

### Architecture

- Monolithic MVC application
- React.js frontend
- Node.js and Express.js backend
- RESTful JSON APIs
- One relational database
- JWT authentication
- Backend-enforced Role-Based Access Control
- Routes → Controllers → Services/Models → Database
- Markdown and MkDocs documentation

### Colour Palette

| Purpose | Value |
|---|---|
| Primary teal | `#0F766E` |
| Primary hover | `#115E59` |
| Deep JU blue | `#1E3A8A` |
| Page background | `#F8FAFC` |
| Surface/card | `#FFFFFF` |
| Main text | `#0F172A` |
| Secondary text | `#475569` |
| Border | `#CBD5E1` |
| Success | `#15803D` |
| Warning | `#B45309` |
| Error | `#B91C1C` |
| Information | `#1D4ED8` |

### Typography

Use **Roboto** consistently.

| Text | Specification |
|---|---|
| Page title | `32 px / 700` |
| Section title | `24 px / 700` |
| Card title | `18 px / 600` |
| Body | `16 px / 400` |
| Field label | `14 px / 600` |
| Supporting text | `14 px / 400` |
| Button label | `15–16 px / 600` |
| Table header | `13–14 px / 600` |
| Status chip | `12–13 px / 600` |

### Shared Interaction Rules

- Every input has a visible label.
- Required fields use an asterisk and inline validation.
- Status uses text, icon, and colour.
- Destructive actions require confirmation.
- Every screen includes loading, empty, error, disabled, success, and permission-denied states.
- Mobile screens use one column.
- Wide tables become labelled cards or controlled horizontal scrolling.
- Touch targets are at least `44 × 44 px`.
- Sensitive medical data is excluded from ordinary notifications, logs, and public pages.


## Complete Member Overview

![Md Sher Ali complete UI overview](../images/06-md-sher-ali-ui-overview-board.png)

*Figure: Complete UI page-layout board for Md Sher Ali.*

## 1. Submit Feedback or Complaint

**Route:** `/feedback/new`  
**Primary roles:** Student/Patient  
**Purpose:** Submit structured feedback or complaint.

![Submit Feedback or Complaint](../images/md-sher-ali/01-submit-feedback-or-complaint.png)

*Figure 1: Final desktop layout for Submit Feedback or Complaint.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Type
- Category
- Subject
- Description
- Optional rating/attachment
- Privacy option if policy permits
- Moderation note

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Save Draft**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Submit**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Cancel**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Missing/invalid
- Length validation
- Unsupported attachment
- Draft/success/failure

### Mobile Behaviour

One-column form and sticky Submit.

### Suggested API Interaction

```text
POST /api/feedback
```

### Security and Business Rules

Associate authenticated owner; validate content and attachments.

---

## 2. My Feedback and Complaints

**Route:** `/feedback`  
**Primary roles:** Student/Patient  
**Purpose:** Track submissions and responses.

![My Feedback and Complaints](../images/md-sher-ali/02-my-feedback-and-complaints.png)

*Figure 2: Final desktop layout for My Feedback and Complaints.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Status tabs
- Reference
- Category/date/status
- Latest response
- Search/filter

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****New Submission**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****View Detail**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Add Reply if permitted**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Empty
- Under review
- Resolved/closed
- Loading/error
- Updated

### Mobile Behaviour

Rows become cards.

### Suggested API Interaction

```text
GET /api/feedback/me
```

### Security and Business Rules

Owner-only list.

---

## 3. Feedback / Complaint Detail

**Route:** `/feedback/:id`  
**Primary roles:** Owner; authorized administrator  
**Purpose:** Show content, replies, attachments, and status history.

![Feedback / Complaint Detail](../images/md-sher-ali/03-feedback-complaint-detail.png)

*Figure 3: Final desktop layout for Feedback / Complaint Detail.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Reference/status
- Original content
- Safe attachment
- Conversation
- Timeline
- Assigned office if policy allows

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Add Reply**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Download Attachment**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Close Conversation if permitted**** | Danger | 48 px | `15–16 px / 600` | Error red `#B91C1C` |

### Required States

- Restricted/removed
- Reply failure
- Closed
- Attachment unavailable
- Loading/error

### Mobile Behaviour

Stack messages vertically.

### Suggested API Interaction

```text
GET /api/feedback/:id
POST /api/feedback/:id/replies
```

### Security and Business Rules

Owner/admin authorization and safe attachment delivery required.

---

## 4. Admin Feedback Management

**Route:** `/admin/feedback`  
**Primary roles:** Administrator  
**Purpose:** Search, assign, respond, moderate, and close items.

![Admin Feedback Management](../images/md-sher-ali/04-admin-feedback-management.png)

*Figure 4: Final desktop layout for Admin Feedback Management.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Search/filters
- Priority/status/assignee
- Table/cards
- Detail drawer
- Public response
- Internal note
- Moderation
- Audit

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Assign**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Respond**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Change Status**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Moderate**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Close**** | Danger | 48 px | `15–16 px / 600` | Error red `#B91C1C` |

### Required States

- No result
- Concurrent update
- Response failure
- Abusive content
- Restricted attachment
- Loading/error

### Mobile Behaviour

List first; detail full screen.

### Suggested API Interaction

```text
GET /api/admin/feedback
PATCH /api/admin/feedback/:id
POST /api/admin/feedback/:id/replies
POST /api/admin/feedback/:id/moderate
```

### Security and Business Rules

Every assignment/moderation/status change needs reason and audit.

---

## 5. Doctor Prescription Editor

**Route:** `/doctor/consultations/:consultationId/prescription`  
**Primary roles:** Authorized Doctor  
**Purpose:** Create a prescription linked to a valid consultation.

![Doctor Prescription Editor](../images/md-sher-ali/05-doctor-prescription-editor.png)

*Figure 5: Final desktop layout for Doctor Prescription Editor.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Patient/consultation context
- Allergy warning
- Diagnosis
- Repeating medicine rows
- Advice/follow-up
- Unsaved warning

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Add Medicine**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Save Draft**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Preview**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Issue Prescription**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Missing dosage
- Allergy warning
- Duplicate medicine
- Invalid consultation
- Draft/success/failure

### Mobile Behaviour

Medicine rows become cards; sticky actions.

### Suggested API Interaction

```text
GET /api/consultations/:id
POST /api/prescriptions
PUT /api/prescriptions/:id
POST /api/prescriptions/:id/issue
```

### Security and Business Rules

Only authorized doctor; server validates consultation/patient relationship.

---

## 6. Prescription Preview and Issue

**Route:** `/doctor/prescriptions/:id/preview`  
**Primary roles:** Authorized Doctor  
**Purpose:** Review the final document before issue.

![Prescription Preview and Issue](../images/md-sher-ali/06-prescription-preview-and-issue.png)

*Figure 6: Final desktop layout for Prescription Preview and Issue.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Document preview
- Patient/doctor
- Diagnosis
- Medicine table
- Advice
- Signature declaration

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Back to Edit**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Issue Prescription**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Incomplete
- Invalid consultation
- Issuing
- Duplicate issue
- Success

### Mobile Behaviour

Readable document and full-width final action.

### Suggested API Interaction

```text
GET /api/prescriptions/:id
POST /api/prescriptions/:id/issue
```

### Security and Business Rules

Issued record is immutable or versioned; use idempotency.

---

## 7. Patient Prescription List

**Route:** `/prescriptions`  
**Primary roles:** Student/Patient  
**Purpose:** View own issued prescriptions.

![Patient Prescription List](../images/md-sher-ali/07-patient-prescription-list.png)

*Figure 7: Final desktop layout for Patient Prescription List.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Filters
- Prescription cards
- Number/date/doctor/status
- Safe summary
- Pagination

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****View**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Download PDF**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****View Related Visit**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Empty
- Download failure
- Loading/error
- Corrected/versioned status

### Mobile Behaviour

One-column cards.

### Suggested API Interaction

```text
GET /api/prescriptions/me
```

### Security and Business Rules

Owner-only access.

---

## 8. Patient Prescription Detail

**Route:** `/prescriptions/:id`  
**Primary roles:** Patient owner; authorized doctor; pharmacist limited view  
**Purpose:** Display the issued prescription safely.

![Patient Prescription Detail](../images/md-sher-ali/08-patient-prescription-detail.png)

*Figure 8: Final desktop layout for Patient Prescription Detail.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Metadata
- Role-safe patient/doctor info
- Medicine table
- Advice
- Signature/reference
- Download/print

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Download PDF**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Print**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****View Related Visit**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Denied
- PDF failure
- Corrected/versioned
- Loading/error

### Mobile Behaviour

Document card; controlled horizontal table if needed.

### Suggested API Interaction

```text
GET /api/prescriptions/:id
GET /api/prescriptions/:id/pdf
```

### Security and Business Rules

Pharmacist receives dispensing-required fields only.

---

## 9. Pharmacist Verification and Dispensing

**Route:** `/pharmacy/prescriptions`  
**Primary roles:** Pharmacist  
**Purpose:** Verify issued prescription and record medicine distribution.

![Pharmacist Verification and Dispensing](../images/md-sher-ali/09-pharmacist-verification-and-dispensing.png)

*Figure 9: Final desktop layout for Pharmacist Verification and Dispensing.*

### Exact Layout and Typography

| UI element | Exact specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar | `240 px` wide |
| Top navigation | `64 px` high |
| Page padding | `32 px` from the content edge |
| Page title | `32 px / 700` |
| Purpose/supporting text | `14 px / 400` |
| Card title | `18 px / 600` |
| Field label | `14 px / 600` |
| Body/input text | `16 px / 400` |
| Supporting/error text | `12–14 px / 400–600` |
| Input/select | `48 px` high, `8 px` radius |
| Text area | `96–120 px` high |
| Primary button | `48 px` high, `8 px` radius |
| Secondary button | `44 px` high, `8 px` radius |
| Status chip | `28–32 px` high |
| Table row | Minimum `52 px` |
| Card | `12 px` radius and `24 px` padding |
| Spacing | Multiples of `8 px` |
| Mobile touch target | Minimum `44 × 44 px` |

### Components

- Search
- Verification status
- Minimum patient identifier
- Medicine availability
- Dispense quantity
- Expired/out-of-stock warning
- Stock preview

### Button Wording and Styling

| Button label | Type | Height | Font | Visual treatment |
|---|---|---:|---|---|
| ****Search**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Confirm Dispensing**** | Secondary | 44 px | `15–16 px / 600` | White with teal/border |
| ****Print Receipt if supported**** | Primary | 48 px | `15–16 px / 600` | Primary teal `#0F766E` |

### Required States

- Not found
- Unissued/invalid
- Already dispensed
- Out of stock/expired
- Concurrent stock change
- Success/failure

### Mobile Behaviour

Medicine rows become cards; sticky confirmation.

### Suggested API Interaction

```text
GET /api/pharmacy/prescriptions/:reference
POST /api/prescriptions/:id/dispense
```

### Security and Business Rules

Dispensing and stock deduction use one transaction; no complete EHR access.

---

## Member Completion Checklist

- [ ] Every screen matches the shared JU_FIX colour and typography system.
- [ ] All buttons use the documented labels and sizes.
- [ ] Desktop, tablet, and mobile behaviour is implemented.
- [ ] Backend RBAC and ownership checks are tested.
- [ ] Loading, empty, error, success, disabled, and permission-denied states are implemented.
- [ ] Screenshots and implementation notes are added to the Wiki.
- [ ] Code follows Prettier, ESLint, JSDoc/TSDoc, DRY, KISS, and single-responsibility rules.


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
- **Components:** weekly calendar · today marker · shift cards · upcoming shifts · request history
- **Buttons:** Request Leave, Request Shift Change (secondary) · View Shift (primary)
- **States:** no shift, pending/approved/rejected request, conflict, schedule changed, loading/error
- **Mobile:** day strip, stacked shift cards
- **API:** `GET /api/doctor/roster`, `POST /api/doctor/leave-requests`, `POST /api/doctor/shift-change-requests`
- **Rule:** doctors request changes; only authorized admins publish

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

![Admin Dashboard](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/01-admin-dashboard.png)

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

![Report Builder](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/02-report-builder.png)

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

![Report Detail](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/03-report-detail.png)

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

![Inventory Dashboard and List](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/04-inventory-dashboard-and-list.png)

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

![Add or Edit Medicine](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/05-add-or-edit-medicine.png)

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

![Stock Adjustment and History](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/06-stock-adjustment-and-history.png)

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

![Low-Stock and Expiry Alerts](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/07-low-stock-and-expiry-alerts.png)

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

![Pharmacy Report](https://raw.githubusercontent.com/amlan607/JU_FIX.wiki/master/images/amlan-dutta-rahul/08-pharmacy-report.png)
