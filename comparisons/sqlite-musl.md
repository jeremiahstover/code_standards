# SQLite and musl compared

This compares the [SQLite standards](../standards/sqlite/STANDARDS.md) (137 rules) with the
[musl standards](../standards/musl/STANDARDS.md) (148 rules). The two sets were extracted
independently, neither drawing on the other. This comparison is a separate step that works only
from the finished sets. See also [lua-musl.md](lua-musl.md), [sqlite-lua.md](sqlite-lua.md) and the
three-way [lua-musl-sqlite.md](lua-musl-sqlite.md).

Both are C libraries that live inside other people's programs, run on many platforms, and must
never break their callers. They differ sharply in how they make sure of it. musl relies on
following published standards exactly and on keeping the code small. SQLite relies on assertions
and on a test regime that reaches every branch.

## Where they agree

Each row is one idea both projects hold, with the rules that state it. Unless marked local, the
rules are core in their set.

### 1. Errors change form once, at the public boundary

| SQLite | musl |
|---|---|
| ERR-003: out-of-memory is a sticky flag on the connection, turned into `SQLITE_NOMEM` once at the API exit | ERR-001: raw `-errno` inside the library, converted once by `__syscall_ret` at the public return |
| API-001: each public entry point is a thin shell around an internal worker, with `sqlite3ApiExit()` on the way out | ERR-002: lower-level errors are translated into the interface's documented error set at the boundary |
| ERR-005: SQL compile errors are recorded on the Parse object and tested later, not passed up every frame | |

**Principle:** inside the library errors travel in one convenient form, and they are translated
into the public convention in exactly one place.

### 2. Unused features cost nothing

| SQLite | musl |
|---|---|
| MOD-001: each optional facility sits in its own file or block under one `SQLITE_OMIT_*`/`SQLITE_ENABLE_*` guard | MOD-001: one public function per file, so a static link pulls in only what is used |
| MAC-001: a compiled-out feature leaves no-op macros of the same name and arity, so call sites need no `#ifdef` | MOD-002: optional subsystems are reached through weak aliases to no-op stubs |

The two use different mechanisms (preprocessor removal against link-time selection) for the same
end.

### 3. Platform differences come in as values, not names

| SQLite | musl |
|---|---|
| PRT-003: the OS is decided once, each `SQLITE_OS_*` is exactly 1 or 0, tested by value | PRT-001: generic code never tests an architecture name; it selects by property |
| MAC-001: compiled-out features become the constant `0`, so the compiler deletes the dead branch | MAC-001: switches are always-defined 0/1 constants used in a plain `if`, not `#if` |
| PRT-004: compiler intrinsics are version-gated with a portable fallback, and a switch forces the fallback | PRT-007: compiler extensions are guarded with a working fallback |
| MAC-002: every tunable has a commented `#ifndef` default | MAC-002: a platform announces a primitive by defining its name; the shared header supplies the default under `#ifndef` |

**Principle:** configuration is a set of always-defined values. Ordinary code, compiled on every
target, uses those values and never asks where it is running.

### 4. Never break a caller

| SQLite | musl |
|---|---|
| API-002: published signatures never change; new behaviour arrives as `_v2`/`64`/`16` variants and versioned method tables | API-005: every interface the standard names is kept, even if only as a stub returning a fixed error |
| MOD-009 (local): the extension function table is append-only | API-018 (local): when an ABI must change, the header redirects to a new symbol and the old one stays for old binaries |
| PRT-006: backward-compatible behaviour, old bugs included, stays behind a named option | NAM-002: legacy and compatibility names are aliases of the one implementation |

### 5. Data from outside is hostile

| Idea | SQLite | musl |
|---|---|---|
| Every value read from outside is checked against the end or the limit before use | LIM-005 (file values), LIM-009 (plugin callbacks) | LIM-004 (kernel, ELF, network, other processes) |
| Loops and descent driven by input have a cap | LIM-006, CTL-003 | LIM-005 (local) |
| Overflow ruled out before the arithmetic | LIM-004 | LIM-002 |
| Limits are named and sized from their types | LIM-001, LIM-002, LIM-003 | LIM-003, LIM-006 |
| Character classification never trusts `<ctype.h>` with a raw `char` | PRT-002 (own ASCII table) | TYP-001 (`unsigned char` before classifying) |

SQLite goes one step further: buffers holding file bytes get zeroed padding after them, so even
a missed check stays in harmless memory (LIM-007).

### 6. Allocation is the library's to control

| SQLite | musl |
|---|---|
| MEM-001: only the library's allocator family, raw `malloc` confined to the driver files; the allocator itself is a pluggable method table (MOD-002) | MEM-001: internal allocations use a hidden allocator, so the application can replace `malloc` |
| MEM-002: an object and its variable parts are one allocation, freed by one call | MEM-003: an object and everything with the same lifetime are one allocation |
| PRF-002: start in fixed stack or in-struct space, go to the heap only when outgrown | MEM-004: static storage for the common case, allocate only when nothing built-in fits |

### 7. Shared state and locks

| SQLite | musl |
|---|---|
| PRT-001: writable globals gathered per module into one `SQLITE_WSD` struct | STA-001: process-wide state in one hidden struct |
| STA-005: process-wide state guarded by static mutexes fetched by ID | STA-004: each module's mutable global state guarded by one file-static lock |
| STA-006: release the lock before calling code that may re-enter, and detect recursion | STA-006 (local): never hold a library lock while calling a user callback |
| API-006: a NULL mutex means "no locking needed" | STA-008: no internal locking while the process is single-threaded |

### 8. Shape of the code

- **Cleanup through `goto`.** Both route every failure exit to one cleanup label at the end of
  the function (SQLite CTL-001, musl CTL-001).
- **One worker, thin wrappers.** Variants are one-line calls into one implementation (SQLite
  API-002, MOD-008; musl API-001, NAM-002).
- **Names show scope and contract.** A prefix tells public from internal (SQLite NAM-001, musl
  NAM-001). Fixed suffixes state a precondition: SQLite's `NN`/`Unsafe`, musl's
  `_unlocked`/`_cp`/`_r` (NAM-003 in both).
- **Fast path first.** The common case is short and inline, and the rare case is out of line
  (SQLite PRF-001, PRF-003; musl PRF-002).
- **Sticky errors.** Once an object has failed, later operations are no-ops until it is reset
  (SQLite ERR-006; musl ERR-006, local).
- **Fall back rather than fail.** When an optional resource is unavailable, take a slower correct
  path (SQLite ERR-008). musl tries the newest kernel interface and falls back only on "not
  supported" (PRT-002).
- **Compile-time contract checks.** Format constants and layout assumptions are pinned with
  `#error` or asserts (SQLite TYP-003, MAC-003; musl INV-003).

### 9. Comments record why, including what was abandoned

Both cite the cause beside unusual code. SQLite gives the ticket, forum post or check-in
(DOC-006). musl gives the kernel or toolchain bug (ERR-007, DOC-006). Both keep a disabled
alternative in the source with its reason: SQLite under `#if 0` or as a dated note (DOC-010), musl
under `#if 0` (MAC-006). And both mark known gaps at the site (musl DOC-005; SQLite through
`tag-` markers and dated notes).

## Where they differ, and why

| Topic | SQLite | musl | What drives it |
|---|---|---|---|
| **Assertions** | Everywhere: preconditions, result contracts, lock ownership, invariant checkers, debug recomputation (INV-001 to INV-011) | None at all; invariants are comments (INV-001) | SQLite has a debug build and a harness that runs it. musl ships no test suite in its tree. |
| **An impossible state in release builds** | Produce a harmless result and keep going; `ALWAYS()`/`NEVER()` keep the defensive branch (INV-001, INV-010) | Crash at once with `a_crash()` (INV-002) | A database engine must keep the host program running. For musl, continuing after heap corruption is the bigger danger. |
| **Testing** | 21 rules; seams built into the code (TST-001 to TST-009) and a harness that fails every allocation and I/O call (TST-013) | 3 local rules; the test suite is a separate project | Project structure, and SQLite's aim of full branch coverage |
| **Comments** | A header comment on every function and a trailing comment on every field (DOC-002, DOC-003); requirement IDs and `tag-` links (DOC-004, DOC-005) | Only what the code cannot show; ordinary functions get none (DOC-001) | SQLite's functions carry contracts no standard documents; musl's mostly implement a documented standard function |
| **Configuration** | Hundreds of `SQLITE_OMIT_*`/`SQLITE_ENABLE_*` options, each kept building (MAC-003) | No `config.h`, no `HAVE_*`; configure writes only make variables (PRT-008) | SQLite is cut down for each embedding; musl targets one ABI per architecture |
| **File structure** | One file per subsystem, shipped as one amalgamated file (MOD-006) | One public function per file (MOD-001) | Different mechanisms for the same goal (removal before compiling against selection at link time), plus SQLite's speed gain from one translation unit |
| **Error detail** | Result codes with extended subcodes (ERR-002), errors raised through `_BKPT` macros that record the line (ERR-001), `sqlite3_log` (ERR-009), messages on the connection (ERR-004) | `errno` and the standard's error set, nothing more (ERR-002) | SQLite defines its own interface; musl must match POSIX exactly |
| **Out-of-memory** | Sticky per connection; intermediate code runs on with NULLs (ERR-003) | Each call fails on its own with `ENOMEM` | SQLite's long code-generation paths would otherwise need a check after every allocation |

## Shared principles, for auditing other code

1. **Translate errors once, at the boundary.** (SQLite ERR-003, API-001; musl ERR-001, ERR-002)
2. **Unused features should cost nothing**, and removing one must not touch its call sites.
   (SQLite MOD-001, MAC-001; musl MOD-001, MOD-002)
3. **Configuration is values, not questions.** Use always-defined switches in ordinary code, and
   never test which platform the code is on. (SQLite PRT-003, MAC-001; musl PRT-001, MAC-001)
4. **Never break a caller.** Add variants instead of changing signatures, and keep old names as
   aliases. (SQLite API-002, PRT-006; musl API-005, NAM-002)
5. **Everything from outside is hostile.** Check every value read, cap every input-driven loop,
   rule out overflow first. (SQLite LIM-004 to LIM-006; musl LIM-002, LIM-004)
6. **The library controls its own allocation**, and one lifetime means one block. (SQLite
   MEM-001, MEM-002; musl MEM-001, MEM-003)
7. **Global state has one home and one lock.** (SQLite PRT-001, STA-005; musl STA-001, STA-004)
8. **Don't hold a lock while calling someone else's code.** (SQLite STA-006; musl STA-006)
9. **One cleanup exit per function.** (SQLite CTL-001; musl CTL-001)
10. **Record why, and record what was abandoned.** (SQLite DOC-006, DOC-010; musl ERR-007,
    MAC-006)

**Where the two disagree**, on assertions, crashing against continuing, and how much to comment,
the deciding question for a target is whether it has a debug build and a harness that will
exercise those assertions. Without one, musl's approach is the honest one: comments plus a crash
on corruption.
