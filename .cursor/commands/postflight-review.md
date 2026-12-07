# Post-Flight Review (Morning After)

#

# Run this in the MORNING after an overnight implementation.

# Structured review to catch issues before they compound.

## 1. Quick Status Check

```bash
# See what changed overnight
git status

# Count files changed
git diff --stat HEAD~1

# View commit history
git log --oneline -5
```

## 2. Scope Verification

Check if changes stayed within guardrails:

```bash
# Count files changed
git diff --name-only HEAD~1 | wc -l

# Count lines added/removed
git diff --stat HEAD~1 | tail -1
```

**Red flags:**

- More than 15 files modified
- More than 2000 lines added
- Changes outside `src/` directory (unless expected)

## 3. TypeScript Verification

```bash
# Must pass - blocking if it fails
npx tsc --noEmit
```

## 4. Lint Check

```bash
npm run lint
```

## 5. Diff Review Checklist

Open the diff and check for:

- [ ] No hardcoded secrets or API keys
- [ ] No console.log statements (should use logger)
- [ ] All async operations have try/catch
- [ ] Loading, empty, and error states implemented
- [ ] No `any` types without comment explaining why
- [ ] StyleSheet.create() used (no inline styles)
- [ ] Accessibility labels on interactive elements

## 6. Unauthorized Changes Check

Review for changes outside PRD scope:

```bash
# List all changed files
git diff --name-only HEAD~1
```

**Verify each file was expected per the PRD.**

## 7. Security Quick Scan

```bash
# Search for potential secrets (should return nothing)
git diff HEAD~1 | grep -iE "(api_key|secret|password|token)" | head -20

# Check no .env changes
git diff --name-only HEAD~1 | grep -E "\.env"
```

## 8. Smoke Test

Run the app and verify:

- [ ] App launches without crash
- [ ] Navigation to new screens works
- [ ] No obvious visual bugs
- [ ] Error states display correctly

## 9. Update Progress File

```bash
# Mark as reviewed
echo "- Reviewed: $(date)" >> .cursor/OVERNIGHT_PROGRESS.md
echo "- Status: REVIEWED" >> .cursor/OVERNIGHT_PROGRESS.md
```

## 10. Decision Point

Based on review:

### ✅ SHIP IT

All checks pass, changes are within scope.

```bash
# Merge to main
git checkout main
git merge overnight/YYYY-MM-DD-feature-name
git push origin main

# Delete feature branch
git branch -d overnight/YYYY-MM-DD-feature-name
```

### ⚠️ NEEDS FIXES

Minor issues found, fixable quickly.

```bash
# Stay on feature branch, make fixes, then merge
```

### ❌ ROLLBACK

Major issues or out-of-scope changes.

```bash
# Discard the overnight branch
git checkout main
git branch -D overnight/YYYY-MM-DD-feature-name
```

Document what went wrong in `.cursor/OVERNIGHT_PROGRESS.md` for next time.

## Post-Flight Checklist

- [ ] `tsc --noEmit` passed
- [ ] Lint passed (or only pre-existing warnings)
- [ ] No unauthorized scope changes
- [ ] No security issues in diff
- [ ] App smoke test passed
- [ ] Decision made: SHIP / FIX / ROLLBACK
