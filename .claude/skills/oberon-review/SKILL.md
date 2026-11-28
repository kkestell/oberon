---
name: oberon-review
description: Review Oberon compiler code in uncommitted changes, a commit, a branch, a pull request, or named files, against its plan, the Oberon-07 report, `README.md`, and `AGENTS.md`, and write the review in `agents/reviews/`, marking each confirmed finding to fix or to record, and each rejected one with its reason. Fixes nothing. Run again with an existing review to verify the fixes made for it. Do not use for plan critiques or standalone documentation reviews. Never use it unless the user, or an agent acting on the user's request, invokes it.
argument-hint: "[review scope or pull request, and the plan it implements, or verify <review path>]"
---

Use this skill only when the user, or an agent acting on the user's request, invokes it. Never use it on your own initiative.

## Objective

Review the code and write a review that tells whoever implemented it exactly what to change. Give every finding one action, as `AGENTS.md` ("Defects") defines the outcomes:

- `Fix`: a confirmed defect, or a design, test, or documentation problem whose fix costs less than keeping it.
- `Record`: a confirmed defect that cannot be fixed yet, because it needs reproducing or depends on QBE, bdwgc, or host toolchain behavior the compiler cannot change. The implementer opens a `bug` issue.
- `Rejected`: speculative, not reached in normal use, a misreading of the report or the intended behavior, or cheaper to keep than to fix, such as an unmeasured compile-time cost. The reason is recorded so the finding is not raised again.

Change no code, tests, or documentation, and stage or commit nothing. Edit only the review file. Start other agents only as [Child sessions](#child-sessions) describes.

## Child sessions

The review is proportional to the change. Review a contained change yourself, with no children, as `AGENTS.md` ("Workflow") defines one. For a larger change, start a concern reviewer for each concern below that the change reaches too deeply to check alongside the others, as child sessions started concurrently with Ox's `create_session` on this session's model and effort. Each one gives a single concern its whole attention:

- **Language:** `Conformance`, `Diagnostics`. It lists every construct the change accepts, rejects, or gives a meaning, and checks each against the report sections that define it, alone and combined with the constructs it nests in: open arrays, VAR parameters, record extensions, nested procedures, imported names, and constant expressions. It writes a small program for each combination it doubts.
- **Generated code:** `Representation`, `Code generation`, `Runtime checks`, `Memory`, `Toolchain`. It reads the emitted QBE IL for programs that reach the change, and checks sizes, offsets, evaluation order, aliasing, the checks a valid program never trips, and every pointer the collector must see, at the limits `README.md` states, on the host platform.
- **Construction:** `Construction`, `Simplicity`, `Testing`, `Conventions`, `Documentation`.

Start a further child for a suspected finding whose confirmation needs a long reproduction, such as a program that exercises the collector under allocation pressure.

Brief each child as follows:

- Give it the base revision, the revision or working tree under review, the plan's path when there is one, and its concern or suspected finding with the categories from step 5 that apply. Give it nothing else, so it reads the code without the implementer's account or your suspicions.
- Tell it to report each suspected finding with its location, a program that shows it with the output it gives and the output the report requires, and to propose no action. A concern reviewer also lists the constructs or programs it checked.
- Tell it to change no files except temporary ones it removes, keep probe programs and their binaries outside the checkout, reply with `send_message`, and start no sessions of its own.
- End your turn until every child has answered.

A child proposes findings, and you decide them. Confirm every finding a child reports yourself, as step 6 describes, and give it its action.

Keep this work in this session:

- The plan's intent.
- Product questions to the user.
- Running the checks at step 8.
- Verifying fixes, which works from the review's own findings.
- Writing the review.

Correctness matters for the programs people write and for the report's meaning, as `AGENTS.md` ("Defects") defines a defect. Handling every case that could occur does not.

## Choose what to review

1. Read `<review_scope> $ARGUMENTS </review_scope>`. If it asks to verify an existing review, go to [Verify fixes](#verify-fixes). Ask the user only when the answer would change what you review.
2. For uncommitted changes, a commit, or a branch, review the changes and the code that calls or depends on them. For a pull request that did not come through the workflow, read it with `gh pr view` and `gh pr diff`, and review it in its worktree or in one made with `gh pr checkout <number> --worktree ~/.local/share/worktrees/oberon/<branch>`. For named files, review those files in full. The base revision is `git merge-base origin/main HEAD` for uncommitted changes, a branch, or a pull request, and the commit's parent for a commit. Record it and the state of the working tree you reviewed.
3. Read `AGENTS.md`, `README.md`, and the open `bug` issues (`gh issue list --label bug`). Read the sections of `references/oberon07-report.pdf` that define the constructs under review. If the scope names a plan in `agents/plans/`, read it: its Goal, its Decisions, and its settled Check your assumptions entries are the requirements.

## Review

4. Trace behavior through the stages, the emitted IL, the runtime, and the tests. Judge implementation choices by their purpose and consequence. Do not treat a language feature or coding pattern as a defect on its own.
5. Check the code for each of these categories the scope reaches. Check `Intent` yourself, and the rest yourself or through the concern reviewers you started:
   - **Intent.** The change delivers the plan's Goal, keeps its Decisions and the user's answers, and stays within it. Behavior a programmer can observe changes only as the plan says.
   - **Conformance.** The compiler accepts every program the report allows for the constructs the change touches, rejects every one it forbids, and gives each the report's meaning, cited by section, including in combination with the constructs it nests in.
   - **Representation.** Each size, alignment, offset, and QBE type is computed in one place and agrees everywhere it is read, and stays within the limits `README.md` states.
   - **Code generation.** Operands are evaluated in the order the program relies on, a designator aliased by an actual parameter or by the other side of an assignment gives the report's result, and the emitted IL is valid on x86-64 and ARM64.
   - **Runtime checks.** Each check `README.md` lists fires on the operation that violates it, at the position it reports, after the output written before it, and never on a valid operation.
   - **Memory.** Every pointer the program can still reach is visible to the collector: none in an atomic allocation, in unscanned memory, or held only in a form the collector does not recognize.
   - **Diagnostics.** Each error points at the token that causes it, states the mistake in the report's terms, and one mistake yields one diagnostic.
   - **Construction.** The code the change adds cannot build a form the design forbids, as `AGENTS.md` ("Correct by construction") describes. Findings include fields valid only in one variant held beside a flag or as options every reader checks, one fact computed in two stages, a rule each caller decides for itself, and a check repeated past the stage that owns it.
   - **Toolchain.** The driver reads and writes only its input, its output, and its own temporary files, finds the support directory and modules as `README.md` says, and reports a failing command's reason.
   - **Correctness.** Other required behavior: results, bundled module behavior, and error reporting.
   - **Testing.** Each behavior the change adds or fixes has a kept test that fails without it, at the cheapest layer `AGENTS.md` ("Verification") lists. Each `.expected` file holds the report's answer, not just the compiler's output.
   - **Simplicity.** Code that adds no required behavior, including speculative options, fallbacks, and handling for forms `sema` already rules out.
   - **Conventions.** The rules in `AGENTS.md`, such as diagnostic format and one name per concept.
   - **Documentation.** Each changed fact is stated by the document `AGENTS.md` assigns it, and no document contradicts the code.
6. Confirm each suspected finding by tracing the code, writing a small program that shows it, or reading the emitted IL. Keep probe programs and binaries outside the checkout. Report missing handling only when the report or a program people write needs it. Do not ask for tests of hypothetical cases. Leave out what you cannot confirm. Reject a finding whose trigger needs an injected fault or an unusual environment, with that reason. Revert every edit a check needs before you finish.
7. Skip a defect that an open `bug` issue records, unless the change resolves that issue or what the issue waits on has changed. Check that the change fixes each issue it resolves.
8. Take the checks from the Checks in `/oberon-work`'s final response: each check `AGENTS.md` ("Verification") requires ran on the final tree and passed, and each new test was shown to fail without the change. A required check that is missing or failed is a finding. Run `make test` yourself to confirm the final tree.

## Write the review

9. Give each finding its action, as the Objective defines them. When the right fix raises a product question, as `AGENTS.md` ("Workflow") defines one, that the plan and the user's answers do not settle, ask the user, one focused question at a time: what a programmer would see happen, the options as they would experience them, and your recommendation, without compiler internals. Wait for the answer, and make it the finding's `Fix`. What the report settles is not a product question. Design and internal choices, and how a rare case behaves, are yours; severity, size, and file count alone do not make a product question.
10. Read this skill's `assets/_template.md` and write the review in `agents/reviews/`, named `YYYY-MM-DD-<slug>.md`, where the slug is the branch name.
11. For each `Fix`, state the change to make at the cause, and the test to keep: its layer, the behavior it guards, and the existing program or test that should carry it when one already reaches the case. For each `Record`, state the `bug` issue to open: its worst cost, how it was confirmed, and what it waits on. For a fix the user decided, state their decision.
12. Give the final response and stop.

## Verify fixes

Run this when asked to verify the fixes for an existing review.

13. Read the review. Inspect the changes made since it was written, and the code each `Fix` and `Record` finding names.
14. For each `Fix` and `Record` finding, confirm the change addresses its cause, and that its test exists and passes. A `Record` finding is resolved by its `bug` issue. Mark each finding `Resolved` or `Open`, with the evidence. Do not raise a `Rejected` finding again.
15. Review the changes made since the review as in [Review](#review), for regressions and new defects, and apply step 8 to the final response of the fixes. Add each new finding with the next ID and its action.
16. Add a verification round to the review: the revision you checked, each finding's status, the new findings, and the checks run. Then give the final response and stop.

## Final response

Reply in the form below and nothing else, for a review and for a verification. Lead with the main point, write plainly, and leave out the checks that passed, the suspected findings you ruled out, and the steps you took.

```markdown
One or two sentences: the verdict, and the number of findings by action and, after verification, by status.

| ID | Severity | Action   | Status | Title                                       | Location                  |
| -- | -------- | -------- | ------ | ------------------------------------------- | ------------------------- |
| F1 | High     | Fix      | Open   | VAR parameter aliasing copies the old value | `src/qbe.rs:212`          |
| F2 | Low      | Rejected | —      | Constant folding repeats a type lookup      | `src/sema/constant.rs:88` |

**Review:** `agents/reviews/YYYY-MM-DD-<slug>.md`

**Verdict:** Fixes needed. (or: Ready to commit.)
```

List every finding, most severe first; if there are none, replace the table with `No findings.` The verdict is `Ready to commit` only when every `Fix` and `Record` finding is `Resolved` and every check passed.
