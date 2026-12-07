# Pre-Flight Check (Run Before Overnight)

#

# Run this BEFORE starting any overnight implementation.

# Ensures the codebase is ready for autonomous work.

## 1. Git State Verification

Run these commands and verify the output:

```bash
# Should show clean working directory (or only expected changes)
git status

# Should be on main or a clean feature branch
git branch --show-current

# Ensure no uncommitted changes that could conflict
git stash list
```

**Expected:** Clean working directory or intentionally staged changes only.

## 2. Create Feature Branch

```bash
# Create a dated feature branch for tonight's work
git checkout -b overnight/YYYY-MM-DD-feature-name
```

**Why:** Isolates overnight changes for easy review/rollback.

## 3. Dependency Check

```bash
# Ensure dependencies are installed
npm install

# Check for security vulnerabilities
npm audit
```

**Expected:** No critical vulnerabilities.

## 4. TypeScript Compilation Check

```bash
# Should complete with no errors
npx tsc --noEmit
```

**Expected:** Exit code 0, no type errors.

## 5. Lint Check

```bash
# Should pass or show only pre-existing warnings
npm run lint
```

**Expected:** No new errors.

## 6. Environment Validation

Verify `.env` exists and has required keys:

```bash
# Check .env exists
ls -la .env

# Verify required keys (don't print values)
grep -E "^(EXPO_PUBLIC_|FIREBASE_)" .env | cut -d= -f1
```

**Expected:** All required environment variables are set.

## 7. PRD Validation

Before attaching PRD, verify it has:

- [ ] Clear objective (1 sentence)
- [ ] User story
- [ ] Functional requirements with checkboxes
- [ ] Files to create/modify listed
- [ ] UI states specified (loading, empty, error, success)
- [ ] Acceptance criteria

## 8. Scope Limits (Guardrails)

For overnight runs, set these limits:

- **Max files created:** 10
- **Max files modified:** 15
- **Max lines added:** 2000
- **Max new dependencies:** 2

If the PRD requires more, split it into multiple nights.

## 9. Checkpoint File Setup

Create a progress file:

```bash
echo "# Overnight Progress - $(date +%Y-%m-%d)" > .cursor/OVERNIGHT_PROGRESS.md
echo "- Started: $(date)" >> .cursor/OVERNIGHT_PROGRESS.md
echo "- PRD: [PRD filename]" >> .cursor/OVERNIGHT_PROGRESS.md
echo "- Status: IN_PROGRESS" >> .cursor/OVERNIGHT_PROGRESS.md
```

## Pre-Flight Checklist

- [ ] Git working directory is clean
- [ ] Created feature branch `overnight/YYYY-MM-DD-*`
- [ ] `npm install` completed successfully
- [ ] `npx tsc --noEmit` passed
- [ ] PRD is complete and scoped
- [ ] Scope is within guardrails
- [ ] Progress file created

## Ready to Start

Once all checks pass, use the nightly prompt:

```
Implement the attached PRD using @.cursor/commands/overnight-run.md workflow.
Stay within scope. Follow @.cursorrules and run quality-gate checks.
If you encounter a blocking error, document it and stop.
```
