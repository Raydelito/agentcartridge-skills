---
name: before-you-build-plan
description: Writes a PLAN.md and an AGENTS.md before a coding agent starts a new project or a large feature, fixing the goal, locked stack, v1 scope, non-goals, milestones, a stop-the-loop rule and what "done" means. Use when starting a new app or feature with an AI coding agent, when an agent keeps changing direction or switching stacks, or when the user asks for a project plan or agent rules.
license: MIT
metadata:
  source: https://agentcartridge.com/rules/before-you-build
---

# Before you build: plan and rules

Source: the free Before You Build plan and rules generator at https://agentcartridge.com/rules/before-you-build

Without a written goal, scope and stack, a coding agent can change direction, swap libraries or keep retrying the same fix. This skill produces two files for the project root:

- `PLAN.md`: the goal, the locked stack, v1 scope, non-goals, milestones, the stop-the-loop rule and what "done" means.
- `AGENTS.md`: the working rules, the do-not-touch list and the same definition of done.

## Steps

1. Gather the answers. If the user hasn't given them, ask these five questions and wait:
   1. What are you building, and who is it for?
   2. Which coding agent or agents will be used?
   3. Which stack should the agent lock to (language, framework, styling)?
   4. What must not break or change?
   5. How should the agent verify its work before saying "done"?
2. If the project already exists, read its config files (`package.json`, lockfile, framework config, existing rules files) so the locked stack and the check commands match what is really there.
3. Write `PLAN.md` and `AGENTS.md` in the project root using the templates below. Replace every placeholder with the user's answers. Don't invent scope, features or stack choices the user didn't give; leave a clearly marked placeholder and ask instead.
4. Adjust the check commands to the scripts the project actually has. If a command doesn't exist, say so rather than adding one.
5. If an `AGENTS.md` already exists, don't overwrite it. Show the user the proposed additions and ask how to merge them.
6. For Claude Code, if a `CLAUDE.md` exists, suggest starting it with the line `@AGENTS.md` so Claude Code reads the shared rules.
7. Show both files to the user before any building starts.

## PLAN.md template

```markdown
# PLAN: <project name>

Read this file before you start. Follow AGENTS.md for the working rules.

## Goal

<one or two sentences: what it does and for whom>

## Locked stack

- <language, with strict mode if it applies>
- <framework>. Don't switch to another framework.
- Styling: keep the styling approach already in the project.
- Don't switch frameworks, languages or major libraries midway. If a change seems needed, stop and ask first, then record the decision here.

## v1 scope

- <feature>
- <feature>
- Anything not listed here is not part of v1.

## Out of scope (non-goals for v1)

- <non-goal>
- <non-goal>

## Milestones

- [ ] 1. Project set up on the locked stack; it runs or builds with no errors.
- [ ] 2. The main flow from the goal works end to end, even if it looks plain.
- [ ] 3. Each remaining v1 item above works.
- [ ] 4. Checks pass (see "Done means" below) and the changed files are summarized.

Finish one milestone and check it before starting the next. Tick a box only after it has been verified.

## Stop-the-loop rule

If two attempts to fix the same problem fail, stop. Don't rewrite unrelated files, switch libraries or try a third approach. Report the exact error message, what was tried, and wait for a decision.

## Done means

- Typecheck: <command from the project's scripts>
- Lint: <command from the project's scripts>
- Build: <command from the project's scripts>
- Run the tests with <test command> (if the project has tests).
- Summarize the changed files in 3 lines: what changed, how it was checked, and what is left.
- If a fix fails twice, stop and ask instead of looping.

## Must not break or change

- Don't change the database schema, migrations or stored data without asking first.
- Don't install, remove or upgrade packages without approval. Say why a package is needed first.
- Don't edit login, auth, payment or checkout files unless the task asks for it. Ask first.
- Don't delete, skip or weaken working tests to make a check pass.
- Keep files small and focused. Don't refactor code the task didn't ask about.
- Never write API keys, passwords or tokens into code or commit .env files. Use environment variables.
- <anything else the user said must not change>
```

## AGENTS.md template

```markdown
# AGENTS.md: <project name>

These rules apply to every task in this repo. Read PLAN.md first for the goal, scope and milestones.

## Before you change anything

- Read PLAN.md and this file.
- Read the files you plan to change, and the files next to them, before editing.
- For anything bigger than a small fix, write a short plan of the files you will change.

## Locked stack

- <same locked stack as PLAN.md>
- Don't add a second framework, UI library or state library alongside the current one.

## Don't touch without asking

- Don't change the database schema, migrations or stored data without asking first.
- Don't install, remove or upgrade packages without approval. Say why a package is needed first.
- Don't edit login, auth, payment or checkout files unless the task asks for it. Ask first.
- Don't delete, skip or weaken working tests to make a check pass.
- Keep files small and focused. Don't refactor code the task didn't ask about.
- Never write API keys, passwords or tokens into code or commit .env files. Use environment variables.

## Working rules

- Make the smallest change that completes the task. No drive-by refactors.
- Don't invent APIs, settings or package names. Check the code, the lockfile or the official docs.
- Stay inside the v1 scope in PLAN.md. Don't build out-of-scope features.

## Stop-the-loop rule

If two attempts to fix the same problem fail, stop. Don't rewrite unrelated files, switch libraries or try a third approach. Report the exact error message, what was tried, and wait for a decision.

## Done means

- <same checks as PLAN.md>
- Summarize the changed files in 3 lines: what changed, how it was checked, and what is left.
- If a fix fails twice, stop and ask instead of looping.
- Don't say a task is done if a check is failing.
```

## Where the files go

- `PLAN.md`: project root.
- `AGENTS.md`: repo root. Grok Build (formerly Cursor), Codex, Windsurf/Devin Desktop and Lovable read a root `AGENTS.md`. Claude Code reads it on its own when there is no `CLAUDE.md`; if there is one, start `CLAUDE.md` with `@AGENTS.md`.

These files are a starting point. Rules can't guarantee what an agent does; they make the plan and limits explicit, which is easier for the agent to follow and for the user to check.
