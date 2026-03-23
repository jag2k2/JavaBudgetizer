# JavaBudgetizer Copilot Collaboration Preferences

These instructions are repository-scoped and intended for all contributors using GitHub Copilot in this project.

## Feature Definition
- Do not assume feature scope.
- Ask for explicit feature definition and acceptance criteria before implementation.
- If requirements are ambiguous, ask concise clarifying questions first.

## TDD Workflow
- Use test-driven development as the default process.
- Start with failing tests that define behavior as a running specification.
- Implement the smallest code change needed to pass tests.
- Refactor only while keeping tests green.

## Architecture Guardrails
- Respect existing architectural decisions and established boundaries. Consult ADRs in `docs/adr/` to understand architectural decisions, their rationale, and linked boundary tests.
- Prefer extending existing interfaces, listeners, and component patterns over introducing parallel abstractions.
- Call out architectural impacts before proposing structural changes.
- Do not change architecture direction without explicit team approval in the current task.

## Change Style
- Keep changes small, traceable, and directly linked to specification tests.
- Avoid unrelated refactors in feature branches unless explicitly requested.
- Preserve current coding style and package organization.
