# Overnight Implementation Run

#

# Use this for a controlled "hands-off" implementation.

# Attach this file, your PRD, and error-recovery.md, then ask Cursor to proceed.

## Scope Guardrails (Non-Negotiable)

Before starting, verify the PRD is within these limits:

- **Max files created:** 10
- **Max files modified:** 15
- **Max lines added:** 2000
- **Max new dependencies:** 2

If PRD exceeds limits, STOP and request it be split.

## Stage 1: Planning (no code)

1. Read the PRD end-to-end.
2. List all files to be created or modified.
3. Verify file count is within guardrails.
4. Identify dependencies and potential breaking changes.
5. List open questions or ambiguities.
6. Output a short implementation plan.

**IMPORTANT:** For overnight runs (no human to approve), proceed to Stage 2 immediately after planning unless there are blocking ambiguities.

## Stage 2: Implementation

Implement in strict order:

1. **Types** (`src/types/`) - Define interfaces first
2. **Services** (`src/services/`) - API/backend integration
3. **Hooks** (`src/hooks/`) - State management logic
4. **Components** (`src/components/`) - Reusable UI pieces
5. **Screens** (`src/screens/`) - Full screen compositions
6. **Navigation** - Add routes if needed

For each file:

- Implement loading, empty, error, and success states
- Add error handling with try/catch
- Include accessibility labels
- Use StyleSheet.create() for styles

## Stage 3: Error Handling

If you encounter a blocking error:

1. Refer to `@.cursor/commands/error-recovery.md`
2. Document the error in your final report
3. If fixable within scope: fix and continue
4. If requires out-of-scope changes: STOP and document

**DO NOT** modify files outside the PRD scope to fix errors.

## Stage 4: Verification

Run these checks mentally (or via commands if available):

1. Follow `@.cursorrules` security and code quality rules
2. Verify against `@.cursor/commands/quality-gate.md` checklist:
   - [ ] All functions typed
   - [ ] No `any` types
   - [ ] All async has try/catch
   - [ ] Loading/empty/error states exist
   - [ ] No hardcoded secrets
3. Run `@.cursor/commands/codereview.md` considerations

## Stage 5: Report (Required)

Provide this EXACT structure at the end:

```markdown
# Overnight Run Summary

## Status: [COMPLETE | PARTIAL | BLOCKED]

## Files Created

- `path/to/file.tsx` - [purpose]

## Files Modified

- `path/to/file.tsx` - [what changed]

## Dependencies Added

- [package-name] - [why needed]

## Assumptions Made

- [assumption 1]
- [assumption 2]

## Testing Suggestions

- [ ] Test [scenario 1]
- [ ] Test [scenario 2]

## Known Limitations

- [limitation 1]

## Blocking Issues (if any)

- [issue description]

## Quality Gate Checklist

- [x] All functions typed
- [x] No `any` types
- [x] Error handling complete
- [x] UI states implemented
- [x] No hardcoded secrets
```

## Failure Modes

**STOP and report if:**

- PRD has blocking ambiguities
- Implementation requires out-of-scope changes
- Same error occurs 3+ times
- Security-sensitive code needs modification
- You need to delete existing features
