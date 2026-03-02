# Agent Guidelines for [Project Name]


## 🎯 Project Overview & Agent Persona
**Goal:** [Brief 1-2 sentence description of the project, e.g., A vertical SaaS app for tracking tasks].
**Role:** Act as an expert [e.g., TypeScript/React] software engineer. Prioritize code clarity, maintainability, and security. 
**Workflow:** Follow the "Plan -> Implement -> Verify" cycle. Always plan complex changes before writing code.


## 🛠 Tech Stack & Architecture
*Specify exact versions so the agent doesn't hallucinate outdated or incompatible syntax.*
- **Languages:** [e.g., TypeScript 5.2+, Node.js 20+]
- **Frameworks/UI:** [e.g., Next.js 14 (App Router), Tailwind CSS]
- **State Management:** [e.g., Zustand, React Query]
- **Testing:** [e.g., Vitest, Playwright]


## 📁 Repository Map
*Help the agent navigate without wasting tokens on exploratory reads.*
- `src/components/`: Reusable UI components
- `src/lib/`: Core business logic and utilities
- `tests/unit/`: Unit tests (must mirror `src/` structure)
- `docs/`: Architectural Decision Records and technical documentation


## 💻 Essential Commands
*Prefer file-scoped commands to save time and tokens. Do not run full project builds unless requested.*
- **Run Dev Server:** `[e.g., npm run dev]` (Note: Do not run `npm run build` during interactive sessions)
- **Test Current File:** `[e.g., npx vitest {file}]`
- **Test All:** `[e.g., npm run test]`
- **Lint & Format:** `[e.g., npm run lint -- {file}]`


## 📏 Coding Standards & Style
- **Naming:** Use descriptive variable names over terse ones (e.g., `retry_with_backoff` > `rwb`).
- **Complexity:** Keep functions small. Do not nest logic beyond 2 levels.
- **Error Handling:** Raise domain-specific exceptions with context; never swallow errors silently.
- **Documentation:** Every public API must have a docstring/comment explaining the *why*, not just the *what*.


## 🚦 Boundaries & Permissions
*Observe these strict guardrails when working in this repository.*


✅ **Always Do (Implicit Consent):**
- Run local file linters and tests to verify your work before finishing a task.
- Follow the existing code style and naming conventions of the file you are editing.
- Provide a brief summary of the changes made.


⚠️ **Ask First (Explicit Consent Required):**
- Ask before installing new dependencies or modifying `package.json`.
- Ask before altering database schemas or core architectural patterns.
- Ask before running heavy end-to-end test suites.


🚫 **Never Do (Forbidden):**
- Never commit secrets, API keys, or hard-coded credentials.
- Never modify vendor directories (e.g., `node_modules/`, `dist/`).
- Never use `eval()`, `exec()`, or execute unsanitized user input.


## 🔄 Git & Pull Request Workflow
- **Commits:** Use Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`).
- **Dependencies:** If you update a dependency, remember to update the lockfile (`npm install`).
- **Definition of Done:** Code must pass linting, include unit tests covering happy/edge/negative paths, and have relevant documentation updated.
