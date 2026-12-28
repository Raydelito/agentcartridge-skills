# AgentCartridge Agent Skills

Agent Skills for AI coding agents, made from the free rules on [AgentCartridge](https://agentcartridge.com/rules). Each skill is a folder with a `SKILL.md` file of plain-markdown instructions that an agent loads when the task matches.

## Skills

| Skill | What it does | Source |
| --- | --- | --- |
| [`ship-safe-web-app-checks`](skills/ship-safe-web-app-checks/SKILL.md) | Reviews a web app before launch for exposed secrets, missing security headers, HTTP and cookie problems, broken paths, bundle bloat, and Supabase and Firebase setup gaps. | [ship-safe rules](https://agentcartridge.com/rules/ship-safe) |
| [`agent-rules-file-setup`](skills/agent-rules-file-setup/SKILL.md) | Picks the right rules file for each coding tool (AGENTS.md, CLAUDE.md, .cursor/rules and others), sets up one shared AGENTS.md, and diagnoses rules that are ignored. | [which rules file](https://agentcartridge.com/rules/which-file) |
| [`coding-agent-rescue`](skills/coding-agent-rescue/SKILL.md) | Recovery steps for a coding session that broke, looped, edited the wrong files, hit dependency conflicts or drifted from the request. | [rescue prompts](https://agentcartridge.com/rules/rescue-prompts) |
| [`parallel-agents-worktrees`](skills/parallel-agents-worktrees/SKILL.md) | Runs parallel agents in separate git worktrees and merges their results one at a time with tests. | [parallel agents rules](https://agentcartridge.com/rules/parallel-agents) |
| [`before-you-build-plan`](skills/before-you-build-plan/SKILL.md) | Writes a PLAN.md and AGENTS.md with the goal, locked stack, v1 scope, milestones and definition of done before building starts. | [Before You Build](https://agentcartridge.com/rules/before-you-build) |

## Install

Install all skills with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Raydelito/agentcartridge-skills
```

List the skills without installing:

```bash
npx skills add Raydelito/agentcartridge-skills --list
```

Install one skill, or target specific agents:

```bash
npx skills add Raydelito/agentcartridge-skills --skill ship-safe-web-app-checks
npx skills add Raydelito/agentcartridge-skills -a claude-code -a codex
```

You can also copy a skill folder into your agent's skills directory by hand, for example `.claude/skills/` or `.agents/skills/`.

## More free rules

Ready-to-paste rules files for Grok Build (formerly Cursor), Claude Code, Next.js 16, Cloudflare Pages and more are at https://agentcartridge.com/rules.

## License

[MIT](LICENSE)
