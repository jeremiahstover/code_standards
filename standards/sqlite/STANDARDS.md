# SQLite standards

| | |
|---|---|
| Codebase | SQLite ([source](https://github.com/sqlite/sqlite)) |
| Version | 3.56.0 development trunk |
| Commit | `fcd110ab6105` (2026-12-19), from the GitHub mirror of the Fossil repository |
| Extracted | 2026-12-19 |
| Areas | A interface and connections: `sqliteInt.h`, `sqlite.h.in`, `main.c`, `global.c`, `prepare.c`, `loadext.c`, `sqliteLimit.h`, `notify.c`, `status.c`, `auth.c` and small API files · B memory, mutexes and utilities: `malloc.c`, `mem*.c`, `mutex*.c`, `threads.c`, `fault.c`, `util.c`, `hash.c`, `printf.c`, `utf.c`, `bitvec.c`, `rowset.c`, `os.c` · C B-tree: `btree.c`, `btreeInt.h`, `btmutex.c`, `backup.c`, `dbpage.c`, `dbstat.c` · D pager and VFS: `pager.c`, `wal.c`, `pcache*.c`, `memjournal.c`, `memdb.c`, `os_kv.c`, `os_unix.c`, `os_win.c` · E bytecode engine: `vdbe*.c`, `vdbeInt.h` · F parser and expressions: `tokenize.c`, `parse.y`, `expr.c`, `resolve.c`, `walker.c`, `func.c`, `date.c` · G query planner: `where*.c`, `window.c`, `select.c` · H schema and data changes: `build.c`, `insert.c`, `update.c`, `delete.c`, `trigger.c`, `fkey.c`, `vtab.c`, `alter.c`, `pragma.c`, `analyze.c`, `json.c` and others · I testing and build: `src/test*.c`, `test/`, `tool/`, `main.mk`, `doc/` testing notes. All files are under `src/` unless named otherwise. |
| Sampled | `sqlite.h.in` (API documentation) read by section; `os_unix.c` read for its syscall table, locking and shared-memory code; `os_win.c` searched only; `select.c` read for its opening, the query flattener, push-down and `sqlite3Select`; `vdbesort.c`, `date.c`, `alter.c`, `pragma.c`, `analyze.c` and `json.c` read in part; nine of about 1,250 test scripts read in full and the rest searched. `shell.c.in`, `tclsqlite.c` and `ext/` are outside the areas. Every claim about "all" or "every" rests on a search across the whole tree. |
| Rules | 137 (core: 100, local: 37) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the SQLite source root, and each was opened in the source and confirmed while the set was merged.
A rule is core when its checked evidence spans at least three of the nine areas above.

## Character of the codebase

SQLite is an embedded SQL database engine, written to be used everywhere and to be tested more
thoroughly than almost anything else. Most of its rules serve one of those two aims.

- **Built to be tested to full branch coverage.** Production code carries its own test seams:
  `testcase()` on every boundary, coverage tags on every generated branch, numbered fault-injection
  points, a replaceable system-call table, and markers for branches that only affect speed. All of
  them cost nothing in release builds. The test harness then fails every allocation and I/O call
  in turn and checks that each failure leaves the database intact.
- **Assertions everywhere, but never trusted for input.** Invariants, preconditions, result
  contracts and lock ownership are asserted, and debug builds recompute fast results the slow
  way. Conditions believed impossible go in `ALWAYS()`/`NEVER()`. Anything a corrupt file or
  hostile SQL can cause gets a real runtime error, never only an assert.
- **The database file is hostile.** Every value read from disk is range-checked. Every loop over
  file content is capped. Buffers holding file bytes have zeroed padding after them, so even a
  missed check stays in harmless memory.
- **Errors in one shape.** Every error code is raised where it's detected, through a macro that
  records where. Out-of-memory is a sticky flag on the connection, so intermediate code keeps
  running on NULLs and the flag is reported once at the API exit. A function that takes ownership
  of an argument frees it even when it fails.
- **One build, many configurations.** Features compile out with `SQLITE_OMIT_*`, and compiled-out
  entry points become no-op macros, so call sites carry no `#ifdef`. Limits have a compile-time
  ceiling and a runtime value. The library builds on platforms without writable static data.
- **A stable public interface.** Published signatures never change; new behaviour arrives as
  `_v2` variants and versioned method tables. Public entry points are thin shells around internal
  workers.
- **Dense, explanatory comments.** Every function has a header comment and every struct field a
  trailing comment. Code links to the specification by requirement ID, to related code by `tag-`
  markers, and to the bug or forum post that motivated it.

## Using this set in an audit

- **Core** rules hold across SQLite and reflect its general convictions. **Local** rules belong to
  one area (the B-tree, the planner, the test harness). They are just as deliberate, but apply only
  where the target has a matching part.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many of SQLite's
  practices pay off because of its testing regime: `testcase()`, coverage tags and fault points
  are worth little without a harness that measures branch coverage and injects faults. Recommend
  them together, or recommend the idea behind them.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas apply to PHP or
  Python code, `C-family` to systems languages, and `C-specific` only to C.
- Exceptions SQLite itself makes are recorded inside each rule, under Check or Evidence. A target
  is not held to a stricter standard than SQLite keeps.
- SQLite is public domain, and its source files carry a blessing instead of a licence notice.
  Don't recommend copying that header into code that has an owner or a licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-MOD-001 | Put each optional facility in its own file (or one contiguous block) and wrap all of it in a single `SQLITE_OMIT_*`/`SQLITE_ENABLE_*` guard whose closing `#endif` names the macro; where callers outside the guard use its helpers, give the `#else` branch no-op macros with the same names. | core |
| SQLITE-MOD-002 | Make each swappable subsystem (allocator, mutex, VFS, io_methods, page cache, virtual table) a table of function pointers; an implementation keeps its functions static and hands out one static table, and VFS, io_methods, pcache and vtab tables put one slot per line with a comment naming the slot and `0` for unsupported slots. | core |
| SQLITE-MOD-003 | Keep a subsystem's struct definitions in a private header (`btreeInt.h`, `vdbeInt.h`, `whereInt.h`) and give other layers only opaque typedefs and accessor functions; when a subsystem is split over sibling files, they share that one private header. | core |
| SQLITE-MOD-004 | Never include a sub-header directly; every source file reaches the shared headers through the master internal header `sqliteInt.h` (first, or via a private header that includes it first), and a sub-header says at its top who may include it. | core |
| SQLITE-MOD-005 | Derive parsers, keyword hashes, opcode numbers/names/docs and pragma tables from source descriptions by generator tools, never hand-edit the output, and check at compile time or by assert the numeric properties hand-written code relies on. | core |
| SQLITE-MOD-006 | Develop in many source files but ship one generated amalgamation; let the generator derive each symbol's linkage from its name prefix, and write every file so it still compiles when concatenated into one translation unit (file-local macros `#undef`'d after use, statics grouped, `SQLITE_AMALGAMATION` checked where the single unit differs). | core |
| SQLITE-MOD-007 | Build higher-level features by synthesising lower-level SQL (nested parse against `sqlite_schema` followed by a schema-cookie bump and reparse, synthesised triggers and DELETEs, internal SQL functions, ATTACH) rather than a separate execution path or direct patching of in-memory structures. | local |
| SQLITE-MOD-008 | Register built-in SQL functions through one static `FuncDef` table per file, built from `FUNCTION()`-family macros that record each function's properties, with the implementations file-static; implement a family of related functions as one C function whose variant comes from the table row's user-data or flag value. | core |
| SQLITE-MOD-009 | Expose the library to loadable extensions through one struct of function pointers whose order is frozen: add entries only at the end, keep a retired entry as a `0` placeholder, and put `0` where the build omits a function. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-NAM-001 | Let the name tell the scope: `sqlite3_snake_case` for the public API, `sqlite3` plus the capitalised module name (`sqlite3PagerWrite`, `sqlite3BtreeNext`) for internal functions with external linkage, and an unprefixed or module-stem lowerCamel name (`pagerLockDb`, `memsys5Unlink`, `statDecodePage`) for file-static helpers. | core |
| SQLITE-NAM-002 | Start every variable and field name with a lowercase role prefix (`z` string, `p` pointer, `pp`/`pz` out-pointer, `n` count, `i` index, `a` array, `x` callback, `b`/`is` boolean, `e` enum code, `m` mask, `sz` size, `mx`/`mn` limits); in code generators add `reg`, `addr`, `lbl`, `iCur`/`csr`; and give each family of constants a shared upper-case prefix (`TK_`, `OP_`, `EP_`, `WRC_`, `JEDIT_`). | core |
| SQLITE-NAM-003 | Put a function's precondition in a fixed name suffix: `NN` when a pointer argument must be non-NULL (with an unsuffixed NULL-tolerant sibling that tests and delegates), `Unsafe` when the caller must already hold the lock, and `Generic` for the `void*` form used as a cleanup callback. | core |
| SQLITE-NAM-004 | Name each test case `<file-or-testprefix>-<major>.<minor>[...]` (in SQL scripts, numbers such as 100, 110, 120), unique within the script, with gaps left so new cases insert in order. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-API-001 | Write each public entry point as a thin shell: autoinit where no connection is passed, optional armor check, take `db->mutex`, call an internal worker that assumes all of that, pass the result through `sqlite3ApiExit()`, release the mutex. | core |
| SQLITE-API-002 | Never change a published signature or behaviour; add `_v2`/`_v3`/`64`/`16` variants that are one-line calls into one shared worker, and grow published method tables only at the end, signalled by `iVersion`. | core |
| SQLITE-API-003 | Under `SQLITE_ENABLE_API_ARMOR`, check handles and required pointers at public entry and return `SQLITE_MISUSE_BKPT` (void and pointer functions evaluate `(void)SQLITE_MISUSE_BKPT` and return a harmless default); without armor assert the same; always reject nonsensical argument combinations at the boundary so deeper layers can assert. | core |
| SQLITE-API-004 | Write every output parameter on every path: set it to its failure value before the first point of failure (or require the caller to zero it and assert that), mark it `/* OUT: */`, assign the final value once, and assert it agrees with the return code. | core |
| SQLITE-API-005 | A function that takes ownership of an argument (destructor-bearing buffer, tree node, list) owns it even when it fails, including armor and OOM failures, and frees it on that path; a caller never frees what it handed over, and the caller's local is set to 0 as ownership passes. | core |
| SQLITE-API-006 | Make destructors, release, unref and mutex functions accept NULL as a harmless no-op, and let a NULL mutex mean "no locking needed". | core |
| SQLITE-API-007 | After an OOM, have accessors and constructors return a static read-only dummy or sentinel object instead of NULL, so callers can keep going without checking each return. | core |
| SQLITE-API-008 | Write SQL function implementations as `void f(sqlite3_context*, int, sqlite3_value**)` that return without setting a result on NULL input and report every failure (errors, OOM, too-big) only through `sqlite3_result_error*`. | core |
| SQLITE-API-009 | Traverse parse trees with the shared `Walker` visitor: a stack-local struct with callbacks returning `WRC_Continue`/`WRC_Prune`/`WRC_Abort`, `eCode` for a small answer, and the `u` union for per-walk data. | core |
| SQLITE-API-010 | Give every C test command one shape: a `static int SQLITE_TCLAPI` function with a `Usage:`/`tclcmd:` comment, an `objc` check first that calls `Tcl_WrongNumArgs` and returns `TCL_ERROR`, and registration through a `{name, proc}` table looped over in the module's `_Init`. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-ERR-001 | Produce corruption, misuse, cannot-open and out-of-memory errors through the `_BKPT` macros (`SQLITE_CORRUPT_BKPT`, `SQLITE_CORRUPT_PAGE(p)`, `SQLITE_CORRUPT_PGNO(n)`, `SQLITE_NOMEM_BKPT`, `SQLITE_IOERR_NOMEM_BKPT`, `SQLITE_MISUSE_BKPT`, `SQLITE_CANTOPEN_BKPT`) on the line that detects the fault, never as the bare constant. | core |
| SQLITE-ERR-002 | Build each extended result code as `primary \| (n<<8)`, so that `rc & 0xff` is always a valid primary code; compare with the mask wherever an extended code may arrive, and assert at API exits that the code fits the connection's error mask. | core |
| SQLITE-ERR-003 | Make out-of-memory sticky per connection: record it with `sqlite3OomFault(db)`, which sets `db->mallocFailed` so every later allocation on that connection fails too; let intermediate code run on safely with NULLs, test the flag at phase boundaries, and turn it into `SQLITE_NOMEM` once at the API exit. | core |
| SQLITE-ERR-004 | Keep the error code and message on the connection, leave them describing the outcome of the latest top-level call (cleared on success), and hand the caller message strings only as `sqlite3_malloc` copies that the caller frees with `sqlite3_free`. | local |
| SQLITE-ERR-005 | Record SQL compile-time errors on the Parse object with `sqlite3ErrorMsg()` (which increments `pParse->nErr`) and carry on; later stages and statement entry points test `pParse->nErr` and return or jump to cleanup instead of passing codes up every frame. | core |
| SQLITE-ERR-006 | Make errors in stateful objects sticky: the first recorded error makes later operations no-ops, or redirects the object's entry points to an error state until it is reset, so the first error is the one reported. | core |
| SQLITE-ERR-007 | Bracket allocations whose failure is recoverable, or that happen during error recovery, with `sqlite3BeginBenignMalloc()`/`sqlite3EndBenignMalloc()`, so the fault-injection harness counts those failures separately and does not demand an error from them. | core |
| SQLITE-ERR-008 | When an optional resource, or a limit only an optimisation needs, is unavailable, fall back to a slower correct path or quietly decline the optimisation; raise an error naming the limit only when correctness depends on it. | core |
| SQLITE-ERR-009 | Send low-level failures and unusual events whose detail callers cannot see to `sqlite3_log()` with a specific code; OS-call failures go through a logging macro that records the source line, errno, the syscall name and the path. | core |
| SQLITE-ERR-010 | When a VFS read runs past end of file, zero-fill the unread part of the buffer and return `SQLITE_IOERR_SHORT_READ`; callers for whom a short file is normal convert that code back to `SQLITE_OK` explicitly. | local |
| SQLITE-ERR-011 | In diagnostic and analysis paths (integrity check, dbstat), report corruption as data and continue rather than abort the operation. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-MEM-001 | Allocate only through the library's allocator family (`sqlite3DbMalloc*`/`sqlite3DbFree` for connection-owned memory, `sqlite3Malloc*` for global memory, `sqlite3_malloc64`/`sqlite3_free` for memory that crosses the API), confine raw `malloc`/`realloc`/`free` to the allocator driver files, and free each block with the routine that matches its allocator, which debug builds tag and check. | core |
| SQLITE-MEM-002 | Allocate an object and its variable-length parts (name string, side arrays, trailing sub-structs, file handles) as one block sized with `offsetof`-based `SZ_*` macros or `sizeof(*p)+n` (rounding pieces with `ROUND8`), point into the tail, and free it with one call. | core |
| SQLITE-MEM-003 | Reset, clear or bulk-copy a struct by its prefix (or suffix) up to a named marker field, `memset(p,0,offsetof(T,field))` or an `offsetof`-based `*_SZ` macro, with the boundary commented in the struct; keep reusable buffers across resets. | core |
| SQLITE-MEM-004 | After allocating, ask the allocator for the block's real size (`sqlite3MallocSize`/`sqlite3DbMallocSize`) and use all of it as capacity, rather than assuming the block is exactly the size requested. | core |
| SQLITE-MEM-005 | Layer allocation with a written contract: the wrapper handles zero sizes, NULL pointers, size limits and statistics, so each driver may assert `n>0` and `p!=0` instead of branching on them. | local |
| SQLITE-MEM-006 | In debug builds, fill fresh and freed memory with junk patterns, and make the debug realloc always move the block. | local |
| SQLITE-MEM-007 | Record who owns a value's buffer in its flag bits (`MEM_Dyn`, `MEM_Static`, `MEM_Ephem`, or the internal `zMalloc`), keep exactly one owner, and check that with a debug invariant function. | local |
| SQLITE-MEM-008 | Let the caller own an object's storage: publish a size function for the opaque object, take a pointer to preallocated space, and initialise it in place. | core |
| SQLITE-MEM-009 | When an object must outlive the point where its logical owner is done with it (ownership became ambiguous during rewriting, other nodes may still point at it, or it belongs to the whole statement), hand it to the Parse object's deferred cleanup (`sqlite3ParserAddCleanup`, `sqlite3ExprDeferredDelete`) instead of freeing it on the spot, say why in a comment, and test the early-cleanup-on-OOM path. | core |
| SQLITE-MEM-010 | Allocate the scratch memory of a complex operation from a chain owned by that operation's context object, and free the whole chain when the context is destroyed. | local |
| SQLITE-MEM-011 | Give a function that may reallocate a shared array a WARNING that pointers into it are invalidated; callers hold indices (or copies) across such calls and re-derive pointers afterwards. | local |
| SQLITE-MEM-012 | Reference-count shared schema, virtual-table and similar objects, and take a temporary extra reference around any call that may run user code or SQL able to drop the object, with a comment saying so. | core |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-TYP-001 | Give every union a discriminant (a tag field, a flag bit or a size test), write beside each member the tag value that makes it live, and where a union is read from many places, read it only through named predicate macros asserted before access. | core |
| SQLITE-TYP-002 | Define flag bits as `#define` masks grouped under an "Allowed values for Struct.field" comment, give every mask of one field a shared prefix and a trailing comment, and keep a flag whose feature is compiled out defined as 0. | core |
| SQLITE-TYP-003 | Pin every constant that belongs to a file or shared-memory format, and every size or alignment a layout depends on, with an `assert` or `#error`, and say in a comment that changing it breaks compatibility; force alignment with a union member, using compiler attributes only through a macro that is empty elsewhere. | core |
| SQLITE-TYP-004 | When other code depends on a struct field's position, mark that field "MUST BE FIRST" (or "Base class - must be first") and assert its offset where the code relies on it. | core |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-MAC-001 | When a feature or debug aid is compiled out, define each of its entry points as a macro of the same name and arity that does nothing or yields the neutral value (`0`, `SQLITE_OK`, `1` for assert-only predicates), so call sites and tables need no `#ifdef`. | core |
| SQLITE-MAC-002 | Give every compile-time tunable a commented default under `#ifndef NAME`, next to the code it tunes or in the limits header, stating units or range; reject out-of-range values with `#error` or clamp them, and wrap code that matters only for large values of a limit in `#if` on that limit. | core |
| SQLITE-MAC-003 | Name compile-time options `SQLITE_OMIT_*` (remove a feature) or `SQLITE_ENABLE_*` (add one), keep each option building on its own (driven from one list of options), reject incompatible combinations with `#error`, and shape `else if` chains so each guarded branch can be removed. | core |
| SQLITE-MAC-004 | When a function body tests something an optional feature supplies, define a function-local stand-in macro (`# define pTrigger 0`) in the feature's `#else` and `#undef` it after the function, with a comment giving the amalgamation as the reason. | local |
| SQLITE-MAC-005 | Make `SQLITE_DEBUG` the one switch for assertions: force `NDEBUG` to be its exact opposite, so asserts are off unless the developer opts in. | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-PRT-001 | Declare every writable internal global of the portable core `SQLITE_WSD`, gather a module's globals into one static struct, and reach it only through a `GLOBAL()`/`wsdXxx` accessor, so the library builds where writable static data is unavailable. | core |
| SQLITE-PRT-002 | Classify and case-fold characters only through the `sqlite3Isspace`/`sqlite3Isdigit`/`sqlite3Tolower` family over a private ASCII table, never through `<ctype.h>` directly. | core |
| SQLITE-PRT-003 | Decide the target OS family once, in one header that sets each `SQLITE_OS_*` macro to exactly 1 or 0, and test those macros by value (`#if SQLITE_OS_WIN`) everywhere else. | core |
| SQLITE-PRT-004 | Gate each compiler intrinsic on a compiler-version test, always provide a portable C fallback, and provide a switch that forces the fallback so it gets tested. | core |
| SQLITE-PRT-005 | Reach the OS calls that tests or sandboxes may need to replace through a named, run-time replaceable table of function pointers (`aSyscall[]`), with an `os<Name>` cast macro beside each entry, and route calls that need EINTR retry or platform workarounds only through `robust_*` wrappers. | local |
| SQLITE-PRT-006 | Keep deliberate backward-compatible behaviour, including old bugs and legacy schema text, behind a named compile-time option or an explained special case, and warn at code whose behaviour is fixed by the file format or by old releases. | core |
| SQLITE-PRT-007 | Keep the build rules POSIX-make compatible in one static `main.mk`, and make the configured `Makefile.in` a thin wrapper that sets variables and includes it. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-INV-001 | Wrap defensive conditions believed impossible in `ALWAYS()`/`NEVER()` (assert in debug builds, pass-through in release, constant in coverage and mutation builds), add a justification comment when the reason is not obvious, and never use them on a condition that a corrupt file or other untrusted input could change. | core |
| SQLITE-INV-002 | Never let an assert rely on the database file (or schema text, statistics, JSON) being well formed: write `assert( X \|\| CORRUPT_DB )` for invariants a corrupt file could break, detect bad data at run time with a real `SQLITE_CORRUPT_*` or "malformed" error, and run the test harness with never-corrupt set by default so the asserts bite on good files. | core |
| SQLITE-INV-003 | Assert preconditions at function entry (operand and index ranges, the exact set of allowed mode, flag and lock values and the allowed transitions, relationships between arguments, locks held), state them in the header comment, and keep every assert free of side effects, marking the rare exception. | core |
| SQLITE-INV-004 | At the exit of a fallible routine, assert the result contract (return code, recorded error state and output pointers agree), and write such asserts, and asserts on values built by allocating code, so they also hold after OOM or a parse error (`\|\| db->mallocFailed`, `\|\| pParse->nErr`) rather than dropping them. | core |
| SQLITE-INV-005 | Collect a structure's multi-field invariants in a debug-only checker function that returns true, call it only as `assert( check(p) )` at the entries and exits of operations that change the structure, and say in its comment that it is for assert() only. | core |
| SQLITE-INV-006 | In debug builds, recompute a fast, cached or hard-to-get-right result by an independent slower path and assert that the two agree. | core |
| SQLITE-INV-007 | Wrap debug-only code and data (assert-support variables, bookkeeping fields, test counters, checker functions) in `SQLITE_DEBUG`/`SQLITE_TEST` blocks or the `VVA_ONLY()`/`TESTONLY()` macros, with no-op fallbacks at call sites, so release builds carry neither the code nor the fields. | core |
| SQLITE-INV-008 | Assert, next to the code that depends on it, every numeric relationship between constants that the code relies on: consecutive codes, enum order used as an index, equal values across code families, flag aliases, and LogEst literals. | core |
| SQLITE-INV-009 | When a predicate is only a conservative approximation, document which direction of error is safe ("when in doubt return X"; false positives cost speed, false negatives give wrong answers, or the reverse) and make the implementation err that way. | core |
| SQLITE-INV-010 | Give a switch's default branch, or an unexpected-value path, a harmless result in release builds (a no-op, a NULL value, a "not the same" answer) while an assert naming the expected values still stops debug builds. | core |
| SQLITE-INV-011 | In debug builds, replace no-op or system implementations of a contract (mutexes, the allocator) with checking versions behind the same interface that track usage and assert correct use. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-CTL-001 | Give a function that acquires resources one cleanup label at its end, named for the function or the outcome (`exec_out`, `btree_open_out`, `end_playback`, `malloc_failed`), reached by `goto` from every failure point; release locks and memory only there, and return early only before anything is acquired. | core |
| SQLITE-CTL-002 | Select per-variant or per-mode behaviour once by storing a function pointer or methods table in the object (`xParseCell`, `xGet`, `pMethods`, `xCompare`), not by testing a type byte or mode flag on every call. | core |
| SQLITE-CTL-003 | Turn recursion on a chain of single children into a loop with a restart label (or `continue`), and recurse only on the smaller part, so stack depth stays bounded on hostile input. | core |
| SQLITE-CTL-004 | Mark deliberate control-flow oddities: end a non-empty fall-through case with `/* no break */ deliberate_fall_through`, and write a loop left only by `break` as `while( 1 /*exit-by-break*/ )`. | core |
| SQLITE-CTL-005 | Implement the bytecode interpreter as one switch with one flush-left `case` per opcode, use `goto` into shared tails only where a comment justifies it by measured speed, and route every opcode failure through shared labels to a single exit. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-STA-001 | Beside every struct or global shared between threads, write which mutex guards which fields, which fields never change after creation, and the order in which mutexes must be taken. | core |
| SQLITE-STA-002 | Begin every internal function that relies on a caller-held lock with `assert( sqlite3_mutex_held(...) )`, assert `sqlite3_mutex_notheld(...)` before taking a non-recursive one, and use the held/notheld predicates only inside asserts or debug-only helpers. | core |
| SQLITE-STA-003 | Track an object's lifecycle in one explicit, documented state field (`eOpenState`, `eVdbeState`, cursor `eState`, pager `eState`), check or assert it on entry to each operation, and for caller-visible handles use magic values that differ from each other and from zero in at least three bits. | core |
| SQLITE-STA-004 | When a setting changes how SQL compiles (authorizer, encoding, function or collation definitions, flag pragmas, attached databases, schema, statistics), expire prepared statements (`sqlite3ExpirePreparedStatements` or an emitted `OP_Expire`) so they recompile. | core |
| SQLITE-STA-005 | Guard process-wide state with a static mutex fetched by numeric ID (`sqlite3MutexAlloc(SQLITE_MUTEX_STATIC_*)`), not a privately allocated one, and where an outer layer already holds that mutex, say so and do not take it again. | core |
| SQLITE-STA-006 | Assume user callbacks and nested SQL re-enter: release the subsystem lock before calling code that may come back in, and detect recursion explicitly (busy flag, depth count, context chain, "being prepared" check) so it fails with an error instead of corrupting state. | core |
| SQLITE-STA-007 | Take multiple `BtShared` mutexes in ascending address order, bracket every entry that touches a `BtShared` with `sqlite3BtreeEnter`/`sqlite3BtreeLeave`, and make the non-recursive mutex behave recursively through a per-handle counter. | local |
| SQLITE-STA-008 | When several handles in one process share an OS resource, keep one per-process reference-counted record of it and make the OS call only on the 0↔1 transitions. | local |
| SQLITE-STA-009 | Before nested work that must see a clean view, save each shared context field it changes (Parse fields, `db->flags`, `init.busy`, auth context, counters) into `saved*` locals and restore every one on every exit, the error path included. | core |
| SQLITE-STA-010 | When several helpers of one complex routine share a handful of values, gather them in a stack-allocated context struct, zero it with `memset` (or fill every field), fill it once, and pass a pointer to it. | core |
| SQLITE-STA-011 | Gate capabilities that untrusted or stored SQL could misuse at the point of use: functions that read state outside their arguments call `sqlite3NotPureFunc`, side-effecting functions are registered direct-only or unsafe and refused in schema-derived SQL unless the schema is trusted, and every schema- or connection-changing statement consults the authorizer and refuses the reserved `sqlite_` prefix. | core |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-LIM-001 | Give every resource limit a compile-time hard ceiling `SQLITE_MAX_X` and a per-connection runtime value `SQLITE_LIMIT_X` that can be set but never above the ceiling; check against `db->aLimit[]` at the point of use, never a literal; keep the ceiling table index-aligned with the limit IDs and assert it slot by slot. | core |
| SQLITE-LIM-002 | Bound every quantity hostile input can grow (length, nesting depth, recursion, object count, pattern length, size before allocation), including the only theoretically exploitable, and write the attack or stack reason beside the limit. | core |
| SQLITE-LIM-003 | Cap lengths computed from untrusted or unbounded text so they fit a signed 32-bit int (`sqlite3Strlen30`, `& 0x3fffffff`, `& 0x7fffffff`) before storing them in `int`. | core |
| SQLITE-LIM-004 | Widen size and offset arithmetic to 64 bits (cast one operand to `i64`/`u64`) before multiplying or adding, and do checked signed arithmetic through helpers that report overflow and leave the operand unchanged. | core |
| SQLITE-LIM-005 | Range-check every value read from the file (page numbers, offsets, counts, header fields, magic, page size) before using it, against bounds whose derivation is written down; a bad value is corruption or "stop here", never an assertion. | core |
| SQLITE-LIM-006 | Give every loop or descent whose length depends on file, shared-memory or retry content an independent cap (a depth limit derived from the largest legal file, strictly increasing offsets, or an iteration counter) that turns a cycle into `SQLITE_CORRUPT` or `SQLITE_PROTOCOL`. | core |
| SQLITE-LIM-007 | Give buffers that hold file bytes or untrusted records zeroed slack after them (overrun padding, at least 256 addressable bytes past an mmap'd page, page headers placed after the page), so a parser overreading a corrupt record stays in harmless memory. | core |
| SQLITE-LIM-008 | Cross-check redundant facts in the file: treat a page referenced twice or a child whose type differs from its parent's as corruption, and distrust a header field whose duplicate disagrees. | local |
| SQLITE-LIM-009 | Treat values returned by plugin callbacks (virtual-table methods, the authorizer) as untrusted: validate each returned index, count or code before use and report a "malfunction" error that names the plugin. | core |
| SQLITE-LIM-010 | Bound combinatorial search with an effort budget whose default is an `#ifndef`-overridable constant; when the budget runs out, finish with a reduced search instead of failing. | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-PRF-001 | Split a hot function whose real work is rare into a small fast path that does the cheap test and a separate `static SQLITE_NOINLINE` worker (often named `...Finish`, `...ReallyExist`, `...UncommonCase`, `...Expand`) that holds the rare case. | core |
| SQLITE-PRF-002 | Start growable buffers and small collections in fixed stack or in-struct space and move to the heap only when they outgrow it, with a flag or pointer test recording which storage is in use; size the inline space by a compile option on small-stack builds. | core |
| SQLITE-PRF-003 | Recognise the most common simple case before the general machinery runs, handle it on a short dedicated path that gives the same answer, and say in a comment that it is the common case. | core |
| SQLITE-PRF-004 | Say so in a comment when code is shaped for speed: hand-inlined code names the call it replaces, duplicated fast variants cite the measurement and point at their twins, and optional shortcuts say they are "an optimization only". | core |
| SQLITE-PRF-005 | Mark every heuristic constant in cost estimation with a `TUNING:` comment giving its intent, and write adjustable ones as `Tuning(default, id)` so debug builds can vary them at run time. | local |
| SQLITE-PRF-006 | Pad or align statically allocated mutexes to 128 bytes so adjacent locks sit on separate cache lines. | local |
| SQLITE-PRF-007 | Identify a fixed set of built-in objects by the address of a shared static name string and compare by pointer, not `strcmp`. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-DOC-001 | Begin every source file and test script with the dated public-domain blessing (never a copyright or licence notice, never altered), followed by a paragraph saying what the file contains; harness modules also catalogue the commands they provide. | core |
| SQLITE-DOC-002 | Put a `/* ** ... */` block comment above every non-trivial function saying what it does, what each argument means, what it returns, who frees returned memory and with what, what happens on OOM, its preconditions, and what success does not guarantee. | core |
| SQLITE-DOC-003 | Give every struct field a trailing `/* */` comment on its own line stating its meaning and units, and give each parameter of a multi-line function signature the same, except for parameters whose meaning is fixed by a standard callback shape. | core |
| SQLITE-DOC-004 | Treat the public header as the specification, with testable statements marked `^`, and tag the code that implements a documented requirement with `IMPLEMENTATION-OF:`, `EVIDENCE-OF:`, `IMP:` or `EV:` plus its requirement ID `R-nnnnn-nnnnn` (and, in the long forms, the requirement text). | core |
| SQLITE-DOC-005 | Link distant code that must stay consistent with a shared `tag-YYYYMMDD-N` marker (or `tag-YYYYMMDDa`) placed at every site, and use `testtag-` to link a branch to the test that covers it. | core |
| SQLITE-DOC-006 | Cite beside special-case code what motivated it (ticket, check-in hash, forum post, bug date, fuzzer case, TH3 or `.test` case), state for kept-bad behaviour what it protects and why it cannot change, and give a feature with a bug history a dated list; regression tests record the same provenance. | core |
| SQLITE-DOC-007 | Open a subsystem file with a design essay (algorithm, format, trade-offs, measured numbers), draw byte layouts as diagrams or offset tables beside the code that reads them, and draw a stateful protocol as an ASCII state diagram listing every permitted transition and the function that performs it. | core |
| SQLITE-DOC-008 | Number or letter the conditions listed in a comment and tag each guard in the code with the same label; never renumber when a condition is retired, but keep its slot marked `(**)` with a "Was:" note. | core |
| SQLITE-DOC-009 | Give a code generator or query rewriter a header comment that shows what it produces: before/after SQL, pseudo-code of the emitted program, or a register-layout table. | core |
| SQLITE-DOC-010 | Record an abandoned or rejected approach where someone would retry it: a dated note saying what was tried and why it was dropped, or disabled code kept under `#if 0` with the reason on the `#if 0` line. | core |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| SQLITE-TST-001 | Mark with `testcase(X)` each boundary value (the limit and one beyond), each bit of a mask test, each case label that shares a body, and each flag or enum value that changes behaviour, so that coverage builds prove each one was reached. | core |
| SQLITE-TST-002 | Follow every branch instruction the code generator emits with a `VdbeCoverage*` macro (one `VdbeCoverageIf` per alternative when the opcode is computed, `NeverTaken`/`NeverNull` with a comment when an outcome is impossible), so a coverage build can report generated branches never taken. | core |
| SQLITE-TST-003 | Build zero-cost test seams into production code (numbered `sqlite3FaultSim(N)` points, `SimulateIOError` macros, the replaceable system-call table, `sqlite3_test_control` operations, benign-malloc brackets, PRNG save/restore), each compiled out by `SQLITE_UNTESTABLE` or present only under `SQLITE_TEST`, and give each fault point a code that names one simulated condition and is never changed or reused for another. | core |
| SQLITE-TST-004 | Mark conditions that only affect speed (`/*OPTIMIZATION-IF-TRUE*/`, `/*OPTIMIZATION-IF-FALSE*/`, `OK_IF_ALWAYS_TRUE()`/`OK_IF_ALWAYS_FALSE()`), so coverage review accepts them going one way and mutation testing can force them constant without changing results. | core |
| SQLITE-TST-005 | Guard each optional query optimisation with a named bit tested through `OptimizationEnabled()`/`OptimizationDisabled()`, listed in the one central table, so tests can switch it off at run time and check the answers are unchanged. | core |
| SQLITE-TST-006 | Give debug builds fixed debugger aids: named non-inlined breakpoint functions on every error, fault and traced opcode, `sqlite3Show*`/treeview dumpers, and per-module trace macros that compile to nothing unless enabled (masked traces with each bit documented centrally), with diagnostic SQL functions labelled as not part of the API. | core |
| SQLITE-TST-007 | Make test and debug builds exercise more machinery than release builds: force optional paths on, add throwaway allocations at layer entries so OOM reaches the callers' error handling, let stand-ins vary among their legal behaviours, compile optional test-relevant modules and make selected file-statics global under `SQLITE_TEST`, and shrink size thresholds so rare paths are reached with small data. | core |
| SQLITE-TST-008 | Expose internal counters (open files, searches, sorts, syncs, pager reads and writes, I/O errors) to the test harness, compiled only under `SQLITE_TEST`, so tests can assert on internal behaviour as well as on results. | core |
| SQLITE-TST-009 | Code that the test suite can never execute is removed, commented out, or explicitly marked (`/*NO_TEST*/`, `ONLY_IF_REALLOC_STRESS()`), always with a comment saying why, so full branch coverage stays achievable. | core |
| SQLITE-TST-010 | Write every test check as `do_test NAME SCRIPT EXPECTED` or a wrapper over it, compared with a literal expected value (exact, `/regexp/`, `~/regexp/`, `*glob*` or `#/approx/`), printing expected and got on a mismatch and carrying on. | local |
| SQLITE-TST-011 | Write new tests as an SQL script run by the CLI if possible, else Tcl run by testfixture, else C, justifying any step down in a comment at the top of the file; SQL tests run in `--safe` mode on an in-memory database where possible. | local |
| SQLITE-TST-012 | Put the correct result in the expected value, never the observed buggy one; a test that accompanies a bug fix must fail without the fix and pass with it, and the submitter says so. | local |
| SQLITE-TST-013 | Test failure paths exhaustively: fail the Nth fallible operation for N = 1, 2, 3, ... until a run completes with no fault injected, in both transient and persistent modes; each trial passes only with the correct result or a listed error, and after each injected failure the test checks atomicity (checksum equals the before or after state, integrity check passes, no page references leak, pager back to unlocked). | local |
| SQLITE-TST-014 | Give every fault injector the same state machine (countdown to the first failure, transient/persistent flag, count of faults delivered, an arming call that returns the faults delivered since the last arming), keep its state in one struct, and register fault kinds as data in one named table that fault tests run under every kind by default. | local |
| SQLITE-TST-015 | Test the storage layer through shim VFSes that pass every call through to the real VFS, with per-method filters choosing which calls run a script callback or receive an injected error, plus shims that override device properties; simulate power loss in a child process that writes, drops or garbles unsynced writes and exits, then check recovery in the parent. | local |
| SQLITE-TST-016 | Inject allocation faults by wrapping the configured allocator, have the fault-test shims allocate their own memory from Tcl so it never shows in SQLite's counts, and end every test script with a check that all SQLite memory is freed and all files closed, counting any leak as a failure. | local |
| SQLITE-TST-017 | Start every test script from a clean state (fresh interpreter, reset heap limits, fresh test.db, reset PRNG), check afterwards that it left process-wide settings unchanged, and make randomised and fault-loop tests deterministic by saving and restoring the PRNG at each iteration and passing explicit seeds. | local |
| SQLITE-TST-018 | Export the build's compile-time configuration to the tests as a capability table and guard every feature-dependent test with it (`ifcapable` in Tcl, `.if capable(...)` in SQL scripts), so reduced builds skip tests instead of failing them. | local |
| SQLITE-TST-019 | Make the whole suite re-runnable under alternative runtime configurations ("permutations") by hooking connection opening in the harness, with scripts adapting through helpers (`permutation`, `wal_set_journal_mode`) instead of hard-coding one mode. | local |
| SQLITE-TST-020 | Before each check-in, run the standard tests under more than one build (at least one with debugging and asserts and one without), plus a check that generated files in the source tree are current; releases run a wider per-platform build matrix. | local |
| SQLITE-TST-021 | Keep test-only C code in separate `src/test*.c` files that never enter the amalgamation, each exposing its Tcl commands through one `Sqlite…_Init(Tcl_Interp*)` entry point called from the central list in `test_tclsh.c`. | local |

## MOD: Module structure

### SQLITE-MOD-001: Put each optional facility in its own file (or one contiguous block) and wrap all of it in a single `SQLITE_OMIT_*`/`SQLITE_ENABLE_*` guard whose closing `#endif` names the macro; where callers outside the guard use its helpers, give the `#else` branch no-op macros with the same names.

- **Rationale:** Embedded users strip features at compile time, and static linkers drop unused
  objects. One guard per facility means leaving it out costs nothing and needs no `#ifdef`s spread
  through other files; same-named stubs let callers compile unchanged in every configuration, which
  keeps the full set of omit options buildable.
- **Evidence:**
  - `src/table.c:16-17` ("in a separate files so that they will not be linked if they are not
    used"), `src/table.c:21` and `:198` (`#ifndef SQLITE_OMIT_GET_TABLE` ... `#endif /*
    SQLITE_OMIT_GET_TABLE */`). Area A.
  - `src/complete.c:15-17` (moved out of the tokenizer "so the code will be automatically omitted
    from static links"), guard at `:20`, named close at `:409`. Area A.
  - `src/auth.c:20-23` ("All of the code in this file may be omitted by defining a single macro"),
    named close at `:279`. `src/loadext.c:22` and `:780`. Area A.
  - `src/mem0.c:26`/`:59`, `src/mem2.c:28`/`:528`, `src/mem3.c:35`/`:687`, `src/mem5.c:57`/`:585`,
    `src/mutex_unix.c:23`/`:413`, `src/threads.c:33`/`:275`, `src/fault.c:29`/`:87`: each
    alternative implementation is one guard, closed with the macro named. Area B.
  - `src/dbstat.c:25` and `:932` (whole file under `SQLITE_ENABLE_DBSTAT_VTAB`). Area C.
  - `src/memdb.c:20` and `:948` (`SQLITE_OMIT_DESERIALIZE`). Area D.
  - `src/vdbeblob.c:19` and `:635` (`SQLITE_OMIT_INCRBLOB`). Area E.
  - `src/window.c:15` and `:3252` (`SQLITE_OMIT_WINDOWFUNC`). Area G.
  - `src/fkey.c:16-17`, `:1638`, `:1682` (two nested whole-file guards, each close named);
    `src/vacuum.c:20`/`:435`; `src/trigger.c:15`/`:1642`. Area H.
  - Stubs: `src/build.c:115-117` (`#define codeTableLocks(x)`), `src/insert.c:584-591`
    (`autoIncBegin` becomes `(0)` under OMIT_AUTOINCREMENT, close named), `src/vtab.c:1286-1288`.
  - Exceptions found: `src/notify.c:20` opens a whole-file guard but its close at `:335` is a bare
    `#endif`; `src/dbpage.c:520` closes the `SQLITE_ENABLE_DBPAGE_VTAB` guard (`:41`) with a comment
    naming `SQLITE_ENABLE_DBSTAT_VTAB`, a copy-paste slip.
- **Check:** For each OMIT/ENABLE option, find its implementation. It should sit in one file or one
  block whose guard opens near the top and closes at the end with `#endif /* MACRO */`. Helpers
  called from outside the guard need an `#else` stub of the same name. A violation is an optional
  feature spread through core files under many small `#ifdef`s, callers wrapping each call in their
  own `#ifndef`, or a whole-file close with no (or the wrong) macro named. Short inner `#endif`s are
  often bare; the naming rule is for the outer guard.
- **Applies when:** A library ships compile-time feature switches, or is linked statically into
  size-sensitive programs.
- **Don't apply when:** There is one build configuration, or the feature is interleaved with core
  logic (SQLite itself uses scattered guards inside `main.c` there). Stubs are dead weight in a
  single-configuration build.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MOD-002: Make each swappable subsystem (allocator, mutex, VFS, io_methods, page cache, virtual table) a table of function pointers; an implementation keeps its functions static and hands out one static table, and VFS, io_methods, pcache and vtab tables put one slot per line with a comment naming the slot and `0` for unsupported slots.

- **Rationale:** The core only calls through the table, so it never sees how any one implementation
  works, the user can replace it through `sqlite3_config()`, and the amalgamation gets no name
  clashes. Positional initialisers silently misbind if a slot is skipped; a comment on every slot
  makes the binding reviewable, and `0, /* memdbDelete, */` records that a method was left out on
  purpose.
- **Evidence:**
  - `src/mem0.c:40-46`, `src/mem1.c:272`, `src/mem3.c:662-674`, `src/mem5.c:566-572`: "This routine
    is the only routine in this file with external linkage", each followed by a `static const
    sqlite3_mem_methods`. Area B.
  - `src/mutex_unix.c:392-411`, `src/mutex_noop.c:52-67`: `static const sqlite3_mutex_methods
    sMutex` returned by the one exported function; `src/mutex.c:236-257` copies it into
    `sqlite3GlobalConfig.mutex` only when the user installed none; `src/malloc.c:161-162` does the
    same for the allocator. Area B.
  - `src/memjournal.c:319-339`: io_methods table, every slot commented, 12 trailing `0` slots.
    `src/memdb.c:137-160` and `:162-182`: `0, /* memdbDelete, */ /* xDelete */` and `0, /*
    memdbCheckReservedLock, */`. `src/pcache1.c:1244-1258`: default pcache table.
    `src/os_win.c:4002-4006`. `src/os_unix.c:5839-5842`: an `IOMETHODS(...)` macro generates the
    many unix tables from one commented template. Area D.
  - `src/dbstat.c:901-912`: vtab module table with commented slots. Area C.
  - `src/vdbevtab.c:436-448`: the same, comments placed before each value. Area E.
  - `src/pragma.c:3123-3132`, `src/json.c:6044-6050`: the same. Area H.
  - Narrowing: the B-area mem/mutex tables (`src/mem0.c:46-55`, `src/mutex_unix.c:393-408`) are
    positional with no per-slot comments, so the slot-comment part holds for the VFS, io_methods,
    pcache and vtab tables only. Tables filled at registration (`memdb_vfs`, the vtab modules) are
    `static` without `const`.
- **Check:** For each alternative implementation of one interface, the file has static functions, a
  single non-static entry point (or none, if registered by the core), and a static table. For VFS,
  io_methods, pcache and sqlite3_module tables, every slot sits on its own line with a comment naming
  the slot. A violation is a backend exporting helpers, a core call site calling a backend function
  directly instead of through the table, or a slot-interface table with uncommented slots or filled
  by assignment in code.
- **Applies when:** A subsystem has several build-time or run-time implementations, or embedders must
  be able to replace it.
- **Don't apply when:** There is only ever one implementation (the indirection costs a call through
  a pointer and makes the code harder to follow), or the language has named initialisers or
  interfaces that bind by name.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language (the slot-comment part is C-family)

### SQLITE-MOD-003: Keep a subsystem's struct definitions in a private header (`btreeInt.h`, `vdbeInt.h`, `whereInt.h`) and give other layers only opaque typedefs and accessor functions; when a subsystem is split over sibling files, they share that one private header.

- **Rationale:** The on-disk format, the VM layout and the planner's internal structures can change
  without touching the layers that use them. Only code that has to manipulate internals sees them,
  and splitting a large file keeps each part editable without widening the internals' visibility.
- **Evidence:**
  - `src/btree.h:39-42`: `Btree`, `BtCursor`, `BtShared`, `BtreePayload` forward-declared only;
    `src/btreeInt.h:273-275`: `struct MemPage` lives in the private header. `src/btmutex.c:13-18`:
    split from btree.c "because btree.c is getting too big", still includes `btreeInt.h`.
    `src/dbstat.c:24` includes only `sqliteInt.h` and reads page size and reserve through accessors
    (`:434`, `:457`); `src/dbpage.c:268-270` likewise. Search: `btreeInt.h` is included by btree.c,
    btmutex.c, backup.c, notify.c, test3.c, test_btree.c only. Area C.
  - `src/vdbe.h:22-27`: "A single VDBE is an opaque structure", then `typedef struct Vdbe Vdbe;`
    with no body; `src/vdbeInt.h:18-19` and `:476-478`: separate guard, `struct Vdbe` defined there.
    Area E.
  - `src/whereInt.h:518-519`: "Private interfaces - callable only by other where.c routines";
    `src/wherecode.c:15-18` and `src/whereexpr.c:15-17`: why each was split off; `src/whereexpr.c:
    1686-1689`: banner marking where file-scope routines end and the subsystem interface begins.
    Search: `whereInt.h` is included only by where.c, wherecode.c, whereexpr.c. Area G.
  - Exceptions: `vdbeInt.h` is also included by func.c, status.c, utf.c, vacuum.c and some test
    files, and the `vdbe.h:23-25` comment is stale (it names "sqliteVdbe.c"). notify.c includes
    `btreeInt.h`.
- **Check:** `rg -l '#include "xxxInt.h"' src` for each private header; every includer outside the
  subsystem needs a reason. The public header of the subsystem has no struct bodies. A split file's
  header comment says what it holds and why it was split. A violation is a file outside the set
  reading private fields directly, or private structures moving into the project-wide header.
- **Applies when:** A layer owns a persistent format or an executor whose internals change more often
  than its callers, or one subsystem has grown past a few thousand lines with clear internal phases.
- **Don't apply when:** The struct is a plain value type that callers build on the stack, or the
  pieces are independent modules that deserve their own public headers.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MOD-004: Never include a sub-header directly; every source file reaches the shared headers through the master internal header `sqliteInt.h` (first, or via a private header that includes it first), and a sub-header says at its top who may include it.

- **Rationale:** Include order and configuration macros (`SQLITE_THREADSAFE`, `SQLITE_OS_*`) are
  settled once in `sqliteInt.h`. A sub-header included on its own would see a different
  configuration.
- **Evidence:**
  - `src/mutex.h:18-20`: "source files should *not* #include this header file directly";
    `src/os.h:17-18`: "#include-ed by sqliteInt.h and thus ends up being included by every source
    file"; `src/os_common.h:17-18`: "should be #included by the os_*.c files only". Area B.
  - `src/sqliteInt.h:662-663` and `:1486-1491`: the master header pulls in hash.h, parse.h, os.h,
    pager.h, btree.h, vdbe.h, pcache.h, mutex.h. Area A.
  - First project include is `sqliteInt.h` at `src/main.c:17` (A), `src/malloc.c:15` (B),
    `src/pager.c:22` (D), `src/vdbe.c:21` (E), `src/expr.c:15` (F), `src/where.c:19` (G),
    `src/build.c:25` (H). btree.c and btmutex.c include `btreeInt.h` first, which includes
    `sqliteInt.h` at `src/btreeInt.h:216` (C); wal.c includes `wal.h`, which includes it at
    `src/wal.h:20` (D).
  - Search (my own): of the 81 non-test `.c` files in `src/`, 75 start with `sqliteInt.h`; btree.c,
    btmutex.c, wal.c go through private headers that include it first; loadext.c includes
    `sqlite3ext.h` first on purpose (`src/loadext.c:19-20`); os_kv.c uses `<sqliteInt.h>`; tclsqlite.c
    is outside the core. No non-test `.c` file includes any of os.h, pager.h, btree.h, vdbe.h,
    pcache.h, mutex.h, hash.h, parse.h directly.
- **Check:** Grep the `#include` lines. A `.c` file whose first project include is not the master
  header (or a private header that includes it first), or that includes a sub-header the master
  header already pulls in, violates the rule. A sub-header with no comment saying who may include it
  is a weaker violation.
- **Applies when:** Configuration macros have to be seen identically by every translation unit.
- **Don't apply when:** Headers are self-contained by design (public APIs, libraries consumed
  piecemeal).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MOD-005: Derive parsers, keyword hashes, opcode numbers/names/docs and pragma tables from source descriptions by generator tools, never hand-edit the output, and check at compile time or by assert the numeric properties hand-written code relies on.

- **Rationale:** Each item is defined once, so its number, name string, properties and documentation
  cannot drift apart. Hand-written code depends on the generated numbering (jump opcodes first,
  comparison opcodes adjacent, TK_ and OP_ values equal, special tokens last), so those assumptions
  are guarded where they are made.
- **Evidence:**
  - `src/vdbe.c:15-19`: "Various scripts scan this source file ... do not deviate from existing
    commenting and indentation practices"; `src/vdbe.c:1117`: a machine-read `/* Opcode: Goto * P2 *
    * *` header; `src/vdbe.h:190-194`: opcodes.h is generated by the makefile; `src/vdbeaux.c:
    896-898` and `:919-920`: `resolveP2Values` works "only ... if the mkopcodeh.tcl generator
    script numbers the opcodes correctly". `src/vdbe.c:2148`, `:2494`: `assert( OP_Eq==OP_Ne+1 )`
    and similar order checks. Area E.
  - `src/parse.y:15-20`: parse.y is canonical, "Edits should be made to the original parse.y
    sources"; `src/parse.y:2161-2169`: `#if TK_SPAN>255 / # error too many tokens in the grammar`;
    `:2172-2178`: SPACE, COMMENT, ILLEGAL declared last "The parser depends on this".
    `src/tokenize.c:142-148`: keywordhash.h is generated by mkkeywordhash.c. `src/expr.c:5374-5375`,
    `:5712-5717`: `assert( TK_LT==OP_Lt )` and the like where code passes token codes as opcodes.
    Area F.
  - `src/pragma.c:24-31`: "Do not edit pragma.h directly. Edit and rerun the script in
    ../tool/mkpragmatab.tcl". Area H.
  - `tool/mkopcodeh.tcl:3-11`, `tool/mkkeywordhash.c:14-27`, `tool/mkpragmatab.tcl:420-423` ("DO NOT
    EDIT!" banner written into the output); `main.mk:1940-1944`: `srctree-check` validates "that
    various generated files in the source tree are up-to-date". Area I.
  - `AGENTS.md:181-194`: table of generated files that "ought not be edited by hand".
- **Check:** For each generated table or state machine, only the input is edited and the output
  carries a do-not-edit banner. Properties of the generated numbering that hand-written code relies
  on are checked by `#error` or `assert` near the code that relies on them. In vdbe.c, every opcode
  case keeps the `/* Opcode:` header format the scripts read. A violation is a hand-patched generated
  file, or code silently relying on token or opcode order.
- **Applies when:** A table of codes has several derived artefacts (enums, name tables, docs, flags),
  or a parser/lexer/lookup table is produced by a generator and other code depends on its numeric
  layout.
- **Don't apply when:** The table is small, written by hand and has one consumer; the generator adds
  a build step with no gain.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-MOD-006: Develop in many source files but ship one generated amalgamation; let the generator derive each symbol's linkage from its name prefix, and write every file so it still compiles when concatenated into one translation unit (file-local macros `#undef`'d after use, statics grouped, `SQLITE_AMALGAMATION` checked where the single unit differs).

- **Rationale:** Separate files are easier to work on. One translation unit lets the compiler inline
  across modules and gives users a single file to drop into a build. Deriving linkage from names
  means nobody marks hundreds of internal functions `static` by hand. Code that leaks a macro or a
  static name into the next file would break only in the amalgamation, so each file guards against
  that itself.
- **Evidence:**
  - `tool/mksqlite3c.tcl:96-101`: "Performance improvements of 5% or more are commonly seen when
    SQLite is compiled as a single translation unit"; `:141-148`: output defines
    `SQLITE_AMALGAMATION` and `SQLITE_PRIVATE static`; `:303-306`: a function matching
    `^sqlite3[a-z]*_` gets `SQLITE_API`, others `SQLITE_PRIVATE`; `:333-342`: the same for variables;
    `:378-380`: commonly used subroutines first "to help the compiler find inlining opportunities".
    `main.mk:1158-1160`: `sqlite3.c` built by mksqlite3c.tcl. Area I.
  - `src/sqliteInt.h:506-508`: `extern sqlite3CoverageCounter` only outside the amalgamation;
    `src/main.c:88`. Area A.
  - `src/mem3.c:95-98`: statics collected into one struct "to reduce namespace pollution when this
    module is combined with other in the amalgamation"; `src/utf.c:40`. Area B.
  - `src/os_kv.c:356-357`: "not explicitly flagged as static because the amalgamation build will tag
    it with SQLITE_PRIVATE"; `src/wal.c:1731-1733`: relies on os_unix.c/os_win.c preceding it in the
    amalgamation. Area D.
  - `src/vdbeInt.h:604-606`: `extern` declaration skipped in the amalgamation. Area E.
  - `src/insert.c:1009-1011` define `pTrigger`, `tmask`, `isView` as 0 when triggers/views are
    omitted, and `:1699-1709` `#undef` them "if this file becomes part of the amalgamation";
    `src/update.c:387-389`/`:1206-1213` and `src/delete.c:355-356`/`:695-702` do the same. Area H.
- **Check:** The single-file distribution is generated, not hand-kept. Internal helpers never carry a
  public-style `sqlite3_` name (it would become `SQLITE_API`). Function-local macros defined in a
  `.c` file are `#undef`'d before the next function; file statics have names that cannot collide
  across files. A violation is a hand-edited generated file, an internal helper with a public-style
  name, or a macro that leaks past the function that defined it.
- **Applies when:** A C library is distributed as source and embedded in other people's builds.
- **Don't apply when:** The library ships as a binary or shared object, or the language has real
  module visibility.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### SQLITE-MOD-007: Build higher-level features by synthesising lower-level SQL (nested parse against `sqlite_schema` followed by a schema-cookie bump and reparse, synthesised triggers and DELETEs, internal SQL functions, ATTACH) rather than a separate execution path or direct patching of in-memory structures.

- **Rationale:** The on-disk schema text is the single source of truth, and one well-tested engine
  carries every feature. Expressing a change as SQL reuses journalling, rollback, constraints and test
  coverage; bumping the cookie makes every other connection reload.
- **Evidence:**
  - `src/build.c:3043-3056`: CREATE TABLE writes its row with a nested `UPDATE ... sqlite_schema`,
    then `sqlite3ChangeCookie`.
  - `src/trigger.c:423-430`: CREATE TRIGGER inserts its row, bumps the cookie, adds a ParseSchema op.
  - `src/vtab.c:495-510`: CREATE VIRTUAL TABLE: UPDATE, ChangeCookie, `OP_Expire`,
    `sqlite3VdbeAddParseSchemaOp`.
  - `src/alter.c:111-118` (`renameReloadSchema` pairs ChangeCookie with ParseSchema ops) and
    `:217-240` (RENAME TABLE as one nested UPDATE calling `sqlite_rename_table()`).
  - `src/fkey.c:1393-1403`: FK actions built as a Trigger "equivalent to" `CREATE TRIGGER ... DELETE
    FROM c WHERE ck = old.pk`; `src/fkey.c:901-903`: DROP TABLE runs a synthesised
    `sqlite3DeleteFrom`.
  - `src/vacuum.c:231` and `:322-328`: VACUUM is `ATTACH` plus generated `INSERT INTO ... SELECT*FROM`.
  - `src/attach.c:76-83` and `:433-434`: ATTACH coded as a call to the internal SQL function
    `sqlite_attach()`; `src/alter.c:3368-3381`: ALTER registers `INTERNAL_FUNCTION`s for nested SQL.
- **Check:** DDL that changes the schema emits a nested SQL write of the schema table, a cookie bump
  and a reparse. Features that read or modify rows compile SQL or reuse statement objects. A violation
  is DDL editing `Schema` hash tables without writing the schema table, writing the table without
  bumping the cookie, or a hand-written cursor loop duplicating what a statement would do.
- **Applies when:** The system stores its own metadata in its own storage format, several connections
  cache it, and a general execution engine is better tested than special-case code would be.
- **Don't apply when:** Metadata is private to one process and never persisted, or the synthesised
  path is measurably too slow for a hot operation.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SQLITE-MOD-008: Register built-in SQL functions through one static `FuncDef` table per file, built from `FUNCTION()`-family macros that record each function's properties, with the implementations file-static; implement a family of related functions as one C function whose variant comes from the table row's user-data or flag value.

- **Rationale:** One registration point per file lets every implementation be `static`, so the file
  exports one symbol, and feature options add or drop rows with `#ifdef` inside the table. The macro
  chosen (`FUNCTION`, `VFUNCTION`, `DFUNCTION`, `SFUNCTION`, `PURE_DATE`, `INTERNAL_FUNCTION`,
  `WINDOWFUNCX`) states the function's properties where it is declared. Variants that share one body
  cannot drift apart.
- **Evidence:**
  - `src/date.c:15-17`: "There is only one exported symbol in this file"; `src/date.c:1925-1946`:
    `static FuncDef aDateTimeFuncs[]` with `PURE_DATE`/`DFUNCTION` rows and `#ifdef` rows, then
    `sqlite3InsertBuiltinFuncs`. Area F.
  - `src/func.c:3500-3502`: `static FuncDef aBuiltinFunc[]` ("For peak efficiency, put the most
    frequently used function last"); `src/func.c:3574-3579`: `VFUNCTION`, `DFUNCTION`, `SFUNCTION`
    rows; `src/func.c:3538` and `:3541`: `min` and `max` both map to `minmaxFunc`, which reads its
    variant from `sqlite3_user_data` at `src/func.c:57`. Area F.
  - `src/window.c:613-622`: `static FuncDef aWindowFuncs[]` from `WINDOWFUNCX`/`WINDOWFUNCALL`. Area G.
  - `src/json.c:6086-6106`: the `JFUNCTION` table maps many SQL names onto `jsonSetFunc`,
    `jsonExtractFunc` with flag columns; `src/json.c:349-354`: the flag bits; `src/json.c:4952-4963`:
    `jsonSetFunc` decodes `sqlite3_user_data` into its edit type. `src/alter.c:3369-3381`: ALTER's
    internal helpers registered from one static table. Area H.
  - Search: `static FuncDef` tables exist in func.c, date.c, window.c, json.c, alter.c (all non-test
    hits). Sanctioned exception: `src/func.c:2480-2499` (`sqlite3RegisterLikeFunctions`) adjusts flags
    after registration.
- **Check:** Every SQL-callable C function in the file is `static` and appears in exactly one
  registration table; near-duplicate implementations that differ only in a constant are one function
  plus table rows. A violation is an implementation exported for registration elsewhere, or flags set
  by poking `FuncDef` fields after registration outside the LIKE case.
- **Applies when:** A library ships a built-in catalogue of callable functions or commands, several of
  which differ only by a mode or output format.
- **Don't apply when:** Functions must be registered dynamically from configuration, or the variants
  share little code, so flag dispatch would hide the real differences.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MOD-009: Expose the library to loadable extensions through one struct of function pointers whose order is frozen: add entries only at the end, keep a retired entry as a `0` placeholder, and put `0` where the build omits a function.

- **Rationale:** An extension compiled against an older header must keep working with a newer
  library, and the reverse. The struct layout is the ABI; a `0` entry lets an extension test for a
  capability at run time instead of failing to link.
- **Evidence:**
  - `src/sqlite3ext.h:26-30`: "add new interfaces to the end of this structure only".
  - `src/loadext.c:124-131`: the same rule, and extensions "should also check to make sure that the
    pointer to the function is not NULL".
  - `src/loadext.c:28-35` and `:135-139`: omitted APIs become `0`.
  - `src/loadext.c:205`: `0, /* Was sqlite3_global_recover(), but that function is deprecated */`.
  - `src/loadext.c:265-272`: "The original API set ends here"; later entries need a version check.
  - `src/loadext.c:397`: later additions grouped under "Version 3.8.7 and later" comments.
- **Check:** Diff the struct between releases. Any insertion, reordering or deletion other than an
  append is a violation; retired entries stay as commented `0` placeholders.
- **Applies when:** A host loads independently compiled plugins and must support version skew.
- **Don't apply when:** Plugins are always rebuilt together with the host.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

## NAM: Naming

### SQLITE-NAM-001: Let the name tell the scope: `sqlite3_snake_case` for the public API, `sqlite3` plus the capitalised module name (`sqlite3PagerWrite`, `sqlite3BtreeNext`) for internal functions with external linkage, and an unprefixed or module-stem lowerCamel name (`pagerLockDb`, `memsys5Unlink`, `statDecodePage`) for file-static helpers.

- **Rationale:** In the amalgamation every file shares one namespace with the application. A reader
  sees at the call site whether a call crosses the public contract (and so must initialise, check
  arguments and lock), crosses modules, or stays in the file; a grep for `sqlite3Pager` finds the
  whole pager interface. `src/sqlite.h.in:12-16`: anything not in the public header "is not a
  published API".
- **Evidence:**
  - `src/auth.c:70` `sqlite3_set_authorizer`, `:238` `sqlite3AuthCheck`, `:199` static
    `realAuthCheck`; `src/status.c:134`/`:89`/`:176` the same triple. Area A.
  - `src/malloc.c:300` `sqlite3Malloc` next to `:320` `sqlite3_malloc`; `src/mutex.c:296`/`:305`;
    `src/mem5.c:149` `memsys5Unlink`, `src/mutex_unix.c:270` `pthreadMutexEnter`, `src/hash.c:79`
    `insertElement`. Area B.
  - `src/btree.c:3845` `sqlite3BtreeBeginTrans`, `src/backup.c:722` `sqlite3BackupUpdate`;
    `src/dbstat.c:411` `statDecodePage`, `src/dbpage.c:355` `dbpageUpdate`. Area C.
  - `src/pager.c:1161` `pagerLockDb` / `:6325` `sqlite3PagerWrite`; `src/wal.c:788`/`:3595`;
    `src/pcache1.c:1089` `pcache1Fetch`; `src/memdb.c:252`/`:934`; `src/os_unix.c:1868` `unixLock`.
    Area D.
  - `src/vdbeapi.c:46` `vdbeSafety`, `src/vdbemem.c:106`, `src/vdbeaux.c:2633`, `src/vdbeblob.c:55`.
    Area E.
  - `src/resolve.c:289` `lookupName` / `:2280` `sqlite3ResolveExprNames`; `src/expr.c:6580` /
    `:6436`. Area F. `src/where.c:4165` `whereLoopAddBtree` / `:7051` `sqlite3WhereBegin`. Area G.
    `src/insert.c:3128` `xferOptimization` / `:917` `sqlite3Insert`. Area H.
  - Search (my own, heuristic on column-0 definitions in the 79 core files): about 1,500 non-static
    function definitions carry the `sqlite3` prefix and 9 do not, all debug-only or deliberate
    (`print_pager_state`, `corruptPageError`, `unixFileMutexHeld`/`Notheld`,
    `multiThreadedCheckMutex`, `enable/disable_simulated_io_errors`, kvvfs encode/decode exported only
    for WASM). In the other direction, 76 of about 1,800 static functions keep an `sqlite3` name
    (e.g. the swappable drivers in mem1.c/mem2.c, `src/expr.c:1526` `sqlite3ExprDeleteNN`,
    `src/loadext.c:565` `sqlite3LoadExtension`), so audit the external-linkage direction strictly and
    treat prefixed statics as tolerated.
- **Check:** List non-static symbols: each starts with `sqlite3_` (declared in the public header) or
  `sqlite3` plus an uppercase letter. A violation is an exported name without the prefix, or a
  `sqlite3_` name that is not public API. Static helpers should be unprefixed lowerCamel, sharing the
  file's stem in vtab and driver files; a prefixed static is a weak deviation, not a violation.
- **Applies when:** A C library has no namespaces, especially one shipped as a single amalgamated file
  or linked into foreign programs.
- **Don't apply when:** The language has modules or visibility keywords that do this job.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SQLITE-NAM-002: Start every variable and field name with a lowercase role prefix (`z` string, `p` pointer, `pp`/`pz` out-pointer, `n` count, `i` index, `a` array, `x` callback, `b`/`is` boolean, `e` enum code, `m` mask, `sz` size, `mx`/`mn` limits); in code generators add `reg`, `addr`, `lbl`, `iCur`/`csr`; and give each family of constants a shared upper-case prefix (`TK_`, `OP_`, `EP_`, `WRC_`, `JEDIT_`).

- **Rationale:** The prefix records units and roles the C type does not: `nCell` vs `iCell` vs
  `aCell`, `zSql` vs `nSql` vs `pzErrMsg`. In code generation, registers, addresses, labels and
  cursors are all plain `int`; the prefix is what lets a reviewer spot an address passed where a
  register belongs.
- **Evidence:**
  - `src/legacy.c:31-40`: `zSql`, `xCallback`, `pArg`, `pzErrMsg`, `zLeftover`, `pStmt`, `azCols`.
    `src/sqliteInt.h:1369-1370`: unused parameters are named `NotUsed`. Area A.
  - `src/mem5.c:96-98`: `szAtom`, `nBlock`, `zPool`; `src/rowset.c:109-117`: `pChunk`, `nFresh`,
    `rsFlags`, `iBatch`. Area B.
  - `src/btreeInt.h:286-300`: `nFree`, `nCell`, `maskPage`, `aiOvfl`, `apOvfl`, `pBt`, `aData`;
    `src/backup.c:22-40`: `pDestDb`, `zDestDb`, `iDestSchema`, `bDestLocked`, `nRemaining`,
    `isAttached`; `src/btree.c:2067-2068`: `xCellSize`, `xParseCell`. Area C.
  - `src/pcache.c:42-53`: `pDirty`, `nRefSum`, `szCache`, `bPurgeable`, `eCreate`, `xStress`;
    `src/memdb.c:71-81`: `szAlloc`, `aData`, `nMmap`, `mFlags`, `nRdLock`, `zFName`. Area D.
  - `src/func.c:1548-1555`: `zStr`, `zPattern`, `nStr`, `nPattern`; `src/walker.c:53-58`:
    `WRC_Continue`, `WRC_Prune`, `WRC_Abort`. Area F.
  - `src/window.c:2922-2937`: `csrWrite`, `addrNe`, `regNew`, `regRecord`, `lblWhereEnd`;
    `src/select.c:9005-9012`: `addr1`, `addrOutputRow`, `regOutputRow`, `regReset`. Area G.
  - `src/fkey.c:320-329`: `iDb`, `pTab`, `pIdx`, `aiCol`, `regData`, `nIncr`, `isIgnore`;
    `src/json.c:374-395` (`aBlob`, `nBlob`, `zJson`, `bReadOnly`, `eEdit`, `iDepth`) and
    `src/json.c:334` / `:398` (each constant family introduced by "Allowed values for X.field"). Area H.
  - Search (my own, core files): 1,088 of 1,233 `char *` declarations are `z`-named, most of the rest
    are byte buffers named with `a`/`p` (`aData`, `p`); 131 of 139 function-pointer declarations are
    `x`-named.
  - Accepted unprefixed names: `db`, `rc`, `v` (the Vdbe), loop counters `i`/`j`/`ii`, and some
    booleans and fields (`oom`, `alarmBusy`, `delta`, `minLocal`, `cellOffset` at
    `src/btreeInt.h:286-287`).
- **Check:** Sample struct fields and locals. A string named `name`/`buf`, a count named `count`/`len`,
  a callback without `x`, or a register held in `i`/`tmp` is a deviation; so is a prefix that
  contradicts the use (an `addrX` passed as a register operand). New constant families get a shared
  prefix and a comment naming the field they apply to.
- **Applies when:** The language's types do not show count vs index or string vs byte buffer, functions
  are long, or many integer-typed values have very different meanings (code generators, interpreters,
  storage engines).
- **Don't apply when:** The type system already encodes the role (distinct newtypes), or the house
  style forbids type-prefixed names.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-NAM-003: Put a function's precondition in a fixed name suffix: `NN` when a pointer argument must be non-NULL (with an unsuffixed NULL-tolerant sibling that tests and delegates), `Unsafe` when the caller must already hold the lock, and `Generic` for the `void*` form used as a cleanup callback.

- **Rationale:** The fast variant skips a check, and the suffix keeps that visible at every call site,
  so a reviewer can see what the caller must guarantee. Hot paths call the NN form; callers that may
  hold NULL use the tolerant wrapper; the Generic form plugs into the parser cleanup list without a
  cast at each use.
- **Evidence:**
  - `src/malloc.c:420-423`: "Calling sqlite3DbFree(D,X) for X==0 is a harmless no-op. The
    sqlite3DbFreeNN(D,X) version requires that X be non-NULL"; `src/malloc.c:641-651`:
    `sqlite3DbMallocRaw` tests `db` and delegates to `sqlite3DbMallocRawNN`. `src/mem3.c:351-354`
    and `:433-436`: "assumes that the necessary mutexes ... are already held by the caller. Hence
    "Unsafe""; `src/mem5.c:216-220` `memsys5MallocUnsafe`. Area B.
  - `src/btree.c:4960-4964`: `sqlite3BtreeCursorIsValid` (NULL-tolerant) and
    `sqlite3BtreeCursorIsValidNN`. Area C.
  - `src/pcache1.c:674-676`: "The PCache mutex must be held" on `pcache1TruncateUnsafe`. Area D.
  - `src/vdbeaux.c:2831-2833`: `sqlite3VdbeFreeCursorNN`. Area E.
  - `src/expr.c:1526-1527` (`sqlite3ExprDeleteNN` asserts `p!=0`), `:1577-1582` (NULL-tolerant
    `sqlite3ExprDelete`, and `sqlite3ExprDeleteGeneric` guarding with `ALWAYS(p)`); `:2405`,
    `:2417-2422` (the same triple for ExprList); `src/walker.c:64` and `:98-100`; `src/expr.c:1374`,
    `:1608` (Generic forms passed to `sqlite3ParserAddCleanup`). Area F.
  - `src/whereexpr.c:1915-1918`: "The "NN" suffix on the name stands for "Not Null""; `:1962-1973`:
    `sqlite3WhereExprUsageNN` and the wrapper that calls it. `src/select.c:185`
    `sqlite3SelectDeleteGeneric`. Area G.
  - `src/build.c:5976`: `sqlite3WithDeleteGeneric`. Area H.
  - Search (my own, core files): 26 distinct names use the suffixes. `NN` can sit mid-name
    (`sqlite3DbNNFreeNN`, `sqlite3ExprNNCollSeq` at `src/select.c:1733`). One `Unsafe` name means
    something else: `src/expr.c:3030` `exprGroupByOperandUnsafe` is a walker that detects unsafe
    operands, not a lock precondition. One legacy cast instead of a Generic form remains at
    `src/expr.c:1282`.
- **Check:** Every `NN` function asserts, and never tests with `if`, the named argument; its callers
  cannot pass NULL. Every `Unsafe` function documents the lock it expects. A violation is an `NN`
  routine with `if( p==0 )`, a call site passing a possibly-NULL pointer to one, an unsuffixed function
  that dereferences an argument its siblings test, or a function-pointer cast where a Generic form
  belongs.
- **Applies when:** Hot paths have checked and unchecked variants of the same operation, or objects
  are freed through a generic callback list.
- **Don't apply when:** There is only one variant (document the precondition in the comment instead),
  or the language has non-nullable types that carry the contract.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-NAM-004: Name each test case `<file-or-testprefix>-<major>.<minor>[...]` (in SQL scripts, numbers such as 100, 110, 120), unique within the script, with gaps left so new cases insert in order.

- **Rationale:** A failure report names the script and the place in it at once. Gapped numbering
  (`100.1` between 100 and 110) keeps the order without renumbering.
- **Evidence:**
  - `test/tester.tcl:898-905`: `fix_testname` prepends `$::testprefix-` to IDs that start with a digit.
  - `doc/writing-test-cases.md:155-162`: identifiers "numbers starting with 100 and incrementing by
    10", unique per script; insert "100.1" between 100 and 101.
  - `doc/writing-test-cases.md:255-258`: with `set testprefix myprefix`, "1.1" becomes "myprefix-1.1".
  - `test/aggnested.test:20-22`: `set testprefix aggnested`, then `do_test aggnested-1.1`.
  - `test/negzero.sql:10`, `:14`, `:18`: `.testcase 100`, `110`, `120`.
  - `test/malloc_common.tcl:437-440`: `do_malloc_test` builds `malloc-$tn`, prefixed by testprefix.
  - Search (my own): of 34,316 `do_* name-N` IDs in `test/*.test`, 30,934 use the file's base name.
- **Check:** Any test ID from a failure log maps to exactly one script and one place in it. Violations
  are IDs reused within a file, prefixes naming another script, and consecutive numbering that forces
  renumbering.
- **Applies when:** A suite has many script files and failures are triaged from logs.
- **Don't apply when:** The test framework already reports file and line for every assertion.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## API: Interface design

### SQLITE-API-001: Write each public entry point as a thin shell: autoinit where no connection is passed, optional armor check, take `db->mutex`, call an internal worker that assumes all of that, pass the result through `sqlite3ApiExit()`, release the mutex.

- **Rationale:** Initialisation, locking, OOM-to-error conversion and error masking happen in one
  predictable place per call. The internal worker can assume the library is initialised, the lock is
  held and the arguments are sane, so it can also be called from inside the library without paying
  for (or deadlocking on) any of those steps again. `sqlite3ApiExit()` is where a deferred
  `mallocFailed` becomes `SQLITE_NOMEM`, so skipping it leaks an OOM past the API.
- **Evidence:**
  - `src/loadext.c:735-747` [A]: `sqlite3_load_extension` is exactly enter, `sqlite3LoadExtension`,
    `sqlite3ApiExit`, leave.
  - `src/prepare.c:897` and `src/prepare.c:949-950` [A]: `sqlite3LockAndPrepare` ends with
    `rc = sqlite3ApiExit(db, rc); assert( (rc&db->errMask)==rc );`.
  - `src/legacy.c:46`, `src/legacy.c:127`, `src/legacy.c:138-140` [A]: `sqlite3_exec` takes the
    mutex, ApiExit, asserts the mask, leaves.
  - `src/main.c:2155-2158` and `src/main.c:4217-4219` [A]: `createFunctionApi` and
    `sqlite3_table_column_metadata` end the same way.
  - `src/malloc.c:884-906` [B]: `sqlite3ApiExit` itself: "must be called before exiting any API
    function ... that has called sqlite3_malloc", and asserts the connection mutex is held.
  - `src/malloc.c:320-331`, `src/malloc.c:570-582` [B]: `sqlite3_malloc`/`_malloc64`/`_realloc`/
    `_realloc64` run `sqlite3_initialize()` under `#ifndef SQLITE_OMIT_AUTOINIT`, then call the
    internal `sqlite3Malloc`/`sqlite3Realloc`.
  - `src/mutex.c:296-312` [B]: `sqlite3_mutex_alloc` (autoinit) beside internal `sqlite3MutexAlloc`
    (asserts init instead).
  - `src/printf.c:1534-1536`, `src/random.c:79-81`, `src/os.c:376-379`, `src/os.c:419-422` [B]:
    autoinit in `sqlite3_vmprintf`, `sqlite3_randomness`, `sqlite3_vfs_find`, `sqlite3_vfs_register`.
  - `src/loadext.c:822-827`, `src/complete.c:393-396`, `src/main.c:3435-3437` [A]: autoinit in
    `sqlite3_auto_extension`, `sqlite3_complete16`, `openDatabase`; `src/main.c:162-166` states that
    `sqlite3_initialize()` is called automatically unless `SQLITE_OMIT_AUTOINIT`.
  - `src/vdbeapi.c:137-152` [E]: `sqlite3_reset` is enter, worker, ApiExit, leave;
    `src/vdbeapi.c:118-124` (`sqlite3_finalize`) is the same but leaves through
    `sqlite3LeaveMutexAndCloseZombie`.
  - `src/vtab.c:87-101` [H]: `createModule` (behind `sqlite3_create_module[_v2]`) is enter, worker,
    ApiExit, leave.
  - Search: `sqlite3ApiExit` is called in main.c (8), vdbeapi.c (11), vdbeblob.c (4), prepare.c (3),
    vtab.c (2), legacy.c, loadext.c.
- **Check:** In each exported `sqlite3_*` function that takes a connection or statement, look for
  `sqlite3_mutex_enter(db->mutex)` near the top, `sqlite3ApiExit` before the return if anything below
  can allocate, and a mutex release on every return path. Exported functions with no connection
  argument that touch global config, allocators or mutexes must start with the guarded
  `sqlite3_initialize()`. Violations: a return from the middle with the mutex still held; a raw
  internal code returned without ApiExit after work that may allocate; internal code calling the
  public autoinit wrapper instead of the internal twin.
- **Applies when:** A library exposes a thread-safe handle and has internal routines that are also
  called with the lock already held, or has process-global setup callers may forget.
- **Don't apply when:** The API is single-threaded by contract, has no deferred error state, and
  requires explicit initialisation.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-API-002: Never change a published signature or behaviour; add `_v2`/`_v3`/`64`/`16` variants that are one-line calls into one shared worker, and grow published method tables only at the end, signalled by `iVersion`.

- **Rationale:** Applications, bindings and third-party VFSes and virtual tables link against old
  names and old struct layouts for decades. Variants keep old callers working; a single worker keeps
  the logic from forking; an `iVersion` field lets the core detect which methods an older
  implementation provides.
- **Evidence:**
  - `src/main.c:1392-1393` [A]: `sqlite3_close` and `sqlite3_close_v2` are both `sqlite3Close(db, flag)`.
  - `src/main.c:3787` and `src/main.c:3796` [A]: `sqlite3_open` and `_v2` both call `openDatabase`.
  - `src/prepare.c:1013`, `src/prepare.c:1030`, `src/prepare.c:1051` [A]: prepare/v2/v3 all call
    `sqlite3LockAndPrepare`, with EVIDENCE-OF comments proving v2 = v3 with zero flags.
  - `src/status.c:159-171`, `src/status.c:442-462` [A]: `sqlite3_status` and `sqlite3_db_status`
    wrap the `64` versions; `src/main.c:1180-1181`: `sqlite3_changes` returns
    `(int)sqlite3_changes64(db)`.
  - `src/sqlite.h.in:4612-4613` [A]: legacy `sqlite3_prepare()` "should be avoided" but is kept.
  - `src/malloc.c:320-331`, `src/malloc.c:570-582` [B]: `_malloc64`/`_realloc64` beside the int forms,
    same internal worker.
  - `src/vdbeapi.c:1848-1869`, `src/vdbeapi.c:1952-1985` [E]: `bind_blob`/`blob64`, `bind_text`/
    `text64`/`text16` all call `bindText`.
  - `src/sqlite.h.in:1351-1362` [A]: the VFS "is sometimes extended by adding new methods onto the
    end. Each time ... the iVersion field is incremented" (and notes the one time this was missed).
  - `src/pager.c:3615`, `src/pager.c:7662` [D]: the pager uses `xFetch`/`xShmMap` only when
    `pMethods->iVersion>=3` / `>=2`; `src/os.c:307` [B]: `xCurrentTimeInt64` only if `iVersion>=2`.
  - `src/vtab.c:821` [H]: `xSavepoint` called only when `pModule->iVersion>=2`.
- **Check:** For each family of versioned functions, the older names contain nothing beyond argument
  adaptation. For each published method struct, new slots are at the end and every call through a
  newer slot is guarded by an `iVersion` test. Violations: behaviour changed in place in a released
  function, logic duplicated between versions, or a new method called without the version guard.
  Note that the variants may differ by a flag passed to the worker (prepare vs prepare_v2 differ by
  `SQLITE_PREPARE_SAVESQL`); that is still one worker.
- **Applies when:** The library has external consumers you cannot recompile.
- **Don't apply when:** The API is internal to one repository and can be refactored atomically.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-API-003: Under `SQLITE_ENABLE_API_ARMOR`, check handles and required pointers at public entry and return `SQLITE_MISUSE_BKPT` (void and pointer functions evaluate `(void)SQLITE_MISUSE_BKPT` and return a harmless default); without armor assert the same; always reject nonsensical argument combinations at the boundary so deeper layers can assert.

- **Rationale:** Misuse is the caller's bug and formally undefined behaviour, so the default build
  does not pay to check every pointer. Armor builds catch it early and log the line where it happened;
  the `(void)` form still logs when there is no error code to return. Combinations of arguments that
  would trip `assert()`s inside are filtered once, explicitly, at the API, so internal code can keep
  asserting its preconditions instead of re-validating them.
- **Evidence:**
  - `src/loadext.c:767-769`, `src/notify.c:155-157`, `src/auth.c:75-77`, `src/table.c:127-129`,
    `src/complete.c:190-194` [A]: armor block as the first statement.
  - `src/main.c:2391-2396` [A]: pointer-returning hook: `(void)SQLITE_MISUSE_BKPT; return 0;`.
  - `src/printf.c:1528-1533` [B]: `sqlite3_vmprintf` NULL format, `(void)` form;
    `src/mutex_unix.c:221-225`, `src/mutex.c:112-116` [B]: out-of-range static mutex id.
  - `src/backup.c:149-150` [C]: `sqlite3_backup_init` armor check on both connections.
  - `src/vdbeapi.c:167-171` [E]: `sqlite3_clear_bindings`; `src/vdbeapi.c:455-462`: armor branch
    with `#else assert( pCtx!=0 )`; `src/vdbeblob.c:154-164`: `sqlite3_blob_open`.
  - `src/sqlite.h.in:5422-5427` [A]: SQLITE_MISUSE "is a courtesy"; misuse is "undefined behavior".
  - `src/main.c:3636-3654` [A]: "If we do not block illegal combinations here, it could trigger
    assert() statements in deeper layers", then `rc = SQLITE_MISUSE_BKPT`.
  - `src/main.c:1996-2004` [A]: function name length, xSFunc/xFinal pairing and nArg range rejected
    with MISUSE (always compiled).
  - `src/main.c:451-458` [A] with `src/sqlite.h.in:1729-1732`: `sqlite3_config` after init is MISUSE
    unless the op is on the "anytime" allow-list.
  - `src/status.c:142-147` [A]: op out of range is always MISUSE; NULL outputs only under armor.
  - `src/util.c:1919-1962` [B]: `sqlite3SafetyCheckOk`/`SickOrOk` are always compiled; cheap
    state checks stay on in every build.
  - `src/vdbeapi.c:46-61` [E]: a finalized statement is always detected and logged.
  - Searches: `SQLITE_ENABLE_API_ARMOR` occurs in 21 files under src/ (main.c 49, vdbeapi.c 37,
    mutex_unix.c 8, os_win.c 7, vtab.c 6, backup.c 4, status.c 4 ...); `(void)SQLITE_MISUSE_BKPT` in 10.
- **Check:** Every public function that takes a handle or a required pointer has an armor block as
  its first statement, or an assert of the same condition when armor is off. Pointer- and
  void-returning functions use the `(void)SQLITE_MISUSE_BKPT` idiom. Argument combinations that
  internal code asserts against are rejected by explicit code at entry. Internal functions carry no
  armor blocks. Violations: a public function that only asserts a caller-controlled condition that
  internal code relies on; an armor branch that returns a default with no MISUSE log. Known
  exceptions: `sqlite3_exec` checks its handle unconditionally (`src/legacy.c:43`);
  `sqlite3_context_db_handle` returns 0 under armor without the `(void)` log (`src/vdbeapi.c:1077-1080`).
- **Applies when:** A library wants zero-cost release builds with optional hardening for bindings
  and debugging, behind an assertion-heavy core.
- **Don't apply when:** The API is exposed to untrusted callers across a security boundary; then the
  validation must always be compiled in.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-API-004: Write every output parameter on every path: set it to its failure value before the first point of failure (or require the caller to zero it and assert that), mark it `/* OUT: */`, assign the final value once, and assert it agrees with the return code.

- **Rationale:** Callers can test the pointer, the return code or both and never see an uninitialised
  value; cleanup code can release `*pp` unconditionally without knowing which step failed; a stale
  pointer from a previous call is never freed twice. The `OUT:` mark tells readers which pointers are
  written.
- **Evidence:**
  - `src/prepare.c:910-912`, `src/prepare.c:1080-1082` [A]: `*ppStmt = 0` right after the armor check,
    before any work; `src/prepare.c:1014`: `assert( rc==SQLITE_OK || ppStmt==0 || *ppStmt==0 )`.
  - `src/table.c:130-133` [A]: all four outputs cleared before work.
  - `src/main.c:2616-2618` [A]: "Initialize the output variables to -1 in case an error occurs".
  - `src/main.c:4199-4207` [A]: "Whether the function call succeeded or failed, set the output
    parameters", assigned once at `error_out`.
  - `src/sqlite.h.in:3787-3791` [A]: a handle is returned in `*ppDb` even on error (NULL only on OOM).
  - `src/threads.c:64`, `:155`, `:236` [B]: `*ppThread = 0;` before allocating, in all three
    implementations.
  - `src/os.c:329-339` [B]: `*ppFile = 0` on each failure, then
    `assert( *ppFile!=0 || rc!=SQLITE_OK )`.
  - `src/util.c:1569-1571` [B]: `*pI = 0` before each failure return.
  - `src/btree.c:2430-2432` [C]: `getAndInitPage` sets `*ppPage = 0` before returning corrupt;
    `src/btree.c:5531-5532`: `assert( pCur->pPage!=0 || rc!=SQLITE_OK )`.
  - `src/dbpage.c:96-102`, `src/dbstat.c:188-199` [C]: `assert( rc==SQLITE_OK || pTab==0 )` then
    `*ppVtab = pTab` on both paths.
  - `src/pager.c:4848-4849` [D]: "Set the output variable to NULL in case an error occurs."
  - `src/wal.c:1746` [D]: `*ppWal = 0;` before the allocation.
  - `src/os_unix.c:5131` with `src/os_unix.c:5250-5255` [D]: `/* OUT: Mapped memory */`, assigned
    on the shared exit whatever happened; `src/os_unix.c:5735`: `unixFetch` sets `*pp = 0` first.
  - `src/wal.h:110-111`, `src/pcache1.c:1313-1316` [D]: `/* OUT: ... */` on every output parameter.
  - `src/fkey.c:187-188` with `src/fkey.c:195-197` [H]: `OUT:` parameters, "The caller is responsible
    for zeroing output parameters", `assert( ppIdx && *ppIdx==0 )`.
  - `src/trigger.c:908`, `src/insert.c:1941`, `src/delete.c:974` [H]: `/* OUT: ... */` parameter comments.
  - Search: `/* OUT:` appears 147 times in 36 files under src/.
- **Check:** For each function with `T **pp` or `T *pOut` parameters, follow every `return` and
  confirm each non-NULL output was written to a defined value first; look for an `OUT:` comment on
  the parameter and, where the function frees or tests the output, an entry assert that it starts at
  zero. Violations: an early `return SQLITE_NOMEM` before `*pp` is written; a stale or partly
  initialised pointer left in `*ppX` on error. Exception noted: the 32-bit wrappers
  `sqlite3_status`/`sqlite3_db_status` (`src/status.c:166-169`, `:457-460`) write their outputs only
  when the call succeeds.
- **Applies when:** Functions return a status code and hand results out through pointer arguments.
- **Don't apply when:** The language returns tuples, result types or exceptions, so there is no
  output parameter to leave undefined.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-API-005: A function that takes ownership of an argument (destructor-bearing buffer, tree node, list) owns it even when it fails, including armor and OOM failures, and frees it on that path; a caller never frees what it handed over, and the caller's local is set to 0 as ownership passes.

- **Rationale:** With OOM possible at any allocation and trees built bottom-up from many small
  pieces, a rule of "caller frees on error" would double every error path and invite double frees.
  "The callee always consumes" lets callers chain constructors (`f(g(h()))`) and pass sub-trees in
  and forget them. Zeroing the local after a handoff stops a function's own cleanup label from
  freeing what it gave away.
- **Evidence:**
  - `src/main.c:2135-2140` [A]: OOM allocating the destructor wrapper calls `xDestroy(p)`;
    `src/main.c:2492-2495`: armor failure calls `xDestructor(pArg)` before returning MISUSE;
    `src/main.c:4000-4002`: `sqlite3_set_clientdata` OOM calls `xDestructor(pData)`.
  - `src/vdbeapi.c:1838-1839` [E]: `bindText` calls `xDel` when binding fails;
    `src/vdbeapi.c:1947-1948`: `sqlite3_bind_pointer` calls `xDestructor`;
    `src/vdbeapi.c:1332-1335`: `sqlite3_set_auxdata` `failed:` label calls `xDelete`;
    `src/vdbemem.c:1354-1363`: an over-length string is freed before returning TOOBIG;
    `src/vdbeaux.c:1600-1602`: `sqlite3VdbeChangeP4` frees the P4 argument after OOM.
  - `src/expr.c:1106-1111` with `src/expr.c:1127-1130` [F]: `sqlite3PExpr` header "free the subtrees
    and return NULL", then deletes `pLeft` and `pRight`; `src/expr.c:2158-2160` with
    `src/expr.c:2191-2194`: ExprListAppend "the entire list is freed and NULL is returned";
    `src/expr.c:1314-1315`, `src/expr.c:1364-1366`.
  - `src/parse.y:661-665`, `src/parse.y:1587-1590`, `src/parse.y:2110-2114` [F]: grammar actions
    free the right-hand objects when the new node cannot be built; `src/parse.y:530-535`:
    `%destructor` per heap-owning non-terminal so error recovery frees them.
  - `src/whereexpr.c:51-53` with `src/whereexpr.c:68-71` [G]: "responsibility for freeing the
    expression p is assumed by the WhereClause object ... even if this routine fails", then deletes it.
  - `src/window.c:1311-1314`, `src/window.c:1335-1337`, `src/window.c:1420-1421` [G]: failure paths
    free the passed-in expressions, lists and window; `src/select.c:169-171`: `sqlite3SelectNew`
    clears its inputs when malloc has failed.
  - `src/upsert.c:65-71`, `src/trigger.c:574-580`, `src/vtab.c:376-378`, `src/fkey.c:641-645` [H]:
    constructors free every input on allocation failure; `src/build.c:5016-5020` states it for
    `sqlite3SrcListAppend`.
  - `src/insert.c:1687-1691`, `src/attach.c:442-445`, `src/build.c:4664-4666`, `src/vacuum.c:139-140`,
    `src/alter.c:284-286` [H]: grammar-called routines free all tree arguments at one end label.
  - `src/build.c:2002`, `src/build.c:3871-3872`, `src/fkey.c:1544` [H]: `pList = 0;`,
    `pFKey = 0;`, `pWhere = 0;` right after ownership moves.
- **Check:** In every function with a destructor parameter or a heap-object argument it will link
  into a result, trace every `return`: each consumed argument is either stored or freed, on the
  armor, validation and OOM paths too. After a pointer is stored elsewhere the local is zeroed before
  any shared cleanup label. The header comment should say the argument is consumed. Violations: an
  early `return 0` that leaves an argument alive; a caller that frees an argument after a failed
  call. One documented exception: `whereClauseInsert` consumes `p` only when `TERM_DYNAMIC` is set.
- **Applies when:** An API takes ownership of caller memory or handles, or trees are built bottom-up
  from parser actions with manual memory management.
- **Don't apply when:** Ownership stays with the caller by contract (borrowed arguments), or the
  runtime manages lifetimes (GC, RAII); even then, document whether a failed call consumes.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-API-006: Make destructors, release, unref and mutex functions accept NULL as a harmless no-op, and let a NULL mutex mean "no locking needed".

- **Rationale:** Cleanup paths, especially shared end labels reached from many failure points, can
  free or release without testing each pointer. Builds or connections without threading get NULL
  mutexes, so the same `enter`/`leave` lines cost nothing there. Where a caller is known to hold a
  non-NULL pointer, an `NN` variant (SQLITE-NAM-003) skips the test.
- **Evidence:**
  - `src/malloc.c:396` [B]: `sqlite3_free`: `if( p==0 ) return;  /* IMP: R-49053-54554 */`;
    `src/malloc.c:419-421`: "Calling sqlite3DbFree(D,X) for X==0 is a harmless no-op. The
    sqlite3DbFreeNN(D,X) version requires that X be non-NULL."
  - `src/mutex.c:317-333` [B]: `sqlite3_mutex_free` and `sqlite3_mutex_enter` test `if( p )`;
    `src/mutex.c:305-308`: `sqlite3MutexAlloc` returns 0 when `bCoreMutex` is off.
  - `src/bitvec.c:172`, `src/bitvec.c:244`, `src/bitvec.c:281` [B]: Set, Clear and Destroy accept NULL;
    `src/printf.c:1388-1396`, `src/printf.c:1443-1447`: `sqlite3_str_finish`/`_free`.
  - `src/btree.c:2470-2472` [C]: `releasePage` is `if( pPage ) releasePageNotNull(pPage)`.
  - `src/pager.c:5887-5889` [D]: `sqlite3PagerUnref` wraps `sqlite3PagerUnrefNotNull`.
  - `src/vdbeapi.c:105-110` [E]: "Invoking sqlite3_finalize() on a NULL pointer is a harmless no-op."
  - `src/expr.c:1526-1527`, `src/expr.c:1577-1582` [F]: `sqlite3ExprDeleteNN` asserts `p!=0`;
    `sqlite3ExprDelete` is the NULL-tolerant wrapper; `sqlite3ExprDeleteGeneric` uses `ALWAYS(p)`.
  - `src/select.c:182-186`, `src/window.c:1206-1207` [G]: `sqlite3SelectDelete`, `sqlite3WindowDelete`.
  - `src/build.c:947`, `src/build.c:4907`, `src/upsert.c:33-34` [H]: `sqlite3DeleteTable`,
    `sqlite3IdListDelete`, `sqlite3UpsertDelete`.
- **Check:** Every `*Free`, `*Delete`, `*Destroy`, `*Clear`, `*Unref`, `*_leave` and `*_enter`
  function without the `NN` suffix begins by testing its pointer. `NN` routines assert the pointer and
  never test it with `if`. A caller writing `if( p ) xFree(p);` is redundant but harmless; a
  NULL-tolerance test inside an `NN` routine is a violation.
- **Applies when:** Objects are freed on many error paths, or locking is optional at build or run time.
- **Don't apply when:** A NULL argument would reveal a logic error you want to trap; use an `NN`
  variant with an assert there.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-API-007: After an OOM, have accessors and constructors return a static read-only dummy or sentinel object instead of NULL, so callers can keep going without checking each return.

- **Rationale:** With deferred OOM handling (the connection's `mallocFailed` flag, reported once by
  `sqlite3ApiExit`), code generators and string builders make many calls after a failed allocation.
  A readable, never-written dummy removes a NULL check from every call site; the error is still
  reported once at the end.
- **Evidence:**
  - `src/vdbeaux.c:1709-1733` [E]: `sqlite3VdbeGetOp` returns a zeroed `static VdbeOp dummy` after OOM;
    the comment explains it is readable but never written, "verified by code inspection and by
    running with Valgrind".
  - `src/printf.c:1475-1484` [B]: `sqlite3_str_new` returns `&sqlite3OomStr` when malloc fails;
    `src/printf.c:1390`, `src/printf.c:1431`, `src/printf.c:1444`: finish, reset and free recognise
    the sentinel.
  - `src/global.c:309-316` [A]: `sqlite3OomStr` "accepts no new text and always returns an
    SQLITE_NOMEM error".
  - `src/main.c:2758-2768` [A]: `sqlite3_errmsg` returns a static "out of memory" string when
    `db->mallocFailed`; `src/main.c:2824-2843`: `sqlite3_errmsg16` uses `static const u16 outOfMem[]`.
  - Related, not OOM: `src/vdbeapi.c:1376-1431` [E]: `columnMem` returns a static NULL `Mem` for an
    out-of-range column instead of a NULL pointer.
- **Check:** Accessors and constructors that callers use without testing for NULL either cannot fail
  or return a documented static object that is never written and that the matching destructor
  recognises. Violations: a builder whose every call needs a NULL test by the caller; a dummy that
  can be written to or mistaken for real data.
- **Applies when:** Deferred-error designs with many chained builder or accessor calls.
- **Don't apply when:** The dummy could be written to or mistaken for real data, or each step's
  failure needs separate handling.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-API-008: Write SQL function implementations as `void f(sqlite3_context*, int, sqlite3_value**)` that return without setting a result on NULL input and report every failure (errors, OOM, too-big) only through `sqlite3_result_error*`.

- **Rationale:** Not setting a result yields SQL NULL, so NULL propagation is a bare `return`.
  Errors travel through the context, never through a return value, so every built-in has the same
  shape and the VDBE handles function failures in one place.
- **Evidence:**
  - `src/func.c:62-64` [F]: `minmaxFunc` returns on any NULL argument; search: 10
    `SQLITE_NULL ) return` lines in func.c.
  - `src/func.c:206`, `src/func.c:1004` [F]: `sqlite3_result_error(context, "integer overflow", -1)`,
    "LIKE or GLOB pattern too complex"; `src/func.c:304-306`: `endInstrOOM:` calls
    `sqlite3_result_error_nomem`.
  - `src/date.c:1262-1271` [F]: `juliandayFunc` sets a result only if `isDate()` succeeds;
    `src/date.c:674-676`: helper `toLocaltime` reports "local time unavailable" through the context.
  - `src/window.c:236-238`, `src/window.c:246-249` [G]: `nth_value` step reports OOM and a bad
    argument through `sqlite3_result_error*`.
  - `src/attach.c:307-313` [H]: `attachFunc` reports failure with `sqlite3_result_error` and
    `sqlite3_result_error_code`.
  - `src/json.c:4070-4071` with `src/json.c:4413-4414` [H]: a NULL argument makes `jsonParseFuncArg`
    return 0 and the function returns with no result.
- **Check:** Every function in a `FuncDef` table returns `void`, sets at most one result, and on every
  failure calls a `sqlite3_result_error*` routine. Violations: a function that returns a code,
  prints, or sets a result and then an error.
- **Applies when:** Writing host-callable functions against a context-object API.
- **Don't apply when:** The callback API defines errors by return value.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-API-009: Traverse parse trees with the shared `Walker` visitor: a stack-local struct with callbacks returning `WRC_Continue`/`WRC_Prune`/`WRC_Abort`, `eCode` for a small answer, and the `u` union for per-walk data.

- **Rationale:** One traversal routine (walker.c) handles every node kind and subquery; each analysis
  supplies only callbacks. `eCode` carries a yes/no or small result out; the `u` union carries context
  without a new struct type per analysis.
- **Evidence:**
  - `src/walker.c:50-62` [F]: the three return codes documented; `src/walker.c:70`,
    `src/walker.c:212`: `if( rc ) return rc & WRC_Abort;`.
  - `src/walker.c:270-274` [F]: shared `sqlite3SelectWalkFail` sets `eCode = 0` and aborts.
  - `src/sqliteInt.h:4516-4545` [A]: `struct Walker` with `eCode` and a `u` union of 20 per-walk
    context pointers used by many modules.
  - `src/expr.c:2770-2780` [F]: walker on the stack, `w.eCode` returned; `src/expr.c:3143-3151`:
    `w.u.pGroupBy`; `src/resolve.c:41-45`: `memset(&w, 0, sizeof(w)); ... w.u.n = N;`.
  - `src/where.c:3982` with `src/where.c:4004-4008` [G]: covering-index check uses
    `w.u.pCovIdxCk` and `sqlite3WalkSelect`; `src/window.c:932-936`: window rewrite walker.
  - `src/alter.c:1010-1016`, `src/alter.c:1027-1031` [H]: RENAME unmap walkers.
  - `src/btree.c:1012-1019` [C]: cursor range-hint check walks an expression with `w.u.aMem`.
  - Search: walker use (`Walker w`/`sqlite3WalkExpr`/`sqlite3WalkSelect`) in alter.c (32), select.c (30),
    window.c (7), where.c (6), insert.c (6), trigger.c (5), build.c (4), wherecode.c (4), btree.c (2).
- **Check:** New tree analyses use `sqlite3WalkExpr`/`sqlite3WalkSelect` with a callback, not a
  hand-written recursive descent over `pLeft`/`pRight`/`x.pList`. Violation: a new recursive function
  that visits child pointers directly to answer a question a walker callback could answer. Tree
  deletion and code generation (`sqlite3ExprDeleteNN`, `sqlite3ExprCodeTarget`) are structural and
  outside the rule.
- **Applies when:** Many analyses walk the same tree shape.
- **Don't apply when:** There are only one or two traversals, or the traversal must mutate structure
  in ways a pre-order visitor cannot express.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-API-010: Give every C test command one shape: a `static int SQLITE_TCLAPI` function with a `Usage:`/`tclcmd:` comment, an `objc` check first that calls `Tcl_WrongNumArgs` and returns `TCL_ERROR`, and registration through a `{name, proc}` table looped over in the module's `_Init`.

- **Rationale:** Hundreds of test commands then look alike. Argument errors are reported instead of
  crashing the fixture, and the comment documents the Tcl interface the scripts use.
- **Evidence:**
  - `src/test_malloc.c:246-263` [I]: `Usage:` comment, then
    `if( objc!=2 ){ Tcl_WrongNumArgs(...); return TCL_ERROR; }`.
  - `src/test_malloc.c:1423-1467` [I]: the `aObjCmd[]` table and registration loop.
  - `src/test_syscall.c:705-743` [I]: subcommand table resolved with `Tcl_GetIndexFromObjStruct`.
  - `src/test6.c:810-825` and `src/test6.c:983-998` [I]: `tclcmd:` comments and `objc` checks.
  - `src/test_vfs.c:1114-1117` [I]: the same check for an object command.
  - Search: src/test1.c has 193 `Usage:`/`tclcmd:` comments for 211 `static int SQLITE_TCLAPI` functions.
  - Violation: `src/test_malloc.c:765-767` calls `Tcl_WrongNumArgs` without returning, then reads `objv[1]`.
- **Check:** Every native test command validates its argument count before touching `objv` and
  carries a usage comment. Violation: a missing `return TCL_ERROR` after the usage error, as above.
- **Applies when:** A native library is exposed to a scripting test harness through many small bindings.
- **Don't apply when:** The bindings are generated (SWIG and similar), so the shape is enforced mechanically.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## ERR: Error handling

### SQLITE-ERR-001: Produce corruption, misuse, cannot-open and out-of-memory errors through the `_BKPT` macros (`SQLITE_CORRUPT_BKPT`, `SQLITE_CORRUPT_PAGE(p)`, `SQLITE_CORRUPT_PGNO(n)`, `SQLITE_NOMEM_BKPT`, `SQLITE_IOERR_NOMEM_BKPT`, `SQLITE_MISUSE_BKPT`, `SQLITE_CANTOPEN_BKPT`) on the line that detects the fault, never as the bare constant.

- **Rationale:** each macro calls a routine that logs `__LINE__` (and, for the corrupt-page forms in
  debug builds, the page number and file name) through `sqlite3_log`, and gives one function to set
  a debugger breakpoint on. A field report of corruption or misuse then names the exact check that
  fired rather than the place the code surfaced, and callers can still tell damage apart from I/O,
  OOM or misuse. In release builds the NOMEM forms are plain constants, so the cost is nil.
- **Evidence:**
  - `src/sqliteInt.h:4819-4844`: the macro definitions and the comment stating their purpose
    (report the line via `sqlite3_log`, "a convenient place to set a debugger breakpoint").
  - `src/main.c:4047-4065`: `sqlite3ReportError`/`sqlite3CorruptError` log type, line and source id.
  - `src/btree.c:136-162`: `corruptPageError` adds page number and file name in `SQLITE_DEBUG`.
  - A api: `src/loadext.c:630`, `src/table.c:143`, `src/complete.c:192` (MISUSE), `src/main.c:3654`
    (MISUSE).
  - B util: `src/threads.c:66`, `src/bitvec.c:181`, `src/os.c:69` (`SQLITE_IOERR_NOMEM_BKPT`),
    `src/os.c:424` (MISUSE), `src/mutex_unix.c:223` (`(void)SQLITE_MISUSE_BKPT;` evaluated purely
    for its logging side effect).
  - C btree: `src/btree.c:2430-2432` (page number beyond page count), `src/btree.c:5533-5537`
    (`SQLITE_CORRUPT_PGNO(newPgno)`), `src/dbstat.c:672-674`; btree.c alone has 47
    `SQLITE_CORRUPT_BKPT`, 74 `SQLITE_CORRUPT_PAGE`, 15 `SQLITE_CORRUPT_PGNO` (rg -c).
  - D pager: `src/pcache.c:367`, `src/wal.c:1373` (hash-collision overflow is corruption),
    `src/pager.c:5642` (page 0), `src/os_unix.c:5060` (CANTOPEN passed to `unixLogError`),
    `src/memjournal.c:232`.
  - E vdbe: `src/vdbeaux.c:3918`, `src/vdbemem.c:282`, `src/vdbemem.c:1527`, `src/vdbeapi.c:114`.
  - G/H: `src/where.c:2667`, `src/build.c:2313`, `src/build.c:4563`.
  - Count: 549 `_BKPT`/`CORRUPT_PAGE(`/`CORRUPT_PGNO(` uses in 47 files under src/ (rg).
  - Exceptions seen: bare `return SQLITE_NOMEM;` remains at `src/main.c:4004`, `src/memdb.c:578`,
    `src/memdb.c:585`, `src/os_kv.c:993`, `src/vdbeaux.c:183` (after `sqlite3OomFault`), and 11 in
    json.c; about 30 such bare returns outside the test files in total, against 549 macro uses.
- **Check:** `rg 'return SQLITE_(CORRUPT|MISUSE|CANTOPEN|NOMEM);'` over the core sources. Each hit
  must be either a re-raise of a code already produced elsewhere, or a copy into an outer context
  (as at `src/malloc.c:848`, which sets outer parses to plain `SQLITE_NOMEM` after the inner one got
  `SQLITE_NOMEM_BKPT` at `src/malloc.c:845`). A new detection site (a failed allocation, a format
  check on file bytes, a misuse test) returning the bare constant is a violation; so is re-wrapping
  an rc that was received rather than detected. Choose the most specific corrupt form that has a page
  available.
- **Applies when:** errors are integer codes, the software runs where no debugger can be attached,
  and a given code has many possible origins.
- **Don't apply when:** errors are exceptions that already carry a stack trace.
- **Strength:** core
- **Basis:** both (`src/sqliteInt.h:4819-4825`, `src/main.c:4047-4056`)
- **Transfer:** C-family

### SQLITE-ERR-002: Build each extended result code as `primary | (n<<8)`, so that `rc & 0xff` is always a valid primary code; compare with the mask wherever an extended code may arrive, and assert at API exits that the code fits the connection's error mask.

- **Rationale:** old callers that know only the primary codes keep working while new callers get
  detail; "is this any kind of BUSY/IOERR/CONSTRAINT" is one mask-and-compare; and asserting against
  `db->errMask` catches an extended code leaking to a caller who did not enable extended codes.
- **Evidence:**
  - `src/sqlite.h.in:501-508`: `SQLITE_ERROR_MISSING_COLLSEQ (SQLITE_ERROR | (1<<8))`,
    `SQLITE_IOERR_SHORT_READ (SQLITE_IOERR | (2<<8))` and the rest of the family.
  - A api: `src/table.c:149` (`(rc&0xff)==SQLITE_ABORT`), `src/complete.c:406` (`return rc & 0xff`),
    `src/loadext.c:851` (`assert( (rc&0xff)==rc )`), `src/legacy.c:138` and `src/prepare.c:950`
    (`assert( (rc&db->errMask)==rc )`).
  - E vdbe: `src/vdbeaux.c:3791` (`assert( (rc & p->db->errMask)==rc )`), `src/vdbe.c:9737`,
    `src/vdbeapi.c:917`.
  - D pager: `src/pager.c:2014` (`(pPager->errCode & 0xff)==SQLITE_IOERR`), `src/wal.c:825`,
    `src/os_unix.c:2730`.
  - C btree: `src/backup.c:230` (`int prc = (rc & 0xff);`).
  - H schema: `src/vtab.c:938` (`assert( (rc&0xff)==rc )`), `src/build.c:5627`.
- **Check:** new codes are defined as an existing primary OR a shifted subcode. A comparison
  against a primary code on a path where an extended code can arrive masks with `0xff`. A violation
  is a new code with a fresh low byte, or `rc==SQLITE_IOERR` (unmasked) where `SQLITE_IOERR_*` can
  occur.
- **Applies when:** an error-code namespace must grow without breaking callers that switch on the
  original codes.
- **Don't apply when:** errors are typed exceptions or enums matched exhaustively.
- **Strength:** core (masking and mask asserts verified in A, C, D, E, H)
- **Basis:** both (the subcode layout is documented in `src/sqlite.h.in` around the definitions;
  the masking is practised)
- **Transfer:** any language

### SQLITE-ERR-003: Make out-of-memory sticky per connection: record it with `sqlite3OomFault(db)`, which sets `db->mallocFailed` so every later allocation on that connection fails too; let intermediate code run on safely with NULLs, test the flag at phase boundaries, and turn it into `SQLITE_NOMEM` once at the API exit.

- **Rationale:** allocation can fail in thousands of places; checking and unwinding at each one
  would be error-prone and untestable. Because allocation keeps failing once it has failed, a
  success later in a sequence proves the earlier ones succeeded, so deep code can check only the
  last allocation or only the flag, and the API exit reports the failure once. A later success can
  never hide an earlier failure.
- **Evidence:**
  - `src/malloc.c:627-639`: "once malloc starts failing, it fails consistently until mallocFailed is
    reset. This is an important assumption", with the `a`/`b` example.
  - `src/malloc.c:822-834`: `sqlite3OomFault` always returns NULL so `return sqlite3OomFault(db);`
    is the whole error path.
  - `src/malloc.c:883-906`: `sqlite3ApiExit` turns a set flag into `SQLITE_NOMEM` on the way out.
  - A api: `src/callback.c:133-137` (hash-insert failure calls `sqlite3OomFault`),
    `src/legacy.c:92`, `src/prepare.c:176`, `src/main.c:2138`.
  - B util: `src/printf.c:1500-1502` (accumulator OOM raised to the connection), `src/utf.c:511-515`
    ("db->mallocFailed distinguishes the two cases").
  - E vdbe: `src/vdbe.c:9712-9714` (at abort, `mallocFailed` becomes `SQLITE_NOMEM_BKPT`),
    `src/vdbeaux.c:2795-2798` (counts zeroed after a failed allocation), `src/vdbeaux.c:3434-3435`,
    `src/vdbeapi.c:1452-1466` (`columnMallocFailure` runs `sqlite3ApiExit` after `sqlite3_column_*`),
    `src/vdbeblob.c:358`.
  - F parse: `src/tokenize.c:633-635`, `src/parse.y:593-594`, `src/expr.c:200-201` (OOM "recorded in
    pParse->db and the pExpr parameter is returned unchanged"), `src/expr.c:1360-1366` (`assert(
    db->mallocFailed )` where a NULL argument is accepted).
  - G planner: `src/whereexpr.c:44-47` (comment states the convention), `src/whereexpr.c:795`,
    `src/where.c:7122-7125`, `src/select.c:8410`, `src/select.c:8677`, `src/select.c:8986`.
  - H schema: `src/build.c:3094-3098`, `src/trigger.c:439-441`, `src/vtab.c:68-73`,
    `src/vtab.c:524-528` (a hash insert that hands back the element just inserted means OOM, so
    `sqlite3OomFault`), `src/fkey.c:1579-1582` (one flag check after building a trigger from many
    allocations).
  - Stated: `AGENTS.md:238-240` ("Many routines also set db->mallocFailed on OOM, allowing deferred
    error checking").
- **Check:** every allocation failure on a connection either goes through a `sqlite3Db*` allocator
  (which calls `sqlite3OomFault`) or calls it directly; code that accepts a NULL only OOM can
  produce asserts `db->mallocFailed`; results are not dereferenced before either a NULL test or a
  phase-level flag test; every `sqlite3HashInsert` of a new element treats a return equal to the
  inserted pointer as OOM; public entry points that may allocate pass their rc through
  `sqlite3ApiExit`. Violations: an OOM path that returns a generic error without setting the flag,
  a swallowed NULL with no flag set, or a fresh allocation dereferenced before any check.
- **Applies when:** a library must survive OOM, builds many small objects through deep call chains,
  and is tested by fault injection.
- **Don't apply when:** the runtime aborts or raises on allocation failure, or callers need to know
  exactly which allocation failed.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-ERR-004: Keep the error code and message on the connection, leave them describing the outcome of the latest top-level call (cleared on success), and hand the caller message strings only as `sqlite3_malloc` copies that the caller frees with `sqlite3_free`.

- **Rationale:** `sqlite3_errcode`/`sqlite3_errmsg` always describe the latest call, and ownership
  across the boundary is uniform: anything that comes out through a `char **pzErrMsg` is freed with
  `sqlite3_free`. Stage-local errors (on the Parse or the Vdbe) are transferred to the connection at
  the end of the stage.
- **Evidence:**
  - `src/legacy.c:47`: `sqlite3_exec` clears the connection error with `sqlite3Error(db, SQLITE_OK)`
    at entry; `src/legacy.c:129`: the message is copied out with `sqlite3DbStrDup(0, ...)` (a
    connection-less, so `sqlite3_malloc`, allocation).
  - `src/prepare.c:870-881`: at the end of prepare, the Parse's message moves to the connection with
    `sqlite3ErrorWithMsg`, or `sqlite3ErrorClear(db)` on success.
  - `src/notify.c:190`: `sqlite3ErrorWithMsg(db, rc, (rc?"database is deadlocked":0))`.
  - `src/loadext.c:953-954`: auto-extension failure recorded on the connection.
  - `src/vdbeaux.c:3643-3659`: `sqlite3VdbeTransferError` moves the statement's error into
    `db->pErr`/`db->errCode`.
  - `src/sqlite.h.in:386-393` (`sqlite3_exec`) and `src/sqlite.h.in:7719-7723`
    (`sqlite3_load_extension`): messages through the out parameter are from `sqlite3_malloc` and
    the caller frees them with `sqlite3_free`; `src/sqlite.h.in:8176-8180`: the same contract for
    a virtual table's `zErrMsg`.
  - Exception: the internal `sqlite3LoadExtension` comment at `src/loadext.c:561-563` says to free
    with `sqlite3DbFree(db, )`; that is an internal function, not the public boundary.
- **Check:** each public entry point either clears or overwrites the connection error state on
  every path. Messages passed out through a parameter come from the library allocator and are
  documented as caller-freed with `sqlite3_free`. Returning a pointer into internal storage through
  an out parameter, or leaving an earlier call's error in place after a success, is a violation.
- **Applies when:** a handle-based C API reports errors to callers in many languages.
- **Don't apply when:** errors are returned as values or exceptions that carry their own message.
- **Strength:** local (verified in A and E only)
- **Basis:** both (stated in `src/sqlite.h.in` for the ownership; the clearing is practised)
- **Transfer:** any language

### SQLITE-ERR-005: Record SQL compile-time errors on the Parse object with `sqlite3ErrorMsg()` (which increments `pParse->nErr`) and carry on; later stages and statement entry points test `pParse->nErr` and return or jump to cleanup instead of passing codes up every frame.

- **Rationale:** tokenizer, parser, resolver and code generator share one context and are deeply
  recursive. One sticky error slot means intermediate layers need no error plumbing, the first
  message is kept, the remaining work winds down harmlessly, and routines that need a valid tree
  refuse to run once an error is recorded.
- **Evidence:**
  - `src/util.c:248-257`: the `sqlite3ErrorMsg` header comment states the convention (use during
    compilation; prepare copies the message to the connection at the end).
  - F parse: `src/tokenize.c:711` ("unrecognized token"), `src/expr.c:512` (`if( pParse->nErr )
    return 0;`), `src/expr.c:3144` ("The sequel depends on a valid AST"), `src/expr.c:862-872`
    (height check records a message; the returned `SQLITE_ERROR` is only a hint),
    `src/resolve.c:1730-1732`, `src/resolve.c:2055` (`return WRC_Abort`).
  - G planner: `src/where.c:7101-7104` ("at most %d tables in a join", `return 0`),
    `src/whereexpr.c:2025-2026`, `src/window.c:1293-1294`, `src/select.c:8315-8317`,
    `src/select.c:8405` (`if( pParse->nErr ) goto select_end`).
  - H schema: `src/build.c:4125-4128`, `src/insert.c:966-969`, `src/update.c:368-371`,
    `src/delete.c:334-337` (each statement entry: `if( pParse->nErr ) goto ..._cleanup;` then
    `assert( db->mallocFailed==0 );`), `src/alter.c:398-399`, `src/fkey.c:789`,
    `src/build.c:1146` (`sqlite3ErrorMsg(pParse, "")` where another routine supplies the text).
- **Check:** compile-phase helpers report failure through the Parse (`sqlite3ErrorMsg` or
  `pParse->rc`) and return void, 0, NULL or a boolean; top-level statement functions test
  `pParse->nErr` before emitting code; routines that depend on a valid tree test it first. A
  violation is a helper that prints its own message, returns a fresh code its callers then ignore,
  clears an error already recorded, or runs analysis on a tree known to be broken.
- **Applies when:** a multi-pass compiler or code generator shares one context object across many
  recursive calls, and one error abandons the whole compile.
- **Don't apply when:** failures must be handled where they occur (runtime I/O), or stages are
  independent libraries with their own error contracts.
- **Strength:** core
- **Basis:** both (`src/util.c:248-257`)
- **Transfer:** any language

### SQLITE-ERR-006: Make errors in stateful objects sticky: the first recorded error makes later operations no-ops, or redirects the object's entry points to an error state until it is reset, so the first error is the one reported.

- **Rationale:** long sequences of fallible steps (page edits during balance, string appends) can be
  written straight-line with one check at the end, and an object that outlives the failing call
  (a pager whose cache may no longer match the file, a tripped cursor, a backup) cannot be silently
  used against inconsistent state or have its error overwritten by a later success.
- **Evidence:**
  - B util: `src/printf.c:142-149` (`sqlite3StrAccumSetError` sets `accError` and frees the
    buffer), `src/printf.c:178` and `src/printf.c:1232-1236` (once `accError` is set, functions
    return at once).
  - C btree: `src/btree.c:1094`, `src/btree.c:1611`, `src/btree.c:7338` (`ptrmapPut`,
    `ptrmapPutOvflPtr`, `dropCell` begin `if( *pRC ) return;`), `src/btree.c:8237`
    (`copyNodeContent` acts only if `*pRC==SQLITE_OK`), `src/btree.c:4524-4530` with
    `src/btreeInt.h:536-537` (a tripped cursor goes to `CURSOR_FAULT`, error code stored in
    `skipNext`, documented), `src/backup.c:342-343` and `src/backup.c:705` (`p->rc` holds the
    error, later steps skip work when it is fatal), `src/btree.c:10757-10761` (integrity-check OOM
    sets `mxErr=0` to stop).
  - D pager: `src/pager.c:2008-2022` (`pager_error` stores IOERR/FULL in `errCode`, sets
    `eState = PAGER_ERROR`, calls `setGetterMethod`), `src/pager.c:1045-1047` (`xGet` becomes
    `getPageError`), `src/pager.c:6333-6334` (`sqlite3PagerWrite` returns `errCode`),
    `src/pager.c:5933`, `src/pager.c:6571` (`NEVER(pPager->errCode)` guards), `src/pager.c:134-157`
    (documented state diagram with ERROR).
- **Check:** a void helper that can fail takes `int *pRC` and returns at once when it is nonzero;
  an object that lives across calls keeps a stored rc or fault state that every entry point tests
  first; an accumulator's append functions test its error field first. A violation is a helper that
  overwrites `*pRC` with `SQLITE_OK`, keeps working after an earlier failure, or an I/O object that
  logs a failed write and lets the next call run against possibly stale cached state. Steps that
  must run regardless (releasing references) are exempt.
- **Applies when:** many fallible steps would otherwise each need a check, or an object outlives the
  call that failed and a partial failure can desynchronise it.
- **Don't apply when:** each step's failure needs separate handling, or operations are stateless
  and independent.
- **Strength:** core
- **Basis:** both (`src/btreeInt.h:536-537`, `src/btree.c:4484-4488`, `src/pager.c:134-157`)
- **Transfer:** any language

### SQLITE-ERR-007: Bracket allocations whose failure is recoverable, or that happen during error recovery, with `sqlite3BeginBenignMalloc()`/`sqlite3EndBenignMalloc()`, so the fault-injection harness counts those failures separately and does not demand an error from them.

- **Rationale:** OOM tests fail the Nth allocation and check that an error reaches the caller. Some
  failures are absorbed by design (a skipped hash resize, a missing bulk page buffer, a rollback
  attempted during cleanup); the bracket tells the harness so, and documents that the caller ignores
  the failure on purpose.
- **Evidence:**
  - `src/fault.c:13-24`: defines benign failures, with the hash-resize example.
  - `src/fault.c:74-85`: the calls forward to hooks only a harness installs.
  - `src/sqliteInt.h:5967-5978`: they compile to nothing under `SQLITE_UNTESTABLE`.
  - B util: `src/hash.c:132-134` (rehash allocation).
  - D pager: `src/pager.c:2263-2265` (rollback during unlock), `src/pager.c:5697` (bitvec set),
    `src/pcache1.c:331-342` (bulk allocation), `src/pcache1.c:478-480`, `src/pcache1.c:579-581`
    (hash resize when a table already exists), `src/wal.c:2492`, `src/wal.c:2650` (delete on close),
    `src/os_win.c:1455` (message conversion).
  - A api: `src/main.c:826-828` (lookaside buffer).
  - E vdbe: `src/vdbe.c:971` (debug listing output).
  - C btree: `src/btree.c:146-151` (debug message in `corruptPageError`).
  - I test: `src/test_malloc.c:78-80` and `src/test_malloc.c:167-172` (the simulator counts
    `nBenign` while `isBenignMode>0`), `src/test_malloc.c:197-199` (hooks installed with
    `SQLITE_TESTCTRL_BENIGN_MALLOC_HOOKS`), `test/malloc_common.tcl:300-311`
    (`faultsim_test_result_int_strict` subtracts benign failures before requiring an error).
  - Count: the calls appear in 15 files under src/ (rg -l).
- **Check:** where code tolerates a NULL from an allocator (or an error from a call that allocates)
  and carries on, the call sits inside a benign bracket. A violation is a tolerated failure with no
  bracket, or a bracket around an allocation whose failure is propagated or changes results.
- **Applies when:** a fault harness asserts that every allocation failure surfaces as an error.
- **Don't apply when:** there is no allocation-failure testing; the markers are then noise.
- **Strength:** core
- **Basis:** both (`src/fault.c:13-24`)
- **Transfer:** C-family

### SQLITE-ERR-008: When an optional resource, or a limit only an optimisation needs, is unavailable, fall back to a slower correct path or quietly decline the optimisation; raise an error naming the limit only when correctness depends on it.

- **Rationale:** threads, bigger hash tables, bulk buffers, memory maps and plan-search effort only
  make things faster. Treating their failure as fatal turns harmless resource pressure or an
  unusually large query into a user-visible error; a legal query should still run.
- **Evidence:**
  - B util: `src/threads.c:74-82` (if `pthread_create` fails, the task runs inline:
    `p->pOut = xTask(pIn)`), `src/threads.c:163-176` (Win32 does the same),
    `src/threads.c:20-23` ("Nothing in SQLite requires multiple threads"), `src/hash.c:124-136`
    (failed rehash is "a performance hit but it is not a fatal error").
  - D pager: `src/os_unix.c:5664-5672` (a failed `mmap()` sets `mmapSizeMax = 0` and falls back
    to xRead/xWrite), `src/pcache1.c:331-343` (bulk allocation failure just leaves no bulk pages).
  - G planner: `src/where.c:7089-7095` (an ORDER BY of BMS or more terms sets `pOrderBy = 0`,
    "cannot be optimized"), contrasted with `src/where.c:7101-7104` ("at most %d tables in a join",
    a hard error because planning is impossible); `src/select.c:4766` (`if( pParse->nSelect>500 )
    return 0;` declines flattening); `src/whereexpr.c:1618` (vector-IN split skipped above
    `UMXV(pTerm->nChild)`); `src/whereInt.h:457-462` with `src/where.c:2931-2937` (planner search
    budget `SQLITE_QUERY_PLANNER_LIMIT`; when exhausted the search returns `SQLITE_DONE` and keeps
    the best plan found); `src/wherecode.c:3060-3067` ("too many RIGHT JOINs", a hard limit with a
    comment explaining it).
- **Check:** for each tolerated resource failure, a fallback exists and produces the same result.
  For each size limit, decide whether exceeding it threatens correctness (error whose message names
  the limit) or only performance (fall back silently). A violation is a hard error for a failed
  optimisation-only resource, or a crash, assert or silent truncation on oversized input.
- **Applies when:** a resource or fixed-width internal representation serves only performance
  (threads, caches, mmap, bitmasks, search budgets).
- **Don't apply when:** the resource is needed for correctness or durability.
- **Strength:** core
- **Basis:** both (`src/hash.c:124-126`, `src/threads.c:20-23`, `src/os_unix.c:5669-5671`)
- **Transfer:** any language

### SQLITE-ERR-009: Send low-level failures and unusual events whose detail callers cannot see to `sqlite3_log()` with a specific code; OS-call failures go through a logging macro that records the source line, errno, the syscall name and the path.

- **Rationale:** an allocator can only return NULL, a misuse check only a code, and the VFS maps
  many OS failures to one `SQLITE_IOERR_*`. The log keeps the detail (size, kind of misuse, errno,
  path, line) for whoever reads it, and notices (a recovered journal, a refused fd) show up in
  production without changing behaviour.
- **Evidence:**
  - B util: `src/mem1.c:133-135`, `src/mem1.c:147-148` (failed malloc logged with size),
    `src/mem5.c:250-251`, `src/util.c:1912-1917` with `src/util.c:1942-1943`, `src/util.c:1956-1957`
    (misuse of a connection pointer), `src/mutex.c:166-168` ("illegal multi-threaded access").
    The allocator and misuse sites put `testcase( sqlite3GlobalConfig.xLog!=0 )` beside the call so
    tests run them with and without a logger.
  - D pager: `src/os_unix.c:1369-1385` (`unixLogError(a,b,c)` expands to
    `unixLogErrorAtLine(...,__LINE__)`, documented; uses at `src/os_unix.c:5060`,
    `src/os_unix.c:5204`, `src/os_unix.c:4923`), `src/os_win.c:1473-1487` (`winLogError`, same
    design; 33 lines call it), `src/pager.c:3074` (`SQLITE_NOTICE_RECOVER_ROLLBACK`),
    `src/wal.c:1641` (`SQLITE_NOTICE_RECOVER_WAL`), `src/wal.c:2498-2499` ("cannot limit WAL
    size"), `src/os_unix.c:854-855` (`SQLITE_WARNING` when `open()` returns an fd below 3).
  - E vdbe: `src/vdbeapi.c:48`, `src/vdbeapi.c:56` (misuse with a finalized/NULL statement),
    `src/vdbe.c:890-891` ("statement aborts at %d").
  - A api: `src/main.c:4058-4061` (every `_BKPT` error logs its line, see SQLITE-ERR-001).
  - G planner: `src/where.c:1124` (`SQLITE_WARNING_AUTOINDEX`).
- **Check:** every place that turns an `errno`/`GetLastError` into an SQLite code passes through the
  logging helper; allocation-failure and misuse paths in drivers log with the matching code. A
  violation is `return SQLITE_IOERR_xxx` straight after a failed syscall with no log call, or a
  driver that returns NULL silently.
- **Applies when:** the library runs inside other people's applications, so the caller sees only a
  coarse code.
- **Don't apply when:** the library must produce no side output, or errors carry rich context
  objects to the caller.
- **Strength:** core
- **Basis:** both (`src/os_unix.c:1369-1384`, `src/os_win.c:1473-1486`)
- **Transfer:** any language

### SQLITE-ERR-010: When a VFS read runs past end of file, zero-fill the unread part of the buffer and return `SQLITE_IOERR_SHORT_READ`; callers for whom a short file is normal convert that code back to `SQLITE_OK` explicitly.

- **Rationale:** a database or journal can legitimately be shorter than the region asked for. A
  distinct code lets each caller decide whether that is normal, and zero-filling means the caller
  never sees uninitialised bytes. The VFS contract states it.
- **Evidence:**
  - `src/sqlite.h.in:848-851`: "If xRead() returns SQLITE_IOERR_SHORT_READ it must also fill in the
    unread portions of the buffer with zeros."
  - `src/os_unix.c:3595-3597` and `src/os_win.c:1883-1888`: "Unread parts of the buffer must be
    zero-filled", then SHORT_READ.
  - `src/memdb.c:260-264`, `src/os_kv.c:633-638` (journal), `src/os_kv.c:695-697` (database).
  - `src/pager.c:3121-3122`, `src/pager.c:3994-3995`, `src/pager.c:5290-5291`:
    `if( rc==SQLITE_IOERR_SHORT_READ ){ rc = SQLITE_OK; }`.
  - Exception: `src/memjournal.c:98-99` returns SHORT_READ without zero-filling.
- **Check:** every `xRead` implementation's past-EOF path zero-fills and returns SHORT_READ; every
  caller either converts SHORT_READ deliberately or treats it as an error, never ignores it.
- **Applies when:** a storage abstraction serves files that grow and shrink and callers read
  fixed-size records.
- **Don't apply when:** the read API returns a byte count the caller must check anyway.
- **Strength:** local
- **Basis:** both (`src/sqlite.h.in:848-851`)
- **Transfer:** any language

### SQLITE-ERR-011: In diagnostic and analysis paths (integrity check, dbstat), report corruption as data and continue rather than abort the operation.

- **Rationale:** tools that exist to inspect damaged files must keep going past the first bad page,
  or they cannot describe the damage.
- **Evidence:**
  - `src/dbstat.c:518-521`: the `statPageIsCorrupt` label clears the page's cells and returns
    `SQLITE_OK`.
  - `src/dbstat.c:716-717`: such a page is reported with `pagetype` "corrupted".
  - `src/btree.c:10794-10812`: `checkAppendMsg` counts the error, appends the message and returns,
    until the `mxErr` budget is used up.
  - `src/dbpage.c:308-311`: the pending-byte page, which would raise SQLITE_CORRUPT if fetched, is
    returned as a zeroblob.
- **Check:** in a diagnostic routine, a malformed structure produces a message or marker and moves
  on. A violation is an analysis function that returns `SQLITE_CORRUPT` for one bad page while the
  rest is still readable.
- **Applies when:** the code's purpose is to describe or salvage possibly damaged input.
- **Don't apply when:** the operation writes, or would act on the bad data; there SQLITE-ERR-001
  applies.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## MEM: Memory and ownership

### SQLITE-MEM-001: Allocate only through the library's allocator family (`sqlite3DbMalloc*`/`sqlite3DbFree` for connection-owned memory, `sqlite3Malloc*` for global memory, `sqlite3_malloc64`/`sqlite3_free` for memory that crosses the API), confine raw `malloc`/`realloc`/`free` to the allocator driver files, and free each block with the routine that matches its allocator, which debug builds tag and check.

- **Rationale:** heap statistics, the heap limit, per-connection lookaside, the debug allocator,
  embedder-supplied allocators and fault injection all work only if every allocation goes through
  one door. The `Db` variants use lookaside and set `mallocFailed`; the public variants are the only
  ones a caller may free. Lookaside, per-connection and global blocks look identical as pointers,
  so freeing one with the wrong routine corrupts a free list silently; the debug allocator tags each
  block with its type and asserts the tag on free.
- **Evidence:**
  - Stated: `AGENTS.md:230-235` ("memory is allocated using `sqlite3Malloc()` and its relatives ...
    never raw `malloc()` ... Never release memory from one allocator using the other's free
    routine").
  - B util: `src/mem1.c:76-78` (`SQLITE_MALLOC`/`SQLITE_FREE`/`SQLITE_REALLOC` macros) and
    `src/mem2.c:255`, `src/mem2.c:330`, the only raw calls; `src/malloc.c:280` (everything reaches
    the driver through `sqlite3GlobalConfig.m.xMalloc`).
  - Search: over the 96 non-test, non-driver source files in src/ (excluding test*, mem[0-9]*.c,
    tclsqlite.c, shell*), every `malloc(`/`realloc(`/`calloc(`/`free(`/`strdup(` hit is inside a
    comment or a Lemon directive (`src/parse.y:27-28`); no raw calls.
  - B util, type tags: `src/malloc.c:395-398` (`sqlite3_free` asserts `MEMTYPE_HEAP` and no other
    type), `src/malloc.c:456-459` (`sqlite3DbFreeNN` checks LOOKASIDE|HEAP and retags),
    `src/malloc.c:617-618` (type set at allocation), `src/mem2.c:378-432`
    (`sqlite3MemdebugSetType`/`HasType`/`NoType`, "designed for use within an assert()"),
    `src/sqliteInt.h:6059-6093` (the `MEMTYPE_*` scheme explained).
  - A api: `src/legacy.c:75` with `src/legacy.c:125` (`sqlite3DbMallocRaw` paired with
    `sqlite3DbFree`), `src/table.c:140` with `src/table.c:194` (`sqlite3_malloc64`/`sqlite3_free`
    for a result handed to the caller), `src/loadext.c:709` with `src/loadext.c:759`.
  - E vdbe: `src/vdbeaux.c:2782` (`sqlite3DbMallocRawNN`), `src/vdbemem.c:276`,
    `src/vdbeapi.c:1317`, `src/vdbesort.c:1348`.
  - D pager: the VFS and journal files mostly call the public `sqlite3_malloc64`/`sqlite3_free`
    (`src/os_unix.c:1596`, `src/os_unix.c:4981`, `src/memjournal.c:230`, `src/os_kv.c:542`), still
    inside the family; this is a layer choice, not a violation.
- **Check:** grep for `malloc(`, `calloc(`, `realloc(`, `free(` and `strdup(` outside the driver
  files; any non-comment hit in core code is a violation. Trace allocation/free pairs: a block from
  `sqlite3DbMallocRaw(db, ...)` freed with `sqlite3_free`, a `sqlite3_malloc` block freed with
  `sqlite3DbFree`, or a `sqlite3DbMalloc*` pointer handed to a caller who will `sqlite3_free` it, is
  a violation.
- **Applies when:** the project needs heap accounting, limits, fault injection, arenas or an
  embedder-supplied allocator, or has more than one allocator handing out plain pointers.
- **Don't apply when:** a small tool where the system allocator is fine, or the type system already
  ties memory to its owner.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MEM-002: Allocate an object and its variable-length parts (name string, side arrays, trailing sub-structs, file handles) as one block sized with `offsetof`-based `SZ_*` macros or `sizeof(*p)+n` (rounding pieces with `ROUND8`), point into the tail, and free it with one call.

- **Rationale:** one allocation means one failure point, one free that cannot be half done, no
  partial-construction leaks, fewer OOM paths to test and better locality. `SZ_*` macros keep
  flexible-array sizing right across compilers; `ROUND8` keeps each piece 8-byte aligned.
- **Evidence:**
  - A api: `src/callback.c:117-120` (three `CollSeq` plus the name in one block,
    `zName = (char*)&pColl[3]`), `src/callback.c:466-469` (`pBest->zName = &pBest[1]`),
    `src/main.c:4000` (`sqlite3_malloc64( SZ_DBCLIENTDATA(n+1) )`), `src/sqliteInt.h:825-829`
    (`FLEXARRAY`), `src/sqliteInt.h:2777` (`SZ_KEYINFO`), `src/sqliteInt.h:3526` (`SZ_SRCLIST`).
  - C btree: `src/backup.c:179-184` (`sqlite3_backup` plus `zDestDb`), `src/dbstat.c:184-196`
    (`StatTable` plus `zDb`).
  - D pager: `src/pager.c:4908-4972` (comment lists the layout: Pager, PCache, three file handles,
    names; the size sums `ROUND8(...)` pieces; `EIGHT_BYTE_ALIGNMENT` asserted at 4967),
    `src/os_unix.c:5013-5019` (`unixShmNode` plus file name), `src/memdb.c:575` with
    `src/memdb.c:592`, `src/pcache1.c:802-806` (PCache1 plus an optional PGroup),
    `src/pcache1.c:485-488` (page buffer, PgHdr1 and extra space, alignment asserted),
    `src/wal.c:1747` (`sizeof(Wal) + pVfs->szOsFile`).
  - H schema: `src/update.c:454-459` (`aXRef`, `aRegIdx`, `aToOpen` from one allocation) with
    `src/update.c:1195` (`sqlite3DbFree(db, aXRef); /* Also frees aRegIdx[] and aToOpen[] */`),
    `src/vtab.c:54-61` (Module plus name), `src/vtab.c:1247-1254`, `src/fkey.c:1550-1555`
    (Trigger plus its single TriggerStep).
- **Check:** a struct with a trailing variable part is sized by an `SZ_` macro or explicit
  `sizeof(*p)+n`, never `sizeof(struct)+n` on a struct with a fixed dummy array; a single free of a
  carved block that also releases other named arrays says so in a comment. A violation is a
  separate allocation (and separate failure path) for a name or side array whose lifetime equals
  its owner's, or separate frees of carved parts.
- **Applies when:** the parts' sizes are known at creation and their lifetimes equal the owner's.
- **Don't apply when:** a part is resized or freed independently, or outlives the owner.
- **Strength:** core
- **Basis:** both (`src/pager.c:4908-4950` layout comment; otherwise practised)
- **Transfer:** C-family

### SQLITE-MEM-003: Reset, clear or bulk-copy a struct by its prefix (or suffix) up to a named marker field, `memset(p,0,offsetof(T,field))` or an `offsetof`-based `*_SZ` macro, with the boundary commented in the struct; keep reusable buffers across resets.

- **Rationale:** cursors, statements, parse contexts and planner loops are created and reset often
  and carry large fields that are always written before being read, or owned arrays that must not
  be copied. Clearing or copying a declared block is cheap, and the comment at the boundary makes
  anyone adding a field decide which side it belongs on.
- **Evidence:**
  - C btree: `src/btreeInt.h:544-547` ("All fields above are zeroed when the cursor is allocated",
    `#define BTCURSOR_FIRST_UNINIT pBt`) with `src/btree.c:4876-4877`
    (`memset(p, 0, offsetof(BtCursor, BTCURSOR_FIRST_UNINIT))`); `src/btree.c:8390-8391`
    (CellArray partial memset guarded by an `offsetof` assert); `src/dbstat.c:334-340`
    (`statClearPage` clears the struct but keeps its `aPg` buffer).
  - E vdbe: `src/vdbe.c:311` (`memset(pCx, 0, offsetof(VdbeCursor,pAltCursor))`) with
    `src/vdbeInt.h:112-114` ("only the fields above are zeroed"); `src/vdbeaux.c:30` with
    `src/vdbeInt.h:497-498`; `src/vdbeInt.h:270` (`MEMCELLSIZE offsetof(Mem,db)`) used for copies
    at `src/vdbemem.c:1238`.
  - G planner: `src/whereInt.h:165-166` ("whereLoopXfer() copies fields above",
    `WHERE_LOOP_XFER_SZ offsetof(WhereLoop,nLSlot)`) with `src/where.c:2683-2686`;
    `src/where.c:7141-7142`; `src/whereexpr.c:89-90`.
  - A api: `src/sqliteInt.h:4055-4060` and `src/sqliteInt.h:4085-4090` (Parse boundary comments)
    with `src/sqliteInt.h:4133-4137` (`PARSE_HDR`/`PARSE_TAIL` macros) and `src/prepare.c:708-709`.
  - H schema: `src/build.c:326-332` (nested parse saves, zeroes and restores `PARSE_TAIL`).
  - D pager: `src/pcache.c:510` (`memset(&pPgHdr->pDirty, 0, sizeof(PgHdr) - offsetof(PgHdr,pDirty))`).
- **Check:** every partial `memset`/`memcpy` of a struct uses `offsetof` against a named field or
  macro, and the struct carries a boundary comment at that field. A violation is a partial memset
  with a literal byte count, an `offsetof` range with no boundary comment, or a field added on the
  wrong side.
- **Applies when:** hot objects mix must-clear (or must-copy) fields with set-later or owned fields.
- **Don't apply when:** the object is cold (clear the whole thing), fields may be read before
  written, or the language does not guarantee field layout.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### SQLITE-MEM-004: After allocating, ask the allocator for the block's real size (`sqlite3MallocSize`/`sqlite3DbMallocSize`) and use all of it as capacity, rather than assuming the block is exactly the size requested.

- **Rationale:** the allocators round up (to 8 bytes, a power of two, a lookaside slot). Using the
  slack saves later reallocations and fills pools at no cost.
- **Evidence:**
  - B util: `src/hash.c:124-131` with `src/hash.c:139` (table size recomputed from
    `sqlite3MallocSize(new_ht)`; the comment explains why `MallocZero` is avoided),
    `src/rowset.c:133-140` (space after the struct becomes the initial entry pool),
    `src/printf.c:1264` and `src/printf.c:881` (`nAlloc = sqlite3DbMallocSize(...)`),
    `src/utf.c:407`.
  - E vdbe: `src/vdbeaux.c:190-191` (`szOpAlloc = sqlite3DbMallocSize(...)`, op capacity derived
    from it), `src/vdbemem.c:284`, `src/vdbesort.c:1928`.
  - D pager: `src/pcache1.c:344` (number of bulk pages from `sqlite3MallocSize(zBulk)`).
  - A api: `src/main.c:829` (lookaside size taken from `sqlite3MallocSize(pStart)`).
  - C btree: `src/btree.c:5250` (overflow-page cache capacity tested against
    `sqlite3MallocSize`).
- **Check:** code that grows a buffer or pool records the size the allocator reports, not the size
  requested. A capacity set from the request when a size query exists is a missed opportunity (not
  a correctness violation).
- **Applies when:** the allocator can report usable size and buffers grow.
- **Don't apply when:** there is no size query, or exact sizes matter (no use past the requested
  size, for example under strict sanitizers).
- **Strength:** core (verified in A, B, C, D, E)
- **Basis:** both (`src/hash.c:124-131`)
- **Transfer:** C-family

### SQLITE-MEM-005: Layer allocation with a written contract: the wrapper handles zero sizes, NULL pointers, size limits and statistics, so each driver may assert `n>0` and `p!=0` instead of branching on them.

- **Rationale:** each driver (system, debug, memsys3, memsys5 or one an embedder supplies) stays
  simple and fast; the edge cases are handled once.
- **Evidence:**
  - `src/mem1.c:124-126`: "we are guaranteed that nByte>0 because cases of nByte<=0 will be
    intercepted and dealt with by higher level routines"; `src/mem1.c:158-160`,
    `src/mem1.c:194-198`: the same for free and realloc.
  - `src/mem3.c:501`: `assert( nBytes>0 ); /* malloc.c filters out 0 byte requests */`.
  - `src/mem5.c:369-370`, `src/mem5.c:382-390`: "The outer layer memory allocator prevents this
    routine from being called with pPrior==0".
  - `src/malloc.c:302` (zero and oversized requests filtered), `src/malloc.c:512-521` (realloc of
    NULL becomes malloc, size 0 becomes free, oversized returns 0).
- **Check:** driver functions contain asserts for the contract and no defensive branches for it;
  the wrapper contains the matching filters. A driver branching on `n==0`, or a wrapper passing 0
  through, breaks the contract.
- **Applies when:** one front end sits over several interchangeable backends.
- **Don't apply when:** backends are called directly by untrusted code.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### SQLITE-MEM-006: In debug builds, fill fresh and freed memory with junk patterns, and make the debug realloc always move the block.

- **Rationale:** code that relies on zeroed new memory, reads freed memory, or keeps a stale pointer
  after realloc fails loudly in tests instead of working by luck.
- **Evidence:**
  - `src/malloc.c:432-434`, `src/malloc.c:443-445`: freed lookaside slots filled with `0xaa`
    ("Trash freed content") under `SQLITE_DEBUG`.
  - `src/mem5.c:277-281`: new blocks filled with `0xAA`; `src/mem5.c:344-348`: freed blocks with
    `0x55`.
  - `src/mem2.c:290` and `src/mem2.c:328`: `randomFill` on allocation and free.
  - `src/mem2.c:334-341`: "we *always* make a copy of the allocation into a new place in memory".
  - `src/mem2.c:160-169`: guard words and pad bytes checked.
- **Check:** in a debug allocator or freelist, look for fill-on-alloc, fill-on-free and
  move-on-realloc. A pool or freelist that hands back recycled memory without poisoning it in debug
  builds is a violation.
- **Applies when:** a project has custom allocators or freelists.
- **Don't apply when:** sanitizers already catch the same faults and there is no freelist reuse to
  hide them.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MEM-007: Record who owns a value's buffer in its flag bits (`MEM_Dyn`, `MEM_Static`, `MEM_Ephem`, or the internal `zMalloc`), keep exactly one owner, and check that with a debug invariant function.

- **Rationale:** values are copied shallowly and deeply all the time. An explicit ownership tag
  decides whether to free, copy or borrow, and the invariant catches double ownership.
- **Evidence:**
  - `src/vdbeInt.h:282-352`: representation and storage flags documented and defined
    (`MEM_Dyn` "Need to call Mem.xDel() on Mem.z", `MEM_Static`, `MEM_Ephem`).
  - `src/vdbemem.c:26-99`: `sqlite3VdbeCheckMemInvariants`, "for use inside of assert()"; lines
    90-96 assert exactly one of the four owners applies.
  - `src/vdbemem.c:1234-1243`: a shallow copy downgrades the destination to `MEM_Ephem`/`MEM_Static`.
  - `src/vdbemem.c:1370-1396`: `SQLITE_TRANSIENT`/`SQLITE_DYNAMIC`/`SQLITE_STATIC` select the owner.
  - `src/vdbeapi.c:356-377`: `sqlite3_value_dup` clears `MEM_Dyn` and makes the copy writeable.
- **Check:** code that sets `z` also sets the matching ownership flag; copies clear `MEM_Dyn` on the
  destination; mutators are bracketed by the invariant assert.
- **Applies when:** value objects may borrow or own their payload.
- **Don't apply when:** the language has garbage collection or ownership types.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MEM-008: Let the caller own an object's storage: publish a size function for the opaque object, take a pointer to preallocated space, and initialise it in place.

- **Rationale:** the caller can embed the object in a larger allocation (SQLITE-MEM-002) while the
  type stays opaque, and the module does no allocation of its own; implementations of one interface
  (in-memory or real journal) can be swapped inside the same storage.
- **Evidence:**
  - D pager: `src/pcache.c:316-341` (`sqlite3PcacheSize()`; `sqlite3PcacheOpen(..., PCache *p)`
    "Storage space to hold the object has already been allocated"; `memset(p, 0, ...)` at 341),
    `src/memjournal.c:353-368` ("Preallocated, blank file handle") with `src/memjournal.c:434-440`
    (`sqlite3JournalSize`), `src/memdb.c:559` with `src/memdb.c:938-945` (`szOsFile` computed from
    the lower VFS), `src/pager.c:4954-4956` (the pager reserves `ROUND8(pcacheSize)` and
    `ROUND8(pVfs->szOsFile)`).
  - C btree: `src/btree.c:4837-4847` (`sqlite3BtreeCursorSize`: "needed so that users of cursors can
    preallocate sufficient storage ... The BtCursor object is opaque"), `src/btree.c:4815`
    (`sqlite3BtreeCursor` takes `BtCursor *pCur /* Space for new cursor */`),
    `src/btree.c:4876-4877` (`sqlite3BtreeCursorZero` initialises in place).
  - E vdbe (the caller side): `src/vdbe.c:283` adds `sqlite3BtreeCursorSize()` to the VdbeCursor
    allocation.
- **Check:** a module's open/create function takes a buffer pointer and has a matching size query.
  A violation is a module that allocates its own handle when its callers already allocate a
  containing block.
- **Applies when:** objects are embedded in larger ones, or implementations are swapped behind one
  handle.
- **Don't apply when:** the size cannot be known before construction, or the language manages
  object storage.
- **Strength:** core (implemented in C and D, used by E)
- **Basis:** both (`src/pcache.c:321-324`, `src/btree.c:4838-4843`)
- **Transfer:** C-family

### SQLITE-MEM-009: When an object must outlive the point where its logical owner is done with it (ownership became ambiguous during rewriting, other nodes may still point at it, or it belongs to the whole statement), hand it to the Parse object's deferred cleanup (`sqlite3ParserAddCleanup`, `sqlite3ExprDeferredDelete`) instead of freeing it on the spot, say why in a comment, and test the early-cleanup-on-OOM path.

- **Rationale:** resolution and rewriting (aliases, flattening, window rewrite, aggregates) leave
  Expr nodes pointing at transient tables, AggInfo or replaced subtrees. Freeing them at the
  rewrite site would leave dangling pointers, especially on error paths; deferring until the Parse
  is destroyed costs only holding the memory for one statement. Because the deferral itself
  allocates, OOM makes the cleanup happen at once, and the code is told to test that.
- **Evidence:**
  - A api: `src/prepare.c:642-669` (the mechanism documented: for uncommon cleanups; on OOM the
    cleanup happens immediately and `testcase( pParse->earlyCleanup )` should follow),
    `src/prepare.c:670-695`.
  - F parse: `src/expr.c:1597-1609` (`sqlite3ExprDeferredDelete`, including the immediate delete
    on OOM), `src/expr.c:1227-1228`, `src/expr.c:4306`, `src/resolve.c:115` (replaced alias
    duplicate deferred), `src/expr.c:1374` (unused ORDER BY list).
  - G planner: `src/window.c:1181-1184` ("Defer deleting the temporary table pTab because if an
    error occurred, there could still be references"), `src/select.c:4872-4884` ("there may still
    exist Expr.pTab entries that refer to the subquery even after flattening. Ticket #3346", with
    `testcase( pToplevel->earlyCleanup )`), `src/select.c:8948-8951`.
  - H schema: `src/insert.c:447` (AutoincInfo lives until the top-level parse ends),
    `src/build.c:1556` (RETURNING object).
  - Count: `sqlite3ParserAddCleanup`/`sqlite3ExprDeferredDelete` appear in select.c (9), expr.c
    (11), where.c (3), parse.y (2), prepare.c (2), resolve.c, window.c, insert.c, build.c (1 each).
- **Check:** in rewriting code, a direct `sqlite3ExprDelete`/`sqlite3DbFree`/`sqlite3DeleteTable`
  of an object other structures may still reference is a violation; the fix registers it for
  deferred cleanup with a comment saying why. A deferral not followed by a check of the return value
  or `testcase( pParse->earlyCleanup )` misses the OOM path.
- **Applies when:** tree rewriting can leave stale references and lifetimes are bounded by an
  enclosing compile.
- **Don't apply when:** ownership is strictly tree-shaped, or the process is long-lived and garbage
  would accumulate without bound.
- **Strength:** core (verified in A, F, G, H)
- **Basis:** both (`src/prepare.c:642-669`)
- **Transfer:** C-family

### SQLITE-MEM-010: Allocate the scratch memory of a complex operation from a chain owned by that operation's context object, and free the whole chain when the context is destroyed.

- **Rationale:** planner terms, arrays and temporary objects have the lifetime of one
  `sqlite3WhereBegin`/`End` pair. Hanging them off WhereInfo removes per-object frees and their
  error paths.
- **Evidence:**
  - `src/whereInt.h:38-45`: `WhereMemBlock`, "automatically freed when its WInfo object is
    destructed".
  - `src/where.c:276-298`: `sqlite3WhereMalloc`/`sqlite3WhereRealloc` push onto
    `pWInfo->pMemToFree`.
  - `src/where.c:2717-2721`: `whereInfoFree` walks and frees the chain.
  - `src/whereexpr.c:67`: the term array grows through `sqlite3WhereMalloc`.
- **Check:** objects whose lifetime equals one operation come from the operation's chain allocator,
  with no individual frees. A violation is an ad-hoc malloc/free pair for planner-lifetime data, or
  chain memory freed individually.
- **Applies when:** many small allocations share one well-defined lifetime.
- **Don't apply when:** objects outlive the operation, or the chain would grow without bound in a
  long loop.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MEM-011: Give a function that may reallocate a shared array a WARNING that pointers into it are invalidated; callers hold indices (or copies) across such calls and re-derive pointers afterwards.

- **Rationale:** `whereClauseInsert` may move `pWC->a[]` and `sqlite3VdbeAddOp*` may move the opcode
  array; a pointer held across the call would point at freed memory. Holding the index and
  re-fetching makes the hazard visible, and a `testcase()` proves the move happens in tests.
- **Evidence:**
  - `src/whereexpr.c:55-58`: "WARNING: This routine might reallocate the space used to store
    WhereTerms. All pointers to WhereTerms should be invalidated after calling this routine."
  - `src/whereexpr.c:1342`, `src/whereexpr.c:1410`, `src/whereexpr.c:1592`:
    `pTerm = &pWC->a[idxTerm]` after inserts.
  - `src/whereexpr.c:1681-1682`: `testcase( pTerm!=&pWC->a[idxTerm] )`, then the re-fetch.
  - `src/insert.c:2715-2718`: "The sqlite3VdbeAddOp4() call might reallocate the opcode array.
    Hence, make a complete copy of the opcode, rather than using a pointer to the opcode."
- **Check:** each function that can grow a shared array warns about pointer invalidation in its
  comment; no caller dereferences a pointer obtained before the call without re-deriving it. A
  stale `pTerm->` after an insert is a violation.
- **Applies when:** a growable contiguous array is shared between a container and callers holding
  element pointers.
- **Don't apply when:** elements are individually allocated and stable, or the language prevents
  holding such references.
- **Strength:** local (G and H)
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MEM-012: Reference-count shared schema, virtual-table and similar objects, and take a temporary extra reference around any call that may run user code or SQL able to drop the object, with a comment saying so.

- **Rationale:** callbacks such as xOpen, xBegin, xUpdate, xRename, xDestroy and vtab constructors
  can run arbitrary SQL, including DROP TABLE. The held reference keeps the object alive until the
  caller is done with it, or makes a recursive drop fail cleanly.
- **Evidence:**
  - H schema: `src/build.c:944-950` (`sqlite3DeleteTable` decrements `nTabRef`, frees only at
    zero), `src/vtab.c:205-221` (`sqlite3VtabUnlock` disconnects at zero), `src/vtab.c:619-623`
    (`pTab->nTabRef++` around `xConstruct`), `src/vtab.c:1104-1108` ("Do not let xBegin drop the
    table"), `src/vtab.c:973-981` (extra ref so a recursive DROP inside xDestroy fails with
    SQLITE_LOCKED), `src/delete.c:40`, `src/fkey.c:1217` (a SrcList that keeps a table takes a
    reference).
  - E vdbe: `src/vdbe.c:8757-8762` ("Count the new cursor now, so that xOpen cannot drop the
    table"), `src/vdbe.c:8815` ("Do not let xIntegrity drop the table"), `src/vdbe.c:9057`
    (xRename), `src/vdbe.c:9131` (xUpdate).
  - A api: `src/main.c:2090-2092` with `src/main.c:1226-1236` (a `FuncDestructor` shared by
    several function registrations is counted, destroyed at zero).
  - G planner: `src/select.c:6186`, `src/select.c:6476` (`pTab->nTabRef++` when a FROM item keeps
    a table).
  - The temporary reference around user code is seen in E and H; plain reference counting of
    shared objects in A, E, G and H.
- **Check:** every call into an extension method or nested SQL that is passed a shared object is
  bracketed by a reference increment and decrement, or has a comment explaining why the object
  cannot vanish. Every holder that stores a pointer to a shared table takes a reference.
- **Applies when:** callbacks can re-enter the system and destroy the objects being worked on.
- **Don't apply when:** callbacks are guaranteed not to re-enter.
- **Strength:** core (counting in A, E, G, H)
- **Basis:** both
- **Transfer:** any language

## TYP: Types and data layout

### SQLITE-TYP-001: Give every union a discriminant (a tag field, a flag bit or a size test), write beside each member the tag value that makes it live, and where a union is read from many places, read it only through named predicate macros asserted before access.

- **Rationale:** C unions carry no type. The tag plus a per-member comment is the only record of which
  interpretation is live, and named predicates (`ExprUseXList`, `ExprUseXSelect`) make the check uniform,
  greppable and assertable. The union keeps objects to a fixed size (a Bitvec is exactly 512 bytes).
- **Evidence:**
  - `src/vdbe.h:62-80` [E]: union `p4`; each member is commented "Used when p4type is P4_xxx", tag
    `p4type` at `src/vdbe.h:57`.
  - `src/vdbeInt.h:62-66` with `src/vdbeInt.h:116-120` [E]: `CURTYPE_*` tag values and union `uc`, each
    member commented with the `CURTYPE_` that selects it; `src/vdbeaux.c:2838` switches on `eCurType`.
  - `src/vdbeaux.c:1406-1408` [E]: `freeP4()` dispatches with `switch( p4type )`.
  - `src/sqliteInt.h:3142-3157` [A]: `Expr.u` ("if EP_IntValue") and `Expr.x` ("EP_xIsSelect and
    op = IN, EXISTS, SELECT"); `src/sqliteInt.h:3178-3187`: `Expr.w`, `Expr.y` likewise;
    `src/sqliteInt.h:3491-3494`: `SrcItem.u3`, "fg.isUsing==0 => ... fg.isUsing==1 =>".
  - `src/sqliteInt.h:3253-3261` [A]: the `ExprUse*` predicate macros, one per union member.
  - `src/func.c:2525-2531` [F]: `assert( ExprUseXList(pExpr) )` and
    `assert( !ExprHasProperty(pExpr, EP_IntValue) )` before reading `x.pList` and `u.zToken`.
  - `src/walker.c:72-82` [F]: asserts on the `x`/`pRight` exclusion, then `ExprUseXSelect` picks the
    branch; `src/resolve.c:1476` [F] the same predicate; `src/expr.c:322-323` [F] comment and assert that
    "The Expr.x union is never used at the same time as Expr.pRight".
  - `src/mem3.c:81-92` [B]: `u.hdr` or `u.list`, chosen by the checked-out bit described above it.
  - `src/bitvec.c:103-107` [B]: `aBitmap`/`aHash`/`apSub`, chosen by `iSize` and `iDivisor`.
  - `src/mutex_w32.c:55-59` [B]: `cs` "id==1" or `srwl` "id!=1".
- **Check:** every union member carries a comment naming the tag value or condition that selects it, and
  the tag is visible in the same struct or a documented flag. For a union read from several files, reads
  go through a predicate macro or follow an assert of it. A raw union read guarded only by an unrelated
  test (for example `op==TK_...` alone), or a union whose live member cannot be told from state, is a
  violation. Exceptions seen: spacer unions used only for alignment (`src/sqliteInt.h:1813-1816`) have
  nothing to discriminate; the Walker's `u` (`src/sqliteInt.h:4524-4528`) is selected by which callback
  is running rather than by a field. Predicate macros exist only for `Expr`; smaller unions rely on the
  comment and a `switch` on the tag.
- **Applies when:** variant data is stored in C or C++ structs and memory or fixed object size matters.
- **Don't apply when:** the language has checked sum types or tagged enums; use those.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SQLITE-TYP-002: Define flag bits as `#define` masks grouped under an "Allowed values for Struct.field" comment, give every mask of one field a shared prefix and a trailing comment, and keep a flag whose feature is compiled out defined as 0.

- **Rationale:** the heading ties a group of masks to the one field they belong to, and the prefix shows at
  a glance which variable a mask applies to (`TERM_` for `wtFlags`, `BTS_` for `btsFlags`, `SF_` for
  `selFlags`). Defining a compiled-out flag as 0 lets every test of it compile unchanged and the optimiser
  delete it, with no `#ifdef` at each use.
- **Evidence:**
  - Search: `rg -i 'Allowed values (for|of)' src` gives 38 headings in 16 files.
  - `src/sqliteInt.h:3712-3714` [A]: "Allowed values for Select.selFlags. The "SF" prefix stands for
    "Select Flag""; `src/sqliteInt.h:2565-2566` "Allowed values for Table.tabFlags".
  - `src/rowset.c:120-124` [B]: "Allowed values for RowSet.rsFlags", `ROWSET_SORTED`, `ROWSET_NEXT`, each
    commented; `src/printf.c:70-76` [B]: "Allowed values for et_info.flags"; `src/mem5.c:80-84` [B]:
    "Masks used for mem5.aCtrl[] elements".
  - `src/btreeInt.h:462-470` [C]: "Allowed values for BtShared.btsFlags", `BTS_*`, each commented.
  - `src/os_unix.c:320-334` [D]: "Allowed values for the unixFile.ctrlFlags bitmask", `UNIXFILE_*`;
    `UNIXFILE_DIRSYNC` is `0x08` or `0x00` when dirsync is disabled (`src/os_unix.c:326-330`).
  - `src/whereInt.h:301-323` [G]: "Allowed values of WhereTerm.wtFlags", `TERM_*` each commented;
    `TERM_HIGHTRUTH` is `0x4000` under STAT4, else `0` "Only used with STAT4" (`src/whereInt.h:318-322`).
  - `src/whereInt.h:634-642` [G]: bits of `WhereLoop.wsFlags`, `WHERE_*`, each with a comment.
- **Check:** each group of mask macros is introduced by a comment naming its host field, shares one
  prefix, and each mask has a trailing comment. A mask for an optional feature has a 0 fallback rather
  than a removed definition. Violations: loose masks with no named home, one prefix used on two fields,
  an uncommented mask, or `#ifdef` around every use of an optional flag. Not every group uses the exact
  "Allowed values" wording (`src/whereInt.h:634` says "definitions of bits in the WhereLoop.wsFlags
  field"); the field name in the heading is what matters.
- **Applies when:** C or C++ code stores flags in plain integer fields.
- **Don't apply when:** the language has typed flag sets or bitflag enums.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SQLITE-TYP-003: Pin every constant that belongs to a file or shared-memory format, and every size or alignment a layout depends on, with an `assert` or `#error`, and say in a comment that changing it breaks compatibility; force alignment with a union member, using compiler attributes only through a macro that is empty elsewhere.

- **Rationale:** these values are the protocol between processes, versions and platforms. An accidental
  change corrupts databases written by other builds or breaks an algorithm that relies on an exact size,
  so the code refuses to let one drift unnoticed. A union member forces alignment portably.
- **Evidence:**
  - `src/wal.c:1709-1742` [D]: about 20 asserts such as `assert( 48 == sizeof(WalIndexHdr) )` and
    `assert( 120 == WALINDEX_LOCK_OFFSET )`, then cross-checks that the copies `WIN_SHM_BASE` and
    `UNIX_SHM_BASE` (`src/os_win.c:3038`, `src/os_unix.c:4622`) equal it.
  - `src/wal.c:644-646` [D]: "Changing any of these constants will alter the wal-index format and create
    incompatibilities."
  - `src/pager.h:58-59` and `src/pager.h:72-76` [D]: "These values must match the corresponding BTREE_
    values"; journal-mode values "cannot be changed without a compatibility break".
  - `src/pager.c:1218-1219` [D]: `assert(SQLITE_IOCAP_ATOMIC512==(512>>8))`; `src/os_unix.c:2233` [D]:
    `assert( PENDING_BYTE+1==RESERVED_BYTE )`.
  - `src/btreeInt.h:372-387` [C]: "These values must match SQLITE_TXN_..." followed by three `#error`
    checks.
  - `src/btree.c:2703-2709` [C]: size asserts "to guard against size changes that result when compiling
    on a different architecture".
  - `src/bitvec.c:118` [B]: `assert( sizeof(*p)==BITVEC_SZ )`; `src/mem3.c:360` and `src/mem3.c:559`:
    `assert( sizeof(Mem3Block)==8 )`; `src/mem2.c:190`: header size a multiple of 8;
    `src/mem5.c:471-474`: `Mem5Link` size must be a power of two.
  - `src/util.c:1016-1019` and `src/util.c:1107-1110` [B]: `forceAlignment` union members, checked by
    `assert( TWO_BYTE_ALIGNMENT(...) )` at `src/util.c:1059-1060` and `src/util.c:1127-1128` before a
    `*(u16*)` copy.
  - `src/sqliteInt.h:1813-1816` [A]: `double notUsed1; /* Spacer */` in a union aligns `isInterrupted`.
- **Check:** find every constant that appears in an on-disk or IPC layout and every place that casts a
  byte pointer to a wider type or relies on `sizeof`. Each should have an equality assert or `#error` and,
  for format constants, a "do not change" comment. Violations: a format constant defined in two files with
  nothing checking they agree; an unasserted `*(u16*)` cast on a char buffer; a "must match" comment with
  no check. Exception seen: the static mutex arrays use `ALIGN128`, a compiler attribute
  (`src/mutex_unix.c:39`, `src/mutex_w32.c:35`), but it is a macro that is empty on other compilers and is
  backed by a `char aSpacer[128]` union member (`src/mutex_unix.c:170-173`).
- **Applies when:** the code defines a persistent or cross-process binary format, or an algorithm depends
  on exact sizes or alignment.
- **Don't apply when:** the values are internal and free to change between builds. Prefer a static assert
  where the language has one.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language (the asserts and comments); C-family (the union alignment idiom)

### SQLITE-TYP-004: When other code depends on a struct field's position, mark that field "MUST BE FIRST" (or "Base class - must be first") and assert its offset where the code relies on it.

- **Rationale:** the pager invalidates the b-tree's parse of a page by zeroing the first bytes of the
  page's extra space, backup clears byte 0 for the same purpose, and virtual tables and VFS files are
  cast to their base struct. Moving the field would break that code silently.
- **Evidence:**
  - `src/btreeInt.h:274-279` [C]: `isInit` "MUST BE FIRST!", and "Only the first 8 bytes (above) are
    zeroed by pager.c".
  - `src/backup.c:275-283` [C]: clears byte 0 of the extra space, citing the mark.
  - `src/btree.c:952` [C]: `assert( offsetof(BtCursor, eState)==0 )`.
  - `src/dbstat.c:119`, `src/dbstat.c:144`, `src/dbpage.c:48`, `src/dbpage.c:58` [C]: `base` "MUST BE
    FIRST!" / "Must be first".
  - `src/memjournal.c:69` [D]: `pMethod` "Parent class. MUST BE FIRST"; `src/os_win.c:133` [D]:
    "/*** Must be first ***/"; `src/os_unix.c:258` [D]: "Always the first entry".
  - `src/vdbevtab.c:24` and `src/vdbevtab.c:33` [E]: "Base class - must be first".
  - `src/json.c:5486` and `src/json.c:5504` [H]: the same; `src/build.c:5214-5215` [H]:
    `assert( offsetof(Subquery, pSelect)==0 )` before a `memset` that skips that field.
- **Check:** every struct that is cast to a base type, or invalidated or cleared by raw byte writes from
  a known offset, carries the comment on the depended-on field, and the code doing the raw access asserts
  the offset where it can. A field inserted before the marked one is a violation. Exceptions seen:
  `src/memdb.c:86` and `src/os_kv.c:69` have `sqlite3_file base` first but comment it only "IO methods".
- **Applies when:** C structs are punned to a base type or cleared by raw byte writes.
- **Don't apply when:** the language has inheritance or compiler-checked layout.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

## MAC: Macros and preprocessor

### SQLITE-MAC-001: When a feature or debug aid is compiled out, define each of its entry points as a macro of the same name and arity that does nothing or yields the neutral value (`0`, `SQLITE_OK`, `1` for assert-only predicates), so call sites and tables need no `#ifdef`.

- **Rationale:** core code calls the hook unconditionally and reads the same in every configuration. Only
  the definition site knows about the option, the compiler deletes the dead branch, and an assert such
  as `assert( sqlite3BtreeHoldsMutex(p) )` stays valid when mutexes are compiled out.
- **Evidence:**
  - `src/sqliteInt.h:5496-5507` [A]: authorizer calls become empty macros and `sqlite3AuthCheck` becomes
    `SQLITE_OK`; `src/sqliteInt.h:6023-6031` [A]: unlock-notify hooks become empty.
  - `src/loadext.c:28-35` [A]: omitted APIs become `0` so the extension table compiles.
  - `src/mutex.h:53-67` [B]: under `SQLITE_MUTEX_OMIT` every mutex call is a macro;
    `sqlite3_mutex_held(X)` becomes `((void)(X),1)`. `src/os_common.h:83-87`: `SimulateIOError(A)` etc.
    empty outside tests.
  - `src/btree.c:107-123` [C]: shared-cache lock functions become `SQLITE_OK`, `1` or `0`;
    `src/btree.h:394-398` and `src/btree.h:426-431`: Enter/Leave empty, `HoldsMutex` becomes `1`, with the
    reason stated.
  - `src/wal.h:28-34` [D]: under `SQLITE_OMIT_WAL`, `sqlite3WalOpen(x,y,z) 0` and the rest;
    `src/pager.c:828-836`: `pagerUseWal(x) 0`, `pagerOpenWalIfPresent(z) SQLITE_OK`;
    `src/pager.c:773-783`: `MEMDB` is `0` "so ... the compiler will optimize out code that would never
    execute"; `src/os_unix.c:5569-5573`: `unixShmMap 0` etc., giving NULL method slots.
  - `src/vdbe.h:221-234` [E]: verify helpers empty outside `SQLITE_DEBUG`; `src/vdbeInt.h:737-755`:
    write counter, `sqlite3VdbeEnter`/`Leave` empty.
  - `src/func.c:2152-2153` [F]: `# define sumInverse 0` so the window-function table row compiles;
    `src/expr.c:1913`: `sqlite3WithDup(x,y) 0`; `src/expr.c:968`: `exprSetHeight(y)` empty when depth
    checks are compiled out.
  - `src/whereInt.h:560-563` [G]: EXPLAIN helpers become `0` or empty; `src/where.c:3305-3309`:
    `ApplyCostMultiplier(C,T)` empty; `src/sqliteInt.h:1186-1188`: `TREETRACE(K,P,S,X)` empty, used
    unguarded at `src/window.c:1146` and `src/select.c:8271`.
  - `src/build.c:115-116` [H]: `codeTableLocks(x)` empty; `src/insert.c:584-590`: autoincrement routines
    become `(0)` or empty, with a comment saying so.
  - `src/pcache1.c:276-284` [D]: `pcache1EnterMutex(X)` becomes `assert((X)->mutex==0)` and
    `PCACHE1_MIGHT_USE_GROUP_MUTEX 0`.
- **Check:** for each optional or debug-only function, the `#else` branch defines a stand-in with the same
  argument count; value-returning stand-ins return a constant. A call site wrapped in its own
  `#ifdef FEATURE` where a stand-in would do is a violation; so is a debug helper with no `#else`, which
  forces callers to add their own `#ifdef`.
- **Applies when:** a C library is built in many configurations and optional features are called from
  shared code.
- **Don't apply when:** the stand-in would drop argument side effects that must still happen, or the
  feature changes a call's meaning rather than its presence, or there is only one build configuration.
- **Strength:** core
- **Basis:** both (`src/pager.c:773-777`, `src/btree.h:394-397` state the reason)
- **Transfer:** C-specific

### SQLITE-MAC-002: Give every compile-time tunable a commented default under `#ifndef NAME`, next to the code it tunes or in the limits header, stating units or range; reject out-of-range values with `#error` or clamp them, and wrap code that matters only for large values of a limit in `#if` on that limit.

- **Rationale:** embedders change limits with `-D` without editing source, and a bad value fails at build
  time instead of overflowing deep inside. Guards that can only fire under large limits are compiled out
  when they cannot trigger, which keeps branch coverage complete.
- **Evidence:**
  - Search: `rg '^#\s*ifndef SQLITE_(MAX|DEFAULT)_' src` gives 44 defaults in 12 files (21 in
    `sqliteLimit.h`, 10 in `sqliteInt.h`); other knobs such as `SQLITE_PRINT_BUF_SIZE` use other prefixes.
  - `src/sqliteLimit.h:28-47` [A]: `SQLITE_MAX_ALLOCATION_SIZE` default with its rationale and
    `#error` above 2147483391; `src/sqliteLimit.h:66-76`: `SQLITE_MAX_COLUMN` `#error` above 32767, with
    the reason (u16 field).
  - `src/sqliteLimit.h:213-238` [A]: default page sizes clamped to `SQLITE_MAX_PAGE_SIZE`;
    `src/sqliteLimit.h:198-207`: `SQLITE_MAX_PAGE_SIZE` forcibly redefined, the corruption risk explained.
  - `src/main.c:3016-3061` [A]: `#error` range checks for every hard limit.
  - `src/malloc.c:35-40` [B]: `SQLITE_MAX_MEMORY` ("0 means no limit"); `src/os.h:36-54`:
    `SQLITE_MAX_PATHLEN`, `SQLITE_MAX_SYMLINK`, `SQLITE_DEFAULT_SECTOR_SIZE`; `src/printf.c:190-196`:
    `SQLITE_PRINT_BUF_SIZE`, "On machines with a small stack size".
  - `src/btree.h:24-30` [C]: `SQLITE_DEFAULT_AUTOVACUUM`; `src/pager.h:20-27` [D]:
    `SQLITE_DEFAULT_JOURNAL_SIZE_LIMIT`, "A negative value means no limit".
  - `src/vdbeInt.h:21-27` [E]: `SQLITE_MAX_SCHEMA_RETRY`; `src/vdbe.c:1918-1920`:
    `#if SQLITE_MAX_LENGTH>2147483645`; `src/vdbemem.c:1378-1381` and `src/vdbemem.c:1467-1470`: an
    allocation-overflow guard compiled only for large `SQLITE_MAX_LENGTH`.
  - `src/build.c:4929-4937` [H]: `SQLITE_MAX_SRCLIST` with sizing advice; `src/pragma.c:53-59`:
    `SQLITE_DEFAULT_OPTIMIZE_LIMIT`.
- **Check:** a numeric limit or buffer size a deployer might change should be an `#ifndef` macro with a
  comment. Where a representable range exists, an `#if ... #error` or clamp follows. Violations: a
  hard-coded limit with no override; a `-D` knob that can silently overflow a narrower field; an overflow
  check that is dead under the configured limit with no `#if`.
- **Applies when:** the code is embedded in environments with different constraints and built from source
  by its users.
- **Don't apply when:** the value is part of a file format or protocol (compare `SQLITE_MAX_PAGE_SIZE`,
  which is deliberately not overridable), or configuration is runtime-only.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-MAC-003: Name compile-time options `SQLITE_OMIT_*` (remove a feature) or `SQLITE_ENABLE_*` (add one), keep each option building on its own (driven from one list of options), reject incompatible combinations with `#error`, and shape `else if` chains so each guarded branch can be removed.

- **Rationale:** embedded users trim the library hard. The naming split tells them which way each switch
  goes; building each option catches rot in rarely used configurations; placing `else` before the
  `#ifndef` keeps a chain valid with any branch removed.
- **Evidence:**
  - Search: `SQLITE_OMIT_` appears in 98 source files under `src/`.
  - `tool/omittest.tcl:6-13` and `tool/omittest.tcl:18` [I]: the script "used to test the various
    compile time options ... especially options that omit features", with the `CompileOptionsToTest`
    list (133 lines naming `SQLITE_OMIT_*`/`SQLITE_ENABLE_*`); `tool/omittest.tcl:186-204` builds
    `sqlite3.o` once per option.
  - `src/vdbeapi.c:1654-1657` [E]: `#error` for `SQLITE_OMIT_DECLTYPE` with
    `SQLITE_ENABLE_COLUMN_METADATA`; `src/sqliteInt.h:802-803` [A]: `#error` for
    `SQLITE_MMAP_READWRITE` with `SQLITE_ENABLE_BATCH_ATOMIC_WRITE`; `src/os_unix.c:4236` [D]: `#error`
    for a bad `SQLITE_ENABLE_SETLK_TIMEOUT` value.
  - `src/whereexpr.c:1375`, `src/whereexpr.c:1416-1420`, `src/whereexpr.c:1468`,
    `src/whereexpr.c:1632` [G]: BETWEEN, OR, LIKE and virtual-table branches, each under its own
    `#ifndef SQLITE_OMIT_*` with a named closing `#endif`; the OR branch begins `else if` inside its guard.
  - `src/wherecode.c:1744-1747` [G]: `}else` followed by `#ifndef SQLITE_OMIT_VIRTUALTABLE` and `if(`,
    so the branch can vanish.
  - `src/window.c:15` and `src/window.c:3252` [G]: the whole file under `SQLITE_OMIT_WINDOWFUNC`.
  - `src/vdbevtab.c:17` and `src/vdbevtab.c:473-474` [E]: `SQLITE_ENABLE_BYTECODE_VTAB` file with a stub
    when virtual tables are omitted.
- **Check:** new optional code is guarded by a macro named in the `OMIT`/`ENABLE` scheme and appears in
  the option list that the build matrix drives. Mutually exclusive options have an `#error`. A guarded
  branch of a conditional chain still parses with any subset of guards defined. Violations: a feature
  switch named outside the scheme, an option nothing ever builds, a chain that breaks when one branch is
  omitted. Note: `omittest.tcl` builds each option alone and only compiles; it does not test every
  combination or run the suite.
- **Applies when:** a library ships in many build configurations with different size budgets.
- **Don't apply when:** a single deployment target makes the configuration matrix pure overhead.
- **Strength:** core
- **Basis:** both (`tool/omittest.tcl:6-13`)
- **Transfer:** C-family

### SQLITE-MAC-004: When a function body tests something an optional feature supplies, define a function-local stand-in macro (`# define pTrigger 0`) in the feature's `#else` and `#undef` it after the function, with a comment giving the amalgamation as the reason.

- **Rationale:** the body tests `pTrigger` or `isView` with no `#ifdef`, and the compiler drops the dead
  branches. The `#undef` keeps the macro from leaking into later functions once all files are
  concatenated into `sqlite3.c`.
- **Evidence:**
  - `src/insert.c:1005-1016` [H]: `pTrigger`, `tmask`, `isView` defined as 0 when triggers or views are
    omitted; `src/insert.c:1699-1710`: `#undef` of all three, "if this file becomes part of the
    amalgamation".
  - `src/update.c:386-393` with `src/update.c:1205-1213` [H]: the same define/undef pair and comment.
  - `src/delete.c:354-361` with `src/delete.c:694-702` [H]: the same.
  - `src/vdbesort.c:1093-1097` with `src/vdbesort.c:1190` [E]: `# define nWorker 0` when there are no
    worker threads, and `#undef nWorker /* Defined at the top of this function */`.
- **Check:** search `.c` files for `# define <lowerCaseName> 0`; each must have a matching `#undef` after
  the function. Exception seen: `src/pager.c:6621` defines `bBatch 0` inside a function and never
  undefines it.
- **Applies when:** sources are concatenated into one translation unit and features are compiled out.
- **Don't apply when:** each file is compiled separately and there are no omit options.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### SQLITE-MAC-005: Make `SQLITE_DEBUG` the one switch for assertions: force `NDEBUG` to be its exact opposite, so asserts are off unless the developer opts in.

- **Rationale:** downstream build systems disagree on whether `NDEBUG` is set. Tying it to one project
  flag makes the default build small and fast and lets one flag control all debug checking.
- **Evidence:**
  - `src/sqliteInt.h:465-481` [A]: "NDEBUG and SQLITE_DEBUG are opposites ... NDEBUG becomes an opt-in
    rather than an opt-out feature", followed by the define/undef.
  - `src/test_config.c:97-101` [I]: the harness exports `debug` to scripts from `SQLITE_DEBUG`.
  - `doc/testrunner.md:266-287` [I]: `mdevtest` runs one `--enable-debug` build and one without.
- **Check:** look for a single place where the project debug macro defines or undefines `NDEBUG`. A
  violation is code where `NDEBUG` and the project's debug flag can disagree. Once they are forced equal,
  `#ifndef NDEBUG` blocks elsewhere (42 lines outside `sqliteInt.h`) are equivalent to
  `#ifdef SQLITE_DEBUG`.
- **Applies when:** a C library is built by many downstream build systems with differing defaults.
- **Don't apply when:** the project controls every build configuration itself.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-specific

## PRT: Portability and configuration

### SQLITE-PRT-001: Declare every writable internal global of the portable core `SQLITE_WSD`, gather a module's globals into one static struct, and reach it only through a `GLOBAL()`/`wsdXxx` accessor, so the library builds where writable static data is unavailable.

- **Rationale:** some embedded targets forbid writable static data. Under `SQLITE_OMIT_WSD` the accessor
  looks the variable up at run time; otherwise the macros vanish at no cost. Grouping a module's state in
  one struct also limits namespace pollution in the amalgamation.
- **Evidence:**
  - `src/sqliteInt.h:1334-1358` [A]: the rationale and the `SQLITE_WSD`/`GLOBAL` definitions.
  - `src/global.c:238` [A]: `SQLITE_WSD struct Sqlite3Config sqlite3Config`; `src/status.c:28-31` and
    `src/status.c:52-64`: `sqlite3Stat` with `wsdStatInit`/`wsdStat`; `src/loadext.c:790-808`:
    `sqlite3Autoext` with `wsdAutoext`; `src/notify.c:40`.
  - `src/mem3.c:94-100` and `src/mem3.c:141` [B]: "All of the static variables used by this module are
    collected into a single structure", then `#define mem3 GLOBAL(struct Mem3Global, mem3)`;
    `src/malloc.c:45-57`: `mem0` likewise; `src/random.c:24` and `src/random.c:68-73`: `wsdPrng`;
    `src/fault.c:35`; `src/os.c:364`; `src/mutex.c:24`.
  - `src/btree.c:85-87` [C]: `sqlite3SharedCacheList` declared `SQLITE_WSD`.
  - `src/pcache1.c:244` [D]: `static SQLITE_WSD struct PCacheGlobal`.
- **Check:** grep file-scope non-const variables in platform-independent library files; each should be
  `SQLITE_WSD` and used through its accessor. Search found 19 `SQLITE_WSD` declarations in 14 library
  files. Exceptions seen, which bound the rule: OS backends keep plain statics (`src/os_unix.c:900`
  `unixBigLock`, `src/os_unix.c:1351` `inodeList`, `src/os_win.c:2941`, `src/mutex_w32.c:116`), since a
  target without writable data supplies its own VFS; public API globals stay plain
  (`src/main.c:148` `sqlite3_temp_directory`); test-only counters stay plain (`src/os.c:24-30`).
- **Applies when:** the code targets unusual embedded platforms or must be loadable without relocatable
  data, or global state should be easy to audit.
- **Don't apply when:** all targets support writable globals and global state is rare; or global state is
  forbidden outright, in which case pass a context object.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### SQLITE-PRT-002: Classify and case-fold characters only through the `sqlite3Isspace`/`sqlite3Isdigit`/`sqlite3Tolower` family over a private ASCII table, never through `<ctype.h>` directly.

- **Rationale:** library `isspace()` and friends depend on locale and are undefined for negative `char`.
  SQL tokenising, number parsing and JSON must behave the same on every machine; the private table is
  also faster (`src/json.c:149-151`: "twice as fast as the library isspace() function").
- **Evidence:**
  - `src/sqliteInt.h:4866-4893` [A]: the macros "only work for ASCII characters, regardless of locale";
    libc is used only in the non-ASCII (EBCDIC) branch. `src/global.c:90-110` [A]: the
    `sqlite3CtypeMap` table and its bit meanings.
  - `src/legacy.c:114`, `src/complete.c:279`, `src/loadext.c:672` [A]: uses.
  - `src/util.c:909`, `src/util.c:920-921` [B]: number parsing uses `sqlite3Isdigit`/`sqlite3Isspace`.
  - `src/pager.c:1305-1306` [D]: super-journal name check uses `sqlite3Isxdigit`.
  - `src/vdbeaux.c:2572` [E]; `src/tokenize.c:285` and `src/date.c:131` [F];
    `src/whereexpr.c:1511-1512` [G]; `src/build.c:2032` and `src/json.c:1452` [H].
  - Search: no direct `isspace(`/`isalpha(`/`isdigit(`/`tolower(`/`toupper(` call in library sources
    outside the fallback definitions; the only hits are in test code (`src/test4.c:121`), `tclsqlite.c` and
    `shell.c.in`.
- **Check:** `rg '\b(is(space|alpha|digit|alnum|xdigit|upper|lower)|to(lower|upper))\('` in library code;
  any hit outside the wrapper definitions is a violation.
- **Applies when:** the code parses a language or format whose lexical rules are ASCII and must not vary
  with locale.
- **Don't apply when:** the text is user-facing and locale-aware classification is the point.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-PRT-003: Decide the target OS family once, in one header that sets each `SQLITE_OS_*` macro to exactly 1 or 0, and test those macros by value (`#if SQLITE_OS_WIN`) everywhere else.

- **Rationale:** one place resolves conflicts between KV, OTHER, UNIX and WIN. Value tests mean a macro
  that is defined to 0 is not mistaken for "present", and the `X+1<=1` idiom treats an undefined or empty
  macro as unset.
- **Evidence:**
  - `src/os_setup.h:19-37` [B]: "will defined to either 1 or 0. One of them will be 1. The others will
    be 0."; `src/os_setup.h:38-88`: the `X+1<=1` / `X+1>1` idiom forcing the others to 0.
  - `src/mutex.h:43-48` [B]: `#if SQLITE_OS_UNIX || ...` / `#elif SQLITE_OS_WIN`; `src/threads.c:29` and
    `src/threads.c:36`; `src/mutex_w32.c:16`.
  - `src/main.c:719`, `src/main.c:3666` [A]; `src/loadext.c:547`, `src/loadext.c:627` [A].
  - `src/os_unix.c:47` [D]: "This file is used on unix only"; `src/os_kv.c:1135` [D].
  - `src/pragma.c:1058` [H]: `#if SQLITE_OS_WIN`.
  - Search: every `#if` on `SQLITE_OS_(UNIX|WIN|KV|OTHER)` in library sources tests the value; the only
    `#ifndef SQLITE_OS_WIN` is in test code (`src/test_delete.c:22`).
- **Check:** OS-family selection uses `#if SQLITE_OS_X`, never `#ifdef SQLITE_OS_X` (always defined) and
  never raw `_WIN32` outside the setup header. Raw platform macros remain legitimate for sub-platform
  variants and compiler or ABI tests (`src/loadext.c:586` `__APPLE__`, the Apple/Linux branches inside
  `os_unix.c`).
- **Applies when:** the code supports several OS targets.
- **Don't apply when:** there is a single target.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-PRT-004: Gate each compiler intrinsic on a compiler-version test, always provide a portable C fallback, and provide a switch that forces the fallback so it gets tested.

- **Rationale:** intrinsics are faster but not available everywhere. A fallback that never runs rots, so
  `SQLITE_DISABLE_INTRINSIC` (which zeroes `GCC_VERSION`/`MSVC_VERSION`) and `-DSQLITE_BYTEORDER=0` exist
  to run it.
- **Evidence:**
  - `src/sqliteInt.h:98-121` [A]: `GCC_VERSION`/`MSVC_VERSION` defined from the compiler, or 0 under
    `SQLITE_DISABLE_INTRINSIC`, with the reason clang has no version macro of its own.
  - `src/sqliteInt.h:233-244` [A]: atomic load/store intrinsics with plain-access fallbacks.
  - `src/util.c:1775-1792` [B]: big-endian `memcpy`, `__builtin_bswap32`, `_byteswap_ulong`, then shifts,
    with "Test this limb using -DSQLITE_BYTEORDER=0" (`src/util.c:1789`).
  - `src/util.c:1970-1988` [B]: `__builtin_add_overflow` with a hand-written fallback and `testcase()` at
    each boundary; `src/util.c:748-761`: `__builtin_clzll` with a fallback, disabled by
    `SQLITE_DISABLE_INTRINSIC`; `src/util.c:477-482`: the same switch on 128-bit integers.
  - `src/hwtime.h:70-80` [B]: without `asm()` the timer returns 0, explained.
  - `src/btreeInt.h:739-747` [C]: `get2byteAligned` uses `__builtin_bswap16`, `_byteswap_ushort` or a
    portable shift.
- **Check:** every `__builtin_*`, `__asm__` or MSVC intrinsic sits in an `#if` on `GCC_VERSION`,
  `MSVC_VERSION` or an equivalent test, with an `#else` portable branch. Violations: an intrinsic without a
  fallback, or a fallback that cannot be selected on a capable compiler. Exception seen:
  `sqlite3MemoryBarrier` (`src/mutex_unix.c:98-104`, `src/mutex_w32.c:90-100`) has no portable body;
  with no barrier available it does nothing.
- **Applies when:** portable code wants platform speed-ups.
- **Don't apply when:** a single toolchain is guaranteed.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-PRT-005: Reach the OS calls that tests or sandboxes may need to replace through a named, run-time replaceable table of function pointers (`aSyscall[]`), with an `os<Name>` cast macro beside each entry, and route calls that need EINTR retry or platform workarounds only through `robust_*` wrappers.

- **Rationale:** tests can inject faults into any listed syscall, sandboxes can replace them, and a call
  missing on a platform becomes a `0` entry rather than an `#ifdef` at each use. The wrappers keep retries
  and platform bugs in one place.
- **Evidence:**
  - `src/os_unix.c:420-431` [D]: "Many system calls are accessed through pointer-to-functions so that
    they may be overridden at runtime to facilitate fault injection during testing and sandboxing",
    followed by the table; each entry is followed by `#define osOpen ((int(*)(...))aSyscall[0].pCurrent)`
    and so on.
  - `src/os_unix.c:733-736` [D]: `unixSetSystemCall` replaces an entry by name.
  - `src/os_win.c:345-357` [D]: the same table and comment for Win32.
  - `src/os_unix.c:994-1001` [D]: "All calls to ftruncate() within this file should be made through this
    wrapper. On the Android platform, bypassing the logic below could lead to a corrupt database."
  - `src/os_unix.c:836-842` [D]: `robust_open` with EINTR retry; `src/os_unix.c:1455` `robust_close`.
- **Check:** in the OS layer, direct libc or Win32 calls outside the table and wrappers are suspect. Even
  `os_unix.c` has some: `fsync` (`src/os_unix.c:1571`, `src/os_unix.c:3849`),
  `lseek` (`src/os_unix.c:3500`, `src/os_unix.c:3629`) and `fdatasync` are called directly in fallback
  paths. So the rule covers the calls tests need to fake, not literally every call.
- **Applies when:** a portability layer must be fault-injected in tests or run where some calls are
  missing.
- **Don't apply when:** there is a single target and link-time substitution or mocks already cover fault
  injection.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SQLITE-PRT-006: Keep deliberate backward-compatible behaviour, including old bugs and legacy schema text, behind a named compile-time option or an explained special case, and warn at code whose behaviour is fixed by the file format or by old releases.

- **Rationale:** applications and stored databases depend on observed behaviour. Fixes that would break
  them are kept off by default or made optional, and the reason is written down so nobody "cleans it up".
- **Evidence:**
  - `src/vacuum.c:114-127` [H]: `SQLITE_BUG_COMPATIBLE_20160819` restores a backed-out fix "required for
    binary compatibility with some legacy applications".
  - `src/build.c:3157-3161` [H]: `-DSQLITE_ALLOW_ROWID_IN_VIEW` for legacy apps that use rowid on views.
  - `src/trigger.c:164-169` [H]: "A long-standing parser bug ... To maintain backwards compatibility,
    ignore the database"; `src/upsert.c:239-244`: a redundant ON CONFLICT is silently ignored "to prevent
    breaking applications"; `src/vtab.c:1227-1229`: lower-case name to xFindFunction, "Continue in this
    tradition to avoid any chance of an incompatibility".
  - `src/btree.c:1216-1217` [C]: "changing the way overflow payload is distributed in any way will result
    in an incompatible file format"; `src/btree.c:6976-6990`: `usableSize/4 - 8` kept because of a
    pre-3.6.0 bug; `src/btree.c:7578-7581`: NB "has been 3 since the inception ... never tested any other
    value".
  - `src/resolve.c:173` [F]: `if( db->init.busy ) return 1;  /* Always support for legacy schemas */`;
    `src/resolve.c:327-332`: database qualifiers ignored in CHECK and partial indexes so as not to break
    legacy; `src/parse.y:1658-1663` with `src/parse.y:1684-1685`: "IMPORTANT COMPATIBILITY NOTE", stray
    COLLATE/ASC/DESC accepted only when `init.busy`; `src/expr.c:2659-2666`: a bound parameter in DEFAULT
    becomes NULL for existing schemas.
  - `src/func.c:436-441` [F]: `SUBSTR_COMPATIBILITY` backs out a 2009 fix, citing the check-in;
    `src/resolve.c:748-760`: the double-quoted-string hack kept because of "a huge amount of legacy SQL";
    `src/func.c:2303-2307`: separator order kept "for fear of breaking something".
- **Check:** where code tolerates input that the documented grammar or semantics would reject, or uses
  arithmetic that looks arbitrary, a comment names the history or the compatibility constraint; where the
  fix is optional there is a named `SQLITE_*` option; new DDL validation is skipped or softened when
  `db->init.busy` is set. A silent tolerance, an unexplained magic constant in on-disk layout, or a new
  error that would stop an existing database from opening is a violation.
- **Applies when:** a long-lived library or file format has many deployed users or stored data.
- **Don't apply when:** the software is internal, with all callers known and upgradable together, or
  definitions are always regenerated.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### SQLITE-PRT-007: Keep the build rules POSIX-make compatible in one static `main.mk`, and make the configured `Makefile.in` a thin wrapper that sets variables and includes it.

- **Rationale:** the build works with BSD and GNU make, configured or hand-driven, without duplicating
  rules.
- **Evidence:**
  - `main.mk:10-15` [I]: "This file must remain devoid of GNU Make-isms. i.e. it must be POSIX Make
    compatible", with one named harmless exception (`$(MAKEFILE_LIST)`).
  - `Makefile.in:14-17` [I]: "should remain as POSIX-make-compatible as possible".
  - `Makefile.in:19-25` [I]: variables named with dots partly so environment variables cannot inject them.
  - `Makefile.in:355` [I]: `include $(TOP)/main.mk`.
- **Check:** look for GNU-only constructs (`$(shell)`, `ifeq`, `%` pattern rules) in the shared makefile,
  and for rules duplicated between the generated and the static makefile.
- **Applies when:** the code must build on many Unix flavours with whatever make is present.
- **Don't apply when:** a single build system (CMake, Cargo) is mandated.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

## INV: Invariants and assertions

### SQLITE-INV-001: Wrap defensive conditions believed impossible in `ALWAYS()`/`NEVER()` (assert in debug builds, pass-through in release, constant in coverage and mutation builds), add a justification comment when the reason is not obvious, and never use them on a condition that a corrupt file or other untrusted input could change.

- **Rationale:** the code stays "self-healing" or "ductile" in release builds instead of crashing at
  the first unplanned state, debug builds still stop on the bug, and coverage builds hard-code the
  macros so the unreachable branch does not count as untested code. Because the check becomes a
  constant in coverage builds, it must never stand in for real error handling of input.
- **Evidence:**
  - `src/sqliteInt.h:539-545` (coverage/mutation builds define
    `SQLITE_OMIT_AUXILIARY_SAFETY_CHECKS`) and `src/sqliteInt.h:547-571` (rationale and the three
    definitions).
  - Stated: `AGENTS.md:246-254` (wrap always-true/false safety conditions; "Never use ALWAYS() or
    NEVER() on a condition that a corrupt database file or other untrusted input could make true").
  - A api: `src/status.c:301` (`if( ALWAYS(pSchema!=0) )`).
  - B util: `src/threads.c:92`, `src/threads.c:189` (`if( NEVER(p==0) ) return SQLITE_NOMEM_BKPT;`),
    `src/mem5.c:321`, `src/os.c:166`, `src/printf.c:731`.
  - C btree: `src/dbpage.c:267`, `src/dbpage.c:404` (`NEVER(pBt==0)`, an internal invariant, not
    file data).
  - D pager: `src/pcache.c:716-717` ("Page 1 is always available in cache, because
    pCache->nRefSum>0"), `src/pcache.c:800-803` ("that is impossible"), `src/memdb.c:302-304`
    ("Can't happen"), `src/memjournal.c:410-413` ("prudent to leave the test in as a NEVER(), in
    case our analysis is subtly flawed"), `src/wal.c:1291` ("Defense-in-depth"),
    `src/pager.c:3378`.
  - E vdbe: `src/vdbeapi.c:899`, `src/vdbe.c:7461`, `src/vdbeblob.c:440`, `src/vdbe.h:386-389`
    (an ALWAYS in `vdbeTakeBranch` enforces branch tagging).
  - F parse: `src/func.c:2127-2129` ("p is always non-NULL because sumStep() will have been called
    first"), `src/tokenize.c:811`, `src/expr.c:6660-6661` ("Existence of VDBE checked by caller"),
    `src/walker.c:172`, `src/date.c:1563`.
  - G planner: `src/where.c:5532-5536` ("ALWAYS() justification: ..."), `src/window.c:852-853`
    ("ALWAYS() due to the mallocFailed check on previous line"), `src/select.c:8170-8171`,
    `src/whereexpr.c:2068`.
  - H schema: `src/build.c:584-593` ("Justification of ALWAYS(); The index must be on the list of
    indices"), `src/vtab.c:636-638`, `src/trigger.c:1097-1108`, `src/attach.c:284`.
  - Count: 211 `ALWAYS(` in 42 files and 154 `NEVER(` in 40 files under src/, test files excluded
    (rg).
- **Check:** every defensive test that tests cannot reach uses `ALWAYS`/`NEVER` rather than a bare
  `if` (an uncoverable branch) or a bare `assert` (no release protection). Trace each operand: it
  must depend only on internal state, never on page bytes, schema text, SQL text or blob contents.
  Violations: a bare unreachable `if`, an `ALWAYS`/`NEVER` around a value read from disk, or a
  non-obvious one with no justification nearby.
- **Applies when:** the project measures branch coverage and wants release builds to survive
  internal bugs.
- **Don't apply when:** there is no coverage measurement (a plain assert plus check does), or the
  condition can be reached by input (it needs real error handling).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-INV-002: Never let an assert rely on the database file (or schema text, statistics, JSON) being well formed: write `assert( X || CORRUPT_DB )` for invariants a corrupt file could break, detect bad data at run time with a real `SQLITE_CORRUPT_*` or "malformed" error, and run the test harness with never-corrupt set by default so the asserts bite on good files.

- **Rationale:** the database file is untrusted input; crafted or torn files must produce an error,
  never an assertion failure or memory fault. `CORRUPT_DB` is false in ordinary tests, so debug
  builds still prove strong invariants on well-formed files, and only scripts that corrupt files on
  purpose turn it off.
- **Evidence:**
  - `src/sqliteInt.h:4495-4511`: the idiom explained and `#define CORRUPT_DB
    (sqlite3Config.neverCorrupt==0)`.
  - Stated: `AGENTS.md:79-81` ("Treat the database file as untrusted input").
  - C btree: `src/btree.c:1474`, `src/btree.c:1665`, `src/btree.c:1982`, `src/btree.c:2449`
    (relaxed asserts), each beside a runtime check returning `SQLITE_CORRUPT_*` (SQLITE-ERR-001).
  - E vdbe: `src/vdbe.c:2424`, `src/vdbeaux.c:4403`, `src/vdbemem.c:315`; `src/vdbe.c:3164-3175`
    (oversize record header detected at run time, `goto op_column_corrupt`);
    `src/vdbeaux.c:4842-4849` (corruption sets `errCode` and returns, then the softened assert).
  - D pager: `src/pager.c:4101`, `src/wal.c:3697` (`|| CORRUPT_DB`); `src/pager.c:1708-1717`
    (bad journal page or sector size stops playback); `src/wal.c:2376-2381` (impossible size gives
    `SQLITE_CORRUPT_BKPT`).
  - H schema: `src/build.c:4561-4564` (duplicate root page: "invalid rootpage",
    `SQLITE_CORRUPT_BKPT`), `src/insert.c:430-437` (malformed `sqlite_sequence` gives
    `SQLITE_CORRUPT_SEQUENCE`), `src/vacuum.c:43-52` (only CREATE/INSERT text from the schema is
    re-run, against attacks via a corrupted `sqlite_schema`), `src/analyze.c:1602-1608` (stat loader
    ignores NULL or unknown rows), `src/json.c:2157-2172` ("malformed JSON").
  - G planner: `src/where.c:1951` (`|| CORRUPT_DB`).
  - I test: `test/tester.tcl:2616-2620` (assume well-formed files, then `database_never_corrupt`),
    `src/test1.c:7675-7705` (`database_may_be_corrupt`/`database_never_corrupt` call
    `SQLITE_TESTCTRL_NEVER_CORRUPT`), `test/corrupt8.test:29`; all 23 `test/corrupt*.test` files
    call `database_may_be_corrupt` (rg).
  - Count: `CORRUPT_DB` appears 94 times in 11 non-test source files.
  - Doc drift noted: the tester.tcl comment names `database_can_be_corrupt`; the command is
    `database_may_be_corrupt`.
- **Check:** an assert whose operands derive from page bytes, record headers, schema text, stat
  rows or blob bytes includes `|| CORRUPT_DB` (or is not an assert at all) and is paired with a
  runtime check returning a corrupt/malformed error. A plain assert, or an `ALWAYS`/`NEVER`, on
  such a value is a violation; so is a corruption test that does not opt out of never-corrupt.
- **Applies when:** code parses persistent or external data that third parties can craft, yet wants
  strong debug checks on good data.
- **Don't apply when:** the data is produced and consumed inside one trusted process.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-INV-003: Assert preconditions at function entry (operand and index ranges, the exact set of allowed mode, flag and lock values and the allowed transitions, relationships between arguments, locks held), state them in the header comment, and keep every assert free of side effects, marking the rare exception.

- **Rationale:** the contract becomes an executable list checked on every debug and fuzz run, so a
  caller passing an illegal combination fails at the boundary, not deep inside. Asserts vanish in
  release builds, so a side effect inside one would change release behaviour.
- **Evidence:**
  - Stated: `AGENTS.md:241-245` ("an assert() expression must never have side effects").
  - D pager: `src/os_unix.c:1931-1938` (lock-transition rules (1)-(3) as comment and asserts) and
    the identical three asserts at `src/os_win.c:2371-2373`; `src/os_unix.c:5327-5330` (`flags` must
    be one of four combinations); `src/pager.c:2370-2371` (booleans are 0 or 1);
    `src/pcache.c:413`, `src/pcache.c:424`; `src/memdb.c:375-377`.
  - E vdbe: `src/vdbe.c:1253-1254` ("There are never any jumps to instruction 0", "Jumps must be
    in range"), `src/vdbe.c:683-684`, `src/vdbe.c:3092-3093` (register and cursor bounds),
    `src/vdbeaux.c:2722-2731`, `src/vdbemem.c:474-480`, `src/vdbeapi.c:478` (mutex held).
  - H schema: `src/fkey.c:1060-1061` ("Exactly one of regOld and regNew should be non-zero" then
    `assert( (regOld==0)!=(regNew==0) )`), `src/fkey.c:705-708`, `src/trigger.c:1548-1550`,
    `src/vtab.c:282-283` (all btree mutexes and the db mutex held), `src/delete.c:709-714`
    (numbered "Preconditions:" list in the header).
  - The one marked exception: `src/main.c:4487`
    (`assert( /*side-effects-ok*/ (x = va_arg(ap,int))!=0 )` in test-control code); the marker
    occurs once in src/ (rg).
- **Check:** a function taking an enum-like `int`, bit flags or indexes asserts the allowed values
  or range; a function needing a lock asserts it is held; documented preconditions have matching
  asserts. Any assert containing `=`, `++` or a mutating call without the marker is a violation,
  as is a switch over such an argument with a silent `default:` and no assert.
- **Applies when:** internal functions carry contracts the type system cannot express.
- **Don't apply when:** the function is a public entry point, where a violated precondition must
  return an error (SQLITE-API-003), or a real enum type already makes illegal values unrepresentable.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-INV-004: At the exit of a fallible routine, assert the result contract (return code, recorded error state and output pointers agree), and write such asserts, and asserts on values built by allocating code, so they also hold after OOM or a parse error (`|| db->mallocFailed`, `|| pParse->nErr`) rather than dropping them.

- **Rationale:** two error channels (return value and `pParse->nErr`/`mallocFailed`) can drift
  apart, so a statement fails with no message or succeeds with an OOM pending; one assert at the exit
  keeps them in step. Under fault injection constructors return partial results, so an assert
  without the escape clause would fire in OOM tests, while one with it still checks the invariant on
  every normal run.
- **Evidence:**
  - A api: `src/prepare.c:1014` (`assert( rc==SQLITE_OK || ppStmt==0 || *ppStmt==0 );  /* VERIFY:
    F13021 */`), `src/prepare.c:1054`, `src/legacy.c:54`.
  - B util: `src/os.c:327-339` (`*ppFile` set on every path, then
    `assert( *ppFile!=0 || rc!=SQLITE_OK )`).
  - D pager: `src/pager.c:6898-6902` (at the end of `sqlite3PagerRollback`, the state and the set of
    possible return codes asserted).
  - F parse: `src/expr.c:1360-1366` (`assert( db->mallocFailed )` where a NULL is accepted),
    `src/resolve.c:1561` (`assert( pParse->db->mallocFailed==0 || pParse->nErr!=0 )`).
  - G planner: `src/window.c:1187` (`assert( rc==SQLITE_OK || pParse->nErr!=0 )`),
    `src/select.c:9476-9477` (`mallocFailed` is 0 or 1 and implies `nErr`), `src/where.c:3350`,
    `src/select.c:8221-8222`; with escape clauses: `src/wherecode.c:368-369`,
    `src/wherecode.c:1360`, `src/where.c:1165`, `src/select.c:173`, `src/select.c:5661`,
    `src/window.c:1150-1152` (comment explains the mallocFailed reasoning).
- **Check:** a routine that returns an error code and also records errors on a context asserts
  their agreement before returning; a routine with out-pointers asserts pointer and code agree.
  Asserts on values produced by allocating code carry an explicit OOM or error escape. Violations:
  a failure path that records no error (the assert would catch it), an assert that fires under fault
  injection, or an assert deleted because it fired there.
- **Applies when:** errors travel by both return value and context, and fault-injection tests run
  with assertions on.
- **Don't apply when:** there is one error channel and allocation failure aborts the process.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-INV-005: Collect a structure's multi-field invariants in a debug-only checker function that returns true, call it only as `assert( check(p) )` at the entries and exits of operations that change the structure, and say in its comment that it is for assert() only.

- **Rationale:** one function states the whole invariant, is checked where the structure changes,
  and costs nothing in release builds; the name in the assert tells the reader what must hold. The
  comment keeps it out of production logic.
- **Evidence:**
  - C btree: `src/btree.c:205-207` and `src/btree.c:300-302` ("only used as part of an assert()
    statement"), `src/btree.c:4954-4958`, `src/btree.h:417-421` (mutex-held checkers declared only
    under `!NDEBUG`, "used inside assert() statements only").
  - D pager: `src/pager.c:840-847` (`assert_pager_state`, "Usage: assert( assert_pager_state(pPager)
    )"), used at `src/pager.c:2126`, `src/pager.c:4375`, `src/pager.c:6329`;
    `src/pcache.c:130-140` (`sqlite3PcachePageSanity`, "for use inside of assert() statements
    only"), used at `src/pcache.c:543`, `src/pcache.c:595`; `src/os_unix.c:5261-5269`
    (`assertLockingArrayOk`), used at `src/os_unix.c:5479`; `src/wal.c:2554-2558`
    (`walAssertLockmask`) with the `1` fallback at `src/wal.c:2589`.
  - E vdbe: `src/vdbe.c:652-655` (`checkSavepointCount`, "only called from within an assert()"),
    `src/vdbemem.c:26-33` (`sqlite3VdbeCheckMemInvariants`), `src/vdbeaux.c:2282-2284`
    (`sqlite3VdbeFrameIsValid`).
- **Check:** each struct with invariants across several fields has a checker inside
  `#ifdef SQLITE_DEBUG`/`#ifndef NDEBUG` that returns true on success and appears only as
  `assert( f(...) )` at mutators. A violation is a complex mutator with no invariant check, a checker
  with side effects, one compiled into release builds, or one called outside an assert.
- **Applies when:** structures have invariants across several fields (lists plus counts, state
  enums plus lock levels).
- **Don't apply when:** the invariant is a single field already enforced by the type, or the check
  must also run in release builds.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-INV-006: In debug builds, recompute a fast, cached or hard-to-get-right result by an independent slower path and assert that the two agree.

- **Rationale:** specialised parsers, optimised comparisons, incremental masks and binary searches
  duplicate slower logic known to be correct. Checking them against it on every debug run catches
  divergence as soon as it happens, at no release cost.
- **Evidence:**
  - C btree: `src/btree.c:1440-1446` (comment: the value must equal a full parse, "an assert() at
    the bottom of this function verifies") with `src/btree.c:1474`; the same in another variant at
    `src/btree.c:1589`; `src/btree.c:8040-8041` (`editPage` memcmps cells against the source).
  - E vdbe: `src/vdbeaux.c:4358-4370` (`vdbeRecordCompareDebug` deserialises and compares with the
    slow primitives "to ensure that the optimized code in sqlite3VdbeRecordCompare() returns results
    with these two primitives").
  - G planner: `src/whereexpr.c:1280-1286` (recomputes `prereqAll` with `sqlite3WhereExprUsageNN`
    and asserts on mismatch), `src/where.c:1921-1924` ("check that the binary search code above
    found the right answer. This block serves no purpose other than to invoke the asserts"),
    `src/select.c:9479-9484` ("Internal self-checks", walking AggInfo).
  - H schema: `src/json.c:2148-2152` (with `bJsonSelfcheck`, every parsed blob must pass
    `jsonbValidityCheck`), `src/build.c:4684-4686` (verifies the reordered index list).
- **Check:** each specialised parser, cache or incremental computation has a `#ifdef SQLITE_DEBUG`
  cross-check against the general computation nearby. A violation is a new fast path with no
  independent check anywhere.
- **Applies when:** a result is computed by a fast but intricate method and a slow obvious method
  exists.
- **Don't apply when:** the check would be as complex as the code, or too slow even for debug runs.
- **Strength:** core (verified in C, E, G, H)
- **Basis:** both (`src/btree.c:1440-1443`, `src/where.c:1921-1923`)
- **Transfer:** any language

### SQLITE-INV-007: Wrap debug-only code and data (assert-support variables, bookkeeping fields, test counters, checker functions) in `SQLITE_DEBUG`/`SQLITE_TEST` blocks or the `VVA_ONLY()`/`TESTONLY()` macros, with no-op fallbacks at call sites, so release builds carry neither the code nor the fields.

- **Rationale:** tests and asserts can count I/O, track registers, or capture a return value just
  to assert on it, without adding size, branches or unused-variable warnings to release builds.
- **Evidence:**
  - A api: `src/sqliteInt.h:514-523` (`TESTONLY`, defined when `!NDEBUG || SQLITE_COVERAGE_TEST`,
    "needed to support the arguments within testcase() and assert() macros"),
    `src/sqliteInt.h:525-536` (`VVA_ONLY`, setup for a later assert, "Verification, Validation, and
    Accreditation"), `src/prepare.c:133` with `src/prepare.c:165`
    (`TESTONLY(rcp = ) sqlite3Prepare(...)`).
  - C btree: `src/btree.c:4247`, `src/btree.c:4252` (`VVA_ONLY` variables),
    `src/backup.c:583-586` (`TESTONLY( rc2 = )` then `assert( rc2==SQLITE_OK )`).
  - D pager: `src/pager.c:721-730` (I/O counters under `SQLITE_TEST`, `PAGER_INCR(v)` no-op
    otherwise), `src/pager.c:5699`, `src/pcache1.c:680`, `src/wal.c:680`, `src/wal.c:1124`,
    `src/pager.h:251-256` (`disable_simulated_io_errors()` with a no-op macro).
  - F parse: `src/expr.c:8180-8186` (debug loop asserting a register is not already free),
    `src/expr.c:8266-8272` (helper "only call from within assert()"), `src/tokenize.c:611`,
    `src/func.c:2187-2190` (`bInverse` field exists only in debug builds), `src/func.c:1471-1474`.
  - Count: 33 `VVA_ONLY(` in 8 files and 14 `TESTONLY(` in 6 files (non-test sources, rg).
- **Check:** struct fields, globals and variables whose only reader is an assert, testcase or test
  harness sit in a debug/test conditional or one of the macros, with a no-op form where they are
  used. A violation is a counter or debug field present in release builds that release code never
  reads, an unused-variable warning in release builds, or an assert calling an always-compiled
  helper used nowhere else.
- **Applies when:** debug and release builds are both supported and the release binary must stay
  lean.
- **Don't apply when:** asserts stay on in production, or test and release builds are one artefact
  by policy.
- **Strength:** core
- **Basis:** both (`src/sqliteInt.h:514-531`)
- **Transfer:** C-family

### SQLITE-INV-008: Assert, next to the code that depends on it, every numeric relationship between constants that the code relies on: consecutive codes, enum order used as an index, equal values across code families, flag aliases, and LogEst literals.

- **Rationale:** arithmetic and table lookups on enum values (`op-TK_GT`, `pColl += enc-1`, a
  bitmask built by shifting a token difference, a flag XOR) silently break if someone renumbers a
  family. The adjacent assert turns that into an immediate failure, and for LogEst literals it
  records the plain number the constant stands for.
- **Evidence:**
  - A api: `src/main.c:2006-2016` (`assert( SQLITE_FUNC_UNSAFE==SQLITE_INNOCUOUS )` before
    `extraFlags ^= SQLITE_FUNC_UNSAFE`), `src/main.c:3647-3649` (open-flag values asserted before
    `1<<(flags&7)`), `src/main.c:3089-3093` (each `aHardLimit[]` slot against its index),
    `src/callback.c:166` (`SQLITE_UTF8==1 && ...` before `pColl += enc-1`), `src/status.c:369-370`,
    `src/sqliteInt.h:1890` ("Value constraints (enforced via assert())").
  - F parse: `src/expr.c:5712-5717` (`assert(TK_LT==OP_Lt)` and the other five comparisons),
    `src/expr.c:3725`, `src/resolve.c:1452-1453`, `src/resolve.c:2306` (`EP_Agg==NC_HasAgg`),
    `src/func.c:85-89` (`SQLITE_INTEGER==1` ... `SQLITE_NULL==5` before indexing by type).
  - G planner: `src/whereInt.h:617-620` (`WO_LT (WO_EQ<<(TK_LT-TK_EQ))`), `src/whereexpr.c:100-106`,
    `src/whereexpr.c:126-131` (asserts before `((op-TK_GT)^2)+TK_GT`), `src/where.c:1680-1688`
    ("possible only because the WO_ and SQLITE_INDEX_CONSTRAINT_ codes are identical"); LogEst:
    `src/where.c:2015`, `src/where.c:2300-2303`, `src/where.c:3441`, `src/select.c:2608`,
    `src/select.c:8920-8921`.
  - H schema: `src/build.c:1412` (`nRowLogEst = 200; assert( 200==sqlite3LogEst(1048576) );`),
    `src/vtab.c:1409-1410` (OE_* values before the `aMap[]` lookup), `src/json.c:4958`.
- **Check:** find arithmetic on enum or flag constants, tables indexed by an enum, values of one
  family used as another, and literal LogEst constants; each needs an adjacent assert pinning the
  relation. A violation is a shift, subtraction, cast between families or table lookup that depends
  on numbering with no assert, or a bare LogEst literal.
- **Applies when:** integer constants are deliberately numbered so arithmetic converts between them.
- **Don't apply when:** the language has typed enums with exhaustive matching and no arithmetic on
  them.
- **Strength:** core
- **Basis:** both (`src/sqliteInt.h:1890`, `src/where.c:1680-1682`)
- **Transfer:** any language

### SQLITE-INV-009: When a predicate is only a conservative approximation, document which direction of error is safe ("when in doubt return X"; false positives cost speed, false negatives give wrong answers, or the reverse) and make the implementation err that way.

- **Rationale:** an optimisation may lose speed but never correctness. Stating the safe side lets
  reviewers check each uncertain branch against it, and tells whoever later tightens the predicate
  which mistake corrupts data.
- **Evidence:**
  - F parse: `src/expr.c:2882-2884` ("false positives will yield incorrect answers. So when in
    doubt, return 0"), `src/expr.c:3294-3300` ("So when in doubt, return TRUE"),
    `src/expr.c:3338-3341`, `src/expr.c:5198-5200`, `src/expr.c:7383-7385`, `src/expr.c:7436-7438`
    ("False positives ... are deadly"), `src/resolve.c:842-846` (colUsed may over-approximate but
    never exceed the column count).
  - G planner: `src/whereexpr.c:1062-1065` ("No harm comes from returning 0. But if 1 is returned
    when it should not be, then incorrect answers might result"), `src/wherecode.c:392-398`
    ("We would get the correct results if nothing were ever disabled ... If we disabled in (1),
    we'd get the wrong answer"), `src/select.c:9168-9170`.
  - H schema: `src/update.c:100-102` and `src/update.c:130-132` ("False-positives are a performance
    degradation, but false-negatives can result in a corrupt index"), `src/insert.c:1099-1101`.
- **Check:** every helper whose result lets work be skipped has a header comment naming the safe
  answer, and every uncertain or unhandled branch returns it. A violation is an optimisation
  predicate with no stated safe direction, or one that returns the unsafe value on an unhandled case.
- **Applies when:** planners, compilers, caches or any code that skips work on the strength of an
  approximate proof.
- **Don't apply when:** the predicate is exact by construction.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### SQLITE-INV-010: Give a switch's default branch, or an unexpected-value path, a harmless result in release builds (a no-op, a NULL value, a "not the same" answer) while an assert naming the expected values still stops debug builds.

- **Rationale:** a bug should cost a safe, possibly slower or emptier, answer in production, never a
  crash or uninitialised output, while developers still see it in testing.
- **Evidence:**
  - F parse: `src/expr.c:5639-5646` ("Make NULL the default case so that if a bug causes an illegal
    Expr node to be passed into this function, it will be handled sanely and not crash. But keep
    the assert()"), `src/expr.c:7089-7097` (`sqlite3ExprCompare` returns 2, "not the same", "just to
    be safe" when it cannot prove equality), `src/func.c:1209-1211` (default asserts NULL and
    appends "NULL").
  - B util: `src/printf.c:1151-1153` (default asserts `etINVALID` and returns, emitting nothing).
  - E vdbe: `src/vdbe.c:9656-9659` (default opcode case asserts OP_Noop/OP_Explain and does
    nothing).
  - G planner: `src/select.c:1629-1631` (default asserts `SRT_Discard` and discards).
- **Check:** `default:` branches and unexpected-value paths produce a conservative result plus an
  assert, not undefined behaviour, uninitialised output, or a bare `assert(0)` that falls through
  in release.
- **Applies when:** the software runs unattended where a crash is worse than a degraded answer.
- **Don't apply when:** continuing silently would corrupt persistent data; fail with an error
  instead.
- **Strength:** core (verified in B, E, F, G)
- **Basis:** both (`src/expr.c:5640-5643`)
- **Transfer:** any language

### SQLITE-INV-011: In debug builds, replace no-op or system implementations of a contract (mutexes, the allocator) with checking versions behind the same interface that track usage and assert correct use.

- **Rationale:** a single-threaded build with no-op mutexes would hide enter/leave imbalance; the
  debug build counts entries, so lock misuse is caught even where locks do nothing. The debug
  allocator does the same for memory.
- **Evidence:**
  - `src/mutex_noop.c:70-75`: "error checking is provided for testing and debugging purposes. The
    mutexes still do not provide any mutual exclusion."
  - `src/mutex_noop.c:163-186`: the count is asserted on enter, try and leave.
  - `src/mutex_unix.c:27-36`: `nRef` and `owner` kept under `SQLITE_DEBUG` (or home-grown
    recursive mutexes).
  - `src/mutex_w32.c:61-65` and `src/mutex_w32.c:348-353`: the same fields, checked on leave.
  - `src/mem2.c:12-21`: a drop-in debug allocator with guards and backtraces.
- **Check:** for every stub or production implementation of a pairing or ownership contract, debug
  builds verify the contract. A no-op stub that silently accepts unbalanced calls in debug builds is
  a violation.
- **Applies when:** a contract can be broken without visible effect in some configurations.
- **Don't apply when:** the checking itself would change timing enough to hide the bugs under study.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## CTL: Function shape and control flow

### SQLITE-CTL-001: Give a function that acquires resources one cleanup label at its end, named for the function or the outcome (`exec_out`, `btree_open_out`, `end_playback`, `malloc_failed`), reached by `goto` from every failure point; release locks and memory only there, and return early only before anything is acquired.

- **Rationale:** C has no `finally`. One exit path releases what was acquired in one place and a fixed
  order, so a newly added failure branch cannot forget to free, finalize or unlock; this matters most
  for mutexes and file locks. With several page references held at once (btree, pager), it is the
  only way to make release-on-error auditable. Asserts at the label can state the error state every
  path must reach.
- **Evidence:**
  - `src/legacy.c:77`, `:93`, `:106` → `src/legacy.c:123` [A]: `goto exec_out`.
  - `src/loadext.c:620`, `:624`, `:637` → `src/loadext.c:722` [A]: `extension_not_found`.
  - `src/table.c:60`, `:71`, `:92` → `src/table.c:101` [A]: `malloc_failed`.
  - `src/main.c:3617-3618` and `src/main.c:3753` [A]: `opendb_out`; `src/prepare.c:892`: `end_prepare`.
  - `src/bitvec.c:411` → `src/bitvec.c:489` [B]: `goto bitvec_end` frees everything.
  - `src/btree.c:2835` (`btree_open_out`), `:3495` (`page1_init_failed`), `:6882`
    (`end_allocate_page`), `:9135` (`balance_cleanup`), `:11474` (`integrity_ck_cleanup`) [C];
    `src/backup.c:798` (`copy_finished`), `src/dbpage.c:446` (`update_fail`).
  - `src/pager.c:2716` (`delsuper_out`), `:3032` (`end_playback`), `:6775` (`commit_phase_one_exit`) [D];
    `src/wal.c:1648` (`recovery_error`), `src/wal.c:2479` (`walcheckpoint_out`);
    `src/os_unix.c:2092` (`end_lock`, releases `pLockMutex`), `:5100` (`shm_open_err`), `:5250`
    (`shmpage_out`); `src/memdb.c:844` (`serialize_out`), `:915` (`end_deserialize`).
  - `src/os_unix.c:1921-1928` [D]: "Don't use the end_lock: exit path, as unixEnterMutex() hasn't
    been called yet", then an early `return SQLITE_OK` before acquisition.
  - `src/vdbeaux.c:5303-5308` [E]: `idx_rowid_corruption:` frees the Mem; `src/vdbeapi.c:2459`
    (`preupdate_old_out`); `src/vdbeblob.c:366` (`blob_open_out`); `src/vdbemem.c:2006` (`no_mem`).
  - `src/func.c:300-306` [F]: `endInstr:` frees both duplicates, `endInstrOOM:` reports OOM and jumps
    back to it; `src/func.c:1309`, `src/func.c:1507-1511`; `src/expr.c:4691-4695`
    (`sqlite3ExprCodeIN_finished` / `_oom_error` free `aiMap` and `zAff`); `src/resolve.c:719`,
    `:803` → `:860` (`lookupname_end`); `src/date.c:145` (`end_getDigits` runs `va_end`).
  - `src/select.c:9475-9477` [G]: `select_end:` asserts `mallocFailed` implies `nErr` before freeing;
    `src/where.c:7716-7727`: `whereBeginError:` restores `nQueryLoop` and frees `pWInfo`, reached from
    nine `goto whereBeginError` sites (7125 … 7671); `src/where.c:1342` (`end_auto_index_create`);
    `src/window.c:1311-1314` (`windowAllocErr`).
  - `src/insert.c:1687`, `src/build.c:4664`, `src/attach.c:442`, `src/vacuum.c:139`,
    `src/alter.c:284` [H]: `insert_cleanup`, `exit_create_index`, `attach_end`, `build_vacuum_end`,
    `exit_rename_table`.
  - Search: in src/*.c excluding test files, a bare generic label (`out:`, `end:`, `exit:`,
    `cleanup:`, `error:`, `fail:`, `done:`) occurs once, `out:` at `src/main.c:2155`.
- **Check:** In a function that takes a mutex or lock, allocates, or holds page references, every
  failure after the first acquisition goes to the end label; there is no early `return` between
  acquisition and release; the label name says which function or outcome it serves. Violations: a
  `return rc;` between `sqlite3_mutex_enter` and `sqlite3_mutex_leave`, or one that skips a
  `releasePage`/`sqlite3_free` the label would have done; duplicated release code before several
  returns. (The bytecode interpreter's own exit structure is SQLITE-CTL-005.)
- **Applies when:** C, or any language without destructors, `defer` or `finally`, where a function
  holds several resources and has several failure points.
- **Don't apply when:** The language has RAII, `defer`, `finally` or `with`; use those.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### SQLITE-CTL-002: Select per-variant or per-mode behaviour once by storing a function pointer or methods table in the object (`xParseCell`, `xGet`, `pMethods`, `xCompare`), not by testing a type byte or mode flag on every call.

- **Rationale:** The variant is fixed for long stretches (a page's type, a pager's error state, a
  sorter's key type) while the operation runs in inner loops. Choosing once moves the branch off the
  hot path and puts every behaviour difference at one switch point.
- **Evidence:**
  - `src/btree.c:2067-2068`, `:2075-2076`, `:2092-2093`, `:2098-2099` [C]: `decodeFlags` assigns
    `xCellSize`/`xParseCell` per page type; callers go through them, e.g. `src/btree.c:1598`,
    `src/btree.c:6236`.
  - `src/pager.c:1045-1050` [D]: `setGetterMethod` points `xGet` at `getPageError`, `getPageMMap` or
    `getPageNormal`; `src/pager.c:2016-2019`: entering the error state re-runs it.
  - `src/memjournal.c:145-151`, `src/memjournal.c:380`, `src/memjournal.c:430-431` [D]: an in-memory
    journal re-opens itself in place as a real file on spill, swapping `pMethods`; the mode is
    identified by comparing `pMethods`.
  - `src/os_kv.c:964-974` [D]: separate io_methods tables for journal and database handles instead of
    an `isJournal` test in each method; `src/os_kv.c:349-354`: the kvvfs method indirection so WASM
    builds can swap the record I/O.
  - `src/vdbesort.c:1556-1565` with `src/vdbesort.c:1582` and `src/vdbesort.c:2693-2695` [E]:
    `vdbeSorterGetCompare` picks an int/text/real/general comparator once and stores it in
    `pTask->xCompare`.
  - `src/vdbeaux.c:5188-5207` [E]: `sqlite3VdbeFindCompare` returns a specialised record comparator
    once per search; `src/btree.c:6030-6042` [C] calls through the passed `xRecordCompare`.
- **Check:** Look for a mode flag or type byte tested at the top of many methods of one object, or
  inside a hot loop. That is a violation when the mode changes rarely compared with how often the
  methods run.
- **Applies when:** A type tag or mode is fixed per object (or changes rarely) and is consulted in
  inner loops.
- **Don't apply when:** The mode changes per call, or there are only two cases on a cold path.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-CTL-003: Turn recursion on a chain of single children into a loop with a restart label (or `continue`), and recurse only on the smaller part, so stack depth stays bounded on hostile input.

- **Rationale:** Fuzzed or attacker-supplied SQL can nest unary operators (`- - - - x`), compound
  SELECTs or skewed structures without bound; recursing on each link would overflow the C stack.
  Looping on the only (or right-hand) child and recursing on the smaller half keeps depth O(log n) or
  bounded by a separate limit.
- **Evidence:**
  - `src/expr.c:1529` with `src/expr.c:1564-1567` [F]: `exprDeleteRestart:`; "Avoid unnecessary
    recursion on unary operators", `goto exprDeleteRestart`.
  - `src/expr.c:6064`, `src/expr.c:6070` [F]: `goto expr_code_doover; /* 2018-04-28: Prevent deep
    recursion. */` (6070 adds "OSSFuzz").
  - `src/walker.c:68-79` [F]: `while(1)` loop that recurses on `pLeft` but follows `pRight` with
    `continue`.
  - `src/func.c:3158-3168` [F]: "Recurse on the smaller partition only ... stack depth will not
    exceed O(log(n)) ... Loop without recursion for the larger partition."
  - `src/select.c:82-85` [G]: `clearSelect` iterates the `pPrior` chain of a compound SELECT in a
    `while( p )` loop instead of recursing per link.
  - `src/dbstat.c:599` with `src/dbstat.c:669` [C]: `statNextRestart:` reached by
    `goto statNextRestart; /* Tail recursion */`.
- **Check:** Recursive tree functions loop on at least one child (the right or the only child), or
  recurse only on the smaller part. Violation: a routine that recurses on both children of a unary or
  right-leaning node type that SQL can nest without bound. The G and C instances show the loop form
  without a stated depth rationale; the explicit hostile-input reasoning is in F.
- **Applies when:** Recursion depth is driven by untrusted input.
- **Don't apply when:** Depth is already bounded by an enforced small limit.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-CTL-004: Mark deliberate control-flow oddities: end a non-empty fall-through case with `/* no break */ deliberate_fall_through`, and write a loop left only by `break` as `while( 1 /*exit-by-break*/ )`.

- **Rationale:** Readers, and compilers with `-Wimplicit-fallthrough`, can tell a deliberate
  fall-through or endless loop from a bug. The macro expands to `__attribute__((fallthrough))` where
  supported and to nothing elsewhere.
- **Evidence:**
  - `src/sqliteInt.h:143-153` [A]: "Macro to disable warnings about missing "break" at the end of a
    "case"", defined via `__has_attribute(fallthrough)`.
  - `src/printf.c:440`, `src/printf.c:444` [B]: `/* no break */ deliberate_fall_through`.
  - `src/vdbe.c:1322`, `src/vdbe.c:1332` [E]; `src/vdbeaux.c:959-960` [E].
  - `src/tokenize.c:431`, `src/expr.c:5502-5503` [F].
  - `src/json.c:2102-2103` [H].
  - Search: `deliberate_fall_through` is used 40 times in 11 .c files (vdbe.c 12, expr.c 10,
    insert.c 4, tokenize.c 4, json.c 2, printf.c 2, vdbeaux.c 2, fkey.c, resolve.c, status.c, window.c).
    A search for "fall through/thru" comments without the macro found only empty-case stacks
    (`src/date.c:1556`, which need no marker), prose about generated bytecode, or if/else flow
    (`src/expr.c:7134`, `src/window.c:3181`), not unmarked switch fall-through.
  - Exit-by-break: `src/random.c:114`, `src/util.c:1533` [B]; `src/btree.c:7740`, `src/btree.c:7828` [C];
    `src/vdbe.c:3593`, `src/vdbe.c:3912`, `src/vdbeaux.c:4853` [E]; `src/expr.c:48`, `src/expr.c:809`
    (`1 /*Loop exits by "break"*/`), `src/func.c:132` [F]; `src/select.c:7755` [G]; `src/json.c:786`,
    `src/json.c:1817` [H]. 16 such loops in non-test src/*.c.
- **Check:** Every `case` with a body that does not end in `break`/`return`/`goto`/`continue` carries
  `deliberate_fall_through`; every constant-true loop condition carries a comment saying how it
  exits. Violation: a silent fall-through or an unannotated `while(1)`.
- **Applies when:** C or C++ code with switch statements and compiler warnings turned on.
- **Don't apply when:** The language forbids implicit fall-through.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-CTL-005: Implement the bytecode interpreter as one switch with one flush-left `case` per opcode, use `goto` into shared tails only where a comment justifies it by measured speed, and route every opcode failure through shared labels to a single exit.

- **Rationale:** A single switch compiles to a jump table; flush-left cases save six columns over
  thousands of lines and keep the format the opcode generator scripts parse. Shared tails avoid
  repeating the interrupt and jump code per opcode. A single exit (`vdbe_return`) guarantees b-tree
  mutexes taken at the top are released.
- **Evidence:**
  - `src/vdbe.c:1082-1115` [E]: the flush-left convention stated, and that the makefile generates
    opcodes.h/opcodes.c by scanning "case OP_" lines: "Do not deviate from the formatting style".
  - `src/vdbe.c:9662-9667` [E]: closing marker restoring normal indentation.
  - `src/vdbe.c:1152-1157` [E]: the `goto` is "not due to sloppy coding habits ... about 1.5% faster
    according to valgrind".
  - `src/vdbe.c:1250-1256` [E]: `jump_to_p2`, the shared jump tail.
  - `src/vdbe.c:1325-1333` [E]: `case 255` so the jump table covers every `u8` value.
  - `src/vdbe.c:998-999` [E]: "Errors are detected by individual opcodes, with an immediate jumps to
    abort_due_to_error"; `src/vdbe.c:9712`: `abort_due_to_error:`.
  - `src/vdbe.c:9791-9800` [E]: `too_big:` and `no_mem:` set the error then `goto abort_due_to_error`.
  - `src/vdbe.c:9753-9756` [E]: "This is the only way out of this procedure", `vdbe_return:`.
- **Check:** New opcodes are cases in the same switch at column 0 with the comment format the
  generator expects. A new `goto` into another case's body has a justification comment. Opcode
  failures set `rc` and jump to a shared label, never `return` from inside the switch.
- **Applies when:** Bytecode interpreters and other hot dispatch loops.
- **Don't apply when:** Ordinary code; use functions.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

## STA: State and reentrancy

### SQLITE-STA-001: Beside every struct or global shared between threads, write which mutex guards which fields, which fields never change after creation, and the order in which mutexes must be taken.

- **Rationale:** With several lock levels (`sqlite3.mutex`, `BtShared.mutex`, static global mutexes,
  per-inode and per-shm mutexes) the comment is the only record of which lock a field access needs.
  Lock discipline becomes reviewable, and a new field cannot be added without deciding its protection.
- **Evidence:**
  - `src/notify.c:34-40` [A]: the blocked list "may only accessed while the STATIC_MAIN mutex is held".
  - `src/sqliteInt.h:1852-1854` [A]: unlock-notify fields "protected by the STATIC_MAIN mutex, not by
    sqlite3.mutex".
  - `src/status.c:33-37` [A]: a table saying which of two mutexes protects each statistic.
  - `src/loadext.c:786-787` [A]: auto-extension list "shared across threads. The
    SQLITE_MUTEX_STATIC_MAIN mutex must be held".
  - `src/btreeInt.h:270-271` (MemPage under `pBt->mutex`), `:339-343` (Btree under `sqlite3.mutex`,
    with the exception), `:400-405` (BtShared, with `nRef`/`pNext` under the main mutex and
    write-once fields), `:516-517` (BtCursor) [C]; `src/btree.c:82` [C].
  - `src/backup.c:44-50` [C]: "THREAD SAFETY NOTES" on which entry points take which mutexes.
  - `src/os_unix.c:1308-1323` [D]: "Mutex rules" (1)-(3) list fields per mutex and the unchanging
    fields, plus "Deadlock prevention"; `src/os_unix.c:889-898`: OK/ERROR lock-order table.
  - `src/os_unix.c:4543-4555`, `src/os_unix.c:4604-4608` [D]: unixShmNode and unixShm: fields under
    the global mutex, read-only fields, the rest under `pShmMutex`.
  - `src/memdb.c:50-67`, `src/memdb.c:95` [D]: "Access rules for shared MemStore objects".
  - `src/pcache1.c:204-209` [D]: which PCache1 fields are write-once and which need the group mutex.
  - `src/os_win.c:3014` [D]: "winShmMutexHeld() must be true while reading or writing this list".
- **Check:** Every struct or global reachable from more than one thread has a protection comment
  covering all its fields (or naming the exceptions). Violations: a new shared field outside every
  documented group; a field accessed under a different lock than documented; two mutexes taken in
  opposite orders in different functions.
- **Applies when:** Data is shared across threads under more than one lock.
- **Don't apply when:** The data is single-threaded or immutable, or a language-level ownership
  system (Rust's `Mutex<T>`) already enforces it.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### SQLITE-STA-002: Begin every internal function that relies on a caller-held lock with `assert( sqlite3_mutex_held(...) )`, assert `sqlite3_mutex_notheld(...)` before taking a non-recursive one, and use the held/notheld predicates only inside asserts or debug-only helpers.

- **Rationale:** Locking rules are invisible in C signatures. The comments of SQLITE-STA-001 become
  checks: debug builds catch a missing lock, or a self-deadlock, at the function that depends on it,
  at no cost in release builds. The predicates may be racy on some platforms, so they are declared
  assert-only.
- **Evidence:**
  - `src/mutex.c:361-369` [B]: under `#ifndef NDEBUG`, "intended for use inside assert() statements";
    `src/mutex_unix.c:68-83`: "intended for use only inside assert() statements ... there might be race
    conditions".
  - `src/malloc.c:249`, `src/malloc.c:424`, `src/malloc.c:655`, `src/mem3.c:150`, `src/mem5.c:173`,
    `src/os.c:396`, `src/utf.c:246` [B]: entry asserts; `src/malloc.c:896-901` explains why
    `sqlite3ApiExit` needs the mutex.
  - `src/notify.c:31-32` with `src/notify.c:85`, `:100` [A]: `assertMutexHeld()` macro and its use;
    `src/status.c:73-74`, `src/loadext.c:755`, `src/prepare.c:103`, `src/main.c:1994` [A].
  - `src/btmutex.c:28-30`, `src/btmutex.c:43-45` [C]: lock/unlock assert notheld/held and the
    connection mutex; `src/btree.c:2428`, `src/btree.c:3029`, `src/btree.c:4753`
    (`assert( sqlite3BtreeHoldsMutex(p) )`); `src/backup.c:317`, `:704`, `:740`.
  - `src/pcache1.c:463`, `:504`, `:570`, `:612` [D]: held; `src/pcache1.c:373`: `notheld` before an
    allocation that may release memory; `src/os_unix.c:902`: `notheld( unixBigLock )  /* Not a
    recursive mutex */`, `src/os_unix.c:906`: held on leave; `src/os_unix.c:1477`, `:1494-1495`;
    `src/os_win.c:3120`.
  - `src/vdbeapi.c:478`, `src/vdbemem.c:227`, `src/vdbemem.c:392`, `src/vdbeaux.c:3891` [E].
  - `src/vtab.c:283`, `src/vtab.c:321` [H].
  - Search: `sqlite3_mutex_held`/`_notheld` appear 200 times in 25 .c files (btree.c 63, vdbeapi.c 24,
    vdbemem.c 20, btmutex.c 12, malloc.c 10, mem3.c 10, prepare.c 9 ...). Every non-assert use is the
    body of a debug-only helper that is itself used in asserts: `src/btmutex.c:216-225`
    (`#ifndef NDEBUG`, "used inside assert() statements only"), `src/btree.c:546-552`,
    `src/os_unix.c:909-911`, `src/os_win.c:2950`.
- **Check:** For each function whose comment says a mutex "must be held", or that touches state
  documented under SQLITE-STA-001 without taking the lock itself, look for the held assert in its
  first lines (static helpers called only from such a function may rely on the caller's assert).
  Before acquiring a non-recursive mutex, look for a notheld assert. Violations: the comment without
  the assert; a held/notheld call in release-compiled logic.
- **Applies when:** Functions depend on locks taken by their callers and lock ownership can be queried.
- **Don't apply when:** Locking is scoped inside each function (guard objects), so ownership is
  structural, or ownership cannot be queried cheaply.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-003: Track an object's lifecycle in one explicit, documented state field (`eOpenState`, `eVdbeState`, cursor `eState`, pager `eState`), check or assert it on entry to each operation, and for caller-visible handles use magic values that differ from each other and from zero in at least three bits.

- **Rationale:** An explicit state machine makes illegal call orders (bind while running, use after
  close, write in the error state) detectable at the call that breaks the protocol. Ordering states so
  that "needs attention" values sort last lets one comparison catch them. For handles passed through
  foreign code, a freed or random pointer is unlikely to hold a valid state byte and a single bit flip
  cannot turn one state into another.
- **Evidence:**
  - `src/sqliteInt.h:2018-2027` [A]: `SQLITE_STATE_OPEN 0x76` etc.: "randomly selected such that a
    minimum of three bits must change to convert any number to another or to zero".
  - `src/util.c:1933-1962` [B]: `sqlite3SafetyCheckOk`/`SickOrOk` validate `eOpenState`;
    `src/main.c:1298`, `src/main.c:2763`, `src/legacy.c:43` [A]: close/errmsg accept SICK or OK, exec
    requires OK; `src/main.c:3500`, `:3698`, `:1348`, `:1508`: transitions BUSY → OPEN → ZOMBIE/CLOSED.
  - `src/btreeInt.h:573-607` [C]: each cursor state documented, with REQUIRESEEK and FAULT ordered last;
    `src/btree.c:932-935`: `restoreCursorPosition` tests `eState>=CURSOR_REQUIRESEEK`;
    `src/btree.c:5641-5645`, `src/btree.c:9601-9605`: entry checks in `moveToRoot` and Insert.
  - `src/vdbeInt.h:549-555` [E]: `VDBE_INIT/READY/RUN/HALT_STATE`; `src/vdbeaux.c:2661-2663`,
    `:2725`, `:3433`: entry asserts; `src/vdbeaux.c:3395-3397`: halt is "the only way to move" to HALT;
    `src/vdbeapi.c:1751-1756`: bind on a non-READY statement is MISUSE.
  - `src/pager.c:134-140` [D]: the documented seven-state diagram; `src/pager.c:847`
    (`assert_pager_state`, used 30 times in pager.c); `src/pager.c:2016-2019`: an IOERR/FULL moves the
    pager to `PAGER_ERROR`; `src/pager.c:6333`, `:6571`, `:5933`: entry points return the stored
    `errCode`.
- **Check:** Every function that changes the state field asserts the prior state; public functions
  that require a state check it at run time; internal ones assert it. For caller-visible handle types
  the state encodings are non-trivial (not 0/1/2). Violations: a new state value inserted out of the
  documented order; a transition without a prior-state assert; a caller-visible handle whose state
  enum starts at 0.
- **Applies when:** Objects with a non-trivial lifecycle, iterators over structures that can change
  underneath them, or opaque handles passed through foreign code.
- **Don't apply when:** Stateless helpers, or handles the runtime keeps from dangling.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-004: When a setting changes how SQL compiles (authorizer, encoding, function or collation definitions, flag pragmas, attached databases, schema, statistics), expire prepared statements (`sqlite3ExpirePreparedStatements` or an emitted `OP_Expire`) so they recompile.

- **Rationale:** Prepared statements bake settings into bytecode. Expiring them forces a re-prepare on
  the next step, so a new setting cannot be silently bypassed by a statement compiled under the old one.
- **Evidence:**
  - `src/auth.c:81` [A]: `sqlite3_set_authorizer`; `src/callback.c:188` [A]: `sqlite3SetTextEncoding`;
    `src/main.c:1041` [A]: a db_config flag changed; `src/main.c:2072`: function redefinition (and
    `src/main.c:2066-2070` refuses it while statements are active); `src/main.c:2957`: collation
    redefinition.
  - `src/vdbeaux.c:5420-5436` [E]: `sqlite3ExpirePreparedStatements` documented: "Removing user-defined
    functions or collating sequences, or changing an authorization function are the types of things that
    make prepared statements obsolete"; `src/vdbe.c:4178-4179`, `src/vdbe.c:7531-7532`: schema change
    and failed schema reparse expire statements.
  - `src/attach.c:435-439` [H]: `OP_Expire` (this statement only for ATTACH, all for DETACH);
    `src/pragma.c:1206-1210`: flag pragmas "modify the code generated by the SQL compiler ... So add an
    opcode to expire all"; `src/analyze.c:1500-1501`: ANALYZE; `src/vtab.c:508`: CREATE VIRTUAL TABLE;
    `src/build.c:686`: schema reset.
- **Check:** For each setter on the connection and each statement kind that changes state read at
  prepare time, ask whether code generation reads the value. If it does, the setter must expire
  statements or the generated code must end with `OP_Expire`. Violation: a compile-affecting change
  without either.
- **Applies when:** The system caches compiled artifacts (prepared statements, templates, query plans)
  that depend implicitly on mutable settings.
- **Don't apply when:** Settings are read only at execution time, or nothing is cached across statements.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-005: Guard process-wide state with a static mutex fetched by numeric ID (`sqlite3MutexAlloc(SQLITE_MUTEX_STATIC_*)`), not a privately allocated one, and where an outer layer already holds that mutex, say so and do not take it again.

- **Rationale:** Static mutexes need no allocation, cannot fail, and are shared by ID across modules,
  so two modules guarding the same global agree on the lock. Not re-taking a non-recursive lock an
  outer layer already holds avoids self-deadlock and saves the cost.
- **Evidence:**
  - `src/mutex_unix.c:146-158` [B]: static mutex types return "the same mutex ... on every call that has
    the same type number"; reserved for SQLite's internal use.
  - `src/malloc.c:164` (`STATIC_MEM`), `src/random.c:84` (`STATIC_PRNG`), `src/os.c:381` (`STATIC_MAIN`) [B].
  - `src/notify.c:114`, `src/notify.c:124` [A]: the blocked list under `STATIC_MAIN`.
  - `src/pcache1.c:758-759` [D]: `STATIC_LRU`, `STATIC_PMEM`; `src/os_unix.c:8587`: `unixBigLock` is
    `STATIC_VFS1`; `src/os_unix.c:6341`: `STATIC_TEMPDIR`.
  - `src/date.c:593` [F]: localtime calls serialised by `STATIC_MAIN`.
  - `src/pragma.c:1026` [H]: `temp_store_directory` under `STATIC_TEMPDIR`.
  - Already-held clause (allocator only): `src/mem2.c:191-195` "If memory status is enabled, then the
    malloc.c wrapper will already hold the STATIC_MEM mutex"; `src/mem3.c:217-226`, `src/mem5.c:506-509`
    [B] the same.
  - Search: `SQLITE_MUTEX_STATIC_` is used in 19 non-test .c files across A, B, C, D, F, H.
- **Check:** Every process-wide structure names its guarding static mutex. Violations: a module that
  allocates its own dynamic mutex for process-wide state; an inner layer that takes a lock an outer
  layer documents as already held. The "already held" clause is seen only in the allocator layering.
- **Applies when:** A library has a fixed set of process-wide resources shared across modules.
- **Don't apply when:** The state is per-object; use the object's own lock.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-006: Assume user callbacks and nested SQL re-enter: release the subsystem lock before calling code that may come back in, and detect recursion explicitly (busy flag, depth count, context chain, "being prepared" check) so it fails with an error instead of corrupting state.

- **Rationale:** Virtual-table methods, triggers, SQL functions and memory-pressure callbacks can run
  code that reaches the same subsystem again. Holding a non-recursive lock across them deadlocks;
  letting them proceed unchecked can free arrays or schemas the outer call is still using. Explicit
  guards turn both into clean errors or bounded behaviour.
- **Evidence:**
  - `src/malloc.c:217-222` [B]: `sqlite3MallocAlarm` leaves `mem0.mutex`, calls
    `sqlite3_release_memory`, re-enters; `src/mem3.c:235-243`: the same, guarded by `mem3.alarmBusy`.
  - `src/printf.c:1620-1627` [B]: `sqlite3_log` renders into a static buffer because "it might be
    called while the memory allocator mutex is held".
  - `src/prepare.c:917-925` [A]: prepare refuses to exceed the recursion limit counted by
    `nVdbeExec+nPrepare`; `src/main.c:2066-2070`: modifying a function while statements are active
    returns SQLITE_BUSY.
  - `src/vdbeapi.c:940-946` [E]: `sqlite3_step` counts nesting in `db->nVdbeExec` around
    `sqlite3VdbeExec`.
  - `src/vtab.c:584-591` [H]: walks the `db->pVtabCtx` chain and fails with "vtable constructor called
    recursively" and SQLITE_LOCKED; `src/vtab.c:1079-1085`: a write from inside xSync returns
    SQLITE_LOCKED; `src/vtab.c:1102-1106`: the array is grown only after xBegin returns, "since xBegin
    might run SQL that ends the transaction".
  - `src/attach.c:115-120`, `src/attach.c:338-342` [H]: "cannot ATTACH/DETACH database while another
    statement is being prepared".
  - `src/trigger.c:1446-1451` [H]: a trigger coded recursively is detected through the `pOuterParse`
    chain and the statement marked may-abort (bounded by the nesting limit rather than refused).
- **Check:** At each call to an extension callback, user function, nested statement or reclaim hook,
  ask what happens if the callee re-enters on the same connection or subsystem. There should be a lock
  release, a guard, a depth count, a reference hold, or a comment saying why none is needed.
  Violations: a call to the allocator from inside the allocator's critical section; a callback invoked
  while holding a pointer into an array the callback can reallocate.
- **Applies when:** The library calls user code that holds a handle back to the library, or a locked
  subsystem can trigger callbacks or reclaim logic.
- **Don't apply when:** Callbacks are pure functions with no access to the system.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-007: Take multiple `BtShared` mutexes in ascending address order, bracket every entry that touches a `BtShared` with `sqlite3BtreeEnter`/`sqlite3BtreeLeave`, and make the non-recursive mutex behave recursively through a per-handle counter.

- **Rationale:** A global lock order prevents deadlock between connections that attach the same files
  in different orders. The `wantToLock` counter lets nested calls re-enter without a recursive OS mutex.
- **Evidence:**
  - `src/btmutex.c:58-69` [C]: the counter and lock-order rationale.
  - `src/btmutex.c:93-96` [C]: `wantToLock++`, return if already locked.
  - `src/btmutex.c:118-136` [C]: release locks with larger addresses, lock, then relock in ascending order.
  - `src/btmutex.c:76-77` [C]: asserts the sibling list is sorted by `pBt`; `src/btree.c:2818-2826`:
    insertion keeps it sorted by address.
  - `src/btree.c:3027-3033` [C]: a typical Enter/Leave pair.
  - `src/backup.c:336-340` and `src/backup.c:594-598` [C]: source db mutex, source BtShared,
    destination db mutex, released in reverse.
  - `src/dbstat.c:456-458`, `src/dbpage.c:466-470` [C]: Enter/Leave around short reads/writes.
  - Search: 72 `sqlite3BtreeEnter`/`sqlite3BtreeLeave` calls in btree.c.
- **Check:** Every non-static function that touches `p->pBt` calls Enter before and Leave on every
  return path. Violations: an early `return` between Enter and Leave; a `BtShared` mutex taken
  directly with `sqlite3_mutex_enter`.
- **Applies when:** Several handles share one lockable object and any handle may lock several at once.
- **Don't apply when:** Objects are confined to one thread.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-008: When several handles in one process share an OS resource, keep one per-process reference-counted record of it and make the OS call only on the 0↔1 transitions.

- **Rationale:** POSIX advisory locks are per process: closing any descriptor drops all of them, and
  two handles in one process cannot exclude each other through the OS. A shared record with counts
  restores correct semantics and avoids redundant system calls.
- **Evidence:**
  - `src/os_unix.c:1241-1257` [D]: fcntl "is only invoked ... if the internal lock structure transitions
    between a locked and an unlocked state", and deferred closes because closing drops all locks.
  - `src/os_unix.c:1325-1336` [D]: `unixInodeInfo` with `nShared`, `nLock`, `pUnused`, `nRef`.
  - `src/os_unix.c:1959-1967` [D]: a SHARED request when the inode already holds SHARED only
    increments counts.
  - `src/os_unix.c:2247-2268` [D]: fcntl unlock only when `nShared` reaches 0; pending fds closed when
    `nLock` reaches 0.
  - `src/os_unix.c:4557-4563`, `src/os_unix.c:5417-5424` [D]: per-slot `aLock[]` counts; the posix
    unlock is skipped while other shared holders remain.
  - `src/memdb.c:78-80`, `src/memdb.c:383-389` [D]: `nRdLock`/`nWrLock`/`nRef` implement locking
    entirely in-process.
- **Check:** In any layer wrapping process-scoped OS locks, a second handle in the same process cannot
  drop the first handle's lock. Violation: a direct `close()` or `fcntl(F_UNLCK)` per handle with no
  shared count.
- **Applies when:** The OS lock or resource is scoped wider (per process) than the application handle.
- **Don't apply when:** OS locks are per handle (OFD locks, separate Windows handles) and no sharing is needed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-009: Before nested work that must see a clean view, save each shared context field it changes (Parse fields, `db->flags`, `init.busy`, auth context, counters) into `saved*` locals and restore every one on every exit, the error path included.

- **Rationale:** Resolution and code generation recurse into subqueries and sub-expressions sharing one
  `Parse`; VACUUM, savepoints and nested parses borrow the connection with different settings. Fields
  such as `pIdxEpr`, `nQueryLoop`, `zAuthContext` and `db->flags` act as dynamically scoped state;
  save/restore keeps the outer state intact without a second context, and a missed restore would
  silently change later statements.
- **Evidence:**
  - `src/resolve.c:1643-1646` [F]: `savedSuppErr` around a resolve; `src/resolve.c:2050-2054`:
    `zSavedContext` for `zAuthContext`; `src/resolve.c:2288`, `:2311`: `savedHasAgg`.
  - `src/expr.c:3768`/`3788` (`savedNQueryLoop`), `:4869`/`4873` (`savedSelfTab`), `:5597`/`5609`
    (`pSaved` for `pIdxEpr`) [F].
  - `src/where.c:1380-1386` [G]: `saved_pIdxEpr`, `saved_pIdxPartExpr` cleared for automatic-index
    construction; `src/where.c:7139` with `src/where.c:7719`: `savedNQueryLoop` restored on the
    `whereBeginError` path.
  - `src/select.c:4619`, `src/select.c:4779-4782`, `src/select.c:8575-8576` with `:8679` [G]:
    `zSavedAuthContext` around subquery auth and coding; `src/window.c:897-905`: `pSave` restored after
    the nested walk.
  - `src/vacuum.c:197-207` with `src/vacuum.c:402-409` [H]: saves `flags`, `mDbFlags`, `nChange`,
    `nTotalChange`, `mTrace`; restores them at `end_of_vacuum:`.
  - `src/vtab.c:1170-1175` [H]: `savedFlags` clears SQLITE_Defensive around xSavepoint;
    `src/vtab.c:886-887` with `:936`: `initBusy` saved and restored around the nested parse.
- **Check:** Every assignment to a shared context field made only for nested work is paired with a
  restore from a saved local, reachable on every error exit (usually because it sits at the cleanup
  label). Violations: a field changed for nested work and never restored; one restored only on the
  success path; one "restored" to a constant instead of its saved value where the caller may itself be
  nested.
- **Applies when:** A context object carries scoped state through recursive or re-entrant processing.
- **Don't apply when:** The state can be passed as an argument or a fresh context can be used instead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-STA-010: When several helpers of one complex routine share a handful of values, gather them in a stack-allocated context struct, zero it with `memset` (or fill every field), fill it once, and pass a pointer to it.

- **Rationale:** Window-frame code generation, WHERE-loop building, b-tree page balancing and JSON
  parsing each need many shared values. A context struct keeps helper signatures short, makes the
  shared state explicit, avoids a heap allocation, and zero-initialisation makes unused slots safe.
- **Evidence:**
  - `src/window.c:1644-1648` [G]: "allocated on the stack by sqlite3WindowCodeStep() and a pointer to it
    passed to the various helper routines ... to reduce the number of arguments"; `src/window.c:2954`:
    `memset(&s, 0, sizeof(WindowCodeArg))`.
  - `src/where.c:7087` [G]: `memset(&sWLB, 0, sizeof(sWLB))` for WhereLoopBuilder.
  - `src/select.c:4996-5004` [G]: `SubstContext x` filled field by field and passed to `substSelect`;
    `src/select.c:5051-5061`: `WhereConst` context struct with commented members.
  - `src/btree.c:8387-8392` [C]: `balance_nonroot` zeroes a stack `CellArray b` and passes `&b` to
    helpers such as `rebuildPage` (`src/btree.c:7708-7709`) and `editPage` (`src/btree.c:7944`).
  - `src/json.c:2186-2192` [H]: `JsonParse px; memset(&px, 0, sizeof(px));`, fields set, `&px` passed
    to `jsonTranslateTextToBlob`.
- **Check:** Groups of static helpers share one context-struct argument rather than long parameter
  lists, and the struct is zeroed or fully assigned before use. Violations: helpers with 7+ positional
  parameters repeated across calls; a context struct used with fields left uninitialised.
- **Applies when:** One top-level routine farms work out to several helpers that share state.
- **Don't apply when:** The helpers are reusable from other callers with different state; explicit
  parameters are clearer then.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-STA-011: Gate capabilities that untrusted or stored SQL could misuse at the point of use: functions that read state outside their arguments call `sqlite3NotPureFunc`, side-effecting functions are registered direct-only or unsafe and refused in schema-derived SQL unless the schema is trusted, and every schema- or connection-changing statement consults the authorizer and refuses the reserved `sqlite_` prefix.

- **Rationale:** A database file may come from an attacker, and an application may run untrusted SQL
  under its own policy. Results stored in indexes and generated columns must be deterministic;
  triggers and views in a hostile file must not call functions with side effects; every DDL, ATTACH,
  PRAGMA and indirect read must ask the application's authorizer; system objects are protected by
  name. Checking where the capability is used, not where the function is declared, catches every path.
- **Evidence:**
  - `src/vdbeaux.c:5774-5803` [E]: `sqlite3NotPureFunc` raises "non-deterministic use of %s() in %s"
    when called from `OP_PureFunc`.
  - `src/date.c:460`, `:467`, `:884`, `:911`, `:1221` [F]: "now", "subsec", "localtime", "utc" and the
    no-argument form call `sqlite3NotPureFunc` first.
  - `src/resolve.c:1296-1304` [F]: non-deterministic functions refused in indexes and generated columns.
  - `src/expr.c:1410-1432` [F]: `sqlite3ExprFunctionUsable` raises "unsafe use of" for DIRECTONLY
    functions, or non-INNOCUOUS ones when the schema is not trusted, in SQL from DDL.
  - `src/func.c:3515-3516`, `src/func.c:3579` [F]: `load_extension` and `sqlite_log` registered with
    `SFUNCTION` (direct-only); `src/func.c:1921-1926`: `load_extension()` also refuses unless
    `SQLITE_LoadExtFunc` is set; `src/func.c:2499`: `like` explicitly cleared of `SQLITE_FUNC_UNSAFE`.
  - `src/build.c:1350-1353`, `src/alter.c:181-186`, `src/attach.c:408-409`, `src/vtab.c:421-432`
    (a second check, with a comment on why there are two), `src/pragma.c:485`, `src/fkey.c:1143-1153`
    (read permission on parent columns) [H]: authorizer calls inside `#ifndef SQLITE_OMIT_AUTHORIZATION`.
  - `src/select.c:4779-4780` [G]: subquery flattening asks the authorizer for `SQLITE_SELECT`.
  - Search: `sqlite3AuthCheck` is called from 13 non-test files (build.c 14, alter.c 6, trigger.c 4,
    select.c 4, insert.c 2 ...).
  - `src/build.c:1150` [H]: `sqlite_` names refused unless `pParse->nested`; `src/trigger.c:246`:
    "cannot create trigger on system table"; `src/alter.c:31-41`: "table %s may not be altered".
- **Check:** Every code path in a deterministic-registered function that consults time, locale or
  global state calls `sqlite3NotPureFunc` first. Every function with side effects or access outside the
  database is registered direct-only or unsafe, and expressions from DDL go through the usability
  check. Every statement kind that changes the schema or the connection, or reads data indirectly, has
  an `sqlite3AuthCheck` guarded by the omit macro, and every object-creating path rejects `sqlite_`
  names unless it is a nested internal parse. Violations: a deterministic function reading the clock
  unguarded; a side-effecting function registered with plain `FUNCTION`; a DDL path with no
  authorizer call.
- **Applies when:** Stored code from untrusted files can invoke host functions, results are persisted
  in indexes or derived columns, or applications sandbox SQL through a policy callback.
- **Don't apply when:** All stored definitions and queries are trusted and results are never persisted.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## LIM: Limits and input validation

### SQLITE-LIM-001: Give every resource limit a compile-time hard ceiling `SQLITE_MAX_X` and a per-connection runtime value `SQLITE_LIMIT_X` that can be set but never above the ceiling; check against `db->aLimit[]` at the point of use, never a literal; keep the ceiling table index-aligned with the limit IDs and assert it slot by slot.

- **Rationale:** an application can give untrusted SQL or databases tighter limits without recompiling,
  while the compiled ceiling guarantees internal integer fields never overflow. Checks work only if they
  read the live value.
- **Evidence:**
  - `src/main.c:2991-2996` [A]: `aHardLimit[]` "must be kept in sync with the SQLITE_LIMIT_* #defines";
    `src/main.c:3089-3092`: slot-by-slot asserts such as
    `assert( aHardLimit[SQLITE_LIMIT_LENGTH]==SQLITE_MAX_LENGTH )`.
  - `src/main.c:3115-3117` [A]: a request above the ceiling is clamped (`IMP: R-51463-25634`);
    `src/main.c:3134` returns the old value. `src/sqlite.h.in:4384-4390` documents both.
  - `src/sqliteLimit.h:16-25` [A]: `SQLITE_MAX_LENGTH` with the 32-bit reason.
  - `src/prepare.c:830-836` [A]: `SQLITE_LIMIT_SQL_LENGTH` enforced as `SQLITE_TOOBIG`, with `testcase`
    at the limit and one beyond.
  - `src/vdbe.c:1517` and `src/vdbe.c:1915` [E]: `goto too_big` on `SQLITE_LIMIT_LENGTH`;
    `src/vdbeapi.c:691`; `src/vdbemem.c:1177`; `src/vdbetrace.c:89`.
  - `src/tokenize.c:614` [F]; `src/parse.y:563` and `src/parse.y:604`; `src/expr.c:864`,
    `src/expr.c:1308`, `src/expr.c:1483`; `src/resolve.c:1730`.
  - `src/build.c:1601` [H] "too many columns"; `src/attach.c:177-179`; `src/trigger.c:1313`
    "triggers nested too deep"; `src/vtab.c:373`.
  - Search: `aLimit[SQLITE_LIMIT_` is read at 74 sites in 22 library files, including 4 in
    `src/select.c` [G].
- **Check:** each new size or depth bound appears as a MAX macro, a LIMIT id, and a hard-table slot with
  its assert, and run-time checks read `db->aLimit[...]`. Violations: `if( n>SQLITE_MAX_LENGTH )` in
  run-time code; a runtime path that can raise a limit above its ceiling. Exception seen:
  `src/main.c:2000` checks function registration against `SQLITE_MAX_FUNCTION_ARG`, a library-wide API
  boundary rather than a per-connection limit.
- **Applies when:** software processes input from sources with different levels of trust.
- **Don't apply when:** all input is trusted and limits would only get in the way, or limits are fixed by a
  protocol.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-LIM-002: Bound every quantity hostile input can grow (length, nesting depth, recursion, object count, pattern length, size before allocation), including the only theoretically exploitable, and write the attack or stack reason beside the limit.

- **Rationale:** defence in depth against stack exhaustion, integer overflow and CPU or memory denial of
  service. The comment keeps the limit from being "simplified away".
- **Evidence:**
  - `src/sqliteLimit.h:285-292` [A]: schema-object cap "to forestall theoretical signed integer overflow
    attacks ... for defense in depth"; `src/sqliteLimit.h:310-321`: CTE cap with the hostile query and
    the bug date; `src/sqliteLimit.h:327-334`: recursion cap preventing "stack overflow caused by hostile
    SQL"; `src/sqliteLimit.h:34-36`: 256-byte margin below 2 GiB "for defense against 32-bit signed
    integer overflow bugs".
  - `src/prepare.c:917-930` [A]: recursion limit enforced at prepare.
  - `src/loadext.c:612-624` [A]: extension path length capped, with tag and forum links; empty name refused.
  - `src/printf.c:168-182` [B]: "Do the size check before the memory allocation to prevent rogue SQL from
    requesting large allocations using the precision or width field"; `src/printf.c:199-211`:
    `SQLITE_FP_PRECISION_LIMIT`.
  - `src/malloc.c:302` and `src/malloc.c:519` [B]: `n>SQLITE_MAX_ALLOCATION_SIZE` returns 0;
    `src/mem5.c:229-230`: "No more than 1GiB per allocation".
  - `src/func.c:997-1006` [F]: LIKE pattern length limited "to avoid problems of deep recursion and N*N
    behavior"; `src/expr.c:1442-1444`: `?nnn` bounded "to avoid a denial of service attack";
    `src/expr.c:4801-4808`: generated-column nesting limited "to avoid a stack overflow";
    `src/resolve.c:2295-2299`; `src/func.c:1748-1756`: total concat length checked before allocating.
  - `src/json.c:406-420` [H]: `JSON_MAX_DEPTH` 1000, "needed to avoid a stack overflow in the recursive
    descent parser", overridable; `src/json.c:1647-1650`: the depth check.
- **Check:** for each recursive descent, growth loop, count stored in a narrow field and allocation sized
  by input, find an explicit limit check before the work and a comment naming the threat. Violations:
  unbounded recursion over input structure; an allocation of `n1+n2` bytes from input without a prior
  check.
- **Applies when:** the code parses or executes externally supplied data or programs.
- **Don't apply when:** inputs are generated internally and bounded by construction.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-LIM-003: Cap lengths computed from untrusted or unbounded text so they fit a signed 32-bit int (`sqlite3Strlen30`, `& 0x3fffffff`, `& 0x7fffffff`) before storing them in `int`.

- **Rationale:** `strlen` returns `size_t`; casting 2 GiB or more to `int` goes negative and opens
  overflows. The mask keeps the value non-negative and never larger than the true length.
- **Evidence:**
  - `src/util.c:100-111` [B]: `sqlite3Strlen30`, "will never be negative. Nor will it ever be greater
    than the actual length"; `src/util.c:1310`: `0x3fffffff&strspn(...)`.
  - `src/printf.c:318-319` and `src/printf.c:371-372` [B]: width and precision `& 0x7fffffff`, with
    `testcase( wx>0x7fffffff )`; `src/printf.c:882`.
  - `src/main.c:2001` and `src/main.c:3401` [A]; `src/pager.c:1299` and `src/pager.c:2705` [D];
    `src/vdbeaux.c:83` [E]; `src/expr.c:1044` [F]; `src/build.c:811` [H].
  - Search: `sqlite3Strlen30(` is called in 20 library files (15 times in `build.c`, 12 in `main.c`).
- **Check:** grep `(int)strlen` and length values stored in `int`; each should be masked or come from
  `sqlite3Strlen30` when the string can be arbitrarily long. Exceptions seen: OS-layer path lengths
  bounded by `MAXPATHLEN` (`src/os_unix.c:1136`, `src/os_unix.c:7501`) and internal or debug strings
  (`src/treeview.c:1371`, `src/where.c:4104`) use a plain `(int)strlen`.
- **Applies when:** C code stores lengths in `int` and handles input of unbounded size.
- **Don't apply when:** sizes are `size_t`/64-bit end to end.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-LIM-004: Widen size and offset arithmetic to 64 bits (cast one operand to `i64`/`u64`) before multiplying or adding, and do checked signed arithmetic through helpers that report overflow and leave the operand unchanged.

- **Rationale:** a page number times a 64 KiB page, or `2*n+1` on a 32-bit int, overflows silently and can
  under-allocate or mis-seek. Widening first keeps the arithmetic in range; the checked helpers let SQL
  integer maths detect overflow without undefined behaviour.
- **Evidence:**
  - `src/utf.c:294` and `src/utf.c:301` [B]: `2 * (sqlite3_int64)pMem->n + 1`; `src/util.c:2199`;
    `src/printf.c:510` and `src/printf.c:664`; `src/bitvec.c:408`.
  - `src/util.c:1964-1968` [B]: "if the operation would have resulted in an overflow, leave *pA
    unchanged and return 1"; `src/util.c:1228-1233`: an extra test only to avoid UB.
  - `src/wal.c:498-499` [D]: `((iFrame)-1)*(i64)((szPage)+WAL_FRAME_HDRSIZE)`; `src/pager.c:3119`:
    `(pPg->pgno-1)*(i64)pPager->pageSize`; `src/memdb.c:826`; `src/pcache.c:288`; `src/pcache1.c:333`;
    `src/os_unix.c:5164`.
  - `src/vdbeaux.c:4419-4420` [E]: `d1+(u64)serial_type1+2>(u64)nKey1`; `src/vdbemem.c:1526`:
    `(u64)amt + (u64)offset` compared with the record size.
  - `src/build.c:1646` [H]: `(i64)sName.n + 1 + (i64)sType.n`; `src/attach.c:199`; `src/vtab.c:752-753`;
    `src/json.c:327-328`: `u64` sizes in the accumulator.
  - Stated: `AGENTS.md:236-237` "Avoid bare `long` or `int` for values that could exceed 2GiB."
- **Check:** in every allocation-size or file-offset expression, one operand is cast to a 64-bit type
  before the first multiply or add; `offset+len` compared with a buffer size uses a widened type; signed
  SQL arithmetic goes through `sqlite3AddInt64` and friends. A bare `int` or `u32` product that becomes a
  byte count or offset is a violation.
- **Applies when:** sizes or offsets can exceed 2^31 or come from users or files.
- **Don't apply when:** the language has arbitrary-precision or checked integers.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-LIM-005: Range-check every value read from the file (page numbers, offsets, counts, header fields, magic, page size) before using it, against bounds whose derivation is written down; a bad value is corruption or "stop here", never an assertion.

- **Rationale:** the database, journal and WAL are untrusted input (`AGENTS.md:79-81`). A page number,
  offset or size taken unchecked from disk becomes an out-of-bounds read, a huge allocation or a hang.
  A return of `SQLITE_OK` from page init only means no corruption was detected (`src/btree.c:2252-2256`).
- **Evidence:**
  - `src/btree.c:2430-2432` [C]: page number vs `btreePagecount`, else `SQLITE_CORRUPT_BKPT`;
    `src/btree.c:2286-2289`: `nCell>MX_CELL`; `src/btree.c:10392-10393`.
  - `src/dbstat.c:443` and `src/dbstat.c:467` [C]: freeblock and cell offsets vs page size;
    `src/dbstat.c:491`: `nPayload>0x7fffffff` is corrupt.
  - `src/btree.c:5024-5034` [C]: `sqlite3BtreeMaxRecordSize` bounds allocations "when trying to
    interpret a corrupt database".
  - `src/pager.c:1704-1718` [D]: journal-header page and sector sizes must be powers of two in range,
    else stop playback; `src/pager.c:2405-2418`: page 0, the lock page or a bad checksum stops replay.
  - `src/wal.c:1477-1485` [D]: WAL magic and page size checks in recovery; `src/wal.c:2376-2381`: an
    impossible database size is `SQLITE_CORRUPT_BKPT`.
  - `src/vdbe.c:3164-3175` [E]: header size bounded by 98307 with the derivation "32768*3 + 3 = 98307",
    reused at `src/vdbeaux.c:4401` and `src/vdbeaux.c:5635`.
- **Check:** trace each `get2byte`/`get4byte`/varint/`read32bits` of a file field to its first use as an
  index, size or loop bound; a comparison must come first, and a magic bound has a derivation comment.
  Violations: a page number from a cell passed straight to the pager, an offset used to index `aData`
  unchecked, or an `assert` on a file value.
- **Applies when:** the code parses persistent files that may be torn, stale or hostile.
- **Don't apply when:** the data was produced and validated by the same process in the same run.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-LIM-006: Give every loop or descent whose length depends on file, shared-memory or retry content an independent cap (a depth limit derived from the largest legal file, strictly increasing offsets, or an iteration counter) that turns a cycle into `SQLITE_CORRUPT` or `SQLITE_PROTOCOL`.

- **Rationale:** a cyclic tree, a looping free list, a corrupt hash table or another process breaking the
  protocol must not hang the library or exhaust the stack. A cap derived from the format detects cycles
  without remembering visited nodes.
- **Evidence:**
  - `src/btreeInt.h:488-497` [C]: `BTCURSOR_MAX_DEPTH` derived from 2^31 pages and minimum fanout;
    `src/btree.c:5522-5524` and `src/btree.c:6304-6306` enforce it; `src/btree.c:10395-10396` bounds
    `clearDatabasePage` recursion; `src/btree.c:11084-11085` integrity check "btree depth exceeds".
  - `src/dbstat.c:125` with `src/dbstat.c:672-675` [C]: a fixed `aPage[32]` path, overflow is
    `SQLITE_CORRUPT_BKPT`.
  - `src/btree.c:1972-1975` [C]: free-block walk requires `iFreeBlk>iPtr`, else corrupt;
    `src/btree.c:6655`: free-list trunk walk capped by `nSearch++ > n`; `src/dbstat.c:446`.
  - `src/wal.c:1372-1373` and `src/wal.c:3700-3702` [D]: `if( (nCollide--)==0 )` returns
    `SQLITE_CORRUPT_BKPT` while probing the wal-index hash.
  - `src/wal.c:3055` with `src/wal.c:3145-3147` [D]: `WAL_RETRY_PROTOCOL_LIMIT 100`, then
    `SQLITE_PROTOCOL`.
  - `src/vdbeapi.c:1015-1016` [E]: schema-change retries capped by `SQLITE_MAX_SCHEMA_RETRY`;
    `src/vdbeblob.c:362`: the same in `blob_open`; `src/vdbeaux.c:3119-3122`: super-journal name retries
    capped at 100.
- **Check:** every `while`/`for` or recursion whose exit depends on data read from storage, shared memory
  or a retry condition has a counter, a depth bound or a monotonic-progress test. A loop that ends only
  when the data is well formed (`while( p ){ p = next(p); }` over file data) is a violation.
- **Applies when:** traversing structures stored in files or shared with processes you do not trust to be
  correct, or retrying on conflict.
- **Don't apply when:** the structure is private and its invariant is enforced by the code that builds it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-LIM-007: Give buffers that hold file bytes or untrusted records zeroed slack after them (overrun padding, at least 256 addressable bytes past an mmap'd page, page headers placed after the page), so a parser overreading a corrupt record stays in harmless memory.

- **Rationale:** varint and fixed-width decoders read a few bytes ahead before corruption is detected.
  Padding is cheaper than a bounds check on every byte, keeps the read deterministic, and (with the page
  header layout) cannot leak pointers.
- **Evidence:**
  - `src/btree.c:736-746` [C]: 17 zeroed bytes after a saved key because record unpack "may overread the
    buffer"; `src/btree.c:6228-6235`: an 18-byte overrun pad.
  - `src/dbstat.c:28-35` with `src/dbstat.c:565-569` [C]: `DBSTAT_PAGE_PADDING_BYTES` (256) zeroed after
    the page copy, "so ... small buffer overreads caused by corrupt database pages do not cause undefined
    behaviour".
  - `src/btreeInt.h:296-298` [C]: `aDataEnd` kept "to prevent corruption-induced buffer overflow".
  - `src/pcache1.c:19-31` [D]: page content first "so that buffer overreads tend to flow harmlessly into
    the PgHdr1, MemPage, and PgHdr extensions"; `src/pcache1.c:136-137`: base class "Deliberately not the
    first member".
  - `src/os_unix.c:5739-5748` [D]: `nEofBuffer = 256` in `unixFetch`; `src/os_win.c:3916-3927` the same;
    `src/memdb.c:516-521`: "As in unixFetch(), require at least 256 bytes".
  - `src/vdbemem.c:1529-1532` [E]: `amt+8`, "Overrun area for malformed records";
    `src/vdbeaux.c:5620-5623`: "+5 ... if the record is corrupt"; `src/vdbeapi.c:2430-2434`: `nRec+8`
    then `memset`; `src/vdbemem.c:2220-2223`: callers must pad "with at least 8 bytes";
    `src/vdbeaux.c:5062-5064`: relies on 74 bytes of padding.
- **Check:** every heap buffer, mapping or page slot handed to a decoder of untrusted bytes has explicit
  slack, zeroed, and a comment giving the size. Violations: a page buffer at the very end of an allocation
  or mapping, or directly followed by pointers.
- **Applies when:** hand-written parsers in an unsafe language may overread slightly before validating.
- **Don't apply when:** every read is bounds-checked (memory-safe languages, checked slices).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-LIM-008: Cross-check redundant facts in the file: treat a page referenced twice or a child whose type differs from its parent's as corruption, and distrust a header field whose duplicate disagrees.

- **Rationale:** a hostile file can be locally consistent yet globally impossible. Checking redundancy
  catches aliasing that would let one page be freed or edited while still in use elsewhere.
- **Evidence:**
  - `src/btree.c:2501-2503` [C]: a newly allocated page with reference count above 1 is released as
    corrupt; `src/btree.c:10400-10403`: `clearDatabasePage` requires the expected reference count;
    `src/btree.c:8791-8792`: `balance_nonroot` checks a new page's reference count.
  - `src/btree.c:5533-5534` [C]: a child page whose `intKey` differs from the cursor's is rejected.
  - `src/btree.c:3338-3341` [C]: if header bytes 24 and 92 disagree, the in-header page count is ignored
    and the file size is used instead (distrust, not an error).
- **Check:** where the format stores the same fact twice or implies uniqueness, the code compares the
  copies or checks the reference count before mutating. A write path that assumes a page is uniquely
  referenced without checking is a violation.
- **Applies when:** the format has redundancy or uniqueness invariants.
- **Don't apply when:** there is no redundancy to check.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SQLITE-LIM-009: Treat values returned by plugin callbacks (virtual-table methods, the authorizer) as untrusted: validate each returned index, count or code before use and report a "malfunction" error that names the plugin.

- **Rationale:** callbacks are third-party code. A bad `argvIndex` would index out of bounds inside the
  planner, and an unexpected authorizer code would otherwise be taken as permission.
- **Evidence:**
  - `src/where.c:4613-4621` [G]: `iTerm>=nConstraint`, `j<0`, duplicate or unusable constraints give
    "%s.xBestIndex malfunction" naming the table; `src/where.c:4680-4686`: non-contiguous `argvIndex`
    values give the same error.
  - `src/where.c:1774-1776` [G]: `nSchemaLock++` around the `xBestIndex` call so the callback cannot
    change the schema the planner relies on.
  - `src/auth.c:90-93` with `src/auth.c:121-122` and `src/auth.c:232-234` [A]: any return other than
    `SQLITE_OK`/`IGNORE`/`DENY` gives "authorizer malfunction" (and is treated as `SQLITE_DENY` at 233).
  - `src/vtab.c:643-647` [H]: a constructor that returned success without declaring a schema gives
    "vtable constructor did not declare schema: %s" naming the module.
- **Check:** for every call through a plugin function-pointer table, each returned index, length, count or
  code is range-checked before use, and the error names the plugin. An array index taken directly from a
  callback's output is a violation. Exception seen: `src/vtab.c:636-638` trusts, under `ALWAYS()`, that
  a successful constructor allocated its `sqlite3_vtab`.
- **Applies when:** a host calls user-supplied extension code that returns structured data.
- **Don't apply when:** the callee is internal and its output contract is enforced by asserts.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-LIM-010: Bound combinatorial search with an effort budget whose default is an `#ifndef`-overridable constant; when the budget runs out, finish with a reduced search instead of failing.

- **Rationale:** join orders and index combinations can explode. A step budget keeps prepare time bounded
  on hostile or huge queries while still producing a valid, if worse, plan.
- **Evidence:**
  - `src/whereInt.h:443-462` [G]: the reason ("certain pathological queries can spend excess time"),
    `SQLITE_QUERY_PLANNER_LIMIT` 20000 and `_INCR` 1000, both overridable.
  - `src/where.c:2931-2937` [G]: at `iPlanLimit==0` the builder stops with a trace "search limit
    reached"; `src/where.c:5149-5153` sets and tops up the budget per table.
  - `src/where.c:5212-5215` [G]: `SQLITE_DONE` from the limit is logged as "abbreviated query algorithm
    search" and turned into `SQLITE_OK`, so planning continues with what was found.
- **Check:** every exhaustive or exponential search has a counter, a configurable ceiling and a graceful
  degraded result. Unbounded search over user-controlled structure, or an error raised when the budget
  is exhausted, is a violation.
- **Applies when:** an optimiser, solver or matcher has worst-case exponential behaviour on user input.
- **Don't apply when:** the search space is provably small.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### SQLITE-PRF-001: Split a hot function whose real work is rare into a small fast path that does the cheap test and a separate `static SQLITE_NOINLINE` worker (often named `...Finish`, `...ReallyExist`, `...UncommonCase`, `...Expand`) that holds the rare case.

- **Rationale:** The common case pays no stack-frame setup or callee-saved register pushes for the
  locals of the rare path, and the hot function stays small enough to inline into its callers.
  `SQLITE_NOINLINE` stops the compiler from merging the halves back together.
- **Evidence:**
  - `src/main.c:168-181`: `sqlite3_initialize` is "broken into two pieces ... to avoid wasting CPU
    cycles with unnecessary stack setup"; `src/main.c:202`: `static SQLITE_NOINLINE int
    sqlite3Initialize`. `src/auth.c:193-198`: `realAuthCheck` split explained.
    `src/sqliteInt.h:302-313`: portable `SQLITE_NOINLINE`. Area A.
  - `src/util.c:132-136`: `sqlite3ErrorFinish`, "to avoid unnecessary register saves on entry to
    sqlite3Error()"; `src/printf.c:1305-1309`: `enlargeAndAppend` "so that the sqlite3_str_append()
    routine can use fast calling semantics"; `src/malloc.c:609-612` `dbMallocRawFinish`, `:723`
    `dbReallocFinish`. Area B.
  - `src/btree.c:6446-6457`: `sqlite3BtreeNext` falls back to `btreeNext`; `src/backup.c:697-724`:
    `sqlite3BackupUpdate` tests NULL and calls NOINLINE `backupUpdate`. Area C.
  - `src/pcache.c:395-401`: Fetch and FetchFinish "are split this way for performance reasons";
    `:538-539`; `src/pcache1.c:900-904`: `pcache1FetchStage2` "usually not needed". Area D.
  - `src/vdbe.c:676-692`: `out2PrereleaseWithClear`; `src/vdbe.c:742-746` "reduces register pressure";
    `src/vdbemem.c:660-665`. Area E.
  - `src/expr.c:2163`, `:2182`, `:2203-2219`: `sqlite3ExprListAppend` with NOINLINE `AppendNew` and
    `AppendGrow`; `src/resolve.c:937-939` and `:960-962`: the test moved into a macro "since the
    conditional is almost always false". Area F.
  - `src/where.c:520-526`: "so that the normal whereScanInit() routine, which is a high-runner, does
    not need to push registers"; `src/whereexpr.c:1926-1936`; `src/wherecode.c:668-671`. Area G.
  - `src/trigger.c:839` and `:903-918`: `triggersReallyExist` behind a cheap test;
    `src/build.c:886`/`:944-950`; `src/update.c:61`/`:77`; `src/json.c:693-703`. Area H.
  - Search (my own): 127 `SQLITE_NOINLINE` uses in 33 core files. About 39 of the 126 NOINLINE
    definitions have a performance comment in the 15 lines above; the rest rely on the name.
- **Check:** In hot entry points (allocator, string append, error setting, cursor step, per-row VDBE
  helpers), a rarely taken branch with large locals, allocations or loops tail-calls a NOINLINE
  helper. A slow-path helper without `SQLITE_NOINLINE` may be inlined back and is a violation; so is a
  large function in a hot loop whose usual case is one line. A comment naming the hot caller is
  expected where the split is not obvious from the name.
- **Applies when:** Profiling shows a hot function whose common case is short.
- **Don't apply when:** The function is not hot, or the compiler and profile-guided optimisation
  already handle the split.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-PRF-002: Start growable buffers and small collections in fixed stack or in-struct space and move to the heap only when they outgrow it, with a flag or pointer test recording which storage is in use; size the inline space by a compile option on small-stack builds.

- **Rationale:** Most strings, WHERE clauses, attached-database arrays and hash tables are small.
  Starting in place avoids an allocation, and its OOM path, in the common case.
- **Evidence:**
  - `src/printf.c:1459-1460`: "If total space requirements never exceed n then no memory allocations
    ever occur"; `src/printf.c:1492-1496`: `sqlite3VMPrintf` starts in `zBase[SQLITE_PRINT_BUF_SIZE]`.
    `src/hash.h:38-41`: "For small tables, the Hash.ht table is never allocated"; `src/hash.c:267`:
    rehash only once `count>=5`. `src/bitvec.c:79-92`: bitmap, then hash, then sub-bitmaps by size.
    Area B.
  - `src/whereInt.h:174`: `aLTermSpace[3]`, and `src/where.c:2621-2623` points `aLTerm` at it;
    `src/whereInt.h:364-368`: `aStatic[1]` under `SQLITE_SMALL_STACK`, else `aStatic[8]`;
    `src/whereexpr.c:1862-1863`; `src/wherecode.c:138`: `zBuf[100]` for EXPLAIN text. Area G.
  - `src/json.c:331` and `:561-566`: `zSpace[100]` with `bStatic`; `src/attach.c:194-197`:
    `db->aDbStatic` copied to the heap only when a third database is attached;
    `src/trigger.c:1091-1094`: a union gives a one-item `SrcList` on the stack. Area H.
- **Check:** For frequently built temporaries (string, term list, small map), look for an initial inline
  buffer with `ArraySize()` initialisation and a static/heap marker. The grow and free paths must test
  `a!=aStatic` (or the flag) before freeing. A violation is a heap allocation on every call for a
  usually tiny result, or a fixed inline array with no overflow path.
- **Applies when:** The size distribution is heavily skewed toward small and allocation is costly or
  fallible.
- **Don't apply when:** Sizes are usually large, stack space is tight and sizes unpredictable, or the
  inline buffer would bloat a widely embedded or copied struct.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-PRF-003: Recognise the most common simple case before the general machinery runs, handle it on a short dedicated path that gives the same answer, and say in a comment that it is the common case.

- **Rationale:** Most queries are single-table equality lookups, most payloads fit on one page, most
  comparisons are integer-to-integer. Running the general algorithm for them wastes time; a cheap
  shortcut that falls back to the general path keeps correctness simple.
- **Evidence:**
  - `src/btree.c:1363-1366` and `:7180-7182`: "the (easy) common case where the entire payload fits
    on the local page". Area C.
  - `src/vdbe.c:2389-2390`: "Common case of comparison of two integers"; `src/vdbe.c:3295-3297`:
    "the common case where the desired content fits on the original page";
    `src/vdbeaux.c:2109`: `/* The common case */` early return. Area E.
  - `src/func.c:351-355`: mostly-ASCII strings skip 8 bytes at a time; `src/expr.c:1473-1474`: "The
    common case of ?N for a single digit N". Area F.
  - `src/where.c:6556-6560`: `whereShortCut` plans single-table `==` queries "using much less
    ceremony than the general-purpose query planner"; `src/select.c:9315`: `SELECT count(*)` "is so
    common that it is optimized specially"; `src/whereexpr.c:535-536`: comparisons exit early "for
    that common case". Area G.
  - `src/insert.c:972-975`: a single-row VALUES "(the common case)" keeps just that row. Area H.
- **Check:** Expensive general routines have an early recogniser for their dominant input shape, marked
  by a comment. The shortcut must give the same result as the general path (often it also carries an
  `/*OPTIMIZATION-IF-TRUE*/` marker). A violation is a shortcut whose semantics differ, or a dominant
  case pushed through heavy generic code with no shortcut.
- **Applies when:** The input distribution is very skewed and the general algorithm costs a lot per
  call.
- **Don't apply when:** The general path is already cheap, or the shortcut would duplicate subtle logic.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-PRF-004: Say so in a comment when code is shaped for speed: hand-inlined code names the call it replaces, duplicated fast variants cite the measurement and point at their twins, and optional shortcuts say they are "an optimization only".

- **Rationale:** Readers can tell what is load-bearing from what is speculative, a fix to one copy is
  not forgotten in the other, and recording the gain justifies the duplication.
- **Evidence:**
  - `src/prepare.c:741`: `/* sqlite3ParseObjectInit(&sParse, db); // inlined for performance */`. Area A.
  - `src/btree.c:1301-1305`: "equivalent to: pIter += getVarint32(...)... inlined to avoid a function
    call"; `src/btree.c:7392-7393` and `:7489-7490`: `insertCell` and `insertCellFast` each say fixes
    "should be reflected" in the other; `src/btree.c:7115`: macro "to force inlining for performance";
    `src/btree.c:5896-5897`: "This is an optimization only. The correct answer is still obtained
    without this case". Area C.
  - `src/pager.c:7519`: deleting the journal here "is an optimization only". Area D.
  - `src/vdbeaux.c:2250-2261`: inlined `sqlite3VdbeMemRelease`, "according to callgrind ... 4.7
    percent less"; `src/vdbeaux.c:290` and `:339`: "Replicate this logic in sqlite3VdbeAddOp4Int()"
    and the reverse; `src/vdbe.c:7157` and `:7179`: begin/end markers of an inlined
    `sqlite3VdbeIdxKeyCompare`; `src/vdbe.c:3299`: "an in-line variant of sqlite3VdbeSerialGet()";
    `src/vdbeaux.c:4187`: "Similar code is found in the implementation of the OP_Column opcode". Area E.
  - `src/where.c:2392-2393`: "This is an optimization only. The call ... below would return the same
    value"; `src/wherecode.c:851-853`: "The correct answer is obtained regardless". Area G.
- **Check:** Duplicated or hand-inlined logic carries a comment naming its counterpart; shortcuts that
  could be deleted without changing results say so; perf-motivated oddities cite a measurement where
  one was taken. A violation is two near-identical routines with no cross-reference.
- **Applies when:** Performance work introduces duplication or non-obvious shortcuts.
- **Don't apply when:** The code is straightforward, or there is no measurement to justify duplication
  (factor the code instead).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-PRF-005: Mark every heuristic constant in cost estimation with a `TUNING:` comment giving its intent, and write adjustable ones as `Tuning(default, id)` so debug builds can vary them at run time.

- **Rationale:** Planner constants are guesses. Tagging them makes them findable as a set. `Tuning()`
  compiles to the literal in release builds but reads a global array in debug builds, so experiments
  need no recompile, and a tool checks the IDs.
- **Evidence:**
  - `src/sqliteInt.h:4389-4413`: `Tuning(D,ID)` defined, set by `SQLITE_TESTCTRL_TUNE`, `(D)` in
    release builds, "Run the tool/tuningverify.tcl script to verify".
  - `src/where.c:2296-2300`: "TUNING: If both iUpper and iLower ..." then `Tuning(20,2)`.
  - `src/where.c:3492-3493`: `/* TUNING v----- 10 to bias toward indexed IN */` then `Tuning(10,5)`.
  - `src/wherecode.c:2252`: "TUNING: The OP_SeekScan opcode ...".
  - `src/select.c:8833-8836`: "TUNING: For a UNION CTE ..." then `Tuning(30,1)`.
  - Search: `TUNING` appears 27 times in where.c; outside the planner only once as a cost comment
    (`src/resolve.c:1256`, the likely()/unlikely() probabilities). `src/global.c:343` and
    `src/main.c:4870` hold the supporting array and test-control, not further instances, so this stays
    local.
- **Check:** Every unexplained numeric constant in cost or heuristic code carries a `TUNING:` comment;
  values meant for experiment go through `Tuning()` with an ID registered in the global array. A
  violation is a bare magic number in a cost formula.
- **Applies when:** Code makes heuristic cost or threshold decisions that may be retuned.
- **Don't apply when:** The constant is a correctness requirement, not a guess.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-PRF-006: Pad or align statically allocated mutexes to 128 bytes so adjacent locks sit on separate cache lines.

- **Rationale:** Adjacent locks in one array would false-share a cache line under contention.
- **Evidence:**
  - `src/mutex_unix.c:163-173`: the reasoning ("Experiments show that 64 works just as well most of
    the time, but the internet says that 128-byte alignment works better") and `static ALIGN128 union
    staticMutex { sqlite3_mutex m; char aSpacer[128]; }`.
  - `src/mutex_w32.c:105-115`: the same for the Windows static mutex array.
  - `src/mutex_unix.c:38-42` and `src/mutex_w32.c:34-38`: `ALIGN128` defined per compiler, empty where
    unsupported (the 128-byte union still pads).
- **Check:** Arrays of locks or hot shared counters are padded or aligned to cache-line size. A packed
  lock array is a violation.
- **Applies when:** Several threads contend on locks or counters stored together.
- **Don't apply when:** The code is single-threaded or memory-constrained.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SQLITE-PRF-007: Identify a fixed set of built-in objects by the address of a shared static name string and compare by pointer, not `strcmp`.

- **Rationale:** Window-function dispatch tests the function's identity in code-generation loops.
  Shared static names make that a single pointer compare, and a user function with the same spelling
  cannot match, since it holds a different pointer.
- **Evidence:**
  - `src/window.c:543-561`: "These static names are used, rather than string literals, so that FuncDef
    objects can be associated with a particular window function by direct comparison of the zName
    pointer", then the `static const char ...Name[]` list.
  - `src/window.c:716`: `if( pFunc->zName==aUp[i].zFunc )`.
  - `src/window.c:1551` and `:2146-2149`: `p->zName==nth_valueName || ...`.
  - Related: `src/build.c:5836` uses `zColl==sqlite3StrBINARY` (the shared name from
    `src/global.c:421`) as a pointer-equality shortcut, though other sites compare that name with
    `sqlite3_stricmp`.
- **Check:** Identity checks against built-ins compare against the shared static names by pointer. A
  violation is `strcmp` against a built-in's literal name, which also matches user lookalikes.
- **Applies when:** A closed set of built-in identities must be recognised often and user objects may
  share names.
- **Don't apply when:** Names arrive from outside (parsed text) and are not interned to the same
  storage.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## DOC: Comments and documentation

### SQLITE-DOC-001: Begin every source file and test script with the dated public-domain blessing (never a copyright or licence notice, never altered), followed by a paragraph saying what the file contains; harness modules also catalogue the commands they provide.

- **Rationale:** The code is public domain, and a uniform header states that. The summary paragraph
  tells a reader where a responsibility lives without reading the body; a command catalogue gives a
  harness file's interface at a glance.
- **Evidence:**
  - `src/main.c:1-12`: date, "The author disclaims copyright ... here is a blessing", then "Main file
    for the SQLite library". Area A. `src/pager.c:12` (D), `src/where.c:12` (G), `src/build.c:12`
    (H), `src/btree.c:12` (C), `src/expr.c:12` (F) all open their description on the line after the
    banner.
  - `AGENTS.md:23-25`: "New source files carry no copyright or license header. Instead they begin
    with the SQLite blessing ... Never remove or alter the blessing in an existing file."
  - Search (my own): 151 of the 152 `.c`/`.h`/`.in`/`.y` files in `src/` carry "May you do good and
    not evil"; the exception `src/printf.c:1-3` has its own public-domain note. 145 of 149 `src/*.c`/
    `*.h` files put a description paragraph right after the banner (window.c gives its description in
    the next comment block). 1,204 of 1,216 `test/*.test` files carry the blessing; 356 say "focus
    of this file/script". Only 15 of 76 `tool/*.tcl`/`*.c` files carry it, so the rule covers `src/`
    and `test/`.
  - `src/vdbesort.c:12-19` (E) and `src/rowset.c:13-20` (B): the opening paragraph grows into a design
    description.
  - `src/test_vfs.c:13-26` and `test/tester.tcl:16-90`: harness files list their commands. Area I.
- **Check:** `rg --files-without-match 'May you do good and not evil'` over `src/` and `test/*.test`;
  any hit other than printf.c is a violation, as is a file with a licence block or an edited blessing.
  Open new files: the line after the banner starts a "This file contains ..." paragraph.
- **Applies when:** The project has a single provenance statement for every file.
- **Don't apply when:** The project is licensed. Use its own header, and never copy a public-domain
  dedication into private or licensed code. The summary-paragraph part applies everywhere.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language (the summary paragraph; the blessing itself is SQLite's choice)

### SQLITE-DOC-002: Put a `/* ** ... */` block comment above every non-trivial function saying what it does, what each argument means, what it returns, who frees returned memory and with what, what happens on OOM, its preconditions, and what success does not guarantee.

- **Rationale:** With manual ownership and sticky OOM, the contract cannot be read from the signature;
  the header comment is the contract, and readers of the amalgamation have nothing else.
- **Evidence:**
  - `src/loadext.c:553-564`: return codes and "The calling function should free this memory by
    calling sqlite3DbFree(db, )". Area A.
  - `src/util.c:1885-1890`: "obtained from malloc and must be freed by the calling routine";
    `src/util.c:2148-2155`: on OOM "the original VList returned ... To destroy a VList, simply pass it
    to sqlite3DbFree()"; `src/hash.c:236-237`: "If a malloc fails, then the new data is returned and
    the hash table is unchanged"; `src/printf.c:1724-1731`: reference count starts at 1, "Call
    sqlite3RCStrUnref() to free", returns 0 on OOM. Area B.
  - `src/btree.c:2252-2256`: "a return of SQLITE_OK does not guarantee that the page is well-formed.
    It only shows that we failed to detect any corruption". Area C.
  - `src/expr.c:1106-1111`: on OOM sets mallocFailed, "free the subtrees and return NULL";
    `src/expr.c:2151-2160`: argument origin, OOM frees the whole list, non-NULL guarantees the append.
    Area F.
  - `src/fkey.c:143-150`: what is searched and what `*ppIdx` holds on each outcome. Area H.
  - `AGENTS.md:225-229`: comments before a function explain "what the function does, what its arguments
    mean, and what it returns (not how it is implemented)".
  - Search (my own, heuristic over the 79 core files): 2,876 of 3,293 function definitions (87%) are
    directly preceded by a block comment. Most of the rest are groups of tiny siblings under one shared
    comment (os.c wrappers, vdbeapi.c accessors).
- **Check:** Each function definition is preceded by a `/*` block with `**` lines, unless it is one of
  several tiny siblings covered by one comment. For functions that take, return or resize heap
  objects, the comment names the free routine and the failure behaviour. A violation is an allocating
  function with no ownership text, or a constructor with no word on OOM.
- **Applies when:** Any long-lived codebase with manual memory or non-obvious contracts.
- **Don't apply when:** The function is a trivial accessor whose name is the contract, or a doc tool
  requires a different structured format (keep the content, change the syntax).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-DOC-003: Give every struct field a trailing `/* */` comment on its own line stating its meaning and units, and give each parameter of a multi-line function signature the same, except for parameters whose meaning is fixed by a standard callback shape.

- **Rationale:** Field semantics (units, whether a size counts blocks or bytes, what 0 means) cannot be
  guessed from the name. A reader understands a structure or call without reading its users, and an
  uncommented new field stands out in review.
- **Evidence:**
  - `src/legacy.c:31-35`: per-parameter comments. Area A.
  - `src/mem5.c:96-98`: "Smallest possible allocation in bytes", "Number of szAtom sized blocks in
    zPool"; `src/rowset.c:109-117`. Area B.
  - `src/btreeInt.h:286-300`; `src/backup.c:22-41`. Area C.
  - `src/pcache.c:42-53` and `:333-339` (sqlite3PcacheOpen parameters); `src/memdb.c:71-81`. Area D.
  - `src/func.c:1548-1558`. Area F. `src/window.c:2922-2938`. Area G. `src/fkey.c:320-329`,
    `src/json.c:375-395`. Area H.
  - `AGENTS.md:225-229`: comments ahead of a structure say "what the structure represents and what
    invariants it maintains".
  - Search (my own, struct bodies in the core files plus sqliteInt.h and the subsystem headers): 2,017
    of 2,078 member lines (97%) carry a trailing comment. In multi-line function signatures, 2,528 of
    3,617 parameter lines (70%) do; the most common uncommented ones are the fixed SQL-function shape
    (`sqlite3_context *context`, `int argc`, `sqlite3_value **argv`), `Parse *pParse`, `sqlite3 *db`
    and `NotUsed` parameters. So the parameter part is the norm, not universal.
- **Check:** Scan struct definitions for members with no trailing comment: each is a violation. In
  signatures that span lines, parameters other than standard callback arguments and the ubiquitous
  `db`/`pParse` should carry a comment.
- **Applies when:** Structs are long-lived, central and read far more often than written; functions
  take several positional arguments of the same type.
- **Don't apply when:** Types are small value types with self-explanatory fields, or the language has
  docstrings or typed signatures that carry the same information.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-DOC-004: Treat the public header as the specification, with testable statements marked `^`, and tag the code that implements a documented requirement with `IMPLEMENTATION-OF:`, `EVIDENCE-OF:`, `IMP:` or `EV:` plus its requirement ID `R-nnnnn-nnnnn` (and, in the long forms, the requirement text).

- **Rationale:** Every documented promise can be traced to the code that keeps it (and to tests that
  check it), and a requirement whose code is changed or deleted can be found. This is how SQLite shows
  conformance to its own documentation.
- **Evidence:**
  - `src/sqlite.h.in:24-26`: "This file is the authoritative source on how SQLite interfaces are
    supposed to operate"; `src/sqlite.h.in:122`: `^(` marks testable text. Area A.
  - `src/legacy.c:99-101`: `EVIDENCE-OF: R-38229-40159` with its sentence; `src/main.c:3654`: `/* IMP:
    R-18321-05872 */` on a MISUSE return; `src/sqliteLimit.h:155-158`: `IMPLEMENTATION-OF:`. Area A.
  - `src/malloc.c:27-29`: `IMPLEMENTATION-OF: R-34391-24921`; `src/mem1.c:213`: `/* EV:
    R-46199-30249 */`. Area B.
  - `src/btree.c:2272`: `EVIDENCE-OF: R-28594-02890` for the page-type flag; `src/backup.c:176-178`.
    Area C.
  - `src/pcache.c:279-280`. Area D. `src/vdbeapi.c:108`, `src/vdbeaux.c:4169`. Area E.
  - `src/func.c:192-193` (`IMP: R-23979-26855` for abs()); `src/resolve.c:1248-1255` (four marks for
    likely/unlikely). Area F.
  - `src/where.c:4788`: `/* EV: R-30545-25046 */`. Area G.
  - `src/pragma.c:530`, `src/vacuum.c:175`. Area H.
  - Search (my own): 218 requirement marks in 37 files under `src/` (36 excluding tclsqlite.c).
  - Narrowing: the R-numbers themselves do not appear in `sqlite.h.in`; the header carries the `^`
    markers and the IDs are cited at the implementing lines.
- **Check:** Behaviour that the public documentation promises with a `^` statement has an R-number
  mark at the implementing line. A violation is a documented edge case (such as
  `abs(-9223372036854775808)`) implemented with no mark, or behaviour changed without updating the
  header statement.
- **Applies when:** The project publishes a precise specification and needs traceability, for example
  for certification.
- **Don't apply when:** There is no numbered requirements document to link to.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-DOC-005: Link distant code that must stay consistent with a shared `tag-YYYYMMDD-N` marker (or `tag-YYYYMMDDa`) placed at every site, and use `testtag-` to link a branch to the test that covers it.

- **Rationale:** A unique greppable token ties an assumption to the code that guarantees it, across
  files and without line numbers. When one site changes, a grep finds the others.
- **Evidence:**
  - `src/loadext.c:612` and `src/os.c:269`: `tag-20210611-1` at the filename limit and the assert that
    relies on it; `src/sqliteInt.h:2096` ("See multiple instances of tag-20230109-1") and
    `src/main.c:2016`. Areas A and B.
  - `src/util.c:371-373`: `tag-20240227-a`, "See also tag-20240227-b". Area B.
  - `src/wal.c:619` and `:2054` (`/* ^-- verifies tag-20260903-1 */`); `src/pager.c:5868` and `:5885`
    (`tag-20230419-2`); `src/wal.c:961`, `:982`, `:2691` (`tag-20200519-1`). Area D.
  - `src/vdbeapi.c:1734` and `:1809` (`tag-20240917-01`); `src/vdbe.c:699` (`tag-202607231411`). Area E.
  - `src/func.c:133` and `:368`: `/* vvvvvv---- See tag-20260418-01 */` on the same trick twice.
    Area F.
  - `src/whereexpr.c:1571` and `:1797` (`tag-20220128a`); `src/select.c:8835` and `src/where.c:7338`
    ("Search for tag-20250414a to see other cases"); `src/whereexpr.c:2050-2054`
    (`testtag-20230227a/b/c` on `testcase()` lines), verified in `test/join.test:1056-1059`. Area G.
  - `src/trigger.c:1116`, `src/printf.c:1135` ("Because of tag-20240424-1"), `src/resolve.c:2045`
    ("Test of tag-20240424-1"). Areas H, B, F.
  - Search (my own): 46 distinct tag IDs in `src/` and `test/`, used in 25 core source files across all
    eight production areas; 36 appear at two or more sites. Of the rest, some pair with `ext/` (e.g.
    `tag-20230904a`, `src/sqliteInt.h:1033`) and some are single, e.g. `src/btree.c:8441`,
    `src/analyze.c:1328`. `src/where.c:3612` cites "tag-202002240-1", a typo for the
    `tag-20200224-1` at `src/where.c:3188`.
- **Check:** `rg -o 'tag-[0-9]{8}[-0-9a-z]*' src test | sort | uniq -c`: each tag should appear at
  least twice, and every site with a tag shares one invariant. A comment saying "see elsewhere" or
  "this must match" should name a tag. A violation is a one-sided or misspelt tag, or a cross-file
  coupling explained only in prose at one end.
- **Applies when:** Fixes need matching logic in several files, or an assumption in one place is
  guaranteed by code in another.
- **Don't apply when:** The coupled code is adjacent, or can be factored into one function.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-DOC-006: Cite beside special-case code what motivated it (ticket, check-in hash, forum post, bug date, fuzzer case, TH3 or `.test` case), state for kept-bad behaviour what it protects and why it cannot change, and give a feature with a bug history a dated list; regression tests record the same provenance.

- **Rationale:** Many guards look unnecessary until you see the input that broke them. The citation
  stops a "cleanup" that would bring the bug back, and lets whoever breaks a test find the original
  report.
- **Evidence:**
  - `src/loadext.c:596-601` ("Ticket #1863"), `src/loadext.c:612-618` (two forum links and a dated
    follow-up), `src/sqliteLimit.h:321` ("See Bug 2026-10-04T05:35:14Z"). Area A.
  - `src/util.c:22-29`: MSVC workarounds citing timestamped forum posts; `src/malloc.c:252-256`: the
    Firefox DMD reason "do not attempt to optimize out the following xRoundup() call";
    `src/os.h:65-76`: the dated history behind the `etilqs_` prefix. Area B.
  - `src/btree.c:1695` (`/* TH3: corrupt140 */`), `:1876`, `:8090` (`/* dbfuzz001.test */`);
    `src/dbstat.c:344-347` (dbsqlfuzz hash). Area C.
  - `src/pager.c:1147` (`/* ticket fb3b3024ea238d5c */`), `src/wal.c:4238` (check-in URL) and `:4246`
    (`/* TH3 test case: cov1/corrupt155.test */`). Area D.
  - `src/resolve.c:846` ("See ticket [b92e5e8ec2cdbaa1]"), `src/date.c:191` (`/* Forum post
    2025-09-17T10:12:14z */`), `src/func.c:438-441` (back-out of check-in [5fc125d362df4b8] "for
    compatibility of applications that exploited the old buggy behavior"). Area F.
  - `src/whereexpr.c:348-355`: "Getting this right has been a persistent source of bugs" with six dated
    URLs; `src/whereexpr.c:1616` ("See bug 2026-11-04T00:59:22Z"); `src/select.c:4694`;
    `src/window.c:845`. Area G.
  - `test/aggnested.test:72` ("Test cases for ticket [bfbf38e5e9956ac69f]"), `:248-249` ("2019-08-31 /
    Problem found by dbsqlfuzz"); `test/negzero.sql:30`; `doc/writing-test-cases.md:41-44`
    ("Commentary should go in comments", not `.print`). Area I.
- **Check:** Code that handles a historic bug, a platform defect or an unusual input carries a
  traceable reference (ID, hash, URL or date); compatibility quirks name the constraint; a test added
  for a bug names the bug. A violation is an unexplained magic branch, "see the bug" with no ID, a
  workaround with no date or source, or a mysterious regression case.
- **Applies when:** The code has a long bug history and defensive branches that look removable.
- **Don't apply when:** Never entirely; scale the citation to the surprise.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-DOC-007: Open a subsystem file with a design essay (algorithm, format, trade-offs, measured numbers), draw byte layouts as diagrams or offset tables beside the code that reads them, and draw a stateful protocol as an ASCII state diagram listing every permitted transition and the function that performs it.

- **Rationale:** Design knowledge lives with the code. Offsets and field order are what readers get
  wrong, and a picture beside the code keeps the two in step. A transition-to-function list lets a
  reviewer check that a new code path makes only a legal move; measured numbers stop blind re-tuning.
- **Evidence:**
  - `src/rowset.c:13-20` and `src/bitvec.c:12-20`: opening essays on the data structure and its usage
    pattern. Area B.
  - `src/btreeInt.h:54-60`: "The format of the file header is as follows: OFFSET SIZE DESCRIPTION"
    table. Area C.
  - `src/pager.c:134-140` (seven-state diagram), `:157-160` ("List of state transitions and the C
    [function] that performs each"), `:349` ("See also: assert_pager_state()");
    `src/os_unix.c:1856-1863`: allowed lock transitions with inserted intermediate states;
    `src/wal.c:403-410`: "schematic view of the complete 136-byte header of the wal-index";
    `src/pager.c:4908-4912` (single-allocation layout); `src/pcache1.c:19-23` (cache-line diagram);
    `src/os_kv.c:389-392` (encoding format). Area D.
  - `src/vdbesort.c:12-20`: the sorter's design opens the file. Area E.
  - `src/json.c:40-45` (JSONB encoding specification); `src/fkey.c:19-25` (deferred vs immediate FK
    design); `src/vacuum.c:89-96` (disk space and writes per page); `src/pragma.c:39-40` ("The value
    of 2000 is chosen empirically ..."); `src/analyze.c:12-18`. Area H.
  - Narrowing: full state diagrams with transition-to-function lists are found in the pager and VFS
    files (area D); the essay and layout parts span B, C, D, E, H.
- **Check:** Each subsystem file has a top-of-file or top-of-section design comment. Every function
  that serialises or parses a binary layout has a nearby diagram or offset table. Every `eState`/
  `eLock`-style field has a documented set of legal transitions. Tuning constants say how they were
  chosen. A violation is magic offsets with no layout description, or a state field with no
  documented transitions.
- **Applies when:** The code owns a persistent format or a multi-step protocol, or a module's shape
  is not obvious from its interface.
- **Don't apply when:** The module is small and its design obvious, or an external specification
  already holds the layout (then cite it).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-DOC-008: Number or letter the conditions listed in a comment and tag each guard in the code with the same label; never renumber when a condition is retired, but keep its slot marked `(**)` with a "Was:" note.

- **Rationale:** Readers can match each line of code to the reasoning that justifies it, reviewers can
  see if a case is missing, and stable numbers keep bug reports and other comments that cite
  "restriction (17d)" valid.
- **Evidence:**
  - `src/btree.c:5318-5334`: conditions 1)-6) for the direct overflow read, then `/* (1) */`,
    `/* (2) */`, `/* (3,4,5) */`, `/* (6) */` on the guard. Area C.
  - `src/expr.c:2890-2900` (rules (2a)-(4b)) and `:2927-2931` (`/* rule (3) */`, `/* rule (4a) */`,
    `/* rule (4b) */`). Area F.
  - `src/select.c:4466-4477` (flattening constraints, retired items kept as "(**) ... Was:"),
    `:4506-4509` ("Restriction (10) was removed from the code on 2005-02-05"), `:4659-4667` (`/*
    Restriction (13) */` and others on each guard); `src/select.c:5431-5437` (retired push-down item
    (1)) and `:5534`, `:5537`; `src/whereexpr.c:1055-1061` and `:1069-1071` (`/* (1) */`-`/* (3) */`);
    `src/where.c:5811-5822` (lettered conditions (aa)-(dd)). Area G.
  - `src/insert.c:667` (conditions a)-c) in the header) and `:702-704` (`/* condition (a) above */`
    ...); `src/alter.c:517-524` (numbered cases); `src/fkey.c:317-318` (steps "I.1" and "D.1" defined
    at the top of the file). Area H.
  - Search (my own): `/* (N) */`-style guard tags occur in select.c (40), where.c (22), whereexpr.c
    (11), insert.c (8), expr.c (6), btree.c (3). Retired `(**)` placeholders occur only in select.c (9).
- **Check:** A function that declines work for several reasons lists them numbered in its header; each
  early return or sub-condition carries the matching tag. A violation is an untagged guard, a tag with
  no list entry, or a list renumbered after a condition was removed.
- **Applies when:** A routine has many eligibility conditions, often added one at a time after bugs.
- **Don't apply when:** There are only one or two conditions and they read plainly.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-DOC-009: Give a code generator or query rewriter a header comment that shows what it produces: before/after SQL, pseudo-code of the emitted program, or a register-layout table.

- **Rationale:** Rewrites and generated VDBE programs are hard to infer from the C that builds them; a
  worked example of input and output is the only place a reader sees the program being built, and lets
  them check the code against the intent.
- **Evidence:**
  - `src/expr.c:6560-6577`: "x BETWEEN y AND z / The above is equivalent to / x>=y AND x<=z", and the
    result modes of `exprCodeBetween`. Area F.
  - `src/window.c:17-24` ("SELECT REWRITING", original and transformed SQL) and `:2584-2592`
    (pseudo-code for each frame type); `src/select.c:4444-4452` (flattening example);
    `src/select.c:5403-5411` (push-down: query "Transformed into:" the rewritten one). Area G.
  - `src/insert.c:838-846`: "The code generated follows one of four templates", with pseudo-code;
    `src/trigger.c:1505-1519`: register table `reg+0 OLD.rowid ... reg+N+N+1 NEW.*`;
    `src/fkey.c:126-141`: "VDBE Calling Convention" example with register contents. Area H.
- **Check:** Functions that transform queries, emit more than a handful of opcodes, or define a
  register-array convention carry at least one worked example of output or a register layout in their
  header. A violation is a large rewrite or emit routine whose comment only restates its name.
- **Applies when:** Code builds programs, queries or other code whose shape differs from the builder's.
- **Don't apply when:** The emitted code is a single obvious instruction.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SQLITE-DOC-010: Record an abandoned or rejected approach where someone would retry it: a dated note saying what was tried and why it was dropped, or disabled code kept under `#if 0` with the reason on the `#if 0` line.

- **Rationale:** Ideas are often tried and dropped for measurable reasons (no speed-up, broken test
  output, superseded by other code). Keeping the reason at the site saves the next maintainer from
  repeating the experiment.
- **Evidence:**
  - `src/memdb.c:489`: `#if 0 /* Not used because of SQLITE_IOCAP_POWERSAFE_OVERWRITE */`;
    `src/memdb.c:719`: `#if 0 /* Never used. Modern cores only call xCurrentTimeInt64() */`. Area D.
  - `src/vdbeaux.c:4002-4012`: `#if 0 /* Inlined into the OP_MakeRecord opcode */`, with the dated
    history and "kept here for historical reference only". Area E.
  - `src/where.c:934-937`: "2025-01-03: I experimented with a new rule ... the idea was not
    committed"; `src/wherecode.c:182`: `#if 0 /* Better output, but breaks many tests */`;
    `src/select.c:5600`: `#if 0 /* These checks now done by sqlite3ExprIsSingleTableConstraint() */`;
    `src/select.c:4698`: commented-out `(3b)-omitted` condition kept in place. Area G.
  - `src/vacuum.c:220-226`: "(Later:) I tried setting "PRAGMA vacuum_XXXXXX.journal_mode=OFF" but that
    actually made the VACUUM run slower", with the explanation. Area H.
  - Exceptions: `#if 0` is also used for debug toggles that say what enabling them does (e.g.
    `src/btree.c:172-173`, `src/vdbesort.c:146`); a few blocks carry no reason (`src/trigger.c:99`,
    `src/wherecode.c:652`, `src/os_unix.c:3546`).
- **Check:** Disabled code blocks and notes about rejected designs sit next to the code they would
  change and give the reason. A violation is an unexplained `#if 0` block, or commented-out code with
  no rationale.
- **Applies when:** Design or optimisation experiments are tried and dropped in code others will tune
  later.
- **Don't apply when:** The dead code has no plausible future; delete it, since version control holds
  history.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### SQLITE-TST-001: Mark with `testcase(X)` each boundary value (the limit and one beyond), each bit of a mask test, each case label that shares a body, and each flag or enum value that changes behaviour, so that coverage builds prove each one was reached.

- **Rationale:** Branch coverage shows only that a branch went both ways, not that `n==limit`, a particular mask bit, or each of several `case` labels routed to one block was ever exercised. `testcase(X)` turns each such condition into its own branch in coverage and debug builds and is empty in release builds, so missed boundaries show up as uncovered branches at no runtime cost.
- **Evidence:**
  - `src/sqliteInt.h:490-512`: states the purpose (boundary values, each bit of a bitmask, switch cases sharing a block); the macro adds `__LINE__` to `sqlite3CoverageCounter` under `SQLITE_COVERAGE_TEST`/`SQLITE_DEBUG`, is empty otherwise and empty under `SQLITE_MUTATION_TEST`.
  - `AGENTS.md:251`: "Use testcase(X) to mark boundary values that tests need to exercise."
  - A: `src/auth.c:221-226` (each optional argument NULL, with a comment saying why); `src/status.c:246-248` (one per op of a shared case arm).
  - B: `src/util.c:1166-1168` (comparison result -1/0/+1); `src/util.c:1225-1227` (18, 19, 20 digits); `src/mem1.c:131`, `src/mem1.c:141` (size already a multiple of 8 or not).
  - C: `src/btree.c:1226-1227` (`surplus==maxLocal` and `maxLocal+1` before `if( surplus <= maxLocal )`); `src/btree.c:6654` (`iTrunk==mxPage` before a corruption check); `src/btree.c:9602-9603` (each `eState` value).
  - D: `src/wal.c:1278-1280` (`mxFrame` at `HASHTABLE_NPAGE_ONE` minus one, equal, plus one).
  - E: `src/vdbe.c:3779-3783` (paired varint boundaries 127/128 up to 2^47); `src/vdbeaux.c:5280-5287` (one per serial type); `src/vdbemem.c:1375-1377` (nAlloc 0/31/32).
  - F: `src/tokenize.c:280-284` (one per whitespace character in a shared case); `src/expr.c:2711-2714` (one per case label); `src/func.c:542-543` (`n==limit` and `n==limit+1` right above `if( nByte>limit )`); `src/expr.c:6626-6635` ("Ensure adequate test coverage": all eight combinations of three conditions); `src/parse.y:81` (`yytestcase` mapped to `testcase` so generated parser code takes part).
  - G: `src/where.c:4630-4633` (`iTerm` 15, 16, 31, 32); `src/select.c:292`; `src/whereexpr.c:638-641` (one per flag of an OR'd mask test).
  - H: `src/update.c:1002-1003` (`i==31`, `i==32` at the 32-bit mask edge); `src/fkey.c:1499-1500` (VIRTUAL and STORED); `src/json.c:614` (`nUsed+N==mx+1` before `>mx+1`).
  - Search: 978 `testcase(` occurrences in 42 files under `src/`.
- **Check:** At each comparison against a limit, look for `testcase()` on the equality case (and, for length limits, on limit+1); at each multi-label `case` arm, one `testcase` per label; at each OR'd flag test, one per flag. A violation is a new `>`/`>=` bound or shared case arm with no marker. Older code is not uniform (the F reader found limit checks without the pair at `src/expr.c:864`, `src/expr.c:1308`, `src/resolve.c:1730`), so audit new or changed code.
- **Applies when:** The project measures branch coverage (ideally toward 100% or MC/DC) and has tooling that can see the marker.
- **Don't apply when:** Coverage is not measured; the markers are then noise.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-TST-002: Follow every branch instruction the code generator emits with a `VdbeCoverage*` macro (one `VdbeCoverageIf` per alternative when the opcode is computed, `NeverTaken`/`NeverNull` with a comment when an outcome is impossible), so a coverage build can report generated branches never taken.

- **Rationale:** Coverage of the C code does not cover the bytecode programs it generates. The macros record the source line of each emitted branch so the test harness can show each generated jump was taken both ways; impossible directions are declared so they are not reported as misses.
- **Evidence:**
  - E: `src/vdbe.h:362-401`: macros documented; "Every VDBE branch operation must be tagged with one of the macros above" (`:386`), and the test application "is responsible for ... reporting byte-code branches that are never taken" (`:395-397`). `src/vdbe.h:402-426`: definitions, empty unless `SQLITE_VDBE_COVERAGE`.
  - E: `src/vdbe.c:190-228`: `vdbeTakeBranch` asserts a branch never goes a direction declared impossible and forwards each taken branch to the callback.
  - A: `src/main.c:4673-4681`: `SQLITE_TESTCTRL_VDBE_COVERAGE` installs the callback.
  - F: `src/expr.c:820-825` (`testcase` plus `VdbeCoverageIf` per comparison opcode); `src/expr.c:842` (`OP_NotNull ...; VdbeCoverage(v);`).
  - G: `src/window.c:1597-1615` (`VdbeCoverageIf` per `eCond`, `VdbeCoverageNeverNullIf` with "NULL case captured by the OP_MustBeInt"); `src/window.c:2063` (`VdbeCoverageNeverTaken` after an `OP_SeekRowid` that cannot miss); `src/wherecode.c:2271-2276`; `src/select.c:868`.
  - H: `src/build.c:4072-4073` ("Calls to this routine must be followed by VdbeCoverage(v)"); `src/alter.c:499`; `src/fkey.c:350-355`.
  - I: `src/test_vdbecov.c:14-33` (harness collects branch bits per source line); `test/tester.tcl:537-539` (`vdbe_coverage start`); `test/tester.tcl:1384-1415` (`vdbe_coverage_report` writes vdbe_coverage.txt of never-taken branches).
  - Search: 411 `VdbeCoverage` occurrences in 17 files under `src/`.
- **Check:** After each `sqlite3VdbeAddOp*` that emits a jump opcode, the next statement is a `VdbeCoverage*` macro; a computed opcode has one `VdbeCoverageIf` per possible value; Never* variants carry a reason. A violation is a conditional jump with no tag. Known gaps exist (the F reader found `OP_IfNullRow`, a jump opcode per `src/vdbe.c:3005`, emitted untagged at `src/expr.c:4812`, `src/expr.c:5325`, `src/expr.c:6179`), so audit new code.
- **Applies when:** The code generates programs (bytecode, queries, state machines) whose branch coverage should itself be measured.
- **Don't apply when:** Nothing is generated, or the generated code is never run under coverage measurement.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-003: Build zero-cost test seams into production code (numbered `sqlite3FaultSim(N)` points, `SimulateIOError` macros, the replaceable system-call table, `sqlite3_test_control` operations, benign-malloc brackets, PRNG save/restore), each compiled out by `SQLITE_UNTESTABLE` or present only under `SQLITE_TEST`, and give each fault point a code that names one simulated condition and is never changed or reused for another.

- **Rationale:** Some failure paths cannot be reached from valid or merely corrupt input because an earlier check catches the problem first, and real I/O or thread failures are hard to provoke. Seams let tests force or bypass each one on demand so full branch coverage is achievable, while deployed builds carry no hooks. Stable codes keep old test programs working.
- **Evidence:**
  - B: `src/util.c:40-64`: "In deployment, sqlite3FaultSim() *always* return SQLITE_OK"; "Each call to sqlite3FaultSim() should have a unique code. To prevent legacy testing applications from breaking, the codes should not be changed or reused"; implementation under `#ifndef SQLITE_UNTESTABLE`.
  - A: `src/sqliteInt.h:5216-5220`: becomes the constant `SQLITE_OK` under `SQLITE_UNTESTABLE`; `src/main.c:4314` (whole `sqlite3_test_control` body dropped when untestable); `src/main.c:4420-4432` (`FAULT_INSTALL` installs the callback); `src/prepare.c:676` (code 300); `src/notify.c:257`, `src/notify.c:298` (benign-malloc brackets around an allocation whose failure degrades gracefully).
  - B: `src/threads.c:70-75`, `src/threads.c:158-163` (code 200 forces worker threads to run sequentially); `src/os_common.h:49-87` (`SimulateIOError`/`SimulateDiskfullError` exist only under `SQLITE_TEST`); `src/fault.c:29` (benign hooks under `#ifndef SQLITE_UNTESTABLE`); `src/random.c:132-157` (PRNG save/restore under `#ifndef SQLITE_UNTESTABLE`, for `sqlite3_test_control`).
  - C: `src/btree.c:2146`, `src/btree.c:2174` (code 422, "1st of 2"/"2nd of 2", bypasses free-space corruption checks so deeper checks can be tested); `src/btree.c:6415` (412 forces a page re-init).
  - D: `src/pager.c:6574` (`if( sqlite3FaultSim(400) ) return SQLITE_IOERR;`); `src/wal.c:723` (650); `src/os_unix.c:419-432` (syscall table "to facilitate fault injection during testing"); `src/os_unix.c:733` (`unixSetSystemCall`); `src/os_win.c:345-350` (same table on Windows).
  - E: `src/vdbeaux.c:3351` (203 forces `SQLITE_IOERR_WRITE`); `src/vdbesort.c:647` (201); `src/vdbe.c:7232` (900).
  - F: `src/parse.y:593` (700 fails the parser-stack realloc); `src/date.c:597-607`, `src/date.c:614-622` (`bLocaltimeFault`/`xAltLocaltime` under `#ifndef SQLITE_UNTESTABLE`); `src/func.c:3503-3509` and `src/expr.c:5051-5055` (test-only SQL functions only when testable).
  - H: `src/insert.c:3327-3333` (411 "allows this corruption test to be bypassed during testing"); `src/vtab.c:744-747` (901 simulates OOM).
  - I: `src/test_syscall.c:13-17`, `src/test_syscall.c:450-453` (harness swaps syscall entries through `xSetSystemCall`).
  - Code reuse search (`sqlite3FaultSim(<literal>)` in `src/`, 31 call sites): codes shared by sites simulating the same condition are 200 (threads.c, twice), 100 (vdbesort.c allocations, twice), 412 (btree.c re-init, twice), 422 (btree.c, labelled 1st/2nd of 2), 411 (corruption-check bypass in btree.c:5356 and insert.c:3328). Code 700 is used for two unrelated purposes, `src/parse.y:593` (realloc failure) and `src/where.c:4378` (forcing a covering-index decision): a violation of the stated rule.
- **Check:** Every hook compiles to nothing or a constant without `SQLITE_TEST`, or under `SQLITE_UNTESTABLE`. Hard-to-reach error branches have a hook or are reachable by OOM/I/O injection. Grep all `sqlite3FaultSim(` literals: a new code must not already be in use for a different condition; changing an existing code is a violation.
- **Applies when:** Some failure or defensive paths cannot be reached through public inputs, and coverage of them is required.
- **Don't apply when:** Every path is reachable through ordinary inputs or dependency injection, or in-library hooks are unacceptable for size or attack surface and an external fault injector exists.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-004: Mark conditions that only affect speed (`/*OPTIMIZATION-IF-TRUE*/`, `/*OPTIMIZATION-IF-FALSE*/`, `OK_IF_ALWAYS_TRUE()`/`OK_IF_ALWAYS_FALSE()`), so coverage review accepts them going one way and mutation testing can force them constant without changing results.

- **Rationale:** Under a 100% branch-coverage rule, a shortcut that tests never skip would count as uncovered. The marker records that the answer stays correct either way; the macro form lets a mutation build replace the condition with a constant and confirm that.
- **Evidence:**
  - A: `src/sqliteInt.h:20-34`: legend for the comment markers ("allowed to always be false and the correct answer is still obtained, though perhaps more slowly"); `src/sqliteInt.h:573-586`: `OK_IF_ALWAYS_TRUE/FALSE` become `(1)`/`(0)` under `SQLITE_MUTATION_TEST`; `src/sqliteInt.h:503-504` (`testcase` is empty in that build).
  - B: `src/hash.c:57`, `src/hash.c:164`; `src/rowset.c:346-360` ("A valid tree is still generated without this branch"); `src/util.c:2113`.
  - D: `src/pcache.c:226`, `src/pcache.c:253`, `src/pcache.c:596`.
  - E: `src/vdbe.c:286`, `src/vdbe.c:3107`.
  - F: `src/expr.c:1473` (single-digit `?N` fast path).
  - G: `src/select.c:93`, `src/select.c:183`, `src/select.c:6219` (`OK_IF_ALWAYS_TRUE`).
  - Search: comment markers in 7 files (rowset.c 10, vdbe.c 6, pcache.c 3, hash.c 2, sqliteInt.h 2 legend, util.c 1, expr.c 1); `OK_IF_ALWAYS_*` used only in select.c (6 sites).
- **Check:** Every marked branch can be removed or forced without changing results. A violation is a marker on a branch that matters for correctness, or (in code held to full coverage) an unmarked pure shortcut that tests always take one way. Lines that coverage cannot reach at all are a different case, covered by SQLITE-TST-009 (`/*NO_TEST*/`).
- **Applies when:** Branch coverage is enforced, or mutation testing is part of the process.
- **Don't apply when:** Coverage is not enforced; the markers are then only comments.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-005: Guard each optional query optimisation with a named bit tested through `OptimizationEnabled()`/`OptimizationDisabled()`, listed in the one central table, so tests can switch it off at run time and check the answers are unchanged.

- **Rationale:** An optimisation must never change results. A per-connection mask set through `SQLITE_TESTCTRL_OPTIMIZATIONS` lets the test suite (and SQL Logic Test) run the same SQL with each optimisation disabled and compare outputs, catching wrong-answer bugs directly.
- **Evidence:**
  - A: `src/sqliteInt.h:1960-2001` (one numbered bit per optimisation, "used by the sqlite3_test_control(SQLITE_TESTCTRL_OPTIMIZATIONS,...) interface to selectively disable various optimizations"); `src/sqliteInt.h:2006-2010` (the macros); `src/main.c:4566-4578` (states the purpose: "run the same SQL multiple times with various optimizations disabled to verify that the same answer is obtained").
  - E: `src/vdbeaux.c:2757-2758` (`SQLITE_OmitStmtJrnl`).
  - F: `src/expr.c:4086-4088` (`SQLITE_BloomFilter`).
  - G: `src/select.c:4639` (flattener returns at once when disabled); `src/where.c:7262-7266`; `src/where.c:5835-5838` (".testctrl opt -starquery"); `src/whereexpr.c:1069`; `src/window.c:1302`; `src/select.c:9168-9171` ("Use the SQLITE_GroupByOrder flag ... to disable this optimization for testing purposes").
  - H: `src/analyze.c:1228` (`SQLITE_Stat4`).
  - I: `src/test1.c:8610`, `src/test1.c:9508` (`optimization_control` Tcl command); used in 23 test files (e.g. `test/coveridxscan.test:48`).
  - Search: `Optimization(Enabled|Disabled)(` in 10 files under `src/` (where.c 17, select.c 15, analyze.c 6, others 1-2).
- **Check:** Every optional transform tests a named bit before acting, and the bit appears in the table at `src/sqliteInt.h:1968`. A violation is a new optimisation with no disable switch. Not every bit is an optimisation (`SQLITE_DevTest`, `SQLITE_ReleaseReg` are test aids), and an exhaustive "every optimisation" claim was not verified.
- **Applies when:** The system applies semantics-preserving transformations whose correctness can be tested by comparison.
- **Don't apply when:** The transformation is required for correctness or termination.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-006: Give debug builds fixed debugger aids: named non-inlined breakpoint functions on every error, fault and traced opcode, `sqlite3Show*`/treeview dumpers, and per-module trace macros that compile to nothing unless enabled (masked traces with each bit documented centrally), with diagnostic SQL functions labelled as not part of the API.

- **Rationale:** Developers chasing OOM, corruption, locking or planner bugs get stable symbols to break on and print from, and detailed tracing stays in the source at zero cost in normal builds. Labelling diagnostics as non-API keeps the release library and interface from growing.
- **Evidence:**
  - A: `src/main.c:4047-4066`: `sqlite3CorruptError`/`MisuseError`/... "Serve as a convenient place to set a breakpoint in a debugger".
  - B: `src/malloc.c:224-237`: `test_oom_breakpoint`, "only purpose to to serve as a breakpoint for gdb", `SQLITE_NOINLINE` with an assert so the optimiser keeps it; `src/bitvec.c:299-305`, `src/bitvec.c:340` (`sqlite3ShowBitvec`, "From a debugger such as gdb"); `src/mutex_unix.c:306-310` (per-mutex `trace` flag); `src/mem2.c:472-476` (`sqlite3MemdebugDump` of unfreed allocations).
  - D: `src/pager.c:112-121` (`PAGERTRACE`, "Normally turned off", `#if 0`); `src/wal.c:254-262` (`WALTRACE` only under `SQLITE_TEST && SQLITE_DEBUG`); `src/pcache.c:57-68`, `src/pcache.c:100-104` ("Enable by changing the "0" to "1""); `src/os_kv.c:41-53`; `src/os_unix.c:1916` (`OSTRACE`, defined at `src/sqliteInt.h:604-613`). The `((...))` argument form gives C89 code a variadic macro.
  - E: `src/vdbe.c:129-150` (`test_trace_breakpoint`, with "break test_trace_breakpoint if pc=22"); `src/vdbeaux.c:197-215` (`test_addop_breakpoint`).
  - F: `src/treeview.c:17-21` (only with `SQLITE_DEBUG`), `src/treeview.c:2229-2254` (`sqlite3ShowExpr`, `sqlite3ShowSelect`, ...); `src/func.c:3274-3283` (`sqlite_filestat` "UNDOCUMENTED AND UNTESTED ... Do not use in production"); `src/func.c:3369-3381` (`fpdecode`, "not an API"); `src/date.c:1889-1895` (`datedebug`, "Subject to change").
  - G: `src/sqliteInt.h:1178-1215` (`TREETRACE` tests a bit of `sqlite3TreeTrace`, empty otherwise, with the flag-meaning table); `src/sqliteInt.h:1220-1252` (`WHERETRACE` and "Bits for the sqlite3WhereTrace mask"); `src/where.c:2509-2608` (`sqlite3ShowWhereTerm`/`Loop`); `src/where.c:7722-7726` (calls `sqlite3ShowWhereLoopList(0)` so the unused debug routine raises no warning).
  - I: `src/test_malloc.c:39-59` (`sqlite3Fault` runs on every simulated malloc failure, `sqlite3FirstFault` on the first per test case); `src/test_malloc.c:643-680` and `test/tester.tcl:708` (each allocation stamped with the running test's name).
- **Check:** Complex data structures have a debug-only dump function; error and fault sinks funnel through a named function a debugger can break on; tracing goes through a module's macro, never a bare `printf`/`fprintf(stderr`; each mask bit used appears in the central table; diagnostic SQL functions sit under `SQLITE_DEBUG` or a named `ENABLE` option with a non-API disclaimer. A violation is a debug dump compiled into release builds or an unconditional debug print.
- **Applies when:** C code is debugged interactively and has subsystems that need field diagnosis by developers.
- **Don't apply when:** A runtime with rich inspection or a structured logging framework with levels already provides this.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SQLITE-TST-007: Make test and debug builds exercise more machinery than release builds: force optional paths on, add throwaway allocations at layer entries so OOM reaches the callers' error handling, let stand-ins vary among their legal behaviours, compile optional test-relevant modules and make selected file-statics global under `SQLITE_TEST`, and shrink size thresholds so rare paths are reached with small data.

- **Rationale:** Locking asserts only fire if something is shared; third-party VFSes may allocate where the default one does not; callers must not come to depend on one legal ordering; and the pending-byte page, cache spills and page boundaries would otherwise need gigabyte files. Forcing these in test builds puts the rare code under test without changing release behaviour.
- **Evidence:**
  - A: `src/global.c:385-401` ("During testing, it is often desirable to move the pending byte ... run on files that are much smaller than 1 GiB"); `src/main.c:4463-4470` (`SQLITE_TESTCTRL_PENDING_BYTE`).
  - B: `src/os.c:40-74` (`DO_OS_MALLOC_TEST`, a 10-byte throwaway allocation under `SQLITE_TEST` because "some third-party implementations may" allocate); `src/os.c:89`, `src/os.c:229` (used in `sqlite3OsRead`, `sqlite3OsOpen`); `src/os.c:348-359` (`sqlite3OsInit` allocates so an init failure can be simulated; this one is unconditional); `src/threads.c:262-268` (throwaway allocation in the single-threaded join); `src/threads.c:239-245` (task runs at create or at join depending on pointer bits, per `src/threads.c:20-23`); `src/mem2.c:337-341` (debug realloc always moves the block "more likely to break").
  - C: `src/btree.c:2690-2698` (debug builds mark every persistent database sharable "This exercises the locking code"); `src/btree.c:84-88` (`sqlite3SharedCacheList` global under `SQLITE_TEST`, static otherwise); `src/dbpage.c:41-42`, `src/dbstat.c:25-26` (virtual tables built whenever `SQLITE_TEST` is set).
  - E: `src/vdbeaux.c:164-176` (`SQLITE_TEST_REALLOC_STRESS` grows the op array minimally "to force more frequent reallocs and hence provide more opportunities for simulated OOM faults").
  - I: `test/tester.tcl:95-102` (lock byte moved to 64 KB "without creating very large database files"); `test/tester.tcl:135` (`cache size 3` on every connection opened through the wrapper); `main.mk:1853` (`-DSQLITE_DEFAULT_PAGE_SIZE=1024` for testfixture); `main.mk:1869` (testfixture linked with `-DSQLITE_NO_SYNC=1`); `test/tester.tcl:1794` (crash children inherit the moved pending byte).
- **Check:** At each pluggable boundary, a test build contains the throwaway allocation; optional subsystems are compiled into test builds; debug builds turn on paths only some configurations reach; size-triggered behaviour has a test-time knob. A violation is a boundary whose error branch no test can reach, or a rare path reachable in tests only with production-scale data.
- **Applies when:** The build has configurations or size thresholds the default test run would not reach.
- **Don't apply when:** Forcing the path changes the behaviour being tested, or thresholds cannot be changed without changing what the code does.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-008: Expose internal counters (open files, searches, sorts, syncs, pager reads and writes, I/O errors) to the test harness, compiled only under `SQLITE_TEST`, so tests can assert on internal behaviour as well as on results.

- **Rationale:** A test can prove that sorting did or did not happen, that an index was used, or that no file handle leaked, which result rows alone cannot show; release builds carry none of the counters.
- **Evidence:**
  - B: `src/os.c:24-38` (I/O-error countdown and `sqlite3_open_file_count` under `SQLITE_TEST`); `src/os_common.h:92-97` (`OpenCounter(X)` counts only under `SQLITE_TEST`).
  - D: `src/pager.c:719-730` ("counters used for testing purposes only. These variables do not exist in a non-testing build", with a no-op `PAGER_INCR` otherwise).
  - E: `src/vdbe.c:53-96` (`sqlite3_search_count`, `sqlite3_sort_count`, `sqlite3_max_blobsize`, each "has no function other than to help verify the correct operation of the library"); `src/vdbeaux.c:3910-3921` (increment under `SQLITE_TEST`).
  - I: `src/test1.c:9680-9693` (`Tcl_LinkVar` exposes them); `test/mallocA.test:121-124` (asserts `sqlite_open_file_count` is 0); `test/tester.tcl:2421-2423` (per-script `closeallfiles` check). `sqlite_sort_count`/`sqlite_search_count` appear 121 times in `test/`.
- **Check:** Internal-behaviour assertions read dedicated counters rather than parse debug output, and each counter and its increments sit under `SQLITE_TEST` with a no-op fallback. A violation is such a counter compiled into release builds.
- **Applies when:** Important properties (an index was used, no handle leaked, no extra sort) are not visible in results.
- **Don't apply when:** The properties are observable through public interfaces such as `EXPLAIN` or status calls.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-009: Code that the test suite can never execute is removed, commented out, or explicitly marked (`/*NO_TEST*/`, `ONLY_IF_REALLOC_STRESS()`), always with a comment saying why, so full branch coverage stays achievable.

- **Rationale:** Unreachable code shows as permanently uncovered and makes 100% branch coverage meaningless as a target. Removing it, or marking it so the coverage tools skip it, keeps the target honest, and the comment stops someone restoring it.
- **Evidence:**
  - A: `src/sqliteInt.h:20-26` (`NO_TEST` legend); `src/sqliteInt.h:588-600` (`ONLY_IF_REALLOC_STRESS`: "we don't want the unreachable branches during a normal build").
  - D: `src/memdb.c:940-944` (a branch reachable only on Windows x86 with no mmap, kept "to be safe, but it is marked as NO_TEST since there is no way to reach it under most builds").
  - F: `src/parse.y:963-970` (`limit_opt` destructor commented out, it "will never fire"); `src/parse.y:1097-1101` (upsert destructor commented out "to avoid unreachable code"); `src/parse.y:1966` (wqitem destructor, "not reachable"); `src/parse.y:84-87` (`YYPARSEFREENEVERNULL` drops a never-taken NULL test from the generated parser); `src/func.c:603-606` (`noopFunc` aliased to `versionFunc`, "never called").
  - G: `src/window.c:564-578` (`noopStepFunc` "is never called, and so it is marked with NO_TEST").
  - H: `src/pragma.c:586`, `src/pragma.c:849` (`ONLY_IF_REALLOC_STRESS(aOp==0)`); `src/json.c:2254-2258` (`NO_TEST` on a line gcov misreports, with the `testcase` lines that prove it covered).
  - Related: defensive conditions that should never be true use `ALWAYS()`/`NEVER()` (`src/sqliteInt.h:548-560`, `AGENTS.md:248-250`), hard-coded during coverage so their unreachable arm is not counted.
- **Check:** A branch the full suite never takes is either deleted with a comment, wrapped in `ALWAYS`/`NEVER`/`ONLY_IF_REALLOC_STRESS`, or marked `NO_TEST` with a reason on or above the line. A violation is an unexplained permanently-uncovered branch, or a `NO_TEST` marker with no reason. (Plain `#if 0` debug blocks such as `src/btree.c:8177` are a different thing and not covered by this rule.)
- **Applies when:** Branch coverage is a release criterion.
- **Don't apply when:** Coverage is not measured; cheap defensive code is then reasonable insurance.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### SQLITE-TST-010: Write every test check as `do_test NAME SCRIPT EXPECTED` or a wrapper over it, compared with a literal expected value (exact, `/regexp/`, `~/regexp/`, `*glob*` or `#/approx/`), printing expected and got on a mismatch and carrying on.

- **Rationale:** One assertion primitive keeps reporting, counting, name filtering, permutation prefixes and memory-title stamping uniform across tens of thousands of cases, and a run reports every failure, not just the first.
- **Evidence:**
  - `test/tester.tcl:690-702`: the matching rules (exact, `/regexp/`, `~/regexp/`, `#/value-list/` within 10% or A..B); glob forms at `test/tester.tcl:745-750`.
  - `test/tester.tcl:799-800`: prints "expected:" and "got:" then calls `fail_test`.
  - `test/tester.tcl:603-614`: `fail_test` records the failure and gives up only after `--maxerror`.
  - `test/tester.tcl:941-976`: `do_execsql_test` and `do_catchsql_test` are layered on `do_test`.
  - `test/aggnested.test:251-257`: typical use with a literal `{579}`.
  - `doc/writing-test-cases.md:89-112`: the SQL-script equivalent, `.testcase`/`.check` with a PATTERN.
  - Search (line-initial uses in `test/`): `do_test` 31635, `do_execsql_test` 15368, `do_catchsql_test` 1583.
- **Check:** Every check in a script goes through the shared primitive with a named ID and a literal expectation. A violation is a bare `if {...} {error ...}` or `puts` check that bypasses counting and naming.
- **Applies when:** The suite is large and run unattended.
- **Don't apply when:** An existing framework (pytest, JUnit) already provides this.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-011: Write new tests as an SQL script run by the CLI if possible, else Tcl run by testfixture, else C, justifying any step down in a comment at the top of the file; SQL tests run in `--safe` mode on an in-memory database where possible.

- **Rationale:** The simplest medium makes tests readable, independent of the harness build, and safe for developers to run when received from strangers.
- **Evidence:**
  - `doc/writing-test-cases.md:5-6`: "The preferred format for new test scripts is SQL text".
  - `doc/writing-test-cases.md:8-22`: `--safe` and in-memory requirements, "for fear of trojan-horse attacks"; older scripts "are not a model to follow in this respect".
  - `doc/writing-test-cases.md:241-245`: Tcl only if SQL cannot easily show the behaviour, with an explanation near the top.
  - `doc/writing-test-cases.md:276-279`: C only if SQL and Tcl are inadequate, with a comment saying why.
  - `test/fkey08.sql:21`: `.open :memory:`; `test/negzero.sql:1-3`: "-- Demonstrates: ..." header.
- **Check:** For a new test, could it have been plain SQL? If not, is the reason written at the top? A violation is a new Tcl or C test that only runs SQL and checks output. The guideline is for new tests; most of the 1000+ existing `.test` files predate it (30 `.sql` scripts exist in `test/`).
- **Applies when:** The product has a CLI or other plain-text interface that can drive most behaviour.
- **Don't apply when:** The behaviour can only be reached through a native API.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### SQLITE-TST-012: Put the correct result in the expected value, never the observed buggy one; a test that accompanies a bug fix must fail without the fix and pass with it, and the submitter says so.

- **Rationale:** Golden values copied from current output turn regressions into "expected" behaviour.
- **Evidence:**
  - `doc/writing-test-cases.md:138-143`: "The PATTERN of a ".check" command carries the *correct* result ... Never write the incorrect output into the PATTERN".
  - `AGENTS.md:73-75`: "The test should fail on the version that exhibits the bug and pass once the bug is fixed."
  - `test/ioerr2.test:115-120`, `test/ioerr2.test:139`: when an expected value changed, the old value and the reason were kept in comments.
- **Check:** In history, an expected value changed in the same commit as a behaviour change carries an explanation. A violation is an expected value regenerated wholesale from output.
- **Applies when:** Any suite uses golden or expected outputs.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### SQLITE-TST-013: Test failure paths exhaustively: fail the Nth fallible operation for N = 1, 2, 3, ... until a run completes with no fault injected, in both transient and persistent modes; each trial passes only with the correct result or a listed error, and after each injected failure the test checks atomicity (checksum equals the before or after state, integrity check passes, no page references leak, pager back to unlocked).

- **Rationale:** Every allocation and I/O call site gets its failure path executed, the loop ends by itself when there are no more fallible steps, and the real goal is checked: no error may corrupt or half-apply a transaction.
- **Evidence:**
  - `test/malloc_common.tcl:371-403`: the `do_one_faultsim_test` loop, "If no faults where injected this trial, don't bother running any more."
  - `test/malloc_common.tcl:453-463`: `foreach ::iRepeat {0 10000000}`, transient then persistent.
  - `test/malloc_common.tcl:292-299`: `faultsim_test_result` accepts only listed `{rc result}` pairs.
  - `test/tester.tcl:2018-2042`: `do_ioerr_test` stops once the error was not reached; "One of two things must have happened".
  - `test/tester.tcl:2048-2067`: no page references left after an I/O error.
  - `test/tester.tcl:2069-2089`: pager state 0 (unlocked) when no transaction is open.
  - `test/tester.tcl:2091-2107`: `-cksum` requires `$nowcksum==$::checksum || $nowcksum==$::goodcksum`.
  - `test/ioerr2.test:43-74` and `:90-113`: a hand-written loop of the same shape for `bPersist` 0 and 1, with `check_db` comparing md5sum, running integrity_check and requiring a pager refcount of 0.
  - `test/crash5.test:115-121`: after a simulated crash, integrity_check is ok and the original row is intact.
  - `test/mallocA.test:89-93`: `do_faultsim_test 6.1 -faults oom* ... faultsim_test_result [list 0 2]`.
  - Search (line-initial uses in `test/`): `do_faultsim_test` 312, `do_malloc_test` 144, `do_ioerr_test` 47.
- **Check:** Each operation that can fail has a loop injecting failure at every step in both modes, and a post-condition on persistent state, not only on the error code. Violations: a single hand-picked failure point; a loop with a fixed upper bound that silently stops covering new steps; a fault loop that only asserts "an error was returned". (`do_write_test`, `test/malloc_common.tcl:672-714`, is weaker: it stops when the checksum changes rather than failing.)
- **Applies when:** The code must survive OOM, I/O errors or similar faults gracefully and makes durable, transactional changes.
- **Don't apply when:** Failure is fatal by design (abort on OOM), or the code is stateless.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SQLITE-TST-014: Give every fault injector the same state machine (countdown to the first failure, transient/persistent flag, count of faults delivered, an arming call that returns the faults delivered since the last arming), keep its state in one struct, and register fault kinds as data in one named table that fault tests run under every kind by default.

- **Rationale:** The generic fault loop can then drive any injector (malloc, VFS I/O, disk full, cantopen, shared memory, system calls) through the same start/stop callbacks, and the returned count tells the loop when to stop. A new fault kind applies to all fault tests at once, and typos fail loudly rather than quietly testing nothing.
- **Evidence:**
  - `src/test_malloc.c:26-37`, `src/test_malloc.c:65-86`: `static struct MemFault {iCountdown, nRepeat, nFail, ...} memfault` and its step function.
  - `src/test_malloc.c:543-560`: arming "returns the number of simulated failures that have happened since the previous call".
  - `src/test_vfs.c:61-70`, `src/test_vfs.c:253-263`: `TestFaultInject {iCnt, eFault, nFail}` with `FAULT_INJECT_TRANSIENT/PERSISTENT`; `src/test_vfs.c:1271-1301` returns the old `nFail` then re-arms.
  - `src/test_syscall.c:93-99`, `src/test_syscall.c:177-184`, `src/test_syscall.c:543-569`: the same for system calls, in `static struct TestSyscallGlobal gSyscall`.
  - `src/os_common.h:63-66`: `SimulateIOError` uses `sqlite3_io_error_pending` (countdown) and `sqlite3_io_error_persist`.
  - `src/test6.c:141-152`: crash-simulator state in `static CrashGlobal g`; `src/test_devsym.c:76-82`: `struct DevsymGlobal g`.
  - `test/malloc_common.tcl:28-102`: the `FAULTSIM(...)` table (oom, ioerr, full, shmerr, cantopen, interrupt; transient and persistent).
  - `test/malloc_common.tcl:121-157`: `do_faultsim_test` defaults `-faults` to every kind except interrupt and raises "unknown option" (`:140`) and "unknown fault" (`:146`).
  - `test/malloc_common.tcl:192-198`: per-kind start/stop callbacks; `test/sysfault.test:25-32`: a script adds its own `vfsfault-*` kinds; `test/pagerfault2.test:57`: `-faults oom-transient` picks one by name.
- **Check:** Each fault source exposes arm(count, persist) and reports how many faults it delivered; its state is one named struct; fault tests choose kinds by name from the registry. Violations: an injector that cannot say whether it fired, scattered unrelated file-level statics, a copy-pasted loop per fault kind, option parsing that ignores unknown keys. Where state belongs to an object, the struct is per instance (`Testvfs` holds three `TestFaultInject`s, `src/test_vfs.c:1278-1280`), and `DevsymGlobal g` is file-level but not `static`.
- **Applies when:** Several kinds of fault are injected across many tests.
- **Don't apply when:** Only one fault source exists or the suite is small.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SQLITE-TST-015: Test the storage layer through shim VFSes that pass every call through to the real VFS, with per-method filters choosing which calls run a script callback or receive an injected error, plus shims that override device properties; simulate power loss in a child process that writes, drops or garbles unsynced writes and exits, then check recovery in the parent.

- **Rationale:** The real OS code still runs, while tests can observe and perturb any I/O call and imitate devices they do not have. The crash simulator tests the crash-safety argument (journal ordering, atomic-sector assumptions) repeatably, and the child's sudden death cannot disturb the parent harness.
- **Evidence:**
  - `src/test_vfs.c:106-135`: `TESTVFS_*_MASK` bits; a clear bit means the method is ignored for simulating I/O errors and invoking the Tcl callback.
  - `src/test_vfs.c:341-363`: `tvfsRead` runs the script, then the fault check, then `sqlite3OsRead(pFd->pReal, ...)`.
  - `src/test_vfs.c:1179-1182` (`filter` subcommand); `src/test_vfs.c:1310` (`devchar` subcommand).
  - `src/test_devsym.c:13-15`, `src/test_devsym.c:178-187`: overrides `xSectorSize` and `xDeviceCharacteristics`.
  - `test/malloc_common.tcl:220-223`: `testvfs shmfault -default true; shmfault filter {xShmOpen xShmMap xShmLock}`.
  - `src/test6.c:29-107`: the method (buffer writes in a write-list; at the crashing sync each write is written, dropped or garbled as the IOCAP flags allow).
  - `src/test6.c:186`, `src/test6.c:345-346`: `writeListSync` ends with `exit(-1)` on a crash; `src/test6.c:469-496`: `cfSync` counts down to the crash on the named file.
  - `test/tester.tcl:1736-1840`: `crashsql` writes crash.tcl and runs it with `exec [info nameofexec] crash.tcl`.
  - `test/crash5.test:47-121`: crash in the child, then the parent runs integrity_check and checks the data.
  - Search: `testvfs` 118 times in 49 test files; `crashsql` 58 times in 18 files.
- **Check:** Tests of persistence or locking run through an interposed wrapper of the real backend, not a pure in-memory fake; crash-consistency claims are backed by a simulator that drops or garbles unsynced writes, followed by a recovery check. A violation is crash testing only by killing a process whose writes have all reached the OS.
- **Applies when:** The code sits on a pluggable I/O abstraction and promises durability or atomicity across power loss.
- **Don't apply when:** There is no I/O seam or no durability promise.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-016: Inject allocation faults by wrapping the configured allocator, have the fault-test shims allocate their own memory from Tcl so it never shows in SQLite's counts, and end every test script with a check that all SQLite memory is freed and all files closed, counting any leak as a failure.

- **Rationale:** A pluggable allocator lets the harness inject failures without changing the code under test; keeping harness memory out of SQLite's allocator keeps leak checks and "fail the Nth allocation" loops exact; leak detection in every run finds a leak in the test that introduced it.
- **Evidence:**
  - `src/test_malloc.c:178-220`: `faultsimInstall` saves the allocator with `SQLITE_CONFIG_GETMALLOC`, installs `faultsimMalloc`/`faultsimRealloc` with `SQLITE_CONFIG_MALLOC`, restores on uninstall.
  - `src/test_malloc.c:92-111`: the wrappers call the real `memfault.m.xMalloc` unless a fault is due.
  - `test/tester.tcl:509-511`: installed once per process (`install_malloc_faultsim 1`).
  - `src/test6.c:159-167`: crash simulator allocates via `Tcl_AttemptAlloc`/`Tcl_Free`/`Tcl_AttemptRealloc`; `src/test_vfs.c:617`, `src/test_vfs.c:867`: `ckalloc`; `src/test_malloc.c:713`: the malloc log uses `Tcl_Alloc`.
  - `test/tester.tcl:1334-1338`: files left open increment `nErr`.
  - `test/tester.tcl:1340-1354`: "Unfreed memory: ... bytes", `incr nErr`, dump to memleak.txt; otherwise "All memory allocations freed - no leaks".
  - `test/tester.tcl:2421-2422`: per-script `${tail}-closeallfiles` test.
- **Check:** Allocation failures are injected through the library's own allocator hook, not by linking a different malloc; shims used inside fault loops allocate from the host (Tcl) allocator; the shared teardown asserts zero outstanding allocations and handles. Violations: OOM tests that need an LD_PRELOAD trick, a fault-loop shim calling the allocator under test, or leak checking as an optional separate run. Not every test module follows the Tcl-allocation part: `src/test_osinst.c:729` and `src/test_journal.c:366` use `sqlite3_malloc`.
- **Applies when:** The library routes all allocation through a replaceable method table and the tests count allocations or inject failure at the Nth one.
- **Don't apply when:** Allocation goes straight to the system allocator, or the runtime is garbage-collected with no handles to leak.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SQLITE-TST-017: Start every test script from a clean state (fresh interpreter, reset heap limits, fresh test.db, reset PRNG), check afterwards that it left process-wide settings unchanged, and make randomised and fault-loop tests deterministic by saving and restoring the PRNG at each iteration and passing explicit seeds.

- **Rationale:** A script cannot pass or fail because of what an earlier one left behind, and a failing iteration N reproduces exactly because the only thing that differs between iterations is where the fault lands.
- **Evidence:**
  - `test/tester.tcl:2392-2438`: `slave_test_file` resets the PRNG and open-file count, runs the script, then asserts `${tail}-sharedcachesetting` is unchanged; `test/tester.tcl:2348-2351`: each script runs in `interp create tinterp`.
  - `test/tester.tcl:542-547`: soft and hard heap limits reset each time the harness is sourced.
  - `test/tester.tcl:551-562`: `reset_db` deletes test.db, its journal and its WAL.
  - `test/tester.tcl:1226-1233`: `finish_test_precleanup` closes db1-db3 and unregisters test VFSes.
  - `doc/writing-test-cases.md:171-182`: "A test should set every setting that it depends on"; `.mode --reset quote`; `test/negzero.sql:5`, `test/negzero.sql:35`.
  - `test/tester.tcl:1952`, `test/tester.tcl:1970-1972`: `save_prng_state`, then `restore_prng_state` per `do_ioerr_test` iteration; `test/malloc_common.tcl:451`, `test/malloc_common.tcl:464`: the same in `do_malloc_test`.
  - `test/tester.tcl:1807-1811`: `crashsql -seed` primes the PRNG with `randomblob($seed)`; `test/crash5.test:48`: `-seed $ii`.
- **Check:** Each test unit begins from a known baseline and restores any global state it changes; tests that use randomness control the seed. Violations: a script that only passes after another, one that leaves a global setting changed, or a flaky failure that cannot be replayed.
- **Applies when:** Many scripts run in one process or directory, or tests use random data or random fault outcomes.
- **Don't apply when:** Each test already runs in its own fresh process and is fully deterministic.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-018: Export the build's compile-time configuration to the tests as a capability table and guard every feature-dependent test with it (`ifcapable` in Tcl, `.if capable(...)` in SQL scripts), so reduced builds skip tests instead of failing them.

- **Rationale:** The same suite runs against any `SQLITE_OMIT_*`/`SQLITE_ENABLE_*` build without false failures.
- **Evidence:**
  - `src/test_config.c:38-43`: `set_options` fills `::sqlite_options` from the `#ifdef`s; "Test procedures use this to determine when tests should be omitted".
  - `src/test_config.c:236-240`: an entry (`altertable`); `src/test_config.c:817-820`: limits exported as read-only linked variables.
  - `test/tester.tcl:1697-1734`: `ifcapable` evaluates an expression over `sqlite_options`.
  - `doc/writing-test-cases.md:192-196`: guard with `.if`/`.endif`; "keeps the script from reporting false failures".
  - `test/fkey08.sql:23-25`, `test/negzero.sql:4`, `test/corrupt8.test:33-36`, `test/mallocA.test:56`.
  - Search: `ifcapable` 1871 times in 802 files under `test/`.
- **Check:** Every test touching an optional feature sits under a capability guard. A violation is a test that fails, rather than being skipped, when the feature is compiled out.
- **Applies when:** The product has compile-time or install-time optional features.
- **Don't apply when:** The product has a single fixed configuration.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-019: Make the whole suite re-runnable under alternative runtime configurations ("permutations") by hooking connection opening in the harness, with scripts adapting through helpers (`permutation`, `wal_set_journal_mode`) instead of hard-coding one mode.

- **Rationale:** One set of scripts covers WAL mode, in-memory journals, codecs, disabled lookaside and so on, without copying scripts.
- **Evidence:**
  - `test/tester.tcl:114-144`: the `sqlite3` wrapper appends `G(perm:sqlite3_args)`, the codec key, `perm:presql` and `perm:dbconfig` on every open.
  - `test/tester.tcl:2287-2333`: `wal_set_journal_mode`, `wal_check_journal_mode`, `permutation`.
  - `test/tester.tcl:722-724`: the permutation prefix is added to test names.
  - `doc/testrunner.md:172-182`: a permutation is a subset of scripts plus "Runtime configuration to apply before running each test script".
  - `test/pagerfault2.test:25-28`: a script skips itself under `inmemory_journal`.
  - Search: `permutation]` 126 times in 87 test files.
- **Check:** Can the suite run under another configuration without editing scripts? A violation is a configuration-specific copy of an existing script.
- **Applies when:** The product has runtime modes that should all satisfy the same behaviour.
- **Don't apply when:** There is only one mode.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SQLITE-TST-020: Before each check-in, run the standard tests under more than one build (at least one with debugging and asserts and one without), plus a check that generated files in the source tree are current; releases run a wider per-platform build matrix.

- **Rationale:** Asserts catch logic errors, the non-debug build catches code that only works because of debug side effects, and stale generated files never get committed. Source tests build their own binaries so every run uses known compiler options.
- **Evidence:**
  - `main.mk:1909-1916`: "The devs run "make devtest" prior to each check-in, at a minimum"; `devtest: srctree-check sourcetest`, then `mdevtest`.
  - `main.mk:1940-1944`: `srctree-check` validates "that various generated files in the source tree are up-to-date".
  - `doc/testrunner.md:266-287`: `mdevtest` runs veryquick and fuzztest under `--enable-all --enable-debug` and again under `--enable-all OPTS="-O0"`.
  - `doc/testrunner.md:289-295`: `sdevtest` swaps the second build for `-fsanitize=address,undefined`.
  - `doc/testrunner.md:297-303`: `release` runs many builds per platform.
  - `doc/testrunner.md:249-257`: source tests ensure binaries are "created with the same set of compiler options".
- **Check:** Does the pre-merge gate build at least a debug and a non-debug configuration and verify generated artefacts? A violation is CI that only ever tests one build flavour.
- **Applies when:** The code has debug-only checks or generated sources.
- **Don't apply when:** Debug and release builds are identical and nothing is generated.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### SQLITE-TST-021: Keep test-only C code in separate `src/test*.c` files that never enter the amalgamation, each exposing its Tcl commands through one `Sqlite…_Init(Tcl_Interp*)` entry point called from the central list in `test_tclsh.c`.

- **Rationale:** The deliverable carries no test code, and each test module plugs into testfixture through a single, centrally listed entry point.
- **Evidence:**
  - `tool/mksqlite3c.tcl:3-5`: the amalgamation omits "the test harness, shell, and TCL interface".
  - `src/test1.c:12-14` ("not included in the SQLite library"); `src/test_config.c:13-14` ("None of the code in this file goes into a deliverable build").
  - `src/test_vfs.c:27`, `src/test_vdbecov.c:14`: `#if SQLITE_TEST /* This file is used for testing only */`.
  - Entry points: `src/test_malloc.c:1423`; `src/test_syscall.c:746-759` (with a no-op stub at `src/test_syscall.c:760-763` for builds without the feature).
  - `src/test_tclsh.c:118-170`: one function calls every module's `_Init(interp)` (44 calls).
  - `main.mk:737-773`: test sources are a separate `TESTSRC` list linked only into testfixture.
  - Search: of 44 `src/test*.c` files, 33 define a `Sqlite…_Init(Tcl_Interp*)` (29 exactly one; four have `#ifdef` alternatives or several); the other 11 are helpers called from those modules.
- **Check:** New test-support C code goes into a `test*.c` file outside the amalgamation list, and its commands are registered through that file's `_Init`, added to `test_tclsh.c`. A violation is test commands defined in a production source file, or registered from scattered places. A whole-file `SQLITE_TEST` guard is practised by some files only (16 of 44 have one), so it is not part of the rule.
- **Applies when:** A C library needs a large native test harness that must never ship.
- **Don't apply when:** Tests are written purely against the public API in a separate test program.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family
