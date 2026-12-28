---
name: coding-agent-rescue
description: Recovery procedure for a coding session that went wrong, such as a change that broke something that worked, a repeated failed fix, edits to files outside the task, deleted code, dependency conflicts, invented APIs, drift from the request, or a "done" claim with nothing checked. Use when the user says the agent broke, looped, rewrote or drifted, or when you notice your own changes caused a regression.
license: MIT
metadata:
  source: https://agentcartridge.com/rules/rescue-prompts
---

# Coding agent rescue

Source: the free rescue prompts at https://agentcartridge.com/rules/rescue-prompts

When a coding session goes wrong, the safest move is usually to stop, show what changed, and explain before editing again. Match the situation below, follow that procedure, and wait for the user's reply where it says to stop.

If the project does not use git, compare with the last working version instead of `git diff`.

## Something broke

**It worked a minute ago.** Run `git diff` (or compare with the last working version), list exactly what changed since it worked, and say which change most likely caused the failure. Do not edit anything until the user replies.

**The last change made things worse.** Undo only the changes from the last step and keep every earlier change. Show the diff of what was reverted, then stop.

**The same fix keeps failing.** Stop editing. Explain the root cause in plain words, list the fixes already tried and why each one failed, and propose one different approach. Wait for the user's OK before changing code.

**Guessing instead of reading the error.** Show the full error message and stack trace first. Point to the exact file and line it names and explain what that line was trying to do. Only then suggest a fix.

**A fix solved one thing and broke another.** List every file changed in that fix, find what the new failure has in common with those changes, and propose a fix that keeps both working. Run the existing tests before and after.

## The wrong thing changed

**The wrong file was edited.** Stop. List every file changed in the session and why. If a file the user did not ask to touch was edited, show that diff. Make no more edits until the user confirms which files are in scope.

**A whole file was rewritten for a small change.** Make the smallest change that solves the problem. Do not rewrite, reformat or reorder code unrelated to the task. When done, show the diff so the user can check that nothing else moved.

**Code that was still needed was deleted.** Check whether any code, import or config removed in recent changes is still used somewhere. List each removal and whether it is still referenced. Restore anything still needed, and ask before removing anything else.

**The change ignored how the project already does things.** Before writing more code, find two or three existing files that do something similar. Describe the patterns they use (naming, file layout, libraries, error handling) and follow those patterns instead of introducing new ones.

## Dependencies and setup

**Dependency conflicts.** Stop installing or upgrading packages. List every package added, removed or changed in version, and the exact install or build error. Check which versions the project already uses and whether the new packages are compatible with them. Propose the smallest version change that fixes it, and wait for the user's OK.

**A package was added for something simple.** Before adding any new dependency, check whether the language, the framework or a package already in the project can do it. If so, use that. If not, say which package you want to add and why, and wait for the user's OK.

**It works for the agent but not for the user.** Give the exact commands to reproduce the result, in order, starting from a fresh install. Include the runtime and package manager versions used, and what output should appear at each step.

**A setting or key can't be found.** List every environment variable the project reads, which file or hosting setting each one should be in, and which ones are missing or empty. Do not print secret values. Do not hard-code any key into the code.

## Something was made up or the work drifted

**A function or option doesn't exist.** For each function, option or API used in the change, say where it is documented: the official docs, or the installed package's own files or type definitions. If it can't be found, say so and replace it with something that exists in the version the project uses.

**Things changed that nobody asked for.** Stop. Repeat back the request in one or two sentences. List anything changed outside that request. Revert the out-of-scope changes and finish only what was asked.

**The library or framework switched midway.** List the languages, frameworks and main libraries the project already uses, based on its config files, and keep using them. If a different tool seems needed, explain why and wait for the user's OK before adding or replacing anything.

**Earlier decisions were forgotten.** Summarize what has been built so far, the decisions made and what is still left. If anything in the summary conflicts with the code, point it out. Then continue with the next single step only.

## Before calling it done

**"Done" with nothing checked.** Do not call the work done yet. Run the project's typecheck, lint, tests and build, and paste the actual output. If any command fails or does not exist, say so. Then list what was tested by hand and what was not tested.

**Placeholders or fake data left behind.** Search the changed code for TODOs, placeholders, mock data, hard-coded sample values and empty functions. List each one with its file and line, and say which ones must be finished before the work can ship.
