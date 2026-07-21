#

The JU_FIX documentation will be maintained as a scalable, searchable, and team-friendly knowledge base suitable for students, doctors, pharmacy staff, administrators, developers, and future contributors.

## Tools and Technology Stack

| Purpose | Selected Tool / Standard |
|---|---|
| Documentation platform | **MkDocs** |
| Documentation theme | **Material for MkDocs** |
| Documentation format | **Markdown (`.md`)** |
| Diagram creation | **diagrams.net / Draw.io** |
| Diagram screenshot format | **PNG** |
| Python documentation | **PEP 257 + Google-style docstrings** |
| JavaScript / TypeScript documentation | **JSDoc / TSDoc** |
| API documentation | **OpenAPI / Swagger** |
| Version control | **Git and GitHub** |
| Review process | **GitHub Pull Requests** |
| Hosting | **GitHub Pages** |

## Font and Visual Consistency

The documentation must use one consistent font configuration through `mkdocs.yml`. Individual Markdown pages should not contain manually assigned font families, font sizes, or text colours.

Recommended theme configuration:

```yaml
theme:
  name: material
  font:
    text: Roboto
    code: Roboto Mono
```

This keeps headings, body text, tables, code blocks, and navigation visually consistent throughout the documentation website.

## Documentation Structure

To keep the documentation easy to navigate and reduce merge conflicts, content should be divided into dedicated pages:

```text
docs/
├── index.md
├── project-overview.md
├── installation-and-setup.md
├── architecture-and-api.md
├── data-flow-diagram.md
├── user-guides/
│   ├── student-guide.md
│   ├── doctor-guide.md
│   ├── pharmacy-staff-guide.md
│   └── admin-guide.md
├── developer-and-contributor-guide.md
├── coding-standards.md
├── future-improvements.md
├── images/
│   └── ju-fix-data-flow-diagram.png
└── diagrams/
    └── ju-fix-data-flow-diagram.drawio
```

The main documentation sections will cover:

* Project Overview
* Installation and Setup
* Architecture and API Documentation
* Data Flow Diagram
* User Guides for Students, Doctors, Pharmacy Staff, and Administrators
* Developer and Contributor Guide
* Coding Standards
* Future Improvements

## Writing and Formatting Guidelines

### File Naming

Use lowercase, hyphen-separated filenames.

Examples:

```text
getting-started.md
data-flow-diagram.md
coding-standards.md
student-user-guide.md
```

### Page Layout

Every documentation page should contain:

1. A clear title
2. A two- or three-line overview of the page
3. A proper heading hierarchy
4. Clear instructions or explanations
5. Screenshots, diagrams, examples, or references where relevant

### Writing Style

* Write clearly, concisely, and practically.
* Use active voice.
* Prefer short lists over large walls of text.
* Focus on how the user completes a task.
* Use the same terminology throughout the project.
* Define technical terms when they first appear.

### Code Blocks

Always use fenced code blocks and specify the programming language.

````markdown
```python
print("JU_FIX")
```
````

Code examples must be correct, complete, and ready to copy and paste.

### Screenshots and Diagrams

* Store screenshots in the `docs/images/` directory.
* Store editable Draw.io files in the `docs/diagrams/` directory.
* Use clear, descriptive filenames.
* Include meaningful alternative text.
* Add a figure caption below important diagrams.
* Keep screenshots readable and free from unrelated desktop content.
* Never expose passwords, tokens, authentication data, or patient information.
* Update the screenshot and editable diagram together whenever the workflow changes.

### Alerts and Important Notes

Use Material for MkDocs admonitions instead of plain inline warning text.

```markdown
!!! note
    Additional project information.

!!! tip
    A recommended practice.

!!! warning
    An action that requires attention.

!!! danger
    A serious security or privacy warning.
```

## Documentation Maintenance

Whenever a project feature is added, changed, or removed:

1. Update the related documentation page.
2. Update API request and response examples when necessary.
3. Update screenshots and diagrams if the workflow changed.
4. Preview the documentation locally.
5. Include the documentation update in the same Pull Request as the code change.
6. Request review before merging.

Preview the documentation locally with:

```bash
mkdocs serve
```

Check the complete documentation build with:

```bash
mkdocs build --strict
```

### Hosting and Deployment

The `mkdocs.yml` file will be configured with:

* Site name
* Repository URL
* JU_FIX logo
* Navigation structure
* Material theme
* Search
* Dark mode
* Markdown extensions
* Required plugins

The documentation can be published to GitHub Pages using:

```bash
mkdocs gh-deploy
```

The repository's Markdown documentation will remain the single source of truth. GitHub Pages will display the generated MkDocs site, while Git and Pull Requests will preserve the revision history and review process.