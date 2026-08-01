# Level 0 — Context Diagram

![Level 0 DFD](images/dfd/dfd-level0.png)

Shows JU_FIX as a single system boundary interacting with its four external entities — Student, Doctor, Pharmacist, and Administrator — illustrating the high-level inputs and outputs exchanged with the system as a whole.

- Defines the system boundary before any internal logic is exposed, serving as the baseline scope agreement for the project.
- All 4 entities are shown as peers with no visibility into each other — every interaction routes through the central system.
- Establishes the master list of external data flows (e.g., booking requests, prescriptions, reports) that every lower-level diagram must trace back to.
