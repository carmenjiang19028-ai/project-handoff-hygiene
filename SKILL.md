---
name: project-handoff-hygiene
description: Use when initializing or repairing a large project that involves multiple Codex threads, agents, workstreams, long context, slow/crashing conversations, repeated backups, snapshot bloat, raw asset mirrors, or handoff confusion. Helps create lightweight shared dashboards, context recovery prompts, decision logs, blocker lists, and backup hygiene rules without copying private project data into the skill.
---

# Project Handoff Hygiene

Use this skill to keep large AI-assisted projects from becoming slow, duplicated, or hard to resume.

Core goal: separate reusable workflow from project-specific facts.

- The skill provides the method.
- The project files hold the facts.

Do not store customer data, account data, project secrets, private paths, or project-specific status inside this skill.

## When To Use

Use this skill when the user asks to:

- set up shared context for a large project
- coordinate several Codex threads or specialist agents
- reduce token usage from old conversations
- recover context after a slow or crashing thread
- prevent repeated backups or huge snapshot folders
- create a fresh-thread restore prompt
- make a lightweight handoff system for ongoing workstreams

## Default File Set

Create or update these files inside the target project:

- `AGENTS.md`
- `shared/PROJECT_DASHBOARD.md`
- `shared/DECISION_LOG.md`
- `shared/BLOCKERS.md`
- `shared/HANDOFF_RULES.md`
- `logs/handoff-log.md` if the project does not already have one

Use the templates in `assets/` as starting points:

- `assets/AGENTS.template.md`
- `assets/PROJECT_DASHBOARD.template.md`
- `assets/DECISION_LOG.template.md`
- `assets/BLOCKERS.template.md`
- `assets/HANDOFF_RULES.template.md`

## Workflow

1. Identify the target project root.
2. Inspect the existing project structure before editing.
3. Check whether similar files already exist; update them instead of creating duplicates.
4. Create a lightweight shared context layer:
   - current status
   - decisions
   - blockers
   - handoff rules
   - restore prompts
5. Add backup and context hygiene rules to `AGENTS.md` or the project-specific instruction file.
6. Verify the new files are small and do not contain private raw data.
7. Give the user the exact first-use prompts for old threads and new threads.

## Shared Context Rules

The shared files should contain:

- current state
- next action
- evidence paths
- owner or workstream
- date of last update

The shared files should not contain:

- screenshots
- base64 data
- full web pages
- large logs
- long transcripts
- full source files
- raw customer data
- secrets, tokens, cookies, private account details

When evidence is needed, write a short conclusion and link the local path.

## Backup Hygiene Rules

Before changing backup behavior, inspect the project first.

Common bloat sources:

- repeated snapshot folders
- raw asset mirrors
- screenshots and screen recordings
- exported browser pages
- build outputs
- dependency folders
- cache folders
- old archives copied into new backups

Common exclude candidates:

- `node_modules/`
- `.git/`
- `.cache/`
- `cache/`
- `.next/`
- `dist/`
- `build/`
- `tmp/`
- `temp/`
- `screenshots/`
- `recordings/`
- `raw-desktop-copy/`
- `raw-source/`
- `source-materials/raw-desktop-copy/`
- `backups/snapshots/`

Do not delete large folders immediately. First:

1. Identify the bloat source.
2. Patch or document the backup rule that caused it.
3. Create or verify one fresh small backup if the project uses backups.
4. Record cleanup candidates.
5. Ask for confirmation before deletion unless the user already authorized cleanup.

## Token Hygiene Rules

Prefer small durable files over long chat history.

For old overloaded threads, give this prompt:

```text
Follow the project handoff hygiene rules. Sync only your current status into the shared dashboard. Do not continue new work in this old thread.
```

For new clean threads, give this prompt:

```text
Follow the project handoff hygiene rules. Restore context from the shared dashboard, decision log, blockers, and handoff log, then wait for my next authorization.
```

## Validation

After setup, verify:

- all shared files exist
- each shared file is small
- no private path, secret, base64, screenshot dump, or long raw content was inserted
- backup rules do not recursively include old snapshots
- the user has a simple restore prompt

Keep the final answer short: list created files, how to use them, and any risk that still needs user confirmation.
