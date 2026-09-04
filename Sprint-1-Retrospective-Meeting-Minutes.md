
*JU_FIX*
*JU Medical Center Management System*

# SPRINT 1 RETROSPECTIVE MEETING MINUTES

| **DATE:** | **START TIME:** | **END TIME:** | **MEETING PLATFORM:** |
|---|---|---|---|
| September 1, 2026 | 9:00 PM | 9:50 PM | Discord Voice Channel |

**ATTENDEES:** Oywon, Nabin, Ziad, Md Sher Ali, Amlan, Shadman

**MEETING CHAIR AND NOTE_TAKER:** Shadman Rahman

**SPRINT 1 EVALUATION IN RETROSPECT**

- **What went well?**
- **What went wrong?**
- **How can we improve?**
- **What have we learnt?**

| WHAT WENT WELL | WHAT WENT WRONG | HOW TO IMPROVE |
|---|---|---|
| Project foundation: SRS, coding standards, screen flow diagrams and user stories were completed before coding began. | The shared foundation (`config.py`, `constants.py`, `deps.py`, `requirements.txt`) was not on `main` when the sprint started, so work was blocked from day one. | Will land the shared foundation on `develop` on the first day of the sprint, before any feature branch is created. |
| Create Account & Login (FR-A1 to FR-A9) completed successfully with 45 backend and 26 frontend tests passing. | The branch was finished but not merged into `develop` until the last day, which blocked three features that needed `/api/auth/login`. | Will merge auth and other root dependencies into `develop` first, before the features that depend on them begin. |
| Appointment Booking & Scheduling went smoothly, and a cancelled slot correctly becomes bookable again. | The test files were left out of PR #4 when it was merged, so a separate follow-up PR was needed. | Will merge code and its tests together in the same pull request. |
| Electronic Health Records completed (FR-D2 to FR-D5) with version history on every edit and treatment-relationship based access control. | The `medical_records` model reached `develop` late, which held up both the prescription and the admin dashboard features. | Will push models to `develop` as soon as they are written, without waiting for the service, controller and frontend to be finished. |
| Prescription lifecycle (draft to issued to dispensed) completed with 40 tests passing. | The branch could not be merged alone because its foreign key to `medical_records` did not exist on `develop` yet (`NoReferencedTableError`). | Will agree model names, table names and exposed fields in writing before coding, so dependency chains are known in advance. |
| Medical Certificates completed (FR-F1 to FR-F4) with HMAC-SHA256 signing and public verification; 80 backend and 31 frontend tests passing. | The certificate API tests could not run until auth was merged, and the certificate model reached `develop` late, blocking the admin dashboard. | Will treat any model another feature imports as a shared dependency and merge it in its own early commit. |
| Admin Dashboard & Reporting completed (FR-J4) with 31 unit tests passing across appointments, certificates and prescriptions. | Blocked for more than a day by the chain records → prescriptions → admin, and had to merge teammates' branches directly to proceed. | Will publish the merge order at sprint planning and hold a mid-sprint integration checkpoint where everyone merges `develop` and runs the full suite. |
| Full integrated test suite ran 199 tests with 0 failures, and the `develop` branch was set up with all rebase conflicts resolved. | CI errors only appeared after all branches were merged into `main` at the very end of the sprint. | Will enable branch protection on `develop` so CI must pass and a review is required before any merge. |

## What have we learnt?

- We have become comfortable with a real Git workflow — feature branches, pull requests, resolving rebase and merge conflicts, and above all the difference between code being pushed to our own branch and code actually being merged into `develop`.
- We learned how dependencies behave in a shared codebase: a model cannot be merged before the table it references exists, and a single unmerged branch can stall three people at once.
- We explored testing with pytest and vitest, and learned to write fixtures such as the `auth_header()` helper in `conftest.py` so that API tests can authenticate before hitting protected routes.
- We applied cryptography in practice, using HMAC-SHA256 to make issued certificates tamper-evident, and designed a public verification endpoint that reveals only validity, name, issuer and dates.
- We learned practical database design, including using a partial index instead of a plain unique constraint so that a cancelled appointment slot can be booked again.
- We learned to apply least privilege deliberately, granting access on a treatment relationship rather than a role, and refusing admins access to clinical content.
- We set up continuous integration on GitHub and learned that CI is only useful when it gates merges, rather than being checked after everything has already been merged.
- Our use of Trello, the GitHub wiki and Discord kept the team coordinated, and the Feature / Status / Branch / Blocked-on update format made blockers easy to spot and resolve quickly.
