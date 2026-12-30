# Feature team for Claude Code

`/build-feature` runs a team of agents, scaled to the size of the feature.

## Install or update

Unzip, then from the folder that contains `feature-team`:

```bash
mkdir -p ~/.claude
cp -r feature-team/agents feature-team/skills ~/.claude/
```

This replaces the earlier version. For one project only, copy into that project's `.claude/` folder instead. If you installed there before, update it there. Restart Claude Code afterwards.

## Use

```
/build-feature small Add a "copy link" button to the share dialog
/build-feature medium Add password reset by email. Links expire after 30 minutes.
/build-feature full Add card payments
```

Leave the size out and the orchestrator picks one.

| Size | Agent runs before any fixes |
|---|---|
| small | developer, reviewer |
| medium | architect, developer, then reviewer and QA together |
| full | architect, CTO review, developer, reviewer, QA |

Medium and full ask for your approval before any code is written.

## Keep it cheap

- Name the files or folder involved in your request if you know them.
- Put the test, lint and run commands in the project's `CLAUDE.md`.
- Start each feature in a fresh session.
- For the lowest cost, change `model: opus` to `sonnet` in `lead-architect.md`.
- For a one-file change, skip this and ask Claude Code directly.
