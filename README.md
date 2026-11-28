# Oberon

An ahead-of-time native compiler for [Oberon-07](references/oberon07-report.pdf), written in Rust and targeting [QBE](https://c9x.me/compile/).

It compiles Oberon-07 modules (`.Mod`) to QBE intermediate language, lowers them to assembly with a vendored copy of QBE, and links them with the host C compiler against a small C runtime and the Boehm–Demers–Weiser garbage collector to produce standalone native executables.

## Quick start

### Prerequisites

- A Rust toolchain supporting Rust 2024 edition (`cargo`)
- A POSIX environment with `make`, a C compiler (`cc`), and `ar`

QBE (1.3) and bdwgc (8.2.12) are vendored in `vendor/`, so no external QBE or garbage collector installation is required. Generated binaries target the host architecture supported by QBE (such as x86-64, ARM64, and RISC-V 64 on macOS and Linux).

### Build and install

```sh
make
```

This builds `target/release/oberon` and stages QBE, `liboberon.a`, and the bundled library modules under `target/lib/oberon/`.

To install into `~/.local` (or another prefix via `PREFIX`):

```sh
make install
# or
make install PREFIX=/usr/local
```

This installs `$(PREFIX)/bin/oberon` and `$(PREFIX)/lib/oberon/`. Run `make uninstall` to remove them.

### Compile and run a program

Save `Hello.Mod`:

```oberon
MODULE Hello;
  IMPORT Out;
BEGIN
  Out.String("Hello, Oberon!"); Out.Ln
END Hello.
```

Compile and run it:

```sh
oberon Hello.Mod
./Hello
```

## Usage

```text
oberon [-o output] <file.Mod>
```

- Without `-o`, the executable is placed in the current working directory and named after the input file stem (e.g., `Hello.Mod` produces `./Hello`).
- Intermediate QBE IL (`.ssa`) and assembly (`.s`) files are written to a temporary directory and removed after linking. No symbol files or build artifacts are written beside your source files.
- Set `RUST_LOG=debug` to print parsed ASTs, lowered IR, and backend commands to stderr.

### Module resolution

Every module `M` must be stored in a file named `M.Mod` with exact case-sensitive spelling (enforced even on case-insensitive filesystems).

When compiling a root module and its transitive imports, the compiler searches two locations in order:

1. The directory containing the root source file (allowing local modules to shadow bundled ones)
2. The compiler's support directory (`../lib/oberon` relative to the canonicalized `oberon` executable)

Modules are compiled and initialized in dependency-first order; import cycles are diagnosed as errors.

## Language & runtime

The compiler implements Oberon-07 as specified in the Revised Oberon Report (`references/oberon07-report.pdf`), omitting the optional low-level `SYSTEM` module.

- **Basic types**: `INTEGER` (32-bit signed), `REAL` (IEEE 754 binary32), `BOOLEAN` (4 bytes), `SET` (32-bit bitset, elements `0..31`), `CHAR` (1 unsigned byte), `BYTE` (1 unsigned byte, `0..255`).
- **Structured & reference types**: fixed and open arrays (including multidimensional), records with single-inheritance type extension, pointers to records (`NEW`, `NIL`, explicit and implicit dereferencing), and procedure types.
- **Control flow & type operations**: `IF`/`ELSIF`/`ELSE`, value and type `CASE`, `WHILE`/`ELSIF`, `REPEAT`/`UNTIL`, `FOR ... TO ... BY`, `RETURN` expressions, `IS` type tests, and type guards `v(T)`.
- **Predeclared procedures**: `ABS`, `LEN`, `ODD`, `FLOOR`, `FLT`, `LSL`, `ASR`, `ROR`, `ORD`, `CHR`, `INC`, `DEC`, `INCL`, `EXCL`, `PACK`, `UNPK`, `ASSERT`, `NEW`.
- **Garbage collection**: Heap allocations via `NEW` are managed by the vendored Boehm–Demers–Weiser collector (single-threaded, interior pointers enabled; pointer-free records use atomic allocations).
- **Runtime safety checks**: Nil pointer dereferences, nil procedure calls, array and open-array bounds, `DIV`/`MOD` by zero, `ABS` overflow, `FLOOR` and `UNPK` domain errors, unmatched `CASE`, failed type guards, shift/set/`BYTE`/`CHR` range checks, and `ASSERT` failures flush stdout, print `Module:line:col: <reason>` to stderr, and exit with status 1.
- **Limits**: Individual types, module/procedure storage, and total program static data are bounded to 1 GiB.

## Standard library

Six modules are bundled in `lib/` and available to any program via `IMPORT`:

| Module | Purpose |
| --- | --- |
| `Out` | Formatted output to stdout (`Open`, `Char`, `String`, `Int`, `Hex`, `Real`, `Ln`) |
| `In` | Formatted input from stdin (`Done`, `Open`, `Char`, `Int`, `Real`, `String`, `Name`, `Line`) |
| `Strings` | Null-terminated character-array operations (`Length`, `Insert`, `Append`, `Delete`, `Replace`, `Extract`, `Pos`, `Cap`) |
| `Math` | `REAL` constants (`pi`, `e`) and functions (`sqrt`, `power`, `exp`, `ln`, `log`, `round`, trig, and hyperbolic functions) |
| `Files` | Oberon file and `Rider` I/O (`Old`, `New`, `Register`, `Close`, `Purge`, `Delete`, `Rename`, `Length`, `GetDate`, `Set`, `Pos`, `Base`, `Read*`/`Write*`, `GetError`) |
| `Program` | Command-line arguments and exit status (`count`, `Arg`, `Exit`) |

## Testing

```sh
make test
```

`make test` stages the support directory (`target/lib/oberon/`) and runs `cargo test`, covering:

- Unit tests across the compiler stages and module lookup
- End-to-end compilation and execution tests in `tests/corpus/` (88 programs)
- Expected compile-time diagnostics in `tests/errors/` (100 cases)
- Expected runtime traps in `tests/failures/` (60 cases)

## Repository layout

- `src/` — Compiler pipeline: `lexer.rs`, `parser.rs`, `ast.rs`, `sema/`, `ir.rs`, `qbe.rs`, `driver.rs`, `diag.rs`, `main.rs`
- `lib/` — Bundled Oberon-07 standard library modules (`.Mod`)
- `runtime/` — C runtime (`oberon.c`) and standard library backing functions (`standard.c`)
- `vendor/` — Unmodified upstream releases of QBE and bdwgc (see [`vendor/README.md`](vendor/README.md))
- `tests/` — Integration test harness (`corpus.rs`) and test suites
- `references/` — The Oberon-07 language report
- `AGENTS.md` — Instructions for coding agents, including the development workflow
- `.claude/skills/` — The `oberon-*` workflow skills (see [`.claude/skills/README.md`](.claude/skills/README.md))
- `agents/` — Workflow records: plans, reviews, and audits
