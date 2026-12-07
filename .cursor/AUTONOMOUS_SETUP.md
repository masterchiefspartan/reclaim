# Autonomous Coding Setup

This folder contains automation helpers that are safe and non-invasive.
They do not change app code unless explicitly invoked by you.

## Files Overview

### Core Workflow

- `AUTONOMOUS_RUNBOOK.md` - Complete nightly workflow guide
- `NIGHTLY_PRD_QUEUE.md` - Queue of features to implement

### Commands (in `commands/`)

| File                   | Purpose                            |
| ---------------------- | ---------------------------------- |
| `preflight-check.md`   | Pre-sleep verification checklist   |
| `overnight-run.md`     | Core implementation workflow       |
| `implement-feature.md` | Step-by-step implementation phases |
| `quality-gate.md`      | Post-implementation safety checks  |
| `error-recovery.md`    | What to do when stuck              |
| `postflight-review.md` | Morning review process             |
| `rollback-plan.md`     | When things go wrong               |
| `codereview.md`        | Detailed code review checklist     |

### Templates (in `templates/`)

- `prd-template.md` - PRD template for consistent specs
- `prd-intake-checklist.md` - Checklist before writing PRD

### PRDs (in `prds/`)

- Store dated PRDs here: `PRD_YYYY-MM-DD_feature-name.md`

## Quick Start: Overnight Run

1. **Pick feature** from `NIGHTLY_PRD_QUEUE.md`
2. **Create PRD** using `templates/prd-template.md`
3. **Run pre-flight** - `commands/preflight-check.md`
4. **Attach in Cursor:**
   - `@.cursor/commands/overnight-run.md`
   - `@.cursor/commands/error-recovery.md`
   - Your PRD file
   - `@.cursorrules`
5. **Use prompt:**
   ```
   Implement the attached PRD using the overnight workflow.
   Stay strictly within PRD scope.
   Follow @.cursorrules and quality-gate checks.
   If you hit a blocking error, follow error-recovery.md.
   ```
6. **Morning:** Run `commands/postflight-review.md`

## Safety Notes

- No app code is modified by these files directly
- All changes are scoped to `.cursor/`
- Always use feature branches for overnight work
- You can delete these files at any time
