# Audit title

Delete placeholder text and unused sections, including this guidance. Give every finding an ID: `Plan` findings first, then `Rejected`, each group by cost, highest first: `F1`, `F2`, and so on. Each finding gets its own section. Do not put findings in bullets, and do not nest them under cost or action headings.

Cost describes what keeping the structure costs, and orders the work. Choose the level by the size of the harm as well as its kind: how often the programs people write reach it, and what it costs them. The action is decided separately.

- `High`: the structure has caused miscompilations, crashes, or invisible pointers, or a program people write can still reach such a wrong form.
- `Medium`: the structure has caused defects in uncommon but realistic programs, or forces checks, special cases, or duplicated computation on every change that touches it.
- `Low`: the structure permits wrong forms only in unlikely programs, and costs readers little.

Actions: `Plan`, `Rejected`, as the skill defines them.

## Scope and evidence

The revision and working tree audited, the history covered (since which revision or audit), and the earlier audits read.

Gaps:

- Each material gap in coverage.

## Summary

| ID | Cost | Action   | Title                                       | Places |
| -- | ---- | -------- | ------------------------------------------- | ------ |
| F1 | High | Plan     | Record layout computed in both sema and qbe | 4      |
| F2 | Low  | Rejected | Two similar constant folders                | 2      |

If there are no findings, replace the table with `No findings.` and omit the finding sections.

## F1. Record layout computed in both sema and qbe

High · Plan

The structure, and the wrong forms it lets the code build, in short paragraphs.

### Places

- `path/to/file.rs:42` — what this place does with the fact or rule.

### Defects

Each defect the structure caused, with its review finding, issue, or commit, and whether its fix changed the structure or special-cased the symptom. `None.` when the finding rests on a reachable wrong form alone.

### Evidence

How you confirmed the structure and its reachable wrong forms: the trace, program, or emitted IL.

### Replacement

For `Plan`, the owner or representation that leaves no wrong form to build, what it removes, the cost of the change, and whether it may change what a programmer sees. For `Rejected`, the reason.

## Checks run

- Each check you ran and its result.
