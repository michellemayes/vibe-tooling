# deslop

Remove AI-generated code slop in 3 phases.

## Installation

```bash
/plugin marketplace add <path-or-url-to-vibe-tooling>
/plugin install deslop@vibe-tooling
```

Restart Claude Code after installation.

## Usage

```
/deslop              # clean up git diff (default)
/deslop --all        # clean up entire repo
/deslop --phase 1    # only remove slop comments
/deslop --phase 2    # only run code-simplifier
/deslop --phase 3    # only propose renames/inlines
/deslop src/app.ts   # clean up specific files
```

## Phases

**Phase 1: Comment Cleanup** — Auto-removes obvious slop comments: stale comments that restate code, commented-out code, AI attribution markers, unjustified lint suppressions, section dividers.

**Phase 2: Code Simplification** — Delegates to the official `code-simplifier` agent for redundancy elimination, readability improvements, and modernization.

**Phase 3: Rename & Inline** — Proposes verbose identifier renames, trivial wrapper inlining, and unnecessary abstraction removal. You approve each change via checklist.
