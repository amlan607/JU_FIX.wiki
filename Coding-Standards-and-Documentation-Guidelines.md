#

Based on everyone's suggestions, here's the finalized draft. If there are no objections, I'll start transferring this into the Git Wiki.

## General Standards

* Write clean, modular, and reusable code.
* Follow the **DRY** (Don't Repeat Yourself) and **KISS** (Keep It Simple, Stupid) principles.
* Keep each function focused on a single responsibility.
* Avoid hard-coded values; use constants, configuration files, or environment variables.

## Naming Conventions

* Use meaningful and descriptive names.
* **camelCase** → JavaScript/TypeScript variables & functions.
* **PascalCase** → React components, classes, and TypeScript interfaces.
* **snake_case** → Python files, variables, functions, modules, database tables, and columns (PEP 8).
* **UPPER_SNAKE_CASE** → Constants and environment variables.
* Keep file and folder naming consistent throughout the project.

## Code Formatting

* **Python:** Follow PEP 8 with 4-space indentation.
* **JavaScript/TypeScript:** Use **Prettier** (2-space indentation).
* Keep consistent spacing, braces, and blank lines for readability.
* Remove unused imports, variables, and dead code before committing.

## Documentation

* Document all public modules, classes, and functions.
* **Python:** Use **PEP 257 + Google-style docstrings**.
* **JavaScript/TypeScript:** Use **JSDoc/TSDoc** where appropriate.
* Write comments only when the logic is not immediately obvious.
* Project documentation will be maintained using **MkDocs** with Markdown and hosted through the Git Wiki/Pages.

## Error Handling

* Use try/catch (JS/TS) or try/except (Python) where appropriate.
* Validate all user input.
* Return consistent API responses:

  ```json
  {
    "success": true,
    "data": {},
    "error": null
  }
  ```
* Use standard HTTP status codes (400, 401, 403, 404, 409, 500).
* Log unexpected errors without exposing sensitive information.

## Security Practices

* Never log passwords, authentication tokens, or EHR/patient information.
* Never commit `.env` files; keep a `.env.example` in the repository.
* Store secrets in environment variables.
* Use parameterized queries/ORMs to prevent SQL injection.
* Perform authorization checks on the backend for every protected endpoint.

## Frontend (React)

* Build reusable functional components using Hooks.
* Keep UI and business logic separated.
* Follow a feature-based folder structure.
* Reuse components whenever possible.

## Backend (Node.js / FastAPI)

* Use a modular architecture (Controllers/Services/Routes or Routers/Services).
* Prefer async/await for asynchronous operations.
* Keep API response formats consistent.
* Use ISO 8601 for all date/time values.

## Version Control

* Use feature branches.
* Write clear and descriptive commit messages.
* Merge through Pull Requests after review.

## Pull Request Checklist

Before approving a PR, verify:

* Naming conventions and formatting are followed.
* Documentation is updated if needed.
* Error handling is implemented.
* No hardcoded secrets or sensitive data.
* Tests pass successfully.

## Testing

* Write unit tests for core business logic and important API endpoints.
* Test frontend features before merging.
* Ensure all tests pass before code is merged into the main branch.

If everyone's okay with this version, I'll start organizing it into the Git Wiki so we have proper project documentation from the beginning.