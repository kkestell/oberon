---
name: oberon-work
description: Implement a plan for the Oberon compiler from `agents/plans/`, or fix the findings of a review from `agents/reviews/`, and leave the changes uncommitted for `/oberon-review`. Proves that each new test protects the change before handing off. Use to carry out a plan or a review's fixes, not to plan or review. Never use it unless the user, or an agent acting on the user's request, invokes it.
argument-hint: "[plan path, or fix <review path>]"
---

Use this skill only when the user, or an agent acting on the user's request, invokes it. Never use it on your own initiative.

## Objective

Change the compiler exactly as the plan or review says, and hand off changes whose checks pass, so that `/oberon-review` finds nothing the implementer could have found. Leave the changes uncommitted. Edit no plan or review. Start other agents only as [Child sessions](#child-sessions) describes.

## Child sessions

When a plan splits into parts that edit disjoint files, and no part needs code another part writes, implement the parts concurrently in child sessions started with Ox's `create_session`, one part each. Examples are a compiler change and a bundled library module against an interface the plan fixes, or independent fixes in separate stages. A split pays off only when each part is substantial.

Before you start the children:

- Write the shared pieces the parts depend on yourself, such as an `ir` node, a type, or a runtime function's signature. If you cannot, keep the work in this session.
- Brief each child with the plan's path, its steps from the Implementation plan and Test plan, and the files only it may edit.
- Tell each child to run only its own unit tests or `cargo build`, reply with `send_message` listing the files it changed, and start no sessions of its own. Tell each child that its siblings edit other files in the same checkout at once, and that their edits are not uncommitted work outside its brief.

Then end your turn until every child has answered.

Afterwards, read the children's changes as one change and run the checks yourself on the final tree, as step 7 describes. Children do not run `make test`. A run in a shared checkout sees the other children's unfinished edits, and the checks count only on the integrated tree.

Keep this work in this session:

- A plan whose steps build on each other.
- Parts that edit the same file.
- A review's fixes, which are usually small and need the review's context.

## Establish the work

1. Run `git status`. The change's worktree holds only this change: implementing a plan starts from one holding only that plan; fixing a review, from one holding only the reviewed change and its plan and review. If anything else is uncommitted, stop and report it to whoever started the work, as `AGENTS.md` ("Workflow") describes. Then read `<work> $ARGUMENTS </work>`. If it names neither a plan in `agents/plans/` nor a review in `agents/reviews/`, ask what to implement and stop. For a review, also read the plan it names.
2. Read `AGENTS.md`, `README.md`, and the open `bug` issues (`gh issue list --label bug`). Read the sections of `references/oberon07-report.pdf` the plan cites.

## Implement a plan

3. Carry out the plan's Implementation plan in order, keeping its Decisions and its settled Check your assumptions entries. Write each test its Test plan names, in the program or test it names. Write each `.expected` file from the behavior the report and the plan define, then compare it with what the compiler produces.
4. Make its Documentation updates, and correct any other document or comment the change makes wrong.
5. Settle what the plan leaves open, such as names, helpers, and where code goes, the way its Decisions would. When the code contradicts the plan, such as a rule, representation, or QBE behavior that is not as it says, or a task that cannot be done as written, stop and report the contradiction instead of choosing another design.

## Fix a review

6. For each `Fix` finding not yet `Resolved`, make the change it states at its cause, and keep the test it names. For each `Record` finding, open the issue it states with `gh issue create --label bug`. Leave `Rejected` findings alone. When a finding's defect does not exist or its fix would contradict the plan, report that with the evidence instead of changing the code.

## Run the checks

7. Run the checks `AGENTS.md` ("Verification") requires on the final tree, after your last edit, and fix each failure the change causes.
8. Prove each new or changed test protects the change: undo the part of the change it guards, run it, see it fail for the reason it names, and restore the change. A test that passes without the change is rewritten until it fails. Run `make test` again after the last restore.

## Final response

If you stopped at step 5, reply with the contradiction, its evidence in the code, and the decision you need, and nothing else. Otherwise reply in the form below and nothing else. Lead with the main point, write plainly, and leave out the steps you took.

```markdown
One or two sentences: what the change does, and whether it is ready for review.

**Files:**

- `src/sema/mod.rs` (modified)
- `tests/corpus/ProcVar.Mod` (created)

**Findings:** F1 fixed; F2 recorded as #123; F3 not fixed: its defect does not exist, because …

**Open choices:** each choice the plan or review left open that a reviewer should check.

**Checks:** `make test` passed; `cargo clippy --all-targets` clean; `cargo fmt --check` clean; each new test fails without the change.
```

List every file created or modified. Under Checks, list each check from steps 7 and 8 with its result on the final tree, and the platform it ran on. Include Findings only when fixing a review. Omit Open choices when there are none.
