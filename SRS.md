## Functional Requirements

### FR-A: Accounts & Authentication

| ID | Requirement | Priority |
|---|---|---|
| FR-A1 | The system shall allow users to register with full name, university ID, password, and at least one of email or Bangladeshi phone number. | M |
| FR-A2 | The system shall verify accounts via email link or SMS OTP before activation. | M (Email) / S (SMS) |
| FR-A3 | The system shall enforce password strength (min. 8 characters, uppercase, lowercase, digit, special character) and store only bcrypt-hashed passwords. | M |
| FR-A4 | The system shall authenticate users via university ID/email and password, then issue a JWT session token. | M |
| FR-A5 | The system shall provide password reset functionality via the verified contact method. | M |
| FR-A6 | The system shall lock or throttle accounts after five consecutive failed login attempts. | M |
| FR-A7 | The system shall support five user roles: Student, Faculty/Staff, Doctor, Pharmacist, and Admin, with role-based routing after login. | M |
| FR-A8 | Users shall be able to view and edit their profile (name, photo, department/designation, contact details). | M |
| FR-A9 | Users shall be able to log out, invalidating the current session. | M |

### FR-B: Doctor Duty Roster & Availability

| ID | Requirement | Priority |
|---|---|---|
| FR-B1 | Admin shall create and publish doctor duty rosters (shift date, time, department/specialization). | M |
| FR-B2 | Doctors shall view their duty schedule and request leave or shift changes. | M |
| FR-B3 | The system shall display real-time doctor availability status (Available, In Session, Off Duty). | M |
| FR-B4 | Admin shall approve or reject doctor leave/shift-change requests. | M |
| FR-B5 | The system shall automatically update doctor availability when a duty shift starts or ends. | S |

### FR-C: Appointment Booking & Token System

| ID | Requirement | Priority |
|---|---|---|
| FR-C1 | Students/Faculty/Staff shall book appointments by selecting a doctor, date, time slot, and reason for visit. | M |
| FR-C2 | The system shall prevent double-booking of the same doctor for the same time slot. | M |
| FR-C3 | Patients shall reschedule or cancel an appointment before it is confirmed by the doctor. | M |
| FR-C4 | The system shall generate a digital token number upon patient check-in. | M |
| FR-C5 | Patients shall view their live token position and estimated waiting time. | M |
| FR-C6 | The system shall notify patients when their token is next or being served. | S |
| FR-C7 | Doctors shall call the next token and mark it completed or no-show. | M |

### FR-D: Digital Prescription & Electronic Health Records

| ID | Requirement | Priority |
|---|---|---|
| FR-D1 | Doctors shall create digital prescriptions including diagnosis, medicines, dosage, and instructions. | M |
| FR-D2 | The system shall securely store each patient's complete medical history (visits, diagnoses, prescriptions). | M |
| FR-D3 | Patients shall view and download their own prescriptions and medical records. | M |
| FR-D4 | Doctors shall access patient medical history only with appropriate role-based authorization. | M |
| FR-D5 | The system shall maintain a version history/audit trail of edits to medical records. | S |

### FR-E: Medicine Inventory & Pharmacy Stock Management

| ID | Requirement | Priority |
|---|---|---|
| FR-E1 | Pharmacists shall add, update, and remove medicine records (name, quantity, expiry date, batch number). | M |
| FR-E2 | The system shall automatically deduct stock when a prescription is dispensed. | M |
| FR-E3 | The system shall alert pharmacists/admin when stock falls below a defined threshold. | M |
| FR-E4 | The system shall alert pharmacists/admin of medicines nearing expiry. | S |
| FR-E5 | Pharmacists shall generate stock and dispensing reports over a selected date range. | S |

### FR-F: Medical Certificate & Sick Leave Requests

| ID | Requirement | Priority |
|---|---|---|
| FR-F1 | Patients shall request a medical certificate or sick leave note following a consultation. | M |
| FR-F2 | Doctors shall review, approve, or reject requests with remarks. | M |
| FR-F3 | The system shall generate a digitally signed, downloadable certificate upon approval. | M |
| FR-F4 | Faculty/Admin offices shall verify certificate authenticity via a unique reference ID. | S |

### FR-G: Emergency Request & Ambulance Coordination

| ID | Requirement | Priority |
|---|---|---|
| FR-G1 | Users shall submit an emergency request specifying location and nature of the emergency. | M |
| FR-G2 | The system shall immediately notify on-duty doctors and available ambulance staff. | M |
| FR-G3 | The system shall track and display real-time ambulance dispatch status (Requested, Dispatched, Arrived). | M |
| FR-G4 | Admin/staff shall view a log of all emergency requests and response times. | S |

### FR-H: Notification & Reminders

| ID | Requirement | Priority |
|---|---|---|
| FR-H1 | The system shall send appointment reminders before a scheduled visit (e.g., 24 hrs and 1 hr prior). | M |
| FR-H2 | The system shall send medicine/prescription reminders based on dosage schedule. | M |
| FR-H3 | The system shall notify doctors and admin of new appointments, cancellations, and urgent requests. | M |
| FR-H4 | The system shall notify users of medical record updates and account security activity. | S |
| FR-H5 | Users shall view and manage their in-app notification history and preferences. | S |

### FR-I: Feedback & Complaint Management

| ID | Requirement | Priority |
|---|---|---|
| FR-I1 | Patients shall submit feedback or complaints regarding doctors, staff, or services. | M |
| FR-I2 | Admin shall view, categorize, and respond to submitted feedback/complaints. | M |
| FR-I3 | Patients shall track the resolution status of their complaint. | S |
| FR-I4 | Admin shall moderate feedback by removing abusive or irrelevant content. | C |

### FR-J: Administration & Reporting

| ID | Requirement | Priority |
|---|---|---|
| FR-J1 | Admin shall approve or reject doctor, pharmacist, and staff registrations with a reason. | M |
| FR-J2 | Admin shall view, suspend, or reactivate any user account. | M |
| FR-J3 | Admin shall view daily patient counts, appointment volumes, and doctor workload statistics. | M |
| FR-J4 | Admin shall generate and export platform-wide analytics/reports (patients, prescriptions, inventory, emergencies). | S |
| FR-J5 | Admin shall configure system parameters (token limits, slot duration, reminder timing). | S |

*Priority key: M = Must-have, S = Should-have, C = Could-have, W = Won't-have (this phase)*

---

## Non-Functional Requirements

### NFR-A: Performance

| ID | Requirement | Priority |
|---|---|---|
| NFR-A1 | The system shall respond to standard user requests (login, search, booking) within 2 seconds under normal load. | M |
| NFR-A2 | The system shall support at least 500 concurrent users without significant degradation in response time. | S |
| NFR-A3 | The token/queue status display shall update in near real time (within 5 seconds of a status change). | M |

### NFR-B: Security & Privacy

| ID | Requirement | Priority |
|---|---|---|
| NFR-B1 | All data in transit shall be encrypted using HTTPS/TLS. | M |
| NFR-B2 | Sensitive data (passwords, EHR, prescriptions) shall be encrypted at rest. | M |
| NFR-B3 | The system shall enforce role-based access control (RBAC) on all protected endpoints. | M |
| NFR-B4 | The system shall maintain audit logs for access to and modification of medical records. | M |
| NFR-B5 | The system shall comply with data protection principles appropriate to healthcare data (minimal necessary access, no unauthorized sharing). | M |

### NFR-C: Reliability & Availability

| ID | Requirement | Priority |
|---|---|---|
| NFR-C1 | The system shall maintain at least 99% uptime during Medical Center operating hours. | M |
| NFR-C2 | The system shall perform automated daily backups of all critical data (EHR, prescriptions, inventory). | M |
| NFR-C3 | In case of system failure, the system shall recover without data loss for confirmed transactions (e.g., completed appointments, dispensed prescriptions). | M |

### NFR-D: Usability

| ID | Requirement | Priority |
|---|---|---|
| NFR-D1 | The system shall provide a consistent, intuitive interface usable by non-technical users (students, staff, doctors). | M |
| NFR-D2 | The system shall be accessible on both desktop and mobile browsers (responsive design). | M |
| NFR-D3 | Error messages shall be clear, specific, and guide the user toward correct action. | S |

### NFR-E: Scalability & Maintainability

| ID | Requirement | Priority |
|---|---|---|
| NFR-E1 | The system architecture (MVC) shall allow new features/modules to be added with minimal impact on existing functionality. | M |
| NFR-E2 | The codebase shall follow the team's established coding standards and documentation guidelines to support long-term maintainability. | M |
| NFR-E3 | The system shall be designed to scale horizontally to accommodate future growth in users or departments. | S |

### NFR-F: Compatibility

| ID | Requirement | Priority |
|---|---|---|
| NFR-F1 | The system shall support the latest versions of major browsers (Chrome, Firefox, Edge, Safari). | M |
| NFR-F2 | The backend API shall follow RESTful conventions to support future integration with other university systems. | S |

*Priority key: M = Must-have, S = Should-have, C = Could-have*