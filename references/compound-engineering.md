# Compound Engineering

## Definition

Compound engineering coordinates several engineering surfaces into one working result: code, docs, tests, runtimes, UI, data, external services, and agents.

The standard is integration, not activity. A set of partial outputs is not complete until the combined system works or the blocker is explicit.

## Decomposition

Start by defining:

- User goal and acceptance criteria.
- System boundary and owned repos/workspaces.
- Components involved.
- Data flow and control flow.
- Critical path.
- Independent sidecar tasks.
- Validation evidence for the integrated result.

Split work by ownership boundaries, not by vague topics.

## Parallelism

Parallelize only when tasks are independent enough to avoid conflict:

- Distinct modules or file sets.
- Read-only exploration questions with separate scopes.
- Verification that can run while implementation continues.
- Documentation or test work that does not depend on unfinished code.

Keep tightly coupled or urgent blocker work in the primary path.

## Agent Task Packet

For each delegated task or handoff, provide:

- Objective.
- Files/modules owned.
- Files/modules to avoid editing.
- Required context files.
- Constraints from governing docs.
- Validation command or observable check.
- Expected output format.
- Deadline or timeout when relevant.

Example:

```text
Own only src/api/session.ts and tests/session.test.ts.
Implement token refresh handling using existing auth helpers.
Do not edit UI files.
Run npm test -- tests/session.test.ts.
Return JSON with status, changed_paths, validation, decisions, blockers.
```

## Integration

After sidecar tasks return:

- Inspect changed paths and summaries.
- Resolve conflicts intentionally.
- Run integrated validation, not only each subtask's validation.
- Update shared context with final decisions, not every intermediate attempt.
- Remove temporary handoff files unless local policy preserves them.

## Model And Effort Selection

Use faster or cheaper agents for:

- Simple bounded edits.
- File inventory.
- Focused test runs.
- Mechanical docs cleanup.

Escalate to stronger or longer-running agents for:

- Cross-cutting architecture.
- Long-context repo analysis.
- Security-sensitive review.
- Complex debugging.
- Multi-component integration.

The model choice is secondary to task packet quality and validation evidence.

## Compound Completion

The combined result is complete when:

- All required components are integrated.
- The closest end-to-end validation passes or a real blocker is documented.
- Context and docs reflect the final state.
- Temporary artifacts are cleaned.
- The final summary names changed surfaces, validation, and remaining risk.
