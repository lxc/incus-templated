# Contributing to incus-templated

Thank you for your interest in contributing! This document outlines the
conventions and practices we follow.

This project is destined for the **lxc** org. The org-wide contributing policy
([lxc/incus CONTRIBUTING](https://github.com/lxc/incus/blob/main/CONTRIBUTING.md))
applies in full, including:

- **License**: Apache 2.0, no copyright assignment. Contributions cannot include
  code licensed under the GPL, AGPL or LGPL.
- **DCO**: Every commit that lands carries a `Signed-off-by` line
  (`git commit -s`), and only a human may sign it. Work done in a maintainer's
  worktree is committed without any trailer; the maintainer signs it on the
  rebase.
- **AI tooling**: See the org policy. Contributors must fully own their work. AI
  tools cannot be credited. See also [AGENTS.md](AGENTS.md).

## Philosophy

**KISS** is about the solution: solve the problem in front of you, at the size
it actually has. Not the general case, not the one you expect next quarter. A
shallow package structure, direct code, working software over perfect
architecture.

**Boring** is about the reader: the next person should be able to guess how it
works before reading it. A plain loop over a clever pipeline, the standard
library over a dependency, the obvious name over the precise one, the pattern
already used three times in this repo over a better one used zero times. Code is
read far more often than it is written, and "boring" is what makes a diff cheap
to review at 23:00.

Neither is an excuse for a broken design. When they collide with correctness,
correctness wins - but say so, rather than quietly building the clever thing.

- No non-ASCII characters in code and docs

## Working with Go code

Follow the [Go proverbs](https://go-proverbs.github.io/).

## Architecture and design rules

Its core design principles are documented in
[docs/architecture.md](docs/architecture.md).

Read the documentation in your own checkout, not the published site: `docs/` is
part of the repository, and a feature branch may carry a version of it that the site does
not have yet.

Before contributing, you **must** read and understand this document. Use
Incus terms and simple English.

Contributions that violate these principles will be rejected, regardless of
feature completeness or test coverage.

### Code design

Eight rules. A1 is why the rest exist; most of them push in one direction: fewer
hops and plainer types.

#### A1. Code is written once and read many times

Keep it simple. Every helper is a jump, and every jump is a frame the reader has
to hold on the way to the thing they came for. Extract only what the reader
never has to open: if understanding the caller means going into the helper,
inline it. A function with one caller almost never passes that test, unless the
caller would stop being readable without it. The same judgement applies to large
functions: stop extracting when the code becomes harder to follow. Where it
comes down to judgement, the maintainers decide.

#### A2. Constraints outside, freedom inside

Preconditions belong at the boundary, and the body is then free to be direct.
Hops are the cost, not lines: a long function is fine, but a function defending
itself against its own callers is not. Checking again in the body re-decides
what the boundary already decided, and two places defining what is valid will
drift. It nests: an outer boundary constrains an inner one, and each body is
free inside what it was handed.

#### A3. One struct, one domain

A type holding two unrelated concerns is a design error rather than an untidy
one; "too many fields" is how it shows up. Each field should have a clear domain
and ownership.

#### A4. Sharing data is expensive

One owner per piece of data, and when it has to cross, the least of it that will
do. Every field that crosses is a field whose ownership and failure mode
somebody has to settle, and keep settled. A mutex, or a doc comment naming an
owner the code contradicts, is not an ownership boundary. Hand over a value that
says what changed - across goroutines, where this is sharpest, and between two
structs that both hold a copy.

#### A5. A function does one job, including construction

Build clients at the caller or wiring boundary, where ownership and closing are
clear. Do not make a function return a client when its job is something else,
and avoid fields or lazy getters whose only purpose is deferred construction.

#### A6. Abstractions are the author's call

An interface, a plugin seam, a layer - each is a bet on what will vary, and what
settles it is where the project is going, which is not in the tree. Adding one
is a decision for the maintainers. Taking one away is welcome where it is
genuinely unearned, but "I cannot see what this is for" is not the same finding
as "this is for nothing", and the difference is one question.

#### A7. A parameter carries no more than the body uses

Take the values the function reads, not the object they came from. `deployOS`
writes a file on the host, so it takes the target and the content rather than
the `Plugin` they hang off. Where the list is long, name it: `mainActionArgs`
holds the validated configuration, and `mainAction` takes that instead of the
`*cli.Command`, which carries the framework's whole world.

Forwarding the wide one is an invitation: the next change reaches for a field
off the object the function was already handed, and a helper that writes a file
now depends on the plugin.

#### A8. Prefer free functions over methods

Write a function that takes values and returns values before reaching for a type
with methods. A struct assembled through setters and `Start`/`Stop` is several
calls into one object, each a moment where it is half set up, and it leaves open
who closes the channel and whether it may start twice:

```go
// Avoid
func (d *Deployer) SetConnection(c *iclient.Connection)
func (d *Deployer) SetOutput(ch chan<- deployResult)
func (d *Deployer) Start() error
func (d *Deployer) Stop()

// Prefer
func deploy(ctx context.Context, logger *slog.Logger, conn *iclient.Connection, target Target, content []byte) error
```

You call it and you cancel its context; starting again is another call. With no
mutable state shared, a goroutine can run it without coordinating with anyone.

Structs carry data: arguments, results, and state. State that outlives a call
travels as a plain state struct, owned by one caller and passed to the functions
that work on it. Methods earn their place when an interface asks for them.
`reconcileDeployments` and its `deployState` in `templated/deployer.go` are the
model.

## Project Structure

```
incus-templated/
  cmd/incus-templated/  # CLI entry point
  templated/            # Target, template data, render, deploy, chain plugin
  caddy/                # Caddy preset and template funcs
  test/                 # Tests and fixtures
  just/                 # justfile modules
```

**Package Guidelines**:

- `cmd/incus-templated/` - CLI flag parsing, config file, presets, wiring only
- `templated/` - Instance data from labels, template rendering, staging,
  format/validate commands, atomic swap, and reload. Knows nothing about Caddy
- `caddy/` - Route extraction from instance labels into site blocks, exposed as
  template funcs, and the `caddy` preset
- Root package - No code at root level (all in packages)

**Don't create**: deep nesting like `pkg/application/container/`, or abstraction
layers "for future flexibility".

## Build and Test Commands

Everything runs through `just`; use it instead of raw `go`. `just --list` shows
all available commands.

```bash
just build                  # Build binary into bin/incus-templated
just run <args>             # Run ./cmd/incus-templated

just test-local [pattern]   # Unit only, no Incus needed
just test [pattern]         # Same as test-local, unless TEST_E2E is set
just test-e2e [pattern]     # End to end, needs a real Incus
just cover                  # Per-package and total coverage

just fix [path]             # golangci-lint --fix, scoped to a package
just pre-commit             # tidy, lint. Run before committing
```

Two that cost a round trip when missed:

- The package pattern comes **first**, `go test` flags after it.
  `just test-local -count=1` reads `-count=1` as the pattern and fails with
  `no Go files`.

## Code Style

### Naming

Prefer Go-style concise names over Java-style verbose names:

| Prefer     | Avoid                 |
| ---------- | --------------------- |
| `Copied()` | `IsCopiedToProject()` |
| `Status()` | `GetCurrentStatus()`  |
| `Valid()`  | `IsValidInstance()`   |
| `Backuper` | `BackupManager`       |
| `mu`       | `wellKnownMu`         |
| `err`      | `errorResult`         |

Go code reads better when names are short and context provides meaning.

Name a type for what it _is_, not for the role it plays: `Backuper`, not
`BackupManager`. `-Manager`, `-Handler`, `-Service` and `-Helper` suffixes carry
no information.

Don't qualify a variable with what it guards or holds when the scope already
says it - a mutex in a struct with one lock is `mu`.

### If statements

Do not define and test in a one-line `if`; split it across two lines:

```go
// Avoid
if err := op(); err != nil {
    return err
}

// Prefer
err := op()
if err != nil {
    return err
}
```

### Comments

- Every exported function and type gets a doc comment: **one line**, ending with
  a period.
- A second line needs a damn good reason - a trap the caller cannot infer from
  the signature. Anything longer belongs in `docs/`, the issue, or the commit
  message.
- Delete comments that restate the code. A self-explanatory line gets no comment
  at all; that is the common case, not the exception.
- Never explain previous behaviour. That is what `git log` is for.
- Comments are not safeguards. An API is concurrency-safe because it is
  mutex-free or confined to one goroutine, never because a comment says so.

### Use of `any`

Avoid using `any` (`interface{}`). Prefer a small, explicit interface. Use
generics only if they clearly reduce duplication.

### Unused parameters

Use `_` for unused parameters rather than ignoring in the function body:

```go
// Preferred
func (t *logTerminal) Read(_ []byte) (int, error) {

// Avoid
func (t *logTerminal) Read(p []byte) (int, error) {
    _ = p
```

### CLI environment variables

- Use `INCUS_TEMPLATED_*` prefix for configuration env vars
- Support common standards like [no-color.org](https://no-color.org/) where
  applicable

### Error Handling

**Return errors, don't panic**:

```go
if err != nil {
    return fmt.Errorf("creating container %s: %w", name, err)
}
```

**Aggregate errors for batch operations**:

```go
var errs error
for _, item := range items {
    err := operation(item)
    if err != nil {
        errs = errors.Join(errs, err)
    }
}
return errs
```

**Use sentinel errors**:

```go
var (
    ErrDisconnected       = errors.New("trying to use a disconnected client")
    ErrInstanceNotRunning = errors.New("the instance is not running")
)
```

**Check errors with errors.Is(), not string contains**:

```go
// Bad
if strings.Contains(err.Error(), "not found") { }

// Good
if errors.Is(err, ErrNotFound) { }
```

### Commit Messages

Use conventional commit format with package scope:

```
<type>(<package>): <description>
```

**Types**:

- `fix` - Bug fix
- `feat` - New feature or improvement
- `chore` - API or CLI API change

**Examples**:

```
fix(client): handle nil pointer in image cache
feat(cmd): add --timeout flag to up command
chore(client): rename Resource interface method
```

### Changelog

[CHANGELOG.md](CHANGELOG.md) follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Add the entry in the
same commit as the change, under the unreleased heading, in
`Added`/`Changed`/`Fixed`, ending with `(by @handle)`.

An entry is needed when a user can observe the difference:

- behaviour, CLI flags, or command output
- a bug they could have hit, even when the cause was internal

No entry for contributor docs (`AGENTS.md`, `CONTRIBUTING.md`, `docs/`), dev
tooling (`justfile`, `scripts/`), tests, refactors with no observable
difference, or a change to an exported symbol that no CLI user can see.

Write what changed for the reader, not what you did to the code - "concurrent
`up` runs no longer fail creating the same network", not "added a retry to
Ensure".

## Testing

Tiers, fixtures, coverage, and how to drive the CLI from a test are documented
in [docs/developer/testing.md](docs/developer/testing.md). Read it
before writing a test.

One policy rather than a technique, so it lives here: **do not add mocks.** A
fake `incus.InstanceServer` encodes a guess about what the daemon returns, and a
test that passes against the guess proves nothing. Anything needing Incus state
gets it from a real one. The existing ordering mock is the exception; any other
mock is a maintainer's call - ask first.

## Questions?

- Open an issue for bugs or feature requests
- Check existing documentation in `docs/`
