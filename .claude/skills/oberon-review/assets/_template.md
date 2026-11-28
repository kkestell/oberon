# Review title

Delete placeholder text and unused sections, including this guidance. Give every finding an ID in severity order, most severe first: `F1`, `F2`, and so on; findings added during verification take the next IDs. Each finding gets its own section. Do not put findings in bullets, and do not nest them under severity or category headings.

Severity describes the cost of leaving the finding as it is, and orders the work. The action is decided separately.

- `High`: a valid program miscompiled, a pointer the collector cannot see, a runtime check that fires on a valid operation, or a compiler crash or hang, that a program people write can trigger.
- `Medium`: a program the report forbids accepted or one it allows rejected, a missing runtime check, a misplaced or wrong diagnostic, or code that makes future changes materially riskier or more expensive.
- `Low`: no effect on behavior and little effect on future changes.

Actions: `Fix`, `Record`, `Rejected`, as the skill defines them. Status: `Open` or `Resolved` for `Fix` and `Record`; `—` for `Rejected`.

Categories: `Intent`, `Conformance`, `Representation`, `Code generation`, `Runtime checks`, `Memory`, `Diagnostics`, `Construction`, `Toolchain`, `Correctness`, `Testing`, `Simplicity`, `Conventions`, `Documentation`, as the skill defines them.

## Scope and coverage

What you reviewed: the base revision, the working tree state, and the plan you checked it against, if any.

Gaps:

- Each material gap in coverage.

## Summary

| ID | Severity | Category        | Action   | Title                                       |
| -- | -------- | --------------- | -------- | ------------------------------------------- |
| F1 | High     | Code generation | Fix      | VAR parameter aliasing copies the old value |
| F2 | Low      | Simplicity      | Rejected | Guard for a form `sema` rules out           |

If there are no findings, replace the table with `No findings.` and omit the finding sections.

## F1. VAR parameter aliasing copies the old value

High · Code generation · Fix · `src/qbe.rs:212`

What happens, when, and what it affects, in short paragraphs. Cite the report section when one applies. Use a list only for a real enumeration, such as several locations.

### Evidence

How you confirmed it: the program, its output, the output the report requires, or the trace.

```oberon
MODULE Probe;
  ...
END Probe.
```

### Action

For `Fix`, the change to make at the cause, and the test to keep: its layer, the behavior it guards, and the existing program or test that should carry it. For `Record`, the `bug` issue to open: worst cost, how it was confirmed, and what it waits on. When the fix needed a product decision, the user's answer. For `Rejected`, the reason.

## Checks run

- Each check you ran and its result.

## Verification 1

The revision checked, and the checks run.

| ID | Status   | Evidence                                         |
| -- | -------- | ------------------------------------------------ |
| F1 | Resolved | `tests/corpus/VarAlias.Mod` covers the fix       |

New findings, each in its own section above with the next ID.

## Verdict

`Fixes needed` or `Ready to commit`, referring to findings by ID. Update it after each verification round.
