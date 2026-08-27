# Meeting Minutes: JU_FIX Project — Sprint 1 Meeting 1.2

**Date:** August 24, 2026
**Location:** Lab 302
**Time:** 11:05 PM – 11:40 PM

## Attendees

- Mohaiminul (MI)
- Oywon (OI)
- Shadman (SR)
- Ziad (ZT)
- Sher (SA)
- Amlan (AD)

---

## Agenda & Decisions

The team convened for a short check-in following the Sprint 1 feature assignments from Meeting 1.1, to review early setup progress and surface any blockers before development moves further.

### 1. Repository & Branch Setup

- **Decision:** Each member confirmed creation of their individual feature branch off `main`/`develop` (e.g., `feature/authentication-oywon`, `feature/appointments-nabin`).
- Some members reported initial confusion with branch naming and local Git setup; the team agreed to keep branch names consistent with the naming convention shared in the coding standards document.

### 2. Shared Foundation Status

- **Decision:** Amlan (team lead) confirmed the shared project scaffold (`app/core`, `requirements.txt`, `package.json`, base React/FastAPI setup) would be pushed to `main` as a priority, since several features depend on it before their own code can be tested locally.
- Members were advised to hold off running their test suites until the scaffold commit is confirmed on `main`, to avoid confusion from missing-module errors.

### 3. Early Progress Updates

- **Oywon:** Backend schemas, service layer, and controller for Create Account & Login drafted; blocked on shared foundation for local testing.
- **Others:** Feature branches created; implementation in early stages, no blockers reported beyond the shared foundation dependency.

### 4. Coding Standards Reminder

- **Decision:** The team reaffirmed adherence to the previously finalized coding standards (naming conventions, formatting, commit message style) as development begins in earnest.
- Members were reminded to commit in logical, staged units rather than large single commits, to keep review easier.

### 5. Communication Going Forward

- **Decision:** Blockers (especially missing shared foundation files or merge issues) should be posted in the team Discord immediately rather than waited on, so they don't stall progress.
- The team agreed to a brief async check-in via Discord before the next full meeting.

---

## Next Steps

- Amlan to push the shared project foundation to `main` as soon as possible.
- All members to pull the latest `main` into their feature branches once the foundation is available.
- Continue development on individually assigned features.
- Run backend/frontend test suites once the foundation is confirmed available.
- Report any blockers immediately via Discord rather than waiting for the next meeting.
- Schedule the next check-in to review merge readiness of early features (e.g., Authentication, Appointments).

---

