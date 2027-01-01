# Development Workflow

## 1. Standard feature workflow

1. Planner reads the requirements and inspects the existing code.
2. Planner writes a bounded implementation plan:
   - goal and non-goals;
   - affected files/modules;
   - data and security implications;
   - tests to write;
   - acceptance criteria;
   - risks and open questions.
3. Owner reviews and approves the plan.
4. Coder implements using TDD.
5. Auditor independently reviews the diff and test evidence.
6. Coder fixes findings.
7. Owner approves commit/merge/deployment.

## 2. TDD cycle

For each behavior:
1. Write a focused test that expresses expected behavior.
2. Run it and confirm it fails for the expected reason.
3. Implement the minimum change.
4. Run the focused test and confirm it passes.
5. Refactor without changing behavior.
6. Run related tests, type checking and linting.

Do not write implementation first and tests afterwards except when adding characterization tests for existing behavior under an owner-approved plan.

## 3. Quality gates

Before a task is considered complete:
- tests pass;
- TypeScript checks pass;
- ESLint passes;
- formatting is applied;
- production build succeeds;
- no secrets are present in the diff;
- documentation is updated when architecture or behavior changes;
- Auditor findings are resolved or explicitly accepted by the owner.

Exact npm scripts must be established by the initial project scaffold and documented in `README.md`. Do not invent script names before they exist.

## 4. Git workflow

- Use small, descriptive commits.
- Do not commit generated secrets, local databases, build output or `.env`.
- Use feature branches for substantial changes.
- Review `git diff` before committing.
- Do not push, merge or deploy without owner approval.
- Keep migrations in version control.

## 5. Local and production environments

- Local development uses local D1 and test credentials.
- Automated tests must never access production D1.
- Production credentials are configured only in Cloudflare secrets/settings.
- Deployment is a separate approved action.
- Verify the deployed application after release.

## 6. Owner communication

Explain technical work in Spanish, step by step, with plain-language summaries. Ask one focused question when a decision blocks progress. Do not overwhelm the owner with implementation detail that is not needed for approval.
