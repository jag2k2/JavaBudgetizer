# Architecture Decision Records (ADRs)

This directory contains Architecture Decision Records for JavaBudgetizer.

## ADR Index
- [001 - ADR Governance and Template Standard](001-adr-governance-and-template-standard.md)

## ADR Status Values
- Proposed: discussed but not yet accepted
- Accepted: approved and in force
- Superseded: replaced by a newer ADR

## ADR Template
This repository uses Michael Nygard ADR style as the baseline, with a required Y-Statement extension.

Use this structure for new ADRs:
- Title
- Status
- Context
- Problem
- Decision
- Consequences
- Y-Statement
- Boundary Tests (links to application test files that enforce the decision boundaries)
- Guardrails for Future Changes

Y-Statement format:
- In the context of <use case/user need>
- Facing <problem/constraint>
- We decided for <option>
- To achieve <quality/benefit>
- Accepting <trade-off/consequence>
