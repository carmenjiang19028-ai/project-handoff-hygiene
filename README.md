# Project Handoff Hygiene

A Codex skill for lightweight project handoff, context recovery, and backup bloat prevention in large AI-assisted projects.

## What It Solves

Large AI-assisted projects often become hard to use because:

- old threads get slow or expensive
- multiple workstreams lose track of each other
- project state lives only in chat history
- screenshots, logs, and raw exports bloat context
- repeated backups copy raw assets again and again

This skill creates a small durable project layer:

- `AGENTS.md`
- `shared/PROJECT_DASHBOARD.md`
- `shared/DECISION_LOG.md`
- `shared/BLOCKERS.md`
- `shared/HANDOFF_RULES.md`
- `logs/handoff-log.md`

## How To Use

Install or copy this skill into your Codex skills folder, then ask:

```text
Use $project-handoff-hygiene to initialize lightweight shared context, handoff rules, and backup hygiene for this large project.
```

For old overloaded threads:

```text
Follow the project handoff hygiene rules. Sync only your current status into the shared dashboard. Do not continue new work in this old thread.
```

For new clean threads:

```text
Follow the project handoff hygiene rules. Restore context from the shared dashboard, decision log, blockers, and handoff log, then wait for my next authorization.
```

## Design Principle

The skill provides the method.  
Your project files hold the facts.

Do not store customer data, secrets, private paths, or project-specific status inside the skill itself.

## License

MIT
