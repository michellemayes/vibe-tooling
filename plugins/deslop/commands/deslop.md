---
description: Remove AI-generated code slop (stale comments, verbose names, trivial wrappers)
argument-hint: "[--all] [--phase 1|2|3] [file paths...]"
---

# /deslop

Run the deslop code cleanup workflow. Invoke the `deslop` skill with the following arguments.

## Argument Parsing

Parse the user's arguments:

- **No arguments:** Default to git diff scope. Determine changed files by running `git diff --name-only HEAD` (or `git diff --name-only main...HEAD` if on a feature branch). If no diff is found, tell the user and stop.
- **`--all`:** Operate on all files in the repo. Use `git ls-files` to get the file list. Exclude binary files, `node_modules/`, `.git/`, lock files, and common non-code files.
- **`--phase N`:** Run only phase N (1, 2, or 3). If omitted, run all three phases in order.
- **File paths:** If paths are provided (not flags), operate only on those specific files.

## Execution

Once you have the file list and phase selection, follow the deslop skill workflow exactly. Pass the resolved file list and phase selection to the skill's phases.

## Examples

- `/deslop` — clean up files changed in current branch
- `/deslop --all` — clean up entire repo
- `/deslop --phase 1` — only remove slop comments from git diff
- `/deslop --all --phase 3` — only propose renames across entire repo
- `/deslop src/auth.ts src/utils.ts` — clean up specific files
