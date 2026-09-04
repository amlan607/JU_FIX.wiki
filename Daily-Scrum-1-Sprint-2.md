*JU_FIX*
*JU Medical Center Management System*
 
# Meeting Minutes: JU_FIX Project — Sprint 2 Meeting 2.1
 
**Date:** August 30, 2026
**Time:** 10:00 PM – 10:40 PM
**Location:** Virtual Meeting (Discord)
**Chair:** Amlan (AD)
**Minutes recorded by:** Shadman (SR)
 
**Attendees:** Mohaiminul (MI), Oywon (OI), Shadman (SR), Ziad (ZT), Sher (SA), Amlan (AD)
 
---
 
## Agenda
 
1. Closure of Sprint 1
2. CI pipeline failures on `main`
3. Process changes from the Sprint 1 retrospective
4. Sprint 2 feature distribution
5. Definition of Done
---
 
## Discussion and Decisions
 
**1. Sprint 1 closure**
 
All six features were completed, tested and merged, with 199 tests passing. All branches were merged into `main` on August 31, 2026.
 
> **Decision:** Sprint 1 is formally closed and the retrospective findings are accepted.
 
**2. CI pipeline failures**
 
CI errors appeared on `main` after all branches were merged. They went undetected because CI was not gating individual merges.
 
> **Decision:** Sprint 2 feature work will not begin until the failures are resolved. Each member is to verify CI passed on their own last push.
 
**3. Process changes adopted**
 
- Shared foundation and base models merged into `develop` on Day 1, before feature branches are created
- Branch protection on `develop`: pull request, passing CI and one approval required
- Code and its tests merged in the same pull request
- Feature branches merged into `develop` at least every 24 hours
- Cross-feature dependencies agreed in writing before implementation
- Frontend developed in parallel with backend
> **Decision:** All six practices are adopted for Sprint 2.
 
**4. Feature distribution**
 
Six features from the SRS were assigned, one per member, following the Sprint 1 model of individual ownership.
 
| Member | Assigned feature |
|---|---|
| Sher (SA) | Feedback & Complaint Management |
| Ziad (ZT) | Walk-in Queue / Token System |
| Amlan (AD) | Medicine Inventory & Pharmacy Stock Management |
| Oywon (OI) | Notifications & Reminders |
| Shadman (SR) | Emergency Request & Ambulance Coordination |
| Mohaiminul (MI) | Doctor Duty Roster & Availability |
 
> **Decision:** Each member owns the development, testing and integration of their assigned feature, and is to declare any dependency on another member's work in the team channel before implementation begins.
 
**5. Definition of Done**
 
> **Decision:** A feature is complete only when its requirements are implemented, backend and frontend tests pass, lint and build are clean, it is merged into `develop` with CI green, and it is documented on the wiki.
 
---
 
## Action Items
 
| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Fix the CI failures on `main` and report the root cause | Amlan (AD) | Before Sprint 2 Day 1 |
| 2 | Verify CI status on own last push | All members | 24 hours |
| 3 | Enable branch protection on `develop` | Amlan (AD) | Sprint 2 Day 1 |
| 4 | Merge shared foundation and base models into `develop` | Amlan (AD) | Sprint 2 Day 1 |
| 5 | Publish these minutes on the wiki | Shadman (SR) | 24 hours |
 
---
 
**Next meeting:** Mid-sprint integration checkpoint — whole team merges `develop` and runs the full test suite together. Date to be scheduled.
 