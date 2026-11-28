---
name: oberon-audit
description: Audit the Oberon compiler for structures that let classes of defects happen, such as a form the types allow but the language forbids, one fact computed in two stages, or a rule several callers decide for themselves. Draws on past plans, reviews, fixes, and known issues as evidence, confirms each structure in the code, and writes the audit in `agents/audits/`, marking each finding to plan or rejected with its reason. Fixes nothing. The user chooses which findings to take through the project workflow. Never use it unless the user, or an agent acting on the user's request, invokes it.
argument-hint: "[scope: whole repository, a stage, or since a revision or earlier audit]"
---

Use this skill only when the user, or an agent acting on the user's request, invokes it. Never use it on your own initiative.

## Objective

Find the structures in the compiler that let defects happen, and write an audit that tells the user which are worth changing. A structure is worth changing when keeping it costs more than replacing it: the defects it has caused, the defects it still permits, and the checks, special cases, and duplicated computations it forces on every reader. Give every finding one action:

- `Plan`: a confirmed structure whose replacement costs less than keeping it.
- `Rejected`: speculative, a misreading of the intended design, or cheaper to keep than to replace. The reason is recorded so the next audit does not raise it again.

The audit recommends which finding to take up first. The user chooses which findings go through the [project workflow](../../../AGENTS.md#workflow).

Change no code, tests, or documentation. Edit and commit only the audit file, push it to `main`, and open, edit, and close `bug` issues for its findings. Do not start other agents.

## Gather the evidence

1. Run `git status`. If the checkout has uncommitted changes, stop and report them to whoever asked for the audit, as `AGENTS.md` ("Workflow") describes. Then read `<audit_scope> $ARGUMENTS </audit_scope>`. With no scope, audit the whole repository since the last audit in `agents/audits/`, or all history if there is none. Record the revision and the state of the working tree you audit.
2. Read `AGENTS.md` and `README.md`, and the sections of `references/oberon07-report.pdf` that define the constructs in scope.
3. Read the earlier audits in `agents/audits/` and the `bug` issues, open and closed (`gh issue list --label bug --state all`), and note which earlier findings have landed and which are still open. Do not raise a finding an earlier audit or review rejected unless the evidence its reason rests on has changed.
4. Collect the defects in scope, starting with the `Fix` and `Record` findings in `agents/reviews/`, the `bug` issues, and the merged pull requests in scope (`gh pr list --state merged`). Then read the messages of the commits in scope, and read the diff of a commit that fixes behavior only when no review explains it. For each defect, note what went wrong, where, and what the fix changed: the structure that allowed it, or a special case at the symptom.

## Find the structures

5. Group the defects by the cause they share, across constructs, stages, and files. Two defects with one cause, a fix that special-cased one construct, and a fix that had to touch several stages to keep them in agreement each point at a structure. For each group, ask why the code could reach the wrong form at all.
6. Read the code in scope for structures no defect has exposed yet. Ask of each fact, such as a type's size, a field's offset, or a symbol's name, what keeps every reader in agreement, and of each language rule who decides it. The structures `AGENTS.md` ("Correct by construction") names are the common ones; also look for a rule written twice that must agree, such as compatibility checked once for assignment and again for parameters, a fact recomputed in `qbe` that `sema` already decided, one concept with several names or representations, an AST or `ir` shape that admits forms the language forbids, special cases gathering at one construct, checks for forms `sema` already rules out, and options and fallbacks no current requirement needs. Code that looks alike but need not agree is not a finding.
7. For each candidate, establish:
   - The structure, and every place it appears in the code.
   - The wrong forms it lets the code build, which of them have happened, with the defects that showed them, and which a program can reach now.
   - The structure that would make those forms impossible to build. Treat the existing design as earlier choices, open to question: for each fact or rule involved, list every place that computes or decides it, and ask which single owner or representation would leave no wrong form to build.
   - What the replacement removes: the checks, duplicated computations, and special cases that exist only because of the structure.
8. Confirm each candidate by tracing the code, writing a program that reaches a wrong form, or reading the emitted IL. Keep probe programs and binaries outside the checkout. A candidate that has caused no defect and permits no wrong form a program reaches is `Rejected` as speculative. A structure whose past defects were each special-cased at the symptom is not speculative, even when no program reaches a wrong form today: the special cases, and the next construct that must repeat them, are its cost.
9. Give each confirmed structure its action, weighing the cost of keeping it against the cost of replacing it: the code and tests the change touches, the risk to programs that compile today, and whether it changes anything a programmer can observe. When a plan chose the structure on purpose, quote the plan's reason and weigh it; the replacement has to answer it. Prefer the replacement that deletes the most code. Whether a replacement would change what a programmer sees is for `/oberon-plan` to settle with the user; note it, and do not ask.

## Write the audit

10. Read this skill's `assets/_template.md` and write the audit in `agents/audits/`, named `YYYY-MM-DD-<slug>.md`, with a slug naming the audit.
11. Make each `Plan` finding complete enough to plan from: the structure, every place it appears, the defects it caused, the wrong forms it still permits, the owner or representation that replaces it, and what the replacement removes. Leave the design of the change to the plan. Record a candidate as a `Rejected` finding only when a later audit or review would otherwise raise it again: an earlier review raised it, or it has the shape of a structure this audit looks for. State the reason.
12. Open one issue labeled `bug` for each `Plan` finding, with `gh issue create --label bug`: a title naming the defect, one sentence on what goes wrong, and a link to the finding's section, `https://github.com/kkestell/oberon/blob/main/agents/audits/<file>#<section>`, which resolves once the audit is pushed. Close the issue of an earlier finding that has landed, and edit one this audit shows is stale.
13. Commit the audit file alone, with the audit's title as the subject. Run `git fetch` and `git rebase origin/main`, and push straight to `main` with `git push origin HEAD:main`.
14. Give the final response and stop.

## Final response

Reply in the form below and nothing else. Lead with the main point, write plainly, and leave out the candidates you ruled out without recording them and the steps you took.

```markdown
One or two sentences: what the audit found, and the number of findings by action.

| ID | Cost   | Action   | Title                                         | Places |
| -- | ------ | -------- | --------------------------------------------- | ------ |
| F1 | High   | Plan     | Record layout computed in both sema and qbe   | 4      |
| F2 | Low    | Rejected | Two similar constant folders                  | 2      |

**Audit:** `agents/audits/YYYY-MM-DD-<slug>.md`

**Commit:** https://github.com/kkestell/oberon/commit/<sha>

**Still open:** 4 `bug` issues, the highest-cost Open array copy overruns its target.

**Recommended finding** F1, Record layout computed in both sema and qbe.
```

List every finding, `Plan` findings first, each group by cost, highest first. If there are no findings, replace the table with `No findings.` Places is the number of places the structure appears. Give the number of open `bug` issues and the highest-cost one, or omit the line when none are. Recommend the highest-cost `Plan` finding by ID and title when there is one.
