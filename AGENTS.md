# AGENTS.md

AI-specific and meta rules for working in this repository.

This project is destined for the **lxc** org, so the org-wide agent rules below
(adapted from `lxc/incus` `AGENTS.md`) apply.

To get an idea about the project read [README.md](README.md).

## Rule hierarchy

1. [CONTRIBUTING.md](CONTRIBUTING.md) - canonical coding, architecture, testing,
   and workflow rules; recursively read the docs it references.
2. This file - AI-specific rules, and the org's Legal and Formatting rules.
3. `AGENTS.local.md` - personal collaboration notes (untracked, local only).

Resolve conflicts upward: CONTRIBUTING.md beats this file, which beats local
notes. A lower layer may add guidance only where the higher layer is silent; it
may not weaken or contradict a higher layer.

Keep project policy in CONTRIBUTING.md. This file adds AI-specific execution
rules and repository-specific clarifications. Everything not fixed here is
discussable - always ask before guessing.

## Legal

Licensing is in [CONTRIBUTING.md](CONTRIBUTING.md). What is specific to you:

- Only human beings are allowed to sign the Developer Certificate of Ownership
  (DCO / Signed-off-by).
- Only human beings can ever be credited within commit messages.

## Formatting

- Follow the comment rules in CONTRIBUTING.md. In addition to required exported
  doc comments, do not write organizational comments or comments that merely
  summarize the code; add comments for non-obvious reasons and constraints.
- Commit messages are kept as short and to the point as possible, no need to
  summarize the whole issue. Keep the conventional
  `<type>(<scope>): <description>` format from CONTRIBUTING.md.
- Do not use `go vet`, `gci` or any of those diagnostics tools, use `just fix`.
- You don't need to capture tests on your own: every `just test*` run writes
  `work/logs/<date>.json`; read the newest one.

## Architectural decisions

Read [Code design](CONTRIBUTING.md#code-design) in CONTRIBUTING.md, rules A1 to
A8, before writing or reviewing code. What is specific to you:

- Follow the lead of whoever is directing the work - they sign it, so their
  judgement decides.
- Ask before adding or removing an abstraction (A6). "I cannot see what this is
  for" is a question, not a finding.

## Testing

This project's testing model differs from the org default, so the org testing
rules do not apply here. Follow this repo's own rules in
[CONTRIBUTING.md](CONTRIBUTING.md) and
[docs/developer/testing.md](docs/developer/testing.md).

## Working in this repo

- Check existing patterns in the codebase before creating new ones.
- Do not invoke raw `go build` or `go run`; use `just` for compilation and
  execution. `just run <args>` builds from the tree and runs it, which is what
  you want; it costs seconds, so run the thing rather than reasoning about it.
- Think through framework/library behavior before coding.
- Keep code direct - no unnecessary intermediate variables.
- If cycling (same approach, no progress), stop and ask.
- Removing user-visible output or an exported symbol is its own announced
  change, never folded into a cleanup.
- Run long commands (test suites, builds, `up`) in the foreground; several
  agents share one host, see `AGENTS.local.md`.
- Never chain edit -> test -> restore in one shell invocation. Interrupted or
  denied mid-chain the edit lands and the restore never runs; keep each step
  separately reversible.
- A test instance that has to stay up runs `oci.entrypoint: sh`. It needs no
  `sleep`, and the test does not wait for one.
- Before changing behaviour that contradicts the upstream docs, check them
  (`~/vendor/go/incus/doc/`). If we deviate anyway, record why in the code - the
  next reader will otherwise "fix" it back.
- `docs/` is part of this repository, not a submodule; documentation changes are
  tracked and committed directly here.

## Navigation

**Navigate with `rg`.** Measured in this repo: `rg` beats `grep` for finding and
counting. Use it to locate a symbol, list its call sites, or sweep a package -
and do not ask first. `work/` is gitignored, so it is skipped silently.

A bare `\bname\(` count merges methods sharing a name across types - this repo
has `start`, `stop`, `log`, `sort`, `all` and `equals`. Include the receiver, or
count declarations first, when the name is generic.

Renaming a symbol is `sed` over `git ls-files '*.go'` with word boundaries, and
`just lint <path>` afterwards to catch what it missed.

### After every Go edit

`just fix <path>`. It reports a broken import as `typecheck`, so a package that
lints clean also compiles. Scope it: whole-tree and single-package runs cost the
same few seconds here, and a whole-tree run from one worktree can hand a stale
answer to the next.
