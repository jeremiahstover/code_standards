# postgres standards

| | |
|---|---|
| Codebase | PostgreSQL (`~/Documents/opensource/postgres/postgresql-19.0`) |
| Version | 19.0 (release tarball) |
| Commit | n/a (tarball, no git history) |
| Extracted | 2026-12-19 |
| Scope | The server's runtime infrastructure on Linux, as defined in [SCOPE.md](SCOPE.md): memory contexts, error reporting and resource owners; lists, bitmapsets, the node support code and the backend's container library; the function manager and the catalog, system and relation caches with invalidation; spinlocks, lightweight and heavyweight locks, shared memory, dynamic shared memory, latches and inter-process signals; the postmaster, background workers, backend start-up and main loop, process globals, the configuration system (GUC) and timeouts; the port library and base headers; and the build, tests and coding conventions for these. Left out: the storage engine and transactions, the query pipeline, `utils/adt/`, the other subsystems, the client programs, `contrib/`, the procedural languages and other platforms. Where in-scope code calls into a left-out part, rules describe only the hook. Rules describe how the code is normally written, not its edge cases. This is the first of several possible postgres sets; SCOPE.md lists the later passes. |
| Areas | A memory and errors: `utils/mmgr/`, `utils/error/`, `utils/resowner/` · B data structures: `nodes/` (lists, bitmapsets, node support), `lib/`, `utils/hash/dynahash.c`, `src/common/stringinfo.c`, `psprintf.c`, `hashfn.c` · C function manager and caches: `utils/fmgr/`, `utils/cache/` (catcache, syscache, inval, lsyscache, relcache) · D locks and shared memory: `storage/lmgr/`, `storage/ipc/` · E process model and configuration: `main/`, `postmaster/`, `tcop/postgres.c`, `backend_startup.c`, `utils/init/`, `utils/misc/` GUC and timeouts · F portability: `src/port/`, `c.h`, `postgres.h`, `port.h`, `pg_config_manual.h`, `src/include/port/` · G build, tests and conventions: Meson and autoconf, `src/test/regress/`, `src/test/perl/`, the in-scope test modules, injection points, `src/tools/`, CI, `doc/src/sgml/sources.sgml`. Backend paths are under `src/backend/`, with their headers under `src/include/`. |
| Sampled | Read in part: `relcache.c`, `lsyscache.c`, `lock.c`, `proc.c`, `deadlock.c`, `waiteventset.c`, `dsm_impl.c`, `sinvaladt.c`, `postmaster.c`, `postgres.c`, `miscinit.c`, `guc.c`, `guc_tables.c`, `outfuncs.c`, `readfuncs.c`, `pg_regress.c`, the Meson build and the Perl test modules. Every claim about "all" or "every" rests on a search across the in-scope tree, with the count given in the rule. |
| Rules | 157 (core: 86, local: 71) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the postgresql-19.0 source root, and each was opened in the source and confirmed while the set was
merged. A rule is core when its checked evidence spans at least three of the seven areas above and
the pattern is the normal form across them.

## Character of the codebase

PostgreSQL's server is a set of cooperating processes, forked from one supervisor, that share
memory and must never let one backend's failure corrupt that shared state. Most of its rules serve
three aims: make failure cheap and safe to handle, keep shared state consistent across processes,
and keep a large, long-lived codebase readable by people who did not write it.

- **Errors jump; memory follows the jump.** Errors are raised with `ereport`/`elog` and never
  return at ERROR or above, so callers check no return codes. That works because nearly all
  memory lives in memory contexts that are reset or deleted wholesale, and every other resource
  is registered with a resource owner that error recovery releases. `palloc` never returns NULL.
- **Some code must not fail.** Commit, abort and cleanup paths, signal handlers and code holding
  spinlocks contain nothing that can throw. Fallible steps, including reserving tracker space,
  come first. Cleanup unlinks an item before destroying it, preferring a leak to a loop, and
  corrupted shared state escalates to PANIC.
- **Shared state is guarded and fixed in size.** Shared structures are sized for the worst case
  at start-up and never grow. Every barrier is chosen deliberately and commented. Spinlocks are
  held for a few instructions. Signal handlers only set flags and the latch, and the work happens
  at `CHECK_FOR_INTERRUPTS()` points in the main loop.
- **One way to write each thing.** Fixed idioms recur everywhere: save-switch-restore of the
  memory context, `do { } while (0)` macros, `FLEXIBLE_ARRAY_MEMBER` with `offsetof`, overflow-
  checked size helpers, `Datum` conversions, X-macro lists, the project's integer names and
  attribute macros, `HAVE_X` for detection and `USE_X` for decisions.
- **Messages are part of the interface.** User-facing errors carry an SQLSTATE and a translatable
  message written to a published style guide; internal "cannot happen" errors use `elog`. System
  call failures use `%m`.
- **Comments carry the design.** Every file opens with the same header block, non-trivial
  functions state their contract and caller obligations, subsystems have README design essays,
  warts are marked `XXX`, and places that must change together say so. pgindent fixes the layout.
- **Debug builds are harder.** Assertions are compiled out of production, but one developer
  switch turns on assertions, freed-memory clobbering, allocation checks, cache discarding and
  node round-trip tests. Named injection points let tests force rare branches and races, and
  test modules exercise internal C interfaces from SQL.

## Using this set in an audit

- **Core** rules hold across postgres's infrastructure and reflect its general convictions.
  **Local** rules belong to one area (the GUC system, the lock manager, the test framework). They
  are just as deliberate, but apply only where the target has a matching part.
- The set covers only the runtime infrastructure. Silence on storage, WAL, query processing or
  data types means those parts were not read, not that postgres has no rules for them. Later sets
  may cover them (see SCOPE.md).
- Read **Applies when** and **Don't apply when** before recommending a rule. Several rules assume
  postgres's shape: errors that unwind by `longjmp`, region-based memory, and many processes
  sharing memory. Recommend the idea behind them where the target is shaped differently; for
  example, the memory-context and resource-owner rules translate to scoped or arena ownership.
- Most rules are both stated and practised: postgres documents its conventions in
  `sources.sgml`, READMEs and comments, and the code was checked to follow them. Exceptions the
  code makes are recorded inside each rule, under Check or Evidence. A target is not held to a
  stricter standard than postgres keeps.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (85 rules)
  apply to PHP or Python code, `C-family` (48) to systems languages, and `C-specific` (24) only
  to C.
- PostgreSQL is released under the PostgreSQL Licence, and every source file opens with its
  copyright lines (PG-DOC-001). Don't recommend copying that header or any licence grant into
  code that has a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| PG-MOD-001 | Make the first `#include` of every `.c` file exactly one base header (`postgres.h` for backend code, `postgres_fe.h` for frontend code, `c.h` for port code built for both), then system headers in angle brackets, then project headers in C-locale alphabetical order. | core |
| PG-MOD-002 | Build code shared by server and client tools from one source file that switches on `FRONTEND` for its base header and for how it reports failures, keep `c.h` to what both sides share, and make backend-only headers refuse `FRONTEND` with `#error`. | core |
| PG-MOD-003 | Generate repetitive support code from annotations or data files with a generator that dies on malformed input, mark each generated file "DO NOT EDIT" with the generator's name, and `#include` the generated fragments into hand-written files. | core |
| PG-MOD-004 | Keep headers light: when a header needs another module's type only by name, forward-declare it with a comment naming the include avoided, and make every header compile on its own after only its base header, and as C++, checked in CI. | core |
| PG-MOD-005 | Hand out a module's objects through an incomplete struct typedef (or a pointer typedef to one) whose body is defined only in the owning `.c` file or an internal header, and when a struct must be public so others can embed it, say in a comment that it is to be treated as opaque. | core |
| PG-MOD-006 | Give every non-static function and variable a prior declaration, define process-wide globals in one place and declare each exported variable `extern PGDLLIMPORT`, and declare entry points looked up by name at run time `PGDLLEXPORT`. | core |
| PG-MOD-007 | Look up catalog rows through syscache by cache ID (`SearchSysCacheN(CACHEID, ...)`), never through catcache directly, and put repeated single-field lookups in lsyscache as `get_<object>_<field>()` wrappers. | core |
| PG-MOD-008 | Give each subsystem that needs main shared memory one exported `const ShmemCallbacks` object with designated `.request_fn`/`.init_fn` members, list it in `subsystemlist.h`, and request areas inside the request callback with the named-argument `ShmemRequestStruct(...)`/`ShmemRequestHash(...)` macros. | core |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| PG-NAM-001 | Give every exported function of a module the module's prefix in the module's one case style (a CamelCase type noun such as `MemoryContext*` or `LWLock*` for older modules, a lower_snake prefix such as `dsm_*` or `bms_*` for others), and give the fields of a long-lived shared struct a short struct-specific prefix. | core |
| PG-NAM-002 | Name function variants from a fixed vocabulary: `Conditional<Name>` for the try-once version that returns bool instead of waiting, `<Name>Extended`/`*_extended`/`*Ext` for the full-option version the plain name wraps, `*Internal`/`*_internal`/`*Impl`/`*_impl` for the worker behind several public entry points, and a trailing digit for the argument count. | core |
| PG-NAM-003 | In the node and container libraries, name functions by what they do with memory: `make*` and `*_allocate`/`*_create` return newly allocated objects, `init*`/`*_initialize` set up storage the caller provides, and `*_attach`/`*_detach` connect to an existing shared object. | local |
| PG-NAM-004 | Name each process kind's entry point `<Kind>Main` and dispatch to it from one table or switch, and prefix per-process identity globals with `My`. | local |
| PG-NAM-005 | Name configuration hooks `check_<param>`, `assign_<param>` and `show_<param>`. | local |
| PG-NAM-006 | Give a replacement for a missing standard function the standard name, give a wrapper whose behaviour differs from the system function a `pg_` prefix (redirecting the standard name to it with a macro where it always replaces it), and name a primitive's per-platform implementations `<op>_impl` with a `PG_HAVE_<OP>` flag behind one public wrapper. | local |
| PG-NAM-007 | Start every function definition's name in column 1, with the storage class and return type on the line above. | core |
| PG-NAM-008 | Name injection points in lowercase hyphen-separated words that say where and when they fire. | core |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| PG-API-001 | Implement the common form of a call as a one-line wrapper that passes default arguments to the full-option function, so the logic exists once. | core |
| PG-API-002 | Dispatch interchangeable implementations through one const method table indexed by an enum ID and filled with designated initializers, giving every enum value that is not a real implementation an entry whose functions raise an error. | local |
| PG-API-003 | Make an extension point take a caller-owned descriptor or callback struct, type each registered callback as a named function-pointer typedef that receives a caller-supplied context argument (`void *arg` or `Datum arg`), and require callbacks that run during release or abort not to fail. | core |
| PG-API-004 | Give tree-structured lifetime objects one verb set — Create(parent, name), Reset/Release, Delete, SetParent/NewParent — where acting on a parent acts on all its descendants. | local |
| PG-API-005 | Have a function that may move, enlarge or free a pointer input (a list, a set, an allocated block) return the new pointer, mark it `pg_nodiscard`, and have callers assign the result back. | core |
| PG-API-006 | Implement find-or-insert as one call that returns the entry and sets a `bool *found` out-parameter; on insert copy only the key and leave the caller to fill the rest. | local |
| PG-API-007 | Write SQL-callable C functions as `Datum name(PG_FUNCTION_ARGS)`, reading arguments only through `PG_GETARG_xxx` (after `PG_ARGISNULL` in non-strict functions) and returning only through `PG_RETURN_xxx`; where a function is called repeatedly, resolve it once into an `FmgrInfo` and call it through `FunctionCallN`. | core |
| PG-API-008 | Give operations that can fail on bad input, and code that runs both where throwing is right and where it is wrong, a way for the caller to choose: a soft-error context (`Node *escontext` with `errsave`/`ereturn`) or an `elevel` argument that reports at that level and returns a failure value when it is below ERROR. | core |
| PG-API-009 | Give lookup functions that may legitimately find nothing a `bool missing_ok`, raise "cache lookup failed" only when it is false, and otherwise return `InvalidOid` or NULL. | local |
| PG-API-010 | State the ownership of every returned or passed pointer in the function's header comment ("palloc'd", "must NOT be modified", "must NOT be freed", "caller should eventually ..."), make the shallow form the default and name the recursive form, and initialise out-parameters so they are defined on failure. | core |
| PG-API-011 | Pair every `SearchSysCacheN` hit with `ReleaseSysCache` on every exit path, copying out any field still needed first, and use `SearchSysCacheCopyN` when the tuple must be kept or modified. | local |
| PG-API-012 | Expose an extension hook as a `<name>_hook_type` function-pointer typedef plus an `extern PGDLLIMPORT` global `<name>_hook` defined as NULL, and call it only after testing it for NULL. | core |
| PG-API-013 | Report "would have to wait" as an ordinary return value — a bool from `Conditional*`, a `*_NOT_AVAIL` or `*_WOULD_BLOCK` result when the caller passed `dontWait`/`nowait` — never as an error, and keep any partial progress so the caller can simply call again. | local |
| PG-API-014 | Split each configuration hook into a check step that may fail, has no side effects and computes derived state into `extra`, and an assign step that cannot fail and only installs it. | local |
| PG-API-015 | Make command-line switches and connection options aliases for setting configuration parameters, each tagged with its source. | local |
| PG-API-016 | Wrap any library call whose behaviour varies between platforms or standards in a project function that pins one documented behaviour, state that behaviour in the wrapper's header comment, and call only the wrapper. | core |
| PG-API-017 | Keep a removed or obsolete public symbol defined, with a comment saying it is kept for external code, rather than breaking extensions built against older versions. | core |
| PG-API-018 | Size path buffers as exactly `MAXPGPATH` bytes (or a sum or multiple of it), and have path helpers that write into a caller's buffer say so in their comment instead of taking a size parameter. | core |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| PG-ERR-001 | Report every error, warning and log message through `ereport`/`elog` with a severity level; at ERROR and above the call does not return, so callers check no return code for it. | core |
| PG-ERR-002 | Raise anything a user or administrator can cause with `ereport`, an `errcode(...)` and a translatable `errmsg`; use `elog` (or `errmsg_internal`) only for "cannot happen" conditions. | core |
| PG-ERR-003 | Write messages to the style guide: a lowercase primary message with no final period, details and hints as capitalised full sentences ending in a period, names in double quotes, and fixed wordings ("could not" for a failed attempt, "cannot" for the impossible, "unrecognized <thing>: <value>" in switch defaults). | core |
| PG-ERR-004 | Report a failed system call with `%m` and an `errcode_for_*_access()` helper, never `strerror(errno)` in the arguments, and save `errno` before any cleanup call that runs between the failure and the report, restoring it just before. | core |
| PG-ERR-005 | Keep code that must not fail (abort and commit paths, cleanup, wakeups, object creation that hands off ownership) free of error calls, and do everything fallible, including allocation and catalog lookups, before the change starts. | core |
| PG-ERR-006 | Reserve space in a resource tracker before acquiring the resource, then remember it, with no other remember call in between. | core |
| PG-ERR-007 | Make cleanup unlink or forget an item before the destructive step, pop each cleanup callback before calling it, run callback lists in reverse order of registration, and prefer leaking to re-entering cleanup. | local |
| PG-ERR-008 | Keep code reachable from error recovery free of recursion and unbounded stack use, and have memory-consistency checkers report at WARNING, never ERROR. | local |
| PG-ERR-009 | Make the lowest failure layer depend on almost nothing: assertion failures and errors raised before error handling exists write to stderr and abort or exit, bypassing `elog`. | local |
| PG-ERR-010 | Inside a critical section every error becomes PANIC, so code there does not allocate; the allocators assert this, and only contexts marked for it are exempt. | local |
| PG-ERR-011 | Use `PG_TRY` only to undo process-local state that abort processing cannot know about; declare locals changed inside it `volatile`, and end each catch in `PG_RE_THROW()` or use `PG_FINALLY`. | core |
| PG-ERR-012 | Make allocating operations throw on out-of-memory by default, and offer an explicit no-OOM variant (a flag, a `_NULL` action or a `NoError` function) that returns NULL instead. | core |
| PG-ERR-013 | Update long-lived cached structures so a failure at any step leaves them consistent: link before counting, set the validity marker last, build a replacement before swapping it in. | local |
| PG-ERR-014 | Follow a syscache search that must succeed with `HeapTupleIsValid` and `elog(ERROR, "cache lookup failed for <object> %u", oid)`. | local |
| PG-ERR-015 | Escalate to PANIC when shared state is found corrupted or a process-identity invariant fails. | local |
| PG-ERR-016 | Never raise an error while holding a spinlock: release it first on every error path, and copy what a diagnostic needs into locals so the report can be made after the locks are dropped. | local |
| PG-ERR-017 | Have configuration check hooks explain a rejection through `GUC_check_errdetail` (or `errhint`/`errmsg`/`errcode`) and return false, leaving the report to the caller. | local |
| PG-ERR-018 | Signal how a child process ended through a fixed exit-code protocol: 0 for normal, 1 for a clean failure, anything else for a crash that resets the whole system. | local |
| PG-ERR-019 | Register cleanup with the exit and error hooks (`on_shmem_exit`, `before_shmem_exit`, `on_proc_exit`, `on_dsm_detach`, `PG_ENSURE_ERROR_CLEANUP`) at the moment the state it undoes is created. | core |
| PG-ERR-020 | In the supervisor process, never trust shared memory, never take locks, and never throw on out-of-memory. | local |
| PG-ERR-021 | Have port-layer functions report failure only through their return value (`false`, `-1` with `errno` set, or a documented status code), and leave messages to the caller. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| PG-MEM-001 | Take all server memory from `palloc` in a memory context and free it by resetting or deleting the context; use raw `malloc` only inside the allocators and in code that may run in a client or before contexts exist, where every result is NULL-checked. | core |
| PG-MEM-002 | Never test the result of `palloc` for NULL, since it cannot return NULL; `palloc(0)` is valid, while `pfree` and `repalloc` reject NULL, so callers guard frees of optional pointers. | core |
| PG-MEM-003 | Change the current memory context, and the current resource owner, only by saving the old value, switching, and restoring it afterwards. | core |
| PG-MEM-004 | Give each kind of lifetime a named context and allocate into the one that matches: backend-lifetime caches in `CacheMemoryContext`, process-lifetime data in `TopMemoryContext`, per-call-site state in `fn_mcxt`, postmaster working data in the recyclable `PostmasterContext`; a container keeps allocating in the context it was created in. | core |
| PG-MEM-005 | Give each separately freed piece of a long-lived object its own child context and free it by deleting that context; a container freed by context reset has no destroy function, and its comment says so. | core |
| PG-MEM-006 | Name memory contexts with compile-time constant strings, enforced by a static assertion; put variable detail in a separate identifier. | local |
| PG-MEM-007 | Reserve memory for error handling in advance and do error-report work inside it; that reserve is allowed in critical sections. | local |
| PG-MEM-008 | Make linked containers intrusive: callers embed the link struct in their own objects, the library never allocates nodes, and a typed `*_container()` macro gets back the enclosing object. | core |
| PG-MEM-009 | Register every acquired resource with a per-process tracker (a resource owner, or the held-LWLock array) so error recovery can release it, and treat anything still registered at commit as a leak to warn about. | core |
| PG-MEM-010 | Size shared and critical-path structures for the worst case at start-up, from configuration values, and never grow them afterwards. | core |
| PG-MEM-011 | Allocate configuration string values and hook "extra" data with `guc_malloc`/`guc_strdup` in the configuration context, and free a value only when no other slot of the setting still points at it. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| PG-TYP-001 | Make every polymorphic object a struct whose first field is `NodeTag` (or a parent node struct), create it with `makeNode`, test it with `IsA`, and downcast it with `castNode`, which checks the tag in assert builds. | core |
| PG-TYP-002 | Put the hash key at the start of every caller-defined hash-table entry; the table keeps its private header in front of the entry at a `MAXALIGN` boundary and converts between the two with paired macros. | core |
| PG-TYP-003 | End a variable-length struct with `field[FLEXIBLE_ARRAY_MEMBER]` (never `[]`, `[0]` or `[1]`), size it as `offsetof(struct, field)` plus the payload, and allocate header and payload in one chunk. | core |
| PG-TYP-004 | Give each value-like container one canonical representation: empty is a NULL pointer and nothing else, and a non-NULL value is never empty or padded with trailing zero words; keep this true after every operation. | local |
| PG-TYP-005 | Give cache entries that are handed out by pointer a reference count and a dead or valid flag; invalidation marks referenced entries dead (or rebuilds them) and frees only unreferenced ones, and the last release frees a dead entry. | local |
| PG-TYP-006 | Pad heavily contended shared structs to a cache line or a power-of-two size, with a union of the struct and a `char pad[]` sized from the struct, so array elements never straddle cache lines. | local |
| PG-TYP-007 | Declare every variable a signal handler writes `volatile`, and standalone flags set by handlers `volatile sig_atomic_t`. | local |
| PG-TYP-008 | Use the project's integer names (`int8`...`int64`, `uint8`...`uint64`, `Size`) rather than the `<stdint.h>` names, write 64-bit literals with `INT64CONST`/`UINT64CONST`, and print 64-bit values with `INT64_FORMAT`/`PRId64`. | core |
| PG-TYP-009 | Round sizes and addresses with the `TYPEALIGN` family (`MAXALIGN`, `BUFFERALIGN`, `CACHELINEALIGN`, the `_DOWN` forms) and check alignment with `AssertPointerAlignment`, not with ad-hoc mask arithmetic; declare page-sized local buffers as `PGAlignedBlock`. | core |
| PG-TYP-010 | Pass values through generic slots (SQL values, callback arguments, resource keys) as the 8-byte `Datum`, and convert only through the `DatumGetX()`/`XGetDatum()` functions, never by plain cast. | core |
| PG-TYP-011 | Wrap each atomic variable in a single-field struct (`pg_atomic_uint32 { volatile uint32 value; }`) and touch it only through the `pg_atomic_*` functions. | core |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| PG-MAC-001 | Write statement-like macros as `do { ... } while (0)`, make compiled-out stubs a single no-op (`do {} while (0)` or a `((void) ...)` expression), and give expression macros that need checks the comma form `(AssertMacro(c), expr)`. | core |
| PG-MAC-002 | Evaluate each macro argument once; prefer a `static inline` function when a macro would repeat an argument, and when a macro must evaluate an argument more than once, say so in its comment. | core |
| PG-MAC-003 | Keep a closed list that several places expand (process types, LWLocks, shared-memory subsystems) in one X-macro header with no include guard, and expand it by defining the item macro, including the header and `#undef`-ing the macro straight after. | core |
| PG-MAC-004 | Index name tables by enum with designated initializers (`[ENUM_VALUE] = ...`) and assert their length against the enum at compile time. | core |
| PG-MAC-005 | Use compiler attributes and builtins only through the `pg_attribute_*`/`pg_*`/`likely` macros defined once in `c.h`, which fall back to nothing on compilers without them; give no fallback to attributes that change meaning (`aligned`, `packed`). | core |
| PG-MAC-006 | Generate type-specialised code from a template header: the instantiating file `#define`s the documented parameter macros and includes the header, and the header `#undef`s every parameter and helper macro at its end. | local |
| PG-MAC-007 | Redirect standard library names to project replacements with macros in the common port header (`#define snprintf pg_snprintf`, `#define qsort(a,b,c,d) pg_qsort(...)`), and `#undef` the redirect in the file that implements the replacement. | local |
| PG-MAC-008 | Write test-only hooks as macros that expand to `((void) name)` when the build option is off, so call sites need no `#ifdef`, while the C entry points still exist and raise an error in builds without the feature. | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| PG-PRT-001 | Keep detection apart from decision: the build defines `HAVE_X` for what the platform or compiler offers and `USE_X` for what PostgreSQL has chosen; derive `USE_X` from `HAVE_X` in one place (`pg_config_manual.h` or the top of the implementing file) and test `USE_X` in code; define `HAVE_DECL_X` always as 0 or 1 and test it with `#if`. | core |
| PG-PRT-002 | Choose a platform implementation once, at the top of the file or header, by an `#if`/`#elif` chain ordered best-first that ends in a portable implementation, a stub reporting "not available", or `#error` for a mandatory facility; the rest of the code tests only the chosen selector. | local |
| PG-PRT-003 | Build each libc replacement source only when the probe reports the facility missing, and declare its prototype in the port header under the matching probe. | local |
| PG-PRT-004 | Dispatch CPU-specific code at run time through a function pointer that starts at a `*_choose` function, which detects the CPU on the first call, overwrites the pointer and forwards the call; when no run-time check is needed, declare a plain function instead of a pointer. | local |
| PG-PRT-005 | Use project-chosen constants and `PG_`-named macros and types (`MAXPGPATH`, `PG_CACHE_LINE_SIZE`, `PG_NSIG`, `PG_BINARY`, `PG_IOLBF`, `pgsocket`) in place of platform values and spellings that differ, and record OS quirks as named macros in `src/include/port/<os>.h`. | core |
| PG-PRT-006 | Install signal handlers only through `pqsignal`, whose single wrapper handler saves `errno`, passes a platform-neutral `pg_signal_info`, and drops to the default action in a forked child that is not a postgres process; write every handler with the `SIGNAL_ARGS` signature, and reserve a signal in the postmaster with a dummy handler rather than ignoring it. | core |
| PG-PRT-007 | Write C11 without variable-length arrays, declarations mixed with code, `//` comments or universal character names, and use later or compiler-specific features only behind a probe with a fallback. | core |
| PG-PRT-008 | Keep a fixed, documented warning set (`-Wall` plus chosen extras such as missing prototypes and annotated fall-through), and have CI build warning-free with warnings as errors on more than one compiler and with assertions both on and off. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| PG-INV-001 | State preconditions in the function comment and check them with `Assert` at entry (debug builds only); use a runtime check that raises an error only where a mistake is likely or the bad state is reachable in production, with a comment saying which. | core |
| PG-INV-002 | Pin compile-time facts (layout, bit widths, table lengths against their enums) with static assertions next to the code that depends on them. | core |
| PG-INV-003 | Mark variables read only by assertions `PG_USED_FOR_ASSERTS_ONLY`, and fence assertion-only loops and helper functions with `#ifdef USE_ASSERT_CHECKING`, giving helpers a no-op inline twin. | core |
| PG-INV-004 | Give each object type a validity test (an `XIsValid` macro on its node tag, or a magic number) and each container an invariant checker, and assert it at the entry of operations in assert builds. | core |
| PG-INV-005 | Act on cancel and terminate requests only at `CHECK_FOR_INTERRUPTS()` points; signal handlers just set flags, and code that must not be interrupted holds interrupts with counted, asserted pairs (acquiring an LWLock does so automatically). | core |
| PG-INV-006 | Assert that set-once state is still unset when it is set, and valid when it is read. | core |
| PG-INV-007 | Give a configuration variable's C definition either no initializer or the same value as its declared default, and check that under assertions at start-up. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| PG-CTL-001 | Move an object through its guarded lifecycle states only through named transition functions that test the current state at run time and carry the side effects of the change; code does not assign those states directly. | local |
| PG-CTL-002 | When building a cache entry reads catalogs (and so may process invalidations), register the build in an in-progress stack or list that invalidation can mark, and rebuild in a retry loop if it was marked. | local |
| PG-CTL-003 | Write every sleep as a loop that tests its condition, calls `WaitLatch` with a postmaster-death flag and a wait-event code, calls `ResetLatch`, and runs `CHECK_FOR_INTERRUPTS()` before testing again; never test for new work between `WaitLatch` and `ResetLatch`. | core |
| PG-CTL-004 | When several locks of one kind must be held at once, acquire them in fixed ascending order (partition number). | local |
| PG-CTL-005 | Switch over an internal enum with a case per member and no `default`, use `default: elog(ERROR, "unrecognized ...")` only for values that may be out of range, and mark intended fall-through with `pg_fallthrough`. | core |
| PG-CTL-006 | Use `goto` only forward to a labelled exit block for shared failure, cleanup or fallback handling (`fail:`, `bad_format:`, `no_match:`, `reject:`), or backward to a label at the top of the function or loop (`retry:`, `restart:`, `loop:`) to redo the operation. | core |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| PG-STA-001 | In a signal handler only set `volatile sig_atomic_t` flags and the process latch; do the work later in the main loop, naming the handler side `Handle<X>Interrupt` and the deferred side `Process<X>`, and mark every function that runs in a handler with a comment saying so. | core |
| PG-STA-002 | Give function-local static state that must be per-process a record of the PID it belongs to, and reset it when `MyProcPid` changes, because children inherit statics from the postmaster through fork. | local |
| PG-STA-003 | When a module keeps parser or formatter state in file-level statics, have the entry point save the old values, set its own, and restore the old values before returning, so nested calls work. | local |
| PG-STA-004 | Track process-local resources that callers must release in a registry cleaned at transaction and subtransaction end — a resource owner, or a module's own list — and warn about each leftover at commit while releasing silently at abort. | core |
| PG-STA-005 | Have a module that caches catalog-derived data register invalidation callbacks (`CacheRegisterSyscacheCallback`/`CacheRegisterRelcacheCallback`), and treat hash value 0 as "flush everything". | local |
| PG-STA-006 | Hold a spinlock only for a few instructions: inside it, read or write the shared fields into locals, release, then act on the copied values (set latches, send signals, report). | local |
| PG-STA-007 | Use the weakest barrier that does the job — `pg_read_barrier` between loads, `pg_write_barrier` between stores, `pg_memory_barrier` otherwise — and put a comment at each barrier saying what it orders and, where there is one, which barrier on the other side it pairs with. | core |
| PG-STA-008 | Start child processes with signals blocked, install their handlers, and only then unblock. | local |
| PG-STA-009 | Record the source of every configuration value and let a new value take effect only if its source has equal or higher priority; change a setting temporarily by opening a GUC nest level and setting it with `GUC_ACTION_SAVE`, never by saving and restoring the C variable. | local |
| PG-STA-010 | Coordinate the postmaster with other processes through hand-off flags and memory barriers, never locks. | local |
| PG-STA-011 | Multiplex the one real-time timer signal through a registry of timeout reasons; never arm the timer directly. | local |
| PG-STA-012 | Prefer reentrant `_r` interfaces that write into caller-supplied storage, sized by a project constant where one exists (`pg_strerror_r` with `PG_STRERROR_R_BUFLEN`), over functions that return static storage. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| PG-LIM-001 | Compute shared-memory and other data-driven sizes with the overflow-checking `add_size()`/`mul_size()` helpers (or `palloc_array`), bound every allocation by `MaxAllocSize` unless the caller chooses a Huge variant, and check growth arithmetic against that limit before it can overflow. | core |
| PG-LIM-002 | Give each fixed-capacity array a named constant (`MAX_*`, `*_SIZE`, `*_MAXLEN`), check it before every insert or copy, and fail with an explicit error rather than overrunning or truncating silently. | core |
| PG-LIM-003 | Mark binary data handed across processes or builds (shared segments, init files, module magic blocks) with a magic number, and check it, with any version and length fields, before trusting the contents; on a mismatch refuse or rebuild rather than guess. | core |
| PG-LIM-004 | Bounds-check untrusted wire input against both a minimum and a maximum before allocating, allocate one extra zero byte so every string is NUL-terminated, and cap name lengths at the catalog limit. | local |
| PG-LIM-005 | Give every numeric setting declared bounds, and check totals derived from several settings against hard limits at start-up. | local |
| PG-LIM-006 | Copy and format strings into fixed buffers only with bounded functions (`strlcpy`, `snprintf` with `sizeof` or the buffer's size constant); never use `strncpy`, and use `strcpy`/`sprintf` only where the destination was sized from the same inputs or the output is bounded by construction. | core |
| PG-LIM-007 | Bound stack use in algorithms that recurse or take sizes from input: recurse on the smaller part and loop on the larger, cap precision and argument counts with constants, and say why in a comment. | local |
| PG-LIM-008 | Match identifiers, keywords, option and setting names case-insensitively only with the project's folding (`pg_strcasecmp`, `pg_ascii_tolower`, or an ASCII-only loop), never with `strcasecmp`/`tolower`, which depend on the locale. | core |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| PG-PRF-001 | On hot paths keep only the common case in the main function: move rare and error-raising paths into `pg_noinline` (and, for errors, `pg_noreturn`) helpers, and mark the rare branches `unlikely()`, using these hints only on hot code. | core |
| PG-PRF-002 | Define small, often-used operations as `static inline` functions in the header, with an inline fast path for small, constant or common inputs that calls the out-of-line implementation only past a threshold. | core |
| PG-PRF-003 | Choose allocation sizes that fit the allocator's power-of-two rounding, and grow storage geometrically. | local |
| PG-PRF-004 | Put a cheap test before the expensive path (try the uncontended case once, or read a flag without a lock) and set up locks, spin-delay state, function calls or system calls only when that test fails, with a comment arguing why an unlocked read is safe. | core |
| PG-PRF-005 | Process bulk data in word-sized chunks from an aligned start: a byte-wise head loop until aligned, a wide main loop, then a byte-wise tail, or a stated reason why unaligned wide loads are acceptable. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| PG-DOC-001 | Open every source file with the dashed box comment: the file name, a one-line purpose, any longer design notes, the copyright line(s), and the file's path from the source root (under `IDENTIFICATION` in `.c` files). | core |
| PG-DOC-002 | Head each non-trivial function with a comment that names it, says what it does and returns, and states what the signature cannot: arguments, locking on entry and exit, ownership, and caller obligations marked `NB:`, `NOTE:` or `CAUTION:`. | core |
| PG-DOC-003 | Keep a statement that exists only to silence a compiler warning, such as the unreachable `return` after an `elog(ERROR)` or a dummy initialisation, and comment it `/* keep compiler quiet */`. | core |
| PG-DOC-004 | State the cost of each container operation that is O(n) or worse in its header comment, and name the cheaper alternative where there is one. | local |
| PG-DOC-005 | Mark known warts and open design questions in place with `XXX`, followed by what is unsatisfying and why it stays. | core |
| PG-DOC-006 | Where a change must be mirrored elsewhere and nothing enforces it, say so in a comment at each place ("keep in sync", "must match", "be sure to adjust", "see also"), and next to a table or list that others extend, write the steps for adding to it. | core |
| PG-DOC-007 | Write each subsystem's design in prose next to its code, as a README in its directory or a long comment at the top of the file, and for data shared between processes state which lock, atomic or barrier protects each field. | core |
| PG-DOC-008 | Close each header's include guard with `#endif` followed by a comment naming the guard. | core |
| PG-DOC-009 | Keep the origin, licence and list of local modifications at the top of imported third-party code, and leave the upstream version marker (`$OpenBSD: ...$`, `$NetBSD: ...$`, generator command) intact. | local |
| PG-DOC-010 | Write only `/* */` comments, with multi-line comments as a block with ` * ` on every line and a `/*----------` opening on any indented block whose line breaks matter, and format all code with the project's pinned pgindent. | core |
| PG-DOC-011 | Write example and test modules as documented templates: the header says which pattern the module shows and which parts a reader would replace for their own use. | local |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| PG-TST-001 | Compile debug instrumentation in by named switches whose `#else` branch defines the same macros as no-ops, so call sites stay unconditional; cheap checkers switch on automatically with assertions, costly ones stay as commented-out `#define`s in `pg_config_manual.h`, and the single `cassert` build option turns on the family. | core |
| PG-TST-002 | Report misuse loudly at run time: resources still held at commit each get a WARNING, and a bad pointer passed to `pfree` or `repalloc` reaches an erroring stub instead of corrupting memory. | local |
| PG-TST-003 | Give containers and node types debug dump functions that print their internal state, and check node support code by round-trip modes (copy then compare, write then read then compare) that assert builds enable. | local |
| PG-TST-004 | Bracket every blocking wait with wait-event reporting: wait primitives take a `wait_event_info` argument from the caller, and other sleeps or slow kernel calls sit between `pgstat_report_wait_start(<event>)` and `pgstat_report_wait_end()`. | core |
| PG-TST-005 | Put named injection points at rare branches and race windows, so tests can attach an action (error, notice, wait) by name at run time, order concurrent sessions with wait and wakeup, scope points to their own process, and preload a point where it must run without allocating. | core |
| PG-TST-006 | Build debugger and tool hooks into process start-up: configurable delays to attach a debugger to a new child, and explicit, commented accommodations that keep Valgrind reports clean. | local |
| PG-TST-007 | Exempt code from sanitizers only per function, with the `pg_attribute_no_sanitize_address()`/`pg_attribute_no_sanitize_alignment()` macros, never for a whole file or build. | local |
| PG-TST-008 | Write regression tests as SQL scripts whose complete output is diffed against a checked-in expected file, handle legitimate variation with numbered alternative files (`name_1.out` … `name_9.out`), and report the closest diff. | local |
| PG-TST-009 | Pin every environment setting that can change test output (message language, time zone, date and interval styles, client encoding) and clear inherited connection variables, in one list per driver, with the drivers' lists pointing at each other. | local |
| PG-TST-010 | Make every test driver emit TAP, with diagnostics on stderr, and start every Perl TAP test with the shared prologue (`use strict; use warnings FATAL => 'all';` and the `Cluster`/`Utils`/`Test::More` modules), end it with `done_testing();`, and raise `$Test::Builder::Level` in every helper that calls test functions. | local |
| PG-TST-011 | Give each test run its own throw-away server (temporary data directory, private socket directory, a port from a private range locked per run), delete it when everything passes, and keep it with its logs when anything fails. | local |
| PG-TST-012 | Test internal C interfaces through a small extension in `src/test/modules/<name>` that exposes SQL-callable test functions and does its checking in C, failing with `elog(ERROR)` or `Assert`, keeping SQL output short or emitting NOTICEs on purpose to make internal ordering visible. | local |
| PG-TST-013 | Choose test sizes so each run crosses the data structure's internal representation thresholds (small inline array to hash table, one segment to several, below and above 2^32), and say in a comment which threshold each case targets. | local |
| PG-TST-014 | Wait for asynchronous conditions by polling with a bounded timeout that the environment can scale (`PG_TEST_TIMEOUT_DEFAULT`, `PGCTLTIMEOUT`), not with a fixed sleep, and print the last observed state when the timeout expires. | local |
| PG-TST-015 | Keep optional and test-only material out of the default run and install: gate expensive or build-dependent tests behind explicit opt-ins that report "skipped" with a reason, and install test-only modules only into the temporary test installation. | local |

## MOD: Module structure

### PG-MOD-001: Make the first `#include` of every `.c` file exactly one base header (`postgres.h` for backend code, `postgres_fe.h` for frontend code, `c.h` for port code built for both), then system headers in angle brackets, then project headers in C-locale alphabetical order.

- **Rationale:** The base header pulls in `pg_config.h`, `pg_config_manual.h` and the OS header before any system header, because those can change how system headers behave (`_FILE_OFFSET_BITS`). Anything included earlier sees a different platform from the rest of the build. A fixed order, with project headers sorted, makes missing or duplicate includes easy to spot and keeps include diffs small.
- **Evidence:**
  - `src/include/c.h:4-5`: "This is included by every .c file in PostgreSQL (via either postgres.h or postgres_fe.h".
  - `src/include/c.h:52-59`: the config headers "must be included before any system headers" because they affect system headers.
  - `src/include/postgres.h:6-7` and `src/include/postgres_fe.h:6-8`: each says it "should be the first file included" by backend and client code respectively; `postgres_fe.h:22-24` defines `FRONTEND`.
  - `src/tools/pginclude/README:31-35`: IWYU pragmas record that `postgres.h` "should always be included, even if it doesn't contribute any symbols"; the pragma is at `src/include/c.h:19`.
  - `src/backend/nodes/list.c:18-24`: `postgres.h`, blank line, then sorted project headers.
  - `src/backend/lib/dshash.c:32-39` and `src/backend/utils/hash/dynahash.c:95-105`: `postgres.h`, `<limits.h>`, then sorted project headers.
  - `src/backend/utils/misc/injection_point.c:18-33`: `postgres.h`, the module's own header, `<sys/stat.h>`, then sorted project headers.
  - `src/test/regress/pg_regress.c:19-38`: the frontend form, `postgres_fe.h` first, then system headers, then sorted project headers.
  - `src/common/psprintf.c:17-27`: in shared code the base header is chosen by an `#ifndef FRONTEND` switch.
  - Exception, stated in place: `src/test/modules/worker_spi/worker_spi.c:25-42` splits its project includes into two commented groups ("These are always necessary for a bgworker" / "used by this particular worker's code").
  - Search: the first `#include` of all 160 in-scope `.c` files (areas A to E, `src/port/*.c`, `pg_regress.c`, `injection_point.c` and the twelve in-scope test modules) is `postgres.h` (107), `c.h` (48) or `postgres_fe.h` (4); the one exception is the Windows-only `src/port/win32gai_strerror.c`. In the 79 backend files of areas A to E, the first block of project includes after `postgres.h` is in strict C-locale order in 72; the other 7 are near misses on punctuation (`libpq/` before `lib/` in `jsonlog.c:19-20`, `memutils_memorychunk.h` before `memutils_internal.h` in `bump.c:45-46`) or end with an `#include` of a generated fragment (`copyfuncs.c:65`).
  - Areas: A, B, C, D, E, F, G.
- **Check:** Read the first `#include` of each `.c` file: it must be one of the three base headers, or an `#ifndef FRONTEND` switch between `postgres.h` and `postgres_fe.h`. Then check that system headers come next and the quoted project headers are sorted. A system header, `config.h` or any project header before the base header is a violation; so is an unsorted project block with no comment explaining a deliberate grouping.
- **Applies when:** a C codebase has its own configuration header that adjusts system-header behaviour or supplies project-wide types.
- **Don't apply when:** the project has no generated configuration header, or the file is imported code that must keep its upstream include order.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MOD-002: Build code shared by server and client tools from one source file that switches on `FRONTEND` for its base header and for how it reports failures, keep `c.h` to what both sides share, and make backend-only headers refuse `FRONTEND` with `#error`.

- **Rationale:** `src/port` and `src/common` are compiled more than once (backend, frontend, shared library). One source with `FRONTEND` switches keeps the logic identical while each build reports errors the way its environment can: the backend through `elog`/`ereport`, the frontend by printing to stderr and then exiting or returning a failure. Headers that need shared memory, spinlocks or `Datum` cannot work in client code, so they fail the build at once rather than at link time.
- **Evidence:**
  - `src/port/path.c:16-20`: `#ifndef FRONTEND #include "postgres.h" #else #include "postgres_fe.h"`; the same switch at `src/port/chklocale.c:16-20` and `src/common/stringinfo.c:18-27`.
  - `src/port/path.c:843-850` and `:867-872`: `ereport(ERROR, ... ERRCODE_OUT_OF_MEMORY)` and `elog(ERROR, ... %m)` in the backend; `fprintf(stderr, ...)` and `return NULL` in the frontend.
  - `src/common/stringinfo.c:350-355` and `:359-370`, `src/common/psprintf.c:112-118` and `:137-144`: `elog`/`ereport` in the backend, `fprintf(stderr, ...)` plus `exit(EXIT_FAILURE)` in the frontend.
  - `src/port/chklocale.c:369-378`: `fprintf(stderr, ...)` in the frontend, `ereport(WARNING, ...)` in the backend.
  - `src/port/pg_numa.c:90-92`: `CHECK_FOR_INTERRUPTS()` only `#ifndef FRONTEND`.
  - `src/port/meson.build:151-166`: `pgport` is built three times (`_srv`, plain, `_shlib`).
  - `src/include/c.h:40-43`: "it's usually wrong to put an "extern" declaration here, unless it's ifdef'd so that it's seen in only one case or the other"; `src/include/c.h:993-996` declares `ExceptionalCondition` only `#ifndef FRONTEND`.
  - `src/include/postgres.h:32-39`: type definitions here are "for representations that never escape the backend, such as Datum"; simple types shared with frontends live in `c.h`.
  - `src/include/common/hashfn.h:29-40` and `src/include/utils/palloc.h:129-145`: backend-only inline functions (`hash_any` returning `Datum`, `MemoryContextSwitchTo`) hidden `#ifndef FRONTEND`.
  - `src/include/storage/lwlock.h:17-18`, `src/include/storage/lock.h:17-18`, `src/include/storage/s_lock.h:88-89`, `src/include/port/atomics.h:41-43`: `#error "... may not be included from frontend code"`.
  - Same mechanism for ordering: `src/include/port/atomics.h:45` defines `INSIDE_ATOMICS_H` (undefined at `:619`), and `src/include/port/atomics/generic.h:15-18`, `fallback.h:15-18`, `generic-gcc.h:22-25` have "intentionally no include guards" and `#error` unless included via `atomics.h`.
  - Search: 17 of the 63 `src/port/*.c` files contain a `FRONTEND` switch.
  - Areas: A (`palloc.h`), B (`stringinfo.c`, `psprintf.c`, `hashfn.h`), D (`lwlock.h`, `lock.h`, `s_lock.h`), F (`src/port`, `c.h`, `postgres.h`, `atomics.h`).
- **Check:** For each file compiled into both server and client, its error paths are split on `FRONTEND`, with a backend branch that uses `elog`/`ereport` and a frontend branch that prints to stderr. A backend-only facility (`ereport`, `palloc`, `CHECK_FOR_INTERRUPTS`, `Datum`) outside such a guard is a violation. Every `extern` in `c.h` is either guarded or implemented in the shared port library. A header that cannot work in client code `#error`s under `FRONTEND`.
- **Applies when:** one library is linked into both a server with a structured error system and standalone tools.
- **Don't apply when:** the code runs in only one environment, or both sides provide one shared error interface.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MOD-003: Generate repetitive support code from annotations or data files with a generator that dies on malformed input, mark each generated file "DO NOT EDIT" with the generator's name, and `#include` the generated fragments into hand-written files.

- **Rationale:** Copy/equal/read/write functions for hundreds of node types, the table of about 440 configuration parameters, the list of named LWLocks and the syscache table are mechanical, and stale hand-written copies are a classic source of bugs. Generating them keeps them in step with their source; a generator that rejects unknown attributes, missing or duplicate fields and out-of-order entries means an entry cannot be half-declared. Special cases stay hand-written next to the included fragment.
- **Evidence:**
  - `src/include/nodes/nodes.h:33-41`: `pg_node_attr()` documented, "Unrecognized attributes cause an error"; `:124` defines it as an empty macro.
  - `src/backend/nodes/gen_node_support.pl:353-357`: dies on an "unrecognized attribute"; `:44-47`: a fixed input order, "else the NodeTag enum's order will vary, with catastrophic consequences for ABI stability".
  - `src/backend/nodes/copyfuncs.c:65` includes `copyfuncs.funcs.c` and `:189` includes `copyfuncs.switch.c` inside the dispatch `switch`; `src/backend/nodes/equalfuncs.c:88` and `:247` the same.
  - `src/backend/nodes/gen_node_support.pl:573-591`: the generated header comment with "*** DO NOT EDIT THIS FILE! ***" and "GENERATED by src/backend/nodes/gen_node_support.pl".
  - `src/backend/nodes/gen_node_support.pl:1353-1357` writes through `.tmp$$` files renamed by `Catalog::RenameTempFile`, which leaves an unchanged target untouched (`src/backend/catalog/Catalog.pm:505-526`); `:1360-1374` an `END` block unlinks the temp files if the script fails.
  - `src/backend/utils/misc/guc_parameters.dat:15-33`: the "TO ADD AN OPTION" checklist; `:39` a record.
  - `src/backend/utils/misc/gen_guc_tables.pl:45-53` required fields per entry and per type, `:63-70` dies on an unrecognized field, `:120-129` dies on duplicates and on entries out of alphabetical order, `:190-204` the DO NOT EDIT banner; `src/backend/utils/misc/guc_tables.c:812` includes the generated `utils/guc_tables.inc.c`.
  - `src/backend/storage/lmgr/generate-lwlocknames.pl:22-24`: an "autogenerated ... do not edit" banner; `:113-119` dies if `lwlocklist.h` is out of order, has duplicates or disagrees with `wait_event_names.txt`; `:20-21`, `:177-178` writes a temp file and renames it. `src/include/storage/lwlock.h:22` includes the generated `lwlocknames.h`.
  - `src/backend/utils/cache/syscache.c:82-85`: includes the generated `catalog/syscache_info.h` and checks its length with `StaticAssertDecl`.
  - `src/tools/gen_keywordlist.pl:79-82` and `src/backend/utils/Gen_fmgrtab.pl:117-120`: the same banner from other generators.
  - Exception: `gen_guc_tables.pl` writes its output file directly (`:25`), without the temp-file-and-rename step the other generators use.
  - Areas: B (node support), C (`syscache.c`), D (`lwlock.h` and its generator), E (GUC table), G (`src/tools/gen_keywordlist.pl`).
- **Check:** Look for repetitive per-type or per-entry code written by hand where a generator exists, for hand edits to generated files, and for a generator that silently ignores fields or annotations it does not understand. Each generated file names its generator and says not to edit it; the hand-written file `#include`s the fragment where it is used.
- **Applies when:** many types or entries need the same mechanical code.
- **Don't apply when:** there are only a few, or the code differs substantially per type.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-MOD-004: Keep headers light: when a header needs another module's type only by name, forward-declare it with a comment naming the include avoided, and make every header compile on its own after only its base header, and as C++, checked in CI.

- **Rationale:** Widely included headers that pulled in planner, catcache or lock headers would drag huge include graphs into every file and create cycles (`lock.h` and `proc.h` each need the other's types). A header that compiles standalone does not depend on whatever happened to be included before it, so includes can be reordered or removed safely; C++ cleanliness lets extensions written in C++ use the headers.
- **Evidence:**
  - `src/include/utils/elog.h:21-22`: "We cannot include nodes.h yet, so forward-declare struct Node".
  - `src/include/nodes/nodes.h:194-195`: `struct Bitmapset; /* not to include bitmapset.h here */` and the same for `StringInfoData`; `src/include/nodes/bitmapset.h:24-26` "Forward decl to save including pg_list.h".
  - `src/include/fmgr.h:21-23`: "We don't want to include primnodes.h here, so make some stub references"; `src/include/utils/syscache.h:21` "we intentionally do not include utils/catcache.h here"; `src/include/utils/lsyscache.h:21-22` "avoid including subscripting.h here"; `src/include/utils/rel.h:118-119` `struct RowSecurityDesc *` "to avoid needing to include rowsecurity.h".
  - `src/include/storage/shm_mq.h:19-20` "avoid including storage/proc.h"; `src/include/storage/dsm.h:23` "avoid including pg_shmem.h"; `src/include/storage/proc.h:27-28` "Avoid including clog.h here" with a stand-in `typedef int XidStatus`; `src/include/storage/lock.h:30-31` "struct PGPROC is declared in proc.h, but must forward-reference it".
  - `src/tools/pginclude/README:48-51`: the "project convention that they will compile "standalone"" after only `postgres.h`, `postgres_fe.h` or `c.h`; `:77-81` the `--cplusplus` mode, "helpful for include files to be C++-clean".
  - `src/tools/pginclude/headerscheck:214-247`: wraps each header in `extern "C"` for C++ and pre-includes only the right base header; exemptions are listed one by one with a reason (`:110-118` the per-platform atomics pieces, `:177-178`).
  - `meson.build:4176-4183`: `headerscheck` and `cpluspluscheck` targets; `.github/workflows/pg-ci.yml:1297-1321`: CI runs both with `-Dwerror=true`.
  - Areas: A (`elog.h`), B (`nodes.h`, `bitmapset.h`), C (`fmgr.h`, `syscache.h`, `lsyscache.h`, `rel.h`), D (`shm_mq.h`, `dsm.h`, `proc.h`, `lock.h`), G (`headerscheck`, CI).
- **Check:** In a header, a forward `typedef struct X X;`, bare `struct X;` or stand-in typedef for another module's type carries a comment naming the header it replaces; a header that includes another only to name a pointer type is a violation. Every header passes the standalone and C++ checks, or appears in the checker's exemption list with a reason.
- **Applies when:** a C or C++ library has many headers included across modules.
- **Don't apply when:** the header needs the full definition (sizeof, field access in inline code, embedding by value), or it is a deliberate fragment included in a fixed context (an X-macro list such as `lwlocklist.h`, a template header); exempt those by name.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MOD-005: Hand out a module's objects through an incomplete struct typedef (or a pointer typedef to one) whose body is defined only in the owning `.c` file or an internal header, and when a struct must be public so others can embed it, say in a comment that it is to be treated as opaque.

- **Rationale:** Callers cannot reach into bookkeeping (offsets, mutexes, ring positions, free lists) whose layout and locking rules only the owning file understands, so the owner can change the layout and enforce invariants through its functions. Embedding by value is the only reason to expose a layout, and the comment marks that exception.
- **Evidence:**
  - `src/include/utils/palloc.h:31-36`: "Most users of memory allocation should just treat it as an abstract type, so we do not provide the struct contents here", then `typedef struct MemoryContextData *MemoryContext;` (the body is in the implementers' header `nodes/memnodes.h`).
  - `src/include/utils/resowner.h:23-27`: "ResourceOwner objects are an opaque data structure known only within resowner.c"; body at `src/backend/utils/resowner/resowner.c:112`.
  - `src/include/utils/hsearch.h:56-60`: `HASHHDR` and `HTAB` "opaque type known only within dynahash.c"; bodies at `src/backend/utils/hash/dynahash.c:170` and `:224`. `src/include/lib/rbtree.h:31-32` "Opaque struct representing a whole tree", body at `src/backend/lib/rbtree.c:41`; also `dshash_table` (`dshash.c:105`), `IntegerSet` (`integerset.c:196`), `bloom_filter` (`bloomfilter.c:44`).
  - `src/include/fmgr.h:796`: `typedef struct DynamicFileList DynamicFileList; /* opaque outside dfmgr.c */`; body at `src/backend/utils/fmgr/dfmgr.c:41-47`, which points back to the header typedef.
  - `src/include/storage/dsm.h:18`, body at `src/backend/storage/ipc/dsm.c:67`; `src/include/storage/shm_mq.h:23-28`, bodies at `src/backend/storage/ipc/shm_mq.c:73` and `:139`; `src/include/storage/procsignal.h:79-80` "ProcSignalHeader is an opaque struct, details known only within procsignal.c", body at `procsignal.c:89`; `src/include/storage/pmsignal.h:60-61`, body at `pmsignal.c:72-73`; `src/backend/storage/ipc/waiteventset.c:117-118` "typedef in waiteventset.h".
  - `src/include/postmaster/bgworker.h:118-119`: `BackgroundWorkerHandle`, body at `src/backend/postmaster/bgworker.c:106`.
  - Exceptions, stated: `src/include/storage/lwlock.h:36-40` "Code outside of lwlock.c should not manipulate the contents of this structure directly, but we have to declare it here to allow LWLocks to be incorporated into other data structures"; `src/include/storage/latch.h:110-114` "should be treated as opaque ... defined here to allow embedding".
  - Areas: A, B, C, D, E.
- **Check:** For each type a module hands out by pointer, the public header has only `typedef struct X X;` (or `typedef struct XData *X;`) and the body is in the `.c` file or a header meant only for implementers. A struct body in a public header that is not needed for embedding or inline code is a violation; so is a public body meant to be opaque without a comment saying so.
- **Applies when:** a module owns a data structure that callers hold only by pointer.
- **Don't apply when:** the struct is a plain record callers fill or read (`ErrorData`, `MemoryContextCallback`, `BackgroundWorker`), callers must embed it by value, or hot inline accessors in the header need the fields.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MOD-006: Give every non-static function and variable a prior declaration, define process-wide globals in one place and declare each exported variable `extern PGDLLIMPORT`, and declare entry points looked up by name at run time `PGDLLEXPORT`.

- **Rationale:** `-Wmissing-prototypes` and `-Wmissing-variable-declarations` turn an accidental external symbol, or a definition whose signature drifted from its header, into a warning, and CI builds with warnings as errors. Loadable modules can only link to core variables marked for import on every platform, so a missing mark breaks extensions on one platform only. Callbacks loaded by name have no header, so they get a local `PGDLLEXPORT` prototype to satisfy the same rule.
- **Evidence:**
  - `meson.build:2234` (`-Wmissing-prototypes`) and `:2271-2279` (`-Wmissing-variable-declarations`, with a `-Wno-` variant kept for code that is "not clean" for it).
  - `src/backend/utils/init/globals.c:13-15`: "Globals used all over the place should be declared here and not in other modules."
  - `src/include/miscadmin.h:88-91`: "in globals.c" then `extern PGDLLIMPORT volatile sig_atomic_t InterruptPending;`.
  - `src/backend/postmaster/postmaster.c:204` and `src/backend/tcop/backend_startup.c:45-48`: settings owned by one module defined in that module.
  - `src/include/fmgr.h:416-427`: `PG_FUNCTION_INFO_V1` declares the function and its info function `extern PGDLLEXPORT` "since authors shouldn't need to be explicitly aware of it".
  - `src/test/modules/injection_points/injection_points.c:74-82`: `extern PGDLLEXPORT` prototypes for callbacks named only by string; `src/test/modules/test_shm_mq/test_shm_mq.h:43` and `src/test/modules/worker_spi/worker_spi.c:47`: background-worker entry points declared `PGDLLEXPORT`.
  - `src/tools/mark_pgdllimport.pl:1-22`: a tool that adds the markings, relying on the convention that function declarations always use `extern`.
  - Static helpers get prototypes at the top of the file: `src/backend/utils/hash/dynahash.c:271-276` "Private function prototypes", `src/backend/postmaster/postmaster.c:416-420`, `src/test/modules/test_resowner/test_resowner_many.c:51-62`, `src/test/regress/pg_regress.c:146-158`.
  - Search: all 305 single-line `extern` variable declarations in the in-scope headers of areas A to G (the memory, error, node, container, fmgr, cache, lock, IPC, process, GUC, port and injection-point headers) carry `PGDLLIMPORT`; none lacks it.
  - Areas: A, B, C, D, E, F, G.
- **Check:** Build with `-Wmissing-prototypes -Wmissing-variable-declarations`; no warnings. `rg '^extern [^(]*;$'` over headers finds no variable without `PGDLLIMPORT`. A cross-module global defined in an unrelated file, or a run-time-loaded symbol without a `PGDLLEXPORT` prototype, is a violation.
- **Applies when:** a C program with loadable extension modules or many translation units.
- **Don't apply when:** single-file programs where everything is static, or state can be passed explicitly; do not invent globals to follow this.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MOD-007: Look up catalog rows through syscache by cache ID (`SearchSysCacheN(CACHEID, ...)`), never through catcache directly, and put repeated single-field lookups in lsyscache as `get_<object>_<field>()` wrappers.

- **Rationale:** `syscache.c` owns the cache-ID table and checks the key count before delegating to catcache. The lsyscache wrappers hide the search/extract/release sequence so callers cannot leak a cache reference or modify the cached tuple.
- **Evidence:**
  - `src/include/utils/syscache.h:21`: the public header deliberately does not include `catcache.h`.
  - `src/backend/utils/cache/syscache.c:224-227`: cache-ID and key-count `Assert`s, then `SearchCatCache1`.
  - `src/backend/utils/cache/lsyscache.c:4`: "Convenience routines for common queries in the system catalog cache"; `:1051-1070` `get_attname`: search, `pstrdup` the field, release, return.
  - `src/backend/utils/fmgr/fmgr.c:183-185` and `src/backend/utils/cache/inval.c:1692-1696`: `SearchSysCache1(PROCOID|RELOID, ...)`.
  - `src/backend/utils/init/miscinit.c:698`, `:750`, `src/backend/utils/init/postinit.c:348`: start-up code looks up roles and the database by cache ID.
  - `src/backend/nodes/makefuncs.c:150-155`: node constructors use the `get_rel_type_id`/`get_rel_name` wrappers.
  - Search: outside `catcache.c` itself, `SearchCatCache` is called only in `syscache.c` across the whole backend.
  - Areas: B (`makefuncs.c`), C (`syscache.c`, `lsyscache.c`, `fmgr.c`, `inval.c`), E (`miscinit.c`, `postinit.c`).
- **Check:** No file outside `catcache.c` and `syscache.c` calls `SearchCatCache*`. Code that needs one scalar column of one catalog row calls an existing lsyscache `get_*` function where one exists; every `SearchSysCache*` is paired with `ReleaseSysCache`.
- **Applies when:** code reads a system catalog row by a key that has a syscache.
- **Don't apply when:** the catalog has no syscache for the key (use a catalog scan), or inside the cache machinery itself.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MOD-008: Give each subsystem that needs main shared memory one exported `const ShmemCallbacks` object with designated `.request_fn`/`.init_fn` members, list it in `subsystemlist.h`, and request areas inside the request callback with the named-argument `ShmemRequestStruct(...)`/`ShmemRequestHash(...)` macros.

- **Rationale:** One registration list means sizing and initialization of every area happen in a known order from one place, in the postmaster and in exec'd children alike, with no separate "compute size" and "init" functions to keep in step. The older `ShmemInitStruct`/`ShmemInitHash` API stays only for extensions.
- **Evidence:**
  - `src/backend/storage/ipc/shmem.c:60-80`: the documented template, `const ShmemCallbacks MyShmemCallbacks = { .request_fn = ..., .init_fn = ... }` and `ShmemRequestStruct(.name = ..., .size = ..., .ptr = ...)`.
  - `src/backend/storage/ipc/ipci.c:170-178` and `src/include/storage/subsystems.h:20-28`: the same `subsystemlist.h` expanded into `RegisterShmemCallbacks` calls and into `extern` declarations.
  - `src/backend/storage/lmgr/lwlock.c:219`, `src/backend/storage/lmgr/lock.c:320`, `src/backend/storage/lmgr/proc.c:82`, `src/backend/storage/ipc/procsignal.c:114`, `src/backend/storage/ipc/sinvaladt.c:212`, `src/backend/storage/ipc/pmsignal.c:90`, `src/backend/storage/ipc/dsm.c:118`: instances.
  - `src/backend/storage/lmgr/lock.c:464-468`, `src/backend/storage/lmgr/proc.c:168`, `src/backend/storage/ipc/procsignal.c:139`: request calls with `.name =` arguments.
  - `src/backend/postmaster/bgworker.c:117-120` and `:179`; `src/backend/utils/misc/injection_point.c:232-235` and `:243`: the same shape outside the IPC code.
  - `src/backend/storage/ipc/shmem_hash.c:113-114`: "This is a legacy interface, kept for backwards compatibility with extensions. Use ShmemRequestHash() in new code!"; `shmem.c:105-118` describes the legacy path.
  - Search: no in-scope file outside `shmem.c`/`shmem_hash.c` calls `ShmemInitStruct` or `ShmemInitHash`.
  - Areas: D, E (`bgworker.c`), G (`injection_point.c`).
- **Check:** Every built-in file that owns a main shared-memory area defines a `const ShmemCallbacks` object and appears in `subsystemlist.h`. New built-in code calling `ShmemInitStruct`/`ShmemInitHash` is a violation.
- **Applies when:** a long-lived server has several subsystems that each need a fixed region of a shared segment set up at start-up.
- **Don't apply when:** memory is created on demand (use dynamic shared memory), or there is only one consumer.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## NAM: Naming

### PG-NAM-001: Give every exported function of a module the module's prefix in the module's one case style (a CamelCase type noun such as `MemoryContext*` or `LWLock*` for older modules, a lower_snake prefix such as `dsm_*` or `bms_*` for others), and give the fields of a long-lived shared struct a short struct-specific prefix.

- **Rationale:** C has one flat namespace. The prefix tells the reader at the call site which object and which file a function belongs to, and avoids collisions; each module keeps one style, so the style itself identifies the family. Prefixed fields (`fn_`, `cc_`, `rd_`, `mq_`, `bgw_`) are greppable to their struct across a very large code base.
- **Evidence:**
  - `src/backend/utils/mmgr/mcxt.c:406`, `:475`, `:689`: `MemoryContextReset`, `MemoryContextDelete`, `MemoryContextSetParent`; `src/backend/utils/resowner/resowner.c:428`, `:878`, `:921`: `ResourceOwnerCreate`, `ResourceOwnerDelete`, `ResourceOwnerNewParent`; `src/include/utils/memutils_internal.h:21-30` one prototype block per allocator, each prefixed by its type (`AllocSet*`).
  - `src/include/nodes/bitmapset.h`: 30 of the 32 exported functions are `bms_*` (the exceptions are the hash-table callbacks `bitmap_hash`/`bitmap_match`); `src/include/lib/ilist.h:17-20` states that `dlist_head` functions start with "dlist" and `dclist_head` functions with "dclist"; every `extern` in `src/include/lib/dshash.h` and `src/include/lib/rbtree.h` is `dshash_*` or `rbt_*`; `src/include/utils/hsearch.h:127-147` `hash_*`, except the transaction hooks `AtEOXact_HashTables`/`AtEOSubXact_HashTables`.
  - `src/include/utils/relcache.h`: `RelationIdGetRelation`, `RelationClose`, `RelationGet*`.
  - Every `extern` function in `src/include/storage/condition_variable.h` and `src/include/storage/barrier.h` is `ConditionVariable*` or `Barrier*`; `src/backend/storage/ipc/shm_mq.c:331` `shm_mq_send`, `src/backend/storage/ipc/dsm.c:811` `dsm_detach`, `src/backend/storage/ipc/shm_toc.c:40` `shm_toc_create`.
  - Fields: `src/include/fmgr.h:58-66` (`fn_addr`, `fn_oid`, `fn_extra`, `fn_mcxt`), `src/include/utils/catcache.h:98` (`ct_magic`), `src/include/utils/rel.h:57-63` (`rd_locator`, `rd_refcnt`, `rd_isnailed`), `src/backend/storage/ipc/shm_mq.c:75-83` (`mq_mutex` ... `mq_ring`), `src/include/postmaster/bgworker.h:100-107` (`bgw_flags`, `bgw_start_time`, `bgw_main_arg`).
  - Exceptions in the code: C-library look-alikes keep libc-style names (`palloc`, `pfree`, `pstrdup`, `psprintf`); the error-report auxiliaries are lower-case by design (`errmsg`, `errdetail`); the list API keeps its Lisp names (`lappend`, `lcons`, `lfirst`), explained at `src/include/nodes/pg_list.h:6-11`; some older functions put a verb first (`InitLWLockAccess`, `RequestNamedLWLockTranche` at `src/include/storage/lwlock.h:129-139`); many private structs use plain field names (`HTAB` at `dynahash.c:224-234`, `RelIdCacheEnt` at `relcache.c:133-137`), and `CatCTup.cache_elem` (`catcache.h:96`) lacks its struct's prefix.
  - Areas: A, B, C, D, E.
- **Check:** List the `extern` functions in a module header: each starts with the module's prefix and all use one case style. Mixing `dsm_foo` and `DsmBar` in one module, or an unprefixed generic name such as `insert()`, is a violation. New fields of a struct whose fields carry a prefix use that prefix.
- **Applies when:** the language has no namespaces or modules.
- **Don't apply when:** the language gives real namespaces; use them instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-NAM-002: Name function variants from a fixed vocabulary: `Conditional<Name>` for the try-once version that returns bool instead of waiting, `<Name>Extended`/`*_extended`/`*Ext` for the full-option version the plain name wraps, `*Internal`/`*_internal`/`*Impl`/`*_impl` for the worker behind several public entry points, and a trailing digit for the argument count.

- **Rationale:** A reader can tell from the name alone whether a call may block, whether it takes every option, whether it is meant to be called from outside, and how many keys it takes. Numbered entry points let the compiler specialise for the exact key count and insulate callers from changes in the maximum count.
- **Evidence:**
  - `src/backend/storage/lmgr/lmgr.c:151`, `:278`, `:442`, `:526`, `:582`, `:739`, `:1032`, `:1112`: `ConditionalLockRelationOid`, `ConditionalLockRelation`, ... `ConditionalLockSharedObject`, each the non-waiting sibling of a lock function; `src/backend/storage/lmgr/lwlock.c:1321` `LWLockConditionalAcquire`.
  - `src/backend/storage/lmgr/lock.c:865` `LockAcquireExtended`; `src/backend/utils/mmgr/mcxt.c:1292` `MemoryContextAllocExtended` and `:1442` `palloc_extended`; `src/include/lib/dshash.h:101-110` `dshash_find_or_insert` is a macro for `dshash_find_or_insert_extended(..., 0)`; `src/common/stringinfo.c:72-114` `makeStringInfo`/`makeStringInfoExt` and `initStringInfo`/`initStringInfoExt` over `makeStringInfoInternal`/`initStringInfoInternal` (`:41`, `:58`).
  - `src/backend/nodes/outfuncs.c:781` `nodeToStringInternal`, `src/backend/nodes/read.c:49` `stringToNodeInternal`; `src/include/nodes/nodes.h:224-231` `copyObject` wraps `copyObjectImpl`; `src/include/nodes/pg_list.h:244-245` and `:633` `list_make1` wraps `list_make1_impl`; `src/include/utils/memutils.h:125-131` `AllocSetContextCreate` wraps `AllocSetContextCreateInternal`.
  - `src/backend/storage/ipc/shmem.c:346` `ShmemRequestInternal`, `src/backend/storage/ipc/pmsignal.c:345` `PostmasterIsAliveInternal`, `src/backend/storage/ipc/shm_mq.c:884` `shm_mq_detach_internal`, `src/backend/storage/ipc/barrier.c:300` `BarrierDetachImpl`.
  - `src/include/utils/syscache.h:31-36`: "The use of argument specific numbers is encouraged. They're faster, and insulates the caller from changes in the maximum number of keys."; `src/include/utils/catcache.h:203-212` `SearchCatCache1`..`4` beside the generic `SearchCatCache`; `src/include/fmgr.h:659` `OidFunctionCall0Coll`... and `:696-699` `DirectFunctionCallN` macros over `DirectFunctionCallNColl`.
  - Areas: A (`mcxt.c`, `memutils.h`), B (`stringinfo.c`, nodes, `dshash.h`), C (`syscache.h`, `catcache.h`, `fmgr.h`), D (lmgr, lwlock, ipc).
- **Check:** A `Conditional*` function never sleeps and returns bool; a function that may sleep has no `Conditional` prefix. A function ending in `Extended`/`_extended`/`Ext` takes a superset of the plain version's parameters, and the plain name is a thin wrapper. `*Internal`/`*Impl` functions are not called from outside their module except through their wrapper. New call sites use the numbered form where one exists.
- **Applies when:** an API has blocking/non-blocking or short/full-option pairs, or members that differ only in argument count.
- **Don't apply when:** there is only one form (do not invent a suffix for a single function), the language has default arguments that do the same job, or the count is known only at run time.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-NAM-003: In the node and container libraries, name functions by what they do with memory: `make*` and `*_allocate`/`*_create` return newly allocated objects, `init*`/`*_initialize` set up storage the caller provides, and `*_attach`/`*_detach` connect to an existing shared object.

- **Rationale:** From the name alone a caller knows whether a function allocates, and so whether the object can live on the stack or inside another struct.
- **Evidence:**
  - `src/include/lib/stringinfo.h:58-76`: `makeStringInfo()` pallocs both struct and buffer; with `initStringInfo(&string)` "the StringInfoData is just local".
  - `src/backend/lib/pairingheap.c:34-48`: `pairingheap_allocate` pallocs and returns "a newly-allocated heap"; `:50-58` `pairingheap_initialize` sets it up "in-place rather than allocating".
  - `src/backend/nodes/value.c:22-29`: `makeInteger` returns a `makeNode` result; `src/include/nodes/nodes.h:159` defines `makeNode`; every function in `src/include/nodes/makefuncs.h` is a `make*` constructor returning new storage.
  - `src/include/lib/dshash.h:84-93`: `dshash_create`, `dshash_attach`, `dshash_detach`, `dshash_destroy`; `src/include/lib/integerset.h:14` `intset_create(void)` and `src/include/utils/hsearch.h:127` `hash_create` return new objects.
  - Exception outside these libraries: in the shared-memory code `shm_mq_create` and `shm_toc_create` build their object in caller-supplied memory (`src/backend/storage/ipc/shm_mq.c:179`, `shm_toc.c:40`), so there `_create` does not mean "allocates".
  - Area B only; the IPC code uses `_create` differently, which is why this rule stays local.
- **Check:** In these libraries, a function named `init*` must not allocate the object it is given, and a function named `make*` or `*_create`/`*_allocate` must return new storage. A mismatch is a violation.
- **Applies when:** callers must choose between heap, stack and embedded storage.
- **Don't apply when:** every object is heap-allocated by a runtime.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-NAM-004: Name each process kind's entry point `<Kind>Main` and dispatch to it from one table or switch, and prefix per-process identity globals with `My`.

- **Rationale:** One executable becomes the postmaster, a backend, a bootstrap process or one of many workers; the `FooMain` naming makes every process's starting point findable, and one dispatch point keeps the set closed. `My` distinguishes this process's PID, latch, database or slot from the same kind of value about another process held in shared memory.
- **Evidence:**
  - `src/backend/main/main.c:6-9`: "dispatches to the proper FooMain() routine for the incarnation"; `:204-225` the switch calling `BootstrapModeMain`, `SubPostmasterMain`, `GucInfoMain`, `PostgresSingleUserMain`.
  - `src/include/postmaster/proctypelist.h:34-51`: one `PG_PROCTYPE` row per process kind with its `main_func` (`PgArchiverMain`, `BackendMain`, `BackgroundWorkerMain`, `CheckpointerMain`, ...); kinds started another way have `NULL` (`B_WAL_SENDER`, `B_STANDALONE_BACKEND`).
  - `src/backend/postmaster/bgworker.c:732` `BackgroundWorkerMain`, `src/backend/tcop/backend_startup.c:89` `BackendMain`, `src/backend/tcop/postgres.c:4278` `PostgresMain`.
  - `src/backend/utils/init/globals.c:50-97`: `MyProcPid`, `MyStartTime`, `MyProcPort`, `MyCancelKey`, `MyPMChildSlot`, `MyLatch`, `MyProcNumber`, `MyDatabaseId`; `src/backend/utils/init/miscinit.c:65` `MyBackendType`; `src/backend/postmaster/postmaster.c:201` `MyBgworkerEntry`.
  - `src/backend/storage/lmgr/proc.c:70` `MyProc` and `src/backend/storage/ipc/procsignal.c:121` `MyProcSignalSlot`; `src/backend/utils/init/postinit.c:1154` `MyProc->databaseId = MyDatabaseId;` (the PGPROC field is the shared copy, `My...` the local one).
  - Areas: D and E only, hence local.
- **Check:** Each process type has exactly one function named `...Main`, reached from `main.c` or `proctypelist.h`. Globals that describe the current process start with `My`; `My` is not used for anything that is not per-process.
- **Applies when:** a multi-process program with several process roles.
- **Don't apply when:** a single-role program, or per-process state is held in a context object rather than globals.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-NAM-005: Name configuration hooks `check_<param>`, `assign_<param>` and `show_<param>`.

- **Rationale:** The hook for a parameter can be found from its name, and the prefix says the hook's role (validate, apply, display).
- **Evidence:**
  - `src/backend/utils/misc/guc_parameters.dat:66-67`: `check_hook => 'check_application_name'`, `assign_hook => 'assign_application_name'`; `:81` `show_hook => 'show_archive_command'`.
  - `src/include/utils/guc_hooks.h:28-31`: the matching prototypes, gathered in one header.
  - `src/backend/tcop/backend_startup.c:1143` `check_log_connections`, `:1187` `assign_log_connections`.
  - `src/backend/utils/error/elog.c:2385` `check_log_min_messages`, `:2613` `assign_log_min_messages`, `:2700` `check_log_destination`, `:2764` `assign_log_destination`: hooks live in the module that owns the setting.
  - Search: all 136 hook references in `guc_parameters.dat` carry the prefix for their role; 111 are exactly `<role>_<param>`, the other 25 use a shortened or shared name (`check_canonical_path`, `check_locale_time`).
  - Areas: A and E only, hence local. The `check_` prefix is not reserved: non-hook functions such as `check_root` (`src/backend/main/main.c:443`) use it too.
- **Check:** Every hook carries the prefix matching its role, and the rest of its name is the parameter name unless one hook serves several. A hook named for its implementation, or without the role prefix, is a violation.
- **Applies when:** a configuration system with per-option callbacks.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-NAM-006: Give a replacement for a missing standard function the standard name, give a wrapper whose behaviour differs from the system function a `pg_` prefix (redirecting the standard name to it with a macro where it always replaces it), and name a primitive's per-platform implementations `<op>_impl` with a `PG_HAVE_<OP>` flag behind one public wrapper.

- **Rationale:** Callers write `strlcpy` or `explicit_bzero` and get the libc version where one exists. A `pg_` name warns that behaviour is pinned or differs. For atomics, several providers (per architecture, per compiler, generic) compete for the `_impl` name, the `PG_HAVE_` flag records which one won, and callers see a single API.
- **Evidence:**
  - `src/include/port.h:448-450`, `:462-464`, `:472-486`: `#ifndef HAVE_EXPLICIT_BZERO extern void explicit_bzero(...)` and the same for `mkdtemp`, `strlcat`, `strlcpy`, `strsep`, `timingsafe_bcmp`; `src/port/meson.build:66-79`: these are built "if corresponding configure symbol is false".
  - `src/include/port.h:244-249`: "We add a pg_ prefix as a warning that the Windows implementations have the non-standard side-effect of changing the current file position."
  - `src/include/port.h:272-278`: `pg_strerror` and `pg_strerror_r` with `#define strerror pg_strerror` and `#define strerror_r pg_strerror_r`; `:452-455` `pg_strtof` with `#define strtof` when the system one is buggy; `:166-172` `pg_usleep`, `pg_strcasecmp`.
  - `src/include/port.h:281-282` with `src/port/pgstrsignal.c:30-31`: `pg_strsignal` "guarantees to return a non-NULL pointer, although some platforms' versions of strsignal() reputedly do not".
  - `src/include/port/atomics.h:365-370`: public `pg_atomic_fetch_add_u32` calls `pg_atomic_fetch_add_u32_impl`; `:129`, `:141`, `:160`: `pg_compiler_barrier()`, `pg_memory_barrier()`, `pg_spin_delay()` over their `_impl`.
  - `src/include/port/atomics/arch-x86.h:160-162`: `#define PG_HAVE_ATOMIC_COMPARE_EXCHANGE_U32` before its `_impl`; `src/include/port/atomics/generic.h:170-181`: the fallback `_impl` defined only if no provider set `PG_HAVE_ATOMIC_FETCH_ADD_U32`.
  - Area F only: replacements and platform implementations live only in the portability layer; other areas call them.
- **Check:** A port function compiled only when the system lacks it carries the system name; one that always wraps or changes the system function carries `pg_`, with a redirect macro if callers keep the standard name. In a layered portability header, each provider block is guarded by and defines the same `PG_HAVE_X`, and code outside the header family never names an `_impl` function.
- **Applies when:** a project fills gaps in several C libraries or has several providers for one primitive.
- **Don't apply when:** the project targets one libc and never replaces anything.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-NAM-007: Start every function definition's name in column 1, with the storage class and return type on the line above.

- **Rationale:** `grep '^funcname('` then finds the definition and nothing else, and pgindent depends on the layout.
- **Evidence:**
  - `src/backend/utils/misc/injection_point.c:121-122` (`static InjectionPointCacheEntry *` / `injection_point_cache_add(`) and `:261-262` (`void` / `InjectionPointAttach(`).
  - `src/backend/utils/mmgr/aset.c:1038-1039` (`void *` / `AllocSetAlloc(`), `src/backend/storage/lmgr/lock.c:865` (`LockAcquireExtended(` at column 1), `src/include/utils/palloc.h:136-137` (`static inline MemoryContext` / `MemoryContextSwitchTo(`): the same shape in `.c` files and in header inline functions.
  - `src/test/regress/pg_regress.c:259-260`, `src/test/modules/test_shm_mq/setup.c:92-93`: the same in the test driver and test modules.
  - `doc/src/sgml/sources.sgml:15-19`: "Layout rules (brace positioning, etc.) follow BSD conventions"; `src/tools/pgindent/pgindent:311-313` post-processes the return-type line.
  - Search: over the 144 in-scope `.c` files of areas A to G plus the twelve in-scope test modules, 2307 definitions have the name at column 1 followed by a column-1 `{`, and none has return type and name on one line followed by `{`.
  - Areas: A, B, C, D, E, F, G.
- **Check:** Search for definitions where the return type and name share a line before the opening brace. Any hit is a violation.
- **Applies when:** C code that people navigate with grep or simple tools.
- **Don't apply when:** the formatter in use enforces another layout; a mixed layout is worse than either.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PG-NAM-008: Name injection points in lowercase hyphen-separated words that say where and when they fire.

- **Rationale:** The name is the only interface between the server code and the tests that attach to it by string; a consistent, descriptive form keeps test scripts readable and prevents collisions.
- **Evidence:**
  - `src/backend/utils/cache/catcache.c:1963` `"catcache-list-miss-systable-scan-started"`; `src/backend/utils/cache/inval.c:1207` `"transaction-end-process-inval"`.
  - `src/backend/storage/lmgr/proc.c:1604` `"deadlock-timeout-fired"`.
  - `src/backend/tcop/postgres.c:1774` and `:2049` `"bind-portal-created"`, `"bind-portal-defined"`; `src/backend/tcop/backend_startup.c:251` `"backend-initialize"`; `src/backend/utils/init/postinit.c:754` `"init-pre-auth"`.
  - `src/backend/access/transam/xact.c:1382` `"commit-before-clog-update"`: the same form in code outside this set.
  - Search: 87 of the 89 `INJECTION_POINT*("...")` names in `src/backend` match `^[a-z0-9-]+$`; the two exceptions (`heap_lock_updated_tuple`, `heap_update-before-pin`, both in the heap code) use underscores that echo a C function name. All 11 sites in the in-scope files follow the form.
  - Areas: C (`catcache.c`, `inval.c`), D (`proc.c`), E (`postgres.c`, `backend_startup.c`, `postinit.c`).
- **Check:** Search all injection-point names; flag mixed case, underscores, or names that do not say where they are.
- **Applies when:** any named hook, probe or fault-injection point that tests address by string.
- **Don't apply when:** the hook names are generated from code identifiers by a tool.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## API: Interface design

### PG-API-001: Implement the common form of a call as a one-line wrapper that passes default arguments to the full-option function, so the logic exists once.

- **Rationale:** One implementation carries all the behaviour; the short form stays stable for the many callers while new options go into the full form. The worker's suffix (`Extended`, `Internal`, `Impl`, `_impl`) tells readers to call the plain name unless they need the extra options.
- **Evidence:**
  - `src/backend/storage/lmgr/lock.c:838-845` `LockAcquire` is one `return LockAcquireExtended(locktag, lockmode, sessionLock, dontWait, true, NULL, false);`.
  - `src/backend/storage/lmgr/condition_variable.c:98-101` `ConditionVariableSleep` calls `ConditionVariableTimedSleep(cv, -1 /* no timeout */, ...)`.
  - `src/backend/storage/ipc/barrier.c:203-205`, `:256-258` `BarrierArriveAndDetach` and `BarrierDetach` both return `BarrierDetachImpl(barrier, true|false)`.
  - `src/backend/storage/ipc/shm_mq.c:331-339` `shm_mq_send` builds one iovec and returns `shm_mq_sendv(...)`.
  - `src/common/stringinfo.c:40-114` `makeStringInfo`, `makeStringInfoExt`, `initStringInfo`, `initStringInfoExt` are one-line calls to `makeStringInfoInternal`/`initStringInfoInternal`.
  - `src/backend/nodes/outfuncs.c:780-811` `nodeToString`/`nodeToStringWithLocations` wrap `nodeToStringInternal`; `src/backend/nodes/read.c:48-101` the same for `stringToNode`.
  - `src/include/lib/dshash.h:108-110` `dshash_find_or_insert` is a macro for `dshash_find_or_insert_extended(..., 0)`; `src/include/nodes/nodes.h:224-231` `copyObject` wraps `copyObjectImpl`; `src/include/nodes/pg_list.h:244-245` `list_make1` wraps `list_make1_impl`.
  - `src/backend/utils/fmgr/fmgr.c:129-142` `fmgr_info` and `fmgr_info_cxt` each call `fmgr_info_cxt_security(..., false)`.
  - `src/backend/utils/misc/guc.c:4234-4239` `SetConfigOption` is one call to `set_config_option(..., GUC_ACTION_SET, true, 0, false)`.
  - Exception, stated: `src/backend/utils/mmgr/mcxt.c:1442-1444` `palloc_extended` "duplicates MemoryContextAllocExtended to avoid increased overhead" on the allocation hot path.
  - Areas reached: B, C, D, E.
- **Check:** Two public functions that differ only in options: the simpler one's body (or macro) is a single call to the fuller one. Copy-pasted bodies are a violation unless a comment justifies the duplication on performance grounds, as in `palloc_extended`.
- **Applies when:** a function has a common default configuration and rarer options.
- **Don't apply when:** the variants differ in algorithm, not options; or the language has default arguments that do the same job.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-API-002: Dispatch interchangeable implementations through one const method table indexed by an enum ID and filled with designated initializers, giving every enum value that is not a real implementation an entry whose functions raise an error.

- **Rationale:** `pfree`/`repalloc` find the right allocator from 4 header bits; filling unused slots with erroring stubs turns a corrupt or foreign pointer into a clean ERROR instead of a jump through NULL.
- **Evidence:**
  - `src/backend/utils/mmgr/mcxt.c:58-76` `#define BOGUS_MCTX(id) [id].free_p = BogusFree, ...` and `static const MemoryContextMethods mcxt_methods[] = { [MCTX_ASET_ID].alloc = AllocSetAlloc, ...`.
  - `src/include/utils/memutils_internal.h:112-139` "ensure that MemoryContextMethodID has a value for each possible bit-pattern ... and make dummy entries for unused IDs", with IDs 0, 1, 2 and 15 reserved for patterns seen in never-used memory, glibc chunks and wiped memory.
  - `src/backend/utils/mmgr/README:393-401` every chunk is preceded by a uint64 whose low 4 bits are the `MemoryContextMethodID`, used as the index into `mcxt_methods[]`.
  - `src/backend/utils/mmgr/mcxt.c:206` dispatch is `mcxt_methods[GetMemoryChunkMethodID(pointer)].method`.
  - Local: the memory-context layer is the only enum-indexed method table in the set; other pluggable parts dispatch by `switch` (e.g. `src/backend/storage/ipc/dsm_impl.c:168`).
- **Check:** Every value of the ID enum appears in the table; unused values use the bogus-entry macro; callers never test the ID themselves to pick a function.
- **Applies when:** several implementations are selected by a small tag stored with the data.
- **Don't apply when:** there is a single implementation, or the tag cannot be corrupted (plain function calls or a `switch` are clearer).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-API-003: Make an extension point take a caller-owned descriptor or callback struct, type each registered callback as a named function-pointer typedef that receives a caller-supplied context argument (`void *arg` or `Datum arg`), and require callbacks that run during release or abort not to fail.

- **Rationale:** The caller owns the descriptor, so one callback serves many registrations without globals, and the context argument replaces closures. Callbacks run during reset, abort or release, where a second error would loop or crash, so the contract says up front they must be infallible.
- **Evidence:**
  - `src/include/utils/resowner.h:91-108` `ResourceOwnerDesc`: name, `release_phase`, `release_priority`, `ReleaseResource` "called for each resource ... in the order specified".
  - `src/backend/utils/resowner/README:100-105` "Because the callback is called during transaction abort ... The callback should not perform operations that could fail, like allocate memory."
  - `src/backend/utils/mmgr/mcxt.c:574-595` the caller allocates and fills the `MemoryContextCallback` (`func`, `arg`), "callers can assume this cannot fail"; `src/include/utils/palloc.h:44-52` `MemoryContextCallbackFunction (void *arg)`.
  - `src/include/lib/dshash.h:32-42` compare, hash and copy callbacks all take `void *arg`; `src/backend/lib/dshash.c:203-207` "'arg' will be passed through to the compare, hash, and copy functions"; `src/include/lib/rbtree.h:57-60` all four rbtree callbacks take `void *arg`; `src/include/lib/pairingheap.h:60-62`; `src/include/utils/hsearch.h:43` `HashAllocFunc (Size request, void *alloc_arg)`.
  - `src/include/utils/inval.h:40-43` `SyscacheCallbackFunction (Datum arg, ...)`, `RelcacheCallbackFunction (Datum arg, Oid relid)`; `src/backend/utils/cache/catcache.c:137-145` a `static const ResourceOwnerDesc` filled with designated initializers.
  - `src/include/storage/ipc.h:21` `typedef void (*pg_on_exit_callback) (int code, Datum arg);`; `src/include/storage/dsm.h:51` `on_dsm_detach_callback (dsm_segment *, Datum arg)`; `src/backend/storage/ipc/sinvaladt.c:318` `on_shmem_exit(CleanupInvalidationState, PointerGetDatum(segP))`; `src/backend/storage/ipc/shm_mq.c:311` `on_dsm_detach(seg, shm_mq_detach_callback, PointerGetDatum(mq))`; `src/backend/storage/ipc/dsm.c:159-166` the DSM resource-owner descriptor.
  - Exception: `src/backend/storage/ipc/dsm.c:1144` `on_dsm_detach` allocates its list node, so that registration can fail; the infallibility promise is made only where stated (resource owners, memory-context reset callbacks).
  - Areas reached: A, B, C, D.
- **Check:** A new callback type is a named typedef whose parameters include the registration's context argument; a callback that reads its context from a global is a violation. A callback type invoked during release or abort documents that it must not fail.
- **Applies when:** a library stores callbacks to run later, especially during cleanup.
- **Don't apply when:** the language has closures; or the hook runs only in forward execution where an error is acceptable.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-API-004: Give tree-structured lifetime objects one verb set — Create(parent, name), Reset/Release, Delete, SetParent/NewParent — where acting on a parent acts on all its descendants.

- **Rationale:** A uniform lifecycle gives one mental model for memory, resource and portal cleanup, with bulk cleanup by subtree.
- **Evidence:**
  - `src/backend/utils/resowner/README:14-18` "The design of the ResourceOwner API is modeled on our MemoryContext API ... releasing a parent ResourceOwner acts on all its direct and indirect children as well."
  - `src/backend/utils/mmgr/mcxt.c:406` `MemoryContextReset`, `:475` `MemoryContextDelete`, `:689` `MemoryContextSetParent`.
  - `src/backend/utils/resowner/resowner.c:428` `ResourceOwnerCreate(ResourceOwner parent, const char *name)`, `:665` `ResourceOwnerRelease`, `:878` `ResourceOwnerDelete`, `:921` `ResourceOwnerNewParent`.
  - `src/backend/utils/mmgr/portalmem.c:202-208` each portal gets a child memory context and a child resource owner, so it nests in both trees.
  - Local: memory contexts, resource owners and portals are all in area A.
- **Check:** A new ownership-tree object offers a parent-taking Create, a Delete that recurses into children, and a reparent call, named after the existing verbs.
- **Applies when:** designing an object whose lifetime nests under another.
- **Don't apply when:** objects are flat with independent lifetimes.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-API-005: Have a function that may move, enlarge or free a pointer input (a list, a set, an allocated block) return the new pointer, mark it `pg_nodiscard`, and have callers assign the result back.

- **Rationale:** Growth may `repalloc` or replace the storage, and shrinking to empty frees it. The input pointer cannot stay valid, so the API makes reassignment the only correct use and lets the compiler flag a discarded result.
- **Evidence:**
  - `src/include/c.h:164-173` defines `pg_nodiscard` ("the compiler should warn if the result of a function call is ignored").
  - `src/include/nodes/pg_list.h:643-675` `pg_nodiscard extern List *lappend(...)`, and the same for `lcons`, `list_insert_nth`, `list_concat`, `list_truncate`, `list_delete*` (34 uses in the header).
  - `src/backend/nodes/list.c:331-336` "callers should always use this function's return value, rather than continuing to use the pointer passed"; `:621-625` the same for `list_truncate`.
  - `src/include/utils/palloc.h:82-85`, `:96-97`, `:127` `repalloc`, `repalloc_extended`, `repalloc0`, `repalloc_mul`, `repalloc_huge` are `pg_nodiscard`.
  - `src/include/utils/guc.h:474` `pg_nodiscard extern void *guc_realloc(int elevel, void *old, size_t size);`.
  - Exception: bitmapsets state the contract in comments only — `src/backend/nodes/bitmapset.c:19-22` "Callers must ensure that the set returned ... is assigned to all pointers pointing to that existing set"; `src/include/nodes/bitmapset.h:120-129` "these routines recycle (modify or free) their non-const inputs" — without `pg_nodiscard`.
  - Areas reached: A, B, E (F defines the marker).
- **Check:** Every call to such a function has the form `x = f(x, ...)`. A bare `f(x, ...);`, or later use of the old pointer, is a violation. In the declaration, inputs that are not recycled are `const`.
- **Applies when:** containers are growable arrays, empty is represented as NULL, or a resize may move the block.
- **Don't apply when:** the object has a fixed address, as with intrusive lists or handle objects.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-API-006: Implement find-or-insert as one call that returns the entry and sets a `bool *found` out-parameter; on insert copy only the key and leave the caller to fill the rest.

- **Rationale:** One lookup serves both cases, so the bucket is never searched twice, and the caller learns whether it must initialise the entry.
- **Evidence:**
  - `src/backend/utils/hash/dynahash.c:881-883` "*foundPtr is set true if we found an existing entry in the table".
  - `src/backend/utils/hash/dynahash.c:1038-1047` the key is copied and "Caller is expected to fill the data field on return. DO NOT insert any code that could possibly throw error here".
  - `src/backend/lib/dshash.c:437-438` "*found is set to true if an existing entry was found"; `src/include/lib/dshash.h:101-103`.
  - `src/include/lib/simplehash.h:210-211` `<prefix>_insert(..., bool *found)`.
  - `src/backend/lib/rbtree.c:441-447` `rbt_insert` copies the data and sets `*isNew`.
  - Local: the containers of area B.
- **Check:** A find-or-insert API that forces a separate lookup call, or returns without telling the caller the entry is new, is a violation. Code between the insert and the caller's initialisation does nothing that can throw.
- **Applies when:** keyed containers where callers commonly upsert.
- **Don't apply when:** entries are immutable values built before insertion.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-API-007: Write SQL-callable C functions as `Datum name(PG_FUNCTION_ARGS)`, reading arguments only through `PG_GETARG_xxx` (after `PG_ARGISNULL` in non-strict functions) and returning only through `PG_RETURN_xxx`; where a function is called repeatedly, resolve it once into an `FmgrInfo` and call it through `FunctionCallN`.

- **Rationale:** The calling convention hides the `FunctionCallInfo` layout and Datum conversions, and a GETARG on a null argument reads garbage. Lookup costs a catalog access, so it is paid once per query, not once per call.
- **Evidence:**
  - `src/backend/utils/fmgr/README:140-147` "The definition of an fmgr-callable function will always look like `Datum function_name(PG_FUNCTION_ARGS)`".
  - `src/include/fmgr.h:193` `#define PG_FUNCTION_ARGS FunctionCallInfo fcinfo`; `:205-208` "it must check for null arguments using this macro. Do not try to GETARG a null argument!"; `:425-427` `PG_FUNCTION_INFO_V1` declares the function `PGDLLEXPORT`.
  - `src/backend/utils/misc/guc_funcs.c:359-387` `set_config_by_name(PG_FUNCTION_ARGS)` tests `PG_ARGISNULL(n)` before each `PG_GETARG_*`.
  - `src/backend/storage/ipc/shmem.c:1149` `pg_get_shmem_allocations(PG_FUNCTION_ARGS)`; `src/backend/utils/mmgr/portalmem.c:1199` `pg_cursor(PG_FUNCTION_ARGS)`.
  - `src/test/modules/test_shm_mq/test.c:45-52` `test_shm_mq(PG_FUNCTION_ARGS)` reads every argument with `PG_GETARG_*`.
  - `src/backend/utils/fmgr/README:13-18` "the lookup overhead should be paid once per query, not once per tuple"; `src/include/fmgr.h:652-657` "If the same function is to be invoked repeatedly, do the fmgr_info() once and then use FunctionCallN()"; `src/backend/utils/fmgr/fmgr.c:1750-1752` the by-OID I/O helpers "are only to be used in seldom-executed code paths. They are not only slow but leak memory"; `src/backend/utils/cache/catcache.c:1222` the catalog cache resolves its equality functions once with `fmgr_info_cxt`.
  - Exception: set-returning functions read `fcinfo->resultinfo` directly (`src/backend/storage/ipc/shmem.c:1152`); the GETARG rule covers arguments only.
  - Areas reached: A, C, D, E, G (the FmgrInfo-reuse clause is exercised in C, where fmgr calls are made).
- **Check:** fmgr-callable functions have exactly the `(PG_FUNCTION_ARGS)` parameter list, no direct `fcinfo->args[n]` reads, and each non-strict function tests `PG_ARGISNULL(n)` before `PG_GETARG_*(n)`. No `OidFunctionCallN`, `OidInputFunctionCall` or `OidOutputFunctionCall` inside a loop; the `FmgrInfo` is set up outside it.
- **Applies when:** writing any function reachable through fmgr (catalog entries, extension functions), or calling a catalog-identified function more than once.
- **Don't apply when:** internal C helpers called directly; a one-off call in DDL or start-up code.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-API-008: Give operations that can fail on bad input, and code that runs both where throwing is right and where it is wrong, a way for the caller to choose: a soft-error context (`Node *escontext` with `errsave`/`ereturn`) or an `elevel` argument that reports at that level and returns a failure value when it is below ERROR.

- **Rationale:** The same code runs at postmaster start (an error must be logged, not thrown), while reloading the config file (one bad line must not abort the reload), during abort (a further error helps nobody) and under SET (ERROR is right). Passing the level or an error context lets the caller decide, with one implementation for both modes.
- **Evidence:**
  - `src/include/utils/elog.h:278`, `:294` `errsave` and `ereturn` macros; `src/backend/utils/error/elog.c:657` `errsave_start`.
  - `src/backend/utils/fmgr/README:292-310` with a non-`ErrorSaveContext` context "errsave behaves precisely as ereport(ERROR)"; otherwise the error is stored, control returns and "The function should then return a dummy value".
  - `src/include/fmgr.h:757-760` `InputFunctionCallSafe(..., Node *escontext, Datum *result)` returns bool; `src/backend/utils/fmgr/fmgr.c:1585-1611` returns false when `SOFT_ERROR_OCCURRED(escontext)`.
  - `src/backend/utils/misc/guc.c:630-637` guc_malloc family: "any OOM issue is reported at the specified elevel. (Thus, control returns only if that's less than ERROR.)"; `src/backend/tcop/backend_startup.c:1175-1177` a check hook calls `guc_malloc(LOG, ...)` and returns false on NULL.
  - `src/backend/utils/misc/guc.c:3223-3237` `set_config_option`'s elevel and +1/0/-1 return; `:3323-3339` it picks DEBUG3/LOG for the config file, WARNING for per-database settings, ERROR otherwise.
  - `src/backend/postmaster/bgworker.c:643-645` "Complain ... using error level elevel. Return true if it looks ok, false if not (unless elevel >= ERROR ...)"; called with `LOG` at `:995` (postmaster) and `ERROR` at `:1078` (backend).
  - `src/backend/storage/ipc/dsm_impl.c:151-156` "elevel: Level at which to log errors ... When false is returned, a message should first be logged at the specified elevel"; `src/backend/storage/ipc/dsm.c:850-851` detach during cleanup passes `WARNING`, `:224-226` control-segment creation passes `ERROR`.
  - Areas reached: A, C, D, E.
- **Check:** A function shared between no-throw and may-throw contexts takes an `elevel` or `escontext` and returns a status; callers in no-throw contexts pass LOG/WARNING (or a context) and test the result. A `*Safe` function returns false exactly when a soft error was saved and still throws for internal errors. Violation: a helper that always throws, called from the postmaster, a reload path or abort cleanup.
- **Applies when:** the same validation, allocation or resource operation runs both where errors abort an operation and where they must only be logged or reported softly.
- **Don't apply when:** every caller wants the same behaviour; failures that indicate bugs or resource exhaustion stay hard errors.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-API-009: Give lookup functions that may legitimately find nothing a `bool missing_ok`, raise "cache lookup failed" only when it is false, and otherwise return `InvalidOid` or NULL.

- **Rationale:** One function serves both callers that know the object exists (absence is a bug) and callers probing for it, without duplicating the lookup.
- **Evidence:**
  - `src/backend/utils/cache/lsyscache.c:1051-1070` `get_attname(..., bool missing_ok)`: on a miss, `if (!missing_ok) elog(ERROR, "cache lookup failed for attribute ...")`, then `return NULL`.
  - `src/include/utils/lsyscache.h:98`, `:105`, `:112`, `:119`, `:214-217` eight lookup signatures end in `bool missing_ok`.
  - `src/backend/utils/misc/guc.c:4246` the configuration lookup returns NULL "if missing_ok is true" (there the flag is not the last parameter).
  - Local: the catalog lookup wrappers of area C, with the same flag in E.
- **Check:** Each `missing_ok` function's not-found path is `if (!missing_ok) elog(ERROR, ...)` followed by a sentinel return; in the lsyscache wrappers `missing_ok` is the last parameter.
- **Applies when:** a name- or ID-to-object lookup is used both for validation and for probing.
- **Don't apply when:** the object must exist by construction (just error out), or absence is the normal result (return the sentinel with no flag).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-API-010: State the ownership of every returned or passed pointer in the function's header comment ("palloc'd", "must NOT be modified", "must NOT be freed", "caller should eventually ..."), make the shallow form the default and name the recursive form, and initialise out-parameters so they are defined on failure.

- **Rationale:** Cache entries, palloc'd copies and refcounted handles look identical at the C type level; with manual memory management an ownership mistake is a leak or a double free, so the contract goes where the reader looks.
- **Evidence:**
  - `src/backend/utils/cache/syscache.c:198-206` "The tuple is the 'cache' copy and must NOT be modified! ... call ReleaseSysCache() ... CAUTION: The tuple that is returned must NOT be freed by the caller!"; `src/backend/utils/cache/relcache.c:2141-2143` "relation ref count is incremented ... Caller should eventually decrement count"; `src/backend/utils/fmgr/dfmgr.c:463` "The result will always be freshly palloc'd."; `src/backend/utils/fmgr/funcapi.c:1374` "Other results are palloc'd".
  - Out-parameters defined on failure: `src/backend/utils/cache/lsyscache.c:266-269` "ensure outputs are initialized on failure"; `src/backend/utils/fmgr/funcapi.c:2026-2028`.
  - `src/backend/nodes/value.c:31-35` "Caller is responsible for passing a palloc'd string"; `src/backend/nodes/list.c:1537-1543` `list_free` leaves the pointed-to objects "NOT free'd", `:1551-1556` `list_free_deep` frees them and needs each to be "a pointer to a palloc()'d region"; `src/backend/lib/rbtree.c:685-692` caller frees subsidiary data before `rbt_delete`; `src/common/psprintf.c:34-36` "Caller is responsible to free the buffer"; `src/backend/lib/pairingheap.c:74` "The nodes in the heap are not freed!"; `src/include/lib/stringinfo.h:98-108` how to destroy each kind of StringInfo.
  - `src/backend/storage/lmgr/lock.c:3096` "The result array is palloc'd and is terminated with an invalid VXID".
  - `src/backend/utils/misc/guc.c:5336` "Return value is palloc'd (but *varname isn't)"; `src/backend/utils/misc/guc_funcs.c:164` "The result is palloc'd."
  - Areas reached: B, C, D, E.
- **Check:** Each exported function that returns a pointer, takes ownership of one, or fills out-parameters has a header comment saying who owns and frees what. Where both shallow and recursive freeing are offered, the recursive form is the named variant (`_deep`). Out-parameters are assigned before the first early return.
- **Applies when:** the language has manual or region-based memory management, or returns references into caches.
- **Don't apply when:** functions return only by-value results, or a garbage collector handles lifetimes.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PG-API-011: Pair every `SearchSysCacheN` hit with `ReleaseSysCache` on every exit path, copying out any field still needed first, and use `SearchSysCacheCopyN` when the tuple must be kept or modified.

- **Rationale:** Cache tuples are reference-counted and tracked by the resource owner; an unreleased reference pins the entry until transaction end and produces leak warnings.
- **Evidence:**
  - `src/backend/utils/cache/syscache.c:201-204` "When the caller is done using the tuple, call ReleaseSysCache() ... If this is not done, the tuple will remain locked in cache until end of transaction"; `:366-371` `SearchSysCacheCopy` returns a modifiable copy the caller frees with `heap_freetuple`.
  - `src/backend/utils/fmgr/fmgr.c:214` release before an early return; `src/backend/utils/fmgr/funcapi.c:483`, `:536` release before each return.
  - `src/backend/utils/cache/lsyscache.c:1062-1063` `pstrdup(NameStr(...))` then `ReleaseSysCache`.
  - Count: `src/backend/utils/cache/lsyscache.c` has 94 `SearchSysCacheN(` calls and 98 `ReleaseSysCache(` calls.
  - Local: catalog access is area C.
- **Check:** For each `SearchSysCache*` in a function, every return path after a valid tuple passes through `ReleaseSysCache`; no pointer into the tuple (such as `NameStr(form->x)`) is used after release without a copy.
- **Applies when:** reading catalog rows through the syscache.
- **Don't apply when:** the tuple came from `SearchSysCacheCopy*` (free it with `heap_freetuple`).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-API-012: Expose an extension hook as a `<name>_hook_type` function-pointer typedef plus an `extern PGDLLIMPORT` global `<name>_hook` defined as NULL, and call it only after testing it for NULL.

- **Rationale:** One uniform shape lets loadable modules chain hooks (save the previous value, install their own) without the core knowing about them, and the NULL test makes an absent hook free.
- **Evidence:**
  - `src/include/fmgr.h:854-860` `needs_fmgr_hook_type`, `fmgr_hook_type`, `extern PGDLLIMPORT ... fmgr_hook`; `src/backend/utils/fmgr/fmgr.c:41-42` both `= NULL`.
  - `src/include/utils/lsyscache.h:66-67` `get_attavgwidth_hook_type`; `src/backend/utils/cache/lsyscache.c:55` `= NULL`; `:3477-3479` `if (get_attavgwidth_hook) { stawidth = (*get_attavgwidth_hook) (relid, attnum); ...`.
  - `src/include/utils/elog.h:484-485` `emit_log_hook_type`, `extern PGDLLIMPORT emit_log_hook_type emit_log_hook;`; `src/backend/utils/error/elog.c:111` `= NULL`; `:1926-1927` `if (edata->output_to_server && emit_log_hook) (*emit_log_hook) (edata);`.
  - `src/include/storage/ipc.h:22`, `:78` `shmem_startup_hook_type`, `extern PGDLLIMPORT ... shmem_startup_hook`; `src/backend/storage/ipc/ipci.c:31` `= NULL`; `:110-111` `if (shmem_startup_hook) shmem_startup_hook();`.
  - `src/include/miscadmin.h:540-541` `shmem_request_hook_type`; `src/backend/utils/init/miscinit.c:1790` `= NULL`; `:1883-1884` tested before the call.
  - Areas reached: A, C, D, E.
- **Check:** New hooks have the `_hook_type` typedef, a `PGDLLIMPORT` extern, a NULL definition, and every call site is guarded by a NULL test.
- **Applies when:** adding a point where extensions may override or observe core behaviour.
- **Don't apply when:** internal callbacks that have a registration API with a context argument (PG-API-003).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PG-API-013: Report "would have to wait" as an ordinary return value — a bool from `Conditional*`, a `*_NOT_AVAIL` or `*_WOULD_BLOCK` result when the caller passed `dontWait`/`nowait` — never as an error, and keep any partial progress so the caller can simply call again.

- **Rationale:** Not getting a lock or queue space is an expected outcome callers branch on; making it an error would force error-recovery machinery onto a normal path.
- **Evidence:**
  - `src/include/storage/lock.h:330-336` `LockAcquireResult` with `LOCKACQUIRE_NOT_AVAIL /* lock not available, and dontWait=true */`.
  - `src/backend/storage/lmgr/lock.c:1079-1085` running out of shared lock space is an ERROR only when `reportMemoryError` is set; otherwise it returns `LOCKACQUIRE_NOT_AVAIL`.
  - `src/include/storage/shm_mq.h:38-43` `SHM_MQ_WOULD_BLOCK /* Not completed; retry later. */`; `src/backend/storage/ipc/shm_mq.c:119-123` callers "are expected to retry the call at a later time with the same argument; we need to retain enough state to pick up where we left off".
  - `src/backend/storage/lmgr/lwlock.c:1321` `bool LWLockConditionalAcquire`; `src/backend/storage/lmgr/lmgr.c:151` `bool ConditionalLockRelationOid`.
  - Local: the lock and queue primitives of area D.
- **Check:** A non-blocking mode of a call never ends in `ereport(ERROR)` for the busy case; callers test the return value. A retry after `WOULD_BLOCK` with the same arguments is valid.
- **Applies when:** an operation may block on another party (lock, queue, I/O).
- **Don't apply when:** failure to proceed means a real fault.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-API-014: Split each configuration hook into a check step that may fail, has no side effects and computes derived state into `extra`, and an assign step that cannot fail and only installs it.

- **Rationale:** Assign hooks run during transaction rollback and config reload, where failure would leave settings half-applied. All fallible work (parsing, lookups, allocation) goes in the check hook, whose result travels in an `extra` struct to an assign hook that only copies. Check hooks are also called just to validate, so they must not act as if the assignment will happen.
- **Evidence:**
  - `src/backend/utils/misc/README:72-75` "check hooks are sometimes called just to validate a value ... the check hook must *not* take any action based on the assumption that an assignment will occur."
  - `src/backend/utils/misc/README:87-92` "assign_hooks should never fail ... try to do anything that could conceivably fail in a check_hook instead, and pass along the results in an \"extra\" struct".
  - `src/include/utils/guc.h:183-187` check hooks return `bool` and take `void **extra`; `:189-190` assign hooks return `void` and take `void *extra`.
  - `src/backend/tcop/backend_startup.c:1143` `check_log_connections` parses and stores flags in `*extra`; `:1187-1190` `assign_log_connections` is the single line `log_connections = *((int *) extra);`.
  - `src/backend/utils/error/elog.c:2700` `check_log_destination` builds `*extra`; `:2764-2767` `assign_log_destination` is `Log_destination = *((int *) extra);`; `:2691-2694` the same for backtrace_functions.
  - Local: areas E and A only.
- **Check:** Assign hooks contain no calls that can error (allocation, lookups, parsing). Violation: parsing or `palloc` in an assign hook, or a check hook that changes global state.
- **Applies when:** settings can be changed at runtime and rolled back.
- **Don't apply when:** settings are fixed at start-up and never rolled back.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-API-015: Make command-line switches and connection options aliases for setting configuration parameters, each tagged with its source.

- **Rationale:** One mechanism for every way a setting can arrive: switches add no state of their own, so SHOW, permissions and source priority apply uniformly.
- **Evidence:**
  - `src/backend/postmaster/postmaster.c:606-607` `case 'B': SetConfigOption("shared_buffers", optctx.optarg, PGC_POSTMASTER, PGC_S_ARGV);` and the cases through `:763`.
  - `src/backend/postmaster/postmaster.c:653` `-c name=value` and `--name=value` go to `SetConfigOption(name, value, PGC_POSTMASTER, PGC_S_ARGV)`.
  - `src/backend/tcop/postgres.c:3879`, `:3923-3924` `process_postgres_switches` does the same with the context and source passed in.
  - `src/backend/utils/init/postinit.c:1309-1325` startup-packet settings "are handled exactly like command-line variables": `SetConfigOption(name, value, gucctx, PGC_S_CLIENT)`.
  - Exceptions: switches that are not settings write their own variable — `src/backend/postmaster/postmaster.c:659-660` `-D` sets `userDoption`; `src/backend/tcop/postgres.c:3926-3929` `-b` sets `IsBinaryUpgrade`.
  - Local: area E.
- **Check:** Each option in the parsing code either sets a configuration parameter through the one setter with a source, or is a non-setting special (`-D`, `-b`, `-C`). Violation: a switch that writes a private global the configuration system cannot see when an equivalent parameter exists.
- **Applies when:** a program has both a configuration system and command-line flags.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-API-016: Wrap any library call whose behaviour varies between platforms or standards in a project function that pins one documented behaviour, state that behaviour in the wrapper's header comment, and call only the wrapper.

- **Rationale:** `signal()` restart and reset rules, `strerror_r`'s two APIs, the return value of `snprintf` and `strsignal` returning NULL all vary. One wrapper per call turns those differences into a single fact callers can depend on.
- **Evidence:**
  - `src/port/pqsignal.c:20-27` "it remains implementation-defined ... whether the handler is reset ... Therefore we take POSIX's advice and call sigaction() so we can provide explicit sa_flags"; `:180-201` sets `SA_RESTART` and `SA_NOCLDSTOP` explicitly.
  - `src/include/port.h:276-279` and `src/port/strerror.c:79-106` `pg_strerror_r` follows the GNU API whichever one the platform has; `src/port/strerror.c:60-74` an empty or `?` result falls back to the errno symbol, then "operating system error %d".
  - `src/port/snprintf.c:74-92` "This implementation now follows the C99 standard", with the return value spelled out; `src/include/port.h:260-267` `snprintf`, `sprintf`, `printf` are redefined to the `pg_` versions for all callers.
  - `src/port/pgstrsignal.c:30-31` "This version guarantees to return a non-NULL pointer".
  - Search over the in-scope backend directories and `src/common`: no direct `signal(`/`sigaction(` calls, against 111 `pqsignal(` calls in 16 files, including `src/backend/storage/ipc/waiteventset.c`, `src/backend/storage/ipc/pmsignal.c`, `src/backend/postmaster/postmaster.c`, `src/backend/tcop/postgres.c`, `src/backend/utils/misc/timeout.c`. The only raw `sleep(` is `src/backend/utils/error/assert.c:62` (a deliberate debugging hang).
  - Areas reached: F (the wrappers), D and E (callers using only the wrapper).
- **Check:** Search for direct calls to known-variable functions (`signal`, `sigaction`, `strerror_r`, `usleep`). In backend code there should be none outside the wrapper.
- **Applies when:** code must behave the same on several operating systems or C libraries.
- **Don't apply when:** the platform is fixed and its behaviour is documented and stable.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-API-017: Keep a removed or obsolete public symbol defined, with a comment saying it is kept for external code, rather than breaking extensions built against older versions.

- **Rationale:** Loadable modules compile against these headers and may test or call these symbols. Keeping macros, no-op functions, tables and declarations lets old extension code build and load.
- **Evidence:**
  - `src/include/c.h:685-689` `HAVE_INT64_TIMESTAMP` "keep this symbol defined for the benefit of external code that might test it"; `:722-726` `FLOAT8PASSBYVAL true` "to avoid breaking extension code"; `:987-996` `ExceptionalCondition` "is compiled into the backend whether or not USE_ASSERT_CHECKING is defined, so as to support use of extensions".
  - `src/include/postgres.h:72-76` `SIZEOF_DATUM 8` "now vestigial, but we continue to define it so as not to unnecessarily break extension code"; `src/include/pg_config_manual.h:86-92` `USE_FLOAT8_BYVAL` the same.
  - `src/include/port.h:197-202` `USE_REPL_SNPRINTF` "in case any extensions are looking at it"; `:532-536` `pg_backend_random` alias.
  - `src/port/pg_strong_random.c:33-36` `pg_strong_random_init` is a no-op "kept to maintain backwards compatibility with extensions"; `src/port/pg_bitutils.c:23-25` tables provided "so that extensions possibly compiled with a different compiler can use it".
  - `src/include/fmgr.h:299`, `:308` functions "implemented in heaptuple.c, but declared here, for backward compat".
  - `src/include/storage/latch.h:107` `#include "utils/wait_classes.h" /* for backward compatibility */`; `src/backend/storage/ipc/shmem.c:1110-1111` `ShmemInitStruct` "is a legacy interface, kept for backwards compatibility with extensions".
  - `src/backend/utils/misc/guc_tables.c:559-563` obsolete settings that "exist solely for backward compatibility".
  - Areas reached: C, D, E, F.
- **Check:** When a diff deletes a macro, type, function, include or setting from a public header or the settings table, check whether extensions could use it. If they could, the practice is to keep it defined (even as a constant, alias or no-op) with a comment saying why.
- **Applies when:** third-party code compiles against your headers (plugins, extensions, SDKs).
- **Don't apply when:** all consumers are in-tree and change in step with you.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PG-API-018: Size path buffers as exactly `MAXPGPATH` bytes (or a sum or multiple of it), and have path helpers that write into a caller's buffer say so in their comment instead of taking a size parameter.

- **Rationale:** One project-wide constant replaces the clash between `MAXPATHLEN`, `MAX_PATH` and `PATH_MAX`, and lets helpers use `strlcpy(..., MAXPGPATH)` without a length argument.
- **Evidence:**
  - `src/include/pg_config_manual.h:96-105` `MAXPGPATH 1024`, "We'd use a standard system header symbol for this, if there weren't so many to choose from".
  - `src/port/path.c:281` "ret_path is the output area (must be of size MAXPGPATH)"; `:735` the same for `make_relative_path`; `:290`, `:1034`, `:1047` `strlcpy(ret_path, ..., MAXPGPATH)`.
  - `src/backend/utils/init/miscinit.c:1476` `char lockfile[MAXPGPATH];`; `src/backend/utils/init/globals.c:81-87` the process-wide path globals are `char ...[MAXPGPATH]`.
  - `src/backend/utils/cache/relcache.c:6264`, `:6688-6689`, `:7005`, `:7037` init-file path buffers sized `MAXPGPATH`, `MAXPGPATH + sizeof(...)`, `MAXPGPATH * 2`; `src/backend/storage/ipc/dsm.c:343` `char buf[MAXPGPATH + sizeof(PG_DYNSHMEM_DIR)]`.
  - Search over the in-scope files (excluding Windows-only `src/port/win32*`): `MAXPGPATH` appears 48 times in 10 files; `PATH_MAX` and `MAXPATHLEN` do not appear outside Windows code.
  - Exception: names built from a constant directory and a number use a small literal buffer — `src/backend/storage/ipc/dsm_impl.c:797-802` `char name[64]` for `PG_DYNSHMEM_DIR "/" ... "%u"`.
  - Areas reached: C, D, E, F.
- **Check:** Buffers that hold an arbitrary path are declared from `MAXPGPATH`, and path helpers are documented as requiring that size. An arbitrary-path buffer sized with `PATH_MAX` or a literal is a violation; fixed-format names of known short length are not.
- **Applies when:** a C project passes many fixed-size path buffers between helpers.
- **Don't apply when:** paths are dynamically sized strings (most higher-level languages).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## ERR: Error handling

### PG-ERR-001: Report every error, warning and log message through `ereport`/`elog` with a severity level; at ERROR and above the call does not return, so callers check no return code for it.

- **Rationale:** One reporting path gives consistent formatting, routing and recovery. Because ERROR and above leave by a non-local jump to the recovery point, call sites carry no error plumbing, and the compiler is told the call does not return.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:99-104`: server messages "should be created using ereport, or its older cousin elog"; `:167-171`: at ERROR or higher, ereport "does not return to the caller".
  - `src/include/utils/elog.h:144-153`: `ereport_domain` ends in `pg_unreachable()` when the constant level is `>= ERROR`.
  - `src/backend/utils/mmgr/mcxt.c:1203-1213`: out of memory raised by `ereport(ERROR, ...)` unless the caller passed `MCXT_ALLOC_NO_OOM`.
  - `src/backend/utils/hash/dynahash.c:1024-1031`: a failed insert raises "out of memory" and never returns NULL to a `HASH_ENTER` caller.
  - `src/backend/utils/fmgr/fmgr.c:2123-2127`: a bad function OID raises `ereport(ERROR)`; the next line uses the tuple without a status check.
  - `src/backend/storage/lmgr/lock.c:897-901`: a forbidden lock mode during recovery raises `ereport(ERROR, ...)` in line.
  - `src/backend/utils/init/miscinit.c:1232-1235`: lock-file creation failure raises `ereport(FATAL, ...)`.
  - `src/backend/utils/resowner/resowner.c:395`: a below-ERROR report (`elog(WARNING, ...)`) returns and the loop continues.
  - Search over the 144 in-scope `.c` files: 459 `elog(ERROR|FATAL|PANIC` and 314 `ereport(ERROR|FATAL|PANIC` sites.
  - Areas reached: A, B, C, D, E (G states it in sources.sgml).
- **Check:** Failures in server code are raised with `ereport`/`elog`, not returned as status codes that callers must test, and not printed with `fprintf`/`syslog`. Code after an `elog(ERROR)` that assumes it might continue (for example using a NULL result) is a violation. The exceptions are the bottom layer that runs before error handling exists (PG-ERR-009), port-layer functions (PG-ERR-021), and soft-error input paths (PG-API-008).
- **Applies when:** a codebase has one central reporting facility and a recovery point that unwinds the failed operation.
- **Don't apply when:** there is no non-local unwinding, so every failure must be returned to the caller.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-ERR-002: Raise anything a user or administrator can cause with `ereport`, an `errcode(...)` and a translatable `errmsg`; use `elog` (or `errmsg_internal`) only for "cannot happen" conditions.

- **Rationale:** Clients act on the SQLSTATE and users read translated text, so user-reachable errors need both. `elog` is exactly `ereport` with `errmsg_internal`: untranslated and with the default internal-error SQLSTATE, which suits bug reports and keeps translators' work on messages users can trigger.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:179-188`: think before omitting `errcode()`, because the default is `ERRCODE_INTERNAL_ERROR`; `:215-219`: `errmsg_internal` "should be used for cannot happen cases"; `:426-432`: `elog` "should be used only for internal errors and low-level debug logging".
  - `src/backend/utils/error/elog.c:1344-1350`: the same rule in the `errmsg_internal` header.
  - `src/backend/utils/mmgr/aset.c:497-501` `ereport(ERROR, errcode(ERRCODE_OUT_OF_MEMORY), errmsg, errdetail)` vs `src/backend/utils/mmgr/slab.c:894` `elog(ERROR, "slab allocator does not support realloc()")`.
  - `src/backend/nodes/makefuncs.c:152-155` `ERRCODE_WRONG_OBJECT_TYPE` for a user-visible condition vs `src/backend/nodes/copyfuncs.c:205-207` `elog(ERROR, "unrecognized node type: %d")`.
  - `src/backend/utils/fmgr/fmgr.c:2119-2136`: the user-supplied function OID gets `ereport(ERRCODE_UNDEFINED_FUNCTION)`; the language lookup derived from it two statements later uses `elog`.
  - `src/backend/storage/lmgr/lwlock.c:552` `elog(ERROR, "requested tranche is not registered")` vs `:566-576` `ereport` with `ERRCODE_INVALID_NAME`/`ERRCODE_NAME_TOO_LONG` and an errdetail for a caller-supplied name.
  - `src/test/modules/test_shm_mq/setup.c:105-109`: an invalid SQL argument gets `ERRCODE_INVALID_PARAMETER_VALUE`.
  - Where `elog(ERROR)` ends a `switch` default in a value-returning function, a dummy result follows with a "keep compiler quiet" comment: `copyfuncs.c:205-207`, `src/backend/utils/hash/dynahash.c:1052-1054`, `lwlock.c:552-555`.
  - Areas reached: A, B, C, D, G (stated in sources.sgml; G's own test module follows it).
- **Check:** For each `elog(ERROR|FATAL)`, ask whether ordinary user input or configuration can reach it; if so it should be an `ereport` with a specific errcode. An `ereport` at ERROR without `errcode()` in user-reachable code should be one where the internal-error default really fits. An `elog(ERROR)` at the end of a value-returning function is followed by a dummy return.
- **Applies when:** errors reach clients that need stable error codes, and messages are translated.
- **Don't apply when:** internal tools with no translation and no machine-readable codes, where the split adds nothing.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-ERR-003: Write messages to the style guide: a lowercase primary message with no final period, details and hints as capitalised full sentences ending in a period, names in double quotes, and fixed wordings ("could not" for a failed attempt, "cannot" for the impossible, "unrecognized <thing>: <value>" in switch defaults).

- **Rationale:** Clients embed the primary message in their own sentences and show detail and hint separately, so consistent punctuation matters. Quotes mark where a plugged-in name starts and ends. The tense tells the user whether retrying can help, and naming the rejected value makes "cannot happen" reports diagnosable.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:566-577`: primary messages not capitalised and not ending in a period; detail and hint complete sentences ending in a period; `:536-540`: quote file names, identifiers and setting names; `:632-660`: "could not open file" (past, may succeed later) vs "cannot open file" (permanent); `:737-758`: no function names in the text; `:769-805`: avoid "unable", "bad", "illegal", "unknown" ("unrecognized node type: 42"); `:833-837`: no contractions.
  - `src/backend/utils/mmgr/mcxt.c:1209-1211`: `errmsg("out of memory")` with `errdetail("Failed on request of size %zu in memory context \"%s\".")`.
  - `src/backend/storage/lmgr/lock.c:1083`: `errhint("You might need to increase \"%s\".", "max_locks_per_transaction")`, the setting name quoted and passed as an argument.
  - `src/backend/utils/init/miscinit.c:1234`, `:1248`: "could not create/open lock file \"%s\": %m".
  - `src/common/stringinfo.c:362-363`: lowercase errmsg with a capitalised, period-ended errdetail.
  - `src/backend/lib/rbtree.c:818`, `src/backend/utils/hash/dynahash.c:1052`, `src/backend/nodes/read.c:505`: "unrecognized ...: %d" naming the value.
  - Search over in-scope `.c` files of A-E and G: 466 `errmsg("` calls, none ending in a period; the 18 that begin with a capital start with an acronym, SQL keyword, function name or "PID" (for example `postmaster.c:854` "WAL archival ...", `guc_funcs.c:236` "SET %s ..."). 119 `errdetail`/`errhint("` calls; one starts lowercase (`tcop/postgres.c:2520`, a "prepare: %s" log detail). 43 `elog(ERROR, "unrecognized` against 3 `elog(ERROR, "unknown` (`launch_backend.c:610`, `relcache.c:5396`, `:5618`); one "unable to" (`bgworker.c:739`).
  - Areas reached: G (stated), with A, B, D, E following it.
- **Check:** Grep `errmsg("` for a trailing period or a leading capital that is not an acronym or identifier; grep `errdetail(`/`errhint(` for a lowercase start or missing final period; grep messages for unquoted `%s` names, "unable", "unknown", "can't", and switch defaults that do not report the value.
- **Applies when:** messages are read by users through several clients and are translated.
- **Don't apply when:** developer-only logs in one language and one tool.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-ERR-004: Report a failed system call with `%m` and an `errcode_for_*_access()` helper, never `strerror(errno)` in the arguments, and save `errno` before any cleanup call that runs between the failure and the report, restoring it just before.

- **Rationale:** `%m` formats the errno captured when the report starts, so evaluating the other arguments cannot change it; the errcode helper maps that saved errno to a SQLSTATE in one place. Cleanup calls such as `close` or `free` overwrite errno, so it is saved around them, and signal handlers save it so they do not corrupt the code they interrupt.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:193-208`: `%m` uses errno as of the ereport call, "do not" write `strerror(errno)` in errmsg's parameters; `:362-368`: `errcode_for_file_access` is "usually ... used in combination with %m".
  - `src/backend/utils/error/elog.c:797-798`: "Save errno immediately to ensure error parameter eval can't change it"; `src/include/utils/elog.h:83-98`: `pg_prevent_errno_in_scope()` makes any use of `errno` inside an `ereport` fail to compile on Linux.
  - `src/backend/utils/error/jsonlog.c:73`, `:86`: saves errno on entry and restores it before each format attempt so `%m` stays right.
  - `src/backend/storage/ipc/dsm_impl.c:280-292`: "Back out what's already been done": save errno, `close`, `ReleaseExternalFD`, restore errno, then `ereport(... "%m")`; `:403-406` restores it around `sigprocmask`.
  - `src/backend/storage/lmgr/proc.c:1953`, `:1966`: `CheckDeadLockAlert`, run from a signal handler, saves and restores errno; `src/backend/storage/ipc/latch.c:281-283` tells signal-handler callers to do the same.
  - `src/backend/utils/init/miscinit.c:1232-1235`: `errcode_for_file_access()` with "could not create lock file \"%s\": %m".
  - `src/port/pqsignal.c:91`, `:101`, `:145`: the common signal wrapper saves and restores errno; `src/port/path.c:863-866`: `save_errno = errno; free(buf); errno = save_errno;`; `src/port/pgmkdirp.c:128-136` "Don't let stat replace mkdir's errno"; `src/port/snprintf.c:69-70`: `%m` uses errno "at the start of the call".
  - `src/test/regress/pg_regress.c:352-357`: the test driver saves errno before writing TAP output "in case it contains %m placeholders".
  - Search over the in-scope backend files of A-E and G: 156 uses of `%m`; `strerror` appears only at `postmaster.c:3682` (formats a saved `errnum` into a raw packet for a client when no backend reporting is available) and `backend_startup.c:226` (`gai_strerror`, not errno).
  - Areas reached: A, D, E, F, G.
- **Check:** No `strerror(errno)` in a message argument list; system-call failures use `%m` and `errcode_for_file_access()`/`errcode_for_socket_access()`. Between a failing call and the report, any call that may change errno is bracketed by `save_errno = errno; ... errno = save_errno;`. Every signal handler, or the wrapper it is installed through, preserves errno.
- **Applies when:** errors are carried in errno and formatted by a layer that runs after cleanup.
- **Don't apply when:** the platform error is not errno, or errors are returned as values or exceptions.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-ERR-005: Keep code that must not fail (abort and commit paths, cleanup, wakeups, object creation that hands off ownership) free of error calls, and do everything fallible, including allocation and catalog lookups, before the change starts.

- **Rationale:** Errors unwind with `longjmp`. A throw halfway through a change leaves a structure that later code trusts in a broken state, leaks an object nothing yet records, or re-enters the recovery code that was running.
- **Evidence:**
  - `src/backend/utils/mmgr/mcxt.c:1148-1149`: `MemoryContextCreate` "can contain Assert but not elog/ereport"; `:681-682`: callers assume `MemoryContextSetParent` cannot fail; `src/backend/utils/mmgr/aset.c:504-507`: no code that can fail between the malloc and `MemoryContextCreate`.
  - `src/backend/utils/mmgr/portalmem.c:278-281`: `PortalDefineQuery` must not risk `elog(ERROR)` or it would leak the refcount being handed to it; `src/backend/utils/resowner/resowner.c:490-492`: "We assume we can't fail below this point".
  - `src/backend/utils/hash/dynahash.c:919-926`: the table is expanded before it is modified because palloc would throw; `:1042-1047`: "DO NOT insert any code that could possibly throw error here".
  - `src/backend/utils/cache/inval.c:1246-1253` and `:1260-1262`: invalidation work that can fail runs before the critical section (`Assert(CritSectionCount == 0)`), the rest inside it (`Assert(CritSectionCount > 0)`).
  - `src/backend/storage/ipc/dsm.c:805-808`: `dsm_detach` "should never fail" because it runs during abort, and passes `WARNING` to the unmap at `:850-851`; `src/backend/storage/ipc/procsignal.c:258-264`: "don't ERROR here. We're exiting anyway", reports at LOG; `src/backend/storage/ipc/latch.c:286-287` and `src/backend/storage/ipc/waiteventset.c:2016-2017`: called from critical sections and signal handlers, so no error.
  - `src/backend/utils/misc/README:90-95`: lookups go in the check hook "since the assign_hook may be executed during transaction rollback"; `:264-267`: shared string values mean commit/abort never allocates; `src/backend/utils/misc/guc.c:2139`: "we must not risk error here, else subtransaction start will be unhappy"; `src/backend/utils/init/miscinit.c:602-606`: the user-id save/restore routines "had better not ever throw any kind of error" because abort uses them.
  - Areas reached: A, B, C, D, E.
- **Check:** Functions documented as unable to fail, and functions reached from abort, exit, detach or signal handlers, contain no `elog`/`ereport` at ERROR, no `palloc`, and no catalog lookup; failures there are reported at LOG or WARNING. In a function that changes a structure, no call that can throw sits between the first change and the point where the invariants hold again.
- **Applies when:** errors unwind without destructors, and some paths (rollback, cleanup) must always complete.
- **Don't apply when:** changes are transactional or rolled back by scope-bound destructors.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-ERR-006: Reserve space in a resource tracker before acquiring the resource, then remember it, with no other remember call in between.

- **Rationale:** If the tracker has to grow and memory runs out, that must happen before the resource exists; otherwise the resource is held but untracked and leaks on error. The remember step is then infallible.
- **Evidence:**
  - `src/backend/utils/resowner/resowner.c:448-457`: "if we run out of memory, it's critical to do so *before* acquiring the resource", and no unrelated `ResourceOwnerRemember()` between; `:546-549`: Remember on a full array is `elog(ERROR, ... "array was full")` with the comment "forgot to call ResourceOwnerEnlarge?".
  - `src/backend/utils/cache/catcache.c:1496-1498`: `ResourceOwnerEnlarge`, bump refcount, `ResourceOwnerRememberCatCacheRef`; `src/backend/utils/cache/relcache.c:2236-2239`: the same for relation references.
  - `src/backend/storage/ipc/dsm.c:1213-1227`: enlarge, allocate and link the descriptor, then remember; `:945-947` when changing owner; `src/backend/storage/ipc/waiteventset.c:391-394` and `:422`: enlarge before the allocation, remember after.
  - `src/backend/storage/lmgr/lwlock.c:1180-1182`: the held-lock array is checked for room ("Ensure we will have room to remember the lock") before the lock is taken.
  - `src/test/modules/test_resowner/test_resowner_basic.c:91-92`: the test module follows the same pairing.
  - Exception: heavyweight locks use `ResourceOwnerRememberLock`, a fixed cache that stops recording when it overflows (`resowner.c:1069-1081`), so it needs no enlarge step.
  - Areas reached: A, C, D.
- **Check:** Every `ResourceOwnerRemember*` call is preceded in the same function by `ResourceOwnerEnlarge` before the acquiring call, with no other remember call between them.
- **Applies when:** resources are tracked in a growable structure and errors unwind non-locally.
- **Don't apply when:** the tracked item is plain context memory, or the tracker never needs to grow.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-ERR-007: Make cleanup unlink or forget an item before the destructive step, pop each cleanup callback before calling it, run callback lists in reverse order of registration, and prefer leaking to re-entering cleanup.

- **Rationale:** If a cleanup step throws, error recovery runs cleanup again; an item still linked would be freed twice or the same failing callback would run for ever. The stock phrase in the source is "Better a leak than a crash". LIFO order undoes setup in reverse.
- **Evidence:**
  - `src/backend/utils/mmgr/mcxt.c:536-540`: the context is delinked from its parent before deletion, "Better a leak than a crash"; `:641-650`: reset callbacks are popped before they are called.
  - `src/backend/utils/resowner/resowner.c:399-410`: the stored count is decremented before `ReleaseResource` "to avoid double-free crashes"; `:895-900`: the owner is delinked first.
  - `src/backend/utils/mmgr/portalmem.c:520-526`: the portal leaves the hash table first, "Better to leak a little memory than to get into an infinite error-recovery loop"; `:429-433`: the cleanup hook runs and is then cleared.
  - `src/backend/storage/ipc/ipc.c:207-215`: `while (--on_proc_exit_index >= 0)` so a callback that errors is not invoked again; `:249-251` and `:282-284` for the shmem-exit lists; `:395-410`: `cancel_before_shmem_exit` accepts only the latest entry ("strict LIFO order").
  - `src/backend/storage/ipc/dsm.c:813-835`: detach callbacks are popped "before invoking it, to avoid infinite error recursion".
  - Local: seen in memory contexts, resource owners and portals (A) and the exit and detach callback lists (D).
- **Check:** In any release, delete, reset or callback-running loop, the statement that removes the item or advances the index comes before the call that frees it or runs it.
- **Applies when:** cleanup may raise errors that re-enter the cleanup driver.
- **Don't apply when:** cleanup steps are guaranteed not to raise.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-008: Keep code reachable from error recovery free of recursion and unbounded stack use, and have memory-consistency checkers report at WARNING, never ERROR.

- **Rationale:** A "stack depth limit exceeded" error, or a checker ERROR, raised during abort re-enters the same cleanup and loops.
- **Evidence:**
  - `src/backend/utils/mmgr/mcxt.c:263-264`: descendants are walked without recursion because recursion "would be unpleasant in error cleanup code paths"; `:484-487`: "Do not use recursion here" during deletion.
  - `src/backend/utils/mmgr/aset.c:1702-1704`: "report errors as WARNING, *not* ERROR or FATAL. Otherwise you'll find yourself in an infinite loop"; the same note at `generation.c:1130`, `slab.c:1032`, `bump.c:762`.
  - `src/backend/utils/mmgr/portalmem.c:951-958`: at abort, an unrun user cleanup hook is skipped with a WARNING rather than called.
  - `src/backend/utils/error/elog.c:785-789`: exhausting the error stack goes straight to PANIC instead of recursing further.
  - Local: memory contexts, portals and the error stack (A).
- **Check:** Tree walks in reset, delete and release paths are loops; `*Check()` routines use `elog(WARNING)`.
- **Applies when:** code runs during abort or is called by the memory manager's own checks.
- **Don't apply when:** forward-path code protected by a stack-depth check.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-009: Make the lowest failure layer depend on almost nothing: assertion failures and errors raised before error handling exists write to stderr and abort or exit, bypassing `elog`.

- **Rationale:** If memory management or `elog` itself is broken, routing the report through them would hide the original failure.
- **Evidence:**
  - `src/backend/utils/error/assert.c:25-27`: "We intentionally do not go through elog() here"; `:36-40` `write_stderr("TRAP: failed Assert(...)")`; `:65` `abort()`.
  - `src/backend/utils/error/elog.c:424-428`: if `ErrorContext` is NULL, write to stderr and `exit(2)`.
  - `src/backend/utils/mmgr/mcxt.c:388-392`: creating ErrorContext is the last step of memory start-up "as elog.c assumes memory management works once ErrorContext is non-null".
  - Local: error reporting and memory start-up (A).
- **Check:** Assertion-failure and pre-initialisation failure paths call only `write_stderr`, `abort` or `exit`.
- **Applies when:** writing the reporter for failures of the reporting machinery itself.
- **Don't apply when:** everywhere else; use `ereport`.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-010: Inside a critical section every error becomes PANIC, so code there does not allocate; the allocators assert this, and only contexts marked for it are exempt.

- **Rationale:** A critical section protects state that cannot be rolled back; failing halfway must restart the cluster rather than leave it corrupt, so code inside must be unable to fail.
- **Evidence:**
  - `src/backend/utils/error/elog.c:372-376`: "If we are inside a critical section, all errors become PANIC errors".
  - `src/backend/utils/mmgr/mcxt.c:193-199`: "You should not do memory allocations within a critical section ... the allocation functions Assert that", `AssertNotInCriticalSection(context)`; `:1158-1159`: no context creation in a critical section; `:397`: `MemoryContextAllowInCriticalSection(ErrorContext, true)` is the exemption.
  - `src/backend/utils/cache/inval.c:1246-1253` and `:1260-1262`: invalidation splits its work around a critical section and asserts `CritSectionCount` on each side.
  - Local: error reporting and memory (A) and the invalidation hook (C); the code that opens critical sections is outside this scope.
- **Check:** No `palloc` or `ereport(ERROR)` between `START_CRIT_SECTION()` and `END_CRIT_SECTION()` unless into a context marked `allowInCritSection`.
- **Applies when:** any code bracketed by a critical section.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-ERR-011: Use `PG_TRY` only to undo process-local state that abort processing cannot know about; declare locals changed inside it `volatile`, and end each catch in `PG_RE_THROW()` or use `PG_FINALLY`.

- **Rationale:** `PG_TRY` is `sigsetjmp`/`siglongjmp`: without `volatile` the compiler may keep stale register copies. Memory, GUC settings, user IDs and tracked resources are already undone by (sub)transaction abort, and FATAL exits without running the catch block, so the catch only repairs local bookkeeping and passes the error on.
- **Evidence:**
  - `src/include/utils/elog.h:365-370`: FATAL is not caught, "do NOT put any cleanup of non-process-local resources into the error recovery section"; `:372-377`: locals modified in `PG_TRY` and used in `PG_CATCH` "must be declared volatile".
  - `src/backend/utils/mmgr/mcxt.c:1357-1386`: `PG_TRY`/`PG_FINALLY` resets an in-progress flag whatever happens.
  - `src/backend/utils/fmgr/fmgr.c:735-739`: "We don't need to restore GUC or userid settings on error ... The PG_TRY block is only needed to clean up the flinfo link"; `:761-767` catch restores it and re-throws; `:637` `*volatile fcache`.
  - `src/backend/utils/cache/catcache.c:2054-2075`: the catch undoes refcounts, restores the in-progress stack and calls `PG_RE_THROW()`; `:1767` `List *volatile ctlist`; `:2216-2225` `PG_FINALLY`.
  - `src/backend/storage/lmgr/lock.c:2010-2031`: essential cleanup belongs in `LockErrorCleanup` because FATAL skips the catch; the catch only resets the ps display and re-throws.
  - `src/backend/utils/misc/guc.c:6795-6825`: frees the already-allocated new value and re-throws; `:4515` `volatile int Tmpfd`.
  - Search over the in-scope `.c` files: 9 `PG_TRY` blocks in 7 files; every `PG_CATCH` ends in `PG_RE_THROW()` and the rest use `PG_FINALLY`.
  - Areas reached: A, C, D, E.
- **Check:** Each `PG_CATCH` body restores only process-local state and ends in `PG_RE_THROW()`; locals assigned inside `PG_TRY` and read in the catch or finally block are `volatile`. A catch that swallows the error, or releases a shared resource that FATAL would skip, is a violation.
- **Applies when:** code temporarily changes global or caller-visible state that abort does not reset.
- **Don't apply when:** the state is memory, a GUC, the user ID or a resource-owner-tracked resource; abort already handles those.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-ERR-012: Make allocating operations throw on out-of-memory by default, and offer an explicit no-OOM variant (a flag, a `_NULL` action or a `NoError` function) that returns NULL instead.

- **Rationale:** Most callers want the error and should not test for NULL. A few, such as the supervisor process or best-effort caches, must degrade quietly, and they ask for that by name.
- **Evidence:**
  - `src/backend/utils/mmgr/README:59-62`: palloc never returns NULL; `palloc_extended()` with `MCXT_ALLOC_NO_OOM` overrides that; `src/include/utils/palloc.h:65`: the flag; `src/backend/utils/mmgr/mcxt.c:1203-1213`: the error is raised only without the flag.
  - `src/include/utils/hsearch.h:106-112`: `HASH_ENTER` and `HASH_ENTER_NULL`; `src/backend/utils/hash/dynahash.c:877-879` documents the difference; `:302`: dynahash's own allocator asks for `MCXT_ALLOC_NO_OOM` so the caller's action decides.
  - `src/include/lib/dshash.h:96` `DSHASH_INSERT_NO_OOM`, `:109-110` the plain macro passes 0; `src/backend/lib/dshash.c:488-491` and `:501-505` assert the flag on each NULL path.
  - `src/backend/storage/ipc/shmem.c:807-820` `ShmemAlloc` raises "out of shared memory"; `:827-832` `ShmemAllocNoError` returns NULL.
  - `src/backend/utils/misc/guc.c:641-646`: `guc_malloc` uses the no-OOM flag and reports at the caller's level; `:933-940` uses `HASH_ENTER_NULL`.
  - Areas reached: A, B, D, E.
- **Check:** A NULL return from an allocating API happens only when the caller asked for it, and each NULL path in the implementation asserts the flag. Callers of the default form do not test for NULL.
- **Applies when:** errors unwind through `longjmp` or exceptions.
- **Don't apply when:** every allocation failure must be handled locally anyway.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-ERR-013: Update long-lived cached structures so a failure at any step leaves them consistent: link before counting, set the validity marker last, build a replacement before swapping it in.

- **Rationale:** Cache structures outlive the failing transaction; a half-updated entry would corrupt every later lookup in the backend.
- **Evidence:**
  - `src/backend/utils/cache/catcache.c:2021-2024`: "add entry to ctlist, then bump its refcount / This way leaves state correct if lappend runs out of memory"; `:2046-2051`: "past the last thing that could trigger an elog".
  - `src/backend/utils/fmgr/fmgr.c:158-163`: "fn_oid *must* be filled in last ... Some FmgrInfo struct's do survive elogs", and it is set to `InvalidOid` first.
  - `src/backend/utils/cache/relcache.c:2669-2680`: an open entry is rebuilt by building a new one and swapping contents, "to avoid trouble in case an error causes us to lose control partway through"; `:2707` builds the temporary entry without linking it into the hash table.
  - Local: the function manager and catalog caches (C).
- **Check:** In code that changes a cache entry or an FmgrInfo, every call that can `elog` or allocate comes before the step that makes the new state visible; the validity field is assigned last.
- **Applies when:** updating data in a backend-lifetime cache or a struct that may survive an error.
- **Don't apply when:** transaction-local data that abort throws away.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-014: Follow a syscache search that must succeed with `HeapTupleIsValid` and `elog(ERROR, "cache lookup failed for <object> %u", oid)`.

- **Rationale:** A missing row for an OID the code obtained internally means corruption or a concurrency bug; one fixed, untranslated wording makes these reports greppable.
- **Evidence:**
  - `src/backend/utils/fmgr/fmgr.c:183-185`, `src/backend/utils/fmgr/funcapi.c:446-448`, `src/backend/utils/cache/inval.c:1692-1694`, `src/backend/utils/cache/relcache.c:1517-1519`: search, test, `elog(ERROR, "cache lookup failed for ...")`.
  - `src/backend/utils/cache/lsyscache.c:1067-1069`: the same wording when `missing_ok` is false.
  - Search: 445 `elog(ERROR, "cache lookup failed` sites in `src/backend`; in-scope, 55 in five C-area files and one in `utils/init/postinit.c`.
  - Exception: when the OID can come from the user, the lookup failure is an `ereport` with an errcode (`fmgr.c:2123-2127`, PG-ERR-002).
  - Local: catalog caches and the function manager (C).
- **Check:** Every `SearchSysCache*` result is tested with `HeapTupleIsValid` before `GETSTRUCT`; the failure branch uses this wording with `elog`, unless the OID is user-supplied.
- **Applies when:** the key came from another catalog row or internal state.
- **Don't apply when:** the key was supplied by the user, or absence is acceptable.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### PG-ERR-015: Escalate to PANIC when shared state is found corrupted or a process-identity invariant fails.

- **Rationale:** A backend-local ERROR cannot make shared memory consistent again; PANIC forces a cluster-wide restart and re-initialisation, where continuing would spread the damage.
- **Evidence:**
  - `src/backend/storage/lmgr/lock.c:1181` "proclock table corrupted", `:2458` "locallock table corrupted" (a failed must-succeed lookup or check in the shared lock table).
  - `src/backend/storage/ipc/sinvaladt.c:361` "could not find entry in sinval array"; `src/backend/storage/lmgr/proc.c:400` "proc header uninitialized"; `src/backend/storage/ipc/latch.c:135` "latch already owned by PID %d"; `src/backend/storage/lmgr/s_lock.c:89` "stuck spinlock detected".
  - `src/backend/storage/ipc/ipc.c:108-109`: `proc_exit()` called in a forked child (wrong process identity) PANICs.
  - `src/backend/utils/hash/dynahash.c:1743-1747`: corruption in a shared hash table forces "a systemwide restart"; in a local one, only this backend exits.
  - Local: locks and shared memory (D), with the shared case of the hash table (B).
- **Check:** Where a lookup or consistency check on shared memory must succeed, failure is PANIC. ERROR there is a violation, and so is PANIC for a local or input-driven failure.
- **Applies when:** several processes share mutable state and a restart is the only sound recovery.
- **Don't apply when:** state is per-process and can be discarded by aborting the operation.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-016: Never raise an error while holding a spinlock: release it first on every error path, and copy what a diagnostic needs into locals so the report can be made after the locks are dropped.

- **Rationale:** Spinlocks are not released automatically on error, so throwing while holding one leaves it held for ever; expensive reporting under a lock also lengthens the critical section.
- **Evidence:**
  - `src/backend/storage/lmgr/README:8-15`: spinlocks have "no provision for deadlock detection, automatic release on error, or any other nicety".
  - `src/backend/storage/lmgr/lwlock.c:581-588`: `SpinLockRelease` then `ereport(ERROR, "maximum number of tranches already registered")`.
  - `src/backend/storage/ipc/shm_toc.c:113-119`: releases `toc_mutex` before "out of shared memory".
  - `src/backend/storage/lmgr/proc.c:450-458` and `:657-658`: release `freeProcsLock` before `ereport(FATAL)`/`elog(FATAL)`; `src/backend/storage/ipc/procsignal.c:262-264`: release `pss_mutex` before `elog(LOG)`.
  - `src/backend/storage/lmgr/deadlock.c:68-77`: `DEADLOCK_INFO` copies tag, mode and pid because the info is examined "after releasing the lock manager's partition locks"; `:214-217`: reporting is separate so it is not done while holding those locks.
  - Local: locks and shared memory (D); the only other in-scope spinlock user is dynahash's freelist.
- **Check:** Between `SpinLockAcquire` and `SpinLockRelease` there is no `elog`/`ereport`, no call that may throw and no allocation; an error branch inside such a section releases before reporting.
- **Applies when:** a lock primitive has no automatic release on non-local exit.
- **Don't apply when:** locks are scope-bound and released by unwinding.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-017: Have configuration check hooks explain a rejection through `GUC_check_errdetail` (or `errhint`/`errmsg`/`errcode`) and return false, leaving the report to the caller.

- **Rationale:** The hook does not know the right error level; guc.c emits one consistent "invalid value for parameter" report at the caller's level, using the hook's detail.
- **Evidence:**
  - `src/backend/utils/misc/README:32-48`: `GUC_check_errdetail` appends a DETAIL to guc.c's generic complaint; "check_hooks should avoid throwing errors directly if possible".
  - `src/backend/utils/misc/guc.c:6686-6700`: resets the `GUC_check_*` variables, calls the hook, and on false `ereport(elevel, ...)` with the hook's strings.
  - `src/include/utils/guc.h:507-509`: the `GUC_check_errdetail` macro.
  - `src/backend/tcop/backend_startup.c:1097-1099` and `src/backend/tcop/postgres.c:3712`: `GUC_check_errdetail(...)` then `return false`; `src/backend/utils/error/elog.c:2411`, `:2452`: hooks in the error module do the same.
  - Local: the configuration system and the hooks of its parameters (E, plus the error module's own hooks in A).
- **Check:** Check hooks contain no `ereport(ERROR, ...)` for an invalid value; out-of-memory is the stated exception.
- **Applies when:** validation callbacks run under several caller-chosen error policies.
- **Don't apply when:** validation always aborts the operation.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-018: Signal how a child process ended through a fixed exit-code protocol: 0 for normal, 1 for a clean failure, anything else for a crash that resets the whole system.

- **Rationale:** The postmaster cannot see what a child did to shared memory, so the exit code is the contract. A child that skips cleanup exits with 2 to force a reset; a child that has not touched shared memory yet may exit with 1.
- **Evidence:**
  - `src/backend/postmaster/postmaster.c:477-479`: `EXIT_STATUS_0`, `EXIT_STATUS_1`, `EXIT_STATUS_3` macros; `:2625-2631`: any status other than 0 or 1 sets `crashed = true`.
  - `src/backend/postmaster/interrupt.c:82-89`: "Note we do _exit(2) not _exit(0). This is to force the postmaster into a system reset cycle"; the same at `src/backend/tcop/postgres.c:3013-3016`.
  - `src/backend/tcop/backend_startup.c:206-208`: "Exiting with _exit(1) is only possible because we have not yet touched shared memory"; `:1024`.
  - `src/include/postmaster/bgworker.h:19-22`: a worker exiting 0 is removed, exiting 1 is restarted after its interval.
  - Exception: the startup process uses 3 to mean "shutdown at recovery target" (`postmaster.c:2295-2298`).
  - Local: the process model (E).
- **Check:** Child exit paths use only the agreed codes; a path that skips shared-state cleanup exits with 2. An `exit(0)` after skipping cleanup, or a new ad-hoc code, is a violation.
- **Applies when:** a supervisor manages children that share state.
- **Don't apply when:** children share nothing and can be restarted individually.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-019: Register cleanup with the exit and error hooks (`on_shmem_exit`, `before_shmem_exit`, `on_proc_exit`, `on_dsm_detach`, `PG_ENSURE_ERROR_CLEANUP`) at the moment the state it undoes is created.

- **Rationale:** FATAL errors and normal exit both run the exit callbacks, so cleanup registered at acquisition always runs, and an error part-way through set-up leaves nothing behind. Start-up checks that no shared-memory callbacks exist yet before it relies on being killable without cleanup.
- **Evidence:**
  - `src/backend/storage/lmgr/proc.c:551-554`: "Arrange to clean up at backend exit" `on_shmem_exit(ProcKill, 0)` right after the PGPROC is claimed; also `:594`, `:730`.
  - `src/backend/storage/ipc/procsignal.c:227-230`: the slot is recorded, then `on_shmem_exit(CleanupProcSignalState, 0)`; `src/backend/storage/ipc/sinvaladt.c:317-318`; `src/backend/storage/ipc/shm_mq.c:310-311` registers `on_dsm_detach` when the handle is attached.
  - `src/backend/postmaster/auxprocess.c:94-95`: `before_shmem_exit(ShutdownAuxiliaryProcess, 0)`; `src/backend/utils/init/postinit.c:841-850`: `before_shmem_exit(ShutdownPostgres, 0)` "before we begin our first transaction".
  - `src/backend/tcop/backend_startup.c:370-379`: `check_on_shmem_exit_lists_are_empty()` before shared memory is touched.
  - `src/test/modules/injection_points/injection_points.c:287-303`: a wait slot is freed under `PG_ENSURE_ERROR_CLEANUP`; `:506-510`: `before_shmem_exit(injection_points_cleanup, 0)`; `src/test/modules/test_shm_mq/setup.c:197-216`: `on_dsm_detach(seg, cleanup_background_workers, ...)` while workers start, cancelled at `:74-81` once they no longer need killing.
  - Areas reached: D, E, G.
- **Check:** Each acquisition of process-lifetime or cross-process state is followed, in the same function, by the matching cleanup registration. Cleanup done only on the normal-return path is a violation.
- **Applies when:** processes hold shared resources that must be released on any exit.
- **Don't apply when:** the OS reclaims everything that matters, or the state lives in a memory context released wholesale on error.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-ERR-020: In the supervisor process, never trust shared memory, never take locks, and never throw on out-of-memory.

- **Rationale:** The postmaster must survive any child's crash in order to reset the system, so it reads shared memory defensively, allocates with the no-OOM flag and logs at LOG, and coordinates with children without locks.
- **Evidence:**
  - `src/backend/postmaster/postmaster.c:15-23`: the postmaster "as a rule does not touch" shared memory, else "it would be prone to crashing along with the backends".
  - `src/backend/postmaster/bgworker.c:49-52`: "the postmaster cannot take locks, even spinlocks ... Such an outcome is intolerable"; `:258-260`: do not assume shared memory contents are sane; `:376-378`: copy strings "in a paranoid way" with `ascii_safe_strlcpy`.
  - `src/backend/postmaster/bgworker.c:365-373`: `MemoryContextAllocExtended(..., MCXT_ALLOC_NO_OOM | MCXT_ALLOC_ZERO)` and `ereport(LOG, ... "out of memory")`.
  - `src/backend/postmaster/pmchild.c:218-230`: `palloc_extended(sizeof(PMChild), MCXT_ALLOC_NO_OOM)`, "returns NULL if out of memory".
  - Local: the process model (E).
- **Check:** In postmaster-only code, look for lock acquisition, unbounded reads of shared strings, plain `palloc`, and `ereport(ERROR)` after start-up; each is a violation.
- **Applies when:** one process supervises others that share memory and may crash.
- **Don't apply when:** there is no supervisor, or it shares nothing.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-ERR-021: Have port-layer functions report failure only through their return value (`false`, `-1` with `errno` set, or a documented status code), and leave messages to the caller.

- **Rationale:** `src/port` code runs in clients, in shared libraries and early in postmaster start-up before `elog` or `palloc` work; a return code works in all of them.
- **Evidence:**
  - `src/port/noblock.c:20-35`: "Returns true on success, false on failure."
  - `src/port/pgmkdirp.c:51`: "Returns 0 on success, -1 (with errno set) on failure."
  - `src/port/pgcheckdir.c:24-30`: status codes 0-4, "-1 if trouble accessing directory (errno reflects the error)".
  - `src/port/pg_strong_random.c:9-11`: "it cannot rely on backend infrastructure such as elog() or palloc()"; `:45-48`: "NB: It is important to check the return value!"
  - Exceptions, each stated in the function comment: `src/port/path.c:816` `make_absolute_path` raises `ereport(ERROR)` in the backend and returns NULL in the frontend (`:843-850`); `src/port/chklocale.c:297-298` reports at WARNING only when asked to and copes with `elog` being unusable.
  - Local: the port library (F).
- **Check:** A port function that calls `elog`/`ereport` without a `FRONTEND` guard and a stated reason, or returns `void` from an operation that can fail, is a violation; the function comment spells out its failure return.
- **Applies when:** low-level helpers are shared by contexts with different error machinery.
- **Don't apply when:** the code lives in one context with one error mechanism.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MEM: Memory and ownership

### PG-MEM-001: Take all server memory from `palloc` in a memory context and free it by resetting or deleting the context; use raw `malloc` only inside the allocators and in code that may run in a client or before contexts exist, where every result is NULL-checked.

- **Rationale:** Freeing by context bounds leaks and makes error recovery free memory automatically, so retail frees of transient data are wasted work. Code shared with clients, or run before the memory system is up, cannot use `palloc`, which needs a current context and reports failure by `ereport`.
- **Evidence:**
  - `src/backend/utils/mmgr/README:91-96`: CurrentMemoryContext "should generally point at a short-lifespan context"; a longer-lived one "risks permanent memory leaks".
  - `src/backend/utils/mmgr/portalmem.c:202-204`: each portal gets its own context under `TopPortalContext`.
  - `src/backend/utils/cache/inval.c:1191-1193`: "We need not physically free memory here, since TopTransactionContext is about to be emptied"; `src/backend/utils/fmgr/README:217-223`: most functions need not free detoasted copies because "the core backend code releases temporary space periodically".
  - `src/backend/storage/ipc/dsm.c:1216`: segment descriptors from `MemoryContextAlloc(TopMemoryContext, ...)`.
  - `src/port/path.c:814` "The result is always a malloc'd copy", with a NULL check after each `malloc`/`strdup` at `:840-851`, `:876-879`, `:894-897`; `src/port/path.c:684-689`: a failed `strdup` prints to stderr and aborts; `src/port/pg_strong_random.c:9-11`: no `palloc` there.
  - Search: in the in-scope backend files of A-E and G, raw `malloc`/`strdup`/`realloc` appear in the four allocators (`aset.c`, `generation.c`, `slab.c`, `bump.c`), `dfmgr.c:230` (the loaded-library list, NULL-checked), `elog.c:2794` (syslog ident, NULL handled in `write_syslog`), and command-line parsing before contexts matter (`main.c:224`, `postmaster.c:616`, `:660`, `postgres.c:3977`, unchecked). In the Linux files of `src/port`, all 8 `malloc`/`strdup` calls are NULL-checked, and `palloc` appears only in comments.
  - Areas reached: A, C, D, F.
- **Check:** No `malloc`/`free` in server code outside allocator implementations and early start-up; no loops of `pfree` over transient data a context reset will reclaim; in client-capable code, no `palloc` outside `#ifndef FRONTEND` and a NULL check after every `malloc`/`strdup`.
- **Applies when:** a project has a region allocator that is available in most but not all contexts.
- **Don't apply when:** a single allocator is valid everywhere and objects have individual owners.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MEM-002: Never test the result of `palloc` for NULL, since it cannot return NULL; `palloc(0)` is valid, while `pfree` and `repalloc` reject NULL, so callers guard frees of optional pointers.

- **Rationale:** Out of memory is an ordinary ERROR handled by recovery, so NULL checks would be dead code. Refusing NULL in `pfree` keeps a branch off a hot path, and `repalloc` needs a real chunk to know its context.
- **Evidence:**
  - `src/backend/utils/mmgr/README:59-62`: palloc and repalloc "never return NULL, and it is not necessary or useful to test for such a result"; `:64-67`: `palloc(0)` is valid; `:69-75`: "pfree and repalloc do not accept a NULL pointer. This is intentional."
  - `src/backend/utils/mmgr/mcxt.c:1411-1413`: "We expect OOM to be handled by the alloc function" `Assert(ret != NULL)`.
  - `src/backend/nodes/bitmapset.c:241-242`: `bms_free` guards `if (a) pfree(a)`; `src/backend/utils/cache/relcache.c:2539-2542`: guarded frees of optional fields; `src/backend/utils/misc/guc.c:595-596`: the same.
  - `src/backend/utils/misc/guc.c:690-698`: `guc_free` accepts NULL because GUC code relied on `free(NULL)`, "even though pfree() doesn't".
  - Search over the in-scope backend files of A-E: none of the 78 `palloc`/`palloc0` calls is followed by a NULL test of its result; 31 `if (p) pfree(p)` guards in 9 files across A, B, C and E.
  - Areas reached: A, B, C, E.
- **Check:** No `if (p == NULL)` after plain `palloc`/`palloc0`/`repalloc`; NULL checks appear only after an `_extended` call with `MCXT_ALLOC_NO_OOM`. Every `pfree` of a pointer that may be NULL is guarded.
- **Applies when:** the allocator raises on exhaustion.
- **Don't apply when:** allocation failure is reported by return value.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MEM-003: Change the current memory context, and the current resource owner, only by saving the old value, switching, and restoring it afterwards.

- **Rationale:** These are process-wide "current" pointers; pairing every switch keeps callers' allocation targets intact.
- **Evidence:**
  - `src/include/utils/palloc.h:54-58`: "Avoid accessing it directly! Instead, use MemoryContextSwitchTo()".
  - `src/backend/utils/mmgr/portalmem.c:355-361`: switch to the hold context, build the tuplestore, switch back; `src/backend/utils/error/elog.c:508` and `:577`: `errfinish` enters ErrorContext and restores the caller's context.
  - `src/backend/utils/resowner/resowner.c:732-733` `save = CurrentResourceOwner; CurrentResourceOwner = owner;` paired with `:817` `CurrentResourceOwner = save;`.
  - `src/backend/utils/cache/catcache.c:924-927` and `src/backend/utils/cache/relcache.c:3158-3163`: `oldcxt = MemoryContextSwitchTo(CacheMemoryContext); ... MemoryContextSwitchTo(oldcxt);`.
  - `src/backend/utils/misc/guc.c:5225-5227`: the same into `GUCMemoryContext`.
  - Search over the in-scope files: `CurrentMemoryContext` is assigned directly only in `mcxt.c:161`, `:377` (initialisation) and inside `MemoryContextSwitchTo` itself (`palloc.h:142`).
  - Exception: top-level loops that set the context for a whole phase (the backend main loop) and error recovery, which resets it.
  - Areas reached: A, C, E.
- **Check:** Every `MemoryContextSwitchTo` whose result is kept has a matching restore on every normal exit path of the same function; no direct assignment to `CurrentMemoryContext`.
- **Applies when:** allocating into a context other than the caller's current one.
- **Don't apply when:** a top-level loop deliberately sets the context for a phase.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MEM-004: Give each kind of lifetime a named context and allocate into the one that matches: backend-lifetime caches in `CacheMemoryContext`, process-lifetime data in `TopMemoryContext`, per-call-site state in `fn_mcxt`, postmaster working data in the recyclable `PostmasterContext`; a container keeps allocating in the context it was created in.

- **Rationale:** An allocation's lifetime is its context's lifetime. Data placed in whatever context is current when it happens to grow, or when a cache is filled, is freed too early and leaves dangling pointers; data placed in too long-lived a context leaks.
- **Evidence:**
  - `src/backend/nodes/list.c:176-187`: the cell array goes in `GetMemoryChunkContext(list)`, "the same memory context as the List header"; `src/common/stringinfo.c:331-334`: the buffer stays in its original context, "the desired and indeed critical behavior!"; `src/backend/lib/integerset.c:30-32`, `:288`, `:319-320`: the creation context is saved and used for later nodes.
  - `src/backend/utils/cache/catcache.c:726-736`: `CreateCacheMemoryContext` under `TopMemoryContext`; `:924-927`: cache entries are built in it.
  - `src/backend/utils/fmgr/README:432-439`: fn_extra data must NOT go in CurrentMemoryContext but in `flinfo->fn_mcxt`; `src/include/fmgr.h:63-64`; `src/backend/utils/fmgr/fmgr.c:655-656`: `MemoryContextAllocZero(fcinfo->flinfo->fn_mcxt, ...)`.
  - `src/backend/storage/lmgr/deadlock.c:145-148`: "Make sure allocations are permanent" `MemoryContextSwitchTo(TopMemoryContext)`; `src/backend/storage/ipc/waiteventset.c:394`: wait sets in `TopMemoryContext`.
  - `src/backend/postmaster/postmaster.c:528-532`: postmaster allocations go in `PostmasterContext`, "space that can be recycled by backends", and data children need goes in TopMemoryContext; `src/backend/postmaster/bgworker.c:744-746`, `src/backend/postmaster/auxprocess.c:45`, `src/backend/tcop/postgres.c:4388-4390`: children delete it once start-up data is consumed; `src/backend/tcop/backend_startup.c:185-186`: the Port lives in TopMemoryContext "so that they survive into PostgresMain".
  - Areas reached: B, C, D, E.
- **Check:** Growth paths of containers use `repalloc`, `GetMemoryChunkContext(obj)` or a stored context, not a bare `palloc`. Each assignment to a cache structure or `fn_extra` stores memory from the matching named context. Every child process deletes `PostmasterContext` after start-up.
- **Applies when:** a region allocator has nested lifetimes.
- **Don't apply when:** there is one global heap.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-MEM-005: Give each separately freed piece of a long-lived object its own child context and free it by deleting that context; a container freed by context reset has no destroy function, and its comment says so.

- **Rationale:** Deleting one context frees an arbitrarily complex web of allocations in one call and cannot miss a pointer; the comment keeps a missing destroy function from being "fixed" by accident.
- **Evidence:**
  - `src/backend/utils/cache/relcache.c:2543-2556`: `RelationDestroyRelation` deletes `rd_indexcxt`, `rd_rulescxt`, `rd_partkeycxt` and the other per-piece contexts; `src/backend/utils/fmgr/funcapi.c:156-158`: an "SRF multi-call context" under `fn_mcxt`.
  - `src/backend/utils/hash/dynahash.c:378-383`: each local table gets a private context, which "makes hash_destroy very simple"; `:815`: `hash_destroy` is `MemoryContextDelete(hashp->hcxt)`.
  - `src/backend/lib/rbtree.c:96-98`: no explicit destroy; "a tree would be freed by resetting or deleting the memory context"; `src/backend/lib/integerset.c:34-36`: no free function, "create a dedicated memory context ... and destroy the memory context instead".
  - `src/backend/utils/mmgr/portalmem.c:603-606`: dropping a portal deletes its `holdContext` and `portalContext`.
  - Exception: functions called from index searches must free detoasted copies with `PG_FREE_IF_COPY` (`src/backend/utils/fmgr/README:223-227`).
  - Areas reached: A, B, C.
- **Check:** Sub-objects built from many allocations have a dedicated context field and are released with `MemoryContextDelete`. Each container either has a destroy function or a header comment naming context deletion as the way to free it.
- **Applies when:** an object owns a variable-size web of allocations.
- **Don't apply when:** objects are individually owned and outlive any region.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MEM-006: Name memory contexts with compile-time constant strings, enforced by a static assertion; put variable detail in a separate identifier.

- **Rationale:** The name is stored by pointer, not copied, and must stay valid as long as the context exists.
- **Evidence:**
  - `src/include/utils/memutils.h:118-127`: the creation macro asserts `__builtin_constant_p(name)` with "memory context names must be constant strings", and points to `MemoryContextSetIdentifier` for variable text.
  - `src/backend/utils/mmgr/mcxt.c:1146`: "name of context (must be statically allocated)".
  - `src/backend/utils/mmgr/portalmem.c:202-204` `"PortalContext"`; `src/backend/utils/mmgr/mcxt.c:392-393` `"ErrorContext"`.
  - Local: the memory-context module (A).
- **Check:** Context-creation calls pass a string literal as the name.
- **Applies when:** creating a memory context.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-MEM-007: Reserve memory for error handling in advance and do error-report work inside it; that reserve is allowed in critical sections.

- **Rationale:** Reporting "out of memory" itself needs memory; with a standing reserve, out of memory can be an ordinary ERROR rather than FATAL.
- **Evidence:**
  - `src/backend/utils/mmgr/README:253-258`: ErrorContext keeps "a few KB of memory available in it at all times", which "allows out-of-memory to be treated as a normal ERROR condition, not a FATAL error".
  - `src/backend/utils/mmgr/mcxt.c:392-397`: ErrorContext created with 8 KB minimum, initial and maximum block sizes and allowed in critical sections.
  - `src/backend/utils/error/elog.c:504-508`: "Do processing in ErrorContext, which we hope has enough reserved space to report an error."
  - Local: memory and error reporting (A).
- **Check:** Error-path code allocates in ErrorContext (or the error's own context), not in the failing code's current context.
- **Applies when:** code runs while an error is being reported.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-MEM-008: Make linked containers intrusive: callers embed the link struct in their own objects, the library never allocates nodes, and a typed `*_container()` macro gets back the enclosing object.

- **Rationale:** No allocation per element, no extra memory for membership, and an object can be unlinked without being freed. The static type assertions in the macro catch the wrong member or pointer type at compile time.
- **Evidence:**
  - `src/include/lib/ilist.h:6-11`: links "embedded directly into the objects, and thus no extra memory management overhead is required"; `:25-26`: "None of the functions here allocate any memory"; `:593-596`: `dlist_container` with `StaticAssertVariableIsOfTypeMacro` and `offsetof`.
  - `src/include/lib/pairingheap.h:19-21` "Embed this in a larger struct"; `:43-46` `pairingheap_container`; `src/backend/lib/pairingheap.c:74`: "The nodes in the heap are not freed!"
  - Users across the infrastructure: `src/backend/utils/mmgr/generation.c:312` (blocks), `src/backend/utils/cache/catcache.c:665`, `:680` with `dlist_node cache_elem` in `src/include/utils/catcache.h:96`, `src/backend/storage/ipc/dsm.c:830` (detach callbacks), `src/backend/postmaster/pmchild.c:190` with `dlist_node elem` in `src/include/postmaster/postmaster.h:47`.
  - Search: `*_container()` is used in 3 A files, 1 C file, 4 D files and 4 E files of the in-scope set.
  - Exception: the general-purpose `List` in `nodes/pg_list.h` is a separately allocated array, used when an object sits in arbitrarily many lists (`src/backend/lib/README:30-31`).
  - Areas reached: B (definition), A, C, D, E (use).
- **Check:** Container functions take node pointers and do not allocate them; getting back to the enclosing object goes through the typed macro, never a bare cast.
- **Applies when:** objects belong to a small, known set of lists or trees.
- **Don't apply when:** the same object sits in arbitrarily many collections.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MEM-009: Register every acquired resource with a per-process tracker (a resource owner, or the held-LWLock array) so error recovery can release it, and treat anything still registered at commit as a leak to warn about.

- **Rationale:** Errors unwind by `longjmp`, so anything not tracked would stay pinned or locked. One tracking module means the rest of the code need not have bulletproof cleanup of its own, and the commit-time warning turns forgotten releases into visible messages in test runs.
- **Evidence:**
  - `src/backend/utils/resowner/README:6-12`: resources "need to be tracked in a reliable way to ensure that they will be released at query end, even if the query fails"; `:172-175`: resources still held at commit each get a WARNING.
  - `src/backend/utils/resowner/resowner.c:392-395`: `elog(WARNING, "resource was not closed: %s", ...)`.
  - `src/backend/utils/cache/catcache.c:1496-1498` and `src/backend/utils/cache/relcache.c:2236-2239`: cache references are remembered in `CurrentResourceOwner`.
  - `src/backend/storage/ipc/dsm.c:1225-1227`, `src/backend/storage/ipc/waiteventset.c:420-423`, `src/backend/storage/lmgr/lock.c:1852-1853`: segments, wait sets and locks are remembered.
  - `src/backend/storage/lmgr/lwlock.c:1180-1182` records each LWLock in `held_lwlocks[]`; `:1866-1876` `LWLockReleaseAll` releases everything recorded.
  - Areas reached: A, C, D.
- **Check:** For each acquisition of a resource outside plain memory (segment, wait set, lock, cache reference), find the matching tracker registration; on the normal path the matching forget. A resource acquired without tracking is a violation.
- **Applies when:** errors unwind non-locally and resources must survive until a central cleanup.
- **Don't apply when:** the language releases resources by scope on unwinding.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-MEM-010: Size shared and critical-path structures for the worst case at start-up, from configuration values, and never grow them afterwards.

- **Rationale:** Shared memory cannot be resized after start-up, and code that runs with all lock partitions held must not be able to run out of memory; pre-sized structures also need no locking for allocation.
- **Evidence:**
  - `src/backend/storage/lmgr/README:574-579`: deadlock working space is bounded by MaxBackends, so "we can allocate the worst-case space needed during backend startup. This seems a safer approach".
  - `src/backend/storage/lmgr/deadlock.c:133-148`: `InitDeadLockChecking` allocates at start-up "because the deadlock checker is run with all the partitions of the lock table locked".
  - `src/backend/storage/ipc/shmem_hash.c:155-163`: shared hash tables "have a fixed directory and have all elements allocated upfront" (`HASH_FIXED_SIZE`); `:186-190`.
  - `src/backend/storage/lmgr/lock.c:59-60`: `NLOCKENTS()` sizes the lock table from `max_locks_per_xact` and `MaxBackends`.
  - `src/backend/utils/hash/dynahash.c:620-621` sets `isfixed` after building the initial entries; `:1497`, `:1587`, `:1623` assert it is not set in every growth path.
  - `src/backend/postmaster/pmchild.c:8-12`: every child gets a PMChild "from a fixed pool" sized from `max_connections` and the worker settings; dead-end children are the stated exception (`:14-16`).
  - Areas reached: B, D, E.
- **Check:** Shared structures are sized by a formula over configuration values; nothing allocates while holding all partition locks or in a fixed-size table's growth path.
- **Applies when:** memory regions are fixed at start-up, or allocation failure inside a section is unacceptable.
- **Don't apply when:** structures are per-request and grow with input.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-MEM-011: Allocate configuration string values and hook "extra" data with `guc_malloc`/`guc_strdup` in the configuration context, and free a value only when no other slot of the setting still points at it.

- **Rationale:** Setting values outlive transactions, so they cannot use `palloc` in a short-lived context. The current, reset, boot and stacked values may share one pointer, which keeps commit and abort free of allocation, so a free first checks every slot.
- **Evidence:**
  - `src/backend/utils/misc/README:54-55`: a check hook replacing a string "must guc_malloc (not palloc) the replacement value"; `:258-267`: values come from guc_malloc or guc_strdup and may share storage.
  - `src/backend/utils/misc/guc.c:641-642`: `MemoryContextAllocExtended(GUCMemoryContext, size, MCXT_ALLOC_NO_OOM)`; `:696-697`: `Assert(GetMemoryChunkContext(ptr) == GUCMemoryContext)` "to help catch old code that malloc's GUC data".
  - `src/backend/utils/misc/guc.c:706-720`: `string_field_used` checks the variable, reset, boot and every stack entry; `:727-738`: the old value is freed only if unused.
  - `src/backend/tcop/backend_startup.c:1175` and `src/backend/utils/error/elog.c:2583`: hooks allocate `*extra` with `guc_malloc(LOG, ...)`.
  - Local: the configuration system and its hooks (E, with hooks in A).
- **Check:** Hooks and GUC code allocate setting values with `guc_*`; frees go through the shared-use check. `palloc`/`pstrdup` for a value stored in a setting, or a direct free of a possibly shared value, is a violation.
- **Applies when:** values are shared across several saved states.
- **Don't apply when:** each value has one owner.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## TYP: Types and data layout

### PG-TYP-001: Make every polymorphic object a struct whose first field is `NodeTag` (or a parent node struct), create it with `makeNode`, test it with `IsA`, and downcast it with `castNode`, which checks the tag in assert builds.

- **Rationale:** One pointer type, `Node *`, can carry any object, and dispatch is a test or `switch` on the tag. `castNode` turns C's unchecked casts into checked ones in assert builds, and evaluates its argument once.
- **Evidence:**
  - `src/backend/nodes/README:16-18`: "the first field being of type NodeTag. 'Inheritance' is achieved by convention".
  - `src/include/nodes/nodes.h:126-136`: `Node` holds only the tag; `nodeTag()`. `:159-162`: `makeNode`, `IsA`. `:164-181`: `castNode`, with `Assert(ptr == NULL || nodeTag(ptr) == type)` in an inline function "to avoid multiple evaluations".
  - `src/include/nodes/pg_list.h:53-55`, `src/include/nodes/bitmapset.h:49-53`: the containers themselves carry `NodeTag type`.
  - `src/include/nodes/memnodes.h:121`: memory contexts are nodes; `src/backend/utils/mmgr/aset.c:200-201` (`AllocSetIsValid` is `IsA(set, AllocSetContext)`), same in `slab.c:196`, `generation.c:105`, `bump.c:103`.
  - `src/include/nodes/miscnodes.h:44-46` `ErrorSaveContext` is a node; `src/backend/utils/error/elog.c:666` tests it with `IsA`.
  - `src/include/fmgr.h:88-89`: `fcinfo->context` and `resultinfo` are `Node *`; `src/backend/utils/fmgr/funcapi.c:86`, `:140` check `IsA(..., ReturnSetInfo)` before use.
  - `src/backend/tcop/postgres.c:1260`, `:2861`; `src/backend/utils/misc/guc_funcs.c:256-281`: `IsA` tests and `castNode` on parse nodes.
  - Areas reached: A (mmgr contexts, elog), B (nodes), C (fmgr, funcapi), E (postgres.c, guc_funcs.c).
- **Check:** A downcast from `Node *` uses `castNode` or follows an `IsA` test, never a bare cast. A new node struct has `NodeTag` or a node parent as its first field. A `void *` slot that may hold several object kinds is a violation where `Node *` would do.
- **Applies when:** C code passes heterogeneous objects through one pointer and must copy, compare, serialise or dispatch on them.
- **Don't apply when:** The language has real sum types or class hierarchies.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-TYP-002: Put the hash key at the start of every caller-defined hash-table entry; the table keeps its private header in front of the entry at a `MAXALIGN` boundary and converts between the two with paired macros.

- **Rationale:** The generic tables treat the first `keysize` bytes of the entry as the key, so the caller's struct needs no bookkeeping fields and the default key callbacks work on the entry pointer. A key placed elsewhere silently breaks lookups.
- **Evidence:**
  - `src/include/utils/hsearch.h:46-48`: "The caller's data follows the HASHELEMENT structure (on a MAXALIGN'd boundary). The hash key is expected to be at the start".
  - `src/backend/utils/hash/dynahash.c:255-263`: `ELEMENTKEY` and `ELEMENT_FROM_KEY` with `MAXALIGN(sizeof(HASHELEMENT))`.
  - `src/backend/lib/dshash.c:115-122`: `ENTRY_FROM_ITEM`/`ITEM_FROM_ENTRY` with `MAXALIGN(sizeof(dshash_table_item))`; `src/include/lib/dshash.h:56`: "Size of the key (initial bytes of entry)".
  - `src/backend/utils/fmgr/fmgr.c:49`: "fn_oid is the hash key and so must be first!"; `src/backend/utils/fmgr/dfmgr.c:37`: "hash key (must be first)"; `src/backend/utils/cache/relcache.c:133-137`: `RelIdCacheEnt` starts with `reloid`.
  - `src/include/storage/lock.h:139-142` (`LOCK` starts with `/* hash key */ LOCKTAG tag`), `:200-203` (`PROCLOCK`); `src/backend/storage/ipc/shmem.c:273-275` (`ShmemIndexEnt` starts with its string key).
  - `src/backend/utils/mmgr/portalmem.c:50-54`: `PortalHashEnt` starts with `portalname`.
  - A comment naming the key as first is common (fmgr.c, dfmgr.c, lock.h) but not universal (relcache.c, shmem.c, portalmem.c have none).
  - Areas reached: A (portalmem), B (dynahash, dshash), C (fmgr, dfmgr, relcache), D (lock.h, shmem.c).
- **Check:** For each `hash_create`/`dshash_create` entry type, the first member is the key and matches `keysize`. Library code converts between header and entry with the macros, never with a literal offset. A key-first comment is good practice; its absence alone is not a violation.
- **Applies when:** A generic C container stores caller-defined records.
- **Don't apply when:** The table takes explicit key accessors (simplehash), or the language has generics with value types.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-TYP-003: End a variable-length struct with `field[FLEXIBLE_ARRAY_MEMBER]` (never `[]`, `[0]` or `[1]`), size it as `offsetof(struct, field)` plus the payload, and allocate header and payload in one chunk.

- **Rationale:** One allocation instead of two saves allocator overhead, keeps the data together, and in shared memory avoids an internal pointer. `offsetof(s, f)` counts the header exactly, without the padding `sizeof` would add, and unlike `offsetof(s, f[0])` it works with MSVC and C++.
- **Evidence:**
  - `src/include/c.h:557-565`: the stated rule, "project style to write field[FLEXIBLE_ARRAY_MEMBER]", "use offsetof(struct s, f)".
  - `src/include/nodes/pg_list.h:60` with `src/backend/nodes/list.c:137-138` (`palloc(offsetof(List, initial_elements) + max_size * sizeof(ListCell))`); `src/include/nodes/bitmapset.h:55` with `src/backend/nodes/bitmapset.c:50-51`; `src/backend/lib/bloomfilter.c:51` with `:113-114`.
  - `src/include/fmgr.h:95`, `src/include/utils/catcache.h:182` with `src/backend/utils/cache/catcache.c:2039`; `src/backend/utils/fmgr/dfmgr.c:229-230` (`malloc(offsetof(DynamicFileList, filename) + strlen(libname) + 1)`).
  - `src/backend/storage/ipc/procsignal.c:92` with `:136-137`; `src/backend/storage/ipc/pmsignal.c:81` with `:144-145`; `src/backend/storage/ipc/shm_toc.c:33` with `:109`; further members at `sinvaladt.c:196`, `dsm.c:96`, `shm_mq.c:83`.
  - Search: 121 `FLEXIBLE_ARRAY_MEMBER]` declarations in the in-scope directories plus `src/include`. No struct member declared `[]`, `[0]` or `[1]` as a trailing array in in-scope code; the only bare `[]` is a code sample in `src/backend/utils/fmgr/README:70`. (Catalog headers outside this scope use `[1]` placeholders for variable-length catalog columns.)
  - A trailing string with no declared member is placed with `sizeof(HTAB) + strlen(tabname) + 1` and `(hashp + 1)` (`src/backend/utils/hash/dynahash.c:403-407`); that is the accepted variant when the payload is untyped bytes after the struct.
  - Areas reached: B, C, D, F.
- **Check:** Search struct definitions for a trailing `[]`, `[0]` or `[1]` member; each is a violation. Allocations of a struct with a flexible member use `offsetof` of that member, not `sizeof(T) + ...`. A separate pointer to a buffer whose size is fixed at creation should be a flexible member.
- **Applies when:** An object has a header and a payload whose size is known at creation.
- **Don't apply when:** The payload must grow while the header keeps a fixed address; `List` keeps a separate `elements` pointer for that case.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-TYP-004: Give each value-like container one canonical representation: empty is a NULL pointer and nothing else, and a non-NULL value is never empty or padded with trailing zero words; keep this true after every operation.

- **Rationale:** Callers test emptiness with `== NULL`, equality can compare word counts, and loops can assume at least one element.
- **Evidence:**
  - `src/include/nodes/pg_list.h:13-16` and `:64-68`: "The *only* valid representation of an empty list is NIL".
  - `src/backend/nodes/list.c:773-782`: deleting the last cell frees the list and returns NIL.
  - `src/backend/nodes/bitmapset.c:8-12`: "there are never any trailing zero words. Enforcing this requires that an empty set is represented as NULL"; `:329-338` returns NULL on an empty intersection and trims trailing words.
  - `src/include/nodes/bitmapset.h:117-118`: `bms_is_empty(a)` is `((a) == NULL)`.
  - Exception by design: intrusive lists keep a permanent header and allow two empty forms (`src/include/lib/ilist.h:31-42`).
  - Local: the node containers in area B only.
- **Check:** Every operation that can produce an empty result returns NULL; every operation that can shrink a bitmapset trims trailing zero words. The assert-build list and bitmapset checkers reject non-canonical values.
- **Applies when:** Value-like containers are compared and tested for emptiness often.
- **Don't apply when:** The container header must keep a stable address (intrusive lists).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TYP-005: Give cache entries that are handed out by pointer a reference count and a dead or valid flag; invalidation marks referenced entries dead (or rebuilds them) and frees only unreferenced ones, and the last release frees a dead entry.

- **Rationale:** Callers hold raw pointers into cache entries across code that may process invalidations; freeing on invalidation would leave them dangling.
- **Evidence:**
  - `src/include/utils/catcache.h:109-122`: "A tuple marked 'dead' must not be returned by subsequent searches. However, it won't be physically deleted from the cache until its refcount goes to zero"; `refcount`, `dead`.
  - `src/backend/utils/cache/catcache.c:667-670`: `if (cl->refcount > 0) cl->dead = true; else CatCacheRemoveCList(...)`; `:1696-1706`: release frees when dead and refcount zero.
  - `src/include/utils/rel.h:59`, `:63`: `rd_refcnt`, `rd_isvalid`; `src/backend/utils/cache/relcache.c:3007-3011`: invalidation deletes zero-refcount entries and rebuilds referenced ones.
  - Local: the catalog and relation caches in area C.
- **Check:** A cache whose entries are returned by pointer has a refcount, and its invalidation path branches on the refcount instead of freeing unconditionally.
- **Applies when:** A cache returns pointers to its own entries.
- **Don't apply when:** The cache returns copies.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TYP-006: Pad heavily contended shared structs to a cache line or a power-of-two size, with a union of the struct and a `char pad[]` sized from the struct, so array elements never straddle cache lines.

- **Rationale:** Prevents false sharing and keeps elements of lock arrays from crossing cache lines, which the comments say matters for contention.
- **Evidence:**
  - `src/include/storage/lwlock.h:52-72`: `LWLOCK_PADDED_SIZE`, `StaticAssertDecl(sizeof(LWLock) <= LWLOCK_PADDED_SIZE, ...)`, `union LWLockPadded { LWLock lock; char pad[...]; }`.
  - `src/include/storage/condition_variable.h:34-43`: `ConditionVariableMinimallyPadded`, pad size chosen from `sizeof(ConditionVariable)` "so that an array of condition variables does not cross a cache line boundary".
  - `src/include/storage/proc.h:186-190`: `PGPROC` uses `alignas(PG_CACHE_LINE_SIZE)` "to avoid false sharing".
  - `src/backend/storage/ipc/shmem.c:850-862`: shared allocations start on a cache line, and the comment tells callers to pad array elements to a power of two; `src/include/pg_config_manual.h:208-217` `PG_CACHE_LINE_SIZE`.
  - Only the LWLock pad carries a static assertion; the condition-variable pad is computed from the struct size instead.
  - Local: area D (lock and process structures).
- **Check:** Arrays of lock-like structs in shared memory use a padded union type or `alignas(PG_CACHE_LINE_SIZE)`. A fixed pad size that does not depend on the struct size and has no assertion is a violation.
- **Applies when:** Many processes or threads update adjacent elements concurrently.
- **Don't apply when:** Structures are per-process or rarely written.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-TYP-007: Declare every variable a signal handler writes `volatile`, and standalone flags set by handlers `volatile sig_atomic_t`.

- **Rationale:** Only `sig_atomic_t` is guaranteed safe to write in a handler, and `volatile` stops the compiler caching values across the asynchronous change.
- **Evidence:**
  - `src/include/miscadmin.h:89-103`: "these are marked volatile because they are set by signal handlers:" followed by `volatile sig_atomic_t` declarations; `:105-107`: counters "examined by signal handlers" are `volatile uint32`.
  - `src/backend/utils/init/globals.c:32-42`, `src/backend/postmaster/interrupt.c:27-28`, `src/backend/postmaster/postmaster.c:391-396`, `src/backend/utils/misc/timeout.c:67`, `:78`.
  - `src/backend/storage/lmgr/proc.c:92`, `src/backend/storage/ipc/waiteventset.c:172`, `src/backend/storage/ipc/sinval.c:39`, `src/backend/storage/ipc/procsignal.c:74` (`volatile sig_atomic_t pss_signalFlags[]` in shared memory).
  - Non-flag data written by handlers is `volatile` but not `sig_atomic_t`: `ProcDieSenderPid` is `volatile int` (`miscadmin.h:93`, set at `src/backend/tcop/postgres.c:3043`), and `timeout.c:30-32` uses `volatile bool` fields and `:79` a `volatile TimestampTz`, written while the alarm is disabled.
  - Local: areas D and E only; no signal handlers write variables in the other areas.
- **Check:** Every variable assigned inside a signal handler is `volatile`; a flag tested by mainline code is `volatile sig_atomic_t`. A plain `bool` set in a handler is a violation.
- **Applies when:** C code with signal handlers.
- **Don't apply when:** The language or runtime delivers signals synchronously.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-TYP-008: Use the project's integer names (`int8`...`int64`, `uint8`...`uint64`, `Size`) rather than the `<stdint.h>` names, write 64-bit literals with `INT64CONST`/`UINT64CONST`, and print 64-bit values with `INT64_FORMAT`/`PRId64`.

- **Rationale:** One spelling of integer widths across the code; the literal and format macros keep 64-bit code correct whichever of `long` or `long long` is 64 bits.
- **Evidence:**
  - `src/include/c.h:624-632`: "Historical names for types in <stdint.h>" (`typedef int32_t int32;` ...); `:637-642`: `INT64CONST`, `UINT64CONST`, `INT64_FORMAT`, `UINT64_FORMAT`; `:695`: `typedef size_t Size;`.
  - `src/include/port/pg_bitutils.h:330-334`, `src/port/pg_bitutils.c:142`: `UINT64CONST` literals.
  - Search, `intNN`/`uintNN` names against `intNN_t` names: area A dirs 105/0, B 354/0, C 92/0, D 271/0, E 83/0; `src/port` plus `src/include/port`, `c.h`, `postgres.h` 532/32, where the `_t` uses are the typedefs themselves, `Datum` (`postgres.h:70`), `pg_signal_info` (`c.h:1470-1471`), `char16_t`/`char32_t`, vendor intrinsics in the CRC files and a comment in imported `inet_net_ntop.c`.
  - `%ld`/`%lu` in in-scope code is applied to `long` values (rusage fields in `postgres.c:5189-5241`, millisecond counts in `proc.c:1640-1706`), not to `int64`.
  - Areas reached: A, B, C, D, E, F.
- **Check:** Search for `int64_t`, `uint32_t` and the like outside `c.h`'s typedefs, vendor intrinsics and imported code; search format strings for `%ld`/`%lld` applied to `int64`/`uint64` values. Either is a violation.
- **Applies when:** A long-lived C codebase wants one spelling of integer widths.
- **Don't apply when:** The project has standardised on `<stdint.h>` names from the start.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PG-TYP-009: Round sizes and addresses with the `TYPEALIGN` family (`MAXALIGN`, `BUFFERALIGN`, `CACHELINEALIGN`, the `_DOWN` forms) and check alignment with `AssertPointerAlignment`, not with ad-hoc mask arithmetic; declare page-sized local buffers as `PGAlignedBlock`.

- **Rationale:** Alignment values come from configure (`ALIGNOF_*`, `MAXIMUM_ALIGNOF`) and `pg_config_manual.h` (`ALIGNOF_BUFFER`, `PG_CACHE_LINE_SIZE`); one macro family keeps every calculation consistent with them. A bare `char buf[BLCKSZ]` may be under-aligned.
- **Evidence:**
  - `src/include/c.h:881-927`: the macro family and its power-of-two caveat; `:1205-1214` `PGAlignedBlock`: "Use this, not "char buf[BLCKSZ]"".
  - `src/include/pg_config_manual.h:113-119` `ALIGNOF_BUFFER`, `:208-217` `PG_CACHE_LINE_SIZE`.
  - `src/include/port/atomics.h:221`, `:239`, `:461`: `AssertPointerAlignment` on atomic operations; `src/port/pg_bitutils.c:110`: `TYPEALIGN(8, buf)` to test a pointer.
  - `src/backend/utils/mmgr/aset.c:108` (`MAXALIGN(sizeof(AllocBlockData))`), `src/backend/utils/mmgr/mcxt.c:1552`, `:1571` (`TYPEALIGN` for aligned allocations).
  - `src/backend/utils/hash/dynahash.c:257`, `:781-790`; `src/backend/lib/dshash.c:117`.
  - `src/backend/storage/ipc/shmem.c:406` (`CACHELINEALIGN(size)`); `src/backend/storage/ipc/shm_toc.c:278` (`BUFFERALIGN`).
  - Search for mask arithmetic on addresses (`& 7`, `& ~7`, `% 8 == 0`) in in-scope code: only the CRC loops `src/port/pg_crc32c_sse42.c:107`, `pg_crc32c_armv8.c:140`, `pg_crc32c_sb8.c:44` (`(uintptr_t) p & 7` to reach an aligned start); these are the exception.
  - Areas reached: A, B, D, F.
- **Check:** Search for `& ~7`, `& ~(sizeof(...)-1)`, `% 8 == 0` and similar on addresses or lengths outside the CRC kernels; use the macro instead. A local `char buf[BLCKSZ]` accessed as a page is a violation.
- **Applies when:** Code lays out memory by hand (allocators, shared memory, pages).
- **Don't apply when:** All allocation goes through a language runtime.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-TYP-010: Pass values through generic slots (SQL values, callback arguments, resource keys) as the 8-byte `Datum`, and convert only through the `DatumGetX()`/`XGetDatum()` functions, never by plain cast.

- **Rationale:** A fixed-width `Datum` removes platform differences in pass-by-value; named converters make every reinterpretation visible, floats go through a union, and `PointerGetDatum` rejects non-pointers at compile time.
- **Evidence:**
  - `src/include/postgres.h:59-70`: `typedef uint64_t Datum;`, "standardizing on Datum being exactly 8 bytes", "The functions below ... should be used to convert"; `:99-115`, `:201-215`: `static inline` scalar converters; `:463-473`: float conversion through a union; `:351-355`: `PointerGetDatum` uses `true ? (X) : NULL` "producing a compiler error if X is not a pointer".
  - `src/backend/utils/cache` has 247 converter calls; `src/backend/utils/fmgr` 49.
  - `src/include/storage/ipc.h:21`, `:70-73`: exit callbacks take a `Datum arg`; `src/backend/storage/ipc/dsm.c:172`, `:177`: `PointerGetDatum(seg)` as a resource-owner key; `src/backend/utils/resowner/resowner.c:394`: `DatumGetPointer(value)`.
  - `src/include/postmaster/bgworker.h:105`: `Datum bgw_main_arg`; `src/backend/utils/init/postinit.c:133`, `:348`: `CStringGetDatum`, `ObjectIdGetDatum` into syscache lookups.
  - Search: no cast of a non-zero value to `Datum` in in-scope `.c` files; the only bare form is the null literal `(Datum) 0`.
  - Areas reached: A (resowner), C (caches, fmgr), D (ipc, dsm), E (bgworker, postinit), F (postgres.h).
- **Check:** Search for `(Datum)` casts other than `(Datum) 0`, and for casts from `Datum` to scalar types, outside `postgres.h`; each should be a conversion call.
- **Applies when:** A runtime passes values of many types through one generic slot.
- **Don't apply when:** Values are strongly typed end to end.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-TYP-011: Wrap each atomic variable in a single-field struct (`pg_atomic_uint32 { volatile uint32 value; }`) and touch it only through the `pg_atomic_*` functions.

- **Rationale:** The struct makes plain `x++` or `x = y` on an atomic fail to compile, so all access goes through operations with stated barrier semantics. The 64-bit spinlock fallback can add fields without changing callers.
- **Evidence:**
  - `src/include/port/atomics/generic-gcc.h:90-93`, `:103-106`: struct wrappers, `alignas(8)` for u64; `src/include/port/atomics/arch-x86.h:61-64`; `src/include/port/atomics/fallback.h:25-29`: the simulated u64 adds `int sema`.
  - `src/include/port/atomics.h:218-224`: `pg_atomic_init_u32(volatile pg_atomic_uint32 *ptr, uint32 val)`.
  - `src/backend/storage/lmgr/lwlock.c:262`, `:675`: `pg_atomic_read_u32(&lock->state)`, `pg_atomic_init_u32`; 47 calls in `storage/lmgr`, 54 in `storage/ipc`.
  - `src/backend/tcop/postgres.c:3104`, `:3279`, `:3328`: `MyProc->pendingRecoveryConflicts` through `pg_atomic_*`.
  - `src/backend/utils/misc/injection_point.c:62`, `:86`, `:252-254`, `:292`.
  - Search: no `.value` access on the atomic fields named above outside `port/atomics*`.
  - Areas reached: D, E, F, G (`injection_point.c`).
- **Check:** Fields that need atomic access have the wrapper type; any `.value` access outside `src/include/port/atomics*` is a violation.
- **Applies when:** C code uses lock-free shared variables.
- **Don't apply when:** The language has typed atomics used consistently (`std::atomic`, `_Atomic`).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

## MAC: Macros and preprocessor

### PG-MAC-001: Write statement-like macros as `do { ... } while (0)`, make compiled-out stubs a single no-op (`do {} while (0)` or a `((void) ...)` expression), and give expression macros that need checks the comma form `(AssertMacro(c), expr)`.

- **Rationale:** The macro then behaves as one statement after an unbraced `if` and before `else`, and requires the trailing semicolon; disabled instrumentation still compiles and still reads as a statement. The comma forms let checks live inside macros used as expressions.
- **Evidence:**
  - `src/include/c.h:963-967`: `Assert` as `do { ... } while (0)`; `:969-977`: `AssertMacro`, "suitable for use in expression-like macros, for example: #define foo(x) (AssertMacro(x != 0), bar(x))"; `:949-950`: the compiled-out `Assert`/`AssertMacro` are `((void)true)`; `:1113-1138` `MemSet`; `:419-426` `pg_assume`; `:1334-1339` `unconstify` as `(StaticAssertVariableIsOfTypeMacro(...), (type) (expr))`.
  - `src/include/port/atomics/generic-gcc.h:47-51`: `pg_read_barrier_impl()`.
  - `src/include/utils/elog.h:144-153`: `ereport_domain`; `src/include/utils/memdebug.h:23-32`: every `VALGRIND_*` stub is `do {} while (0)` without `USE_VALGRIND`; `src/backend/utils/mmgr/portalmem.c:58-59`; `src/backend/utils/error/elog.c:178-185` `CHECK_STACK_DEPTH`.
  - `src/include/fmgr.h:150-158` `InitFunctionCallInfoData`; `src/backend/utils/cache/inval.c:191-196`; `src/backend/utils/cache/relcache.c:194-200`, `:214-233`; `src/include/funcapi.h:311-336` (SRF return macros).
  - `src/include/miscadmin.h:125-129` `CHECK_FOR_INTERRUPTS`; `src/include/storage/s_lock.h:376`, `:387`.
  - `src/include/utils/injection_point.h:35-39`: without `USE_INJECTION_POINTS` each hook is `((void) name)` or `(false)`.
  - Paired bracketing macros open the `do` in one macro and close it in the other (`src/include/storage/ipc.h:47-61`, `PG_ENSURE_ERROR_CLEANUP`/`PG_END_ENSURE_ERROR_CLEANUP`); that is the accepted form for begin/end pairs.
  - Areas reached: A, C, D, E, F, G.
- **Check:** A multi-statement or statement-like macro body starts with `do {` and ends with `} while (0)` with no trailing semicolon. A compiled-out variant that expands to nothing at all, or a bare `{ ... }` block, is a violation.
- **Applies when:** Writing C preprocessor macros used as statements, or stubs for optional facilities.
- **Don't apply when:** A `static inline` function can do the job, which postgres prefers for typed helpers.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MAC-002: Evaluate each macro argument once; prefer a `static inline` function when a macro would repeat an argument, and when a macro must evaluate an argument more than once, say so in its comment.

- **Rationale:** Arguments may be function calls or have side effects (`PG_GETARG_DATUM(i++)`); repeated evaluation causes bugs that are hard to see, and a warning is the minimum.
- **Evidence:**
  - `src/include/nodes/nodes.h:168-181`: `castNode` uses "an inline function when assertions are enabled, to avoid multiple evaluations of the ptr argument".
  - `src/include/lib/ilist.h:174-175`: an extra `end` field "to avoid multiple evaluations of arguments in the dlist_foreach() ... macros"; `src/include/nodes/pg_list.h:446-461`: `for_each_from` evaluates `lst` and `N` once through the inline `for_each_from_setup`.
  - `src/include/lib/stringinfo.h:226-234`: `appendStringInfoCharMacro`, "Caution: str argument will be evaluated multiple times".
  - `src/include/fmgr.h:231-232`: "it'd be nice if these could be macros, but I see no way to do that without evaluating the arguments multiple times, which is NOT acceptable"; `src/include/utils/rel.h:366`: "Note multiple eval of argument!"; `:657`: "Beware of multiple eval of argument".
  - `src/include/storage/ipc.h:44`: "the macro arguments are multiply evaluated, so avoid side-effects".
  - `src/include/c.h:1113-1120`: `MemSet` copies each argument into a local first.
  - Exceptions: `Max` and `Min` (`src/include/c.h:1091`, `:1097`) evaluate an argument twice with no warning.
  - Areas reached: B, C, D, F.
- **Check:** In a function-like macro, a parameter used more than once needs a multiple-evaluation warning in the comment, or the macro should be a `static inline` function.
- **Applies when:** Function-like macros are written in C.
- **Don't apply when:** The argument is guaranteed to be a simple identifier, as in the token-pasting loop macros.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MAC-003: Keep a closed list that several places expand (process types, LWLocks, shared-memory subsystems) in one X-macro header with no include guard, and expand it by defining the item macro, including the header and `#undef`-ing the macro straight after.

- **Rationale:** The enum, name table, function table and registration calls come from one list, so they cannot drift; adding an item is one line.
- **Evidence:**
  - `src/include/postmaster/proctypelist.h:6-8`: "The exact representation of a process type is determined by the PG_PROCTYPE macro, which is not defined in this file"; `:19`: "there is deliberately not an #ifndef PROCTYPELIST_H here".
  - Expanded at `src/backend/postmaster/launch_backend.c:179-184` (`child_process_kinds[]`), `src/backend/utils/init/miscinit.c:268-274` (`GetBackendTypeDesc` switch) and `src/backend/utils/error/elog.c:2395-2400` (process-type names for `log_min_messages`).
  - `src/include/storage/subsystemlist.h:16`: "there is deliberately not an #ifndef SUBSYSTEMLIST_H here"; expanded at `src/backend/storage/ipc/ipci.c:174-178` (registration calls) and `src/include/storage/subsystems.h:25-28` (extern declarations).
  - `src/include/storage/lwlocklist.h:5-11`: macros "not defined in this file"; expanded into an enum at `src/include/storage/lwlock.h:166-170` and into names at `src/backend/storage/lmgr/lwlock.c:137-143`, length checked at `:145-147`.
  - Areas reached: A (elog.c), D (ipci.c, lwlock.c), E (launch_backend.c, miscinit.c).
- **Check:** Each expansion site defines the item macro, includes the list and `#undef`s the macro immediately. Hand-maintained parallel arrays over the same items are a violation.
- **Applies when:** The same list must produce several artefacts (enum, string table, function table, calls).
- **Don't apply when:** The list is used in one place only.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-MAC-004: Index name tables by enum with designated initializers (`[ENUM_VALUE] = ...`) and assert their length against the enum at compile time.

- **Rationale:** Adding an enum value without updating its table fails the build instead of printing the wrong name.
- **Evidence:**
  - `src/backend/main/main.c:48-56` `DispatchOptionNames[] = { [DISPATCH_CHECK] = "check", ... }`; `:58-59` `StaticAssertDecl(lengthof(DispatchOptionNames) == DISPATCH_POSTMASTER, ...)`.
  - `src/backend/utils/misc/guc_tables.c:695-704` `GucContext_Names[]`, `:706-707` its assertion; also `:732`, `:791`, `:808`. Enum option arrays are positional but length-checked (`:125-132`, `bytea_output_options`, `+ 2` for the terminator).
  - `src/backend/storage/lmgr/lwlock.c:137-147`: `BuiltinTrancheNames[]` with `[id] =` initializers and a length assertion.
  - `src/backend/utils/cache/syscache.c:82-85`: generated `cacheinfo[]` (written by `src/backend/catalog/genbki.pl:828` as `[$syscache] = {`) checked with `StaticAssertDecl(lengthof(cacheinfo) == SysCacheSize, ...)`.
  - Exceptions: `src/backend/storage/lmgr/lock.c:111-122` `lock_mode_names[]` is positional with no check; `src/backend/storage/ipc/dsm_registry.c:95-100` uses designated initializers without an assertion.
  - Areas reached: C (syscache), D (lwlock), E (main, guc_tables).
- **Check:** An array indexed by an enum uses `[ENUM] =` initializers and a `StaticAssertDecl` on `lengthof`. A positional name array with no length check is a violation.
- **Applies when:** C tables run parallel to enums.
- **Don't apply when:** The table is generated from the same list as the enum (PG-MAC-003).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PG-MAC-005: Use compiler attributes and builtins only through the `pg_attribute_*`/`pg_*`/`likely` macros defined once in `c.h`, which fall back to nothing on compilers without them; give no fallback to attributes that change meaning (`aligned`, `packed`).

- **Rationale:** Code stays compilable on every supported compiler while getting warnings and code-generation hints where they exist; making semantic attributes fail on unknown compilers stops a silent layout change.
- **Evidence:**
  - `src/include/c.h:129-150`: `__has_attribute` shim and `pg_attribute_unused` with C23, GNU and empty variants; `:284-288`: "aligned and packed are not given default definitions because they affect code functionality; they *must* be implemented by the compiler"; `:303-328` `pg_always_inline`, `pg_noinline`; `:441-445` `likely`/`unlikely`.
  - `src/backend/utils/error/elog.c:341` `pg_attribute_cold`; `src/backend/utils/mmgr/slab.c:563` `pg_noinline`.
  - `src/backend/nodes/bitmapset.c:872` `unlikely(...)`.
  - `src/backend/storage/ipc/waiteventset.c:1343` `unlikely(...)`.
  - `src/backend/utils/misc/guc.c:264` `pg_attribute_printf(3, 4)`; `src/backend/postmaster/postmaster.c:1970` `unlikely(...)`.
  - `src/port/pg_crc32c_sse42.c:27-28` `pg_attribute_no_sanitize_alignment()`, `pg_attribute_target("sse4.2")`.
  - Search: `__attribute__`, `__builtin_expect` and `__declspec` in in-scope `.c` files: one hit, `src/backend/main/main.c:505-507`, a sanitizer attribute guarded by `#if __has_attribute(...)`. In `src/include` outside `c.h`, only the per-platform atomics and Windows headers.
  - Areas reached: A, B, D, E, F.
- **Check:** Search for `__attribute__`, `__declspec`, `[[...]]` and `__builtin_expect` outside `c.h` and the per-platform port headers; each needs a `pg_` macro instead, or at least a `__has_attribute` guard.
- **Applies when:** Code must build on more than one compiler or language standard.
- **Don't apply when:** The toolchain is pinned to a single compiler.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-MAC-006: Generate type-specialised code from a template header: the instantiating file `#define`s the documented parameter macros and includes the header, and the header `#undef`s every parameter and helper macro at its end.

- **Rationale:** One sort routine yields `pg_qsort`, `qsort_arg` and inlined comparators without copy-paste; undefining everything lets a file instantiate the template more than once.
- **Evidence:**
  - `src/include/lib/sort_template.h:11-63`: usage notes listing every `ST_*` parameter; `:419-447`: `#undef` of all `DO_*` and `ST_*` macros.
  - `src/port/qsort.c:7-13` and `src/port/qsort_arg.c:7-14`: two instantiations.
  - `src/include/lib/simplehash.h:26` usage notes; `:290-295`: "The rest of the file deliberately has no include guards, because it can be included with different parameters"; `:1197-1198` onward `#undef`s the `SH_*` parameters.
  - Local: area F (the instantiations in `src/port`); simplehash's users are outside this scope.
- **Check:** A template header documents its parameters at the top and `#undef`s each one at the bottom. A parameter that leaks past the include is a violation.
- **Applies when:** C code needs generic containers or algorithms without `void *` overhead.
- **Don't apply when:** The language has generics or templates.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-MAC-007: Redirect standard library names to project replacements with macros in the common port header (`#define snprintf pg_snprintf`, `#define qsort(a,b,c,d) pg_qsort(...)`), and `#undef` the redirect in the file that implements the replacement.

- **Rationale:** Every caller gets the controlled implementation without editing call sites, and third-party macros (libintl's `printf`) cannot capture the names; the implementing file needs the real symbol.
- **Evidence:**
  - `src/include/port.h:205-231`: undefines libintl's printf macros; `:260-267`: `#define vsnprintf pg_vsnprintf` ... `#define printf(...) pg_printf(__VA_ARGS__)`; `:273-278`: `#define strerror pg_strerror`, `#define strerror_r pg_strerror_r`; `:488-496`: "Callers should use the qsort() macro defined below instead of calling pg_qsort() directly", `#define qsort(a,b,c,d) pg_qsort(a,b,c,d)`.
  - `src/port/snprintf.c:102-110`: "Prevent recursion", `#undef vsnprintf` ...; `src/port/strerror.c:17-22`: "Within this file, "strerror" means the platform's function".
  - Local: area F.
- **Check:** A replaced function is redirected in one header every file includes. An implementation file that calls the platform function without `#undef`ing the redirect would recurse, which is a bug.
- **Applies when:** A project must replace a libc function everywhere, including in code it doesn't own.
- **Don't apply when:** Callers can be changed to call the replacement by name.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-MAC-008: Write test-only hooks as macros that expand to `((void) name)` when the build option is off, so call sites need no `#ifdef`, while the C entry points still exist and raise an error in builds without the feature.

- **Rationale:** Production builds pay nothing at the hook site, the argument stays referenced, and call sites read the same in every build. Keeping the functions as real symbols means extensions link against any build and fail loudly when the feature is missing.
- **Evidence:**
  - `src/include/utils/injection_point.h:30-40`: `INJECTION_POINT(name, arg)` maps to `InjectionPointRun` under `USE_INJECTION_POINTS`, else `((void) name)`; `IS_INJECTION_POINT_ATTACHED` becomes `(false)`.
  - `src/backend/utils/misc/injection_point.c:337-339`, `:394-396`, `:615-618`: each API function's `#else` branch is `elog(ERROR, "... not supported by this build")`, with a return to keep the compiler quiet.
  - `src/backend/tcop/postgres.c:1774`, `src/backend/utils/init/postinit.c:754`: call sites with no `#ifdef`.
  - `src/backend/utils/misc/injection_point.c:77-83`, `:421-430`: when built in but nothing is attached, the run path reads one atomic counter and returns.
  - Local: the injection-point facility (area G), with call sites in E.
- **Check:** An optional debugging hook's call site compiles unchanged with the option on or off, with no `#ifdef` around it; the off-build macro still mentions its argument.
- **Applies when:** Debug, trace or fault-injection hooks must cost nothing in production.
- **Don't apply when:** The hook must stay active in production; then it is a feature.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## PRT: Portability and configuration

### PG-PRT-001: Keep detection apart from decision: the build defines `HAVE_X` for what the platform or compiler offers and `USE_X` for what PostgreSQL has chosen; derive `USE_X` from `HAVE_X` in one place (`pg_config_manual.h` or the top of the implementing file) and test `USE_X` in code; define `HAVE_DECL_X` always as 0 or 1 and test it with `#if`.

- **Rationale:** A feature can exist yet be broken, unwanted or overridden; the derivation carries that judgement in one place, so turning a feature off is one edit. Always-defined `HAVE_DECL_` probes turn a misspelling into a `-Wundef` warning, and the two prefixes tell a reader whether a macro is a fact or a decision. Both build systems define the same macros, so C code does not care which ran.
- **Evidence:**
  - `src/include/pg_config_manual.h:134-142`: `#if HAVE_DECL_POSIX_FADVISE && defined(HAVE_POSIX_FADVISE)` defines `USE_POSIX_FADVISE`, "If necessary you can remove the #define here"; `:144-152` `USE_PREFETCH` from it; `:172-178` `USE_SSL` from `USE_OPENSSL`.
  - `src/port/pqsignal.c:66-72`: `USE_SIGACTION`, then `USE_SIGINFO` if `HAVE_SA_SIGINFO`; `src/include/c.h:1346-1347`: `USE_SSE2` from the target architecture.
  - `src/include/pg_config.h.in`: 165 `HAVE_` and 34 `USE_` symbols (`#undef` lines); `:112-114` vs `:405-406`: `HAVE_DECL_STRLCPY` ("to 1 ... and to 0 if you don't") vs `HAVE_STRLCPY`.
  - `meson.build:2922-2950`: `cdata.set10(varname, found, ...)` for every `HAVE_DECL_*`; `:956-981` ICU: option, dependency, `cdata.set('USE_ICU', 1)`; `:1116-1124`: `USE_LIBURING` for the dependency, `HAVE_IO_URING_QUEUE_INIT_MEM` for a probed function; `:506-507` with `configure.ac:240-241`, `:831-833`: `USE_ASSERT_CHECKING`, `USE_INJECTION_POINTS` from both builds; `meson.build` has 46 `cdata.set('HAVE_` and 36 `cdata.set('USE_`.
  - `src/include/storage/pmsignal.h:90-93`: `USE_POSTMASTER_DEATH_SIGNAL` from `HAVE_SYS_PRCTL_H`/`PR_SET_PDEATHSIG`; `src/include/storage/dsm_impl.h:26-39`: `USE_DSM_POSIX` from `HAVE_SHM_OPEN`, and `src/backend/storage/ipc/dsm_impl.c:73-108`, `:170-189` test only `USE_DSM_*`.
  - `src/include/port.h:472-486`, `src/include/c.h:1406`, `src/port/snprintf.c:354`: `#if !HAVE_DECL_...`. Search: no `#ifdef HAVE_DECL_` or `defined(HAVE_DECL_` in `src/include`, `src/port`, `src/backend`, `src/common` (10 `#if HAVE_DECL_` uses). `#if HAVE_<existence probe>` appears in scope only in imported NetBSD code (`src/port/mkdtemp.c:55`).
  - Exception: some policy is still keyed on a raw probe, e.g. the default flush-after values on `HAVE_SYNC_FILE_RANGE` (`src/include/pg_config_manual.h:160-168`).
  - Areas reached: D (pmsignal.h, dsm_impl), F (pg_config_manual.h, pqsignal.c, port.h), G (meson.build, configure.ac).
- **Check:** Code tests `USE_*` for "do we use this" and `HAVE_*` only for "is it available". Each `USE_` comes from an option or a selection and each `HAVE_` from a probe; both builds define the same set. `#ifdef HAVE_DECL_` is a violation, as is `#if HAVE_FOO` on an existence probe.
- **Applies when:** A build system probes the platform and the project makes policy on top of the results.
- **Don't apply when:** There is no probing; everything is hard-wired per target.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-PRT-002: Choose a platform implementation once, at the top of the file or header, by an `#if`/`#elif` chain ordered best-first that ends in a portable implementation, a stub reporting "not available", or `#error` for a mandatory facility; the rest of the code tests only the chosen selector.

- **Rationale:** One place shows which primitive is in use and why; the body never repeats platform tests. A portable fallback lets a new platform build first and optimise later, and an unsupported platform for a required facility fails at compile time instead of misbehaving.
- **Evidence:**
  - `src/backend/storage/ipc/waiteventset.c:82-101`: "for testing it can be useful to manually specify the used primitive"; chain over `HAVE_SYS_EPOLL_H`, `HAVE_KQUEUE`, `HAVE_POLL`, ending in `#error "no wait set implementation available"`; `:103-115`: the second selector, signalfd or self-pipe.
  - `src/include/storage/s_lock.h:534-568`, `:595-652`: per-architecture blocks define `HAS_TEST_AND_SET`, then a generic fallback, then `:656-657` `#error PostgreSQL does not have spinlock support on this platform`.
  - `src/include/port/atomics.h:10-20`: a new platform needs only a small core; `:66-117`: architecture header, then compiler header, then `#error` for required facilities (`:95-104`), then the spinlock `fallback.h` and `generic.h`; `src/include/port/atomics/generic.h:143-145`: `#error "No pg_atomic_test_and_set provided"`.
  - `src/include/port/pg_bitutils.h:43-65`: `__builtin_clz`, then MSVC `_BitScanReverse`, then a table loop; `:77-83`: a type-width chain ending in `#error`.
  - `src/port/explicit_bzero.c:19-73`: `memset_explicit`, `explicit_memset`, `memset_s`, Windows, then a volatile-function-pointer fallback; `src/port/pg_strong_random.c:53`, `:95`, `:137`: OpenSSL, Windows, `/dev/urandom`; `src/port/timingsafe_bcmp.c:32-41`: `CRYPTO_memcmp` or a constant-time loop; `src/port/pg_numa.c:28`, `:121-142`: libnuma or "Empty wrappers" stating NUMA is unavailable.
  - `src/include/c.h:1415-1423`, `:1428-1434`, `src/port/snprintf.c:567-573`, `:576-582`: `SIZEOF_*` chains end in `#error "cannot find integer type ..."`.
  - Exception: `src/backend/storage/ipc/dsm_impl.c:368` tests `__linux__` inside a function body for a fallocate quirk.
  - Local: areas D and F only; no in-scope file in the other areas carries a platform-selection chain.
- **Check:** Platform tests (`HAVE_*`, OS and CPU macros) appear in one selection block; the body uses only the derived selector. Every chain ends in a portable `#else`, a "not available" stub, or `#error` naming the missing facility, never a silent default.
- **Applies when:** Several implementations of one facility exist for different platforms or compilers.
- **Don't apply when:** There is only one platform and one compiler.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-PRT-003: Build each libc replacement source only when the probe reports the facility missing, and declare its prototype in the port header under the matching probe.

- **Rationale:** Platforms that have the function use theirs; the replacement exists for the rest without `#ifdef` blocks in every caller, and an unconditional prototype would clash with libc's declaration.
- **Evidence:**
  - `src/port/meson.build:66-79`, `:110-119`: `replace_funcs_neg` builds `strlcpy.c` and the others when `HAVE_<FUNC>` is false; `:85-105`, `:121-135`: `replace_funcs_pos` builds CRC variants when a `USE_*` is true.
  - `src/include/port.h:448-450` (`#ifndef HAVE_EXPLICIT_BZERO`), `:462-464` (`#ifndef HAVE_MKDTEMP`), `:476-478` (`#if !HAVE_DECL_STRLCPY`): guarded prototypes; the guard is the existence probe or the declaration probe for the same function.
  - `src/port/strlcpy.c:12-13`: "used on platforms that don't provide strlcpy()".
  - Local: area F (with its build file).
- **Check:** Each replacement file has a matching conditional in the build file and a guarded prototype. An unconditional build or prototype for a replacement is a violation.
- **Applies when:** A project backfills libc gaps.
- **Don't apply when:** The replacement supersedes libc everywhere (then PG-MAC-007).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-PRT-004: Dispatch CPU-specific code at run time through a function pointer that starts at a `*_choose` function, which detects the CPU on the first call, overwrites the pointer and forwards the call; when no run-time check is needed, declare a plain function instead of a pointer.

- **Rationale:** One binary runs on old and new CPUs; the pointer swap costs one detection, and builds that need no check pay no indirection.
- **Evidence:**
  - `src/port/pg_crc32c_sse42.c:166-193`: "This gets called on the first call. It replaces the function pointer"; `pg_comp_crc32c = pg_comp_crc32c_choose`.
  - `src/port/pg_popcount_x86.c:43-52`, `:70-111`: `pg_popcount_optimized = pg_popcount_choose`.
  - `src/include/port/pg_bitutils.h:282-295`: pointer only `#if defined(HAVE_X86_64_POPCNTQ) || ...`, else a plain extern, "no need for a function pointer"; `src/port/pg_bitutils.c:165-194`: the plain portable functions.
  - `src/include/port/pg_cpu.h:50-57`: `x86_feature_available()` runs `set_x86_features()` lazily.
  - Local: area F.
- **Check:** A run-time-dispatched function has one choose function that sets the pointer and calls through it. Callers never run CPUID themselves.
- **Applies when:** Hot code has CPU-specific fast paths and binaries are distributed.
- **Don't apply when:** Builds target a known CPU.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-PRT-005: Use project-chosen constants and `PG_`-named macros and types (`MAXPGPATH`, `PG_CACHE_LINE_SIZE`, `PG_NSIG`, `PG_BINARY`, `PG_IOLBF`, `pgsocket`) in place of platform values and spellings that differ, and record OS quirks as named macros in `src/include/port/<os>.h`.

- **Rationale:** Platform constants differ and some are huge (`NL_ARGMAX`); a pinned value makes behaviour and memory use the same everywhere. A platform variant chosen once in a base header keeps Linux-path code correct elsewhere, and a self-describing quirk macro beats a test on the OS name.
- **Evidence:**
  - `src/include/pg_config_manual.h:96-105`: `MAXPGPATH`, "MAXPATHLEN, MAX_PATH, PATH_MAX are all defined by different 'standards'"; `:208-217` `PG_CACHE_LINE_SIZE`; `:219-223` `PG_IO_ALIGN_SIZE`.
  - `src/port/snprintf.c:38-44`: "We used to use the platform's NL_ARGMAX here, but that's a bad idea ... the point of this module is to remove platform dependencies"; `src/port/pqsignal.c:58-64`, `:74-78`: `PG_NSIG` with static assertions.
  - `src/include/c.h:1389-1399` `PG_BINARY`, `PG_BINARY_R`/`W`/`A`; `src/include/port.h:27-36` `pgsocket`/`PGINVALID_SOCKET`; `:153-163` `EXE`, `DEVNULL`; `:401-413`: "Always use PG_IOLBF not _IOLBF directly".
  - `src/include/c.h:59`: `#include "pg_config_os.h" /* config from include/port/PORTNAME.h */`; `:1373-1379`: system-specific hacks "should be limited ... The port-specific header file is usually a better place"; `src/include/port/linux.h:3-14`: the EIDRM bug explained, `#define HAVE_LINUX_EIDRM_BUG`.
  - `src/backend/utils/cache/relcache.c:6264`, `:6281`: `MAXPGPATH` buffer, `PG_BINARY_R`; `:6724` `PG_BINARY_W`.
  - `src/backend/storage/ipc/waiteventset.c:570`: `pgsocket fd`; `src/port/noblock.c:25`.
  - `src/backend/utils/init/miscinit.c:1476`, `:1530`: `MAXPGPATH`, `O_RDWR | PG_BINARY`; `src/backend/postmaster/postmaster.c:1536` `PG_BINARY_R`.
  - Search: no `PATH_MAX`, `MAXPATHLEN` or `NL_ARGMAX` in in-scope code (one comment in `snprintf.c`).
  - `PG_BINARY` is added where a file is read or written as binary; text-mode `open` calls without it remain (`src/backend/utils/init/miscinit.c:1224`, `:1241`, `src/backend/utils/error/elog.c:2341`). OS-name tests remain for a few local quirks (`src/include/utils/elog.h:92`, `src/backend/storage/ipc/dsm_impl.c:368`, the ARM CPU-feature probes in `src/port`).
  - Areas reached: C (relcache), D (waiteventset), E (miscinit, postmaster), F.
- **Check:** Search for `PATH_MAX`, `MAXPATHLEN`, `NL_ARGMAX`, cache-line literals, `_IOLBF`, `"/dev/null"`, and `int` socket variables in project code; each should use the project constant or type. A widespread OS quirk tested by `__linux__` in general code rather than by a macro from `port/<os>.h` is a violation.
- **Applies when:** Behaviour or memory layout should not change from OS to OS, and the code is meant to stay portable even if one platform is primary.
- **Don't apply when:** The value must match the OS exactly (a kernel ABI), or a single platform is targeted and promised.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-PRT-006: Install signal handlers only through `pqsignal`, whose single wrapper handler saves `errno`, passes a platform-neutral `pg_signal_info`, and drops to the default action in a forked child that is not a postgres process; write every handler with the `SIGNAL_ARGS` signature, and reserve a signal in the postmaster with a dummy handler rather than ignoring it.

- **Rationale:** `pqsignal` gives one reliable semantics across platforms and hides `SA_SIGINFO` differences. Saving `errno` keeps interrupted code correct, and the `MyProcPid` check stops a child of `system()` from running postgres code against shared memory. A signal ignored in the postmaster stays ignored in a child until it installs its own handler, so an early arrival would be lost; a dummy handler avoids that.
- **Evidence:**
  - `src/port/pqsignal.c:82-91`: the wrapper's purpose, "This wrapper also handles restoring the value of errno"; `:113-118`: `if (unlikely(MyProcPid != (int) getpid())) { pqsignal(..., PG_SIG_DFL); raise(...); return; }`; `:202`, `:217`: the only `sigaction`/`signal` calls.
  - `src/include/c.h:1468-1483`: `pg_signal_info` and `#define SIGNAL_ARGS int postgres_signal_arg, const pg_signal_info *pg_siginfo`; `src/include/port.h:551-554`: `PG_SIG_DFL`, `PG_SIG_IGN`, `typedef void (*pqsigfunc) (SIGNAL_ARGS)`.
  - `src/backend/postmaster/postmaster.c:561`: `pqsignal(SIGUSR2, dummy_handler); /* unused, reserve for children */`; `src/backend/tcop/postgres.c:4300-4303`: "it's best not to use any signals that are SIG_IGNored in the postmaster ... Instead, make a dummy handler"; `src/backend/postmaster/bgworker.c:779`: `pqsignal(SIGINT, PG_SIG_IGN)`.
  - `src/backend/utils/init/miscinit.c:153`, `src/backend/utils/misc/timeout.c:493`.
  - `src/backend/storage/ipc/waiteventset.c:315`, `src/backend/storage/ipc/pmsignal.c:412`.
  - `src/test/modules/worker_spi/worker_spi.c:160-161`.
  - Search: no `signal(` or `sigaction(` call in in-scope code outside `src/port/pqsignal.c`; 95 `pqsignal(` calls in `src/backend/postmaster`, 10 in `postgres.c`.
  - Areas reached: D, E, F, G.
- **Check:** No direct `signal()`/`sigaction()` calls outside the wrapper; every handler uses `SIGNAL_ARGS`. A raw call, a handler with a bare `int` signature, or `SIG_IGN` in the postmaster for a signal children will use is a violation.
- **Applies when:** A multi-process server forks helpers and installs many handlers on several Unix variants.
- **Don't apply when:** A single-process program with one or two handlers uses `sigaction` directly and consistently.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-PRT-007: Write C11 without variable-length arrays, declarations mixed with code, `//` comments or universal character names, and use later or compiler-specific features only behind a probe with a fallback.

- **Rationale:** The code must build with any conforming C11 compiler on many platforms; probing for an extension and providing a fallback keeps it an optimisation, not a requirement. The compiler and pgindent enforce the banned features.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:910-933`: the C11 baseline, the banned features, and "Features from later revisions of the C standard or compiler specific features can be used, if a fallback is provided".
  - `meson.build:2221-2222`: `-Werror=vla`, "Really don't want VLAs"; `:2263-2269`: `-Wdeclaration-after-statement`, with a `-Wno-` form kept for imported code.
  - `meson.build:3046-3062`: probes `typeof`/`__typeof__` and defines `HAVE_TYPEOF`; `src/tools/pgindent/pgindent:251-252`: `//` comments rewritten to `/* */`.
  - `src/include/c.h:384-388`: `pg_integer_constant_p` only when `HAVE__BUILTIN_CONSTANT_P`; `:1066-1076`: size-only fallback for `StaticAssertVariableIsOfType` without `__builtin_types_compatible_p`.
  - `src/include/utils/elog.h:143-153`: `ereport_domain` uses `pg_integer_constant_p` only under `HAVE_PG_INTEGER_CONSTANT_P`, with a plain form in the `#else`.
  - Search: no `//` comment in in-scope C code (one inside a block comment, `src/backend/storage/lmgr/condition_variable.c:88`).
  - Declarations in a `for` initialiser are used (`src/backend/utils/misc/injection_point.c:253`, `src/test/modules/test_dsa/test_dsa.c:46`); they are not what the ban on intermingled declarations targets.
  - Areas reached: G (stated and enforced), A (elog.h fallback), F (c.h probes); the `//` search covers all areas.
- **Check:** Build with `-Werror=vla -Wdeclaration-after-statement`; grep for `__builtin_`, `typeof` and C23 features used outside a probe-guarded wrapper, and for `//` comments.
- **Applies when:** C code must build on several compilers and platforms.
- **Don't apply when:** The project is pinned to one compiler and version.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-PRT-008: Keep a fixed, documented warning set (`-Wall` plus chosen extras such as missing prototypes and annotated fall-through), and have CI build warning-free with warnings as errors on more than one compiler and with assertions both on and off.

- **Rationale:** Warnings are useful only if the tree is clean; a curated set avoids the noise of `-Wextra`; building with gcc and clang, with and without assertions, catches warnings that show up in one configuration only.
- **Evidence:**
  - `meson.build:2219-2238`: common and C-only warning lists, each with a reason; `:2245-2256`: `-Wimplicit-fallthrough=5`, which requires an attribute, met by `pg_fallthrough` (`src/include/c.h:156-161`, used at `src/backend/utils/misc/guc.c:3456`, `src/backend/tcop/postgres.c:3949`, `src/port/snprintf.c:465`).
  - `meson.build:2301-2306`: what `-Wextra` would need; `:2387-2389`: "the other warning levels are not useful with PostgreSQL source code".
  - `.github/workflows/pg-ci.yml:1183-1188`: the CompilerWarnings job builds "with both gcc and clang without warnings, with various combinations of cassert/dtrace flags"; `:1236`: `-Dwerror=true`.
  - Local: build and CI configuration (area G).
- **Check:** Find the project's warning flags and CI matrix: is there one stated set, and does CI fail on any warning in each compiler and assertion configuration?
- **Applies when:** C/C++ projects that build on more than one compiler.
- **Don't apply when:** Third-party code is vendored unchanged; give it explicit `-Wno-` exemptions instead.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## INV: Invariants and assertions

### PG-INV-001: State preconditions in the function comment and check them with `Assert` at entry (debug builds only); use a runtime check that raises an error only where a mistake is likely or the bad state is reachable in production, with a comment saying which.

- **Rationale:** The comment is the contract and the assertion enforces it in assert-enabled builds, which the regression suites use, at no cost in production. Runtime checks are kept for the cases where a bad caller is probable.
- **Evidence:**
  - `src/include/c.h:947-949`: `Assert` expands to nothing without `USE_ASSERT_CHECKING`; `:963-967` calls `ExceptionalCondition` otherwise.
  - `src/backend/utils/mmgr/aset.c:403-406`: "Once these were regular runtime tests and elog's, but in practice Asserts seem sufficient"; `:1191-1195`: "for speed reasons we just Assert"; `src/backend/utils/mmgr/slab.c:880-887`: "We use a test-and-elog, not just Assert, because it seems highly likely that we're here in error"; `src/backend/utils/mmgr/portalmem.c:398-402`: "For safety, this is a runtime test not just an Assert".
  - `src/include/lib/ilist.h:446-454`: "Remove and return the first node from a list (there must be one)" with `Assert(!dlist_is_empty(head))`; `src/backend/lib/pairingheap.c:139-146`; `src/common/stringinfo.c:38-43`: "The valid range for 'initsize' is 1 to MaxAllocSize" with the matching Assert.
  - `src/backend/utils/cache/catcache.c:911-918`: "We check this via Assert rather than a full runtime check because the values will be coming from constant tables"; `:1692-1694` handle checks at entry.
  - `src/backend/storage/ipc/dsm_impl.c:164-166`: the argument contract asserted at entry.
  - `src/backend/postmaster/bgworker.c:443` "must be invoked only in the postmaster"; `src/backend/postmaster/launch_backend.c:211` `Assert(IsPostmasterEnvironment && !IsUnderPostmaster)`; `src/backend/postmaster/auxprocess.c:54` `Assert(GetProcessingMode() == InitProcessing)`: the process role or start-up phase a function needs is stated and asserted.
  - `src/include/port/pg_bitutils.h:38-44`: "word must not be 0" with `Assert(word != 0)`; `src/include/port/atomics.h:375-384`: "sub_ may not be INT_MIN" with the Assert; `src/port/pqsignal.c:166-167`.
  - Areas reached: A, B, C, D, E, F.
- **Check:** Each "must" in a function comment has a matching `Assert` in the body, and each argument `Assert` is explained by the comment. A runtime `elog(ERROR)` for an internal condition, or an `Assert` on a condition reachable from outside, carries a comment justifying the choice. User input is always validated at run time.
- **Applies when:** internal APIs have preconditions that callers are trusted to meet and there is an assert-enabled build.
- **Don't apply when:** inputs are untrusted; validate and report instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-INV-002: Pin compile-time facts (layout, bit widths, table lengths against their enums) with static assertions next to the code that depends on them.

- **Rationale:** Header sizes, bit layouts and enum-indexed tables are relied on by pointer arithmetic and indexing; a static assertion breaks the build instead of corrupting memory, on every platform rather than only in assert builds.
- **Evidence:**
  - `src/include/c.h:1005-1015`: `StaticAssertDecl` is a plain wrapper over C11 `static_assert` (new code may use `static_assert` directly); `:1017-1022`: `StaticAssertStmt` is deprecated; `StaticAssertExpr` serves expressions (`:1039`).
  - `src/backend/utils/mmgr/aset.c:397-398`: chunk header size must be MAXALIGNed; `src/backend/utils/resowner/resowner.c:94-95`: hash size against array size.
  - `src/backend/utils/cache/syscache.c:84-85`: `lengthof(cacheinfo) == SysCacheSize`; `src/backend/utils/cache/inval.c:1757-1758`: "MAX_BACKENDS_BITS is too big for inval.c".
  - `src/backend/storage/lmgr/lwlock.c:111-118`: lock-state bit layout; `:145-146`: tranche names against the enum; `src/backend/storage/lmgr/deadlock.c:195-196`.
  - `src/backend/utils/misc/guc_tables.c:131-132`: option table length against its enum (14 such assertions in that file).
  - `src/port/pqsignal.c:75-78`: common signals are below `PG_NSIG`.
  - Areas reached: A, C, D, E, F.
- **Check:** Each array indexed by an enum, each packed field sized from a constant, and each size relationship stated in a comment ("must be", "at least") has a static assertion where the compiler can evaluate it.
- **Applies when:** code depends on constant relationships the compiler can check.
- **Don't apply when:** the fact is only known at run time.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-INV-003: Mark variables read only by assertions `PG_USED_FOR_ASSERTS_ONLY`, and fence assertion-only loops and helper functions with `#ifdef USE_ASSERT_CHECKING`, giving helpers a no-op inline twin.

- **Rationale:** Production builds pay nothing and raise no unused-variable warnings, callers can invoke check helpers unconditionally, and single assert-only variables stay in ordinary code where both builds compile them.
- **Evidence:**
  - `src/include/c.h:241-250`: `PG_USED_FOR_ASSERTS_ONLY` is empty with assertions and `pg_attribute_unused()` without.
  - `src/backend/utils/misc/injection_point.c:169-172`: `bool found PG_USED_FOR_ASSERTS_ONLY;` then `Assert(found)`; `src/backend/utils/mmgr/aset.c:577`; `src/backend/storage/lmgr/proc.c:1079`; `src/backend/utils/cache/syscache.c:89`.
  - `src/include/utils/relcache.h:40-47`: `AssertCouldGetRelation` is extern under `USE_ASSERT_CHECKING` and an empty `static inline` otherwise.
  - `src/backend/nodes/list.c:60-81`: `check_list_invariants` under `USE_ASSERT_CHECKING`, else `((void) 0)`; `src/backend/storage/ipc/shm_toc.c:190-194`: a duplicate-key loop fenced the same way.
  - `src/include/c.h:364-375`: `pg_unreachable()` becomes `abort()` in assert builds, and `ereport` uses it (`src/include/utils/elog.h:151-152`); `pg_assume` (`c.h:404-431`) is defined the same way but not used in the in-scope files.
  - Search over the in-scope `.c` files: 18 `PG_USED_FOR_ASSERTS_ONLY` uses in 11 files across A, B, C, D, E and G; `#ifdef USE_ASSERT_CHECKING` blocks in 12 files across B, C, D and E.
  - Areas reached: A, B, C, D, E (F defines the markers).
- **Check:** A variable declared only to feed an `Assert` carries the marker rather than an `#ifdef` or a `(void) var;` cast; loops and functions that exist only to check something sit inside `USE_ASSERT_CHECKING`, with a stub for non-assert builds when callers are unconditional. An `Assert` with side effects is a violation.
- **Applies when:** the project has a separate assert-enabled build.
- **Don't apply when:** the check guards untrusted input, which needs a runtime error.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-INV-004: Give each object type a validity test (an `XIsValid` macro on its node tag, or a magic number) and each container an invariant checker, and assert it at the entry of operations in assert builds.

- **Rationale:** Cheap tag and invariant checks catch a wrong or freed pointer at the call that receives it, instead of far away; release builds pay nothing.
- **Evidence:**
  - `src/backend/utils/mmgr/aset.c:200-201`: `#define AllocSetIsValid(set) ((set) && IsA(set, AllocSetContext))`; `src/backend/utils/mmgr/mcxt.c:588` and `:1396`: `Assert(MemoryContextIsValid(context))` at entry.
  - `src/backend/nodes/bitmapset.c:74-95`: `bms_is_valid_set` checks the tag ("pfree'd pointer, maybe?") and trailing zeros, asserted at the top of functions such as `:127`; `src/backend/nodes/list.c:60-81`: `check_list_invariants`.
  - `src/backend/lib/dshash.c:291`, `:332`, `:373` and six more: `Assert(hash_table->control->magic == DSHASH_MAGIC)` at entry.
  - `src/include/lib/ilist.h:125-129`: a costlier checker is off "even when USE_ASSERT_CHECKING" and enabled separately.
  - `src/backend/utils/cache/catcache.c:1693`, `:2136`: `CT_MAGIC`/`CL_MAGIC` asserted on handles passed in.
  - Search over A's in-scope files: 26 `Assert(MemoryContextIsValid(` and per-allocator `Assert(<Type>IsValid(` uses in each allocator.
  - Areas reached: A, B, C.
- **Check:** Public functions taking a handle begin with an assertion of its validity test or magic number; container operations call the container's checker. A disabled checker compiles to a void expression so its arguments still count as used.
- **Applies when:** objects are passed around as untyped or loosely typed pointers.
- **Don't apply when:** the type system already guarantees the handle's kind.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-INV-005: Act on cancel and terminate requests only at `CHECK_FOR_INTERRUPTS()` points; signal handlers just set flags, and code that must not be interrupted holds interrupts with counted, asserted pairs (acquiring an LWLock does so automatically).

- **Rationale:** Data structures are not consistent at arbitrary instants, so handlers record the request and the main code polls at known-safe points. The holdoff counter lets a caller suppress a subroutine's `CHECK_FOR_INTERRUPTS`, and LWLock holders cannot be cancelled mid-update of shared memory.
- **Evidence:**
  - `src/include/miscadmin.h:38-47`: "we can't respond to the interrupt instantaneously ... the signal handlers set flags that are checked periodically"; `:125-129` `CHECK_FOR_INTERRUPTS()`; `:136-142` `HOLD_INTERRUPTS()`/`RESUME_INTERRUPTS()`, the latter asserting the count is positive.
  - `src/backend/tcop/postgres.c:3369-3370`: `ProcessInterrupts` returns at once while interrupts are held or in a critical section.
  - `src/backend/utils/misc/timeout.c:371` and `:452`: the SIGALRM handler's work is bracketed by `HOLD_INTERRUPTS()`/`RESUME_INTERRUPTS()`; `src/backend/postmaster/bgworker.c:1235`: a wait loop starts with `CHECK_FOR_INTERRUPTS()`.
  - `src/backend/storage/lmgr/README:39-45`: LWLock acquisition holds off cancel and die interrupts until release; `src/backend/storage/lmgr/lwlock.c:1184-1189`: `HOLD_INTERRUPTS()` in `LWLockAcquire`; `:1866-1876`: `LWLockReleaseAll` adds one hold per release to keep the count balanced; `src/backend/storage/lmgr/proc.c:823` and `:877`; `src/backend/storage/ipc/dsm.c:821`.
  - `src/backend/utils/mmgr/mcxt.c:1322-1331`: the memory-context logging handler only sets flags, and the work runs from `CHECK_FOR_INTERRUPTS()` (`:1339`); `src/backend/utils/error/elog.c:540-547`: error recovery resets the holdoff counters.
  - Areas reached: A, D, E.
- **Check:** Long loops and waits call `CHECK_FOR_INTERRUPTS()`; signal handlers do no real work; every `HOLD_INTERRUPTS()` has a matching `RESUME_INTERRUPTS()` on every normal exit path (error recovery resets the count). Expecting `CHECK_FOR_INTERRUPTS()` to act while an LWLock is held is a misunderstanding.
- **Applies when:** asynchronous cancel requests arrive by signal while code updates shared or complex state.
- **Don't apply when:** cancellation is cooperative by design, with no signal handlers.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-INV-006: Assert that set-once state is still unset when it is set, and valid when it is read.

- **Rationale:** Start-up runs many one-shot initialisers; a second call or a read before initialisation is a bug that should fail loudly in assert builds.
- **Evidence:**
  - `src/backend/utils/init/postinit.c:568` `Assert(MaxBackends == 0)`; `:593-594` "Should be initialized only once." `Assert(FastPathLockGroupsPerBackend == 0)`.
  - `src/backend/utils/init/miscinit.c:286-287` "This should happen only once per process" `Assert(!DatabasePath)`; `:557-558` "call only once"; `:472` `GetUserId` asserts `OidIsValid(CurrentUserId)`.
  - `src/backend/utils/init/postinit.c:1498-1499` and `:1521-1522`: a runtime `elog(ERROR)` for out-of-order or repeated calls where assertions are not enough.
  - `src/backend/utils/cache/syscache.c:115` `Assert(!CacheInitialized)` in `InitCatalogCache`, set at `:165`, asserted true at `:185` in phase 2.
  - `src/backend/storage/ipc/latch.c:39`: `Assert(LatchWaitSet == NULL)` in `InitializeLatchWaitSet`; `src/backend/storage/ipc/procsignal.c:250`: `Assert(MyProcSignalSlot != NULL)` before use.
  - Areas reached: C, D, E.
- **Check:** Initialisers of process-lifetime values assert the old value is the "unset" sentinel; getters assert the value is set. An initialiser that silently overwrites is a violation.
- **Applies when:** a process has one-shot initialisation of global state.
- **Don't apply when:** the value is legitimately reassigned during the process's life.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-INV-007: Give a configuration variable's C definition either no initializer or the same value as its declared default, and check that under assertions at start-up.

- **Rationale:** Readers look at the C definition to learn the default; if it disagrees with the parameter table's boot value they are misled. An assert-build check compares the two for every parameter.
- **Evidence:**
  - `src/backend/utils/misc/guc.c:1299-1311`: the check exists "to prevent anybody looking at the C declarations of these GUCs from being fooled by mismatched values", with the allowed values per type; `:1312` under `USE_ASSERT_CHECKING`; `:1432` `Assert(check_GUC_init(hentry->gucvar))`; `:1386-1392`: the same routine checks flag combinations.
  - `src/backend/utils/init/globals.c:133` `int work_mem = 4096;` matching `src/backend/utils/misc/guc_parameters.dat:3648` `boot_val => '4096'`; `globals.c:145` `MaxConnections = 100` matching `guc_parameters.dat:1981`.
  - `src/backend/postmaster/postmaster.c:242` `int AuthenticationTimeout = 60;` matching `guc_parameters.dat:119`.
  - Local: the configuration system (E).
- **Check:** For each parameter, the C initializer is zero, NULL or false, or equals the declared default.
- **Applies when:** settings have both a C variable and a declared default in a table.
- **Don't apply when:** defaults live in one place only.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## CTL: Function shape and control flow

### PG-CTL-001: Move an object through its guarded lifecycle states only through named transition functions that test the current state at run time and carry the side effects of the change; code does not assign those states directly.

- **Rationale:** Centralised transitions keep side effects (cleanup hooks, subtransaction stamps) with the state change, and the runtime test catches misuse reachable from SQL.
- **Evidence:**
  - `src/backend/utils/mmgr/portalmem.c:393` "NOTE: never set portal->status = PORTAL_ACTIVE directly; call this instead"; `:398-404` a runtime check (not just an Assert) raising `ERRCODE_OBJECT_NOT_IN_PREREQUISITE_STATE`, then the transition and `activeSubid` stamp.
  - `src/backend/utils/mmgr/portalmem.c:412-433` `MarkPortalDone` asserts ACTIVE, sets DONE, then runs and clears the cleanup hook; `:440-447` `MarkPortalFailed` the same for FAILED.
  - `src/backend/utils/resowner/resowner.c:465-466`, `:578-579` `ResourceOwnerEnlarge`/`ResourceOwnerForget` refuse to run once `owner->releasing` is set.
  - Scope of the rule: `rg 'status = PORTAL_'` finds the ACTIVE, DONE and FAILED assignments only inside `MarkPortal*`; the set-up states are assigned directly by the code that prepares the portal (`portalmem.c:211` NEW, `:303` DEFINED, and READY in `src/backend/tcop/pquery.c:610`).
  - Local: area A.
- **Check:** Assignments of the guarded states (those whose setter carries a "never set ... directly" note) appear only inside their transition functions.
- **Applies when:** an object has a lifecycle status whose transitions have preconditions or side effects.
- **Don't apply when:** plain flags with no transition rules.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-CTL-002: When building a cache entry reads catalogs (and so may process invalidations), register the build in an in-progress stack or list that invalidation can mark, and rebuild in a retry loop if it was marked.

- **Rationale:** An invalidation that arrives mid-build applies to an entry not yet in the cache; without the marker the stale entry would be inserted and kept.
- **Evidence:**
  - `src/backend/utils/cache/catcache.c:44-61` the `CatCInProgress` stack: "Cache invalidation marks any matching entries in the stack as dead"; `:1589-1620` `do { ... } while (stale);` restarts the scan when entry creation reports staleness.
  - `src/backend/utils/cache/relcache.c:161-177` `in_progress_list`: "RelationBuildDesc() loops until it finishes without accepting a relevant invalidation. (Most invalidation consumers don't do this.)"; `:1160` `retry:`; `:1339-1350` "If an invalidation arrived mid-build, start over ... goto retry".
  - Local: the two main caches of area C.
- **Check:** A cache build path that does catalog access pushes an in-progress record before the first catalog read, checks it after the last, and loops (or reports stale) if it was invalidated.
- **Applies when:** a cache entry is built from reads that can accept invalidation messages.
- **Don't apply when:** builds that read no catalogs, or callers that tolerate one stale use.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-CTL-003: Write every sleep as a loop that tests its condition, calls `WaitLatch` with a postmaster-death flag and a wait-event code, calls `ResetLatch`, and runs `CHECK_FOR_INTERRUPTS()` before testing again; never test for new work between `WaitLatch` and `ResetLatch`.

- **Rationale:** The fixed order closes the lost-wakeup race, keeps the process cancellable while waiting, makes orphaned processes exit when the postmaster dies, and shows the wait in monitoring.
- **Evidence:**
  - `src/include/storage/latch.h:41-69` the two allowed loop shapes (reset before the test, or wait then reset) and "What must be avoided is placing any checks for asynchronous events after WaitLatch and before ResetLatch, as that creates a race condition."
  - `src/backend/storage/ipc/latch.c:177-180` `Assert(!IsUnderPostmaster || (wakeEvents & WL_EXIT_ON_PM_DEATH) || (wakeEvents & WL_POSTMASTER_DEATH))`.
  - `src/backend/storage/ipc/shm_mq.c:1020-1027`, `:1166-1173`, `:1255-1262` the exact sequence; `src/backend/storage/lmgr/condition_variable.c:165`, `:168`, `:198` the same.
  - `src/backend/postmaster/bgworker.c:1235-1252` `WaitForBackgroundWorkerStartup`: `CHECK_FOR_INTERRUPTS()` at the top of the loop, `WaitLatch(..., WL_LATCH_SET | WL_POSTMASTER_DEATH, ..., WAIT_EVENT_BGWORKER_STARTUP)`, returning `BGWH_POSTMASTER_DIED` on that event, then `ResetLatch`.
  - `src/test/modules/worker_spi/worker_spi.c:215-229` "Background workers mustn't call usleep() or any direct equivalent", then `WaitLatch(... WL_EXIT_ON_PM_DEATH ...)`, `ResetLatch`, `CHECK_FOR_INTERRUPTS`; `src/test/modules/test_shm_mq/setup.c:291-298`, `src/test/modules/test_shm_mq/test.c:243-246` the same.
  - `src/port/pgsleep.c:33-38` "It's not a good idea to use long sleeps in the backend ... Better practice is to use WaitLatch() with a timeout".
  - Areas reached: D, E, G (F states it).
- **Check:** Each `WaitLatch` call has a postmaster-death bit and a `WAIT_EVENT_*`, `ResetLatch` follows (or precedes the condition test), and `CHECK_FOR_INTERRUPTS` runs before the next condition test. A `pg_usleep` loop waiting for another process is a violation.
- **Applies when:** a process sleeps waiting for another process to signal it.
- **Don't apply when:** the wait is a bounded spin on a spinlock, or a short fixed delay in start-up code.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-CTL-004: When several locks of one kind must be held at once, acquire them in fixed ascending order (partition number).

- **Rationale:** A global acquisition order prevents LWLock deadlocks, which have no detector. The lock manager also releases in descending order, so it never wakes a waiter that still cannot get its full set and avoids quadratic work in `LWLockRelease`.
- **Evidence:**
  - `src/backend/storage/lmgr/README:241-243` "any backend needing to lock more than one partition at once must lock them in partition-number order".
  - `src/backend/storage/lmgr/proc.c:1866-1876` ascending acquire; `:1931-1940` descending release, with both reasons stated.
  - `src/backend/storage/lmgr/lock.c:3936-3937`/`:3980-3981`, `:4054-4055`/`:4079-4080`, `:4200-4201`/`:4259-4260` loops over `LockHashPartitionLockByIndex(i)` in the same shape.
  - `src/backend/lib/dshash.c:897-900` resizing takes all partition locks in ascending order. Exception: dshash releases them in ascending order too (`:927-928`, `:964-965`), so reverse release is a lock-manager practice only.
  - Local: areas D and B.
- **Check:** A loop that takes more than one lock of a partitioned set runs the index upward. Taking partition locks in hash order or data order is a violation.
- **Applies when:** a lock is split into partitions that some operations must take together.
- **Don't apply when:** at most one lock of the kind is ever held at a time.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-CTL-005: Switch over an internal enum with a case per member and no `default`, use `default: elog(ERROR, "unrecognized ...")` only for values that may be out of range, and mark intended fall-through with `pg_fallthrough`.

- **Rationale:** Without a default the compiler warns when an enum member is added and not handled. Values from callers, parse trees or plain integers that may be bogus get an explicit internal error.
- **Evidence:**
  - `src/backend/utils/misc/guc.c:788` `switch (gconf->vartype)` over all five `PGC_*` types, no default; `:2055` over `GucAction`; `:3383` over `GucContext`.
  - `src/backend/postmaster/postmaster.c:2775` `switch (pmState)` lists every `PM_*` state; `src/backend/tcop/backend_startup.c:318` `switch (cac)` covers every `CAC_*`.
  - `src/backend/storage/ipc/procsignal.c:584-592` `switch (type)` over `ProcSignalBarrierType`, no default; `src/backend/storage/ipc/shmem.c:577-589` over `request->kind`.
  - `src/backend/utils/cache/lsyscache.c:2693-2706` `switch (which_func)` over the I/O function kinds, no default.
  - `src/port/path.c:458` `switch (state)`; `src/port/snprintf.c:948` `switch (argtypes[i])`, both no default.
  - `src/backend/utils/hash/dynahash.c:969` `switch (action)` with no default, then `:1052` `elog(ERROR, "unrecognized hash action code: %d", (int) action);` after the switch for out-of-range callers.
  - Out-of-range values: `src/backend/utils/misc/timeout.c:664-666` `default: elog(ERROR, "unrecognized timeout type %d", ...)`; `src/backend/utils/misc/guc_funcs.c:326-328` "unrecognized node type"; switches on plain integers (error levels in `src/backend/utils/error/elog.c:2972`, the `dynamic_shared_memory_type` setting in `src/backend/storage/ipc/dsm_impl.c:168`) keep a default.
  - Fall-through: `src/include/c.h:153-161` defines `pg_fallthrough`; used at `src/backend/utils/misc/guc.c:3456`, `src/backend/utils/misc/guc_funcs.c:144`, `src/backend/postmaster/postmaster.c:632`.
  - Areas reached: B, C, D, E, F.
- **Check:** Enum switches have no default unless the value can come from outside; fall-through between non-empty cases has `pg_fallthrough`. Violation: `default: break;` hiding unhandled enum members, or silent fall-through.
- **Applies when:** C/C++ code with enums and switch warnings enabled.
- **Don't apply when:** languages with built-in exhaustive matching.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PG-CTL-006: Use `goto` only forward to a labelled exit block for shared failure, cleanup or fallback handling (`fail:`, `bad_format:`, `no_match:`, `reject:`), or backward to a label at the top of the function or loop (`retry:`, `restart:`, `loop:`) to redo the operation.

- **Rationale:** One exit block sets the failure state or frees resources once. A backward jump to the top restarts an operation after a race or `EINTR`, or replaces tail recursion in a sort without adding stack.
- **Evidence:**
  - `src/port/snprintf.c:527-528`, `:729` `goto bad_format;` → `:739-741` `bad_format: errno = EINVAL; target->failed = true;`; `:1224-1225` `goto fail;` → `:1262-1263` `fail:`.
  - `src/port/path.c:775-776` `goto no_match;` → `:802-804` copy and canonicalise `target_path`.
  - `src/backend/utils/error/elog.c:2435-2517` five `goto lmm_fail;` → `:2527-2530` free and `return false`.
  - `src/backend/utils/misc/guc.c:1677-1869` seven `goto fail;` → `:1882-1885` `fail: free(configdir); return false;`; `src/backend/tcop/backend_startup.c:459-486` `goto reject;` → `:489`.
  - `src/backend/storage/lmgr/proc.c:1938-1940` `check_done:` before the lock-release loop.
  - Backward: `src/backend/storage/ipc/waiteventset.c:1911-1917` `retry:` around `write()` on `EINTR`; `src/backend/lib/dshash.c:459`, `:494` `restart:` after a resize; `src/backend/utils/cache/relcache.c:1160`, `:1349` `retry:` after a mid-build invalidation; `src/backend/tcop/backend_startup.c:529`, `:678` `retry:` after SSL/GSS negotiation.
  - `src/include/lib/sort_template.h:310`, `:400-404` `loop:` and "Iterate rather than recurse to save stack space ... goto loop;".
  - Areas reached: A, B, C, D, E, F.
- **Check:** Every `goto` jumps forward to a cleanup, failure or fallback label near the end of the function, or backward to a retry/loop label at the top of the operation. Backward jumps into the middle of logic, or forward jumps between unrelated blocks, are violations.
- **Applies when:** C functions with several failure points that share cleanup, or operations that must restart from the top.
- **Don't apply when:** the language has exceptions, `defer` or RAII, or the retry reads more clearly as a loop.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

## STA: State and reentrancy

### PG-STA-001: In a signal handler only set `volatile sig_atomic_t` flags and the process latch; do the work later in the main loop, naming the handler side `Handle<X>Interrupt` and the deferred side `Process<X>`, and mark every function that runs in a handler with a comment saying so.

- **Rationale:** Almost nothing in the server is async-signal-safe (`elog`, `palloc`, locks). Setting a flag and the latch wakes the main loop, which acts where locks, allocation and errors are allowed. The few exceptions (crash exit, pre-authentication exit) are documented.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:986-1004` handlers "may only call async-signal safe functions ... and access variables of type volatile sig_atomic_t"; "In most cases signal handlers should do nothing more than note that a signal has arrived, and wake up code running outside of the handler using a latch", with the `handle_sighup` example.
  - `src/backend/utils/mmgr/mcxt.c:1322-1331` "All the actual work is deferred to ProcessLogMemoryContextInterrupt(), because we cannot safely emit a log message inside the signal handler"; the body sets two flags.
  - `src/backend/storage/ipc/sinval.c:39` `volatile sig_atomic_t catchupInterruptPending`; `:154-164` `HandleCatchupInterrupt` "is called by a SIGNAL HANDLER" and sets the flag; `:173` `ProcessCatchupInterrupt` does the work; declared together at `src/include/storage/sinval.h:147-155`.
  - `src/backend/storage/ipc/procsignal.c:74` per-reason `volatile sig_atomic_t` flags; `:688-721` `procsignal_sigusr1_handler` only dispatches to `Handle*Interrupt` functions and calls `SetLatch(MyLatch)`; `:494-499` `HandleProcSignalBarrierInterrupt` vs `:510` `ProcessProcSignalBarrier`.
  - `src/backend/storage/ipc/pmsignal.c:106-112` `postmaster_death_handler` sets one flag; `src/backend/storage/lmgr/proc.c:92` `static volatile sig_atomic_t got_deadlock_timeout;`, `:1946-1948` "NB: Runs inside a signal handler, be careful."; `src/backend/storage/ipc/latch.c:282-287` `SetLatch` notes it is called from signal handlers.
  - `src/backend/postmaster/interrupt.c:61-65`, `:104-108` `SignalHandlerForConfigReload`/`SignalHandlerForShutdownRequest` are exactly flag + `SetLatch`; `src/backend/postmaster/postmaster.c:391-396` the postmaster's `volatile sig_atomic_t` pending flags, `:2002-2016`, `:2250-2254` its handlers; `src/backend/tcop/postgres.c:3069-3080` `StatementCancelHandler`; `src/backend/utils/init/postinit.c:1418-1423` `TransactionTimeoutHandler`.
  - `src/test/modules/worker_spi/worker_spi.c:160-161` installs `SignalHandlerForConfigReload`; `:229-236` the main loop acts on `ConfigReloadPending`.
  - errno: `src/port/pqsignal.c:92`, `:101`, `:144` the `pqsignal` wrapper saves and restores errno around every handler; functions that can also run outside it save it themselves (`src/backend/storage/lmgr/proc.c:1953-1966`).
  - Exceptions, stated: `src/backend/postmaster/interrupt.c:73-89` the crash-exit handler calls `_exit(2)`; `src/backend/tcop/postgres.c:2954-2958` "It's dubious to call ereport() from a signal handler ... But it seems better to try"; `src/backend/tcop/backend_startup.c:1011-1013` the pre-authentication handler exits without running exit callbacks.
  - Areas reached: A, D, E, G.
- **Check:** Variables written in handlers are `volatile sig_atomic_t`; handler bodies contain only flag assignments, `SetLatch` and (for crash paths) `_exit`. Any lock, allocation, `elog` or I/O in a handler without a comment justifying it is a violation; so is a function that runs in a handler without a header note. Procsignal reasons dispatched from `procsignal_sigusr1_handler` use the `Handle*Interrupt` name (timeout handlers such as `CheckDeadLockAlert` do not).
- **Applies when:** a POSIX process handles signals asynchronously.
- **Don't apply when:** signals are delivered synchronously (`sigwait`, `signalfd`-only loops).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-STA-002: Give function-local static state that must be per-process a record of the PID it belongs to, and reset it when `MyProcPid` changes, because children inherit statics from the postmaster through fork.

- **Rationale:** Under fork, statics carry the postmaster's values into every child; checking the PID makes reinitialisation automatic, with no hook in the fork path.
- **Evidence:**
  - `src/backend/utils/error/csvlog.c:72-84` "This is one of the few places where we'd rather not inherit a static variable's value from the postmaster. But since we will, reset it when MyProcPid changes."
  - `src/backend/utils/error/jsonlog.c:119-130` the same `log_my_pid` pattern.
  - `src/backend/utils/error/elog.c:3305-3311` the same for the plain-text log line counter.
  - Local: the log writers of area A.
- **Check:** Per-process counters kept in statics compare a saved PID against `MyProcPid` before use.
- **Applies when:** statics must not carry across fork.
- **Don't apply when:** values are meant to be inherited (most configuration).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PG-STA-003: When a module keeps parser or formatter state in file-level statics, have the entry point save the old values, set its own, and restore the old values before returning, so nested calls work.

- **Rationale:** The helpers avoid passing the state through every function, and nested calls, such as reading a node string while reading another, stay correct.
- **Evidence:**
  - `src/backend/nodes/read.c:57-80` "We save and restore the pre-existing state of pg_strtok. This makes the world safe for re-entrant invocation of stringToNode"; it saves `pg_strtok_ptr` and `restore_location_fields`.
  - `src/backend/nodes/outfuncs.c:786-793` saves and restores `write_location_fields` around `outNode`.
  - Local: the node read/write code of area B.
- **Check:** A function that assigns a file-level static used by its callees restores it on the way out.
- **Applies when:** single-threaded processes use static state for convenience.
- **Don't apply when:** the code is multi-threaded, or an error that unwinds past the restore would leave state that matters; pass a context struct instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-STA-004: Track process-local resources that callers must release in a registry cleaned at transaction and subtransaction end — a resource owner, or a module's own list — and warn about each leftover at commit while releasing silently at abort.

- **Rationale:** Errors unwind with `longjmp` and skip the caller's cleanup. End-of-transaction cleanup catches that case on abort, and leaks show up as warnings on success, so tests find them.
- **Evidence:**
  - `src/backend/utils/resowner/README:172-177` "If there are any resources still held at commit, ResourceOwnerRelease will print a WARNING on each such resource. At abort, however, we truly rely on the ResourceOwner mechanism"; `src/backend/utils/resowner/resowner.c:392-395` `elog(WARNING, "resource was not closed: %s", ...)`.
  - `src/backend/utils/cache/catcache.c:137-145` catcache references are registered as a resource kind with a `DebugPrint`; `src/backend/utils/cache/relcache.c:2204` relation references likewise.
  - `src/backend/storage/ipc/dsm.c:159-166` DSM segments and `src/backend/storage/ipc/waiteventset.c:213-219` wait-event sets are resource kinds.
  - `src/backend/utils/hash/dynahash.c:1786-1810` explains why `hash_seq_search` scans are tracked; `:1812-1829` the registry `seq_scan_tables` with the nesting level; `:1866-1890` `AtEOXact_HashTables` warns "leaked hash_seq_search scan" at commit and resets at abort; `:1892-1915` the subtransaction case; `src/include/utils/hsearch.h:148-149` exports the hooks.
  - Documented exemption: `src/backend/utils/hash/dynahash.c:1307-1309` scans of a table frozen with `hash_freeze` need no cleanup.
  - Areas reached: A, B, C, D.
- **Check:** Every acquire/release pair either registers with a resource owner or a module registry with end-of-transaction cleanup, or is documented as needing none. New resource kinds are forgotten on the normal path so that commit finds the owner empty.
- **Applies when:** the code has a transaction or request lifecycle with error unwinding.
- **Don't apply when:** destructors or `defer` release resources on every path.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-STA-005: Have a module that caches catalog-derived data register invalidation callbacks (`CacheRegisterSyscacheCallback`/`CacheRegisterRelcacheCallback`), and treat hash value 0 as "flush everything".

- **Rationale:** The invalidation module then drives every private cache from one message stream; a cache reset carries no key, so callees must handle the flush-all case.
- **Evidence:**
  - `src/include/utils/inval.h:40-43` the callback typedefs, each taking `Datum arg` first.
  - `src/backend/utils/cache/inval.c:262-275` fixed-size static callback arrays ("assumes there won't be enough of these to justify a dynamically resizable array").
  - `src/backend/utils/cache/inval.c:1806-1810` "Hash value zero will be passed if a cache reset request is received. In this case the called routines should flush all cached state."; `:1817-1820` `elog(FATAL, "out of syscache_callback_list slots")`; `:1829-1830` callbacks chained so "older callbacks are called first".
  - Hook shape: 19 files in `src/backend` register such callbacks, e.g. `src/backend/utils/cache/typcache.c:426-427`.
  - Local: area C.
- **Check:** Each private cache built from catalogs registers a callback; the callback discards all entries when given hash value 0.
- **Applies when:** a module keeps derived catalog data beyond one query.
- **Don't apply when:** data scoped to one query or one `FmgrInfo`.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-STA-006: Hold a spinlock only for a few instructions: inside it, read or write the shared fields into locals, release, then act on the copied values (set latches, send signals, report).

- **Rationale:** Waiters busy-loop on spinlocks and a stuck one PANICs; any kernel call or nontrivial subroutine inside the section is forbidden by the written rules, and interrupts are assumed not to occur while one is held.
- **Evidence:**
  - `src/include/storage/spin.h:26-29` "spinlocks must not be held for more than a few instructions ... we assume it is not possible for a CHECK_FOR_INTERRUPTS() to occur while holding a spinlock"; `src/backend/storage/lmgr/README:8-11` no kernel call "or even a call to a nontrivial subroutine".
  - `src/backend/storage/ipc/shm_mq.c:212-219` copy `mq_sender` under `mq_mutex`, release, then `SetLatch`; `:230-237` the mirror image.
  - `src/backend/storage/lmgr/condition_variable.c:266-273` pop a waiter under the mutex, set its latch after release.
  - `src/backend/storage/ipc/sinvaladt.c:90-92` the spinlock is held "for just long enough to read maxMsgNum"; `:424-426`, `:513-515`.
  - `src/backend/storage/ipc/procsignal.c:304-311` the flag is set under the slot mutex and `kill` follows the release.
  - Local: spinlocks are used in area D.
- **Check:** Between `SpinLockAcquire` and `SpinLockRelease`: only loads, stores, list-pointer updates and atomics. `SetLatch`, `kill`, calls to functions with loops, `elog` or memory allocation in that span are violations.
- **Applies when:** using busy-wait locks.
- **Don't apply when:** the lock sleeps (LWLock, mutex) and the work is bounded.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-STA-007: Use the weakest barrier that does the job — `pg_read_barrier` between loads, `pg_write_barrier` between stores, `pg_memory_barrier` otherwise — and put a comment at each barrier saying what it orders and, where there is one, which barrier on the other side it pairs with.

- **Rationale:** Lock-free code is only correct as a pair of barriers in two processes; naming the partner lets a reviewer check both sides, and weaker barriers cost nothing on x86.
- **Evidence:**
  - `src/backend/storage/lmgr/README.barrier:108-114` "When a memory barrier is being used to separate two loads, use pg_read_barrier(); when it is separating two stores, use pg_write_barrier(); when it is a separating a load and a store ... use pg_memory_barrier()".
  - `src/backend/storage/lmgr/lwlock.c:996-1006` "The barrier pairs with the LWLockWaitListLock() when enqueuing for another lock."
  - `src/backend/storage/ipc/shm_mq.c:1037-1044` "This barrier pairs with the one in shm_mq_inc_bytes_read. (Since we're separating the read of mq_bytes_read from a subsequent write to mq_ring, we need a full barrier here.)"; `:1114-1118`, `:1277-1283`, `:1308-1312`.
  - `src/backend/storage/ipc/shm_toc.c:214-219` write barrier before publishing the entry count; `:244-249` read barrier on the reader side.
  - `src/backend/postmaster/bgworker.c:1122-1126` "Make sure postmaster doesn't see the slot as in use before it sees the new contents." then `pg_write_barrier()`; `:295-299` the postmaster's matching `pg_read_barrier()`; `:455-461` a full barrier because an increment (load and store) must complete before the `in_use` store.
  - `src/backend/utils/misc/injection_point.c:468-474`, `:484-488` read barriers with comments stating the generation-number protocol.
  - Search: `rg 'pg_(memory|read|write|compiler)_barrier\(\)'` over the in-scope ipc, lmgr, postmaster and misc files finds 22 calls; 19 have a comment immediately above stating the ordering (`lwlock.c:1752` by pointing to the comment at `:996`). `src/backend/storage/ipc/latch.c:311` (second barrier in `SetLatch`) and `src/backend/storage/ipc/waiteventset.c:1107` ("about to sleep on a latch") have little of their own, and `injection_point.c:329` relies on the protocol comment.
  - Areas reached: D, E, G.
- **Check:** Every barrier call has a comment saying what it separates; protocol pairs name each other. An uncommented barrier, or a full barrier where two loads or two stores are separated, is a violation.
- **Applies when:** writing lock-free shared-memory protocols.
- **Don't apply when:** all shared access is under locks (lock primitives include barriers).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-STA-008: Start child processes with signals blocked, install their handlers, and only then unblock.

- **Rationale:** A child that received a signal before replacing the postmaster's handler would run the wrong code or miss a control signal.
- **Evidence:**
  - `src/backend/postmaster/fork_process.c:59-65` "We start postmaster children with signals blocked. This allows them to install their own handlers before unblocking"; `sigprocmask(SIG_SETMASK, &BlockSig, &save_mask);` before `fork()`.
  - `src/backend/utils/init/miscinit.c:146-156` `InitPostmasterChild` unblocks only SIGQUIT with a default handler: "All other blockable signals remain blocked for now."
  - `src/backend/tcop/postgres.c:4292-4296` "postmaster blocked all signals before forking child process"; handlers installed from `:4311`; unblocked at `:4352`.
  - `src/backend/postmaster/postmaster.c:551-552` the postmaster itself blocks, installs handlers `:554-585`, unblocks `:588`.
  - `src/test/modules/worker_spi/worker_spi.c:160-164` a background worker installs `pqsignal` handlers then calls `BackgroundWorkerUnblockSignals()` (`src/backend/postmaster/bgworker.c:940-942`).
  - Local: areas E and G.
- **Check:** Between process start and `sigprocmask(..., &UnBlockSig, ...)` (or `BackgroundWorkerUnblockSignals()`), all needed handlers are installed. Violation: unblocking before installing handlers.
- **Applies when:** forking processes that install their own handlers.
- **Don't apply when:** no signal handling.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-STA-009: Record the source of every configuration value and let a new value take effect only if its source has equal or higher priority; change a setting temporarily by opening a GUC nest level and setting it with `GUC_ACTION_SAVE`, never by saving and restoring the C variable.

- **Rationale:** Settings arrive from defaults, environment, config file, command line, per-database and per-role settings, the client and SET, in no guaranteed order; tracking the source makes the result order-independent and lets reload update only values that came from the file. The nest-level stack restores the value (and its source) on normal exit and on error unwinding at the enclosing (sub)transaction abort, which a hand-saved C variable would not.
- **Evidence:**
  - `src/include/utils/guc.h:83-87` "A new setting can only take effect if the previous setting had the same or lower level ... Tracking the source allows us to process sources in any convenient order without affecting results."
  - `src/backend/utils/misc/guc.c:3601-3606` `if (record->source > source)` ... "setting ignored because previous source is higher priority".
  - `src/backend/utils/init/postinit.c:1349-1353` "Later settings are ignored if set earlier." then four `ApplySetting` calls with descending sources.
  - `src/backend/utils/misc/README:244-246` reload applies config-file values "only if each of these has a current source priority <= PGC_S_FILE".
  - `src/backend/utils/misc/README:164-167` "Entry to a function with a SET option: Push a stack entry with the prior variable value and state SAVE"; `src/backend/utils/misc/guc.c:2190-2194` "we allow failure exit from code that uses a local nest level to be recovered at the surrounding transaction or subtransaction abort"; `:2153-2157` `RestrictSearchPath` uses `GUC_ACTION_SAVE`.
  - `src/backend/utils/fmgr/fmgr.c:707` `save_nestlevel = NewGUCNestLevel();`, `:721` `GUC_ACTION_SAVE`, `:772` `AtEOXact_GUC(true, save_nestlevel);`.
  - Local: area E, with the nest-level use in C.
- **Check:** Every set call passes a source; nothing outside the setter writes a configuration variable. Temporary changes are bracketed by `NewGUCNestLevel()` and `AtEOXact_GUC(true, level)`. Violation: `old = var; var = x; ...; var = old;` on a configuration variable.
- **Applies when:** settings come from several layered sources and must be scoped to calls that can fail.
- **Don't apply when:** one source only and no error unwinding.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-STA-010: Coordinate the postmaster with other processes through hand-off flags and memory barriers, never locks.

- **Rationale:** The postmaster must never block on, or be wedged by, a child that died holding a lock or corrupted shared memory. A flag says who owns a slot; the writer fills the slot, issues a write barrier, then flips the flag; the reader checks the flag, issues a read barrier, then reads.
- **Evidence:**
  - `src/backend/postmaster/bgworker.c:50-62` "we need a lockless protocol ... a backend initializing a slot must fully initialize the slot - and insert a write memory barrier - before marking it as in use."
  - `src/backend/postmaster/bgworker.c:1126` `pg_write_barrier();` before `slot->in_use = true;`; `:299` `pg_read_barrier();` in the postmaster.
  - `src/backend/postmaster/bgworker.c:86-90` the parallel-worker counters are split so the postmaster writes one and backends the other, "Since the postmaster cannot take locks".
  - `src/backend/postmaster/pmchild.c:18-20` postmaster-private structures, mirrored by a shared array managed by pmsignal.c; `src/backend/storage/ipc/pmsignal.c:42-44` the flags are `volatile sig_atomic_t` "allowing us to dispense with any explicit locking".
  - Local: areas E and D.
- **Check:** Postmaster code touching shared memory makes no lock calls, and each published struct follows fill, barrier, flag. Violation: a lock acquire on a postmaster path.
- **Applies when:** a supervisor must not block on or be wedged by workers.
- **Don't apply when:** all parties may safely lock.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-STA-011: Multiplex the one real-time timer signal through a registry of timeout reasons; never arm the timer directly.

- **Rationale:** A process has one SIGALRM. A table of reasons (statement, lock, idle, deadlock, startup packet, and extension-defined ones) ordered by due time lets many timeouts coexist; their handlers run in signal context and only set flags.
- **Evidence:**
  - `src/include/utils/timeout.h:20-40` `TimeoutId` enum with `USER_TIMEOUT` for extensions; `:77` `RegisterTimeout`.
  - `src/backend/utils/init/postinit.c:771-780` `RegisterTimeout(DEADLOCK_TIMEOUT, CheckDeadLockAlert);` and seven more.
  - `src/backend/tcop/backend_startup.c:298-299` `RegisterTimeout(STARTUP_PACKET_TIMEOUT, ...); enable_timeout_after(...)`.
  - `src/backend/storage/lmgr/proc.c:1402-1405` the lock wait arms its timeouts through `enable_timeouts`/`enable_timeout_after`.
  - Search over the in-scope files: `setitimer(ITIMER_REAL, ...)` appears only at `src/backend/utils/misc/timeout.c:339`; `src/backend/postmaster/fork_process.c:72` touches only the profiling timer; no `alarm(` calls.
  - Local: areas E and D.
- **Check:** No `alarm()` or `setitimer(ITIMER_REAL)` outside the timeout module. Violation: a module arming its own alarm.
- **Applies when:** several independent timeouts in one process.
- **Don't apply when:** one timeout only.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-STA-012: Prefer reentrant `_r` interfaces that write into caller-supplied storage, sized by a project constant where one exists (`pg_strerror_r` with `PG_STRERROR_R_BUFLEN`), over functions that return static storage.

- **Rationale:** `%m` formatting and error paths can run nested inside other formatting or error handling; a stack buffer of known size avoids sharing static state.
- **Evidence:**
  - `src/include/port.h:276-279` `pg_strerror_r` replaces `strerror_r`, with `PG_STRERROR_R_BUFLEN 256 /* Recommended buffer size for strerror_r */`.
  - `src/port/snprintf.c:711-717` `%m` uses a local `char errbuf[PG_STRERROR_R_BUFLEN]` with `strerror_r`.
  - `src/port/strerror.c:97-104` without a platform `strerror_r`, the result is copied "into caller's buffer" "To minimize thread-unsafety hazard"; `:35-39` the static-buffer `pg_strerror` is a thin layer over `pg_strerror_r`.
  - `src/port/pg_localeconv_r.c:100-101`, `:231` `pg_localeconv_r` fills a struct "in storage provided by the caller"; `src/port/path.c:1044` uses `getpwuid_r` with a stack buffer.
  - Local: area F.
- **Check:** Library helpers called from formatting or error paths take a buffer; a new helper that returns static storage needs a reason.
- **Applies when:** functions may be called reentrantly or from threads.
- **Don't apply when:** strictly single-threaded code with no nesting.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## LIM: Limits and input validation

### PG-LIM-001: Compute shared-memory and other data-driven sizes with the overflow-checking `add_size()`/`mul_size()` helpers (or `palloc_array`), bound every allocation by `MaxAllocSize` unless the caller chooses a Huge variant, and check growth arithmetic against that limit before it can overflow.

- **Rationale:** Sizes come from settings and data; an overflow would silently allocate too little, which is memory corruption. The helpers and the single 1 GB cap turn it into a clean error, and the cap lets code double a size without overflow.
- **Evidence:**
  - `src/include/utils/memutils.h:37-40`: "Both limits permit code to assume that it may compute twice an allocation's size without overflow", `MaxAllocSize ((Size) 0x3fffffff)`; `:44-45`: "Do not make this any bigger; see add_size() and mul_size()".
  - `src/backend/utils/mmgr/mcxt.c:1740-1756`: `add_size` raises `ERRCODE_PROGRAM_LIMIT_EXCEEDED` on overflow (and `mul_size` at `:1759-1775`); `src/include/utils/palloc.h:113-115`: `palloc_array` through `palloc_mul`; `src/backend/utils/mmgr/aset.c:771`: `MemoryContextCheckSize` on every large request.
  - `src/common/stringinfo.c:348-370`: rejects negative or `>= MaxAllocSize - len` before adding; `:389-395`: clamps doubling to `MaxAllocSize`; `src/common/psprintf.c:132-145`: "Choke if the required space would exceed MaxAllocSize"; `src/backend/utils/hash/dynahash.c:781-793`: sizes with `add_size`/`mul_size`; `:1752-1780`: the power-of-two helpers clamp "to what will fit".
  - `src/backend/storage/ipc/ipci.c:66-77`: "We take some care to ensure that the total size request doesn't overflow size_t"; `src/backend/storage/lmgr/proc.c:159-166`; `src/backend/storage/ipc/procsignal.c:136-137`, `pmsignal.c:144-145`, `sinvaladt.c:233-234`, `shm_toc.c:275-276`; `src/backend/storage/lmgr/lock.c:59-60` `NLOCKENTS()`.
  - Search: `src/backend/storage/ipc` has 28 checked-helper uses and no bare `palloc(n * sizeof(...))`. Local allocations sized from bounded counts still use plain multiplication (`src/backend/storage/lmgr/deadlock.c:154-163` with `MaxBackends`, `src/backend/utils/fmgr/funcapi.c:1465` with a function's argument count, and others), relying on the allocator's `MaxAllocSize` check; `src/backend/nodes/list.c:122-124` states why that is safe there.
  - Areas reached: A (mcxt, memutils, aset), B (stringinfo, psprintf, dynahash), D (shared-memory sizing).
- **Check:** In shared-memory size functions, any arithmetic combining a configured count with a struct size uses the helpers; a bare `n * sizeof(x)` there is a violation. Elsewhere, an addition or multiplication feeding an allocation from untrusted or unbounded input needs a prior bound check or a checked helper, and size-doubling loops clamp.
- **Applies when:** Sizes come from configuration, data or growth.
- **Don't apply when:** Sizes are compile-time constants, or the count is already bounded small by construction.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-LIM-002: Give each fixed-capacity array a named constant (`MAX_*`, `*_SIZE`, `*_MAXLEN`), check it before every insert or copy, and fail with an explicit error rather than overrunning or truncating silently.

- **Rationale:** Static arrays, arrays used during error recovery and cleanup, and arrays in shared memory cannot grow, so the cap is part of the design and must be enforced at each insertion point; a clear error beats corruption.
- **Evidence:**
  - `src/backend/utils/error/elog.c:153-156`: `ERRORDATA_STACK_SIZE 5`; `:785-789`: overflow raises `PANIC "ERRORDATA_STACK_SIZE exceeded"`.
  - `src/backend/utils/resowner/resowner.c:73`: `RESOWNER_ARRAY_SIZE 32`, tied to the hash size by `StaticAssertDecl` at `:94-95`; `:546-550`: a full array raises `ERROR`.
  - `src/backend/storage/ipc/ipc.c:72`: `MAX_ON_EXITS 20`; `:318-321`: `FATAL` "out of on_proc_exit slots" with `ERRCODE_PROGRAM_LIMIT_EXCEEDED`.
  - `src/backend/storage/lmgr/lwlock.c:157`: `MAX_SIMUL_LWLOCKS 200`, `:1181-1182` "too many LWLocks taken"; `:170` `MAX_USER_DEFINED_TRANCHES 256`, `:581-588`.
  - `src/backend/storage/ipc/shm_toc.c:112-118`: capacity and wrap-around check before allocating.
  - `src/backend/utils/misc/injection_point.c:36-39`: `INJ_NAME_MAXLEN` and siblings; `:274-285`: each input checked, "too long (maximum of %u characters)"; `:322-327`: copied only afterwards; `:311-316`: "too many injection points".
  - `src/test/modules/test_shm_mq/setup.c:104-113`: queue size checked against the minimum and against `size_t` before sizing a segment.
  - Exception by design: some caps degrade instead of failing, e.g. the end-of-transaction relation list sets an overflow flag and falls back to a full scan (`src/backend/utils/cache/relcache.c:194-200`).
  - Areas reached: A (elog, resowner), D (ipc, lwlock, shm_toc), G (injection_point.c, test_shm_mq).
- **Check:** For each fixed array indexed by a running counter or filled from caller input, every insert or copy is preceded by a test against the named constant that raises an error or takes a documented fallback. A missing check, or a magic-number capacity, is a violation.
- **Applies when:** Capacity is fixed at compile time or start-up.
- **Don't apply when:** The container grows dynamically.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-LIM-003: Mark binary data handed across processes or builds (shared segments, init files, module magic blocks) with a magic number, and check it, with any version and length fields, before trusting the contents; on a mismatch refuse or rebuild rather than guess.

- **Rationale:** A segment that is not ours, an init file from another build, or a module compiled against another server would otherwise be read as valid structures and corrupt the backend.
- **Evidence:**
  - `src/backend/utils/cache/relcache.c:97`: `RELCACHE_INIT_FILEMAGIC`; `:6295-6299`: magic check, `goto read_failed`; `:6318-6320`: `if (len != sizeof(RelationData)) goto read_failed;`; `:6610-6633`: nailed-count crosscheck, `Assert(false)` then recover by rebuilding; `:6702-6706`, `:6883`: the writer renames a temporary file into place.
  - `src/backend/utils/fmgr/dfmgr.c:257-268`: the module's length field and `memcmp` of the ABI fields before use; `src/include/fmgr.h:467-471`: no pad bytes in compared structs, keep the error reporter in sync.
  - `src/backend/storage/ipc/dsm.c:51`: `PG_DYNSHMEM_CONTROL_MAGIC`; `:1245-1256`: `dsm_control_segment_sane` checks the mapped size, the magic number, and that the item count fits before iterating; `src/backend/storage/ipc/shm_toc.c:64-74`: `shm_toc_attach` returns NULL if the magic does not match.
  - `src/backend/lib/dshash.c:64-65`, `:227`: `DSHASH_MAGIC` stored at creation, asserted at each entry point (`:291`, `:332`, ...) and cleared on detach (`:357`).
  - Areas reached: B (dshash, assert-only), C (relcache, dfmgr), D (dsm, shm_toc).
- **Check:** Every reader of such data checks the magic number and sizes before the first field use; every failure path either rebuilds from the source of truth or reports with detail. Writers of shared files rename a temporary file into place.
- **Applies when:** Reading files, segments or symbols produced by another process or build.
- **Don't apply when:** In-memory data produced and consumed by the same process.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-LIM-004: Bounds-check untrusted wire input against both a minimum and a maximum before allocating, allocate one extra zero byte so every string is NUL-terminated, and cap name lengths at the catalog limit.

- **Rationale:** The startup packet arrives before authentication; a length check before `palloc`, a guaranteed terminator and truncation make every later string operation safe.
- **Evidence:**
  - `src/backend/tcop/backend_startup.c:566-573`: `len < sizeof(ProtocolVersion) || len > MAX_STARTUP_PACKET_LENGTH` rejected before allocation; `:575-581`: "plus one extra byte that's initialized to be zero. This ensures we will have null termination", `buf = palloc(len + 1); buf[len] = '\0';`.
  - `src/backend/tcop/backend_startup.c:898-905`: database and user names truncated to `NAMEDATALEN`; `:960-966`: cancel key length checked against `STARTUP_CANCEL_KEY_MAX` before copying.
  - `src/backend/tcop/postgres.c:411-436`: each protocol message type gets a `maxmsglen` (`PQ_SMALL_MESSAGE_LIMIT` or `PQ_LARGE_MESSAGE_LIMIT`) before it is read.
  - Local: the connection start-up and command loop in area E.
- **Check:** Every read of a length-prefixed message checks the length against both bounds before allocating and copying. `palloc(len)` from a wire value without a cap is a violation.
- **Applies when:** Parsing input from an unauthenticated or untrusted peer.
- **Don't apply when:** The input comes from a trusted in-process source.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-LIM-005: Give every numeric setting declared bounds, and check totals derived from several settings against hard limits at start-up.

- **Rationale:** Settings feed shared-memory sizing and process counts; bounds in the table and start-up checks on sums stop overflow and impossible configurations before memory is sized.
- **Evidence:**
  - `src/backend/utils/misc/gen_guc_tables.pl:48-50`: `int` and `real` entries must have `min` and `max`; `src/backend/utils/misc/guc.c:3079`, `:3120`: "is outside the valid range for parameter".
  - `src/backend/utils/init/postinit.c:571-576`: `MaxBackends` summed from four settings, then `if (MaxBackends > MAX_BACKENDS) ereport(ERROR, ... "too many server processes configured")`.
  - `src/include/utils/guc.h:21-24`: `MAX_KILOBYTES` chosen so bytes fit in `size_t`, "Be sure to compute the number of bytes like "guc_var * (Size) 1024" to avoid int-width overflow".
  - `src/backend/postmaster/bgworker.c:693-700`: restart-interval range check; `:1013-1020`: registration capped at `max_worker_processes`.
  - Local: the configuration and start-up code in area E.
- **Check:** Numeric settings have a min and max; any value computed from several settings is checked against its limit before use. An unbounded integer setting used in a size computation is a violation.
- **Applies when:** Configuration controls resource sizing.
- **Don't apply when:** The setting has no effect on sizes or counts.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-LIM-006: Copy and format strings into fixed buffers only with bounded functions (`strlcpy`, `snprintf` with `sizeof` or the buffer's size constant); never use `strncpy`, and use `strcpy`/`sprintf` only where the destination was sized from the same inputs or the output is bounded by construction.

- **Rationale:** `strlcpy` always terminates and returns the length it needed; `strncpy` can leave strings unterminated and pads. The project's `snprintf` follows C99, so truncation is detectable.
- **Evidence:**
  - `src/port/strlcpy.c:4`: "strncpy done right"; `:38-41`: "Always NUL terminates ... if retval >= siz, truncation occurred"; `src/port/snprintf.c:90-91`: "snprintf buffer overrun can be detected by checking for function result greater than or equal to the supplied count".
  - `src/port/path.c:641`, `:1034`, `:300-303`: `strlcpy(buf, path, sizeof(buf))`, `strlcpy(ret_path, home, MAXPGPATH)`, `snprintf(ret_path + strlen(ret_path), MAXPGPATH - strlen(ret_path), ...)`.
  - `src/backend/utils/mmgr/slab.c:1009`, `src/backend/utils/error/elog.c:3502`: `snprintf(buf, sizeof(buf), ...)`.
  - `src/backend/utils/fmgr/dfmgr.c:330`, `src/backend/utils/cache/relcache.c:6275`.
  - `src/backend/storage/ipc/dsm.c:345`; `src/backend/storage/lmgr/lwlock.c:597`: `strlcpy(..., name, NAMEDATALEN)`.
  - `src/backend/utils/init/miscinit.c:1478`, `src/backend/postmaster/postmaster.c:1534`; `src/backend/utils/misc/injection_point.c:322-324`.
  - Search: no `strncpy(` in in-scope code; 36 `strlcpy(` calls in 16 in-scope files. The remaining `strcpy`/`sprintf` calls write into a buffer just allocated from the source lengths (`src/backend/utils/hash/dynahash.c:403-408`, `src/backend/utils/fmgr/dfmgr.c:229-237`, `src/backend/utils/misc/guc.c:1693-1695`) or print an integer into a buffer sized for it (`src/backend/storage/ipc/ipci.c:201`, `src/backend/utils/mmgr/portalmem.c:247`, `src/backend/utils/error/elog.c:3156`).
  - Areas reached: A, C, D, E, F, G.
- **Check:** Search for `strncpy(` (always a violation) and for `strcpy(`/`sprintf(` into fixed or caller-supplied buffers; each needs a visible size proof in the same function or should become `strlcpy`/`snprintf`.
- **Applies when:** C code copies or formats into fixed buffers.
- **Don't apply when:** Strings are dynamic; use a growable buffer such as `StringInfo` or `psprintf`.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PG-LIM-007: Bound stack use in algorithms that recurse or take sizes from input: recurse on the smaller part and loop on the larger, cap precision and argument counts with constants, and say why in a comment.

- **Rationale:** The sort template's comment records crashes in the field from stack overrun; platform-supplied limits can be "ridiculously large".
- **Evidence:**
  - `src/include/lib/sort_template.h:121-126`: "we recurse on the smaller partition ... we have seen crashes in the field due to stack overrun"; `:395-415` implements it.
  - `src/port/snprintf.c:38-44`: `PG_NL_ARGMAX 31` to avoid "excessive stack consumption in dopr()"; `:1162-1177`: precision capped at 350 so a 1024-byte buffer cannot overrun; `:1292-1300`: `pg_strfromd` bounds precision to 1..32.
  - Local: area F.
- **Check:** For recursive routines and fixed local arrays sized from caller input, look for an explicit bound or smaller-side recursion. Unbounded recursion on caller-controlled depth is a violation.
- **Applies when:** Library code runs in processes with limited stacks.
- **Don't apply when:** Input sizes are small and fixed by construction.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PG-LIM-008: Match identifiers, keywords, option and setting names case-insensitively only with the project's folding (`pg_strcasecmp`, `pg_ascii_tolower`, or an ASCII-only loop), never with `strcasecmp`/`tolower`, which depend on the locale.

- **Rationale:** Locale-sensitive folding (Turkish dotted i) would make names compare or hash differently after `setlocale()`. `pg_strcasecmp` folds 7-bit characters as ASCII and uses `tolower()` only for high-bit characters; where stability across `setlocale()` matters, the fold is ASCII-only.
- **Evidence:**
  - `src/port/pgstrcasecmp.c:6-12`: "there are some locales where this is not right either (eg, Turkish ...). Our current compromise is to use tolower() for characters with the high bit set, and use an ASCII-only downcasing for 7-bit characters"; `:41-49`: the implementation.
  - `src/include/port.h:177-194`: `pg_ascii_toupper`/`pg_ascii_tolower`, "following C/POSIX locale rules".
  - `src/backend/utils/misc/guc.c:1181-1193`: "The temptation to use strcasecmp() here must be resisted, because the hash mapping has to remain stable across setlocale() calls. So, build our own with a simple ASCII-only downcasing."
  - `src/backend/tcop/backend_startup.c:1092`, `src/backend/tcop/postgres.c:3722`: `pg_strcasecmp` on option tokens.
  - `src/backend/utils/error/elog.c:2442`, `:2474`, `:2493`: `pg_strcasecmp` on log-level and process-type names.
  - Search: no `strcasecmp(`, `strncasecmp(`, `tolower(` or `toupper(` call in in-scope code outside `src/port/pgstrcasecmp.c` (only the guc.c comment).
  - Areas reached: A (elog.c), E (guc.c, postgres.c, backend_startup.c), F (port).
- **Check:** Search for `strcasecmp`, `strncasecmp`, `tolower` and `toupper` applied to names, keywords or option strings; each is a violation unless the comparison is meant to follow the user's locale.
- **Applies when:** A program matches names that must compare the same in every locale.
- **Don't apply when:** Comparing natural-language text for display or sorting.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### PG-PRF-001: On hot paths keep only the common case in the main function: move rare and error-raising paths into `pg_noinline` (and, for errors, `pg_noreturn`) helpers, and mark the rare branches `unlikely()`, using these hints only on hot code.

- **Rationale:** Allocation and catalog-cache lookups run constantly; keeping `elog` calls and rare branches out of the main function means the common case needs no stack frame and the hit path stays small. The header itself warns that hints are easy to mis-estimate, so they belong only where the path is measured to be hot.
- **Evidence:**
  - `src/backend/utils/mmgr/aset.c:1030-1036`: "This function should only contain the most common code paths. Everything else should be in pg_noinline helper functions ... Helper functions should always directly return the newly allocated memory so that we can just return that address directly as a tail call"; the same comment at `generation.c:544`, `slab.c:650`, `bump.c:508`.
  - `src/backend/utils/mmgr/slab.c:625-641`: `SlabAllocInvalidSize` is `pg_noreturn pg_noinline` because "calling the elog functions would force the compiler to setup the stack frame in SlabAlloc".
  - `src/backend/utils/mmgr/mcxt.c:1244-1253`: nothing runs after the method call so "the compiler [can] use the sibling call optimization"; `:1749` `pg_noreturn static pg_noinline void add_size_error`.
  - `src/include/utils/elog.h:144-149`: a constant `elevel >= ERROR` selects `errstart_cold`, declared `pg_attribute_cold` at `:174`.
  - `src/backend/utils/mmgr/aset.c:1221`, `generation.c:767`, `src/backend/utils/error/elog.c:785`: corruption and overflow branches wrapped in `unlikely()`.
  - `src/backend/utils/cache/catcache.c:1525-1533`: `SearchCatCacheMiss` "kept separate ... to keep the fast-path as small as possible. To avoid that effort being undone by a helpful compiler, try to explicitly forbid inlining" (`static pg_noinline`); `:1094-1096` and `:1115` the `pg_always_inline` first-use check with `unlikely(cache->cc_tupdesc == NULL)`.
  - `src/include/c.h:315-320`: `pg_noinline` is for "the slow path of a performance-critical function, or should be visible in profiles"; `src/include/c.h:433-438`: `likely`/`unlikely` "should only be used sparingly, in very hot code paths. It's very easy to mis-estimate likelihoods."
  - `src/port/pqsignal.c:116` and `src/port/pg_crc32c_sse42.c:105`: `unlikely()` on the rare branch in port code.
  - Search: `pg_noinline` appears 17 times in area A, twice in C, and nowhere else in the in-scope `.c` files; `unlikely(` appears 29 times in A, 1 to 5 times in each of the other areas.
  - Areas: A, C, F.
- **Check:** In allocator, error-report and cache-lookup hot paths, the main function contains no `elog` call and nothing after its final tail call; error raising and slow paths are separate non-inlined functions, and rare branches carry `unlikely()`. A hint on ordinary or cold code is a smell.
- **Applies when:** editing code that profiles show is hot (allocation, cache hits, error-level checks).
- **Don't apply when:** cold code (DDL, start-up, error handling itself), or there is no measurement behind the hint.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-PRF-002: Define small, often-used operations as `static inline` functions in the header, with an inline fast path for small, constant or common inputs that calls the out-of-line implementation only past a threshold.

- **Rationale:** Hot accessors then cost nothing at run time and, unlike macros, keep type checking and single evaluation. A call (often through a dispatch pointer) costs more than the work for a few bytes, so hot callers with small inputs pay nothing extra.
- **Evidence:**
  - `src/include/nodes/pg_list.h:121-124`: "These routines are small enough, and used often enough, to justify being inline."
  - `src/backend/lib/ilist.c:13-15`: "This file only contains functions that are too big to be considered for inlining. See ilist.h for most of the goodies."
  - `src/include/lib/stringinfo.h:156-160`: `initReadOnlyStringInfo` is `static inline`.
  - `src/include/utils/palloc.h:136-143`: `MemoryContextSwitchTo` is `static inline`.
  - `src/include/storage/pmsignal.h:98-104`: inline `PostmasterIsAlive` returns at once if the flag says the postmaster is alive (`likely(...)`), otherwise calls `PostmasterIsAliveInternal`.
  - `src/include/port/pg_bitutils.h:337-363`: `pg_popcount` inlines a loop when "there aren't many bytes to process" (`bytes < 8`) and calls the optimised version otherwise.
  - `src/include/port/pg_crc32c.h:73-82`: `if (pg_integer_constant_p(len) && len < 32)` computes the CRC inline "to avoid a function call and allow the compiler to unroll loops".
  - Areas: A (`palloc.h`), B (`pg_list.h`, `ilist.h`, `stringinfo.h`), D (`pmsignal.h`), F (`pg_bitutils.h`, `pg_crc32c.h`).
- **Check:** Hot accessors of a few lines live in the header as `static inline`; a dispatched or heavy function called with small sizes on hot paths has a header-inline short path with a commented threshold. Large inline header functions are a smell.
- **Applies when:** the compiler supports `inline` and profiling shows call overhead matters for these operations.
- **Don't apply when:** ABI stability across shared-library versions requires real functions, the function is cold, or inputs are always large.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-PRF-003: Choose allocation sizes that fit the allocator's power-of-two rounding, and grow storage geometrically.

- **Rationale:** `palloc` rounds small requests up to a power of two, so an odd size wastes the difference. Doubling gives amortised O(1) appends.
- **Evidence:**
  - `src/backend/nodes/list.c:110-127`: "Prefer cell counts chosen to make the total allocation a power-of-2, since palloc would round it up to that anyway"; `:163-169` grows to the next power of 2.
  - `src/backend/utils/hash/dynahash.c:663-678`: "round up so that the allocation request will be a power of 2 or just less ... If we fail to take this into account, we'll waste as much as half the allocated space."
  - `src/common/stringinfo.c:380-387`: "double the buffer size each time it overflows".
  - `src/backend/lib/dshash.c:15-18`: resizing is rare "since growth is geometric".
  - Area B only.
- **Check:** Growth code multiplies capacity rather than adding a constant; fixed chunk sizes are chosen with the allocator's rounding in mind, with a comment saying so.
- **Applies when:** the allocator uses power-of-two size classes.
- **Don't apply when:** the allocator is exact-fit, or memory is very tight.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-PRF-004: Put a cheap test before the expensive path (try the uncontended case once, or read a flag without a lock) and set up locks, spin-delay state, function calls or system calls only when that test fails, with a comment arguing why an unlocked read is safe.

- **Rationale:** The common case (lock free, no messages, latch already set, no interrupt pending, nothing to reset) then costs one atomic or one load. The comments carry the memory-ordering argument a reviewer needs to accept the unlocked read.
- **Evidence:**
  - `src/backend/storage/lmgr/lwlock.c:847-854`: "Always try once to acquire the lock directly, without setting up the spin-delay infrastructure. The work necessary for that shows up in profiles and is rarely necessary", then `if (likely(...))`.
  - `src/backend/storage/ipc/sinvaladt.c:486-497`: "do a quick, unlocked test to see whether there can possibly be anything to read", with the reasoning why a missed message is harmless.
  - `src/backend/storage/ipc/latch.c:305-307`: "Quick exit if already set".
  - `src/include/storage/pmsignal.h:98-104`: `PostmasterIsAlive` checks a flag with `likely()` before the system call.
  - `src/include/miscadmin.h:115-116` and `:125-129`: `CHECK_FOR_INTERRUPTS()` tests `unlikely(InterruptPending)` and calls `ProcessInterrupts()` only when it is set.
  - `src/backend/utils/mmgr/mcxt.c:410-416`: `MemoryContextReset` skips the calls "in common case where there are no children" and "if no pallocs since startup or last reset".
  - `src/backend/utils/fmgr/fmgr.c:168-172`: "Fast path for builtin functions: don't bother consulting pg_proc".
  - Areas: A (`mcxt.c`), C (`fmgr.c`), D (`lwlock.c`, `sinvaladt.c`, `latch.c`, `pmsignal.h`), E (`miscadmin.h`).
- **Check:** On hot acquisition, polling or call paths, look for the cheap test first. An unlocked read of shared data with no comment explaining why it is safe is a violation.
- **Applies when:** a path is hot and the common case is cheap to recognise.
- **Don't apply when:** an unlocked read could produce a wrong result rather than a harmless retry or delay.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-PRF-005: Process bulk data in word-sized chunks from an aligned start: a byte-wise head loop until aligned, a wide main loop, then a byte-wise tail, or a stated reason why unaligned wide loads are acceptable.

- **Rationale:** Aligned wide loads are fast and safe on strict-alignment hardware; the head and tail loops keep the routine correct for any pointer and length.
- **Evidence:**
  - `src/port/pg_crc32c_sb8.c:40-48`: "Handle 0-3 initial bytes one at a time, so that the loop below starts with a pointer aligned to four bytes"; `:50-86` the eight-byte main loop; `:88-95` "Handle any remaining bytes one at a time."
  - `src/port/pg_bitutils.c:108-126`: "Process in 64-bit chunks if the buffer is aligned", then the remaining bytes.
  - `src/port/pg_crc32c_sse42.c:36-73`: eight-byte, four-byte, then byte loops, with the stated reason for not aligning ("The Intel architecture allows that, and performance testing didn't show any performance gain from aligning", `:38-40`) and `pg_attribute_no_sanitize_alignment()` on the function (`:27`).
  - `src/common/hashfn.c:157`: "If the source pointer is word-aligned, we use word-wide fetches", with a byte-wise path otherwise.
  - Areas: B (`hashfn.c`) and F only, hence local.
- **Check:** A wide-load loop over a `char *` buffer handles misalignment explicitly, or carries a comment and `pg_attribute_no_sanitize_alignment()` saying why unaligned loads are fine.
- **Applies when:** checksum, hashing, popcount or copy loops over arbitrary buffers.
- **Don't apply when:** the compiler or a library routine already provides it.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## DOC: Comments and documentation

### PG-DOC-001: Open every source file with the dashed box comment: the file name, a one-line purpose, any longer design notes, the copyright line(s), and the file's path from the source root (under `IDENTIFICATION` in `.c` files).

- **Rationale:** Any file, patch excerpt or printout says what it is and where it lives, and the purpose line serves as the module's summary.
- **Evidence:**
  - `src/backend/utils/error/csvlog.c:1-14`: the canonical form (name, "CSV logging", two `Portions Copyright` lines, `IDENTIFICATION` and path).
  - `src/backend/storage/lmgr/deadlock.c:1-24`: the block also carries an "Interface:" list of exported functions; `src/backend/utils/cache/inval.c:1-108`: a long design essay before `IDENTIFICATION` at `:108`.
  - `src/backend/nodes/list.c:1-17`, `src/backend/utils/fmgr/fmgr.c:1-14`, `src/backend/utils/misc/injection_point.c:1-17`, `src/include/c.h:1-18`, `src/port/path.c:1-14`.
  - `src/include/utils/injection_point.h:1-8`: the header form, path without the `IDENTIFICATION` label; files created later carry a single `Copyright (c) <year>-2026, PostgreSQL Global Development Group` line.
  - `src/backend/nodes/gen_node_support.pl:573-591`: generators write the same block into generated files.
  - Search: of the 81 in-scope `.c` files in areas A to E plus `injection_point.c` and `pg_regress.c`, 80 open with `/*----` (the exception, `src/backend/postmaster/fork_process.c:1-11`, has the same content in a plain `/*` block), all 81 carry a PostgreSQL Global Development Group copyright line and their own path, and 76 put the path under `IDENTIFICATION` (`memdebug.c`, `stringinfo.c`, `condition_variable.c`, `shm_mq.c`, `shm_toc.c`, `pg_regress.c` give the bare path). In `src/port`, 49 of 63 `.c` files open with `/*----`; the others are imported code that keeps its upstream header first (`snprintf.c`, `qsort.c`, `strlcat.c`, `timingsafe_bcmp.c`) or Windows-only files.
  - Areas: A, B, C, D, E, F, G.
- **Check:** The first comment block of each file has a dashed opening line, the file name, a purpose, a copyright line and the file's own path. A missing block, a missing path, or a stale path after a move is a violation.
- **Applies when:** any project with many files and distributed patches.
- **Don't apply when:** imported third-party files, which keep their upstream header (see PG-DOC-009).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-002: Head each non-trivial function with a comment that names it, says what it does and returns, and states what the signature cannot: arguments, locking on entry and exit, ownership, and caller obligations marked `NB:`, `NOTE:` or `CAUTION:`.

- **Rationale:** Locking, reference-count, barrier and caller-restriction obligations are not expressible in C types; with no separate API reference, the header comment is the contract that callers and reviewers check code against.
- **Evidence:**
  - `src/backend/utils/mmgr/portalmem.c:390-393`: "MarkPortalActive / Transition a portal from READY to ACTIVE state. / NOTE: never set portal->status = PORTAL_ACTIVE directly; call this instead."
  - `src/backend/utils/error/elog.c:896-902`: "errcode_for_file_access --- add SQLSTATE error code ... NOTE: the primary error message string should generally include %m".
  - `src/backend/utils/resowner/resowner.c:448-456`: "NB: Make sure there are no unrelated ResourceOwnerRemember() calls between your ResourceOwnerEnlarge() call and the ResourceOwnerRemember() call".
  - `src/backend/utils/cache/relcache.c:2130-2143`: `RelationIdGetRelation`, its NULL return, "NB: caller should already have at least AccessShareLock" and "NB: relation ref count is incremented".
  - `src/backend/utils/cache/syscache.c:196-207`: the return value, the release obligation and "CAUTION: The tuple that is returned must NOT be freed by the caller!"; `src/backend/utils/cache/catcache.c:640` and `syscache.c:688`: "This routine is only quasi-public: it should only be used by inval.c."
  - `src/backend/storage/lmgr/lock.c:813` "LockAcquire -- Check for lock conflicts, sleep if conflict found"; `src/backend/storage/lmgr/proc.c:388` "InitProcess -- ..."; `src/backend/storage/lmgr/deadlock.c:213` "Caller must already have locked all partitions of the lock tables."; `src/backend/storage/lmgr/lwlock.c:1142` "LWLockAcquire - acquire a lightweight lock".
  - `src/backend/postmaster/postmaster.c:1830`: "canAcceptConnections --- check to see if database state allows connections".
  - `src/include/port/atomics.h:174-178`: "Returns true if the flag has successfully been set, false otherwise. Acquire (including read barrier) semantics."; `src/include/port/pg_bitutils.h:35-39`: behaviour and "word must not be 0"; `src/port/path.c:277-283`: output size and aliasing ("ret_path can be the same as head, but not the same as tail").
  - Areas: A, C, D, E, F.
- **Check:** Exported functions have a header comment, normally beginning with the function's name (`Name -- summary`, `Name --- summary` or the name on its own line); functions with lock, ownership, ordering or caller restrictions state them. A missing header on an exported function, or one that omits a failure return or a lock precondition, is a violation.
- **Applies when:** any exported or non-obvious function.
- **Don't apply when:** small static helpers whose name says everything.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-003: Keep a statement that exists only to silence a compiler warning, such as the unreachable `return` after an `elog(ERROR)` or a dummy initialisation, and comment it `/* keep compiler quiet */`.

- **Rationale:** Compilers that do not know `elog(ERROR)` does not return, or cannot see that a variable is always set, would warn; the comment marks the line as deliberately dead so nobody removes it or mistakes it for real logic.
- **Evidence:**
  - `src/backend/utils/mmgr/mcxt.c:320`, `:328`, `:336`: `return NULL;`/`return 0;` after the `Bogus*` `elog(ERROR)` calls; `src/backend/utils/mmgr/slab.c:895`, `src/backend/utils/mmgr/bump.c:659`, `:670`, `:681`.
  - `src/backend/utils/hash/dynahash.c:1052-1054` and `src/backend/nodes/readfuncs.c:585-586`: `return NULL; /* keep compiler quiet */` after `elog(ERROR)`; `src/backend/nodes/copyfuncs.c:206-207`: `retval = NULL;` in the `default:` after `elog(ERROR)`.
  - `src/backend/utils/cache/catcache.c:342-343`: after `elog(FATAL)`; `src/backend/utils/fmgr/fmgr.c:709`: `save_nestlevel = 0; /* keep compiler quiet */`, a dummy initialisation.
  - `src/backend/storage/lmgr/lwlock.c:552-554`; `src/backend/tcop/postgres.c:467-469`; `src/backend/utils/misc/injection_point.c:615-616`; `src/port/snprintf.c:1056`.
  - Search: the comment appears in every area (A 7, B 5, C 2, D 1, E 4, F 1, G 1 occurrences in the in-scope files).
  - Areas: A, B, C, D, E, F, G.
- **Check:** A `return` or assignment directly after `elog(ERROR)`/`ereport(ERROR)`, or an initialisation that only satisfies the compiler, carries the comment. Dead code with no comment, or a silencing statement removed, is a violation.
- **Applies when:** a value-returning function ends in an error call, or flow analysis cannot see that a variable is always set.
- **Don't apply when:** the error function is visibly `pg_noreturn` to every supported compiler, so no warning arises.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PG-DOC-004: State the cost of each container operation that is O(n) or worse in its header comment, and name the cheaper alternative where there is one.

- **Rationale:** Generic containers are easy to misuse in loops; a visible cost warning prevents accidental quadratic code.
- **Evidence:**
  - `src/backend/nodes/list.c:435-436`: "this takes time proportional to the distance to the end of the list".
  - `src/backend/nodes/list.c:935-940`: "Consider reversing the list order so that you can use list_delete_last() instead ... you can make an efficient stack from a List, but not an efficient FIFO queue."
  - `src/backend/nodes/list.c:1060-1063`: "time proportional to the product of the list lengths, so beware of using it on long lists".
  - `src/backend/lib/ilist.c:28`: "Caution: this is O(n); consider using slist_delete_current() instead."
  - `src/backend/lib/pairingheap.c:123` "in O(1) time" and `:156` "O(log n) amortized".
  - Area B only.
- **Check:** Public container functions whose cost grows with the container's size say so in their header comment, with the alternative if one exists.
- **Applies when:** the code is a reusable container library.
- **Don't apply when:** the functions are one-off and private.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-005: Mark known warts and open design questions in place with `XXX`, followed by what is unsatisfying and why it stays.

- **Rationale:** The debt is visible and searchable without pretending to be a bug, and the explanation stops the next reader from "fixing" it without the context.
- **Evidence:**
  - `src/backend/utils/mmgr/generation.c:898`: "XXX Perhaps we should annotate this condition with unlikely()?"; `src/backend/utils/mmgr/slab.c:1008`.
  - `src/backend/utils/hash/dynahash.c:525-529`: "XXX: In case of a shared memory hash table ... That's a little ugly, but works for now."; `src/backend/nodes/bitmapset.c:517`; `src/common/stringinfo.c:181-184` "XXX This API is ugly, but there seems no alternative given the C spec's restrictions".
  - `src/backend/utils/fmgr/dfmgr.c:361-362`: "XXX this code has to be adjusted any time the set of fields in a magic block change!"
  - `src/backend/storage/lmgr/lock.c:1448`: "XXX Doing numeric comparison on the lockmodes is a hack"; `src/backend/storage/lmgr/lwlock.c:1090`.
  - `src/backend/main/main.c:275-277`: "XXX The need for code here is proof that the platform in question is too brain-dead ... Avoid adding more here, if you can."
  - Search: 60 `XXX` markers in the in-scope files of areas A to G (A 7, B 5, C 6, D 18, E 17, F 6, G 1), none bare; the alternatives are rare (3 `FIXME`, no `TODO`).
  - Areas: A, B, C, D, E, F, G.
- **Check:** `rg '\bXXX\b'` finds explanations, not bare markers. A known shortcut with no note, or a bare `XXX`, is a violation.
- **Applies when:** long-lived code maintained by many people.
- **Don't apply when:** the project tracks all debt outside the code by policy.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-006: Where a change must be mirrored elsewhere and nothing enforces it, say so in a comment at each place ("keep in sync", "must match", "be sure to adjust", "see also"), and next to a table or list that others extend, write the steps for adding to it.

- **Rationale:** Cross-file obligations cannot be checked by the compiler; the comment is the only guard against changing one half of a coupled pair, and a step list lets the reviewer check each step. Hot spots where code is often added in the wrong place name the right place.
- **Evidence:**
  - `src/backend/utils/cache/syscache.c:42-65`: the "Adding system caches:" how-to block; `src/backend/utils/misc/guc_parameters.dat:15-33`: the "TO ADD AN OPTION" checklist.
  - `src/include/fmgr.h:470-471`: "when changing the contents of Pg_abi_values, be sure to adjust the incompatible_module_error() function in dfmgr.c"; `src/backend/utils/cache/relcache.c:6767-6768`: "if you want to change the criterion for rels to be kept in the init file, see also inval.c".
  - `src/backend/storage/lmgr/proc.c:414-415`: "This logic must match the way the freelists were constructed in ProcGlobalShmemInit()"; `src/backend/storage/lmgr/lock.c:607-608`: "This must match proclock_hash()!".
  - `src/backend/postmaster/postmaster.c:545-548`: "CAUTION: when changing this list, check for side-effects on the signal handling setup of child processes"; `:596-598` "CAUTION: keep this in sync with tcop/postgres.c ... and with the common help() function in main/main.c"; `src/backend/main/main.c:375-376` help display "should match the options accepted by PostmasterMain() and PostgresMain()".
  - `src/backend/tcop/postgres.c:4377-4379`: "if you are tempted to add code in this vicinity, consider putting it inside InitPostgres() instead"; `:4490-4491` the same for `AbortTransaction()`.
  - `src/include/utils/guc.h:109`: "NB: see GucSource_Names in guc_tables.c if you change this."; `src/include/utils/guc_tables.h:53`: "Be sure this agrees with the way the options are categorized in config.sgml!"
  - `src/include/c.h:811`: `/* these fields must match ArrayType! */`.
  - Areas: C, D, E, F.
- **Check:** Where two places must change together and nothing generates or statically asserts the link, at least one carries a comment naming the other, and a list others extend has its steps written beside it. A parallel list with no pointer is a violation; a change to a coupled structure that skips a place its comment names is a violation.
- **Applies when:** any cross-file coupling the build cannot check.
- **Don't apply when:** the coupling is generated or statically asserted; prefer that.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-007: Write each subsystem's design in prose next to its code, as a README in its directory or a long comment at the top of the file, and for data shared between processes state which lock, atomic or barrier protects each field.

- **Rationale:** Memory-context lifetimes, invalidation timing and concurrency protocols cannot be read off the code; a reviewer needs the stated rules (who may write what, under which lock) to judge a change, and keeping them beside the code keeps them found and updated.
- **Evidence:**
  - READMEs: `src/backend/utils/mmgr/README` (527 lines, "Memory Context System Design Overview"), `src/backend/utils/resowner/README` (177), `src/backend/nodes/README` (115), `src/backend/lib/README` (31), `src/backend/utils/fmgr/README` (439), `src/backend/storage/lmgr/README` (731: lock kinds, partitioning, fast path, deadlock detection) and `README.barrier` (197), `src/backend/utils/misc/README` (294, "GUC Implementation Notes").
  - Directories without a README use top-of-file essays: `src/backend/utils/cache/inval.c:6-107` ("This is subtle stuff, so pay attention"); `src/backend/storage/ipc/sinvaladt.c:30-101` ("Access to the shared sinval array is protected by two locks", and why the spinlock is needed as a memory barrier at `:88-101`).
  - `src/backend/storage/ipc/shm_mq.c:34-46`: "Some notes on synchronization": which side writes which field, which fields `mq_mutex` protects and which are written atomically.
  - `src/backend/storage/ipc/procsignal.c:56-58` "The fields in each slot are protected by a spinlock, pss_mutex", and `:73-77` `/* protects the above fields */` and "(not protected by pss_mutex)".
  - `src/backend/postmaster/bgworker.c:87-95`: one counter "protected by BackgroundWorkerLock", the other "modified only by the postmaster, lockless".
  - Areas: A, B, C, D, E.
- **Check:** Each subsystem directory has a README or its main file opens with a design comment. For each shared struct, a comment states the lock or ordering rule for each field or field group; a new shared field with no protection note is a violation.
- **Applies when:** a subsystem has rules a reader cannot infer from one function, above all data shared between processes or threads.
- **Don't apply when:** simple code whose behaviour is clear from its functions, or data private to one execution context.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-008: Close each header's include guard with `#endif` followed by a comment naming the guard.

- **Rationale:** The matching `#ifndef` is often hundreds of lines up; the comment confirms that the final `#endif` closes the guard and not some inner block.
- **Evidence:**
  - `src/include/c.h:1532` `#endif /* C_H */` (a 1532-line file); `src/include/postgres.h:576`; `src/include/port.h:585`.
  - `src/include/utils/elog.h:539`, `src/include/nodes/pg_list.h:718`, `src/include/fmgr.h:865`, `src/include/storage/lock.h:459` (`/* LOCK_H_ */`), `src/include/utils/guc.h:515`.
  - Search: 76 of the 77 guarded in-scope headers (memory, error, node, container, fmgr, cache, lock and IPC, process, GUC, base and port headers) end with `#endif /* GUARD */`; the exception is `src/include/postmaster/interrupt.h`, a 32-line header.
  - Areas: A, B, C, D, E, F.
- **Check:** Compare the final `#endif` of each header with its guard macro; a bare `#endif` or a comment naming a different macro is a violation.
- **Applies when:** C/C++ headers with include guards.
- **Don't apply when:** `#pragma once` is used, or the header deliberately has no guard (X-macro lists, fragments included only by one parent).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PG-DOC-009: Keep the origin, licence and list of local modifications at the top of imported third-party code, and leave the upstream version marker (`$OpenBSD: ...$`, `$NetBSD: ...$`, generator command) intact.

- **Rationale:** This keeps the licence terms and makes it possible to diff against upstream or regenerate later.
- **Evidence:**
  - `src/port/strlcpy.c:12-33`: "This file was taken from OpenBSD ... The OpenBSD copyright terms follow", the `$OpenBSD: strlcpy.c,v 1.11 ...$` marker and the licence.
  - `src/include/lib/sort_template.h:65-81`: "Modifications from vanilla NetBSD source:" list and `$NetBSD: qsort.c,v 1.13 ...$`.
  - `src/port/pg_crc32c_sse42.c:80-91`: "We have modified the output to ..." and "Generated by https://github.com/corsix/fast-crc32/ using: ./generate ...", "MIT licensed".
  - `src/port/timingsafe_bcmp.c:1-5`: the `$OpenBSD$` marker; `src/port/snprintf.c:1-8`: the original copyright holders kept above the project's.
  - Area F only; the other in-scope areas contain no imported code (no non-PostgreSQL copyright line or BSD marker in their files).
- **Check:** Every file or block not written by the project names its source and licence, keeps its upstream marker, and lists local changes.
- **Applies when:** vendoring small pieces of external code.
- **Don't apply when:** dependencies are consumed as packages.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-DOC-010: Write only `/* */` comments, with multi-line comments as a block with ` * ` on every line and a `/*----------` opening on any indented block whose line breaks matter, and format all code with the project's pinned pgindent.

- **Rationale:** Mechanical formatting removes style arguments from review and keeps diffs free of whitespace noise; pinning the tool versions keeps output identical across machines. pgindent reflows indented comment blocks as plain text, so the dash form marks the ones (tables, diagrams, worked examples) that must keep their layout. `//` comments are banned so the whole tree looks the same.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:9-26`: 4-column tabs kept as tabs, BSD brace layout, readable in 80 columns; `:28-53`: no C++ comments, the block style, and the dash protection; `:917-922`: `//` comments are among the C11 features not permitted.
  - `src/tools/pgindent/README:4-5`: pgindent "should be run for every commit"; `:18-19` perltidy pinned to 20230309; `:44-47` new typedefs go in `typedefs.list`; `:112-118` the dash protection.
  - `src/tools/pgindent/pgindent:37-42`: pinned `pg_bsd_indent` 2.1.3 and its options (`-bl`, `-di12`, `-i4 -l79 -ts4`); `:5-9` `--check` exits 2 when files would change; `:251-254` converts `//` to `/* */` and shields dash-protected comments.
  - `src/test/perl/README:47-48`: test scripts are run through perltidy with the project profile.
  - Dash-protected blocks in the code: `src/backend/utils/mmgr/aset.c:283` (a derivation), `src/backend/utils/cache/syscache.c:290` (an event sequence), `src/backend/storage/lmgr/deadlock.c:986` (an algorithm with variable legend), `src/backend/postmaster/postmaster.c:2875` (a translator note).
  - Search: no line beginning with `//` in any in-scope `.c` file of areas A to G; indented `/*----` blocks appear in areas A to E.
  - Areas: A, B, C, D, E, F, G.
- **Check:** Grep for `//` comments; run `pgindent --check` and expect no changes; look for ASCII tables or diagrams in indented comments that lack the dash protection.
- **Applies when:** a multi-contributor codebase that runs an automatic formatter which reflows comments.
- **Don't apply when:** languages or tools where `//` is the only line comment; the particular style is the project's choice.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-DOC-011: Write example and test modules as documented templates: the header says which pattern the module shows and which parts a reader would replace for their own use.

- **Rationale:** Test modules double as the reference for extension authors; saying what is boilerplate and what is specific keeps copies correct.
- **Evidence:**
  - `src/test/modules/worker_spi/worker_spi.c:3-8`: "Sample background worker code that demonstrates various coding patterns: ...".
  - `src/test/modules/test_shm_mq/worker.c:38-47`: "Most of the logic here is fairly boilerplate stuff ... The application-specific bits of logic that you'd replace for your own worker are attach_to_queues() and copy_messages()."
  - `src/test/modules/test_shm_mq/README:1-5`: "a demonstration of how these facilities can be used, and a unit test of those facilities".
  - `src/test/modules/injection_points/specs/basic.spec:1-5`: "Feel free to use it as a template".
  - Area G only.
- **Check:** Example and test code says what it demonstrates and which parts are generic.
- **Applies when:** a project with a public extension API whose tests are also its examples.
- **Don't apply when:** purely internal tests nobody is expected to copy.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### PG-TST-001: Compile debug instrumentation in by named switches whose `#else` branch defines the same macros as no-ops, so call sites stay unconditional; cheap checkers switch on automatically with assertions, costly ones stay as commented-out `#define`s in `pg_config_manual.h`, and the single `cassert` build option turns on the family.

- **Rationale:** Use-after-free, overruns, stale cache entries and dangling container pointers usually work by luck in normal runs. Built-in checkers make them fail loudly in developer and CI builds at no cost to production builds. One switch gives a developer the whole set; per-checker switches let a costly one (random fill, forced relocation, lock tracing) be used alone; no-op `#else` definitions keep the call sites free of `#ifdef`.
- **Evidence:**
  - `src/include/pg_config_manual.h:226-230`: a section headed "The following symbols are for enabling debugging code, not for controlling user-visible features".
  - `src/include/pg_config_manual.h:263-269`, `:272-278`: `CLOBBER_FREED_MEMORY` defined under `USE_ASSERT_CHECKING`, `MEMORY_CONTEXT_CHECKING` under assertions or `USE_VALGRIND`; `:288-303`: `DISCARD_CACHES_ENABLED` ("USE_ASSERT_CHECKING builds default to enabling this"); `:327-338`: `DEBUG_NODE_TESTS_ENABLED`, the same.
  - `src/include/pg_config_manual.h:261`, `:281-286`, `:348-352`, `:354-357`: `USE_VALGRIND`, `RANDOMIZE_ALLOCATED_MEMORY` ("horrendously expensive"), `REALLOCATE_BITMAPSETS` and `LOCK_DEBUG` left as commented-out opt-ins, each with its explanatory paragraph.
  - `src/backend/utils/mmgr/memdebug.c:14-29`: documents `CLOBBER_FREED_MEMORY` (freed memory overwritten with 0x7F) and `MEMORY_CONTEXT_CHECKING` (0x7E sentinel past the requested size).
  - `src/include/utils/memdebug.h:20-33`: without `USE_VALGRIND`, every Valgrind client request is defined as `do {} while (0)`.
  - `src/backend/utils/mmgr/aset.c:798-807`: `set_sentinel` under `MEMORY_CONTEXT_CHECKING`, `randomize_mem` under `RANDOMIZE_ALLOCATED_MEMORY`; `src/backend/utils/mmgr/generation.c:764-775`: the same check reports a double `pfree` as ERROR and a write past the chunk end as WARNING.
  - `src/backend/nodes/list.c:27-45`: `DEBUG_LIST_MEMORY_USAGE` "causes the List operations to forcibly move all cells", enabled automatically under `USE_VALGRIND`; `src/backend/nodes/bitmapset.c:24-30`: `REALLOCATE_BITMAPSETS` reallocates the set on every change to catch callers that keep the old pointer.
  - `src/include/lib/ilist.h:125-129`: `ILIST_DEBUG` "rather expensive, so it's not enabled by default even when USE_ASSERT_CHECKING"; `:291-305`: its `#else` defines `dlist_check` and friends as `((void) (head))`.
  - `src/backend/utils/hash/dynahash.c:82-84`: `HASH_STATISTICS` compilation control.
  - `src/backend/utils/cache/inval.c:941-975`: `debug_discard_caches` forces cache flushes "anytime a flush could happen", compiled under `DISCARD_CACHES_ENABLED`; `src/backend/utils/cache/catcache.c:1675-1678`, `:1701-1703` and `src/backend/utils/cache/relcache.c:2260-2264`, `:2294`: `CATCACHE_FORCE_RELEASE`/`RELCACHE_FORCE_RELEASE` free entries at refcount zero, "in combination with aset.c's CLOBBER_FREED_MEMORY"; `src/backend/utils/cache/catcache.c:2178-2189`: assert builds make the in-progress-entry path fail about 0.1% of the time so callers' retry paths get coverage.
  - `src/backend/storage/lmgr/lwlock.c:292-295` and `src/backend/storage/lmgr/lock.c:414-417`: `#else /* not LOCK_DEBUG */` defines `PRINT_LWDEBUG`, `LOG_LWDEBUG`, `LOCK_PRINT`, `PROCLOCK_PRINT` as `((void) 0)`; `src/backend/storage/lmgr/lwlock.c:1264-1265`, `:1287-1288`: dtrace probes with costly arguments are guarded by `TRACE_POSTGRESQL_*_ENABLED()`.
  - `meson_options.txt:38-47`: developer options `cassert` and `injection_points`, both off by default; `meson.build:506-507`: `cassert` sets `USE_ASSERT_CHECKING`.
  - `.github/workflows/pg-ci.yml:66`: `-Dcassert=true -Dinjection_points=true` for the meson jobs; `:502-504`: alignment and undefined-behaviour sanitizers plus `-DRELCACHE_FORCE_RELEASE`; `:529`: `--enable-cassert --enable-injection-points` for the autoconf job; `:671`: address sanitizer.
  - Areas reached: A (mmgr), B (nodes, lib, dynahash), C (inval, catcache, relcache), D (lwlock, lock), F (`pg_config_manual.h`), G (meson options, CI).
- **Check:** Every debug macro defined under a switch has a no-op definition in the `#else`, and call sites are not wrapped in their own `#ifdef`. Each switch is listed and explained in `pg_config_manual.h` (or at the top of the file it controls). A cheap checker that `cassert` does not turn on, an expensive one turned on by default, or a dtrace probe with costly arguments and no `_ENABLED()` guard is a violation.
- **Applies when:** A C project has costly self-checks that are worth running in developer and CI builds but not in production.
- **Don't apply when:** The check is cheap enough to leave on always, or is better as a run-time setting.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PG-TST-002: Report misuse loudly at run time: resources still held at commit each get a WARNING, and a bad pointer passed to `pfree` or `repalloc` reaches an erroring stub instead of corrupting memory.

- **Rationale:** Silent leaks and stray frees become visible messages during regression runs, where they can be fixed, instead of crashes far from the cause.
- **Evidence:**
  - `src/backend/utils/resowner/README:172-177`: "If there are any resources still held at commit, ResourceOwnerRelease will print a WARNING on each such resource"; at abort, leftovers are normal.
  - `src/backend/utils/resowner/resowner.c:388-396`: under `printLeakWarnings`, `elog(WARNING, "resource was not closed: %s", ...)` using the kind's `DebugPrint` or a default name-and-pointer string.
  - `src/include/utils/memutils_internal.h:121-139`: method IDs 0, 1, 2 and 15 are reserved for the bit patterns of never-used memory, glibc chunks and wiped memory, so a bogus pointer selects no real allocator.
  - `src/backend/utils/mmgr/mcxt.c:58-62` (`BOGUS_MCTX`) and `:302-320`: those IDs map to `BogusFree`/`BogusRealloc`, which `elog(ERROR, "pfree called with invalid pointer %p (header 0x...)")`.
  - Local to area A: memory contexts and resource owners.
- **Check:** A new resource kind supplies a `DebugPrint` (or accepts the default leak WARNING) and is Forgotten on the normal path; a new chunk format does not take a reserved method ID. Silently ignoring an unreleased resource at commit is a violation.
- **Applies when:** Adding a resource kind, an allocator or a chunk header format.
- **Don't apply when:** On abort paths, where release without Forget is normal.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-003: Give containers and node types debug dump functions that print their internal state, and check node support code by round-trip modes (copy then compare, write then read then compare) that assert builds enable.

- **Rationale:** A readable dump of a broken structure finds the cause faster than a debugger. Missing or stale copy, equal, out or read support for a node field stays silent until a rare path hits it; running real queries through the round trips finds it.
- **Evidence:**
  - `src/backend/lib/dshash.c:793-799`: `dshash_dump` prints the table's internal state to stderr; `src/backend/lib/pairingheap.c:300-336` with `src/include/lib/pairingheap.h:16-17`: `pairingheap_dump` under `PAIRINGHEAP_DEBUG`; `src/backend/utils/hash/dynahash.c:820-832`: `hash_stats` under `HASH_STATISTICS`.
  - `src/backend/nodes/README:28-30`: output functions exist for other node types "because they are very handy for debugging"; `src/backend/nodes/outfuncs.c:757-765`: an unknown node type gets a WARNING, not an ERROR, because "it's too useful to be able to dump structures that outNode only understands part of".
  - `src/backend/nodes/README:101-105`: new node types should be tested with `debug_copy_parse_plan_trees`, `debug_write_read_parse_plan_trees` and `debug_raw_expression_coverage_test`; `src/include/pg_config_manual.h:327-338`: those GUCs exist under `DEBUG_NODE_TESTS_ENABLED`, on with assertions.
  - `src/backend/tcop/postgres.c:630-661`: the hook site, copying and write/read round-tripping raw parse trees and warning if `equal()` fails.
  - `src/backend/nodes/readfuncs.c:20-23` and `src/backend/nodes/read.c:34-37`: `restore_location_fields` exists so the write/read test causes no change in node contents.
  - Similar dumps elsewhere: `src/backend/utils/mmgr/mcxt.c:857-866` (`MemoryContextStats`, "just a debugging utility"), `src/backend/storage/lmgr/lock.c:4275-4282`, `:4315` (`DumpLocks`/`DumpAllLocks` under `LOCK_DEBUG`).
  - Local: the round-trip test modes exist only for node support code (area B); the dump functions alone recur in A and D.
- **Check:** Non-trivial containers export or conditionally compile a dump or statistics function; every copy/compare and serialise/deserialise pair has a test mode that runs real workloads through the round trip and compares the results.
- **Applies when:** Data structures are complex (trees, partitioned tables) or are copied and serialised by generated or per-type code.
- **Don't apply when:** Simple values a debugger shows directly, or serialisation done by a library with its own tests.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-004: Bracket every blocking wait with wait-event reporting: wait primitives take a `wait_event_info` argument from the caller, and other sleeps or slow kernel calls sit between `pgstat_report_wait_start(<event>)` and `pgstat_report_wait_end()`.

- **Rationale:** Administrators and tests can see in `pg_stat_activity` what a stuck process is waiting for; tests can poll for a named wait event to know a process has reached a given point.
- **Evidence:**
  - `src/include/storage/condition_variable.h:56`, `src/include/storage/barrier.h:38`, `src/include/storage/latch.h:137-139`, `src/include/storage/waiteventset.h:89`: the wait primitives take `uint32 wait_event_info`; `src/backend/storage/ipc/waiteventset.c:1064`, `:1167`: start and end around the wait.
  - `src/backend/storage/lmgr/lwlock.c:690-702`: `LWLockReportWaitStart/End` wrap the report; `:134-135`: tranche names "are user-visible as wait event names, so choose with care".
  - `src/backend/storage/lmgr/s_lock.c:148-150`: `WAIT_EVENT_SPIN_DELAY` around `pg_usleep`; `src/backend/storage/ipc/dsm_impl.c:367`, `:400`: `WAIT_EVENT_DSM_ALLOCATE` around the allocation.
  - `src/backend/utils/init/miscinit.c:1251`, `:1399`, `:1414`: lock-file reads, writes and syncs each report a wait event; `src/backend/postmaster/bgworker.c:1243-1245`: `WaitLatch(..., WAIT_EVENT_BGWORKER_STARTUP)`.
  - `src/test/modules/worker_spi/worker_spi.c:212-224`: an extension registers its own event with `WaitEventExtensionNew("WorkerSpiMain")` and waits under it; `src/test/modules/worker_spi/t/002_worker_terminate.pl:32-35` polls `pg_stat_activity` for that event; `src/test/modules/injection_points/injection_points.c:263`, `:299` and `src/test/modules/test_shm_mq/test.c:243-244` do the same.
  - Exceptions: the postmaster's own wait passes 0, commented "postmaster posts no wait_events" (`src/backend/postmaster/postmaster.c:1691-1695`); the debugger delays `PreAuthDelay`/`PostAuthDelay` sleep unreported (PG-TST-006); `src/backend/storage/lmgr/lmgr.c:722`, `:765` retry after an unreported 1 ms `pg_usleep`.
  - Areas reached: D (lwlock, s_lock, dsm_impl, waiteventset), E (miscinit, bgworker), G (worker_spi, injection_points, test_shm_mq).
- **Check:** Every `WaitLatch`, condition-variable sleep, semaphore wait, `pg_usleep` or slow system call is either given a wait event or sits inside a start/end pair. A new wait with no wait event, outside the listed exceptions, is a violation.
- **Applies when:** A multi-process server needs to show where its processes block.
- **Don't apply when:** Short CPU-bound loops, or a process with no shared-memory status slot to report into.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-TST-005: Put named injection points at rare branches and race windows, so tests can attach an action (error, notice, wait) by name at run time, order concurrent sessions with wait and wakeup, scope points to their own process, and preload a point where it must run without allocating.

- **Rationale:** Timeouts, invalidation races, early protocol errors and deadlock timing are hard to reach from a test. Named points make them deterministic, repeatable tests, and the macros compile away in builds without injection points.
- **Evidence:**
  - `src/include/utils/injection_point.h:30-40`: under `USE_INJECTION_POINTS` the macros call the run-time functions; otherwise they are `((void) name)` or `false`.
  - `src/backend/tcop/backend_startup.c:250-252`: `INJECTION_POINT("backend-initialize", NULL)` and `IS_INJECTION_POINT_ATTACHED("backend-initialize-v2-error")`; `src/backend/utils/init/postinit.c:754`: `"init-pre-auth"`; `src/backend/tcop/postgres.c:3563`, `:3576`, `:3589`: idle-in-transaction, transaction and idle-session timeouts.
  - `src/backend/storage/lmgr/proc.c:1604`: `INJECTION_POINT("deadlock-timeout-fired", NULL)`.
  - `src/backend/utils/cache/catcache.c:1960-1964`: `"catcache-list-miss-systable-scan-started"` "to help testing the recursive invalidation case", attached with `wait` at `src/test/modules/test_misc/t/007_catcache_inval.pl:55-57`; `src/backend/utils/cache/inval.c:1207`: `"transaction-end-process-inval"`, attached at `src/test/modules/injection_points/specs/syscache-update-pruned.spec:118-120`.
  - `src/test/modules/injection_points/injection_points.c:314-336`: `injection_points_attach(name, action)` maps `error`/`notice`/`wait` to a callback; `:240-299`: `injection_wait` sleeps on a condition variable until `injection_points_wakeup` (`:458`).
  - `src/test/modules/injection_points/specs/basic.spec:16-39`: isolation permutations ordering wait, wakeup and detach across two sessions.
  - `src/test/modules/injection_points/injection_points.c:489-498` and `sql/vacuum.sql:5`: `injection_points_set_local()` restricts points to the calling process and detaches them at exit, "useful to make test suites concurrent-safe"; `src/test/modules/injection_points/meson.build:70-71` and `Makefile:45-46`: installcheck disabled because "injection points are cluster-wide".
  - `src/backend/utils/misc/injection_point.c:510-517`: `InjectionPointLoad` exists for paths "where memory allocations cannot happen, like critical sections"; the hook site `src/backend/access/transam/xact.c:1382`, `:1554` loads before the critical section and runs `INJECTION_POINT_CACHED` inside it.
  - Areas reached: C (catcache, inval), D (proc.c), E (backend_startup, postinit, postgres.c), G (`injection_point.c/h`, the `injection_points` module).
- **Check:** A branch that happens only under timing or failure conditions has a named point and a test that attaches to it. Concurrency tests order sessions with wait/wakeup, not sleeps; concurrent suites scope their points to their own process; points in no-allocation regions are preloaded and run from the cache. A timeout or error path with no way to trigger it in tests is a violation.
- **Applies when:** Code with timing-dependent, concurrent or failure-only paths that ordinary inputs cannot reach reliably.
- **Don't apply when:** Paths a direct test already reaches.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PG-TST-006: Build debugger and tool hooks into process start-up: configurable delays to attach a debugger to a new child, and explicit, commented accommodations that keep Valgrind reports clean.

- **Rationale:** Short-lived forked children are hard to catch in a debugger; a delay setting gives time to attach. Small Valgrind-specific touches remove false reports so real leaks stand out.
- **Evidence:**
  - `src/backend/tcop/backend_startup.c:168-176`: "PreAuthDelay is a debugging aid ... to allow time to attach to the newly-forked backend with a debugger".
  - `src/backend/utils/init/postinit.c:1226-1228`, `:1000-1002` and `src/backend/postmaster/bgworker.c:759-761`: `PostAuthDelay` applied in backends and background workers.
  - `src/backend/main/main.c:417`: `-W NUM` "wait NUM seconds to allow attach from a debugger".
  - `src/backend/postmaster/pmchild.c:62-64`: "Dummy pointer to persuade Valgrind that we've not leaked the array of PMChild structs"; `src/backend/tcop/backend_startup.c:931-934`: "be tidy, just to avoid Valgrind complaints".
  - `src/backend/tcop/postgres.c:207-230`: `valgrind_report_error_query` under `USE_VALGRIND`, a `((void) 0)` macro otherwise, called at `:4532` to name the query behind a Valgrind error.
  - Local to area E: process start-up.
- **Check:** Process start-up offers a way to pause for a debugger; memory-tool workarounds are explicit and commented in the code. Valgrind suppressions in place of fixing reachable leaks, or no way to debug a child process, is a violation.
- **Applies when:** Multi-process servers whose children are forked and short-lived.
- **Don't apply when:** Single-process programs run under a debugger directly.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-007: Exempt code from sanitizers only per function, with the `pg_attribute_no_sanitize_address()`/`pg_attribute_no_sanitize_alignment()` macros, never for a whole file or build.

- **Rationale:** Sanitizer builds stay useful across the tree; the few deliberate unaligned or over-reading accesses are marked where they happen.
- **Evidence:**
  - `src/include/c.h:193-216`: the two macros, with "Think twice before using this!" and "Think twice before using it on non-x86-specific code!", plus the compiler flags to test with.
  - `src/port/pg_crc32c_sse42.c:26-29`, `:37-39`: the attribute on one function, with "NB: We do unaligned accesses here. The Intel architecture allows that".
  - `src/include/port/pg_crc32c.h:67`: the same attribute on the inline dispatcher; `src/port/pg_popcount_x86.c:255`, `:281`: on two SSE4.2 popcount functions.
  - `src/include/common/hashfn_unstable.h:251-259`: `pg_attribute_no_sanitize_address()` on one function, with a comment saying why the word-at-a-time read cannot fault.
  - Search: these five uses (plus the JIT's out-of-scope pragma for its global type variables) are every exemption in `src` and `contrib`; all in-scope ones are per function. A justifying comment sits beside two of them; the popcount functions rely on their x86-only context.
  - `.github/workflows/pg-ci.yml:482`, `:502`, `:671`: CI builds with `-fno-sanitize-recover=all` and the alignment, undefined and address sanitizers on the whole tree.
  - Local to area F (port library and base headers).
- **Check:** Search for `no_sanitize`. Each use is the project macro on one function, ideally with a nearby comment giving the reason. A sanitizer flag removed for a file, a directory or the build is a violation.
- **Applies when:** A project runs sanitizer CI.
- **Don't apply when:** Sanitizers are not used.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PG-TST-008: Write regression tests as SQL scripts whose complete output is diffed against a checked-in expected file, handle legitimate variation with numbered alternative files (`name_1.out` … `name_9.out`), and report the closest diff.

- **Rationale:** Comparing the whole output catches any change in behaviour, messages and row order included, with no assertions to write; alternative files absorb known differences without weakening the comparison.
- **Evidence:**
  - `src/test/regress/pg_regress.c:1417-1463`: `results_differ` diffs against the expected file and passes if the diff is empty.
  - `src/test/regress/pg_regress.c:1468-1502`: tries `_0`..`_9` alternatives and keeps the one with the fewest diff lines; `:1504-1529`: falls back to the canonical file; `:1531-1550`: appends the best diff to the diffs file.
  - `src/test/regress/pg_regress.c:1565-1610`: only the first 80 lines of diff are echoed, so one crash does not flood the log.
  - `src/test/modules/injection_points/expected/syscache-update-pruned_1.out`: an alternative expected file in use (46 `*_N.out` files under `src/test`); `src/test/modules/test_resowner/expected/test_resowner.out:1-22`: expected output including NOTICEs.
  - Local to area G (test driver).
- **Check:** Tests compare full output with a reviewed expected file; variant files are numbered and few; no test hides differences by filtering its output.
- **Applies when:** Systems with a textual interface (SQL, CLI, protocol) whose output is deterministic.
- **Don't apply when:** Output depends on time, randomness or concurrency in ways that cannot be pinned; use self-checking tests (PG-TST-012).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-TST-009: Pin every environment setting that can change test output (message language, time zone, date and interval styles, client encoding) and clear inherited connection variables, in one list per driver, with the drivers' lists pointing at each other.

- **Rationale:** Expected-output tests are deterministic only if locale, time zone and connection defaults are fixed; stray `PG*` variables could point a test at the wrong server.
- **Evidence:**
  - `src/test/regress/pg_regress.c:781-783`: clears `LANGUAGE` and `LC_ALL`, sets `LC_MESSAGES=C`; `:788-791`: client encoding; `:796-797`: `PGTZ=America/Los_Angeles`, `PGDATESTYLE`; `:804-815`: `intervalstyle` added through `PGOPTIONS`.
  - `src/test/regress/pg_regress.c:817-829`: clears connection variables; "This list should be kept in sync with PostgreSQL/Test/Utils.pm".
  - `src/test/perl/PostgreSQL/Test/Utils.pm:117-156`: the Perl side sets `LC_MESSAGES`/`LC_NUMERIC` to C and deletes the same variables; "This list should be kept in sync with pg_regress.c".
  - `meson.build:3952`: the cached initdb template is built with `--lc-messages=C`.
  - Local to area G (test drivers).
- **Check:** Find where each test harness sets up its environment; every output-affecting setting is pinned and inherited connection settings cleared. Duplicated lists point to each other.
- **Applies when:** Tests compare output text that depends on locale, time or configuration.
- **Don't apply when:** Tests whose purpose is behaviour under varying locales; set those explicitly per test.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-010: Make every test driver emit TAP, with diagnostics on stderr, and start every Perl TAP test with the shared prologue (`use strict; use warnings FATAL => 'all';` and the `Cluster`/`Utils`/`Test::More` modules), end it with `done_testing();`, and raise `$Test::Builder::Level` in every helper that calls test functions.

- **Rationale:** One protocol lets the build system run and count C, SQL and Perl tests the same way; keeping diagnostics off the protocol stream keeps the parser reliable. The shared prologue turns sloppy Perl into failures, `done_testing` catches scripts that stop early, and bumping the level makes failures point at the test's line, not the helper's.
- **Evidence:**
  - `src/test/regress/pg_regress.c:84-96`, `:160-172`: TAP message types and `plan`/`note`/`diag`/`bail` macros; `:284-305`: `ok`/`not ok` lines; `:2716`: the plan at the end.
  - `src/test/regress/pg_regress.c:359-367`: diagnostics and Bail go to stderr, "hidden by prove unless printed to stderr".
  - `meson.build:4042`, `:4115`: `'protocol': 'tap'` for regress/isolation suites and for Perl TAP suites.
  - `src/test/perl/PostgreSQL/Test/Utils.pm:237-245`: TAP output goes to the real stdout and is copied to the per-test log.
  - `src/test/perl/README:58-80`, `:82-87`: the required prologue, epilogue and level rule; `src/test/perl/PostgreSQL/Test/Utils.pm:1009` and `src/test/perl/PostgreSQL/Test/Cluster.pm:2592`: helpers doing `local $Test::Builder::Level = $Test::Builder::Level + 1;` (12 and 11 occurrences).
  - Search: all 269 `t/*.pl` files under `src/test` and `src/bin` have `use strict;` and `done_testing();`; 262 have `use warnings FATAL => 'all'`, and 7 use plain `use warnings` (e.g. `src/test/subscription/t/036_sequences.pl:6`).
  - Local to area G (test drivers and Perl framework).
- **Check:** Each runner's output is parseable TAP, and a failure produces a `not ok` line plus diagnostics, not just a non-zero exit. Grep Perl tests for the prologue and `done_testing`, and helpers that call `ok`/`is`/`like` for the level bump.
- **Applies when:** Projects with test suites in several languages or frameworks; Perl tests built on Test::More.
- **Don't apply when:** A single-framework project whose runner already reports structured results.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-011: Give each test run its own throw-away server (temporary data directory, private socket directory, a port from a private range locked per run), delete it when everything passes, and keep it with its logs when anything fails.

- **Rationale:** Private instances let suites run in parallel without interfering; a failed instance and its logs are what make intermittent failures debuggable; deleting on success saves disk.
- **Evidence:**
  - `src/test/regress/pg_regress.c:2337-2346`: default port in the private range 49152-65535, derived from the version; `:2533-2555`: steps past ports already in use; `:512-517`: `make_temp_sockdir` creates a private socket directory with `mkdtemp`.
  - `src/test/regress/pg_regress.c:2701-2711`: "If there were no errors, remove the temp instance ... (If there were errors, we leave the instance in place for possible manual investigation.)"; `:2726-2737`: diffs and log kept only on failure.
  - `src/test/perl/PostgreSQL/Test/Cluster.pm:128-134`: server port range; `:164-175`: port lock directory; `:1990-2018`: the `END` block stops every node and cleans it only when all tests passed, unless `PG_TEST_NOCLEAN` is set.
  - `src/test/perl/PostgreSQL/Test/Utils.pm:272-282`: temporary directories kept unless the script exited 0 with all tests passing; `src/test/perl/README:32-36` states it.
  - Local to area G (test drivers).
- **Check:** Does each test get an isolated instance? After a failing run, are the data directory and logs still there? After a passing run, are they gone?
- **Applies when:** Integration tests against a stateful server or service.
- **Don't apply when:** Pure in-process unit tests.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-012: Test internal C interfaces through a small extension in `src/test/modules/<name>` that exposes SQL-callable test functions and does its checking in C, failing with `elog(ERROR)` or `Assert`, keeping SQL output short or emitting NOTICEs on purpose to make internal ordering visible.

- **Rationale:** Infrastructure such as resource owners, message queues or red-black trees has no SQL surface; a test extension reaches it from the ordinary regression driver. Checking inside C verifies invariants that never show in output.
- **Evidence:**
  - Layout: all 59 directories under `src/test/modules` have both a `Makefile` and a `meson.build`; 60 of 61 `*--*.sql` scripts start with the `\echo Use "CREATE EXTENSION ..." \quit` guard (or the `ALTER EXTENSION` form for update scripts), e.g. `src/test/modules/test_resowner/test_resowner--1.0.sql:3-4`; `src/test/modules/test_resowner/test_resowner_basic.c:18`, `:48`: `PG_MODULE_MAGIC` and `PG_FUNCTION_INFO_V1`.
  - Self-checks: `src/test/modules/test_rbtree/test_rbtree.c:186-195` ("left-right walk gives elements not in sorted order"); `src/test/modules/test_shm_mq/test.c:257-275` (`verify_message`); `src/test/modules/test_integerset/test_integerset.c:226-228`; `src/test/modules/test_bitmapset/test_bitmapset.c:71-77` (an `EXPECT_TRUE` macro reporting the expression, file and line); `src/test/modules/test_resowner/test_resowner_many.c:276`, `:285-286` (`Assert` on resource counts).
  - Quiet output on purpose: `src/test/modules/test_rbtree/sql/test_rbtree.sql:3-7` and `src/test/modules/test_shm_mq/sql/test_shm_mq.sql:3-7`: "These tests don't produce any interesting output ... none of their internal sanity tests fail".
  - Ordering made visible: `src/test/modules/test_resowner/test_resowner_basic.c:23-26`, `:38` (the release callback emits a NOTICE) with `expected/test_resowner.out:4-18`.
  - Local to area G (test modules).
- **Check:** For each internal API, a test module calls it directly and checks results in C. Internal infrastructure tested only indirectly through high-level SQL behaviour, or a test function that returns without verifying anything, is a violation.
- **Applies when:** Infrastructure layers with no direct user interface, in a system with a loadable-module mechanism.
- **Don't apply when:** The component can be linked into a standalone unit-test binary more cheaply.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-TST-013: Choose test sizes so each run crosses the data structure's internal representation thresholds (small inline array to hash table, one segment to several, below and above 2^32), and say in a comment which threshold each case targets.

- **Rationale:** Bugs cluster where an implementation switches representation or width; picking parameters on purpose reaches those paths instead of hoping random sizes do.
- **Evidence:**
  - `src/test/modules/test_resowner/sql/test_resowner.sql:3-10`: "everything fits in the small array", "to exercise the hash table", "to test extending the hash table".
  - `src/test/modules/test_integerset/test_integerset.c:77`, `:81`, `:85`: patterns with "distance > 2^32" and "> 2^60"; `:108-111`: corner values `0`, `1`, `PG_UINT64_MAX - 1`, `PG_UINT64_MAX`.
  - `src/test/modules/test_dsa/test_dsa.c:125-131`: allocation sizes chosen to exercise segment creation, "including the odd-sized segment path".
  - `src/test/modules/test_bitmapset/sql/test_bitmapset.sql:30-31`: "Force repalloc() with larger set".
  - Local to area G (test modules).
- **Check:** For containers and allocators with size-dependent internals, the tests name the thresholds they cross.
- **Applies when:** Data structures with representation changes, growth steps or width boundaries.
- **Don't apply when:** Uniform implementations with no size-dependent paths.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PG-TST-014: Wait for asynchronous conditions by polling with a bounded timeout that the environment can scale (`PG_TEST_TIMEOUT_DEFAULT`, `PGCTLTIMEOUT`), not with a fixed sleep, and print the last observed state when the timeout expires.

- **Rationale:** Fixed sleeps are either too slow or flaky on loaded machines; polling returns as soon as the condition holds, and one scalable timeout lets slow hosts pass without editing tests.
- **Evidence:**
  - `src/test/perl/PostgreSQL/Test/Utils.pm:180-182`: `$timeout_default` from `PG_TEST_TIMEOUT_DEFAULT`, default 180; `src/test/perl/README:26-30` states it.
  - `src/test/perl/PostgreSQL/Test/Cluster.pm:2762-2811`: `poll_query_until` retries every 0.1 s up to `10 * timeout_default`, then prints the query, the expected and the last actual output; `:3666-3671`: `wait_for_log` polls the server log through `wait_for_file`.
  - `src/test/modules/worker_spi/t/002_worker_terminate.pl:32-35`, `:50-52`: a test using `poll_query_until` and `wait_for_log`.
  - `src/test/regress/pg_regress.c:2579-2603`: server start-up polled `WAIT_TICKS_PER_SECOND` times a second up to `PGCTLTIMEOUT` (default 60).
  - Exceptions: 13 of the 269 Perl test scripts call `sleep`/`usleep`, mostly as the tick of a hand-written poll loop; a few fixed sleeps remain (e.g. `src/test/modules/brin/t/01_workitems.pl:56`, `src/bin/pg_ctl/t/004_logrotate.pl:109`).
  - Local to area G (test drivers and Perl framework).
- **Check:** Grep tests for `sleep`/`usleep` used to wait for a state change; each should be a poll with the shared timeout, and a timeout failure should print what was last seen.
- **Applies when:** Tests that observe other processes, servers or asynchronous work.
- **Don't apply when:** The delay itself is under test; measure it instead of waiting on it.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PG-TST-015: Keep optional and test-only material out of the default run and install: gate expensive or build-dependent tests behind explicit opt-ins that report "skipped" with a reason, and install test-only modules only into the temporary test installation.

- **Rationale:** Default test runs stay fast and safe (no huge runtimes, no network listeners), a missing optional feature shows as a skip instead of a pass or a failure, and test helpers such as `injection_points` never ship in a production install.
- **Evidence:**
  - `meson_options.txt:49-50`: `PG_TEST_EXTRA`, overridable from the environment; `meson.build:3982-3986`: passed to `testwrap`; `meson.build:4091-4094`: TAP suites marked `--skip 'TAP tests not enabled'` when TAP is off.
  - `src/test/modules/xid_wraparound/t/004_notify_freeze.pl:16-18`: `plan skip_all => "test xid_wraparound not enabled in PG_TEST_EXTRA"`.
  - `src/test/modules/worker_spi/t/002_worker_terminate.pl:13-16` and `src/test/modules/test_misc/t/007_catcache_inval.pl:14-17`: `plan skip_all => 'Injection points not supported by this build'`.
  - `src/test/modules/injection_points/meson.build:3-4` (`subdir_done()` without the option) and `Makefile:68` ("injection points are disabled in this build").
  - `meson.build:3692-3694`: "install these files only during test, not main install"; `:3715-3717`: test libraries added to `testprep_targets`; `:3829-3838`: the `install-test-files` target; `:3900-3905`: it runs into the temporary installation as a setup test.
  - `src/test/modules/test_resowner/meson.build:18-23`, `src/test/modules/test_shm_mq/meson.build:19-24`, `src/test/modules/injection_points/meson.build:22-27`: each module appends itself to `test_install_libs`/`test_install_data`.
  - Local to area G (build files and test modules).
- **Check:** Tests that need optional features or are costly check an opt-in and skip with a message; none fails on a build without the feature. Test-only modules appear in the test installation but not in the normal install manifest.
- **Applies when:** Suites with slow or environment-dependent tests, or projects that build test plug-ins beside the product.
- **Don't apply when:** Every test can always run cheaply, and test helpers are linked statically into the test binary.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language
