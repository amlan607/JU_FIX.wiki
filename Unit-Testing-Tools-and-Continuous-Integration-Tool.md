<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing and Continuous Integration</h1><h2>Overview</h2><p>For the JU_FIX project, we will use separate unit testing tools for the frontend and backend, along with GitHub Actions for Continuous Integration (CI).</p><p>This approach allows us to use tools that are well suited to each part of our technology stack while keeping the overall development workflow simple and maintainable.</p><h2>Frontend Unit Testing — Vitest</h2><p><strong>Vitest</strong> will be used for unit testing the React frontend and JavaScript/TypeScript logic.</p><h3>Why Vitest?</h3><ul><li><p>Fast and lightweight testing framework</p></li><li><p>Works well with modern JavaScript/TypeScript projects</p></li><li><p>Integrates well with Vite-based applications</p></li><li><p>Supports testing individual functions and React components</p></li><li><p>Provides a simple and maintainable testing workflow</p></li></ul><h2>Backend Unit Testing — pytest</h2><p><strong>pytest</strong> will be used for unit testing the Python/FastAPI backend.</p><h3>Why pytest?</h3><ul><li><p>Widely used and well-supported in the Python ecosystem</p></li><li><p>Simple syntax for writing and maintaining tests</p></li><li><p>Suitable for testing backend functions, services, and application logic</p></li><li><p>Can be used with FastAPI's <code inline="">TestClient</code> for API endpoint testing</p></li></ul><h2>Continuous Integration — GitHub Actions</h2><p><strong>GitHub Actions</strong> will be used for Continuous Integration.</p><p>It will automatically run our automated checks when code is pushed or when a pull request is created or updated.</p><p>The CI workflow can be configured to:</p><ul><li><p>Run frontend tests using Vitest</p></li><li><p>Run backend tests using pytest</p></li><li><p>Run linting checks</p></li><li><p>Build the frontend application</p></li><li><p>Detect test failures or broken builds before code is merged</p></li></ul><p>This will help maintain code quality and reduce the chance of introducing bugs into the main branch.</p><h2>Final Testing and CI Stack</h2><pre><code class="language-text">JU_FIX
│
├── Frontend
│   └── React / JavaScript / TypeScript
│       └── Vitest
│
├── Backend
│   └── Python / FastAPI
│       └── pytest
│
└── Continuous Integration
    └── GitHub Actions
</code></pre><h2>Decision</h2><p>The final tools selected for the project are:</p>


| Area | Tool |
|---|---|
| Frontend Unit Testing | Vitest |
| Backend Unit Testing | pytest |
| Continuous Integration | GitHub Actions |

<p>This combination matches our current technology stack and provides a practical testing and CI workflow without introducing unnecessary complexity.</p></body></html><!--EndFragment-->
</body>
</html>