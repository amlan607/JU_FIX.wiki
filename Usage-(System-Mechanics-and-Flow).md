
### This section describes the core user interactions and the sequence of events that occur within the JU Medical Centre Automation System.

### User Login

Users authenticate using their university credentials. Upon successful login, the system verifies the user's assigned role — Student, Doctor, Pharmacist, or Administrator — and redirects them to the corresponding dashboard. In the event of authentication failure, the system displays an appropriate error message and denies access.

### Doctor Duty Roster and Availability

Administrators publish doctor duty schedules, specifying shift timings and departments. Doctors can view their assigned schedules and submit leave or shift-change requests, which are reviewed and approved by the administrator. The system automatically updates each doctor's availability status in real time, ensuring patients only see accurate, bookable time slots.

### Appointment Booking

Students select a doctor and an available consultation slot. The system verifies the doctor's real-time availability prior to confirming the appointment. Upon successful booking, a confirmation is generated and a notification is sent to the student, ensuring transparency throughout the scheduling process.

### Token System

Upon arrival at the Medical Centre, patients check in to receive a digital token number corresponding to their appointment or walk-in visit. The system displays each patient's live queue position and estimated waiting time. Doctors call the next token in sequence and mark each visit as completed or as a no-show, maintaining an orderly and transparent consultation flow.

### Doctor Consultation and Prescription

During a consultation, the doctor reviews the patient's medical history and issues a digital prescription. The prescription is securely recorded in the patient's electronic health record and is subsequently made available to the pharmacy for medicine dispensing, ensuring continuity of care.

### Medical Record Management

Each consultation automatically updates the patient's electronic health record. Authorized users may access prior diagnoses, prescriptions, and uploaded medical reports, subject to strict data privacy and access-control safeguards.

### Pharmacy Workflow

Pharmacists receive digital prescriptions, verify medicine availability, and update inventory records accordingly. The system provides real-time stock visibility and generates automated alerts when medicine quantities fall below required thresholds or become unavailable.

### Medical Certificate and Sick Leave Request

Following a consultation, students may request a medical certificate or sick leave note. The system pre-fills relevant consultation details from the patient's medical record to support the doctor's review. Upon approval, a digitally signed certificate is generated and made available to the student for submission to their department or hall; rejected requests are returned with the doctor's stated reason.

### Emergency Ambulance Request

In emergency situations, users may submit an ambulance request through the system. The request is immediately routed to the responsible staff, relevant emergency details are displayed, and the ambulance service is notified to ensure a timely response.

### Notification System

The system automatically issues notifications for appointment reminders, prescription availability, emergency updates, medicine stock alerts, and administrative announcements — ensuring users remain informed of all relevant activity.

### Feedback and Complaint Management

Patients may submit feedback or complaints regarding doctors, staff, or overall service quality. Submissions are logged and routed to the administrator for review and categorization. Patients can track the resolution status of their complaint, and administrators may respond directly or escalate the matter as needed.

### Admin Dashboard and Reporting

Administrators oversee platform-wide operations through a centralized dashboard, including patient volumes, appointment statistics, doctor workload, and inventory status. The system generates exportable reports covering patients, prescriptions, medicine stock, and emergency response activity, supporting informed decision-making and institutional record-keeping.

### Error and Success Handling

Successful operations, such as appointment booking or profile updates, are confirmed through clear success messages. Invalid actions or system failures are communicated via descriptive error messages to guide users toward appropriate corrective steps.