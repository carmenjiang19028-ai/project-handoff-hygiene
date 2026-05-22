# Project Working Rules

Scope: this project and its subdirectories.

## Start Protocol

Before working on this project, read:

- `shared/HANDOFF_RULES.md`
- `shared/PROJECT_DASHBOARD.md`
- `shared/DECISION_LOG.md`
- `shared/BLOCKERS.md`
- `logs/handoff-log.md`

If the task belongs to a specific workstream, also read that workstream's map, brief, or latest handoff file.

## Context Hygiene

- Treat shared project files as the source of current context, not old chat history.
- Do not paste screenshots, base64 data, long logs, full web pages, or full source files into shared context files.
- Use short conclusions and local file paths as evidence.
- Keep shared files small enough to read quickly in a fresh thread.

## Backup Hygiene

- Do not repeatedly copy raw asset mirrors, cache folders, dependency folders, old snapshots, or build outputs into new backups.
- Before deleting large folders, identify the bloat source, patch the backup rule, verify a fresh small backup if needed, and record cleanup candidates.
- Do not delete project data without explicit user approval unless the user has already authorized cleanup.

## Production Safety

Do not modify live production systems, paid ads, DNS, analytics, CRM, payment, email, or customer-facing systems without explicit user authorization.

## End Protocol

When a meaningful step is completed:

- Update the relevant section in `shared/PROJECT_DASHBOARD.md`.
- Add a decision to `shared/DECISION_LOG.md` if a durable decision was made.
- Update `shared/BLOCKERS.md` if something is blocked or needs user confirmation.
- Append a short entry to `logs/handoff-log.md` when there is a handoff-worthy result.
