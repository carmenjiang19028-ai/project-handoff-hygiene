# Project Handoff Hygiene

A lightweight Codex skill for keeping large AI-assisted projects resumable, handoff-ready, and free from context or backup bloat.

## Why This Exists

AI-assisted projects often become hard to continue for boring but expensive reasons:

- old threads get slow, costly, or fragile
- current project state lives only in chat history
- multiple agents or threads lose track of each other
- screenshots, logs, raw exports, and copied pages bloat context
- repeated backups quietly duplicate source folders and raw assets
- fresh threads ask the same setup questions again

The fix is not a bigger chat. The fix is a small durable project layer.

## What This Skill Creates

Use this skill to add a lightweight operating layer to a project:

- `AGENTS.md`
- `shared/PROJECT_DASHBOARD.md`
- `shared/DECISION_LOG.md`
- `shared/BLOCKERS.md`
- `shared/HANDOFF_RULES.md`
- `logs/handoff-log.md`

The skill provides the method. Your project files hold the facts.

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

## Free Skill, Paid Help

This repository is the free starting point.

The commercial value is not the Markdown files themselves. It is the cleanup work: turning a messy AI-assisted project into a clear, resumable system that another thread, agent, or teammate can continue without re-discovering everything from scratch.

Possible paid service:

```text
AI Project Handoff & Cleanup Audit
```

Outcome:

```text
Turn a messy long AI project into a clean shared dashboard, decision log, blocker list, handoff rules, restore prompt, and backup hygiene plan.
```

Good fit if a project has:

- long slow AI threads
- unclear current status
- repeated backups or huge folders
- multiple agents that do not share progress
- no clean way to start a fresh thread
- important decisions trapped in chat history

## Design Rules

Do not store customer data, account data, secrets, private paths, screenshots, or project-specific status inside the skill itself.

Keep reusable workflow in the skill. Keep project-specific facts in the target project.

## License

MIT
