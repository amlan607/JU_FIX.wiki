# Md Sher Ali — Product UI Design

**Class roll:** 364  
**Assigned feature 1:** Feedback and Complaint Management  
**Assigned feature 2:** Digital Prescription Management

This page presents the completed JU_FIX interface layouts for the two assigned features. The designs follow the shared **Monolithic MVC architecture**, React frontend, Node.js and Express backend, REST APIs, relational database, JWT authentication, and backend Role-Based Access Control.

## Shared UI Standard

| Item | Specification |
|---|---|
| Desktop canvas | `1440 × 900 px` |
| Sidebar / top bar | `240 px / 64 px` |
| Page padding | `32 px` desktop, `16 px` mobile |
| Font | Roboto |
| Page / section / card title | `32 / 24 / 18 px`, bold |
| Body / field label | `16 / 14 px` |
| Input / primary button | `48 px` high |
| Secondary button | `44 px` high |
| Card radius / padding | `12 px / 24 px` |
| Primary colour | `#0F766E` |
| Background / surface | `#F8FAFC / #FFFFFF` |
| Success / warning / error | `#15803D / #B45309 / #B91C1C` |

Every page includes visible labels, inline validation, loading, empty, error, success, disabled, and permission-denied states. Mobile layouts use one column and minimum `44 × 44 px` touch targets.

## Complete UI Overview

![Md Sher Ali complete UI overview](images/06-md-sher-ali-ui-overview-board.png)

*Figure 1: Complete page-layout board for the assigned features.*

---

# Feature 1 — Feedback and Complaint Management

## 1. Submit Feedback or Complaint

![Submit Feedback or Complaint](images/md-sher-ali/01-submit-feedback-or-complaint.png)

| Item | Details |
|---|---|
| Route | `/feedback/new` |
| Role | Student/Patient |
| Purpose | Submit structured feedback or a complaint |
| Main components | Type, category, subject, description, rating, attachment, privacy option |
| Buttons | **Save Draft**, **Submit**, **Cancel** |
| Key states | Invalid input, attachment error, draft saved, submission success/failure |
| API | `POST /api/feedback` |
| Security | Associate the authenticated owner and validate content/attachments |

**Mobile:** One-column form with a sticky **Submit** button.

## 2. My Feedback and Complaints

![My Feedback and Complaints](images/md-sher-ali/02-my-feedback-and-complaints.png)

| Item | Details |
|---|---|
| Route | `/feedback` |
| Role | Student/Patient |
| Purpose | Track personal submissions and responses |
| Main components | Status tabs, search, reference, category, date, latest response |
| Buttons | **New Submission**, **View Detail**, **Add Reply** |
| Key states | Empty, under review, resolved, closed, loading/error |
| API | `GET /api/feedback/me` |
| Security | Owner-only list |

**Mobile:** Table rows become labelled cards.

## 3. Feedback / Complaint Detail

![Feedback or Complaint Detail](images/md-sher-ali/03-feedback-complaint-detail.png)

| Item | Details |
|---|---|
| Route | `/feedback/:id` |
| Roles | Owner; authorized administrator |
| Purpose | Show the submission, attachment, replies, and status history |
| Main components | Reference, status, original content, conversation, timeline, assigned office |
| Buttons | **Add Reply**, **Download Attachment**, **Close Conversation** |
| Key states | Restricted content, reply failure, closed item, unavailable attachment |
| API | `GET /api/feedback/:id`, `POST /api/feedback/:id/replies` |
| Security | Owner/admin authorization and safe attachment delivery |

**Mobile:** Conversation and timeline are stacked vertically.

## 4. Admin Feedback Management

![Admin Feedback Management](images/md-sher-ali/04-admin-feedback-management.png)

| Item | Details |
|---|---|
| Route | `/admin/feedback` |
| Role | Administrator |
| Purpose | Search, assign, respond, moderate, and close submissions |
| Main components | Filters, priority, status, assignee, detail drawer, response, internal note, audit |
| Buttons | **Assign**, **Respond**, **Change Status**, **Moderate**, **Close** |
| Key states | No results, concurrent update, failed response, restricted attachment |
| APIs | `GET /api/admin/feedback`, `PATCH /api/admin/feedback/:id`, reply/moderation endpoints |
| Security | Every assignment, moderation, and status change requires a reason and audit record |

**Mobile:** The list appears first; details open as a full-screen page.

---

# Feature 2 — Digital Prescription Management

## 5. Doctor Prescription Editor

![Doctor Prescription Editor](images/md-sher-ali/05-doctor-prescription-editor.png)

| Item | Details |
|---|---|
| Route | `/doctor/consultations/:consultationId/prescription` |
| Role | Authorized Doctor |
| Purpose | Create a prescription linked to a valid consultation |
| Main components | Patient context, allergy warning, diagnosis, medicine rows, advice, follow-up |
| Buttons | **Add Medicine**, **Save Draft**, **Preview**, **Issue Prescription** |
| Key states | Missing dosage, allergy warning, duplicate medicine, invalid consultation |
| APIs | Consultation lookup and prescription create/update/issue endpoints |
| Security | Only an authorized doctor; server validates the consultation and patient relationship |

**Mobile:** Medicine rows become cards and action buttons remain sticky.

## 6. Prescription Preview and Issue

![Prescription Preview and Issue](images/md-sher-ali/06-prescription-preview-and-issue.png)

| Item | Details |
|---|---|
| Route | `/doctor/prescriptions/:id/preview` |
| Role | Authorized Doctor |
| Purpose | Review the final prescription before issuing |
| Main components | Patient/doctor data, diagnosis, medicine table, advice, signature declaration |
| Buttons | **Back to Edit**, **Issue Prescription** |
| Key states | Incomplete draft, invalid consultation, issuing, duplicate issue, success |
| APIs | `GET /api/prescriptions/:id`, `POST /api/prescriptions/:id/issue` |
| Security | Issued prescriptions are immutable or versioned; duplicate issue is blocked |

**Mobile:** The document remains readable with a full-width issue action.

## 7. Patient Prescription List

![Patient Prescription List](images/md-sher-ali/07-patient-prescription-list.png)

| Item | Details |
|---|---|
| Route | `/prescriptions` |
| Role | Student/Patient |
| Purpose | View personal issued prescriptions |
| Main components | Search, date/status filters, prescription cards, safe summary |
| Buttons | **View**, **Download PDF**, **View Related Visit** |
| Key states | Empty, loading/error, download failure, corrected/versioned status |
| API | `GET /api/prescriptions/me` |
| Security | Owner-only access |

**Mobile:** One-column prescription cards.

## 8. Patient Prescription Detail

![Patient Prescription Detail](images/md-sher-ali/08-patient-prescription-detail.png)

| Item | Details |
|---|---|
| Route | `/prescriptions/:id` |
| Roles | Patient owner; authorized doctor; pharmacist with limited scope |
| Purpose | Display a safe printable prescription |
| Main components | Metadata, role-safe patient/doctor data, medicines, advice, signature |
| Buttons | **Download PDF**, **Print**, **View Related Visit** |
| Key states | Permission denied, PDF failure, corrected/versioned record |
| APIs | Prescription detail and PDF endpoints |
| Security | Pharmacists receive only information required for dispensing |

**Mobile:** Use a document card and controlled horizontal scrolling only for the medicine table.

## 9. Pharmacist Verification and Dispensing

![Pharmacist Verification and Dispensing](images/md-sher-ali/09-pharmacist-verification-and-dispensing.png)

| Item | Details |
|---|---|
| Route | `/pharmacy/prescriptions` |
| Role | Pharmacist |
| Purpose | Verify an issued prescription and record medicine distribution |
| Main components | Search, validity status, patient confirmation, availability, quantity, stock preview |
| Buttons | **Search**, **Confirm Dispensing**, **Print Receipt** |
| Key states | Not found, invalid/unissued, already dispensed, expired/out of stock, concurrent update |
| APIs | Prescription verification and dispensing endpoints |
| Security | Dispensing and stock deduction use one transaction; no complete EHR access |

**Mobile:** Medicine rows become cards with a sticky **Confirm Dispensing** action.

---

## MVC Responsibility Summary

| Layer | Responsibility |
|---|---|
| View | Patient, doctor, pharmacist, and administrator interfaces |
| Controller | Validate requests and enforce role/ownership |
| Service | Complaint workflow, moderation, prescription issue, PDF, and dispensing |
| Model | Feedback, replies, attachments, prescriptions, versions, and dispensing records |
| Middleware | JWT, RBAC, ownership, and audit context |

## Completion Checklist

- [ ] All nine UI pages match the shared colours, spacing, and typography.
- [ ] Buttons use the documented wording and dimensions.
- [ ] Mobile and desktop layouts are implemented.
- [ ] RBAC and ownership checks are enforced by the backend.
- [ ] Loading, empty, error, success, and disabled states are implemented.
- [ ] Screenshots and Markdown are updated together after UI changes.
