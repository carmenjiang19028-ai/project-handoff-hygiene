# Project Handoff Rules

Last updated: [YYYY-MM-DD]

This project uses lightweight shared files instead of long chat history.

## Start Every Thread

Read:

1. `shared/PROJECT_DASHBOARD.md`
2. `shared/DECISION_LOG.md`
3. `shared/BLOCKERS.md`
4. `logs/handoff-log.md`

Then read only the files relevant to the current workstream.

## End Every Meaningful Step

- Update your section in `shared/PROJECT_DASHBOARD.md`.
- Add durable decisions to `shared/DECISION_LOG.md`.
- Add unresolved issues to `shared/BLOCKERS.md`.
- Add a short handoff entry to `logs/handoff-log.md` if another thread will need the result.

## What Not To Put In Shared Files

- screenshots
- base64
- full logs
- full web pages
- full source files
- secrets
- private customer data
- raw exported data dumps

## Old Thread Sync Prompt

```text
Follow the project handoff hygiene rules. Sync only your current status into the shared dashboard. Do not continue new work in this old thread.
```

## New Thread Restore Prompt

```text
Follow the project handoff hygiene rules. Restore context from the shared dashboard, decision log, blockers, and handoff log, then wait for my next authorization.
```
