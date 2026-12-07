# Error Recovery Protocol

#

# What to do when the agent hits a blocking error during overnight runs.

# Include this in overnight prompts for safer autonomous operation.

## Blocking Error Types

### 1. Type Errors

**Symptom:** TypeScript compilation fails.

**Action:**

1. Read the error message carefully
2. Check if it's in code you just wrote or existing code
3. If in new code: fix the type
4. If in existing code: STOP and document - don't modify code outside PRD scope

### 2. Missing Dependencies

**Symptom:** Import fails, module not found.

**Action:**

1. Check if the import path is correct
2. Check if the package exists in package.json
3. If missing, add it: `npm install package-name`
4. Only add dependencies explicitly allowed by PRD or obviously necessary

### 3. Circular Dependencies

**Symptom:** Runtime crash, import errors.

**Action:**

1. STOP implementation
2. Document the circular dependency
3. This requires architectural review - don't try to fix overnight

### 4. API Contract Mismatch

**Symptom:** Service call fails, wrong response shape.

**Action:**

1. Check @BACKEND_PLAN.md for correct contract
2. If backend doesn't exist yet: create mock/stub
3. If contract differs from PRD: document discrepancy, use backend contract

### 5. Navigation Errors

**Symptom:** Screen not found, navigation crashes.

**Action:**

1. Check navigation/types.ts for route definition
2. Add route to AppNavigator.tsx if missing
3. Ensure screen is exported correctly

## Error Documentation Template

When encountering a blocking error, add to the summary:

```markdown
## Blocking Error Encountered

**Error Type:** [Type error | Import error | Runtime error | etc.]
**Location:** [File:line]
**Error Message:**
```

[Paste exact error]

```

**Root Cause (if known):**
[Explanation]

**Action Taken:**
- [ ] Fixed within scope
- [ ] Documented and stopped
- [ ] Created workaround (explain)

**Follow-up Required:**
[What needs to be done next]
```

## Safe Stopping Points

If you must stop mid-implementation, ensure:

1. **No broken imports** - Comment out incomplete imports
2. **No syntax errors** - Code should at least parse
3. **Types compile** - `tsc --noEmit` should pass
4. **Document progress** - List what's done and what remains

## Recovery Prompt

If restarting after an error, use:

```
Resume implementation of [PRD name].
Previous attempt stopped due to: [error description]
Completed so far: [list files created]
Remaining: [list outstanding work]
Continue from Phase [X].
```

## When to STOP (Non-Negotiable)

**STOP immediately and document if:**

1. Error requires changes to files outside PRD scope
2. Error suggests architectural issue (circular deps, missing core feature)
3. Error requires backend changes not in scope
4. You've attempted the same fix 3 times without success
5. Error involves authentication or security logic
6. Error would require deleting existing user-facing features

**Stopping is better than breaking things.**
