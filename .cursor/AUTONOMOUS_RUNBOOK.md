# Autonomous Nightly Runbook

#

# Mode: Nightly one-feature PRDs

# Source of truth: APP_PLAN.md

## Complete Nightly Workflow

### Phase 1: Pre-Flight (Before Sleep) ~15 min

1. **Pick feature** from `.cursor/NIGHTLY_PRD_QUEUE.md`
2. **Create PRD** using `.cursor/templates/prd-template.md`
3. **Save PRD** as `.cursor/prds/PRD_YYYY-MM-DD_feature-name.md`
4. **Run pre-flight checks** - Follow `@.cursor/commands/preflight-check.md`:
   - Verify git is clean
   - Create feature branch: `git checkout -b overnight/YYYY-MM-DD-feature-name`
   - Run `npm install` and `npx tsc --noEmit`
   - Verify PRD is complete and within scope limits
5. **Attach files** in Cursor:
   - `@.cursor/commands/overnight-run.md`
   - `@.cursor/commands/implement-feature.md`
   - `@.cursor/commands/quality-gate.md`
   - `@.cursor/commands/error-recovery.md`
   - Your PRD file
   - `@.cursorrules`

### Phase 2: Launch (Start Overnight Run)

Use this prompt after attaching files:

```
Implement the attached PRD using the overnight workflow.
Stay strictly within PRD scope - do not modify files outside the spec.
Follow @.cursorrules and @.cursor/commands/quality-gate.md checks.
If you hit a blocking error, follow @.cursor/commands/error-recovery.md.
At the end, provide a complete summary of files changed, assumptions, and tests.
```

### Phase 3: Morning Review ~20 min

Follow `@.cursor/commands/postflight-review.md`:

1. **Quick status:** `git status` and `git diff --stat HEAD~1`
2. **Scope check:** Verify file/line counts are within limits
3. **Type check:** `npx tsc --noEmit` (must pass)
4. **Security scan:** Check diff for secrets, unauthorized changes
5. **Smoke test:** Launch app, verify new feature works
6. **Decision:** SHIP / FIX / ROLLBACK

### Phase 4: Merge or Rollback

**If approved:**

```bash
git checkout main
git merge overnight/YYYY-MM-DD-feature-name
git push origin main
git branch -d overnight/YYYY-MM-DD-feature-name
```

**If rejected:**

```bash
git checkout main
git branch -D overnight/YYYY-MM-DD-feature-name
```

## Safety Rules

- One PRD = one feature
- Never batch unrelated changes
- Keep PRDs within scope limits (10 files created, 15 modified, 2000 lines)
- Always use feature branch for overnight work
- Use `quality-gate.md` before marking done
- Use `rollback-plan.md` for anything risky

## Command Reference

| Command                | Purpose                       |
| ---------------------- | ----------------------------- |
| `preflight-check.md`   | Pre-sleep verification        |
| `overnight-run.md`     | Core implementation workflow  |
| `implement-feature.md` | Step-by-step phases           |
| `quality-gate.md`      | Post-implementation checklist |
| `error-recovery.md`    | What to do when stuck         |
| `postflight-review.md` | Morning review process        |
| `rollback-plan.md`     | When things go wrong          |
| `codereview.md`        | Detailed code review          |

## PRD Folder Convention

```
.cursor/prds/PRD_YYYY-MM-DD_feature-name.md
```

Examples:

```
.cursor/prds/PRD_2026-01-31_processing-screen.md
.cursor/prds/PRD_2026-02-01_celebration-screen.md
```
