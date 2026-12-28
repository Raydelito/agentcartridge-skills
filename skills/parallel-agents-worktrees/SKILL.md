---
name: parallel-agents-worktrees
description: Runs several coding agents or parallel tasks in separate git worktrees so they don't overwrite each other, sets up each fresh checkout, and merges the results one at a time with tests after each merge. Use when starting parallel agents, subagents or best-of-n runs on the same repository, when asked to work in a worktree, or when combining results from parallel branches.
license: MIT
metadata:
  source: https://agentcartridge.com/rules/parallel-agents
---

# Parallel agents in git worktrees

Source: the free parallel agents rules at https://agentcartridge.com/rules/parallel-agents, checked against Cursor's worktrees and CLI docs, Claude Code's worktrees and parallel-agent docs, and the official git-worktree documentation on November 11, 2026. Where those docs give no rule, this skill says so.

## Isolate each agent

- Give each agent its own git worktree: a separate working directory and branch that shares the same repository. Do not let two agents edit the same working tree at once.
- Git refuses to check out a branch that is already checked out in another worktree unless `--force` is passed. Do not use `--force` to share a branch across worktrees.
- If worktrees are not available (for example, Claude Code's agent teams do not isolate teammates in worktrees), partition the work so each agent owns a different set of files. The docs do not require a specific folder-naming scheme.

## How to start a worktree

- Cursor / Grok Build, Agents Window: start or move an agent into a worktree. The tool creates a separate checkout for that agent.
- Cursor / Grok Build, IDE: `/worktree` for one isolated run. `/best-of-n` runs the same task across multiple models, each in its own worktree; it does not merge the results back.
- Cursor CLI: `agent --worktree [name]`. Checkouts go under `~/.cursor/worktrees/`.
- Claude Code: `claude --worktree <name>` or `-w`. By default the worktree is created under `.claude/worktrees/` at the repo root, on a new branch. Add `.claude/worktrees/` to `.gitignore`. You can also ask Claude to work in a worktree, or set `isolation: worktree` on a custom subagent.
- Manual, any tool: `git worktree add -b <branch> <path>`, then open that folder in the tool. List worktrees with `git worktree list`.

Before changing files, report the worktree path and branch you are working in, and confirm you are not editing the main checkout.

## Set up the fresh checkout

- A worktree is a fresh checkout, so install dependencies there. Do not symlink `node_modules` or other dependencies into the worktree; it can affect the main checkout.
- Cursor: setup commands can go in `.cursor/worktrees.json` (`setup-worktree`, or OS-specific keys), typically a package install and then copying `.env` from `$ROOT_WORKTREE_PATH`.
- Claude Code: initialize the environment in the worktree, or add a `.worktreeinclude` file (gitignore syntax) so gitignored files such as `.env` are copied in automatically.
- Don't add or change hook or settings files without asking first.

## After the agent finishes

- Review the result in the worktree, then commit and open a pull request from that checkout, or bring the changes back into the main checkout (Cursor: `/apply-worktree`).
- `/best-of-n` compares runs only. The user picks a winner, then commits or applies it.
- Merge one worktree at a time. After each merge, re-run the project's tests. The docs do not prescribe a merge order or a required test command; don't skip the tests the project already has.
- If two branches both changed the lockfile or shared config (`package-lock.json`, `pnpm-lock.yaml`, `tsconfig.json`, CI config), stop and let the user resolve that conflict, or ask first. Prefer letting one agent own dependency and shared-config changes.

## Clean up

- Cursor IDE: `/delete-worktree` when done. Cursor can also auto-clean older worktrees.
- Claude Code: a clean unnamed session is removed on exit; a named session or a worktree with work prompts first. Use `git worktree remove`, and `git worktree unlock` first if git says it is locked.
- Manual: `git worktree remove <path>`. Git only removes a clean worktree unless `--force` is passed. Don't force-remove a worktree that has uncommitted work without asking.
