<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Software Requirements Specification — JU_FIX</h1>
<h2>1. Introduction</h2>
<p>This document outlines the Functional Requirements for the JU_FIX Medical Center Automation System. It serves as a reference for the development team to guide implementation, testing, and future enhancements, ensuring the system meets the operational, security, and performance needs of Jahangirnagar University's Medical Center.</p>
<hr>
<h2>2. Functional Requirements</h2>
<h3>FR-A: Accounts &amp; Authentication</h3>

ID | Requirement | Priority
-- | -- | --
FR-A1 | The system shall allow users to register with full name, university ID, password, and at least one of email or Bangladeshi phone number. | M
FR-A2 | The system shall verify accounts via email link or SMS OTP before activation. | M (Email) / S (SMS)
FR-A3 | The system shall enforce password strength (min. 8 characters, uppercase, lowercase, digit, special character) and store only bcrypt-hashed passwords. | M
FR-A4 | The system shall authenticate users via university ID/email and password, then issue a JWT session token. | M
FR-A5 | The system shall provide password reset functionality via the verified contact method. | M
FR-A6 | The system shall lock or throttle accounts after five consecutive failed login attempts. | M
FR-A7 | The system shall support five user roles: Student, Faculty/Staff, Doctor, Pharmacist, and Admin, with role-based routing after login. | M
FR-A8 | Users shall be able to view and edit their profile (name, photo, department/designation, contact details). | M
FR-A9 | Users shall be able to log out, invalidating the current session. | M


<p><em>Priority key: M = Must-have, S = Should-have, C = Could-have, W = Won't-have (this phase)</em></p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>