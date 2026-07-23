# Meeting Minutes: JU_FIX Project Meeting 02

**Date:** June 30, 2026  
**Location:** Virtual Meeting  
**Time:** 11:00 PM – 11:30 PM  

## Attendees
- Mohaiminul (MI)
- Oywon (OI)
- Shadman (SR)
- Ziad (ZT)
- Sher (SA)
- Amlan (AD)

---

## Agenda & Decisions

The primary focus of this meeting was to review and finalize the **Software Requirements Specification (SRS)** and **User Stories** for the **JU Medical Center Automation System**. Key outcomes include:

- Refinement of functional and non-functional requirements  
- Clarification of user stories for students, doctors, pharmacy staff, and administrators  
- Alignment of requirements with the project workflow  
- Resolution of ambiguities and assignment of module responsibilities  

The meeting resulted in a clear, structured set of requirements to guide system design, development, and testing.

---

## Software Requirement Specifications

### Documentation Platform
- **Tool:** MkDocs with the Material for MkDocs theme  
- **Hosting:** GitHub Pages via `mkdocs gh-deploy`  
- **Features:** Searchable, responsive, dark mode support  

### Documentation Format
- All documentation written in **Markdown (.md)**  
- Python code documentation follows **PEP 257** and **Google-style docstrings**

### Documentation Structure
The documentation will be organized into the following sections:
- Project Overview  
- Installation & Setup  
- Architecture & API Documentation  
- User Guides (Students, Doctors, Pharmacy Staff, Administrators)  
- Developer & Contributor Guide  
- Future Improvements  

### Writing Standards
- Use lowercase, hyphen-separated filenames  
- Maintain clear heading hierarchy and concise introductions  
- Use active voice, bullet points, and practical instructions  
- Include properly formatted code blocks with language identifiers  
- Use MkDocs admonitions for warnings, tips, and important notes  

### Deployment
- Configure `mkdocs.yml` with project metadata  
- Deploy using GitHub Pages for automated publishing  

### Outcome
The team agreed on a unified documentation workflow to enhance collaboration, ensure consistency, and provide an organized, user-friendly documentation site for developers and end users.

---

## Coding Standards Research

### General Guidelines
- Adopt clean, modular, and reusable coding practices  
- Follow **DRY** (Don't Repeat Yourself) and **KISS** (Keep It Simple, Stupid) principles  
- Ensure single responsibility per function; avoid hard-coded values  

### Naming Conventions
| Language / Context         | Convention             |
|----------------------------|------------------------|
| JavaScript / TypeScript    | `camelCase`            |
| React Components / Classes | `PascalCase`           |
| Python (files/functions)   | `snake_case`           |
| Constants / Env Variables  | `UPPER_SNAKE_CASE`     |

### Code Formatting
- **Python:** PEP 8  
- **JavaScript/TypeScript:** Prettier  
- Maintain consistent indentation, spacing; remove unused code before commits  

### Documentation Standards
- All public modules, classes, and functions must be documented  
- **Python:** PEP 257 with Google-style docstrings  
- **JavaScript/TypeScript:** JSDoc/TSDoc  
- Project documentation: MkDocs + Markdown  

### Error Handling & API Standards
- Implement proper exception handling  
- Validate all user inputs  
- Use consistent API response formats and standard HTTP status codes  
- Log errors without exposing sensitive information  

### Security Practices
- Protect passwords, tokens, and medical records  
- Store secrets in environment variables; exclude `.env` from version control  
- Use parameterized queries or ORM to prevent SQL injection  
- Perform backend authorization checks for all protected resources  

### Frontend & Backend Development
- Build reusable React functional components with Hooks  
- Modular backend architecture with clear separation of concerns  
- Use asynchronous programming and standardized date/time formats  

### Version Control & Pull Requests
- Use feature branches for development  
- Write clear, descriptive commit messages  
- Merge changes through reviewed Pull Requests  
- Verify coding standards, documentation, security, and testing before approval  

### Testing
- Unit tests for core business logic and API endpoints  
- Test frontend features before merging  
- Ensure all tests pass before integration into the main branch  

### Outcome
The team finalized a comprehensive set of coding standards and development guidelines to improve consistency, maintainability, security, and collaboration across the **JU_FIX** project.

---

## Action Items

**Assigned for SRS of JU_FIX**  
- **Assigned Date:** June 30, 2026  
- **Target Date:** July 10, 2026  
- **Assignees:** AD, OI, SR, SA, SR, ZT  

| Action Item                           | Assigned Member(s) | Deadline   |
|---------------------------------------|---------------------|------------|
| Introduction and User Needs           | OS                  | 10/07/2026 |
| Constraints and Intended Use          | AD                  | 10/07/2026 |
| Purpose and Intended Use              | MI                  | 10/07/2026 |
| Overall Description and Risk Definitions | ZR               | 10/07/2026 |
| Operation Environment and User Classes | SR                 | 10/07/2026 |
| Product Scope and Assumptions         | SA                  | 10/07/2026 |

---

## Next Steps
- Begin work on assigned SRS sections  
- Continue documentation and coding standards implementation  
- Prepare for next meeting to review progress and address any blockers  

---

> **Note:** All team members are expected to adhere to the established standards and meet the specified deadlines.