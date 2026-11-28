# Oberon

An ahead-of-time native compiler for Oberon-07, written in Rust and targeting
QBE. `README.md` describes what it does, how to use it, and the repository's
layout.

Optimize for learning and code that is cheap to change.

## The language

The Revised Oberon Report, `references/oberon07-report.pdf`, defines the
language, and it is fixed. The compiler accepts every program the report
allows, rejects every program it forbids, and gives each accepted program the
meaning the report gives it. Where the report leaves a choice to the
implementation, such as the size of `INTEGER` or the range of `SET`, `README.md`
("Language & runtime") records the choice. Plans and reviews cite the report by
section number and title, such as "8.2.2 Arithmetic operators".

## Implementation

- Keep the code direct, readable, and simple. Implement the requested behavior
  completely, using the simplest coherent design, judged by the code that
  results rather than by the size of the diff.
- Handle the programs people write and the failures normal use reaches. Fail
  clearly when something unsupported happens, with a diagnostic at the source
  position that causes it.
- Avoid speculative abstractions, options, compatibility layers, and fallbacks.
  Add them only when a current requirement earns their cost.
- The pipeline has one direction: `lexer` → `parser` (AST) → `sema` (checked
  program as `ir`) → `qbe` (QBE IL) → QBE and the host C compiler, driven by
  `driver`. Each stage takes the previous stage's output and adds what it
  owns. A stage reaches back into an earlier one only through that stage's
  output types.
- `sema` decides every language rule. Once a program has passed `sema`, `ir`
  holds only what the backend needs to emit it, and `qbe` emits it without
  re-deciding a rule or re-checking a type.
- A runtime check is decided in `sema`, carried in `ir` with the source position
  it reports, and implemented once in `runtime/oberon.c`.
- The bundled modules in `lib/` are Oberon source. They reach C only through
  the `OberonRuntime` interface, which passes scalars, bounded buffers, and
  opaque file handles.
- The commit body of a change that adds a language feature, runtime check,
  library procedure, or representation choice states the rule it implements
  and the representation it chose.

## Correct by construction

Most compiler defects come from a few structures: a form the types allow but
the language forbids, one fact computed in two stages, and a rule each caller
decides for itself. Build so those forms cannot exist, and the defects that
need them cannot happen.

- Make illegal states unrepresentable. Fields that are valid only together, or
  only in one variant, live in that variant instead of beside a flag or as
  optional fields every reader must check.
- Give each fact one source. A type's size, a record's layout, a field's
  offset, and a symbol's mangled name are computed once and read everywhere
  else.
- Decide each rule in one place. When several callers handle the same case,
  such as assignment compatibility or an open array argument, the case belongs
  to one function, and the callers take its answer.
- Check input once, at the boundary, into a type that holds only valid values.
  Code past the boundary relies on the type.
- A design that rules out a wrong form is a simplification: it replaces the
  checks and special cases that would otherwise handle it. Choose it over a
  smaller diff that leaves the form possible.

## Conventions

- A compile-time diagnostic reads `path:line:col: message`, with a 1-based line
  and column at the token that causes it. Messages use the report's terms and
  spelling, such as `INTEGER` and `VAR parameter`.
- A runtime failure flushes stdout, prints `Module:line:col: reason` to stderr,
  and exits with status 1.
- Error messages from the driver are lowercase with no trailing period.
- A concept has one name in the compiler, its tests, and its documents: the
  report's name when the report has one.

## Defects

- A defect is behavior a programmer reaches in normal use and would report as
  broken: the compiler accepts a program the report forbids, rejects one it
  allows, crashes, hangs, or emits a program whose behavior differs from the
  report's meaning or from `README.md`; a runtime check `README.md` lists is
  missing or fires on a valid operation; a diagnostic points at the wrong place
  or misstates the error; a bundled module differs from its documented
  behavior; or the compiler touches files other than its output and its own
  temporary files. Normal use is compiling and running programs on a typical
  macOS or Linux setup, on x86-64 or ARM64. Behavior reached only by an
  injected fault or an unusual environment is not a defect, however
  reproducible.
- Fix every confirmed defect. A defect is confirmed by a program that shows it,
  or from the source.
- Fix a defect at its cause. A miscompilation that one construct shows comes
  from the rule or representation that construct shares with others. Fix the
  rule, not the one construct.
- A reviewer confirms a finding with one reproduction, usually a small `.Mod`
  program. A failure it cannot reproduce goes in the review as unconfirmed, and
  the reviewer does not chase it.
- A review gives each finding one of three outcomes:
  - **Fix:** a confirmed defect, or a design, test, or documentation problem
    whose fix costs less than keeping it.
  - **Reject,** with the reason in the review: the finding is speculative, is
    not reached in normal use, misreads the report or the intended behavior, or
    costs less to keep than to fix, such as an unmeasured compile-time cost.
  - **Record** as a GitHub issue labeled `bug`: a defect that cannot be fixed
    yet, because it needs reproducing or depends on behavior of QBE, bdwgc, or
    the host toolchain that the compiler cannot change. The issue states the
    defect's worst cost, how it was found, and what it waits on.
- A review reads the open `bug` issues first. It skips a defect that an open
  `bug` issue records, unless the change resolves that issue or what the issue
  waits on has changed, and checks that the change fixes each issue it
  resolves.
- Close an issue once its defect is fixed or shown not to exist.

## Workflow

The user settles the direction and rough scope of a change with a top-level
agent, an Ox session on any harness Ox offers, which carries it through child
sessions. It starts each child with `create_session`, naming the harness, model,
and effort the steps below give it, since a child otherwise takes its parent's.
It reads a child's final reply, which Ox delivers, and not the child's
transcript. A child on a harness without skills runs a skill by reading its
`SKILL.md` in `.claude/skills`.

The main checkout stays on `main` and only pulls. Each change runs in an Ox
worktree session started from the main checkout, and every step below runs in
its worktree. A worktree session holds one change: everything the user asks for
in it, related or not, is made in that worktree, on its one branch, and lands
in its one pull request, except workflow and meta work. Before its first
commit, the top-level agent renames the worktree's branch for the change with
`git branch -m <slug>`. A child session that finds uncommitted work outside its
brief, other than its sibling children's, stops and reports it to the session
that started it. Features and bug fixes reach `main` only by pull request,
which the top-level agent merges once its checks pass. Workflow and meta work
goes straight to `main`: `AGENTS.md`, the skills in `.claude/skills`, and
audits and sweeps in `agents/audits`. Its agent commits it alone, runs
`git fetch` and `git rebase origin/main`, and pushes with
`git push origin HEAD:main`.

Several changes run at once, each with its own top-level agent. Those agents
are peers: each decides for its own change, and they settle what their changes
share by talking with `send_message`. Before its plan starts, and again before
its push, a top-level agent checks the other worktrees (`git worktree list`)
and open pull requests for changes to the same code, and tells each one's
top-level agent what its change alters there. A change to `AGENTS.md` or a
skill reaches other worktrees only when they rebase, so its agent sends the
new text to every other top-level agent with a change in flight.

The steps scale with what the change can break. A small change is one whose
whole effect a single corpus case or unit test observes, that leaves no design
decision open, and that touches no type representation, calling convention,
runtime check, or shared rule in `sema`: a diagnostic's wording, a contained
bug fix with an obvious cause, a documentation fix, or a build tweak. The
top-level agent makes a small change itself in its worktree, with the test that
fails without it, runs `make test`, and opens and merges the pull request as
steps 7 and 8 say, with no plan or review session. Every other change takes
the steps below. When in doubt, a change is not small.

Plans and reviews are proportional to the change. A plan or review covers only
the concerns the change touches, at the length they need. Every change that is
not small still takes each step below in its own child session. A contained
change, one confined to a single stage that adds no type representation,
calling convention, or runtime check, such as a new bundled library procedure
or a parser-only fix, runs those child sessions on Claude with Sonnet 5.5 at
medium effort, and its planning and reviewing sessions start no children of
their own.

When a decision the user approved turns out to need machinery the plan did not
include, the top-level agent brings the user its cost and the simpler
alternative before any session builds it.

1. A child session on Claude with Opus 5.5 at high effort runs `/oberon-plan`.
   The user answers the plan's product questions.
2. The top-level agent sanity-checks the plan with a quick look at the code it
   names, without redoing the planning.
3. A child session on Claude with Sonnet 5.5 or Opus 5.5, chosen by the
   change's complexity, runs `/oberon-work` on the plan.
4. A child session on Claude with Opus 5.5 runs `/oberon-review` on the
   uncommitted changes for the plan.
5. The implementing session runs `/oberon-work fix` on the review.
6. The reviewing session runs `/oberon-review verify` on its review. Open
   findings or new regressions go back to the implementing session, until the
   verdict is Ready to commit.
7. The top-level agent sanity-checks the result and commits the change with its
   plan and review in `agents/`. It runs `git fetch` and
   `git rebase origin/main`, then re-runs `make test` when the rebase brought
   in new commits. When the rebase resolved a conflict in code, the reviewing
   session runs `/oberon-review verify` on the rebased commit before the push.
   The top-level agent pushes with `git push -u origin <slug>` and opens the
   pull request with `gh pr create`, written as
   [Pull requests](#pull-requests) says.
8. The top-level agent waits for the pull request's checks with
   `gh pr checks <N> --watch` and fixes the cause of any that fails. It brings
   the user each decision made since the plan that changes what a programmer
   sees, and waits for the answer. It then merges the pull request by squash
   with `gh pr merge <N> --squash`, so its title is the commit subject. After
   the merge, it pulls in the main checkout, runs `git fetch` in its worktree,
   and, when both `git status --porcelain` and `git diff origin/main HEAD` are
   empty, resets the worktree's branch with `git reset --hard origin/main`, so
   the next change starts from `main`. When either is not empty, it reports
   what remains instead of resetting. It then gives the user its
   [handoff](#handoff).

A product question is a choice that changes what a programmer using the
compiler sees and that the report does not settle: the command line, where
output goes, a diagnostic policy, an implementation-defined choice recorded in
`README.md`, a runtime failure's behavior, or a bundled module's interface. The
user answers product questions. Everything the report settles, and every
internal design choice, the agents settle.

A periodic `/oberon-sweep` checks the whole compiler against the report and
`README.md`. A periodic `/oberon-audit` finds the structures that let classes
of defects happen, drawing on past plans, reviews, and fixes as evidence. Each
finding the user chooses to change goes through the workflow above, with the
finding as the request for `/oberon-plan`.

Every audit or sweep finding marked to plan becomes a GitHub issue labeled
`bug` that links its section in the audit. The audit lands straight on `main`.
The pull request that fixes a finding closes its issue. An audit or review that
finds an issue stale corrects or closes it.

## Pull requests

A pull request explains its change to someone who writes Oberon but has not
read the compiler, the issue, or the plan. It reads like a short note from one
engineer to another, in plain words.

The title is the commit subject: what the change does, as a programmer would
say it, such as "Check open array bounds in nested procedures".

The body takes this form and no other sections:

```markdown
One short paragraph with the big idea: what was wrong or missing, and what a
programmer sees now.

## Changes

- One bullet for each change in behavior.

## Testing

One or two sentences on what the tests cover.

Fixes #N
```

- Explain each concept the reader needs in a few plain words the first time it
  appears. Describe behavior, with a short Oberon example when one makes it
  clear, rather than compiler functions or IR.
- `Fixes #N` closes each issue the change resolves.
- The workflow's records stay in `agents/` and in the sessions: plans, reviews,
  verdicts, and whether a change counted as small.

### Handoff

Once the pull request has merged, the top-level agent replies to the user in
the form below and nothing else. It leads with the main point, writes plainly,
and leaves out the checks that passed, the steps it took, and the findings it
rejected.

```markdown
One or two sentences: what the change does for a programmer, and that its pull
request has merged.

**Pull request:** https://github.com/kkestell/oberon/pull/N · **Fixes:** #N

**Files:**

- `src/sema/mod.rs` (modified)
- `tests/corpus/OpenArrayNested.Mod` (created)
```

It lists every file the change creates or modifies, outside `agents/`. It omits
Fixes when the change resolves no issue.

## Verification

- Each behavior a change adds or fixes keeps a test that fails without it, at
  the cheapest layer that observes it:
  - A token, parse, or driver detail: a unit test beside the code, in the
    stage's `#[cfg(test)]` module.
  - A program that compiles and runs: `tests/corpus/X.Mod` with its stdout in
    `X.expected`.
  - A program the compiler rejects: `tests/errors/X.Mod` with its stderr in
    `X.expected`.
  - A program that fails a runtime check: `tests/failures/X.Mod` with its
    stderr in `X.expected`.
  - A module graph: a subdirectory of one of those, whose root is the one
    `.Mod` with a sibling `.expected`.
  - Command-line arguments, exit status, module lookup, or the build
    environment: a test function in `tests/corpus.rs`.
- A probe program that confirms a behavior becomes that test. Tests check
  behavior through the compiler's output and the program's output, not through
  internal data structures.
- A corpus case checks one behavior and names it. Prefer adding a case to an
  existing program that already reaches the construct.
- An `.expected` file holds what the compiler or program produced once the
  behavior is right, confirmed against the report, never copied from output
  without reading it.
- A change is done once `make test` passes, and `cargo clippy --all-targets`
  and `cargo fmt --check` report nothing. A change to the runtime, the build, or
  code generation for a target-specific detail names the platforms it ran on.

## Documentation

The code describes the implementation, and Git history records changes.
Comments explain non-obvious reasons or external rules, such as the report
section a check implements. Each document owns the facts listed for it:

- `AGENTS.md`: instructions for agents working anywhere in the repository.
- `README.md`: what the compiler does and how to use it: prerequisites,
  building and installing, the command line, module resolution, the choices the
  report leaves to the implementation, the runtime checks, the bundled modules,
  testing, and the repository's layout.
- `vendor/README.md`: the vendored releases, their sources, and their licenses.
- `references/oberon07-report.pdf`: the language. It does not change.

Planned work and defects live in the repository's GitHub issues, labeled
`enhancement` and `bug`.

Every fact lives in one place. A document that needs a fact owned by another
links to it instead of restating it. Most changes need no doc edits: edit a
document only when the change alters a fact it owns. Correct or delete a wrong
passage without expanding it. Add a document or a section only when asked.
