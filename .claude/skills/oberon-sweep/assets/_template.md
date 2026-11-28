# Sweep title

Delete placeholder text and unused sections, including this guidance. Give every finding an ID: `Plan` and `Record` findings first, then `Rejected`, each group by severity, highest first: `F1`, `F2`, and so on. Each `Plan` and `Record` finding gets its own section. `Rejected` findings with a short reason can share a section that lists each with its reason. Do not nest findings under severity, category, or action headings.

Severity describes the cost of leaving the finding as it is, and orders the work. The action is decided separately.

- `High`: a valid program miscompiled, a pointer the collector cannot see, a runtime check that fires on a valid operation, or a compiler crash or hang, that a program people write can trigger.
- `Medium`: a program the report forbids accepted or one it allows rejected, a missing runtime check, a misplaced or wrong diagnostic, or a bundled module that differs from its documented behavior.
- `Low`: a test or document that misleads whoever relies on it, or dead code with a concrete cost to keep.

Categories: `Conformance`, `Representation`, `Code generation`, `Runtime checks`, `Memory`, `Diagnostics`, `Toolchain`, `Correctness`, `Testing`, `Documentation`, `Simplicity`, as `/oberon-review` defines them. Dead code is `Simplicity`.

Actions: `Plan`, `Record`, `Rejected`, as the skill defines them.

## Scope and evidence

The revision and working tree swept, the platform the probes ran on, and the earlier sweeps, audits, and fixed defects read.

Children, with the report sections, runtime checks, component, or tests and docs each covered:

1. Child: report sections; runtime checks and implementation choices.

Gaps:

- Each material gap in coverage, including report sections, checks, or components left out and checks that could not run.

## Summary

Nothing was fixed.

| ID | Severity | Category        | Action   | Title                                   |
| -- | -------- | --------------- | -------- | --------------------------------------- |
| F1 | High     | Code generation | Plan     | Open array copy overruns its target     |
| F2 | Low      | Diagnostics     | Rejected | Second diagnostic after a missing `END` |

If there are no findings, replace the table with `No findings warrant a change.` and omit the finding sections.

## Changes

| Change           | Findings | Owner        | Issue |
| ---------------- | -------- | ------------ | ----- |
| Open array copy  | F1       | `src/qbe.rs` | #N    |

The change to take up first, and why.

## F1. Open array copy overruns its target

High · Code generation · Plan

What happens, when, and what it affects, in short paragraphs. Cite the report section or `README.md` entry when one applies.

### Places

- `path/to/file.rs:42`: what this place does.

### Evidence

The program that shows it, its output, and the output the report requires, or the trace, and whether it was reproduced or traced in the source.

```oberon
MODULE Probe;
  ...
END Probe.
```

### Origin

The commit that introduced the defect, and that change's review in `agents/reviews/` when there is one, or `Unknown`.

### Action

For `Plan`, the change at the cause, and whether it may change what a programmer sees. For `Record`, what the `bug` issue waits on. For `Rejected`, the reason. Name the `bug` issue opened for a `Plan` or `Record` finding.

## Checks run

- Each check you or a child ran and its result.
