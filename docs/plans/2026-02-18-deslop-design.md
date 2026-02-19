# Deslop Plugin Design

## Purpose

Deslop is a Claude Code plugin that removes AI-generated code slop in 3 phases: comment cleanup, code simplification, and identifier/wrapper refinement. It runs as a pre-PR workflow, defaulting to git-diff scope.

## Repo Structure

vibe-tooling is a monorepo marketplace. Each plugin lives under `plugins/`.

```
vibe-tooling/
├── .claude-plugin/
│   ├── plugin.json              # Marketplace-level metadata
│   └── marketplace.json         # Lists all plugins
├── plugins/
│   └── deslop/
│       ├── .claude-plugin/
│       │   └── plugin.json      # Deslop plugin metadata
│       ├── skills/
│       │   └── deslop/
│       │       ├── SKILL.md     # 3-phase workflow
│       │       └── references/
│       │           └── comment-patterns.md
│       └── commands/
│           └── deslop.md        # /deslop command
├── LICENSE
└── README.md
```

## Command Interface

- `/deslop` — git diff scope (default)
- `/deslop --all` — whole repo
- `/deslop --phase 1|2|3` — single phase
- `/deslop path/to/file.ts` — specific file(s)

## Phase 1: Comment Cleanup

Auto-removes slop comments, shows summary. No user approval needed.

### Target Categories

**A. Stale/obvious comments:**
- Comments restating what code does (`// increment counter`)
- Redundant JSDoc/docstrings repeating the function name
- Empty or vague TODOs
- Section dividers (`// ============`, `// --- helpers ---`)

**B. Commented-out code:**
- Blocks of commented-out source code
- Commented `console.log`, `debugger`, imports

**C. Marker comments:**
- AI attribution (`// Added by Claude`)
- Unjustified lint suppression (`// eslint-disable`, `// @ts-ignore`)
- Inline changelog comments (`// v2.1: changed from X to Y`)

### Execution

1. Determine target files (git diff, --all, or explicit paths)
2. Use Grep to find comment candidates matching patterns in `comment-patterns.md`
3. Use Edit to remove them
4. Output summary table: files touched, comments removed by category

## Phase 2: Code Simplification

Delegates to the official `code-simplifier` agent via the Task tool.

The code-simplifier handles:
- Redundancy elimination
- Readability enhancement
- Modernization
- Structural improvement

The skill passes the target file set and waits for completion.

## Phase 3: Rename & Inline Proposals

Analyzes target files for:
- **Verbose identifiers:** `handleUserAuthenticationProcess` → `authenticate`
- **Trivial wrappers:** functions that just forward to another function
- **Unnecessary abstractions:** single-use helpers obscuring simple operations
- **Redundant prefixes:** `userData.userEmail` → `userData.email`

Presents all proposals via `AskUserQuestion` with `multiSelect: true`. Applies only user-selected changes.

## Output Format

```
Phase 1: Comment Cleanup
  src/auth.ts — removed 4 comments (2 obvious, 1 commented-out, 1 marker)
  src/utils.ts — removed 2 comments (2 obvious)
  Total: 6 comments removed across 2 files

Phase 2: Code Simplification
  [code-simplifier output]

Phase 3: Rename & Inline
  [multiSelect question, then summary of applied changes]
```

## Decisions

- Default scope: git diff (pre-PR workflow)
- Phase 1: auto-remove, no approval needed
- Phase 2: delegate to code-simplifier subagent
- Phase 3: multiSelect approval, apply only selected changes
- Architecture: /deslop command + skill (Approach A)
