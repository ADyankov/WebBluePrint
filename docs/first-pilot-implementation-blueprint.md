# Revision 3: First Pilot Implementation Blueprint

## 1. Purpose and pilot boundary

Build a responsive marketing website for a gardening business using React, TypeScript, Vite, Node.js 24, pnpm, Git, and Playwright. The pilot demonstrates the approved Autonomous Website Development Workflow from a reviewed specification through implementation, preview, browser smoke checks, and human acceptance.

### Included

- Home, Services, About, and Contact pages with shared navigation and footer.
- Responsive desktop and mobile layouts.
- Contact form UI with client-side required-field validation and a clear statement that submissions are not delivered or stored.
- Keyboard-operable navigation and form controls, semantic landmarks, visible focus, and basic accessible labels.
- Local development, production build, and Playwright browser smoke tests.

### Excluded

- Backend, database, authentication, CMS, analytics, real email/message delivery, deployment, domain/DNS work, and production hosting.
- Third-party integrations, payment, user accounts, and bespoke design system infrastructure.
- Unapproved content or claims about the business. Use clearly marked draft copy and placeholders until the human supplies/approves real business details.

### Acceptance criteria

1. All four pages load directly and through navigation; no dead-end links or uncaught browser errors.
2. Layout remains usable at narrow mobile and desktop viewport sizes, with no horizontal overflow in tested viewports.
3. Contact form labels and required validation work; submit produces only a local confirmation/status state and never claims a message was sent.
4. `pnpm build` succeeds and Playwright smoke tests pass in the configured environment.
5. A human can inspect the preview and review the implementation diff before the pilot is accepted.

## 2. Repository and project structure

Use one Git repository, one Vite app, and one default branch named `main` (unless the existing repository already establishes another default). Do not add a monorepo or custom CI/deployment system for this pilot.

```text
.
├── README.md
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vite.config.ts
├── index.html
├── public/
│   └── (small, approved static assets only)
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── components/
│   │   ├── SiteHeader.tsx
│   │   ├── SiteFooter.tsx
│   │   └── PageLayout.tsx
│   ├── pages/
│   │   ├── HomePage.tsx
│   │   ├── ServicesPage.tsx
│   │   ├── AboutPage.tsx
│   │   └── ContactPage.tsx
│   ├── styles/
│   │   └── global.css
│   └── test/ (only if shared test helpers are needed)
├── tests/
│   └── smoke.spec.ts
└── playwright.config.ts
```

Use React Router for the four named routes so each page has a stable direct URL and navigation works consistently: `/`, `/services`, `/about`, and `/contact`. Add only `react-router-dom` beyond the baseline runtime/build/test dependencies. Do not add a UI framework or state-management package.

Repository setup: Architect confirms the target repository/project and default branch, initializes only if no repository exists, adds `.gitignore` for `node_modules`, `dist`, Playwright output, and local env files, and records the Node/pnpm commands in README. Coding Agent must not commit secrets, generated browser output, or dependencies. Commit `pnpm-lock.yaml`.

## 3. Role responsibilities

### Architect

- Own requirements, scope, acceptance criteria, technical decisions, task decomposition, and human checkpoints.
- Inspect the existing Paperclip project/repository and available Coding Agent setup before task assignment.
- Put the approved implementation instructions and acceptance criteria in the Coding Agent task itself, including links to the source blueprint and any approved content/assets.
- Assign only the implementation task after prerequisites in section 8 are verified. No additional agent creation is in scope.
- Review the returned diff, commands/results, preview evidence, and unresolved limitations against acceptance criteria; request fixes through Paperclip if necessary.
- Do not silently approve business copy, assets, deployment, or scope expansion.

### Coding Agent

- Implement only the assigned pilot scope in its Paperclip-provided workspace/repository and assigned branch.
- Read task instructions and repository guidance first; report conflicts before making consequential assumptions.
- Make small, reviewable commits and keep changes limited to the agreed files and requirements.
- Run the documented setup/build/test commands, inspect the site at desktop and mobile viewports, and report exact outcomes and failures.
- Provide the branch/commit or diff reference, preview URL if supported, test evidence, and known gaps in the Paperclip task result.
- Do not merge, deploy, publish, add real form delivery, install unrelated infrastructure, or invent real business claims without explicit approval.

## 4. Paperclip handoff

1. Architect stores this blueprint as the durable source document on the planning task and creates/updates a linked implementation task assigned to the existing Coding Agent. The implementation task must include the approved scope, acceptance criteria, exact commands, repository location, branch expectations, and required deliverables; a link alone is not sufficient.
2. Attach or link approved content/assets in Paperclip. Do not copy secrets into task text or files.
3. Coding Agent checks out the implementation task, confirms repository and branch/workspace access, then posts a brief start note naming the branch and plan. If repository access or task instructions are missing, it reports that blocker instead of fabricating a setup.
4. Agent edits files in the assigned workspace, commits to a feature branch (suggested: `pilot/gardening-site`), and records commit hashes in the task. The feature branch name is provisional and must follow existing repository policy if one exists.
5. Agent posts results to the implementation task: changed files, commands run and exit status, browser viewports/flows checked, preview URL or explanation that preview is unavailable, commit/diff reference, and known issues. Artifacts should be attached or linked using configured Paperclip capabilities.
6. Architect reviews the actual diff and evidence, then requests specific corrections or routes the result to human review. Human approval is required before merge to the default branch and before any external publication. If Paperclip has no branch/diff/preview integration, use the repository link, commit SHA, and locally saved evidence in the task; verify the available mechanism before assignment.

## 5. Coding Agent permissions and environment

Required minimum:

- A dedicated Coding Agent identity with permission to read and write the target repository/workspace and create/push a feature branch if the repository is remote.
- Permission to run local shell commands in the isolated task workspace, including `node`, `corepack`/`pnpm`, Git, Vite, and Playwright browser installation/execution as configured.
- Read access to the Paperclip implementation task and write access to its comments/results and attachments/documents as needed.
- A Node.js 24 runtime and pnpm enabled through Corepack or an explicitly provisioned pnpm version. Git must be installed.
- Browser binaries and required OS libraries available, or permission/network path to install Playwright Chromium in the isolated environment.

Not required: production credentials, hosting/deployment access, DNS, messaging/email credentials, database access, or broad organization/repository administration. Keep network access off unless package installation or remote Git operations require it; if required, scope it to the approved package registry and repository provider where Paperclip supports such restrictions. Never place tokens in task descriptions, commits, logs, or preview URLs.

## 6. Exact commands

Use these commands at repository root. `corepack` is the proposed pnpm activation path; confirm the environment has Corepack and the organization-approved pnpm version before task start. The agent must commit the selected version in `packageManager` and lockfile.

```bash
node --version                 # expected v24.x
corepack enable
corepack prepare pnpm@latest --activate
pnpm --version
pnpm install
pnpm dev -- --host 0.0.0.0
pnpm build
pnpm exec playwright install chromium
pnpm exec playwright test
pnpm exec playwright test --headed
```

The `latest` activation command is suitable only for initial bootstrap and is not reproducible over time. Before implementation, pin a concrete pnpm version approved/available in the environment (record it in `package.json` as `packageManager`, e.g. `pnpm@<verified-version>`) and use `corepack prepare pnpm@<that-version> --activate`; the Architect/Coding Agent must not guess the version. `pnpm dev` runs until stopped; open the printed local URL. `--host 0.0.0.0` is needed only if the preview service runs outside the browser's network namespace; use plain `pnpm dev` for same-environment local browsing.

Expected package scripts (to be added during implementation):

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview --host 0.0.0.0",
    "test:e2e": "playwright test"
  }
}
```

Then use `pnpm test:e2e`. `pnpm exec playwright test --headed` requires a display or headed-browser support; otherwise use the normal headless run and inspect via configured preview/browser tool.

## 7. Browser testing and preview

- Playwright smoke coverage: navigation to all four pages; primary headings visible; contact required-field validation and local-only success/status message; mobile menu interaction if a collapsed menu is implemented; console/page errors; desktop (for example 1280×800) and mobile (for example 390×844) screenshots or equivalent visual evidence.
- Configure Playwright `webServer` to run the Vite dev server for tests, with a bounded startup timeout and reuse only for local development. Test against `baseURL` on localhost.
- Preview sequence: start Vite, open the URL in the available browser, inspect desktop and mobile, correct visible issues, rerun build and smoke tests, then provide preview URL and evidence in Paperclip.
- Do not expose a preview publicly by default. If Paperclip provides an isolated runtime preview link, use it after verifying access control and lifecycle. Otherwise local preview is sufficient; report that only local preview was available. A public deployment is out of pilot scope.

## 8. Paperclip prerequisites before first Coding Agent task

Architect must verify and record each item:

1. An existing Coding Agent is available, correctly assigned to the company/project, and its identity is known. Do not create another agent for this pilot.
2. Its adapter/runtime can open the selected repository in an isolated writable workspace and supports the required Node/shell/Git operations.
3. Repository location, branch policy, Git credentials/access mode, and whether push is permitted are known. Provide only least-privilege access.
4. Node 24, Git, Corepack/pnpm, and Playwright Chromium installation/runtime are available or can be provisioned; confirm outbound access or preinstalled caches needed for dependencies/browser binaries.
5. Paperclip task links, document attachments, agent assignment, and result/comment permissions work for the Coding Agent. Determine whether branch/diff, artifact, and preview links are supported in this installation.
6. Human reviewers and approval checkpoints are identified: content/design approval before build; implementation/preview acceptance before merge; separate approval before any deployment (if later added).
7. Approved business name, contact details, service descriptions, and image assets are supplied, or task explicitly authorizes neutral placeholder content and locally sourced/approved assets.
8. The repository has no conflicting `AGENTS.md`, package manager, lint/test rules, or design system, or any conflicts are resolved by the Architect before task assignment.

Unverified in this blueprint: this Paperclip installation's exact agent roster/capabilities, repository integration, workspace write/push permissions, branch/diff UI, attachment/artifact support, preview service, network policy, and runner-installed Node/pnpm/browser dependencies. Confirm from Paperclip configuration and a harmless capability check before task assignment. Do not treat assumed support as available.

## 9. Human approval checkpoints

1. **Before task assignment:** Human approves this blueprint and supplies/approves business content and assets, or approves neutral placeholder content. Architect records these decisions in the Paperclip task.
2. **Before implementation:** Architect verifies the section 8 prerequisites and posts the final scoped instructions; human approves any unresolved consequential choice such as public business identity, visual direction, or use of supplied assets.
3. **Before merge:** Human reviews the preview and implementation evidence, then explicitly approves or requests revisions. Coding Agent does not merge autonomously.
4. **Before publication:** Deployment is outside scope. Any future publishing requires a separate plan and explicit human approval.

## 10. Implementation sequence

1. **Readiness (Architect):** inspect repository and Paperclip setup; confirm Coding Agent, runtime, repository access, branch policy, Node/pnpm versions, browser availability, and review path. Resolve any unknown that affects execution.
2. **Content/design approval (Human + Architect):** approve business facts, service list, contact details, assets, and a concise visual direction. If no details are available, authorize placeholder copy and label it as such.
3. **Task handoff (Architect):** create/refresh one implementation task with this blueprint or an approved excerpt, acceptance criteria, repository/branch info, files/assets, exact commands, and deliverables. Assign existing Coding Agent.
4. **Bootstrap (Coding Agent):** inspect repo guidance, verify tool versions, create/confirm Vite React TypeScript project, pin pnpm, install dependencies, add scripts and lockfile, and report any mismatch before scope-changing work.
5. **Structure and shared shell:** implement app entry, shared header/footer/layout, responsive navigation, base typography/color/spacing and focus styles.
6. **Pages:** implement Home, Services, About, and Contact from approved facts/copy. Keep content data local and minimal.
7. **Contact interaction:** implement semantic labeled fields and client-side validation; show an explicit “demo only; no message is sent” notice and local status. No network request.
8. **Smoke test and review:** add Playwright config/spec, run build and tests, manually inspect desktop/mobile preview, fix issues, and capture evidence.
9. **Handoff:** Coding Agent commits feature branch and posts exact commands/results, commit, file summary, preview, test evidence, and limitations to Paperclip.
10. **Acceptance:** Architect checks evidence/diff against acceptance criteria, asks for corrections if needed, and presents the preview/diff for human approval. Stop before merge or deployment until approved.

## 11. Decision log and unresolved verification

- Baseline stack is as provided: React, TypeScript, Vite, Node.js 24, pnpm, Git, Playwright.
- Pilot is static/client-side only. Contact form does not deliver messages.
- Suggested branch and viewport dimensions are defaults, subject to existing repository policy and available preview tooling.
- Exact pnpm version, content/assets, existing repository conventions, Coding Agent capabilities, and Paperclip preview/artifact integrations remain to be verified before implementation.
