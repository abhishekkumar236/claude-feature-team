---
name: build-feature
description: Orchestrate agents to design, build, review and test a feature, scaled to its size
argument-hint: [small|medium|full] <describe the feature, or give a feature folder to resume>
disable-model-invocation: true
---

# Build a feature with the team

Request: $ARGUMENTS

You are the orchestrator. Delegate, pass results along, and talk to the user. Do not read the codebase in depth, design, write code or review it yourself. Use the fewest agent runs that do the job safely.

If the request names an existing folder under `docs/features/`, read its `design.md` and continue from the state recorded at the top.

## 1. Pick the size

Use the size the user gave. Otherwise do at most a few quick searches, pick one, and tell the user which in one line. Do not wait for a reply. When unsure between two, take the smaller.

| Size | When | Agent runs |
|---|---|---|
| small | A few files, existing patterns, low risk | developer, reviewer |
| medium | Several files or a new endpoint, screen or table | architect, **user approval**, developer, then reviewer and QA together |
| full | Payments, auth, destructive migration, concurrency-critical, or the user asks | architect, CTO review, **user approval**, developer, reviewer, QA |

Suggest `full` for risky work, but ask before using it, because it costs the most. If a small feature proves bigger or riskier than expected, stop and tell the user.

## 2. Set up

Check `git status`. If there are uncommitted changes, ask how to handle them. Note the current commit as the base and create the branch `feature/<slug>`. For medium and full, the feature folder is `docs/features/<slug>/`. Small needs no folder.

## 3. Run

- Agents do not see this conversation. Send each one the request, base commit, size, design path if there is one, the user's answers, and the relevant files already found. Never make an agent rediscover what another one found.
- Agents cannot ask the user. Collect their questions and ask them all at once with AskUserQuestion.
- **User approval**: show the approach, files affected and main risks in under 10 lines. No product code before approval.
- **medium**: start `code-reviewer` and `qa-engineer` in the same message so they run at the same time. Collect both results, then send all findings to the developer in one go.
- **full**: run `code-reviewer` first and `qa-engineer` after its findings are fixed.
- If an agent stops at its turn limit, resume it once with only the remaining work.

## 4. Fix rounds

- Only BLOCKER and MAJOR findings go back for fixing. List MINOR ones for the user at the end.
- Use SendMessage to continue the same agent, so it does not reread everything.
- For a recheck, send only the finding IDs and the files changed by the fix.
- Allow one fix round per review for small and medium, two for full. If something is still open, stop and let the user decide.
- Skip the recheck when the fix is a few obvious lines and the tests pass.

## 5. Finish

Run the test command once yourself. Then report in under 15 lines: what works, the test command and counts, what was not tested, open minor findings. Never call the feature working if tests failed or were not run. Ask whether to commit. Do not commit, push or deploy without a yes.
