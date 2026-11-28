---
name: oberon-sweep
description: Sweep the whole Oberon compiler for defects in behavior, checking every part of the Oberon-07 report, every implementation choice and runtime check in `README.md`, the bundled modules, the driver and toolchain, and the tests, docs, and dead code that misstate or hide behavior. Fans out to child sessions by area of the language and by component, confirms and groups their findings, and writes the sweep in `agents/audits/`, marking each finding to plan, to record, or rejected with its reason. Fixes nothing. Never use it unless the user, or an agent acting on the user's request, invokes it.
argument-hint: "[scope: whole repository, or named report chapters or components]"
---

Use this skill only when the user, or an agent acting on the user's request, invokes it. Never use it on your own initiative.

## Objective

Find the defects in the compiler's behavior, and write a sweep that tells the user which to take through the [project workflow](../../../AGENTS.md#workflow). `/oberon-review` checks one change; this sweep checks the compiler as it is, against the whole report and `README.md`. `/oberon-audit` looks for the structures behind classes of defects; this sweep looks for the defects themselves, and for the tests that would not catch them, the documents that misstate them, and the code nothing reaches. Child sessions gather candidates. You confirm them, decide which share a cause, and give each one action, as `AGENTS.md` ("Defects") defines the outcomes:

- `Plan`: a confirmed defect, or a test, document, or piece of dead code, whose fix costs less than keeping it.
- `Record`: a confirmed defect that cannot be fixed yet, because it needs reproducing or depends on QBE, bdwgc, or host toolchain behavior the compiler cannot change.
- `Rejected`: speculative, not reached in normal use, a misreading of the report or the intended behavior, or cheaper to keep than to fix. The reason is recorded so the next sweep does not raise it again.

Correctness matters for the programs people write and for the report's meaning, as `AGENTS.md` ("Defects") defines a defect. Handling every case that could occur does not.

Change no code, tests, or documentation. Edit and commit only the sweep file, push it to `main`, and open, edit, and close `bug` issues for its findings. Start other agents only as [Child sessions](#child-sessions) describes.

## Gather the evidence

1. Run `git status`. If the checkout has uncommitted changes, stop and report them to whoever asked for the sweep, as `AGENTS.md` ("Workflow") describes. Then read `<sweep_scope> $ARGUMENTS </sweep_scope>`. With no scope, sweep the whole repository. Record the revision and the state of the working tree you sweep.
2. Read `AGENTS.md`, `README.md`, `vendor/README.md`, and the table of contents of `references/oberon07-report.pdf`.
3. Read the earlier sweeps and audits in `agents/audits/` and the `bug` issues, open and closed (`gh issue list --label bug --state all`). Do not raise a finding an earlier sweep, audit, or review rejected unless the evidence its reason rests on has changed. Skip a defect that an open `bug` issue records, unless what the issue waits on has changed.
4. Collect the defects fixed since the last sweep, or in all history if there is none: the closed `bug` issues, the `Fix` and `Record` findings in `agents/reviews/`, and the commits that fix behavior. Each one is a lead for the child whose area it touched, since the same failure often recurs in a neighboring construct.

## Carve up the code

5. Split the sweep into language children, component children, and one tests and docs child, at most 10 together. A language child owns a group of report sections and checks every construct in them through every stage, from source to the running program. A component child checks one component everywhere it acts. The tests and docs child reads every test, document, and comment, and looks for code nothing reaches. A whole-repository sweep usually splits like this:
   1. Lexical structure and declarations: tokens, literals, comments, identifiers, scopes, constant, type, and variable declarations, and constant expressions. Report chapters 3–5, the constant parts of 8, and the declaration parts of 6.
   2. Basic types and expressions: `INTEGER`, `REAL`, `BOOLEAN`, `CHAR`, `BYTE`, `SET`, operators, relations, and the arithmetic and range limits `README.md` records. Report 6.1 and 8.
   3. Arrays and strings: fixed, open, and multidimensional arrays, string literals and assignment to character arrays, `LEN`, and array copying. Report 6.2, 8.1, 9.1, and the open array parts of 10.1.
   4. Records, pointers, and type extension: layout, `NEW`, `NIL`, dereferencing, type tests, type guards, and type `CASE`. Report 6.3, 6.4, 8.2.4, 9.5.
   5. Statements and procedures: assignments, every control structure, procedure declarations, nesting, VAR and value parameters, results, procedure types, and recursion. Report 9, 10, 6.5.
   6. Modules and predeclared procedures: imports, exports, initialization order, cycles, qualified names, and every predeclared procedure. Report 10.2, 11, and the module lookup `README.md` describes.
   7. Code generation and the runtime: the emitted QBE IL, calling conventions, evaluation order, aliasing, every runtime check `README.md` lists, the collector's view of pointers, and output flushing, on the host platform.
   8. Bundled modules: each module in `lib/` and its backing code in `runtime/standard.c`, against the interface `README.md` lists.
   9. Driver and toolchain: the command line, output placement, temporary files, the support directory, the Makefile's build, install, and test targets, and the commands the driver runs.
   10. Tests, docs, and dead code: `tests/`, the unit tests, `README.md`, `vendor/README.md`, `AGENTS.md`, the skills, the `Makefile`, and the comments throughout.
6. Assign every report section in scope to exactly one language child, and every runtime check and implementation choice in `README.md` to exactly one child. A section or check that no child reaches is a gap to record.
7. If the scope does not fit in 10 children, cover the areas whose failures cost programmers most, and record what is left uncovered. Never imply a partial sweep covered the whole repository.

## Child sessions

8. Give each child its own detached worktree at the swept revision, made with `git worktree add --detach "${TMPDIR:-/tmp}/oberon-sweep/<child>" HEAD`, so the children's builds and probes cannot collide. Each child runs `make` in its worktree before its first probe. Remove the worktrees once the children have answered.
9. Start one child per area and component, and the tests and docs child, and run them concurrently: an Ox session started with `create_session` on this session's model and effort, or another agent the user names. Brief each one in full; a child does not inherit this skill or your conversation. Give it:
   - Its worktree's absolute path and revision, and two sentences on what the compiler is.
   - The files to read first: `AGENTS.md`, `README.md`, and the report sections its scope covers.
   - Its report sections, runtime checks, and implementation choices, its component and the code that implements it, or its tests and docs. Add the open `bug` issues and earlier rejections in its scope, and its leads from step 4. A lead is a suspicion, not a finding to prove.
   - Its concern from [Concerns](#concerns), the [child rules](#child-rules), and the [child report](#child-report), copied in full.
10. End your turn until every child has answered.

### Concerns

**Language.** For each construct in your sections, list what the report allows, forbids, and means, and check each against the compiler with small programs: the program compiles exactly when the report allows it, runs with the report's meaning, and a forbidden one is rejected with one diagnostic at the token that causes it. Check each construct combined with the constructs it nests in: open arrays, VAR parameters, record extensions, nested procedures, imported names, and constant expressions. Check each implementation choice and runtime check assigned to you at its limits.

**Components.** For each place your component acts, list the forms its input takes in normal use, and check each one: the result, the error it reports, and the limit it keeps. Also check that:

- Generated programs behave the same on each platform the sweep can run, and every pointer the program can reach is visible to the collector.
- Each runtime check fires on the operation that violates it, after earlier output, at the position it reports, and never on a valid operation.
- The compiler reads and writes only its input, its output, and its own temporary files, and reports a failing command's reason.

**Tests, docs, and dead code.**

- **Hollow tests:** a test whose path or assertion does not reach the behavior it claims, as `AGENTS.md` ("Verification") requires: a corpus case whose output would be the same without the behavior, an `.expected` file that records a wrong answer, or a unit test of internals instead of observable output. Say which failure would still pass.
- **Comments and docs against the code:** what `AGENTS.md` ("Documentation") rules out: a wrong or stale comment or document, a fact stated outside the document that owns it, history or correction narrative, references to plans or issues, and comments that restate the code. Check operational instructions, such as Makefile targets and the steps in `README.md`, by what they do. Say what a reader relying on the text would get wrong.
- **Dead code:** unused functions, variants, branches, files, runtime functions, Makefile targets, and library procedures that `cargo clippy` does not report. Check every caller, the bundled modules, the runtime, and the tests before calling something unused, and say what can be removed and what behavior stays.

### Child rules

- Change no files in your worktree except temporary ones you remove before you answer, and make no git writes. Fix nothing, however small. Keep probe programs and binaries in a temporary directory.
- Confirm a conclusion with the smallest check that reaches it: an existing test, a small program and its output, or the emitted IL. When a check cannot run, say what stays unconfirmed.
- Report missing handling only when the report or a program people write needs it.
- Report a candidate only with a program that shows it, or a trace in the source when no program can. A candidate reached only by injecting a fault or changing the environment is not a finding.
- Follow your constructs across stages, and send leads outside your scope to the parent in your report.
- Make one pass, and answer after about 40 minutes or 60 tool calls, whichever comes first, with the coverage you reached.
- Reply with `send_message`, or in your final message if you cannot. Start no sessions of your own, and propose no action for a finding.

### Child report

For a test, document, or dead code, give its exact locations, the callers and tests you checked, and what its lens asks you to say. For any other candidate, give its exact locations, the program that shows it with the output it gives and the output the report or `README.md` requires, the report section or `README.md` entry it breaks, and the stage that owns the rule. Say whether each candidate was reproduced or traced in the source. List unconfirmed leads separately. End with the constructs, inputs, or files you checked, each assigned section or check and whether it holds, leads for other children, the coverage you reached, its gaps, and the checks you ran. A pass may find nothing.

## Confirm and weigh the findings

11. Confirm every candidate yourself against the current source, its tests, and the report, running each program that shows it. Where two children stopped at the same stage boundary, follow the handoff yourself or record the gap. Leave out what you cannot confirm. Reject a candidate whose trigger needs an injected fault or an unusual environment, with that reason.
12. Check that every report section, runtime check, and implementation choice in scope has a child's answer, and record each one without an answer as a gap.
13. Group candidates that one change at one cause would correct into one finding, across files and children, and keep failures that need independent changes apart.
14. Give each finding its severity, its origin, and its action:
    - **Severity**, as the template defines it.
    - **Origin**: the commit that introduced the defect, found with `git log -S` or `git blame`, and that change's review in `agents/reviews/` when there is one. Say when the origin is unknown.
    - **Action**, as the Objective defines it, weighing the cost of keeping the defect against the cost of the change. Plan at most the ten findings that cost programmers most, and reject the rest as cheaper to keep than to fix. Whether the change would alter what a programmer sees beyond what the report settles is for `/oberon-plan` to settle with the user; note it, and do not ask.
15. Before you write, check whether the swept files changed during the sweep. Recheck the findings they affect, or record the gap. Report no stale line numbers.

## Write the sweep

16. Read this skill's `assets/_template.md` and write the sweep in `agents/audits/`, named `YYYY-MM-DD-<slug>.md`, with a slug naming the sweep.
17. Make each `Plan` finding complete enough to plan from: the defect, every place it appears, the program that shows it, the consequence, and the change at the cause. Record a candidate as a `Rejected` finding only when a later sweep or review would otherwise raise it again, and state the reason.
18. Group the `Plan` findings into changes, each one pull request through the project workflow: findings whose fixes share a rule, a representation, or the same files form one change, and small unrelated fixes share one change. A finding gets its own change only when its fix is large enough to earn a plan, work, and review cycle. List the changes in the sweep's Changes section, highest-severity first, with the one to take up first.
19. Open one issue labeled `bug` for each change and each `Record` finding, with `gh issue create --label bug`: a title naming the defect, one sentence on what goes wrong, and a link to each finding's section, `https://github.com/kkestell/oberon/blob/main/agents/audits/<file>#<section>`, which resolves once the sweep is pushed. A `Record` issue also states the defect's worst cost, how it was found, and what it waits on. Close the issue of an earlier finding that has landed or that this sweep shows does not exist, and edit one this sweep shows is stale.
20. Commit the sweep file alone, with the sweep's title as the subject. Run `git fetch` and `git rebase origin/main`, and push straight to `main` with `git push origin HEAD:main`.
21. Give the final response and stop.

## Final response

Reply in the form below and nothing else. Lead with the main point, write plainly, and leave out the candidates you ruled out without recording them and the steps you took.

```markdown
One or two sentences: what the sweep found, and the number of findings by severity and action.

| ID | Severity | Category        | Action   | Title                                   | Location            |
| -- | -------- | --------------- | -------- | --------------------------------------- | ------------------- |
| F1 | High     | Code generation | Plan     | Open array copy overruns its target     | `src/qbe.rs:310`    |
| F2 | Low      | Diagnostics     | Rejected | Second diagnostic after a missing `END` | `src/parser.rs:88`  |

**Sweep:** `agents/audits/YYYY-MM-DD-<slug>.md`

**Commit:** https://github.com/kkestell/oberon/commit/<sha>

**Changes:** each change, its findings, and its issue.

**Passed review:** each finding whose origin is a reviewed change, with the review.

**Not covered:** the report sections, checks, or components left out, and why.

**Recommended finding** F1, Open array copy overruns its target.
```

List every finding, `Plan` and `Record` findings first, each group by severity, highest first. If there are no findings, replace the table with `No findings warrant a change.` Omit Passed review when no finding came from a reviewed change, and Not covered when the sweep covered its whole scope. Recommend the highest-severity `Plan` finding by ID and title when there is one.
