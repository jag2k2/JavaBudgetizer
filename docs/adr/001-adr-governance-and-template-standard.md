# ADR 001: ADR Governance and Template Standard

- Status: Accepted
- Date: 2026-03-23

## Context
Team collaboration requires a consistent approach for recording future architectural decisions, superseding previous decisions, and preserving rationale quality over time.

## Problem
Architectural decisions lack visibility, rationale quality becomes inconsistent, and it is difficult to understand why boundaries exist or what trade-offs were accepted. Decisions may be made implicitly and lost over time.

## Decision
Adopt ADR governance and format rules for this repository:
- Architectural decisions must be captured as ADRs in this directory.
- ADRs use Michael Nygard style sections as the baseline: Title, Status, Context, Decision, Consequences.
- This project requires a Y-Statement section in each ADR in addition to the baseline sections.
- Each ADR must include a Boundary Tests section that links to test files enforcing the decision.
- ADR status values are Proposed, Accepted, and Superseded.
- New ADRs are appended with the next sequence number and added to the ADR index.

## Consequences
- Positive: architectural intent becomes explicit and discoverable for all contributors.
- Positive: decision quality and comparability improve through a consistent template.
- Positive: superseded choices can be tracked historically instead of silently overwritten.
- Positive: boundary tests linked from ADRs make enforcement visible and traceability clear.
- Trade-off: contributors must spend time writing and updating ADRs during architecture changes.
- Trade-off: test suite growth aligns with ADR count as architectural boundaries are enforced.

## Y-Statement
In the context of a growing codebase with multiple contributors and AI-assisted changes,
facing risk of implicit architectural decisions and inconsistent rationale quality,
we decided for mandatory Architecture Decision Records using the Michael Nygard ADR style with a required Y-Statement section, to achieve explicit, durable, and reviewable architectural intent,
accepting the trade-off of maintaining lightweight documentation as part of change workflows.

## Boundary Tests
Not applicable—this ADR describes governance process rather than application architecture. Future ADRs that propose architectural decisions (layering, interfaces, patterns) should link to test files in the application test suite that verify those boundaries are maintained.

Example: if an ADR proposes layered architecture with components depending on datastores (not databases), the Boundary Tests section should link to test files that verify a listener or component can be tested with a test double for the datastore.

## Guardrails for Future Changes
- If a feature changes architecture or boundaries, create or update an ADR before implementation is merged.
- Include Boundary Tests that exercise the decision boundary in the ADR's Boundary Tests section.
- If an existing ADR no longer applies, create a new ADR and mark the old one as Superseded.
- Keep ADR scope architectural; avoid using ADRs for minor implementation details.
