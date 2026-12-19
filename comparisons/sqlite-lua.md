# SQLite and Lua compared

This compares the [SQLite standards](../standards/sqlite/STANDARDS.md) (137 rules) with the
[Lua standards](../standards/lua/STANDARDS.md) (144 rules). The two sets were extracted
independently, neither drawing on the other. This comparison is a separate step that works only
from the finished sets. See also [lua-musl.md](lua-musl.md), [sqlite-musl.md](sqlite-musl.md) and
the three-way [lua-musl-sqlite.md](lua-musl-sqlite.md).

These two are the closest pair so far. Both are embeddable engines that compile a language to
bytecode and run it on a virtual machine, inside a host program that controls their memory and
threads. Both test themselves inside their own tree. Their main difference is how errors travel:
Lua unwinds with `longjmp`, and SQLite returns codes.

## Where they agree

Unless marked local, the rules are core in their set.

### 1. Assertions are a debug-build tool, and API misuse has its own checks

| Idea | SQLite | Lua |
|---|---|---|
| Internal invariants are asserted through the project's own macro, compiled out unless a debug switch is set | INV-001, INV-007, MAC-005 (local) | INV-001 |
| Caller misuse of the API is checked separately from internal asserts, under its own switch | API-003 (`SQLITE_ENABLE_API_ARMOR`) | INV-002 (local, `LUA_USE_APICHECK`) |
| Preconditions are asserted at function entry | INV-003 | INV-003 |
| A switch over a closed set gets a default that asserts and returns something harmless | INV-010 | INV-004 |
| Order dependencies between constants are asserted where they are used | INV-008 | INV-005 |
| A debug-only checker walks a whole structure and asserts its invariants | INV-005 | INV-008 (local) |
| Lock or entry/exit balance is checked by a counting replacement in debug builds | INV-011 (local) | TST-021 |

### 2. The test build is the real build, made harder

| Idea | SQLite | Lua |
|---|---|---|
| Test builds come from the unchanged sources through switches, not test-only edits | TST-003, INV-007 | TST-001 |
| Limits and buffers shrink in test builds so rare paths run with small data | TST-007 | TST-002 |
| Rare events are forced: extra allocations, stress modes, legal-but-unusual choices | TST-007 | TST-004 |
| Allocation failure is injected through the library's own allocator hook | TST-016 (local) | TST-005, TST-006 (local) |
| Failure is tried at every allocation in turn until an operation succeeds, and every failed attempt must end cleanly | TST-013 (local) | TST-006 (local) |
| Cleanup paths are tested so their failures can't escalate | ERR-007 (benign allocations) | TST-008 (local, zero allocation budget) |
| Internals are exposed to test scripts only in the test build | TST-008, TST-021 (local) | TST-009, TST-010 (local) |
| Tests skip cleanly on reduced builds, and a missing flag never silently skips | TST-018 (local) | TST-018 (local) |
| Regression tests name the bug or release they come from | DOC-006, TST-012 (local) | TST-019 (local) |

### 3. The host controls the engine

| SQLite | Lua |
|---|---|
| MEM-001, MOD-002: all allocation goes through the library allocator, which the host can replace | MEM-001: every allocation goes through one injectable `frealloc` |
| API-001: every entry point takes the handle, takes its mutex and releases it on exit | STA-002: every entry brackets with `lua_lock`/`lua_unlock` hooks |
| STA-006: release the lock before calling code that may re-enter, and detect recursion | STA-002, STA-004 (local): release around calls to user code, and guard re-entry |
| LIM-009: values returned by plugin callbacks are untrusted | LIM-009 (local): values from user-replaceable sources are untrusted |

### 4. Errors leave the engine in a known state

| Idea | SQLite | Lua |
|---|---|---|
| Ownership of an argument passes even on failure, so nothing leaks when an error is raised | API-005 | ERR-006 |
| The error path does not depend on the resource that ran out | API-007 (static dummy objects after OOM) | ERR-005 (preallocated out-of-memory message) |
| Status codes are one set defined once, 0 meaning success | ERR-002 | ERR-003 |
| A failed operation leaves the structure as it was | TST-013 (tested for after every injected fault) | ERR-007 (stated as an ordering rule) |
| The first error in a stream of output is latched and later writes do nothing | ERR-006 | ERR-015 (local) |
| Context fields a nested operation changes are saved and restored | STA-009 | ERR-004 (local), STA-004 (local) |

### 5. Configuration and compatibility

| SQLite | Lua |
|---|---|
| MAC-002: every tunable has a commented `#ifndef` default | PRT-001: every tunable is overridable with `#if !defined` |
| PRT-004: compiler intrinsics have a portable fallback and a switch that forces it | PRT-003: every non-ISO mechanism has an ISO C fallback as the last `#else` |
| API-002, PRT-006: published interfaces never change; old behaviour stays behind named options | PRT-007 (local): removed API names stay as compatibility macros |
| MOD-006: shipped as one amalgamated translation unit | MOD-006 (local): the whole thing builds as one translation unit |
| MOD-002: pluggable subsystems are method tables | API-006: callbacks carry a `void *ud` and are stored with it as a pair |

### 6. Names and comments

- **Names show scope and layer.** SQLite uses `sqlite3_` for the public API and `sqlite3Module`
  for internals (NAM-001). Lua uses `lua_`/`luaL_` for the public API and `lua<Letter>_` for
  internals (NAM-001, NAM-002).
- **Suffixes state a contract.** SQLite has `NN`, `Unsafe`, `_v2` and `16` (NAM-003, API-002).
  Lua has `x`, `k`, `l`, `N` and `raw` (NAM-003).
- **The same short name for the same thing everywhere.** SQLite gives every variable a role
  prefix (`p`, `z`, `n`, `db`, `pParse`; NAM-002). Lua gives each context type one fixed
  parameter name (`L`, `g`, `fs`; NAM-005).
- **A contract comment above every function** (SQLite DOC-002, Lua DOC-002), **a trailing
  comment on every struct field** (SQLite DOC-003, Lua DOC-006), and **a file banner** (SQLite
  DOC-001, Lua DOC-001).
- **Rejected approaches are written down** where someone would retry them (SQLite DOC-010, Lua
  DOC-007, local).

### 7. Limits

- Every recursion or chain user input can make long has a named cap that raises its own error
  (SQLite LIM-002, Lua LIM-001).
- Every limit fits its type and is enforced in one place (SQLite LIM-001, LIM-003; Lua LIM-002).
- Overflow is tested before the arithmetic (SQLite LIM-004, Lua LIM-003).

### 8. Two virtual machines built alike

Both interpreters are one big switch whose opcode cases are kept apart (SQLite CTL-005, Lua
CTL-001, both local). Both split hot operations into an inline fast path and an out-of-line slow
path (SQLite PRF-001, Lua PRF-001). Both turn recursion on input-driven chains into loops or
bounded descent (SQLite CTL-003; Lua LIM-001, CTL-002).

## Where they differ, and why

| Topic | SQLite | Lua | What drives it |
|---|---|---|---|
| **How errors travel** | Return codes, a sticky out-of-memory flag (ERR-003), compile errors counted on the Parse object (ERR-005) | One non-returning raise that `longjmp`s to the innermost protected call (ERR-001, ERR-002) | Lua errors must cross user Lua code and C callbacks alike; SQLite's C API returns codes |
| **Cleanup** | One `goto` cleanup label per function (CTL-001) | Never `goto` for cleanup; the unwinder and `__close`/`__gc` handle it (CTL-002, ERR-006) | Follows from the error model |
| **Global state** | Allowed, but gathered per module in `SQLITE_WSD` structs and guarded by static mutexes (PRT-001, STA-005) | No mutable global or static state at all (STA-001) | SQLite has process-wide services (allocator, VFS registry, page-cache groups); Lua keeps everything on the state |
| **Seams in production code** | `testcase()`, `VdbeCoverage`, numbered fault points, optimisation markers, all in the shipping source (TST-001 to TST-005) | Test hooks are injected through one user header; production code carries no coverage markers (TST-001) | SQLite measures branch coverage of the release code; Lua tests through scripts and a separate test library |
| **Hostile input** | The database file is hostile everywhere: range checks, caps and padding (LIM-005 to LIM-008, INV-002) | Only binary chunk loading treats input as hostile (LIM-006, local); malicious bytecode is out of scope | SQLite opens files from untrusted sources as a matter of course |
| **Parser** | Generated from a grammar by Lemon, with tables and opcodes generated by tools (MOD-005) | Hand-written recursive descent, one function per non-terminal (CTL-004) | Taste and history; both are deliberate |
| **Comment conventions** | Requirement IDs, `tag-` links, numbered conditions (DOC-004, DOC-005, DOC-008) | Section markers, question-style comments on conditions (DOC-003, DOC-004) | Different house styles serving the same goal |
| **Configuration breadth** | Hundreds of omit/enable options (MAC-003) | A small documented set of `@@` knobs in one header (PRT-002, local) | SQLite is cut down per product; Lua's knobs are mostly number types and platform |

## Shared principles, for auditing other code

1. **Assert in debug builds, check API misuse separately, never pay in release.** (SQLite
   INV-001, API-003; Lua INV-001, INV-002)
2. **Make the test build harder than the real one**: shrink limits, force rare paths, inject
   failures through the code's own hooks. (SQLite TST-007, TST-016; Lua TST-002, TST-004, TST-005)
3. **Try every failure in turn**, and require each one to end cleanly. (SQLite TST-013; Lua
   TST-006)
4. **The host owns memory and locking**, through hooks the engine never bypasses. (SQLite
   MEM-001, API-001; Lua MEM-001, STA-002)
5. **Ownership transfers even on failure.** (SQLite API-005; Lua ERR-006)
6. **The error path must not need the resource that just ran out.** (SQLite API-007; Lua ERR-005)
7. **Don't trust what a plugin or callback hands back.** (SQLite LIM-009; Lua LIM-009)
8. **Never break the published interface**, and keep old names as thin compatibility layers.
   (SQLite API-002; Lua PRT-007)
9. **Every function states its contract in a comment, and every field its meaning.** (SQLite
   DOC-002, DOC-003; Lua DOC-002, DOC-006)

**Where the two disagree**, the error model decides most of it: return codes go with `goto`
cleanup, and unwinding goes with protected calls and finalizers. A target should get the
practices that match the error model it already has.
