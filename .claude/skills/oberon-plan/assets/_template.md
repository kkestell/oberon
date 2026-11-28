# Plan title

Write the plan after making the main decisions. Keep the sections needed to explain the change, the relevant code, the tasks, and the tests. Delete unused headings and placeholder text, including this guidance.

## Goal

The problem, and what should happen when the change is done. Link the issue it resolves, or the audit finding it comes from, if any.

## Related code

- `path/to/file` — What this code does and why it matters to the change.

## Decisions

Choices that may not be clear from the tasks, and what each concern the change touches requires. Omit the concerns it does not touch.

- **Conformance:** each report section by number and title, and what it allows, forbids, and means for the change's constructs and their combinations.
- **Representation:** each size, alignment, layout, QBE type, and calling convention, and the one place that computes it.
- **Code generation:** evaluation order, aliasing, and each emitted QBE construct on x86-64 and ARM64.
- **Runtime checks:** each check, what triggers it, the position it reports, and that no valid operation triggers it.
- **Memory:** where pointers are stored, and how the collector sees each one.
- **Diagnostics:** each error, the token it points at, and its message.
- **Construction:** each invariant and the type, owner, or single source that enforces it.
- **Toolchain:** what the driver reads, writes, and runs, on macOS and Linux.
- **Implementation choices:** each choice the report leaves open, and its `README.md` entry.

## Check your assumptions

Product questions only, most consequential first, or `None.`. Write them in a programmer's terms, without compiler internals. Once the user has settled the list, mark each entry kept or changed, and to what.

1. **The choice, in a few plain words.**
   - **Plan:** What a programmer will see with this choice, and why it was chosen, in a sentence or two.
   - **Alternative:** What they would see instead, and what it would cost them.

## Test plan

- Behavior or failure case, its layer (unit, corpus, errors, failures, or `tests/corpus.rs`), and the existing program or test that gets the case. For a new one, the behavior it guards and why no existing one can carry it.

## Implementation plan

- Task to complete, tied to its files, in the order it should be done.

## Documentation updates

- The owning document for each fact the change alters. Omit this section if there is none.
