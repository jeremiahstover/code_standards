# Lua and musl compared

This compares the [Lua standards](../standards/lua/STANDARDS.md) (144 rules) with the
[musl standards](../standards/musl/STANDARDS.md) (148 rules). The two sets were extracted
independently, neither drawing on the other. This comparison is a separate step that works only
from the finished sets. See also [sqlite-musl.md](sqlite-musl.md), [sqlite-lua.md](sqlite-lua.md),
the three-way [lua-musl-sqlite.md](lua-musl-sqlite.md), and [matrix.md](matrix.md), where later
codebases are compared.

Lua is an embeddable interpreter that reports errors with `longjmp`. musl is a system C library
built for static linking. They differ in purpose, error model, build model and how they are
tested, so where they agree it is more likely conviction than shared circumstance.

## Where they agree

Each row is one idea both projects hold, with the rules that state it. "Core" means the rule holds
across that whole codebase.

### 1. Every boundary has exactly one translation point

| Idea | Lua | musl |
|---|---|---|
| Errors use one internal representation and are converted once, where they leave | ERR-003 (status codes defined once, converted at the boundary), core | ERR-001 (raw `-errno` inside, `__syscall_ret` once at the public return), ERR-002, core |
| Foreign data structures never leak inward or outward | API-001 (values cross only through the virtual stack; no pointers to internal cells), core | TYP-002 (kernel structs private, translated field by field), core |
| Callers see an opaque handle, never the implementation's fields | API-002, core | TYP-005, core |

**Principle:** decide where representation changes, do it in one place, and keep internal forms
out of the interface.

### 2. Do the risky work first, commit last

| Lua | musl |
|---|---|
| ERR-007: every fallible allocation before changing the structure; caller-visible fields written only once nothing can fail (core) | ERR-004: every fallible step before the point of no return; publish the change last (core) |
| MEM-003: new objects set to a safe empty state before anything can fail (core) | MEM-002/003: allocate only for what the caller receives, as one block with one free (core) |

**Principle:** a failure part-way through must leave the world exactly as it was. Order the code
so this follows from structure, not from cleanup.

### 3. Limits are named, typed and checked before the arithmetic

| Idea | Lua | musl |
|---|---|---|
| Overflow ruled out before computing, with a guard that cannot itself overflow | LIM-003, core | LIM-002, core |
| Range check as one unsigned comparison | LIM-004, core | LIM-001, core |
| Every limit has a name, fits the type that holds it, and says where its value comes from | LIM-001, LIM-002, core | LIM-003, LIM-006, core |
| Bytes handled as `unsigned char` | TYP-009 (`cast_uchar` for `<ctype.h>`), core | TYP-001, core |

**Principle:** never compute first and check afterwards. Every bound is a named constant whose
reason is written down.

### 4. Platform and compiler details stay out of generic code

| Idea | Lua | musl |
|---|---|---|
| A platform supplies a capability; generic code supplies a default only if none was given | PRT-001 (`#if !defined(X)` defaults), core | MAC-002 (`#define a_cas a_cas`, `#ifndef` default), core |
| Non-standard features sit behind a macro with a working standard fallback | PRT-003, core | PRT-007, PRT-014, core |
| Undefined behaviour is avoided, and deliberate departures from the standard are commented | PRT-009, core | PRT-001 (selection by property, `#error` at the end of each chain), TYP-008 (punning only through unions), core |
| The code compiles in a strict standard dialect | PRT-006 (C89, C99 and C++), core | PRT-009 (freestanding C99), local |

**Principle:** generic code never asks "which platform am I on?". It uses a capability, and
something else decides how that capability is provided.

### 5. Namespace and visibility are enforced by the build, not by discipline

| Idea | Lua | musl |
|---|---|---|
| Every symbol's visibility is set explicitly by a macro defined once | MOD-002, core | API-019, MOD-003, core |
| Names carry their layer or visibility in a prefix | NAM-001, NAM-002, core | NAM-001, core |
| Fixed suffixes state a variant's contract | NAM-003 (`_`, `x`, `k`, `l`, `N`, `raw`), core | NAM-003 (`_r`, `_l`, `_cp`, `_unlocked`, `f`/`l`), core |

**Principle:** a reader can tell from a name alone where it is declared, who may call it and what
it promises.

### 6. One implementation; everything else is a thin wrapper

| Lua | musl |
|---|---|
| API-004: one general function with a policy argument; common shapes are one-line macros (core) | API-001: one worker; every derived, legacy or untimed sibling is a one-line call (core) |
| CTL-007: siblings that differ by a flag are one-line wrappers (core) | NAM-002: variant and legacy names are aliases, never second copies (core) |

**Principle:** behaviour lives in exactly one place, and variants only adapt arguments.

### 7. The host controls the resources

| Lua | musl |
|---|---|
| MEM-001: every allocation goes through one injectable `frealloc` (core) | MEM-001: malloc stays replaceable; internal allocations use a hidden allocator (core) |
| STA-001: no mutable global state; everything hangs off the state passed first (core) | STA-001/002: process-wide state in one hidden struct, per-thread state in the thread descriptor (core) |

**Principle:** every piece of mutable state, and every allocation, has one known home that the
embedding program can see or replace.

### 8. Fast path first

| Lua | musl |
|---|---|
| PRF-001: inline fast path for the dominant case, out-of-line slow path (core); PRF-002: `l_likely`/`l_unlikely` (core) | PRF-002: common case first and return early; inline uncontended lock path, `__noinline__` slow path (core) |

### 9. Smaller agreements

- **Neither uses bare `assert` in library code.** Lua uses its own `lua_assert`, compiled out of
  release builds (INV-001). musl uses comments and a crash on impossible states (INV-001,
  INV-002).
- **Tiny helpers stay local rather than shared.** Lua defines file-local macros near the top of
  the file (MAC-005, core). musl duplicates small helpers in each file that needs them (MOD-008,
  core).
- **A header macro never replaces the real function.** Lua writes parenthesised names in
  prototypes (MAC-003). musl keeps the real function defined (MAC-003, core).
- **Compile-time contract checks.** Lua rejects incompatible combinations with `#error`
  (PRT-004). musl uses `#error` and negative-array-size checks (INV-003, core).
- **`goto` is disciplined, never arbitrary.** Both use it for shared tails and early exits (Lua
  CTL-002, musl CTL-001). They differ on cleanup; see below.

## Where they differ, and why

Each difference follows from a difference in what the project is.

| Topic | Lua | musl | What drives it |
|---|---|---|---|
| **Error model** | Raise through a non-returning function and unwind with `longjmp` (ERR-001, ERR-002). `goto` is never used for cleanup, because the unwinder handles it (CTL-002). | Return codes. Cleanup through forward `goto` to tail labels (CTL-001). | Lua needs errors to cross user code; a libc must follow the C and POSIX conventions. |
| **Internal checks** | Many debug-only assertions, compiled out of release builds (INV-001 to INV-008). | No `assert` at all. Cheap guards kept in release builds, which crash at once (INV-002). | Lua has a test build to turn them on. musl has no in-tree tests, and a corrupted heap must never be allowed to continue. |
| **Testing** | Extensive in-tree test build: an injected header, shrunken limits, forced rare paths, failure injection (TST, 21 rules). | Essentially none in the tree (3 local TST rules); the test suite is a separate project. | Different project structures, not different views of testing. |
| **Comments** | A contract block above every non-trivial function (DOC-002, core). | Comments explain only why; ordinary functions and wrappers get none (DOC-001, core). | Lua's functions carry subtle stack contracts; musl's mostly implement a contract a standard already documents. |
| **File granularity** | Modules of related functions, and the whole thing can build as one file (`onelua.c`, MOD-006). | One public function per file (MOD-001, core). | Lua is embedded as a unit; musl must let a static link pull in only what is used. |
| **Configuration** | One documented config header with `@@`-tagged knobs (PRT-002). | No `config.h` at all; configure writes only make variables (PRT-008). | Lua's embedders tune it; musl targets one ABI per architecture. |
| **Speed against size** | Speed matters in the interpreter: hot locals, likely/unlikely hints (PRF-003). | Size over speed by default (PRF-001, core). | An interpreter's dispatch loop is hot; most libc code is cold. |

## Principles both hold, for auditing other code

These are the ideas the two projects share, stated so they apply outside C. Each one names the
Lua and musl rules to read for the detail.

1. **One translation point per boundary.** Errors, external data and foreign structures change
   form in exactly one place, and internal forms never reach callers. (Lua ERR-003, API-001,
   API-002; musl ERR-001, ERR-002, TYP-002, TYP-005)
2. **Failure leaves no trace.** Do the fallible work first and commit last. A half-built object
   must already be in a safe state. (Lua ERR-007, MEM-003; musl ERR-004)
3. **Check before you compute.** Bounds and overflow are tested before the arithmetic, with guards
   that cannot overflow themselves. (Lua LIM-003, LIM-004; musl LIM-001, LIM-002)
4. **Every limit is named and explained.** No bare numbers for sizes, depths or counts. Each says
   what it must fit in and why. (Lua LIM-001, LIM-002; musl LIM-003, LIM-006)
5. **Generic code never asks where it is running.** Platform, environment and vendor differences
   come in through capabilities with defaults, never through checks scattered across the code.
   (Lua PRT-001, PRT-003; musl PRT-001, MAC-002)
6. **Visibility is explicit and mechanical.** What is public, internal or private is declared,
   not implied, and names show their layer. (Lua MOD-002, NAM-001; musl API-019, NAM-001)
7. **Behaviour lives in one place.** Variants are thin wrappers that adapt arguments, never
   copies. (Lua API-004, CTL-007; musl API-001, NAM-002)
8. **State has one known home.** No hidden globals: each piece of mutable state belongs to an
   explicit context the caller can see. (Lua STA-001; musl STA-001, STA-002)
9. **The caller controls resources.** Allocation and other expensive resources go through a
   replaceable entry point. (Lua MEM-001; musl MEM-001)
10. **The common case comes first.** The dominant path is short, inline and tested first; rare
    cases branch off it. (Lua PRF-001; musl PRF-002)
11. **Comments carry the reason.** Both write down why: hazards, rejected alternatives,
    departures from a standard. They differ on whether every function also needs a contract
    comment. (Lua DOC-002, DOC-007; musl DOC-001)

**Where the two disagree**, as on assertions, `goto` for cleanup, contract comments and file
size, recommend whichever fits the target's own error model and build model, and say which
codebase it follows.
