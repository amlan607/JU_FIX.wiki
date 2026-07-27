# Md Sher Ali — Complete Product UI Design

**Class roll:** 364  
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