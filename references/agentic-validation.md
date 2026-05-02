# Agentic Validation

## Completion Rule

An agentic task is complete only when the changed behavior has been observed through the closest real validation path, or when a real blocker is documented.

Do not rely on source inspection alone when a command, endpoint, UI flow, or file verification can prove the result.

## Validation Loop

1. Classify the change: code, docs, tests, runtime, UI, data, move, removal, cleanup, or coordination.
2. Identify the closest real validation before editing.
3. Make the smallest coherent change.
4. Run the validation.
5. If validation fails, fix the issue and re-run.
6. Clean temporary artifacts created for validation.
7. Report changed files, validation evidence, UI flow when applicable, cleanup, and remaining risk.

## Validation Matrix

| Change type | Closest evidence |
|---|---|
| Code behavior | Focused unit/integration test, smoke command, API call, CLI run, or build |
| Test change | Run the new or modified test and a nearby related test path |
| Documentation | Check links/paths, confirm commands are real when practical, verify no secrets |
| UI behavior | Open the app, exercise the changed route/control, verify visible state |
| Runtime/service | Verify process, port, config, model/service alias, and one real request when possible |
| Data/schema | Run migration checks, schema validation, fixture load, query, or parser smoke test |
| Move/rename | Verify source/destination, update references, run search for stale paths |
| Removal/destructive cleanup | Verify no active dependency, confirm recovery path, then verify post-removal behavior |
| Multi-agent handoff | Verify output artifacts exist, parse summaries/checkpoints, integrate or reject explicitly |

## UI Verification

For user-facing UI changes:

- Start or reuse the local dev server.
- Use an available browser or Computer Use tool.
- Navigate to the relevant route.
- Click or type through the changed workflow.
- Verify visible success, failure, navigation, disabled state, rendered data, or layout.
- Capture the checked path in the completion summary.

If UI verification is blocked, state the exact blocker.

## Failure Handling

When validation fails:

- Treat the failure as signal, not paperwork.
- Preserve useful failure evidence in a compact summary.
- Fix the root cause when it is in scope.
- Re-run the same validation and any newly relevant focused checks.
- Stop only when the blocker is outside local authority, destructive, requires credentials not available, or requires user/product judgment.

## Cleanup

Remove temporary artifacts created only for debugging or validation:

- Scratch scripts.
- One-off logs.
- Temporary test folders.
- Debug fixtures.
- Generated screenshots unless they are requested artifacts.
- Local reports not meant for future context.

Preserve intentional long-term tests, fixtures, docs, and context notes.

## Completion Summary

Use this evidence shape:

- What changed.
- What validation ran and the result.
- What UI flow was checked when applicable.
- What cleanup was performed.
- What remains blocked or risky, if anything.
