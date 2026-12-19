# redis standards

| | |
|---|---|
| Codebase | redis (`~/Documents/opensource/redis`) |
| Version | `unstable` branch (`src/version.h` reads 255.255.255, the development placeholder) |
| Commit | `41eb2cb37` (2026-12-18) |
| Extracted | 2026-12-19 |
| Scope | The redis server's core on Linux (epoll, the jemalloc-backed allocator wrapper): the server and event loop, client handling and the protocol, the core data structures, the string, list, hash, set and sorted-set types, the keyspace (databases, expiry, eviction, lazy free, defrag), persistence (RDB, AOF) and replication, and the build, debug and test support. Left out: cluster, sentinel, the module API, scripting and functions, ACL, TLS, the command-line tools (`redis-cli`, `redis-benchmark`, the checkers), the extra data types (streams, geo, hyperloglog, bitops, arrays, vector sets), `deps/`, and the other operating systems and event backends. Where core code calls into a left-out part, rules describe only the hook. Rules describe how the core is normally written, not its edge cases. |
| Areas | A server: `server.c/h`, `ae.c/h`, `ae_epoll.c`, `anet.c/h`, `connection.c/h`, `socket.c`, `config.c/h`, `bio.c/h`, `monotonic.c`, `atomicvar.h` · B clients: `networking.c`, `iothread.c`, `multi.c`, `blocked.c`, `pubsub.c`, `tracking.c`, `timeout.c`, `notify.c` · C structures: `sds`, `dict`, `adlist`, `listpack`, `quicklist`, `intset`, `rax`, `zmalloc`, `util` and their allocator headers · D types: `object.c/h`, `t_string.c`, `t_list.c`, `t_set.c`, `t_hash.c`, `t_zset.c`, the command table and its generator · E keyspace: `db.c`, `expire.c`, `evict.c`, `lazyfree.c`, `kvstore.c/h`, `ebuckets.c/h`, `defrag.c` · F persistence: `rdb.c/h`, `rio.c/h`, `aof.c`, `childinfo.c`, `replication.c` · G build and tests: the Makefiles, `debug.c`, `redisassert.c/h`, `testhelp.h`, `tests/`, `.github/`, `utils/`, `CONTRIBUTING.md`, `MANIFESTO`. All source files are under `src/`. |
| Sampled | Read in part: `server.c`, `server.h`, `config.c`, `networking.c`, `iothread.c`, `dict.c`, `listpack.c`, `quicklist.c`, `rax.c`, `zmalloc.c`, `util.c`, `t_set.c`, `t_hash.c`, `t_zset.c`, `db.c`, `kvstore.c`, `ebuckets.c`, `defrag.c`, `rdb.c`, `aof.c`, `replication.c`, `debug.c`, and a selection of the Tcl test units. Every claim about "all" or "every" rests on a search across the in-scope tree. |
| Rules | 154 (core: 107, local: 47) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the redis source root, and each was opened in the source and confirmed while the set was merged.
A rule is core when its checked evidence spans at least three of the seven areas above.

## Character of the codebase

redis is a single-threaded, in-memory data server whose code is organised around one global
`server` struct, one event loop and a small number of hand-built data structures. Most of its
rules serve three aims: keep the main thread from ever stalling, use memory compactly and account
for every byte, and keep the dataset consistent across replicas, the AOF and restarts.

- **Libraries below, server above.** The data structures and infrastructure (`sds`, `dict`,
  `listpack`, `ae`, `anet`) never include `server.h`. The server reaches into them only through
  type callback structs and hooks it installs, and they assert through their own small header.
  Above them, the server keeps its state in one global struct, read directly.
- **Never stall the main thread.** Work per event-loop pass is bounded by a count or time budget
  and resumes where it stopped. Blocking system calls and large frees go to background threads.
  Time comes from a cached clock, and work that dirties pages pauses while a fork child exists.
- **Compact first, general later.** Every value starts in the narrowest encoding that fits
  (integers in the pointer, small collections as one packed blob) and converts in place past a
  configured threshold. Structures are packed to allocator bins and accounted by usable size.
  Allocation failure is fatal, except where the size came from untrusted input.
- **One way to change the keyspace.** Every write goes through the `db.c` API and ends with the
  same epilogue: invalidate trackers, fire the keyspace notification, bump the dirty counter.
  Changes are all-or-nothing, and anything time-dependent or random is propagated as an explicit
  deterministic command so replicas and the AOF reproduce it exactly.
- **Assertions stay on in production.** `serverAssert` and `serverPanic` remain in release
  builds, every dispatch over an encoding ends in a panic, and any fatal error writes one
  delimited bug report with stack traces before dying. A separate debug tier holds the checks too
  costly for production.
- **Errors are replies.** Command handlers return `void` and fail by sending one error reply.
  Helpers that can fail on behalf of a command are named `...OrReply`, so the caller only
  returns. Below the command layer, functions return `C_OK`/`C_ERR` or a named result set.
- **Comments carry the reasoning.** Non-trivial functions open with a contract comment, complex
  structures with a long design comment and ASCII diagrams, and code that looks wrong carries the
  reason (often with numbers or the rejected alternative) beside it.
- **Tested from outside, and inside.** A large Tcl suite drives real server processes over the
  wire and reads state only through INFO and `DEBUG`. C unit tests sit at the end of each data
  structure's own file. The production code carries hidden knobs, delays and verifiers so tests
  can reach rare states.

## Using this set in an audit

- **Core** rules hold across redis's core and reflect its general convictions. **Local** rules
  belong to one area (the client layer, persistence, the test harness). They are just as
  deliberate, but apply only where the target has a matching part.
- The set covers the server core on Linux. Silence on cluster, modules, scripting, ACL, TLS or
  the extra data types means those parts were not read, not that redis has no rules for them.
- Read **Applies when** and **Don't apply when** before recommending a rule. Several rules assume
  redis's shape: one main thread, a fork-based snapshot, a command protocol with replies.
  Recommend the idea behind them where the target is shaped differently.
- Most rules are both stated and practised: redis comments explain intent at length, and the code
  was checked to follow it. Exceptions the code makes are recorded inside each rule, under Check
  or Evidence. A target is not held to a stricter standard than redis keeps.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (99 rules)
  apply to PHP or Python code, `C-family` (45) to systems languages, and `C-specific` (10) only
  to C.
- redis is released under a choice of source-available and copyleft licences, and every source
  file opens with a copyright and licence block. Don't recommend copying that header or any
  licence grant into code that has a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| REDIS-MOD-001 | Keep reusable infrastructure and data-structure libraries free of `server.h`; let them reach the server only through hooks it installs or per-instance type callback structs, and have them assert through `redisassert.h`. | core |
| REDIS-MOD-002 | Select an OS-specific backend at compile time by `#include`-ing exactly one backend `.c` file into the generic module, with every backend implementing the same fixed set of `static` functions. | local |
| REDIS-MOD-003 | Model runtime-interchangeable implementations (connection types, stream backends, encoding operations) as a table of function pointers reached only through wrapper functions; fill each table with `static` implementations, and test optional slots for `NULL` in the wrapper. | core |
| REDIS-MOD-004 | Give each feature that adds state to `client` its own file holding that state's init, teardown and memory-overhead functions, called from `createClient`, `freeClient` and `getClientMemoryUsage`. | core |
| REDIS-MOD-005 | Define a struct in the `.c` file that uses it unless another file needs its layout; a shared header then carries only an opaque forward declaration, commented with where it is defined. | core |
| REDIS-MOD-006 | Put each data type in one `t_<type>.c` file with its type-level API first and its command handlers after, separated by banners; let handlers reach values only through that API, which owns the dispatch on encoding. | local |
| REDIS-MOD-007 | Route every keyspace mutation through the `db.c` API (`dbAdd*`, `setKey`, `dbSetValue`, `dbGenericDelete`, `setExpire`, `removeExpire`), which keeps all secondary indexes in step. | core |
| REDIS-MOD-008 | Commit generated sources so a build needs no generator, rebuild them only when the generator is present and their inputs changed, and have CI regenerate them and fail on any diff. | local |
| REDIS-MOD-009 | Build programs that need most of the server as the server binary itself, picking the role from `argv[0]`, and install the other names as copies or symlinks. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| REDIS-NAM-001 | Prefix every public function and type with its module's name in camelCase, and every constant with an UPPER_SNAKE family prefix naming the module or the field it belongs to. | core |
| REDIS-NAM-002 | Name the worker behind a public wrapper function or macro after it with a leading underscore (a double underscore behind a same-named guard macro), or with an `Internal` suffix, and keep the public variants one-line calls that fix the worker's mode. | core |
| REDIS-NAM-003 | Carry the unit of every time value in its type or its name: `mstime_t`, `ustime_t`, `monotime`, `time_t` for seconds, or a `_ms`/`_us`/`mstime`/`milliseconds` name, with a unit comment where a constant's name cannot say it. | core |
| REDIS-NAM-004 | Name every command handler `<name>Command(client *c)` returning `void`, the same name given as `function` in the command's JSON file, and name a body shared by a command family `<family>GenericCommand(client *c, ...)`. | core |
| REDIS-NAM-005 | Suffix a function with `OrReply` when, on failure (or a missing key), it has already sent the client the reply and returns `C_ERR`, 0 or NULL, so the caller only returns. | core |
| REDIS-NAM-006 | Mark a function variant's extra contract with a fixed suffix: `Generic` (shared body), `WithFlags` (extra mode flags), `ByLink`/`WithLink` (caller supplies or receives a lookup slot), `Async`/`Sync` (free mode), `try` (returns NULL or an error on out-of-memory instead of aborting), `_usable` (reports the allocator's usable size). | core |
| REDIS-NAM-007 | Prefix value functions by the layer they work at: `<type>Type*` (or `zset*`) for the encoding-neutral API, a short structure prefix (`zsl`, `zzl`, `lp`, `is`) for one encoding's internals. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| REDIS-API-001 | Report success or failure as an `int` compared against the module's named status constants (`C_OK`/`C_ERR`, `AE_OK`/`AE_ERR`, `ANET_OK`/`ANET_ERR`, `DICT_OK`/`DICT_ERR`), with OK always 0; a function that creates a descriptor returns the descriptor or the error constant. | core |
| REDIS-API-002 | When callers must tell apart more than success and failure, return a small named set of result codes (an enum or `#define` family) or set named out-flags, and list every outcome in the function's header comment; never overload `C_ERR` or send the outcome as a client reply from below the command layer. | core |
| REDIS-API-003 | Let config `set` and `apply` callbacks report failure through a `const char **err` out-parameter that is only ever pointed at a string literal or a static buffer, never a heap string; `set` returns 1 for changed, 2 for unchanged and 0 for error so that unchanged values skip `apply`. | local |
| REDIS-API-004 | In socket helpers, take an optional caller-owned error buffer `char *err` as the first argument, of a size fixed by a header constant; `NULL` means the caller does not want the text, and one static helper does all the formatting. | local |
| REDIS-API-005 | Register callbacks as a (function, opaque `void *` data) pair and hand the data back unchanged on every call; declare one callback type per event kind in the module header. | core |
| REDIS-API-006 | Pass a function's growable set of independent options as one `int flags` argument built from distinct-bit constants with a family prefix (usually written `(1<<n)`, each with a trailing comment), define named composites for common combinations, and define a command's private option flags in its `.c` file beside the parser that sets them. | core |
| REDIS-API-007 | Write one generic worker that takes mode arguments and expose each common use as a thin named wrapper; a command family is one `<family>GenericCommand(c, ...)` with each user-visible command a short wrapper that passes its mode. | core |
| REDIS-API-008 | Return `C_ERR` from any function that may free the client it was given, say so in its header comment, and have every caller stop touching the client when it gets `C_ERR` (by returning, breaking out, or setting its pointer to NULL). | core |
| REDIS-API-009 | Build every reply through the `addReply*` family, which hides RESP2/RESP3 differences behind one call per logical type; commands branch on `c->resp` only for shapes the family has no single call for (flat versus nested pairs). | core |
| REDIS-API-010 | A function that may reallocate the object it is given returns the new pointer (or takes the object's address, `**`, when the return value is needed for something else), its comment states that old references become invalid, and every caller assigns the result back (`s = sdscat(s, ...)`, `o->ptr = lpAppend(o->ptr, ...)`). | core |
| REDIS-API-011 | Pass byte strings as (pointer, length) pairs, with any NUL-terminated variant a thin `strlen` wrapper over the length form; return encoding-neutral element values as pointer plus length, or as an integer through an out-parameter when the pointer is NULL. | core |
| REDIS-API-012 | Make generic containers store `void *` and take element callbacks (duplicate, free, compare, skip predicates) from a per-instance type struct, with optional hooks NULL-checked at the call site and instances written positionally with a comment per field. | core |
| REDIS-API-013 | Provide unlink and link variants that separate structural change from allocation and freeing. | core |
| REDIS-API-014 | Make iterators plain structs the caller can place on the stack, with an init function and a reset or stop function; offer a heap-allocating `Get`/`Release` pair only as a convenience over them. | core |
| REDIS-API-015 | Make out-parameters optional: accept NULL and test the pointer before each store. | core |
| REDIS-API-016 | Let a lookup hand back the slot it found (a `dictEntryLink`), and give mutators an optional link parameter, so one hash lookup serves both find and update; document when a held link becomes invalid. | core |
| REDIS-API-017 | Let the dispatcher enforce arity from the command table, so handlers index `c->argv` directly and check only what the table cannot express (pairs, optional tails). | core |
| REDIS-API-018 | Open a keyed type command with the lookup-then-type-check prelude, `if ((o = lookupKey{Read,Write}OrReply(c,key,<empty reply>)) == NULL \|\| checkType(c,o,OBJ_X)) return;`, where the reply for a missing key is the answer for an empty value of that type. | local |
| REDIS-API-019 | Parse every numeric command argument through the `get<Type>FromObjectOrReply` family, passing NULL for the default message or a specific message, and use the range and positive variants for bounds. | core |
| REDIS-API-020 | Make low-level stream calls all-or-nothing: return non-zero only when the whole buffer was transferred, zero otherwise, never a partial count. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| REDIS-ERR-001 | In a function that holds resources or has closing bookkeeping, leave every failure through a forward `goto` to cleanup labels at the end, named for the failure (`err`, `werr`, `loaderr`, `eoferr`, `cleanup`, `oom`, `write_error`) and stacked so a later failure falls through into the earlier, more general label. | core |
| REDIS-ERR-002 | Make startup failures and broken durability promises fatal: log the reason at `LL_WARNING` and `exit(1)` at once; report states that should be impossible with `serverPanic`. | core |
| REDIS-ERR-003 | Retry system calls that fail with `EINTR`, and treat `EINTR` from the poller as an ordinary empty wake-up. | core |
| REDIS-ERR-004 | Record a connection's failure in the connection object (`last_errno` and a move to `CONN_STATE_ERROR`/`CONN_STATE_CLOSED`) and have callers query `connGetState()`/`connGetLastError()` rather than `errno`. | core |
| REDIS-ERR-005 | Make a change all-or-nothing: validate every argument and key type before the first mutation; when several items must be applied, snapshot the old values and restore all of them on any failure; change shared descriptive state by copying, changing and persisting the copy, then swapping the pointer. | core |
| REDIS-ERR-006 | Fail a command by queuing exactly one error reply and returning from the `void` handler, using the shared error objects (`shared.syntaxerr`, `shared.wrongtypeerr`, `shared.nokeyerr`, `shared.outofrangeerr`) for common cases and `addReplyError*` only for specific text. | core |
| REDIS-ERR-007 | Pass error text to the reply layer without a trailing CRLF, starting with `-CODE` when a code other than `ERR` is meant; let the reply layer add `-ERR `, strip and map line breaks, and count the error by its code. | core |
| REDIS-ERR-008 | When a client must be closed from a context that cannot free it safely, mark it with `freeClientAsync` (`CLIENT_CLOSE_ASAP`) and let the event loop free it in `beforeSleep`; call `freeClient` only where nothing up the stack still holds it. | core |
| REDIS-ERR-009 | Let the protocol parser only record a numeric read-error code on the pending command; one handler turns each code into the client error reply, the log line and the close-after-reply flag. | local |
| REDIS-ERR-010 | Treat allocation failure as fatal by default: call the aborting allocator and never check its result; use a `try` allocator only where the size comes from a client or file or where there is a real fallback, and turn its failure into an error reply or load error. | core |
| REDIS-ERR-011 | Latch errors: the first failure sets a sticky flag, later operations test it and fail fast or stop, and the flag is cleared only by one explicit path. | core |
| REDIS-ERR-012 | Report corrupt or short input through one variadic reporter, reached by macros that add `__LINE__`, which decides from context whether to return, run the checker, or exit. | local |
| REDIS-ERR-013 | Replace a persistent file only by writing a temp file, flushing and fsyncing it, renaming it over the target, then fsyncing the directory; on any failure unlink the temp file. | core |
| REDIS-ERR-014 | Save `errno` before any call that could change it (logging, `close`, `getcwd`, cleanup) and restore it before returning; translate backend codes into meaningful ones (`EWOULDBLOCK` from a send timeout becomes `ETIMEDOUT`). | core |
| REDIS-ERR-015 | Keep repeated error logs in check with a time-based rate limit or a count cap, and pass user data through the redaction helper (`redactLogCstr`, or a `hide_user_data_from_log` test) before logging it. | core |
| REDIS-ERR-016 | Route every fatal error (failed assertion, panic, out-of-memory, fatal signal) through one bug report that has fixed START/END markers, stack traces, INFO, the current client, config and a quick memory test, and that then dies so a core dump is produced; make the handler survive its own failure. | core |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| REDIS-MEM-001 | Allocate and free only through the zmalloc family; give each standalone library its own allocator macros in a small `*alloc.h`/`*_malloc.h` header mapped onto zmalloc; raw `malloc` is confined to code that runs before or outside the wrapper. | core |
| REDIS-MEM-002 | Never free an object that a running callback may still use: mark it (deleted id, `CONN_FLAG_CLOSE_SCHEDULED`, `CLIENT_PROTECTED`/close-ASAP queue), hold a reference across the callback, and free it only after the callback returns. | core |
| REDIS-MEM-003 | Share values by reference count: every structure that stores an `robj` holds its own reference (`incrRefCount` on store, `decrRefCount` on removal), and a temporary reference brackets any unlink of an object that may be the same one the table holds. | core |
| REDIS-MEM-004 | Account memory by the allocator's usable size (from the `_usable` calls) into running per-structure and per-client counters updated at every add and remove, and assert they return to their base value on free. | core |
| REDIS-MEM-005 | Allocate optional structures on first use, and free a shared index entry (or a whole sub-table) when its last user leaves. | core |
| REDIS-MEM-006 | State in the header comment of every value-taking API whether it copies or takes ownership, use explicit `TAKE` flags when the caller may choose, and give every per-type duplicate function the same stated contract (same encoding, refcount 1). | core |
| REDIS-MEM-007 | Pass a transient string where an `robj` is required as a stack object built with `initStaticStringObject` (refcount `OBJ_STATIC_REFCOUNT`), and panic if anyone tries to retain it. | core |
| REDIS-MEM-008 | Move, defragment, re-encode in place, or free on another thread only an object whose refcount is exactly 1; otherwise take the synchronous, non-moving path. | core |
| REDIS-MEM-009 | Free large structures on the lazyfree background thread when their estimated free effort exceeds `LAZYFREE_THRESHOLD`, and free small ones inline. | core |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| REDIS-TYP-001 | End every kind enumeration (an `enum` or a run of numbered `#define`s) with a count member, give the idle or first kind the value 0, and size and bound per-kind arrays with the count member. | core |
| REDIS-TYP-002 | Give every discriminated union an explicit tag, either as the first member of every variant or as a type field beside the union, and read the tag before touching a variant. | local |
| REDIS-TYP-003 | Declare every variable or field shared between threads (or with a signal handler) as `redisAtomic`, and touch it only through the `atomic*` macros, reading it into a local first. | core |
| REDIS-TYP-004 | Index a client-to-key or client-to-queue relation in both directions, and store in each side the list node of its partner so either side can unlink in O(1). | local |
| REDIS-TYP-005 | Start each value in the narrowest or most compact encoding that fits, and convert it in place to a wider or general encoding when a value no longer fits or a configured count or element-size threshold would be crossed, checking before the insert. | core |
| REDIS-TYP-006 | Lay out compact values as one contiguous allocation with the header in the same block, and keep the multi-byte header fields of persisted blobs in a fixed byte order read and written through byte-order helpers. | core |
| REDIS-TYP-007 | Pack per-node and per-key structs with bit-fields, `__packed__` or spare pointer bits, document the bit layout and intended size beside the struct, and assert the size where it matters. | core |
| REDIS-TYP-008 | Represent every value as one tagged header (logical `type`, representation `encoding`, refcount, LRU, `void *ptr`), dispatch on `encoding` inside the type layer, and store small integers directly in the pointer field, handling that case wherever a string value is read. | core |
| REDIS-TYP-009 | For base-struct polymorphism, put the base as the first member, say so in a comment, and assert `offsetof(Derived, base) == 0` at compile time. | local |
| REDIS-TYP-010 | Number on-disk type codes explicitly, apart from the in-memory enums, never renumber or reuse them, mark superseded variants with suffixes, gate decoding on the file version, and fix the byte order of every multi-byte value written to disk or used as an ordered key. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| REDIS-MAC-001 | Wrap every statement-like macro in `do { ... } while (0)`, using `break` inside it for an early exit, and parenthesise every use of a parameter. | core |
| REDIS-MAC-002 | Silence each unused parameter with `UNUSED(x)` (`((void) x)`) at the top of the function body, one per parameter. | core |
| REDIS-MAC-003 | Name every tuning number (budget, size, ratio, sample count) as a subsystem-prefixed UPPER_SNAKE `#define` at file scope, at the top of the file or just above the function that uses it, with its unit in the name or a comment when it is a time, percentage or byte count. | core |
| REDIS-MAC-004 | Put debug and test code behind opt-in `-D` macros that no header and no default build defines, including validating or forced-behaviour twins of a subsystem, and turn them on explicitly per CI job. | core |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| REDIS-PRT-001 | Detect platform and allocator capabilities once, in `config.h` and `zmalloc.h`, as `HAVE_*`/`USE_*` macros and `redis_*` wrappers with fallbacks or no-op stubs; everywhere else test the capability or call the wrapper, never the OS. | core |
| REDIS-PRT-002 | Prefer the faster platform primitive and always keep a working portable fallback, chosen at compile time on the capability macro or at runtime when the call reports a specific "unsupported" error. | core |
| REDIS-PRT-003 | Branch on word size by comparing limit macros (`SIZE_MAX`, `LONG_MAX`, `ULONG_MAX`, `UINTPTR_MAX`) rather than testing architecture names. | core |
| REDIS-PRT-004 | Annotate printf-like declarations with `__attribute__((format(printf, ...)))` under `#ifdef __GNUC__` with a plain prototype in the `#else`, and allocator declarations with `malloc`/`alloc_size`. | core |
| REDIS-PRT-005 | Build with one fixed warning set (`-pedantic -Wall -W -Wstrict-prototypes -Werror=deprecated-declarations`) and have CI add `-Werror` on every build job. | local |
| REDIS-PRT-006 | Make the allocator and sanitizer build variables (`MALLOC=`, `SANITIZER=`) where a sanitizer forces libc malloc and an unknown value is a hard error, save the effective flags to `.make-settings`, and rebuild the dependencies whenever the final flags change. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| REDIS-INV-001 | Check invariants with assertions that stay on in release builds (`serverAssert`/`serverAssertWithInfo` in server code, the library `assert` from `redisassert.h` in reusable modules), which report expression, file and line; put checks too costly or risky for production in a separate tier (`debugServerAssert`/`debugAssert`) compiled only with `DEBUG_ASSERTIONS` and built in CI; never use `<assert.h>`. | core |
| REDIS-INV-002 | End every dispatch over an internal type, encoding or kind with a final `else`/`default` that calls `serverPanic("Unknown ...")`. | core |
| REDIS-INV-003 | When an assertion is about a client request or a value object in scope, prefer `serverAssertWithInfo(c, o, expr)`, whose report logs the client's flags and arguments and the object's type, encoding and refcount, redacting user data and never dumping `o->ptr`. | local |
| REDIS-INV-004 | Run whole-structure consistency checks after every command through a runtime bitmask (`server.dbg_assert_flags`) tested under `unlikely()` in `call()`, switched on by DEBUG subcommands or a compile flag, and skipped while state is legitimately inconsistent. | local |
| REDIS-INV-005 | Protect a self-restructuring container during iteration: safe iterators and scans pause rehashing with a counter, and unsafe iterators take a state fingerprint that is asserted on release. | local |
| REDIS-INV-006 | Never store an empty aggregate: the operation that removes the last element deletes the key (with a `del` notification), and an empty aggregate found in input is discarded. | core |
| REDIS-INV-007 | Make persisted snapshots self-checking: a magic string and version first, and a trailing CRC64 verified on load, where zero means "checksum disabled". | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| REDIS-CTL-001 | Open functions with guard clauses that return early for the no-op, trivial and invalid cases, cheapest first, so the main body runs unindented and can assume real work; the comment often says so ("return ASAP", "Nothing to do"). | core |
| REDIS-CTL-002 | Write request admission as a flat sequence of checks, each ending in a call to one shared rejection function and `return`, before the single place where the request runs. | local |
| REDIS-CTL-003 | When a loop body can modify the structure being iterated, use a safe iterator, swap in a fresh container before draining the old one, or re-look up the container and pop one item each step; comment why where the hazard is not obvious. | core |
| REDIS-CTL-004 | Parse a command's optional arguments in one loop over `c->argv` that matches each keyword with `strcasecmp`, checks that a value follows before consuming it, rejects conflicting options in the same test, and ends in an `else` that replies with a syntax error and returns. | core |
| REDIS-CTL-005 | Drive a non-blocking multi-step protocol with one re-entrant handler over a documented state enum: each step acts, sets the next state and returns, optional steps are skipped by advancing the state, an unexpected state is logged or panics as a state-machine error, and error replies to optional requests are logged as non-critical while transient refusals and "not supported" lead to retry and fallback respectively. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| REDIS-STA-001 | Keep process-wide state in fields of the one global `server` struct, read and written directly as `server.field`; give reusable infrastructure and data-structure modules an explicit context object (`aeEventLoop *`, `dict *`, `kvstore *`) instead. | core |
| REDIS-STA-002 | Let signal handlers only record what happened (an atomic flag, the signal number, an async-signal-safe log line), and let the periodic cron do the actual work. | local |
| REDIS-STA-003 | Hand results from worker threads to the main thread through a mutex-protected list, and wake the event loop by writing one byte to a non-blocking pipe registered as a readable file event. | local |
| REDIS-STA-004 | Bracket every reentrant call with paired bookkeeping: save the previous global value (`server.current_client`, `server.executing_client`, a temporary client flag) and restore it afterwards, clearing a flag only if it was not already set, or raise a nesting or reference counter before and lower it after. | core |
| REDIS-STA-005 | Use relaxed memory ordering for atomic counters and flags by default, and ask for stronger ordering by name (`atomicGetWithSync`, `atomicSetRelease`, `atomicExchangeAcquire`) only where another thread depends on it. | local |
| REDIS-STA-006 | Queue work that is unsafe or wasteful to do mid-command on a server list or flag, and drain it at a fixed point in `beforeSleep`. | core |
| REDIS-STA-007 | Pair each client work queue with a "client is in this list" flag tested before linking, and keep the server-wide counters in step with the flag transitions. | local |
| REDIS-STA-008 | Before the main thread touches a client, check which thread owns it (`c->running_tid`) and fetch it back, pause its IO thread around the access, or defer to the owner; shared fields that the main thread reads while an IO thread runs the client get `io_`-prefixed copies the IO thread writes instead. | local |
| REDIS-STA-009 | Keep module-level state file-static, exposed only through setter or getter functions, and keep the resume position of incremental background work in function- or file-static variables so each call continues where the last stopped. | core |
| REDIS-STA-010 | End every keyspace write that changed something with the same epilogue, `keyModified(...)`, `notifyKeyspaceEvent(...)` and `server.dirty += <changes>`, skip it when nothing changed, and null the local value pointer with `KSN_INVALIDATE_KVOBJ` after notifications where a handler may reallocate it. | local |
| REDIS-STA-011 | Propagate time-dependent, random or implicit effects as explicit deterministic commands: rewrite relative TTLs to absolute `PXAT`/`PEXPIREAT`, blocking and random variants to the operation that actually ran, float results to a `SET` of the value, and implicit deletions to `DEL`/`UNLINK`. | core |
| REDIS-STA-012 | Bracket every mutation of a stored value with the derived-statistics updates: read `kvobjAllocSize(o)` before and call `updateSlotAllocSize(..., oldsize, kvobjAllocSize(o))` after when `server.memory_tracking_enabled`, and call `updateKeysizesHist(db, type, oldlen, newlen)` with -1 for a created or deleted key. | local |
| REDIS-STA-013 | Decide time-relative questions inside a command (is the key expired, what is the TTL, what base does a relative TTL or timeout add to) against the command's frozen logical time from `commandTimeSnapshot()`, not a fresh clock read. | core |
| REDIS-STA-014 | Pause work that dirties many memory pages (LRU/LFU updates, rehashing, resizing, defrag) while a fork child is alive. | core |
| REDIS-STA-015 | Wrap writes the server makes outside `call()` (active expiry, eviction, field and member expiry) in `enterExecutionUnit`/`exitExecutionUnit` and call `postExecutionUnitOperations()` after each one, the same bracket `call()` uses. | core |
| REDIS-STA-016 | Allow at most one fork child at a time: test `hasActiveChildProcess()` before forking, and when busy set a `*_scheduled` flag for the cron to start the work later rather than queueing or failing silently. | local |
| REDIS-STA-017 | Make fork children run the same synchronous routine the foreground path uses, report back only through the exit code and a fixed-size record on a non-blocking pipe, and leave all state changes to the parent's done handler, which tells success, failure and deliberate cancellation apart. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| REDIS-LIM-001 | Declare each numeric configuration value's lower and upper bound in the config table and check them in one generic routine; clamp values that are only hints instead of rejecting them. | local |
| REDIS-LIM-002 | Size fixed buffers with a named constant, write into them only through bounded calls that pass `sizeof` (or the same constant), and never call `sprintf`, `strcpy` or `strcat`. | core |
| REDIS-LIM-003 | Bound every length or count from the wire or from user input before allocating for it (`proto_max_bulk_len`, query buffer limit), with much tighter bounds for unauthenticated clients and no bound for the trusted master and AOF clients. | core |
| REDIS-LIM-004 | Check arithmetic on user-supplied or size values for overflow before performing it (a bound pre-check, a wider type or an overflow helper), and reject NaN and infinity in float inputs and results, each with a specific error. | core |
| REDIS-LIM-005 | Enforce per-class client output-buffer limits (hard, and soft for N seconds) right after every append to a client's output, and close a client that exceeds them. | core |
| REDIS-LIM-006 | Give each growable structure with a fixed-width size field or a heuristic growth step a named hard cap, defined as a macro beside the code that enforces it. | core |
| REDIS-LIM-007 | Give each serialised compact encoding an `XValidateIntegrity(blob, size, deep)` function with a cheap header check and an optional full walk, run it whenever a blob is adopted from RDB or RESTORE (deep when configured and by default for untrusted clients), and keep traversal asserting bounds even after validation. | core |
| REDIS-LIM-008 | Treat every number read from a file, blob or peer as hostile: range-check it before using it as an index, size or count, guard size multiplications, bound line lengths, and check fixed-size fields for exact length. | core |
| REDIS-LIM-009 | Parse extensible records forward-compatibly: skip unknown RDB AUX fields, manifest keys and replication capability tokens instead of rejecting them. | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| REDIS-PRF-001 | Bound the work done per event-loop pass, or per hot-loop stretch, by an item count or a time budget, resume where the last pass stopped, and read the clock only every N iterations. | core |
| REDIS-PRF-002 | Read time from the cached `server.unixtime`/`mstime`/`ustime` (or `server.lruclock`) on the per-command path, refreshed by the cron or the command loop, and measure durations with the monotonic clock. | core |
| REDIS-PRF-003 | Move blocking system calls (closing the last reference to an unlinked or large file, `fsync`) and large frees off the main thread into background worker queues, one FIFO queue per worker. | core |
| REDIS-PRF-004 | Start a hook called on every write, command or event-loop pass with a cheap check that anyone is listening (a counter, `dictSize(...) == 0`, a NULL table), so the common no-consumer case costs a branch. | core |
| REDIS-PRF-005 | Reuse preallocated objects and buffers on hot paths: `shared.*` objects for constant replies, the client's static reply buffer before the reply list, and a fixed stack buffer before the heap for temporaries. | core |
| REDIS-PRF-006 | Keep client references in long-lived tables as IDs and clean stale entries lazily, rather than removing a client from every table on disconnect. | local |
| REDIS-PRF-007 | Avoid reallocations by growing ahead and by using the allocator's real block size: buffers grow greedily or in fixed minimum chunks and take over the block's slack, and `realloc` is skipped when the size class would not change. | core |
| REDIS-PRF-008 | Cache element counts in the container header and read them in O(1), through macros or inline functions where the header is public. | core |
| REDIS-PRF-009 | Convert and presize once for the whole batch before the per-element loop, and pause automatic hash-table resizing during a multi-element delete, resuming and shrinking once afterwards. | core |
| REDIS-PRF-010 | Update a value in place when it is unshared (`refcount == 1`) and the encoding allows; otherwise unshare or allocate a new object first. | local |
| REDIS-PRF-011 | Size small embedded allocations to allocator bins and cache lines, embedding short strings in the object header allocation. | local |
| REDIS-PRF-012 | Make keyspace-wide and whole-value decisions from bounded random samples and running averages, not exact scans. | core |
| REDIS-PRF-013 | Spread disk writeback during large saves by syncing every fixed number of bytes instead of once at the end. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| REDIS-DOC-001 | Put a block comment above every non-trivial function, at its definition, stating its contract: what it does, the meaning of each flag and parameter, every return value (including ambiguous sentinels), ownership and side effects, and what the caller must do afterwards. | core |
| REDIS-DOC-002 | Record in comments why the code is shaped as it is: rejected alternatives, measured numbers, historical reasons, checks kept "for future defense", and ordering constraints stated at the call site. | core |
| REDIS-DOC-003 | Give a struct field whose meaning, unit or allowed values is not evident from its name and type a trailing comment; the large shared-state structs comment nearly every field. | core |
| REDIS-DOC-004 | Divide large source files into sections with banner comments (`/*-----...\n * Title\n *-----...*/`, `/*===== Title =====*/` or `/* ----- Title ----- */`). | core |
| REDIS-DOC-005 | Open a non-obvious structure, format or subsystem with a long design comment (at the top of its file or section) describing its parts, invariants and API, with ASCII diagrams and worked examples, and what an implementer of a new variant must update. | core |
| REDIS-DOC-006 | Give every command with subcommands a NULL-terminated `const char *help[]` array of synopsis/description line pairs inside its handler, replied with `addReplyHelp`, and answer an unknown subcommand with `addReplySubcommandSyntaxError`. | core |
| REDIS-DOC-007 | When a command handler has a header comment, open it with the command's syntax in upper case (`<arg>`, `[optional]`, `a\|b`); several files head every handler this way. | core |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| REDIS-TST-001 | Put a module's C unit tests at the end of its own `.c` file inside `#ifdef REDIS_TEST`, behind one entry point `int <name>Test(int argc, char **argv, int flags)`, register that entry point in the `redisTests[]` table in `server.c`, and run it through the server binary with `redis-server test <name>\|all`. | core |
| REDIS-TST-002 | Write C unit-test checks with the project's own tiny helpers, either `test_cond(descr, cond)` and `test_report()` from `testhelp.h`, or a file-local `TEST(name)` heading followed by plain `assert()`, and never with an external test framework. | core |
| REDIS-TST-003 | Test the server as a black box: each Tcl test unit starts real `redis-server` processes with `start_server`, sends commands over the wire with `r`, and reads internal state only through INFO (`s`) or DEBUG replies; an `assertion:`-prefixed failure fails one test, any other Tcl error aborts the run. | core |
| REDIS-TST-004 | Expose test-only control over internal behaviour as subcommands of the one `DEBUG` command, off by default behind `enable-debug-command`, or as `HIDDEN_CONFIG` entries in the normal config table, each setting a plain `server` field that core code tests where the behaviour happens. | core |
| REDIS-TST-005 | Build runtime-settable delays, pauses and fault injection into the production save, load and sync paths, as a zero-cost `if (server.x)` check, so black-box tests can widen race windows and reach error paths. | local |
| REDIS-TST-006 | Make each value's internal encoding visible through `OBJECT ENCODING`, and run each data-type test once per encoding, asserting the active encoding with `assert_encoding`. | local |
| REDIS-TST-007 | Give each data structure that caches derived state a verifier that recomputes its invariants from scratch (counts, ordering, encodings, memory totals) and call it after operations in its tests; give compact encodings a human-readable dump as well. | core |
| REDIS-TST-008 | Count each outcome of background and internal work (expiry, eviction, defrag, client eviction, full and partial syncs) in a `server.stat_*` field and expose it in INFO, so tests and operators can observe work that otherwise runs unseen. | core |
| REDIS-TST-009 | Test persistence with binary fixtures of old and corrupt files loaded through the real server, and with whole-dataset round trips compared by `DEBUG DIGEST` across `DEBUG RELOAD`, AOF load and replicas, writing both datasets as text dumps on mismatch. | local |
| REDIS-TST-010 | Declare a test's environment needs as tags (`needs:debug`, `external:skip`, `tls:skip`, `large-memory`, `needs:repl`, ...) at server, group or test level, decided in one function, and make debug-dependent helpers degrade on their own when the facility is unavailable. | local |
| REDIS-TST-011 | Wait for asynchronous server effects with `wait_for_condition maxtries delay {expr} else {fail "msg"}`, a bounded poll that ends with a message, not a fixed sleep followed by an assertion. | local |
| REDIS-TST-012 | Scale randomised and stress tests with one `--accurate` switch, `$::accurate` in Tcl and `REDIS_TEST_ACCURATE` in C, keeping default sizes small for per-push CI and running the accurate sizes daily. | local |
| REDIS-TST-013 | Test the crash path itself with `DEBUG SEGFAULT`, `PANIC`, `ASSERT` and `OOM`, and have the test runner collect post-mortem evidence: crash reports and sanitizer output on failure, SIGSEGV crash reports and client stack traces on a timeout, and a "### Starting test" marker in every server log. | local |
| REDIS-TST-014 | Run test units in parallel across worker processes, each with its own port range, and send tests that cannot share the machine through `run_solo`, which runs them only when every worker is idle. | local |
| REDIS-TST-015 | Run the same test suites under every build variant: ASAN with debug assertions on each push, and daily runs with UBSan, MSan, TSan, valgrind, 32-bit, libc malloc, TLS, io-threads and the C unit tests. | local |


## MOD: Module structure

### REDIS-MOD-001: Keep reusable infrastructure and data-structure libraries free of `server.h`; let them reach the server only through hooks it installs or per-instance type callback structs, and have them assert through `redisassert.h`.

- **Rationale:** the event loop, socket helpers, clock and containers (sds, dict, listpack, quicklist, intset, rax, zmalloc, kvstore, ebuckets) are linked into the server, the C unit tests, redis-cli and redis-benchmark. Keeping them free of global server state keeps the dependency one way (server to library, never back), keeps them testable alone, and lets several keyspaces reuse one container with different policies. Server policy (OOM handling, resize permission, rehash notifications, metadata size, logging) arrives through a handler pointer or a `xxxType` struct of callbacks. `redisassert.h` maps `assert`/`panic` onto `_serverAssert`/`_serverPanic`, so a failed check inside a library still produces the server's crash report, while tools link a small stderr fallback.
- **Evidence:**
  - `src/ae.c:1-3` states ae began as a standalone library "for easy reuse"; `src/ae.c:13-28` includes only `ae.h`, `anet.h`, `redisassert.h`, libc, `zmalloc.h`, `config.h`; `src/ae.c:523` defines its own `UNUSED`.
  - `src/anet.c:29-33` includes `anet.h`, `config.h`, `util.h` and defines its own `UNUSED`; `src/ae.h:18-19` and `src/anet.h:16-17` own status codes (`AE_OK`/`AE_ERR`, `ANET_OK`/`ANET_ERR`) instead of the server's `C_OK`/`C_ERR` (`src/server.h:132-133`).
  - `src/monotonic.c:1-9` includes only its header, libc and `redisassert.h`; `src/monotonic.c:16-20` and `src/monotonic.c:438-439` take an optional logger callback instead of calling `serverLog`.
  - `src/util.c:58` "Attempt to avoid include server.h in this file."
  - `src/dict.h:101-112` `resizeAllowed`, `rehashingStarted`, `rehashingCompleted`, `bucketChanged` are `dictType` callbacks, so the server decides memory policy; `src/zmalloc.c:235` and `src/zmalloc.c:685-686` OOM policy is a handler pointer the server sets (`src/server.c:8540`).
  - `src/kvstore.h:55-57` "allows kvstore to be a generic data structure without hardcoding dependencies on specific subsystems"; `src/server.c:799-805` the server fills `kvstoreExType`; `src/kvstore.c:15-24` no `server.h`, own `UNUSED` at `src/kvstore.c:26`.
  - `src/ebuckets.c:104` "Selective copy of ifndef from server.h instead of including it"; `src/ebuckets.h:182-198` `EbucketsType` callbacks passed to each API call.
  - `src/redisassert.h:4-6` states the purpose (use instead of `assert.h` so the log gets a stack trace); `src/redisassert.h:23-27` the mapping; `src/redisassert.c:43-61` the stderr fallback; `src/Makefile:416` server objects omit `redisassert.o` (they get `debug.o`), `src/Makefile:418` and `src/Makefile:420` cli and benchmark link it.
  - Search (`rg -l '#include "server.h"'`) over 27 C-area, E-area and A-infrastructure files (sds, dict, adlist, listpack, quicklist, intset, rax, zmalloc, util, endianconv, ziplist, zipmap, mstr, crc64, crc16, sha1, sha256, siphash, lzf_c, lzf_d, fwtree, kvstore, ebuckets, estore, ae, anet, monotonic): only `fwtree.c:12`, `estore.c:16` and `crc16.c` include it.
  - Exceptions to the assert half: `src/zipmap.c:60` and `src/mstr.c:10` include `<assert.h>`; `src/adlist.c` uses no assert at all.
- **Check:** grep each container, utility or infrastructure `.c` file for `server.h`, `server.` globals, `serverLog` and `<assert.h>`. Compliant files include only their own header, sibling libraries, `zmalloc.h`, `config.h`, `util.h` and `redisassert.h`, and take policy through a handler or type struct the caller fills. A violation is a library file that includes the application header, reads application globals, logs through the server's logger, or uses the libc `assert`. The known exceptions above (`fwtree.c`, `estore.c`, `crc16.c`, `zipmap.c`, `mstr.c`) are drift, not licence.
- **Applies when:** a program has general-purpose layers (event loop, I/O helpers, containers) used by several binaries or by stand-alone tests, and the main program has its own crash handler.
- **Don't apply when:** the code is application logic itself, or a library ships to third parties who expect standard `assert`/`NDEBUG` semantics.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-MOD-002: Select an OS-specific backend at compile time by `#include`-ing exactly one backend `.c` file into the generic module, with every backend implementing the same fixed set of `static` functions.

- **Rationale:** the generic event loop calls `aeApiCreate`, `aeApiPoll` and so on as plain static functions: no indirection on the hot path, no runtime registry, and the preference order of backends sits in one place.
- **Evidence:**
  - `src/ae.c:29-43` the `#ifdef HAVE_EVPORT ... #include "ae_epoll.c" ... #include "ae_select.c"` ladder, commented "ordered by performances, descending".
  - `src/ae_epoll.c:19`, `:39`, `:46`, `:54`, `:71`, `:89`, `:117` static `aeApiCreate`, `aeApiResize`, `aeApiFree`, `aeApiAddEvent`, `aeApiDelEvent`, `aeApiPoll`, `aeApiName`; `ae_kqueue.c` and `ae_select.c` define the same seven (`ae_select.c:22-89`).
  - `src/ae.c:67`, `:110`, `:125`, `:170`, `:193`, `:405`, `:509` the generic layer calling them.
  - `src/config.h:90-92` sets `HAVE_EPOLL` on Linux, which drives the choice.
  - Search: `rg '#include "[^"]*\.c"'` finds this ladder in `ae.c` and nowhere else, so it is one deliberate (commented) selection point with four conforming backends.
- **Check:** for a module with platform backends, look for one compile-time selection point and an identical static function set in each backend. A violation is backend `#ifdef`s scattered through the generic code, or backends whose function sets differ.
- **Applies when:** the backend is fixed per build and the calls are hot.
- **Don't apply when:** the backend must be chosen at runtime (use a function table, REDIS-MOD-003), or the language has no textual inclusion.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### REDIS-MOD-003: Model runtime-interchangeable implementations (connection types, stream backends, encoding operations) as a table of function pointers reached only through wrapper functions; fill each table with `static` implementations, and test optional slots for `NULL` in the wrapper.

- **Rationale:** callers write `connRead(conn, ...)`, `rioWrite(r, ...)` or `setTypeSize(o)` and never see the table, so TCP and Unix connections, file/buffer/fd/socket-set streams, or intset/listpack/hashtable sets swap without touching call sites. One serialiser serves BGSAVE, diskless replication and the AOF preamble; one set command serves every encoding. Inline wrappers cost nothing, and explicit `NULL` slots make missing methods visible.
- **Evidence:**
  - `src/connection.h:47-101` the `ConnectionType` table; `src/connection.h:150-152`, `:194`, `:218` `static inline` wrappers dispatching `conn->type->...`; optional slots tested at `src/connection.h:159`, `:285`, `:323`, `:397`, `:406` and `src/connection.c:54-56`, `:155-156`, `:168`.
  - `src/socket.c:386-431` `CT_Socket` filled by designated initializers with `.init = NULL`, `.unbind_event_loop = NULL`, `.has_pending_data = NULL`; implementations are `static` (`src/socket.c:57`, `:110`, `:135`, `:247`).
  - `src/config.c:275-290` the config `typeInterface` table (`apply` documented as optional); `src/config.c:2123` `embedConfigInterface` and `src/config.c:2185-2187` `createBoolConfig` fill it; `src/config.c:961-964` tests `apply` before use.
  - `src/rio.c:15-19` states the purpose (same rdb.c code over buffers or files); `src/rio.h:38-115` read/write/tell/flush pointers plus a backend union; `src/rio.c:75`, `:172`, `:481` `static const rio` templates copied by `rioInitWithBuffer`/`File`/`Fd` (`src/rio.c:88`, `:185`, `:494`); `src/rio.h:123-128`, `:139-143` inline `rioWrite`/`rioRead` wrappers.
  - Call sites pick the target: `src/rdb.c:2260` file for SAVE; `src/rdb.c:5681-5684` connset or pipe fd for diskless replication; `src/aof.c:1934-1939` AOF loader reads the RDB preamble through `rioInitWithFile` and `rdbLoadRio`; `src/aof.c:3283` rewrite writes it with `rdbSaveRio`.
  - `src/t_set.c:37-40` and `src/t_set.c:61` `struct _setTypeOps` "lets t_set.c dispatch ... without an if/else chain on robj->encoding"; `src/t_set.c:136-148` `setTypeGetOps`, "the single place that maps a set's encoding to its backend"; `src/t_set.c:559-561` `setTypeSize` dispatches through it; `src/t_set.c:1156-1168` `setTypeOpsIntset` with `.convertFrom = NULL` explained.
- **Check:** find structs of function pointers. Callers outside the implementing file go through wrappers, never `x->type->fn(...)` directly; table instances use designated initializers or a documented positional template; any slot that may be `NULL` is tested in its wrapper. For an encoding table, `->encoding` appears only in the selector and conversion code. Where a type has two encodings and few operations (lists), an `if/else` is accepted instead.
- **Applies when:** several implementations of one interface coexist in one binary and are chosen at runtime.
- **Don't apply when:** only one implementation will exist, or two encodings with a handful of operations, where the table adds indirection for nothing.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-MOD-004: Give each feature that adds state to `client` its own file holding that state's init, teardown and memory-overhead functions, called from `createClient`, `freeClient` and `getClientMemoryUsage`.

- **Rationale:** the client struct stays the single owner of per-connection state, while each feature keeps its logic and invariants in one file. Creation, teardown and memory reporting stay complete because each hook is called from one central routine.
- **Evidence:**
  - `src/multi.c:16` `initClientMultiState`, `src/multi.c:27` `freeClientMultiState`, `src/multi.c:537` `multiStateMemOverhead` for `c->mstate`; `src/blocked.c:61` `initClientBlockingState` for `c->bstate`; `src/pubsub.c:1006` `pubsubMemOverhead`.
  - `src/t_hash.c:4482` `himportFieldsetsFree` and `src/t_hash.c:4495` `himportFieldsetsMemOverhead` for `c->himport_fieldsets` (declared at `src/server.h:1796`).
  - `src/replication.c:482` `freeReplicaReferencedReplBuffer`, called from `freeClient`.
  - Central callers: `src/networking.c:226` and `src/networking.c:261` (`createClient` calls the blocking and multi init hooks); `src/networking.c:2385`, `:2389`, `:2404`, `:2435` (`freeClient` unblocks, unwatches, releases replica buffer references, frees multi state); `src/networking.c:2489` frees HIMPORT fieldsets; `src/networking.c:5500`, `:5503`, `:5506` (`getClientMemoryUsage` adds multi, HIMPORT and pub/sub overheads).
  - Exceptions: pub/sub dicts are created inline in `createClient` (`src/networking.c:230-232`) and released inline in `freeClient` (`src/networking.c:2396-2398`), and most replica teardown is inline in `freeClient` (`src/networking.c:2438` onward).
- **Check:** for each field group a feature adds to the client (or session) object, find matching init, release and size functions in the feature's own file, each called from the central create, free and size routine. A violation is a new feature whose fields are initialised inline with no release hook, or whose memory is missing from the client's size. The older inline pub/sub and replica code is the known gap, not a model.
- **Applies when:** one long-lived context object carries several optional features.
- **Don't apply when:** the context has one or two trivial fields; hooks there add indirection for nothing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-MOD-005: Define a struct in the `.c` file that uses it unless another file needs its layout; a shared header then carries only an opaque forward declaration, commented with where it is defined.

- **Rationale:** redis has one large shared header (`server.h`); private layouts kept out of it can change without touching it, and readers know the struct has no outside users.
- **Evidence:**
  - `src/server.h:1183` `struct evictionPoolEntry; /* Defined in evict.c */` with the layout at `src/evict.c:43`.
  - `src/server.h:3313` `typedef struct _setTypeOps setTypeOps; /* defined in t_set.c */` with the layout at `src/t_set.c:61`.
  - `src/dict.h:69-70` `dictEntry` and `dictBucket` declared `/* opaque */`, defined at `src/dict.c:207` and `src/dict.c:235`.
  - `src/multi.c:295` `watchedKey`, `src/tracking.c:35` `bcastState`, `src/pubsub.c:21` `pubsubtype`, `src/networking.c:525` `replySegment`, `src/networking.c:2604` `ReplyIOV`: private to their files.
  - `src/config.c:33`, `:201-243`, `:275`, `:292` config data and interface structs private to config.c; `src/bio.c:82` `bio_comp_item`; `src/db.c:1683`, `:1694` private helper structs; `src/t_hash.c:4381-4388` HIMPORT structs.
- **Check:** for each struct in a shared header, search for users outside its defining module; if there are none it belongs in the `.c` file, with at most an opaque declaration in the header. A violation is a helper struct used by one file whose layout sits in the global header.
- **Applies when:** a C codebase has a large shared header.
- **Don't apply when:** the struct is part of an interface other files take by value, embed, or inspect (for example `client`, `robj`).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-MOD-006: Put each data type in one `t_<type>.c` file with its type-level API first and its command handlers after, separated by banners; let handlers reach values only through that API, which owns the dispatch on encoding.

- **Rationale:** a reader finds everything about one type in one file, the split between operations on the value and commands that talk to clients is visible, and a command is written once for every encoding: adding an encoding touches the API layer, not every command.
- **Evidence:**
  - `src/t_list.c:13-15` banner "List API"; `src/t_list.c:478-480` banner "List Commands".
  - `src/t_zset.c:1421-1423` "Common sorted set API"; `src/t_zset.c:2213-2215` "Sorted set commands".
  - `src/t_hash.c:1962-1964` "Hash type API"; `src/t_hash.c:4201-4202` "Hash type commands".
  - `src/t_set.c:19-31` a numbered table of contents: encodings interface, shared primitives, each encoding, the commands.
  - `src/t_string.c:19-21` "String Commands" (strings have no separate type API; their object helpers live in `object.c`).
  - Handlers through the API: `src/t_list.c:505-507` `pushGenericCommand` calls `listTypeTryConversionAppend` and `listTypePush`; `src/t_set.c:2240-2242` `saddCommand` calls `setTypeAddInline`; `src/t_hash.c:4225-4226` `hsetnxCommand` calls `hashTypeTryConversion` then `hashTypeSet`; `src/t_zset.c:2320` `zaddGenericCommand` calls `zsetAdd`.
  - Tolerated exceptions where a command tests the encoding itself: `src/t_list.c:970-978` (LTRIM), `src/t_set.c:2268-2269` and `src/t_zset.c:2378-2379` (pausing dict resize).
- **Check:** each data-type file has an API section followed by a commands section; no `*Command(client *c)` appears above the API banner. In the commands section, count `o->encoding ==` tests and direct calls into `lp*`, `quicklist*`, `dict*`, `zsl*`: a few for optimisation are accepted, widespread use is a violation.
- **Applies when:** a server implements several value types, each with many commands and more than one physical representation.
- **Don't apply when:** a type has a couple of operations and one representation.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-MOD-007: Route every keyspace mutation through the `db.c` API (`dbAdd*`, `setKey`, `dbSetValue`, `dbGenericDelete`, `setExpire`, `removeExpire`), which keeps all secondary indexes in step.

- **Rationale:** a key lives in several structures (main dict, expires dict, sub-expires ebuckets, blessed index, stream index) plus size histograms. Only the db API updates them together, so callers cannot leave a dangling expire entry or a stale histogram.
- **Evidence:**
  - `src/db.c:795` "All the new keys in the database should be created via this interface."
  - `src/db.c:913-966` `dbGenericDelete` removes the key from every index and updates the histogram; `src/db.c:2914` `setExpireByLink` re-links the main dict and registers the expire.
  - Type commands (D): `src/t_string.c:566` `setKey`, `src/t_string.c:604` `dbAddByLink`, `src/t_string.c:525` `dbGenericDelete`.
  - Keyspace maintenance (E): `src/expire.c:826` and `src/expire.c:838` EXPIRE uses `dbGenericDelete` and `setExpire`; `src/evict.c:744` eviction calls `deleteEvictedKeyAndPropagate` (`src/db.c:3034`).
  - Persistence (F): `src/rdb.c:5309` and `src/rdb.c:5316-5317` RDB load uses `dbAddRDBLoad` and `dbSyncDelete`.
  - Search: `rg 'kvstoreDict(Add|Delete|Unlink|AddRaw|SetKey|TwoPhaseUnlink)\w*\(\s*\w*->(keys|expires)'` outside `db.c` returns 0 hits.
- **Check:** look for `kvstoreDict*` add/delete calls on `db->keys` or `db->expires` outside `db.c`. Defrag's pointer fix-up is the sanctioned exception. A violation is a command or maintenance path that edits one index directly.
- **Applies when:** one logical record is indexed by several structures.
- **Don't apply when:** there is a single store with no derived indexes.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-MOD-008: Commit generated sources so a build needs no generator, rebuild them only when the generator is present and their inputs changed, and have CI regenerate them and fail on any diff.

- **Rationale:** `commands.def` is generated from `src/commands/*.json` by a Python script. It is committed so a build needs no Python; the CI step touches a JSON file, regenerates and fails on a non-empty `git diff`, so the committed copy cannot drift from its source.
- **Evidence:**
  - `src/Makefile:512-522` states that checked-in files are rebuilt only if Python is available and their prerequisites changed, with rules for `commands.def` and `fmtargs.h`.
  - `src/Makefile:524` `commands.c` depends on the `.def`.
  - `.github/workflows/ci.yml:36-41` "validate commands.def up to date": touch, regenerate, fail on a non-empty `git diff`.
  - Gap: `src/fmtargs.h` is committed and generated (`src/Makefile:518-521`) but has no CI freshness step (`rg fmtargs .github/` finds nothing).
- **Check:** for each generated file in the repository, look for a guarded rebuild rule and a CI step that regenerates and compares. A violation is a generated file with no freshness check (as `fmtargs.h` is today), or a build that requires the generator.
- **Applies when:** generated code is committed so builders do not need the generator.
- **Don't apply when:** generation always runs as part of the build.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-MOD-009: Build programs that need most of the server as the server binary itself, picking the role from `argv[0]`, and install the other names as copies or symlinks.

- **Rationale:** the RDB and AOF checkers need the server's loaders. Making them the same executable avoids keeping separate link sets in step with the server's object list.
- **Evidence:**
  - `src/Makefile:483-489` the check-rdb and check-aof targets just install a copy of `$(REDIS_SERVER_NAME)`.
  - `src/Makefile:592-593` `install` symlinks them to the server.
  - `src/server.c:8586-8591` `main` checks the executable name for `redis-check-rdb` and `redis-check-aof`.
- **Check:** look for helper programs that would relink most of the server's objects; under this rule they are one binary that dispatches on its name. A violation is a second link line duplicating the server's object list.
- **Applies when:** the helper programs reuse most of the server's code.
- **Don't apply when:** the helpers should be small or need a different security profile.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## NAM: Naming

### REDIS-NAM-001: Prefix every public function and type with its module's name in camelCase, and every constant with an UPPER_SNAKE family prefix naming the module or the field it belongs to.

- **Rationale:** C has one namespace. The prefix tells the reader which module owns a symbol and avoids clashes between libraries linked into one binary; the constant family says which flag word, state field or return set a number belongs to, so mixing families stands out. A module's per-implementation statics add the implementation name.
- **Evidence:**
  - Server infrastructure (A): `src/ae.h:18-22` `AE_*`, `src/ae.h:96-116` `ae*` prototypes; `src/anet.h:16-17` `ANET_*`, `src/anet.h:34-56` `anet*`; `src/connection.h:28-43` `CONN_*`; `src/bio.h:16-46` `BIO_*` and `bio*`; implementation infix `src/socket.c:85`, `:117`, `:165` `connSocket*`, `src/ae_epoll.c:19-117` `aeApi*`.
  - Clients (B): `src/notify.c:26-51` `NOTIFY_*` classes; `src/replication.c:2967-2973` `PSYNC_*` results local to the PSYNC code.
  - Structures (C): `src/sds.h:261-263` `sds*`; `src/adlist.h:53-74` `list*`; `src/intset.h:41-42` `intset*`; `src/dict.h:269-270` `dict*`; `src/listpack.c:224`, `:1039` `lpNew`, `lpInsert`; `src/zmalloc.h:98-113` `z*`.
  - Keyspace (E): `src/kvstore.h:89-157` `kvstore*`; `src/ebuckets.c:1350`, `:1385`, `:1419` `eb*`; `src/lazyfree.c:14`, `:109` `lazyfree*`; `src/defrag.c:154`, `:180`, `:234` `activeDefrag*`; `src/evict.c:276`, `:312` `LFU*`.
  - Persistence (F): `src/rio.h:123` `rio*`; `src/rdb.h:55` `RDB_TYPE_*`, `src/rdb.h:104-105` `RDB_OPCODE_*`, `src/rdb.h:135-136` `RDBFLAGS_*`; `src/server.h:400` `AOF_*`, `src/server.h:575` `REPL_STATE_*`, `src/server.h:628` `SLAVE_STATE_*`.
  - Case style varies by module age (sds all lowercase, zmalloc snake_case, newer code camelCase) but is consistent within a module. Counterexample: `src/dict.c:881` exports `timeInMilliseconds` without the prefix.
- **Check:** list non-static functions per file; each starts with the module prefix (command handlers `xxxCommand` and the `db*` API in db.c are the established prefixes for their files). Constants used as one field's value set share one prefix. A violation is an exported helper with a generic name, or a bare `OK`/`ERR_TOO_BIG` constant.
- **Applies when:** the language has no namespaces, or the project chooses not to use them.
- **Don't apply when:** language-level namespaces or packages already scope the names.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-NAM-002: Name the worker behind a public wrapper function or macro after it with a leading underscore (a double underscore behind a same-named guard macro), or with an `Internal` suffix, and keep the public variants one-line calls that fix the worker's mode.

- **Rationale:** one implementation carries the logic; the public names choose a mode (greedy or not, try or panic, sharded or not) or add call-site context (`__FILE__`, a level check). The underscore or suffix tells readers not to call the worker directly.
- **Evidence:**
  - Server (A): `src/server.h:5195` `serverLog` macro calls `_serverLog` (`src/server.c:190`); `src/server.h:883-884` `serverAssert`/`serverPanic` expand to `_serverAssert`/`_serverPanic`; `src/server.h:874-879` `run_with_period` wraps `_run_with_period`; `src/anet.c:535` `_anetTcpServer` wrapped by `anetTcpServer`/`anetTcp6Server` at `src/anet.c:577-582`.
  - Structures (C): `src/sds.c:98` `_sdsnewlen(..., int trymalloc)` wrapped by `sdsnewlen`/`sdstrynewlen` at `src/sds.c:195-201`; `src/sds.c:278` `_sdsMakeRoomFor(..., int greedy)` wrapped at `src/sds.c:341-348`; `src/dict.c:738` `_dictExpand` wrapped by `dictExpand`/`dictTryExpand` at `src/dict.c:748-757`; `src/quicklist.c:237` `__quicklistCompressNode` behind macro `quicklistCompressNode` at `src/quicklist.c:271-276`.
  - Clients (B): `src/pubsub.c:718` `pubsubPublishMessageInternal` wrapped at `src/pubsub.c:782-784`; `src/pubsub.c:656` `pubsubUnsubscribeAllChannelsInternal` wrapped at `src/pubsub.c:680` and `:688`; `src/timeout.c:146` `getTimeoutFromObjectOrReplyInternal` wrapped at `src/timeout.c:184-186`; `src/networking.c:879` `addReplyErrorFormatInternal`.
  - Older variant suffixes: `src/notify.c:144` `notifyKeyspaceEventImpl` (wrapped at `src/notify.c:278`, `:283`) and `src/blocked.c:498` `signalKeyAsReadyLogic` (wrapped at `src/blocked.c:601`, `:610`, `:614`).
- **Check:** every `_name`, `__name` or `nameInternal` has public wrappers and no direct callers outside its module; families of near-duplicate public functions share one worker. A violation is a direct call to `_serverLog(...)` in ordinary code, copy-pasted variant bodies, or a wrapper and worker named unrelatedly.
- **Applies when:** several public entry points differ only by a policy flag, or a macro adds call-site context.
- **Don't apply when:** the variants diverge in logic; and where the language reserves leading-underscore names (C reserves `_Upper` and `__x`), prefer a suffix.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-NAM-003: Carry the unit of every time value in its type or its name: `mstime_t`, `ustime_t`, `monotime`, `time_t` for seconds, or a `_ms`/`_us`/`mstime`/`milliseconds` name, with a unit comment where a constant's name cannot say it.

- **Rationale:** the server mixes seconds (config, `time_t` timestamps), milliseconds (expiry, cron periods), microseconds (budgets, the monotonic clock) and LRU minutes. A unit-bearing name or type makes a missing `*1000` visible.
- **Evidence:**
  - `src/server.h:47-48` `typedef long long mstime_t; /* millisecond time type. */` and `ustime_t`.
  - Server (A): `src/ae.h:62` `monotime when`; `src/ae.c:220` parameter `milliseconds`, converted at `src/ae.c:230`; `src/anet.c:278` `anetSendTimeout(..., long long ms)`; `src/server.h:165` `INCREMENTAL_REHASHING_THRESHOLD_US`; `src/server.c:1395` `elapsed_us`; `src/server.h:2199` `mstime_t shutdown_mstime`.
  - Clients (B): `src/timeout.c:37-38` `clientsCronHandleTimeout(client *c, mstime_t now_ms)` with `time_t now = now_ms/1000`.
  - Keyspace (E): `src/evict.c:502`, `:566` `evictionTimeLimitUs()`, `eviction_time_limit_us`; `src/kvstore.c:678` `threshold_us`; `src/defrag.c:29` `DEFRAG_CYCLE_US`; `src/db.c:3080-3082` `mstime_t when`, `const mstime_t now`.
  - Unit by comment where the name lacks it: `src/expire.c:97` `ACTIVE_EXPIRE_CYCLE_FAST_DURATION 1000 /* Microseconds. */`; `src/expire.c:744` `long long when; /* unix time in milliseconds ... */`.
- **Check:** every variable, field, parameter or constant holding a duration or timestamp names its unit, uses a unit typedef, or (for constants and fields) carries a unit comment. A violation is a bare `long long timeout` or `delay` with no unit anywhere.
- **Applies when:** code handles time in more than one unit.
- **Don't apply when:** the language has a duration type that carries the unit.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-NAM-004: Name every command handler `<name>Command(client *c)` returning `void`, the same name given as `function` in the command's JSON file, and name a body shared by a command family `<family>GenericCommand(client *c, ...)`.

- **Rationale:** the command table is generated from JSON and binds by name; one predictable spelling makes any command's handler findable with one search and marks client entry points that must reply.
- **Evidence:**
  - `src/commands/llen.json:8` `"function": "llenCommand"`; `src/t_list.c:614` `void llenCommand(client *c)`; `src/commands.def:13640` the generated row binds `llenCommand`.
  - Search: all 461 `"function"` values in `src/commands/*.json` match `[a-z][A-Za-z0-9]*Command`.
  - Handler counts (`^(static )?void [a-z]\w*Command\(client \*c\)`): server.c 14, config.c 5 (A); multi.c 5, pubsub.c 9, networking.c 6 (B); t_string 24, t_list 24, t_set 31, t_hash 31, t_zset 37 (D); db.c 19, expire.c 10 (E); rdb.c 2, aof.c 8, replication.c 7 (F). Examples: `src/multi.c:91` `multiCommand`, `src/pubsub.c:869` `publishCommand`, `src/networking.c:4529` `resetCommand`, `src/rdb.c:5779` `saveCommand`.
  - Generic family bodies: `src/t_list.c:484` `pushGenericCommand`, `src/t_string.c:751` `msetGenericCommand`, `src/t_zset.c:2218` `zaddGenericCommand`, `src/expire.c:742` `expireGenericCommand`; 26 `^void \w+GenericCommand\(client \*c` definitions tree-wide.
  - Exceptions (prefix instead of infix): `src/t_hash.c:5640` `genericHgetallCommand`, `src/t_zset.c:5047` `genericZpopCommand`.
- **Check:** every `function` value in `commands/*.json` matches `^[a-z][A-Za-z0-9]*Command$` and exists as `void f(client *c)`; helpers shared by several commands end in `GenericCommand`. A violation is a handler named otherwise or returning a status.
- **Applies when:** a server dispatches named commands through a table.
- **Don't apply when:** handlers are registered by closures or decorators where the name carries no meaning, or must return a value to the framework.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-NAM-005: Suffix a function with `OrReply` when, on failure (or a missing key), it has already sent the client the reply and returns `C_ERR`, 0 or NULL, so the caller only returns.

- **Rationale:** the name tells the caller that the reply is already queued: it must not reply again and must stop. The error text is produced once, beside the check, and the command body reads as a list of `if (...OrReply(...) != C_OK) return;` lines.
- **Evidence:**
  - Object layer (D): `src/object.c:1267-1279` `getLongLongFromObjectOrReply` adds the error and returns `C_ERR`; `src/object.c:1785-1789` `kvobjCommandLookupOrReply` replies when the key is missing and returns NULL.
  - `src/t_string.c:241-242` stated: "If return C_ERR, an error reply has been added to the given client."; `src/t_string.c:296` `parseExtendedStringArgumentsOrReply`; `src/t_list.c:1202` `getListPositionFromObjectOrReply`; `src/t_zset.c:2201` `zsetGetPositionOrReply`.
  - Callers just return: `src/t_list.c:1271-1274`, `src/t_string.c:433-435`, `src/expire.c:749-754`.
  - Clients (B): `src/timeout.c:151-153` an `OrReply` helper calling another and returning `C_ERR` without replying again; `src/tracking.c:94` `checkPrefixCollisionsOrReply` emits the error at `src/tracking.c:106-113` and returns 0; `src/networking.c:4489` `clientSetNameOrReply`.
  - Keyspace (E): `src/db.c:408` `lookupKeyReadOrReply`; `src/expire.c:691` `parseExtendedExpireArgumentsOrReply`.
  - Search: 23 `OrReply` definitions in in-scope files (object.c 8, db.c 3, timeout.c 3, t_string.c 3, t_zset.c 2, expire.c, networking.c, t_list.c, tracking.c 1 each).
- **Check:** every function ending in `OrReply` writes a reply on each failure path; no caller adds a second reply after such a failure; a helper that replies on failure without the suffix is a violation (its caller may reply twice), as is an `OrReply` function that fails silently.
- **Applies when:** handlers build replies incrementally and validation helpers sit between parsing and reply.
- **Don't apply when:** errors are returned as values or exceptions to one top-level reporter, or the helper must also serve contexts with no client.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-NAM-006: Mark a function variant's extra contract with a fixed suffix: `Generic` (shared body), `WithFlags` (extra mode flags), `ByLink`/`WithLink` (caller supplies or receives a lookup slot), `Async`/`Sync` (free mode), `try` (returns NULL or an error on out-of-memory instead of aborting), `_usable` (reports the allocator's usable size).

- **Rationale:** the suffix tells the caller what the variant adds without reading its body, and keeps the plain name for the common case. Because the default allocator aborts on failure, the rare caller that must survive a failed allocation needs a visibly different function, and memory accounting needs the true block size.
- **Evidence:**
  - Keyspace (E): `src/db.c:372`, `:389` `lookupKeyReadWithFlags`, `lookupKeyWriteWithFlags` with plain forms at `src/db.c:379`, `:393`; `src/db.c:404`, `:486`, `:779`, `:813`, `:1033`, `:2914`, `:3261` `...WithLink`/`...ByLink`; `src/db.c:973`, `:979` `dbSyncDelete`/`dbAsyncDelete`; `src/lazyfree.c:213`, `:312`, `:348` `freeObjAsync`, `emptyDbAsync`, `freeTrackingRadixTreeAsync`.
  - Structures (C): `src/zmalloc.h:102-113` `ztrymalloc`, `ztrycalloc`, `ztryrealloc`, `zmalloc_usable`, `zrealloc_usable(..., size_t *usable, size_t *old_usable)`, `ztrymalloc_usable`; `src/sds.h:262` `sdstrynewlen`; `src/dict.c:752-757` `dictTryExpand` returns `DICT_ERR` only on allocation failure; `src/sdsalloc.h:27-35` and `src/rax_malloc.h:24-27` the same suffixes carried into library allocator macros.
  - Clients (B): `src/networking.c:2505` `freeClientAsync`.
  - Types (D): `src/object.c:1076` `compareStringObjectsWithFlags`; `GenericCommand` bodies as in REDIS-NAM-004.
  - Counterexample: `src/rax.c:1343-1348` `raxTryInsert` means "do not overwrite", not "may fail on OOM".
- **Check:** a variant that takes extra flags, a lookup slot, frees in the background, may fail on allocation while its sibling aborts, or reports block size carries the matching suffix. A violation is an ad-hoc variant name (`lookupKey2`, `doLookup`) or a listed suffix used with another meaning (as `raxTryInsert` does).
- **Applies when:** a function family has a common case and a few specialised forms.
- **Don't apply when:** the language has overloading or default arguments that say the same thing, or every allocation failure is handled one way.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-NAM-007: Prefix value functions by the layer they work at: `<type>Type*` (or `zset*`) for the encoding-neutral API, a short structure prefix (`zsl`, `zzl`, `lp`, `is`) for one encoding's internals.

- **Rationale:** the prefix tells whether a function is safe for any encoding or assumes one.
- **Evidence:**
  - Type API: `src/t_list.c:147` `listTypePush`, `src/t_set.c:559` `setTypeSize`, `src/t_hash.c:2307` `hashTypeSet`, `src/t_zset.c:1425` `zsetLength`; 22, 38 and 63 `listType*`/`setType*`/`hashType*` definitions in t_list.c, t_set.c, t_hash.c.
  - Encoding internals: `src/t_zset.c:326` `zslInsert` (skiplist), `src/t_zset.c:1305` `zzlInsert` (listpack zset), `src/t_set.c:1181` `lpRawAdd` (listpack set), `src/t_set.c:1142` `isSetDup` (intset).
  - Object layer in object.c: `src/object.c:461` `createQuicklistObject`, `src/object.c:574` `freeListObject`, `src/object.c:712` `dismissListObject`.
- **Check:** a function that switches on or assumes one encoding carries that encoding's prefix; a function named `xType*` works for every encoding of x.
- **Applies when:** a module has a public layer and per-representation internals.
- **Don't apply when:** namespaces or classes already carry the layer.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## API: Interface design

### REDIS-API-001: Report success or failure as an `int` compared against the module's named status constants (`C_OK`/`C_ERR`, `AE_OK`/`AE_ERR`, `ANET_OK`/`ANET_ERR`, `DICT_OK`/`DICT_ERR`), with OK always 0; a function that creates a descriptor returns the descriptor or the error constant.

- **Rationale:** One convention across modules means callers compare against a named constant, never a magic number, and fd-returning calls fit the same test (`== ANET_ERR`). The error value is not the same everywhere (`-1` in most modules, `1` in dict), which is exactly why callers must use the name, never the literal or `!fn()`.
- **Evidence:**
  - `src/server.h:132-134` `C_OK 0`, `C_ERR -1`, `C_RETRY -2`: the server-wide status codes.
  - `src/ae.h:18-19`, `src/anet.h:16-17`, `src/eventnotifier.h:16-17`: `AE_`, `ANET_`, `EN_` pairs, each 0 / -1, in infrastructure that does not include `server.h`.
  - `src/dict.h:50-51` `DICT_OK 0`, `DICT_ERR 1`: the one module whose error is not -1; `src/dict.c:669` documents "Returns DICT_OK if resize was performed, and DICT_ERR if skipped"; callers compare by name, e.g. `src/t_set.c:1954` `dictDelete(...) == DICT_OK`.
  - `src/ae.c:107-121` `aeResizeSetSize` returns `AE_OK`/`AE_ERR`; `src/ae.c:145-151` `aeCreateFileEvent` the same.
  - `src/anet.c:363-376` `anetCreateSocket` returns the fd or `ANET_ERR`; `src/server.c:2961` the caller tests `== ANET_ERR`.
  - `src/socket.c:85-102` `connSocketConnect` returns `C_OK`/`C_ERR`.
  - `src/networking.c:329` `_prepareClientToWrite` returns `C_ERR`; `src/db.c:1218-1221` `selectDb` returns `C_ERR`/`C_OK`; `src/rdb.c:2200-2205` `rdbSaveRio` ends `return C_OK` / `werr: return C_ERR`; `src/expire.c:749`, `:753` callers test `!= C_OK`.
  - Search: the only `#define *_OK` / `*_ERR` pairs in non-excluded sources are the five above (C, AE, ANET, EN, DICT); `AOF_OK`/`RDB_OK`/`EVICT_OK` start multi-outcome sets (REDIS-API-002).
  - Exception: config `set`/`apply` callbacks return 1/2/0 (REDIS-API-003).
- **Check:** Status-returning functions return the module's `_OK`/`_ERR` constants and callers compare with them by name. A violation is returning a bare `-1`/`1`/`true`, or a caller writing `if (!fn())` or `== -1` against a function documented with named constants.
- **Applies when:** C or any language without exceptions or result types.
- **Don't apply when:** The language has exceptions or `Result` types; use those.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-API-002: When callers must tell apart more than success and failure, return a small named set of result codes (an enum or `#define` family) or set named out-flags, and list every outcome in the function's header comment; never overload `C_ERR` or send the outcome as a client reply from below the command layer.

- **Rationale:** callers react differently to "file absent", "empty", "truncated but recovered", "try later", "logically expired but kept" or "over the limit but still evicting"; a boolean loses that. Keeping outcomes as codes rather than replies lets the same type operation serve commands, loaders and replication, with the command deciding the reply.
- **Evidence:**
  - `src/server.h:399-411` `AOF_OK` ... `AOF_BROKEN_RECOVERED` and `RDB_OK`/`RDB_NOT_EXIST`/`RDB_FAILED`, each set under a comment naming its function; `src/aof.c:1866-1871` the loader's header lists the outcomes; `src/rdb.c:5454-5457` returns `RDB_NOT_EXIST` vs `RDB_FAILED`.
  - `src/aof.c:2225-2238` the caller branches on the codes and maps truncation on a non-last file to `AOF_FAILED`.
  - `src/replication.c:2946-2974` `PSYNC_*` outcomes documented in the header comment, then defined just above `slaveTryPartialResynchronization`.
  - `src/db.c:42-48` `keyStatus { KEY_VALID, KEY_EXPIRED, KEY_DELETED, KEY_TRIMMED }` returned by `expireIfNeeded`, each commented; consumed at `src/db.c:1478`.
  - `src/server.h:4771-4773` `EVICT_OK/EVICT_RUNNING/EVICT_FAIL`, documented at `src/evict.c:538-541`.
  - `src/ebuckets.h:200-212` `ExpireAction` returned by the expire callback, each value commented.
  - `src/t_set.c:42-46` and `src/t_set.c:62` `rawAdd` returns 1 added, 0 existed, -1 cannot add, stated in the comment.
  - `src/t_zset.c:1769-1785` `zsetAdd` lists its out-flags and return value; `src/server.h:3948-3951` `ZADD_OUT_*`.
  - `src/t_hash.c:38-45` `GetFieldRes { GETF_OK, GETF_NOT_FOUND, GETF_EXPIRED, GETF_EXPIRED_HASH }`, returned at `src/t_hash.c:2057-2060`.
- **Check:** a function with three or more caller-relevant outcomes returns a named set (or out-flags) documented above it. Violations: an `int` documented as "0, 1 or 2" without names, `C_ERR` standing for distinct recoverable situations, a bool whose callers re-derive the missing case, or a type-layer function (above a file's commands section) calling `addReply*` to report its outcome.
- **Applies when:** callers branch on more than success/failure, or one operation serves several callers that report differently.
- **Don't apply when:** the outcome is genuinely binary; use the plain `C_OK`/`C_ERR` of REDIS-API-001.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-API-003: Let config `set` and `apply` callbacks report failure through a `const char **err` out-parameter that is only ever pointed at a string literal or a static buffer, never a heap string; `set` returns 1 for changed, 2 for unchanged and 0 for error so that unchanged values skip `apply`.

- **Rationale:** Static strings need no freeing on any path, including rollback; the tri-state return lets CONFIG SET skip expensive apply work (rebinding ports, resizing the event loop) when the value did not change.
- **Evidence:**
  - `src/config.c:274` `typedef int (*apply_fn)(const char **err);`; `src/config.c:278-284` states the 1/2/0 contract for `set` and 1/0 for `apply`, "Optionally set err to a static error string".
  - `src/config.c:2148-2165` `boolConfigSetInternal` sets `*err = "argument must be 'yes' or 'no'"` and returns 2 when unchanged.
  - `src/config.c:3391-3406` `updatePort` assigns a literal; `src/config.c:3488-3496` `updateMaxclients` uses a function-local `static char msg[128]`; `src/config.c:2115-2116` the file-static `loadbuf` used for formatted messages.
  - `src/config.c:1097-1108` only configs whose `set` returned 1 reach `apply`.
  - Search: in `src/config.c`, 63 assignments `*err = "..."` (literals), 5 `*err = loadbuf`, 1 `*err = msg` (static), 1 `*err = strerror(errno)`; none assign an allocated string.
- **Check:** Error out-parameters of config/validation callbacks are only ever assigned string literals or static buffers; callers never free them. A violation is `*err = sdsnew(...)` or `strdup` in a callback.
- **Applies when:** Many small callbacks share one error-reporting path, and some are called during rollback.
- **Don't apply when:** Messages need per-call dynamic content in a multi-threaded context (a static buffer is not thread-safe).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### REDIS-API-004: In socket helpers, take an optional caller-owned error buffer `char *err` as the first argument, of a size fixed by a header constant; `NULL` means the caller does not want the text, and one static helper does all the formatting.

- **Rationale:** The return value stays a plain fd/status, the caller decides whether to keep a human-readable reason (the server keeps one in `server.neterr`), and no allocation happens on the error path.
- **Evidence:**
  - `src/anet.h:18` `ANET_ERR_LEN 256`; `src/anet.c:35-43` `anetSetError` returns at once on a `NULL` buffer and writes with `vsnprintf(err, ANET_ERR_LEN, ...)`.
  - `src/anet.h:34-56` 17 of the 23 prototypes start with `char *err`; the other six (`anetCloexec`, `anetFdToString`, `anetPipe`, `anetGetError`, `anetIsFifo`, `anetAcceptFailureNeedsRetry`) report no message.
  - `src/socket.c:87`, `:345`, `:435-463`, `src/unix.c:82` pass `NULL`; `src/server.c:2956-2965` passes `server.neterr` and logs it.
- **Check:** Helpers that can fail for reasons worth reporting take the buffer first, accept `NULL`, and never allocate the message. A violation is a helper that prints its own error, returns a heap string, or crashes on `NULL`.
- **Applies when:** Low-level helpers whose callers sometimes want a message and sometimes not.
- **Don't apply when:** The language has exceptions or error objects that carry a message.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### REDIS-API-005: Register callbacks as a (function, opaque `void *` data) pair and hand the data back unchanged on every call; declare one callback type per event kind in the module header.

- **Rationale:** The library stays ignorant of what it is driving: the event loop does not know about clients, bio does not know what a completion means, dict does not know what a scan collects.
- **Evidence:**
  - `src/ae.h:47-49` `aeFileProc`, `aeTimeProc`, `aeEventFinalizerProc`, each taking `void *clientData`; `src/ae.c:175` and `src/ae.c:233` store it, `src/ae.c:442` passes it back. Exception: `aeBeforeSleepProc` (`src/ae.h:50`) takes only the loop, since it is loop-wide.
  - `src/bio.h:13-14` `lazy_free_fn`, `comp_fn(uint64_t user_data, void *user_ptr)`; `src/bio.c:210-230` `bioCreateCompRq` stores both, `src/bio.c:456` calls back with them.
  - `src/connection.h:366-374` `connSetPrivateData`/`connGetPrivateData`.
  - `src/dict.h:208` `dictScanFunction(void *privdata, ...)`, `src/dict.h:312` `dictScan(d, v, fn, privdata)`; `src/listpack.h:78` `listpackValidateEntryCB(..., void *userdata)`.
  - `src/kvstore.c:327` `kvstoreScan` passes callback plus privdata; callers `src/db.c:2049` (SCAN, `&data`) and `src/expire.c:447` (active expire, `&data`).
  - `src/t_list.c:24` list conversion takes `beforeConvertCB fn, void *data` (`src/server.h:3714`).
  - `src/rdb.c:2681` `lpValidateIntegrity(lp, size, 1, _lpEntryValidation, &data)` during RDB load.
- **Check:** Every registration or visitor API takes a context pointer and passes it back; callbacks do not reach for globals to find their object. A violation is a per-object callback signature with no context argument.
- **Applies when:** A generic component calls back into code it should not depend on.
- **Don't apply when:** Closures are available in the language.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-API-006: Pass a function's growable set of independent options as one `int flags` argument built from distinct-bit constants with a family prefix (usually written `(1<<n)`, each with a trailing comment), define named composites for common combinations, and define a command's private option flags in its `.c` file beside the parser that sets them.

- **Rationale:** Call sites read as `AE_ALL_EVENTS|AE_CALL_BEFORE_SLEEP` or `RDBFLAGS_REPLICATION | RDBFLAGS_KEEP_CACHE`; new options do not change signatures, so shared paths (save/load used by SAVE, BGSAVE, AOF preamble, replication) let each caller tweak behaviour without forking the code; composites keep frequent combinations from being spelled out inconsistently; file-local flags stay private to the command family.
- **Evidence:**
  - `src/ae.h:30-34` `AE_FILE_EVENTS`, `AE_TIME_EVENTS`, composite `AE_ALL_EVENTS`; used at `src/ae.c:502-504`.
  - `src/server.h:785-790` `CMD_CALL_*` with composites `CMD_CALL_PROPAGATE`, `CMD_CALL_FULL`; `src/server.h:801-815` `PAUSE_ACTION_*` with `PAUSE_ACTIONS_*_SET`; `src/server.h:765-770` `SHUTDOWN_*` as 1/2/4/8.
  - `src/rdb.h:128-140` `RDB_LOAD_*` and `RDBFLAGS_*`, each commented; `src/rdb.c:535-539` decodes `flags`; `src/rdb.c:2156` `rdbSaveRio(int req, ..., int rdbflags, ...)`; callers `src/replication.c:1172` and `src/aof.c:3283`.
  - `src/server.h:4552-4555` `LOOKUP_*` taken by `src/db.c:302` `lookupKey(db, key, int flags, link)` and documented at `src/db.c:289`.
  - `src/t_string.c:57-70` `OBJ_SET_NX (1<<0)` ... `OBJ_SET_IFDNE (1<<12)`, each commented, in the file that parses them; `src/t_string.c:1008-1019` `OBJ_INCREX_*` just before the INCREX parser.
  - `src/t_hash.c:2297-2303` `HASH_SET_*` under a doc comment; `src/object.c:1073-1074` `REDIS_COMPARE_*` beside `compareStringObjectsWithFlags`.
  - Exception (narrowing): a function with one or two fixed on/off choices often takes plain `int` booleans, e.g. `src/expire.c:882` `ttlGenericCommand(c, output_ms, output_abs)`, `src/anet.c:54` `anetSetBlock(err, fd, non_block)`, `src/db.c:1474` `delGenericCommand(c, lazy)`; the rule is about option sets that can grow.
- **Check:** A function whose options can grow takes a flags word; flag constants are distinct bits with a shared prefix; repeated combinations have a named composite; flags used by one file are defined in that file next to their parser. A violation is a third boolean parameter added to a signature, `fn(x, 1, 0, 1)`, or overlapping flag values.
- **Applies when:** Functions have several independent options, or one core routine has many callers that each need a small behavioural change.
- **Don't apply when:** The language has named or keyword arguments, option structs are idiomatic, or variants diverge in most of their logic (separate functions are clearer).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-API-007: Write one generic worker that takes mode arguments and expose each common use as a thin named wrapper; a command family is one `<family>GenericCommand(c, ...)` with each user-visible command a short wrapper that passes its mode.

- **Rationale:** The logic lives once; EXPIRE/PEXPIRE/EXPIREAT/PEXPIREAT or LPUSH/RPUSH/LPUSHX/RPUSHX differ only in unit, end or a flag, and one body keeps parsing, edge cases and propagation identical. Call sites read as intent (`anetNonBlock(err, fd)`) and the generic worker can stay `static`.
- **Evidence:**
  - `src/anet.c:54-88` `anetSetBlock` with one-line `anetNonBlock`/`anetBlock`; `src/anet.c:256-274` static `anetSetTcpNoDelay` with `anetEnable/DisableTcpNoDelay`.
  - `src/anet.c:382` static `anetTcpGenericConnect` behind wrappers at `:456`, `:464`, `:470`; `src/anet.c:535` static `_anetTcpServer` behind `:579`, `:584`.
  - `src/connection.h:284-290` `connAddr` with one-line `connAddrPeerName`/`connAddrSockName` at `:312-318`.
  - `src/expire.c:742` `expireGenericCommand(c, basetime, unit)`, four one-line wrappers at `src/expire.c:862-879`; `src/expire.c:882` `ttlGenericCommand`, wrappers at `src/expire.c:907-924`.
  - `src/db.c:1474` `delGenericCommand(c, lazy)`, wrapper `src/db.c:1493-1495`.
  - `src/t_list.c:529-546` LPUSH/RPUSH/LPUSHX/RPUSHX call `pushGenericCommand(c, where, xx)`.
  - `src/t_string.c:948-973` INCR/DECR/INCRBY/DECRBY call `incrDecrCommand`, the BY forms adding only their argument parse; `src/t_string.c:808-814` MSET/MSETNX; `src/t_string.c:441-454` SETNX/SETEX/PSETEX over `setGenericCommand`.
  - `src/t_zset.c:2359-2365` ZADD/ZINCRBY call `zaddGenericCommand`.
  - Search: 30 `void \w+GenericCommand(` definitions in non-excluded files (`t_list.c` 9, `t_zset.c` 6, `t_set.c` 5, `db.c` 3, `t_hash.c` 3, `expire.c` 2, `t_string.c` 2).
- **Check:** Look for near-duplicate public functions or command handlers differing in a constant; they should share one worker. Wrappers contain only the parsing specific to them and the generic call. A violation is two public functions with copied bodies, or a public API that only exposes the mode-argument form when a few fixed uses cover nearly every caller.
- **Applies when:** A handful of fixed combinations cover nearly every caller; several entry points share all logic but a unit, direction or flag.
- **Don't apply when:** The variants diverge in more than one or two decisions (a mode switch would obscure both), or combinations are open-ended (expose the flags form).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-API-008: Return `C_ERR` from any function that may free the client it was given, say so in its header comment, and have every caller stop touching the client when it gets `C_ERR` (by returning, breaking out, or setting its pointer to NULL).

- **Rationale:** command execution can free the client (QUIT, output limits, CLIENT KILL); a single return-code convention stops use-after-free across the read/parse/execute chain and the paths that re-run commands for unblocked or IO-thread clients.
- **Evidence:**
  - `src/server.c:4763-4766` `processCommand`: "if C_ERR is returned the client was destroyed (i.e. after QUIT)".
  - `src/networking.c:3711-3713` `processCommandAndResetClient` documents the same; `src/networking.c:3856-3857` `processInputBuffer`; `src/networking.c:2545-2550` `beforeNextClient` (and accepts a NULL client from a previous free).
  - `src/networking.c:4218-4219` `readQueryFromClient` sets `c = NULL` on `C_ERR`.
  - `src/blocked.c:150-152` `processUnblockedClients` sets `c = NULL`; `src/blocked.c:755-759` `unblockClientOnKey` restores state and returns at once "Client was freed during command processing".
  - `src/iothread.c:695-698` the IO-thread handoff skips the client on `C_ERR` ("no longer valid").
  - `src/replication.c:4331-4332` replication-stream apply breaks out of its loop when `processInputBuffer` does not return `C_OK`.
- **Check:** for each function that can reach a client free, its header comment states the `C_ERR` meaning and every caller checks it before using the client again. Violation: a caller that ignores the return and dereferences the client afterwards.
- **Applies when:** callbacks or nested calls can destroy the object the caller holds.
- **Don't apply when:** objects are reference-counted or garbage-collected so the caller's handle stays valid.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-API-009: Build every reply through the `addReply*` family, which hides RESP2/RESP3 differences behind one call per logical type; commands branch on `c->resp` only for shapes the family has no single call for (flat versus nested pairs).

- **Rationale:** commands write a logical shape (map, set, null, bool, push) once and the client's negotiated protocol decides the bytes, so no command branches on protocol version for common types and protocol framing lives in one file.
- **Evidence:**
  - `src/networking.c:1291-1295` `addReplyMapLen` doubles the length and uses `*` for RESP2, `%` for RESP3; `src/networking.c:1297-1300` `addReplySetLen`.
  - `src/networking.c:1313-1319` `addReplyNull`, `src/networking.c:1321-1327` `addReplyBool`, `src/networking.c:1329-1339` `addReplyNullArray` with its comment on the RESP2-only concept.
  - `src/multi.c:154` `shared.nullarray[c->resp]`; `src/blocked.c:252` `addReplyNullArray` on timeout.
  - Callers in other areas use only the logical calls: `src/server.c:5753` `addReplyMapLen` (COMMAND DOCS), `src/object.c:1888` `addReplyNull`, `src/object.c:1904` `addReplyMapLen` (MEMORY STATS), `src/t_set.c:2554` `addReplySetLen`, `src/db.c:1624` `addReplyNull`.
  - Where a non-command caller must branch it does so in one helper: `src/pubsub.c:271-277`, `src/tracking.c:296-310`.
  - Exception: pair-returning options branch because RESP2 has no nested pairs, e.g. `src/t_zset.c:3742-3748` WITHSCORES, `src/t_hash.c:5885-5894` HRANDFIELD WITHVALUES.
  - Search: outside `networking.c`, `addReplyProto` (raw bytes) is called once in non-excluded sources, `src/tracking.c:314`, for an already-encoded key name.
- **Check:** command code never writes raw protocol bytes for types the reply layer covers, and never branches on `c->resp` for a null, bool, map, set or double. Violation: `addReplyProto(c,"$-1\r\n",5)` inside a command, or `if (c->resp == 2)` around a null or map reply.
- **Applies when:** a server speaks more than one wire protocol version to clients.
- **Don't apply when:** there is one fixed wire format.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-API-010: A function that may reallocate the object it is given returns the new pointer (or takes the object's address, `**`, when the return value is needed for something else), its comment states that old references become invalid, and every caller assigns the result back (`s = sdscat(s, ...)`, `o->ptr = lpAppend(o->ptr, ...)`).

- **Rationale:** sds strings, intsets, listpacks and keyspace objects that embed key, expire and metadata are single allocations that grow or move by `realloc` or defrag; returning the new pointer keeps the API allocation-free for the caller and makes the hazard visible at every call site.
- **Evidence:**
  - `src/sds.c:529-543` "After the call, the passed sds string is no longer valid and all the references must be substituted with the new pointer returned by the call"; `sdscatlen` returns the new `s`.
  - `src/intset.h:42-43` `intsetAdd`/`intsetRemove` return `intset *`.
  - `src/listpack.c:1027-1030` returns "the new pointer to the listpack ... (and the old pointer passed is no longer considered valid)"; `src/listpack.c:1166-1172` a disabled block forces a new pointer on every change "to spot bugs in code using listpacks" whose callers forget to store it.
  - Address form: `src/dict.c:643` `dictTypeAddMeta(dict **d, ...)`; `src/listpack.c:1436-1439` `lpReplace(lp, unsigned char **p, ...)` returns the listpack and updates the cursor.
  - `src/object.c:271-273` "This functions may reallocate the value ... Use the returned object instead of 'val'".
  - `src/t_string.c:437` `c->argv[2] = tryObjectEncoding(c->argv[2]);`; `src/t_string.c:622` `kv = dbUnshareStringValueByLink(...)`; `src/t_list.c:159-165` `subject->ptr = lpPrepend(...)`/`lpAppend(...)`; `src/t_set.c:1201` `set->ptr = lpAppendInteger(...)`; `src/t_zset.c:1840-1841` `zobj->ptr = zzlDelete(...)`, `zzlInsert(...)`.
  - `src/db.c:425-428` `dbAdd`: the value "may ... be reallocated and become invalid ... the 'valref' pointer is updated" (signature `src/db.c:480` takes `robj **valref`); `src/db.c:607-611` `dbSetValue` the same (`src/db.c:622`).
  - `src/db.c:2908` `setExpire`: "It may reallocate kvobj. The returned ref may point to a new object."; caller `src/expire.c:838` `kv = setExpire(...); /* might realloc kv */`.
  - `src/defrag.c:175-179` `activeDefragAlloc`: a non-NULL return means "the old pointer was already released and should NOT be accessed".
  - Search: no call to `sdscat`/`sdscatlen`/`sdscatprintf`/`sdscatfmt` in non-excluded sources discards its result.
- **Check:** call sites of growable-object functions assign the result back to the variable or field that holds the object; functions that can move their argument either return it or take `**`, and say so in the comment. A violation is `sdscat(s, x);` with the result discarded, a realloc-capable function that takes a single pointer and returns void, or a caller that keeps using the old pointer.
- **Applies when:** an object is one contiguous allocation that grows in place, or is moved to grow embedded fields or defragment.
- **Don't apply when:** the object has a stable handle (a header struct pointing to separate storage); then mutate through the handle.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-API-011: Pass byte strings as (pointer, length) pairs, with any NUL-terminated variant a thin `strlen` wrapper over the length form; return encoding-neutral element values as pointer plus length, or as an integer through an out-parameter when the pointer is NULL.

- **Rationale:** redis values are binary-safe, so the length form is the real API and the C-string form only a convenience. Compact encodings store small integers natively; handing back the integer saves formatting it into a string the caller may not need.
- **Evidence:**
  - `src/sds.c:534` `sdscatlen(s, t, len)`; `src/sds.c:549-551` `sdscat` is `sdscatlen(s, t, strlen(t))`.
  - `src/sds.c:563` `sdscpylen`; `src/sds.c:574-578` `sdscpy` stated as "Like sdscpylen() but 't' must be a null-terminated string" and calls it with `strlen`.
  - `src/sds.h:261-263` `sdsnewlen` beside `sdsnew`.
  - `src/util.h:42-43` `stringmatchlen(p, plen, s, slen, nocase)` beside `stringmatch`; `src/util.h:52` `string2ll(const char *s, size_t slen, ...)`. Exception: `src/util.h:53` `string2ull` takes no length.
  - `src/dict.h:304` `dictGenHashFunction(const void *key, size_t len)`; `src/listpack.c:1001-1002` `lpFind(lp, p, s, slen, skip)`.
  - `src/networking.c:920-928` `addReplyStatus` is `addReplyStatusLength(c, status, strlen(status))`; `src/networking.c:1471-1475` `addReplyBulkCString` wraps `addReplyBulkCBuffer(c, s, strlen(s))`.
  - `src/rdb.c:459` `rdbSaveRawString(rio *rdb, unsigned char *s, size_t len)`; `src/object.c:349` `createStringObject(const char *ptr, size_t len)`.
  - `src/listpack.c:859-875` `lpGetValue`: "When the function returns NULL, it populates the integer value by reference in 'lval'", else string pointer and `slen`.
  - `src/t_list.c:293-314` `listTypeGetValue` states the same contract; `src/t_list.c:637-642` LINDEX replies with the buffer or `addReplyBulkLongLong`.
  - `src/t_set.c:1262` set iterator fills `str` or `llele` through `lpGetValue`; `src/t_set.c:220-225` the caller handles both.
  - `src/t_hash.c:5041-5049` HINCRBY: `vstr` set means string, "Else hashTypeGetValue() already stored it into &value".
  - `src/t_zset.c:1504-1515` `zzlDecodeElement` is the helper for callers that need a string either way: it formats the integer into a caller buffer.
- **Check:** new string-taking functions take a length; a `char *`-only function is a wrapper over a length-taking one. Getters over packed encodings expose both forms, and callers test the string pointer before use. Violation: internal code calling `strlen` on data that may contain NUL bytes, or a getter that always allocates a string for an integer-encoded element.
- **Applies when:** data may contain NUL bytes or lengths are already known; packed containers keep small integers natively.
- **Don't apply when:** strings are fixed identifiers (config keys, file paths) known to be C strings; all values are plain strings.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-API-012: Make generic containers store `void *` and take element callbacks (duplicate, free, compare, skip predicates) from a per-instance type struct, with optional hooks NULL-checked at the call site and instances written positionally with a comment per field.

- **Rationale:** one container implementation serves many element types; ownership and policy travel with the container instead of being repeated at each call site, and the container stays free of server knowledge (whether a slot may be touched is the caller's decision).
- **Evidence:**
  - `src/adlist.h:30-32` `dup`/`free`/`match` members, setters `src/adlist.h:44-46`; used at `src/adlist.c:46` and `src/adlist.c:172` (`if (list->free) list->free(...)`).
  - `src/dict.h:93-100` `dictType` with `hashFunction`, `keyDup`, `valDup`, `keyCompare`, `keyDestructor`, `valDestructor`; used at `src/dict.c:998` (keyDup) and `src/dict.c:1143-1144` (free on unlinked entry).
  - `src/dict.c:1050-1058` sets the new value before calling `valDestructor` on the old: "think to reference counting".
  - `src/rax.c:1774` `raxFreeWithCallback(rax, free_callback)`.
  - `src/kvstore.h:55-78` `kvstoreType`, stated "Similar to dictType for dict, this allows kvstore to be a generic data structure without hardcoding dependencies"; NULL-checked hooks at `src/kvstore.c:126`, `253`, `257`.
  - `src/kvstore.h:50-53` skip-predicate typedefs; implementations `src/expire.c:130-144` `expirySamplingShouldSkipDict`, `src/evict.c:92-94` `randomEvictionShouldSkipDictIndex`, `src/db.c:869-871` `accessKeysShouldSkipDictIndex` used by `src/db.c:1900-1903`.
  - `src/ebuckets.h:191-192` `onDeleteItem` "Set to NULL if not needed", checked at `src/ebuckets.c:1362`.
  - `src/server.c:799-805` `kvstoreExType` with `/* kvstore metadata size */` ... `/* on dict empty */`; `src/expire.c:619-627` static `dictType` with `/* hash function */`, `/* key dup */` ... comments.
  - Search (`rg '/\* key dup \*/' src/*.c`): 49 positional dictType initialisers, 16 in `server.c`, others in `t_set.c`, `t_hash.c`, `t_zset.c`, `config.c`, `rdb.c`, `expire.c`, `latency.c`.
- **Check:** a generic container never frees elements with a hard-coded call or queries server state to decide which buckets to visit; optional hooks are called only after a NULL test; positional initialisers carry a field comment on every line. Violation: `zfree` on elements inside the container, callers walking and freeing elements before release, or an uncommented positional type initialiser.
- **Applies when:** a container holds caller-owned objects of varying types, or several callers walk it with different exclusion rules.
- **Don't apply when:** the container holds plain values; the language has destructors, interfaces or designated initialisers that make the comments redundant.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-API-013: Provide unlink and link variants that separate structural change from allocation and freeing.

- **Rationale:** callers can remove an element, use it, and free it later without a second lookup, or move pre-allocated (often embedded) nodes between containers without allocating.
- **Evidence:**
  - `src/adlist.c:169-193` `listDelNode` is `listUnlinkNode` plus free; `src/adlist.c:90` and `src/adlist.c:123` `listLinkNodeHead`/`listLinkNodeTail` take "a node that has already been allocated".
  - `src/dict.c:1114-1134` `dictUnlink` comment explains avoiding the find-then-delete double lookup; `src/dict.c:1141-1146` `dictFreeUnlinkedEntry`; `src/dict.h:281-282` `dictTwoPhaseUnlinkFind`/`dictTwoPhaseUnlinkFree`.
  - `src/rax.h:236-238` `raxInsert`/`raxTryInsert`/`raxRemove` hand the previous value back through `void **old` for the caller to free.
  - `src/db.c:917` and `src/db.c:961` `dbGenericDelete` brackets the delete with `kvstoreDictTwoPhaseUnlinkFind`/`Free`.
  - `src/networking.c:318` links the client's embedded `clients_pending_write_node`; `src/networking.c:2059` unlinks it; `src/multi.c:306` "Link the embedded node".
  - `src/t_zset.c:1979` `zsetRemoveFromSkiplist` unlinks the dict entry to reach the skiplist node before freeing.
- **Check:** for each delete that frees, see whether callers need the element first; a find followed by a delete on the same key means an unlink variant is missing. Nodes embedded in a long-lived struct are moved with link/unlink, never re-allocated.
- **Applies when:** callers often need the removed element, or nodes are reused or embedded.
- **Don't apply when:** elements are values with no ownership to hand back.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-API-014: Make iterators plain structs the caller can place on the stack, with an init function and a reset or stop function; offer a heap-allocating `Get`/`Release` pair only as a convenience over them.

- **Rationale:** iteration is frequent and must not allocate; the reset step releases whatever the iterator holds (rehash pause, recompression of the current node, heap stack).
- **Evidence:**
  - `src/adlist.c:199-217` `listInitIterator`, `listRewind`, `listRewindTail` fill a caller `listIter`.
  - `src/dict.h:292-299` both forms; `src/dict.c:1607-1615` `dictResetIterator` resumes rehashing or checks the fingerprint; `src/dict.c:1617-1622` `dictGetIterator` is `zmalloc` plus `dictInitIterator`.
  - `src/quicklist.c:1361` `quicklistInitIterator`; `src/quicklist.c:1440-1443` `quicklistResetIterator` recompresses the current node.
  - `src/rax.c:1805` `raxStart`; `src/rax.c:2484-2487` `raxStop` frees the iterator's key buffer and stack.
  - `src/kvstore.h:113-115` and `src/kvstore.h:129-131` `kvstoreIteratorInit`/`Reset`, `kvstoreInitDictIterator`/`kvstoreResetDictIterator`.
  - `src/t_list.c:229` and `src/t_list.c:265` `listTypeInitIterator`/`listTypeResetIterator`; `src/t_set.c:432` and `src/t_set.c:442`; `src/t_hash.c:2843` and `src/t_hash.c:2868`; stack use at `src/t_set.c:218-219`.
- **Check:** iterator types are declared with visible fields; an init takes a caller pointer and has a matching reset or stop. Violation: an iterator obtainable only by allocation, or one holding resources with no release step.
- **Applies when:** iteration is on hot paths, or the iterator holds pins, pauses or buffers.
- **Don't apply when:** the language has cheap iterator objects or scoped cleanup.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-API-015: Make out-parameters optional: accept NULL and test the pointer before each store.

- **Rationale:** one function serves both the cheap "is it ok?" caller and the caller that wants detail, without dummy variables or near-duplicate functions.
- **Evidence:**
  - `src/evict.c:376-394` stated: "may return additional info via reference, only if the pointers to the respective arguments is not NULL"; guarded stores at `src/evict.c:401`, `405`, `416`, `427-428`; `src/evict.c:768` passes all NULL.
  - `src/db.c:3261-3272` `dbFindByLink` stores `*plink` only `if (plink)`; `src/db.c:328` `if (link) *link = NULL;`; `src/db.c:3008` and `3013` guarded `key_mem_freed`.
  - `src/rdb.c:225` `if (isencoded) *isencoded = 0;`; `src/rdb.c:434` `if (lenptr) *lenptr = len;`; `src/rdb.c:2204`, `3067`, `4795` guarded `error` stores.
  - `src/rio.c:389-396` `rioFreeConn` returns leftover data only when `remaining` is non-NULL.
  - `src/aof.c:3467-3469` stated: "The status argument is an optional output argument"; guarded at `src/aof.c:3478`, `3483`; `src/aof.c:2221` caller passes NULL.
  - `src/util.c:280` and `285` `memtoull` guards `err`; `src/listpack.c:683` guards `entry_size`.
- **Check:** every store through a pointer out-parameter is guarded, or the comment says NULL is not allowed. An unguarded store on a parameter some caller passes NULL for is a bug.
- **Applies when:** a function has secondary outputs that many callers ignore.
- **Don't apply when:** the output is mandatory for correctness (require it and assert); the language returns tuples or structs cheaply.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-API-016: Let a lookup hand back the slot it found (a `dictEntryLink`), and give mutators an optional link parameter, so one hash lookup serves both find and update; document when a held link becomes invalid.

- **Rationale:** a read-modify-write on the keyspace would otherwise hash and probe the key two or three times; the link is reused, and its validity rules are stated where it is produced.
- **Evidence:**
  - `src/dict.c:1290-1312` `dictFindLink`: updates must follow "immediately ... without any intervening operations on given dict", and plain lookups may run a rehash step.
  - `src/db.c:397-403` `lookupKeyWriteWithLink` lists the four outcomes for `link`.
  - `src/db.c:802-812` `setKeyByLink` states when `link` must or may be provided and to re-check with `dbRefreshLink()`.
  - `src/db.c:585-603` `dbRefreshLink` states when a held link becomes invalid (keys added or deleted, rehash completed).
  - `src/db.c:2913-2921` `setExpireByLink` falls back to a lookup only when no link was supplied.
  - `src/t_string.c:590` and `src/t_string.c:604` SETRANGE looks up with a link and adds through `dbAddByLink` on the same link; `src/t_string.c:177-183` SET re-checks after `setKeyByLink` fired notifications.
- **Check:** a hot path doing `find` then `add`/`replace` on the same key with independent lookups, or a cached link used after an operation that can rehash without `dbRefreshLink`.
- **Applies when:** a hash table is on the hot path and callers usually look up before writing.
- **Don't apply when:** entries can move at any time (no stable slot), or lookups are cheap relative to the operation.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-API-017: Let the dispatcher enforce arity from the command table, so handlers index `c->argv` directly and check only what the table cannot express (pairs, optional tails).

- **Rationale:** argument-count checking is written once; handlers stay short and cannot forget it.
- **Evidence:**
  - `src/server.c:4675-4676` `commandCheckArity` tests `cmd->arity` against `argc`; `src/server.c:4832` `processCommand` rejects before any handler runs.
  - `src/commands/llen.json:7` `"arity": 2`; `src/commands/mset.json:7` `"arity": -3`.
  - `src/t_string.c:441-443` `setnxCommand` reads `c->argv[2]` with no count check; `src/t_string.c:752-755` MSET checks only parity with `addReplyErrorArity`.
  - `src/t_list.c:827-829` POP rejects more than one optional argument; `src/t_zset.c:2260-2264` ZADD checks the pairs after the options.
  - `src/pubsub.c:875` PUBLISH (`publish.json` arity 3) uses `argv[1]`, `argv[2]` unchecked.
  - `src/db.c:2302` TYPE and `src/expire.c:886` TTL (arity 2) read `argv[1]` unchecked.
- **Check:** fixed-arity handlers contain no `argc` test; variadic handlers test only parity or the optional part. Violation: a handler re-checking what the table declares, or indexing past the declared minimum without a check.
- **Applies when:** commands are declared in a table with an argument-count field.
- **Don't apply when:** handlers can be reached by paths that bypass the dispatcher.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-API-018: Open a keyed type command with the lookup-then-type-check prelude, `if ((o = lookupKey{Read,Write}OrReply(c,key,<empty reply>)) == NULL || checkType(c,o,OBJ_X)) return;`, where the reply for a missing key is the answer for an empty value of that type.

- **Rationale:** a missing key behaves as an empty collection, and the wrong-type error is uniform across commands.
- **Evidence:**
  - `src/t_string.c:1421-1422` STRLEN with `shared.czero`.
  - `src/t_list.c:615-616` LLEN with `shared.czero`; `src/t_list.c:931-932` LRANGE with `shared.emptyarray`.
  - `src/t_set.c:2467-2468` SCARD; `src/t_hash.c:5601-5602` HLEN; `src/t_zset.c:4824-4825` ZCARD.
  - `src/object.c:914-920` `checkType`: "A NULL is considered an empty key", replies `shared.wrongtypeerr`.
  - Commands that must answer per element skip the `OrReply` form but keep the empty-value meaning, stated at `src/t_set.c:2446-2447` ("Non-existing keys are empty sets") and `src/t_hash.c:5197-5198` (hashes).
  - Search: `checkType(` appears 18-19 times in each of `t_list.c`, `t_set.c`, `t_hash.c`, `t_zset.c` and 11 in `t_string.c`; outside the type files only once in in-scope code (`src/debug.c:1165`).
- **Check:** each keyed type command performs one type check before touching the value; the reply for a missing key equals the reply for an empty value. Violation: an error reply for a missing key on a read, or reading `o->ptr` before `checkType`.
- **Applies when:** a store holds typed values under untyped keys.
- **Don't apply when:** keys are statically typed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-API-019: Parse every numeric command argument through the `get<Type>FromObjectOrReply` family, passing NULL for the default message or a specific message, and use the range and positive variants for bounds.

- **Rationale:** one parser per numeric type gives identical validation and error text everywhere, and the `OrReply` contract leaves the caller only a `return`.
- **Evidence:**
  - `src/object.c:1182`, `1216`, `1267`, `1281`, `1297`, `1310`, `1318` the family (double, long double, long long, long, range, positive, int); `src/object.c:1270-1274` `msg == NULL` selects the default text.
  - `src/t_list.c:1028` RANK via `getRangeLongFromObjectOrReply(..., -LONG_MAX, LONG_MAX, ...)`; `src/t_list.c:1038-1039` COUNT via `getPositiveLongFromObjectOrReply` with "COUNT can't be negative".
  - `src/t_string.c:819-820` MSETEX numkeys with "invalid numkeys value"; `src/t_zset.c:2292` scores via `getDoubleFromObjectOrReply`.
  - `src/db.c:2463` MOVE db index via `getIntFromObjectOrReply`; `src/expire.c:753` EXPIRE time.
  - `src/replication.c:1605` and `1647` REPLCONF options via range variants.
  - `src/timeout.c:162-163` blocking timeouts with a specific message; `src/networking.c:4714` CLIENT option via the range variant; `src/slowlog.c:314`.
  - Search (`rg -c 'FromObjectOrReply\('`): t_string 19, t_list 28, t_set 11, t_hash 8, t_zset 18, db 6, expire 2, replication 16, networking 7, timeout 4. No `strtol`/`atoi` on arguments in the type files; the one parser outside the family is score-range parsing, `src/t_zset.c:724-727`, because of its `(` exclusive prefix.
- **Check:** no `strtol`/`atoi`/`strtod` on `c->argv` in command code unless the syntax needs more than a number. Violation: hand-parsed numeric argument with its own error text.
- **Applies when:** many commands take numeric arguments from untrusted text.
- **Don't apply when:** arguments arrive already typed.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-API-020: Make low-level stream calls all-or-nothing: return non-zero only when the whole buffer was transferred, zero otherwise, never a partial count.

- **Rationale:** serialisers need one test per call instead of short-read loops; retry and chunking live inside the backend.
- **Evidence:**
  - `src/rio.h:39-41` stated: backends "do not tolerate short writes or reads", "zero on error, non zero on complete success".
  - `src/rio.h:123-153` `rioWrite`/`rioRead` loop over chunks and return 1 or 0.
  - `src/rio.c:47`, `src/rio.c:96`, `src/rio.c:156` backend comments: "Returns 1 or 0 for success/failure."
  - `src/rio.c:441-451` the fd backend loops on short `write()` and retries `EINTR` internally.
  - `src/rdb.c:101-105` `rdbWriteRaw` maps the result to `-1` or the full length.
- **Check:** read/write wrappers loop to completion or fail; callers inspecting a partial byte count from the abstraction are violations.
- **Applies when:** the format is valid only if complete (snapshots, logs, framed messages).
- **Don't apply when:** the consumer can progress on partial data (streaming parsers, non-blocking event loops); use the raw count there.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## ERR: Error handling

### REDIS-ERR-001: In a function that holds resources or has closing bookkeeping, leave every failure through a forward `goto` to cleanup labels at the end, named for the failure (`err`, `werr`, `loaderr`, `eoferr`, `cleanup`, `oom`, `write_error`) and stacked so a later failure falls through into the earlier, more general label.

- **Rationale:** every exit releases the same resources, resets out-parameters and fires the same
  notifications in one place, in reverse order of acquisition; adding a resource means editing one
  block, not every early return.
- **Evidence:**
  - `src/ae.c:53-57`, `src/ae.c:67`, `src/ae.c:74-80`: `aeCreateEventLoop` jumps to `err:`, which frees whatever was allocated.
  - `src/anet.c:444-451`: `error:` closes the socket, then falls into `end:`, which frees `servinfo`.
  - `src/config.c:1083`, `:1095`, `:1120`, `:1129-1150`: `configSetCommand` goes to `err:` (reply) falling into `end:` (frees all arrays); success jumps straight to `end`.
  - `src/sds.c:927`, `:933`, `:941`, `:946-953`: `sdssplitlen` goes to `cleanup:`, frees the tokens, zeroes `*count`, returns NULL.
  - `src/rax.c:689`, `:695`, `:711-713`: `raxNewBranch` goes to `oom:` and frees the leaf.
  - `src/t_zset.c:2292-2293`, `:2350-2356`: ZADD goes to `cleanup:`, frees `scores` and fires notifications.
  - `src/t_string.c:1444`, `:1635-1638`: LCS releases both decoded objects at `cleanup:`.
  - `src/t_hash.c:2466-2470`: `hashTypeSet` frees strings it took ownership of at `cleanup:`.
  - `src/evict.c:556-564`, `:783`, `:789`, `:823`: `performEvictions` exits via `cant_free:` falling into `update_metrics:`.
  - `src/rdb.c:2142-2145`: `werr2:` resets the iterator, then falls into `werr:`.
  - `src/rdb.c:2283-2289`: `werr:` logs, closes, unlinks the temp file and restores `errno`.
  - `src/aof.c:611-618`: `cleanup:` closes the fd, unlinks the temp file on failure, frees four strings.
  - `src/replication.c:3543-3566`: `no_response_error:` falls into `error:`; `write_error:` frees the message, then `goto error`.
- **Check:** in a function with two or more acquisitions or failure exits, all failures reach one
  tail block and out-parameters are reset there. Violations: an early `return` after the first
  acquisition, the same free sequence copied before several returns, or a backward `goto`.
- **Applies when:** C, or any language without destructors, `defer` or `finally`.
- **Don't apply when:** the language has RAII, `defer`, `with` or `try/finally`; use those.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### REDIS-ERR-002: Make startup failures and broken durability promises fatal: log the reason at `LL_WARNING` and `exit(1)` at once; report states that should be impossible with `serverPanic`.

- **Rationale:** a server that cannot create its event loop, threads or pipes must not run half
  initialised; under `appendfsync always` the reply is already queued, so a failed write or fsync
  cannot be undone; an impossible job type or poll error is a bug, and the panic yields a crash report
  with file and line.
- **Evidence:**
  - `src/server.c:3162-3165` (locale), `src/server.c:3174-3180` (event loop): logged `exit(1)` at startup.
  - `src/bio.c:149-153` (pipe), `src/bio.c:171-176` (threads): logged `exit(1)`.
  - `src/iothread.c:1021-1025`, `:1051-1056`, `:1066-1069`: IO thread setup failures are "Fatal" plus `exit(1)`.
  - `src/aof.c:1592-1599`: stated: "We can't recover when the fsync policy is ALWAYS ... we must exit."
  - `src/aof.c:1647-1654`: fsync failure under `always` exits.
  - `src/aof.c:276-281`, `src/aof.c:388-400`: AOF manifest unreadable or unparsable is a framed FATAL log, then `exit(1)`.
  - `src/rdb.c:5054-5060`: RDB with more databases than configured exits; `src/rdb.c:97-98` exits after a disk-load read failure.
  - `src/childinfo.c:94-97`: a fork child that cannot report to its parent exits.
  - Impossible states: `src/bio.c:156-159`, `src/bio.c:222-223`, `src/bio.c:361-362`, `src/server.c:1499-1501` (unknown child type), `src/ae_epoll.c:110-111` (library `panic` on non-`EINTR` `epoll_wait` failure).
- **Check:** initialisation failures and failures that leave disk state behind what was
  acknowledged end the process with a logged reason; failed internal registrations and `default`
  branches over closed sets panic. Violations: a startup error logged and ignored; a panic or exit for
  a condition one client caused (that is an error reply, REDIS-ERR-006).
- **Applies when:** long-running services where a half-initialised or silently non-durable process is
  worse than none.
- **Don't apply when:** library code inside someone else's process, or a failure that affects one
  request or can be retried; return the error instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-003: Retry system calls that fail with `EINTR`, and treat `EINTR` from the poller as an ordinary empty wake-up.

- **Rationale:** signal handlers (the watchdog `SIGALRM`, shutdown, child signals) interrupt
  blocking calls; an interrupted call is not a failure.
- **Evidence:**
  - `src/anet.c:97-99`, `src/anet.c:106-108`: `fcntl` in `do { } while (r == -1 && errno == EINTR)`; `src/anet.c:57-59` states why `F_GETFL`/`F_SETFL` need no loop.
  - `src/anet.c:612-619`: `accept4`/`accept` retried on `EINTR`.
  - `src/monotonic.c:94-100`: `nanosleep` retried with the remaining time, stated.
  - `src/ae_epoll.c:110`: only a non-`EINTR` failure panics.
  - `src/socket.c:143-144`, `src/connection.h:278-280`: `EINTR` does not move the connection to the error state, and `connLastErrorRetryable` reports it.
  - `src/util.c:1250-1251`, `src/util.c:1258-1259`: file copy retries `read` and `write`.
  - `src/aof.c:571-572`, `src/aof.c:1392-1393`: manifest and AOF writes retry.
  - `src/rio.c:443-444`: the fd rio backend retries `write`.
  - `src/config.c:1988-1989`: config rewrite retries `write` ("FD is blocking, no other retryable errors").
- **Check:** each slow syscall loop tests `errno == EINTR` and continues, or a comment says why the
  call cannot be interrupted. Violation: an `EINTR` treated as an I/O error.
- **Applies when:** POSIX code in a process that installs signal handlers without `SA_RESTART`
  everywhere.
- **Don't apply when:** the runtime restarts interrupted calls itself.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-ERR-004: Record a connection's failure in the connection object (`last_errno` and a move to `CONN_STATE_ERROR`/`CONN_STATE_CLOSED`) and have callers query `connGetState()`/`connGetLastError()` rather than `errno`.

- **Rationale:** behind the connection abstraction the syscall `errno` may not describe the logical
  connection (TLS), and later calls overwrite it; the object keeps the cause until asked.
- **Evidence:**
  - `src/connection.h:191-192`, `:203-204`, `:215-216`: stated: "The caller should NOT rely on errno ... use connGetState()".
  - `src/connection.h:254-259`: `connGetLastError`; `src/connection.h:278-280`: `connLastErrorRetryable`.
  - `src/socket.c:88-91`, `:165-177`, `:256-259`, `:327`: the socket backend stores `last_errno` and changes state.
  - `src/networking.c:4158-4165`: after `connRead` fails, the client read path tests `connGetState(conn) == CONN_STATE_CONNECTED`, not `errno`.
  - `src/iothread.c:967`: the IO thread tests `connGetState`.
  - `src/replication.c:1867-1869`, `:2434-2439`, `:4156`: replication tests the state and logs `connGetLastError(conn)`.
- **Check:** after a `conn*` call, code reads `connGetState`/`connGetLastError`, never `errno`.
  Violation: `if (errno == EAGAIN)` after `connRead`/`connWrite`. Raw fds such as the RDB pipe
  (`src/replication.c:1942-1943`) are outside the abstraction and may test `errno`.
- **Applies when:** one I/O abstraction wraps several transports.
- **Don't apply when:** callers only ever use raw sockets.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-005: Make a change all-or-nothing: validate every argument and key type before the first mutation; when several items must be applied, snapshot the old values and restore all of them on any failure; change shared descriptive state by copying, changing and persisting the copy, then swapping the pointer.

- **Rationale:** a client never sees a half-applied command, replication never propagates one, CONFIG
  SET cannot leave the server half reconfigured, and the in-memory AOF manifest always matches the one
  on disk.
- **Evidence:**
  - `src/t_zset.c:2287-2294`: stated: "we need to emit any syntax error before executing additions ... the command should either execute fully or nothing at all"; all scores are parsed first.
  - `src/t_list.c:1680-1682`: "Validate the destination type before mutating anything."
  - `src/t_set.c:2317-2320`: SMOVE checks both keys' types before removing.
  - `src/t_string.c:92-94`: SET validates the expire before the key lookup; `src/t_string.c:1114-1145` INCREX resolves and checks both bounds before touching the key.
  - `src/config.c:1085-1099`: back up old values, set all, on failure `restoreBackupConfig`; `src/config.c:1117-1121` restore all if any apply fails; `src/config.c:976-999` the restore re-sets and re-applies.
  - `src/server.c:2973-2975`: "Rollback successful listens before exiting" in `listenToPort`.
  - `src/config.c:3549-3553`, `:3562-3565`: `applyBind` closes the TLS listener when the TCP bind fails and vice versa.
  - `src/aof.c:403-409`: stated: deep copy the manifest, modify it, "atomically make the `server.aof_manifest` point to this temporary"; `src/aof.c:410-435` `aofManifestDup` and `aofManifestFreeAndUpdate`.
  - `src/aof.c:4032`, `:4048`, `:4097-4099`, `:4113`: the rewrite-done handler duplicates, frees the copy on each failure, and swaps only after `persistAofManifest` succeeds (same at `src/aof.c:1089`, `:1103`, `:1129`, `:1135`).
- **Check:** in each write handler, every error reply precedes the first `dbAdd`/`setKey`/`*TypeAdd`/
  `*TypeDelete`; a loop applying several items either validates all first or rolls back; state mirrored
  on disk is not mutated before the disk write succeeds. Violation: a parse error reachable after a
  mutation, or a loop that returns on the first failure leaving earlier items applied.
- **Applies when:** commands are meant to be atomic and replicated, or one request changes several
  settings or resources.
- **Don't apply when:** partial application is explicit and documented; for large structures with
  small changes use a journal instead of a full copy.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-006: Fail a command by queuing exactly one error reply and returning from the `void` handler, using the shared error objects (`shared.syntaxerr`, `shared.wrongtypeerr`, `shared.nokeyerr`, `shared.outofrangeerr`) for common cases and `addReplyError*` only for specific text.

- **Rationale:** command procs are `typedef void redisCommandProc(client *c)`; the reply is the only
  result. Guard clauses keep the happy path flat and make it obvious each path replies once; shared
  errors cost no allocation and read the same everywhere.
- **Evidence:**
  - `src/server.h:3120`: `typedef void redisCommandProc(client *c);`.
  - `src/server.c:2287-2293`: the shared error objects are built once at startup.
  - `src/multi.c:92-95`, `:102-105`, `:134-137`, `:517-520`: guard, `addReplyError`, `return`.
  - `src/pubsub.c:793-803`, `src/pubsub.c:979-984`: same shape.
  - `src/object.c:914-919`: `checkType` replies `shared.wrongtypeerr` and returns 1, so handlers write `if (checkType(...)) return;`.
  - `src/t_list.c:562`, `src/t_string.c:419`, `src/t_zset.c:2261-2263`: `shared.syntaxerr`; `src/t_list.c:652` `shared.nokeyerr` as the missing-key reply; `src/t_list.c:674` `shared.outofrangeerr`.
  - `src/db.c:1304`: FLUSHALL option parsing replies `shared.syntaxerr`.
  - `src/timeout.c:167-170`, `:173-176`: a helper replies, then returns `C_ERR` so the caller just returns.
  - Search (`rg -c 'shared\.syntaxerr' src/`): t_zset 13, networking 10, t_list 8, db 6, t_set 5, t_string 3, server 3, replication 2, object 2.
- **Check:** every path through a command proc emits exactly one top-level reply; helpers that may
  fail reply themselves and return `C_ERR`. Violations: a path with no reply, a second reply after an
  error, or a literal "ERR syntax error" where the shared object exists.
- **Applies when:** a request/response server where each request must get exactly one answer and a
  few errors are very frequent.
- **Don't apply when:** handlers return results to a framework that serialises errors itself.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-ERR-007: Pass error text to the reply layer without a trailing CRLF, starting with `-CODE` when a code other than `ERR` is meant; let the reply layer add `-ERR `, strip and map line breaks, and count the error by its code.

- **Rationale:** one choke point keeps errors protocol-safe (an embedded newline would corrupt the
  stream) and feeds per-code error statistics.
- **Evidence:**
  - `src/networking.c:691-706`: stated: "If the error code is already passed in the string 's' ... otherwise the string "-ERR " ... is automatically added. Note that 's' must NOT end with \r\n."
  - `src/networking.c:884-888`: formatted errors are trimmed and inner `\r\n` mapped to spaces.
  - `src/networking.c:724-741`: `afterErrorReply` increments `stat_total_error_replies` and the per-code counter taken from the text up to the first space.
  - Callers with codes: `src/multi.c:119` `-EXECABORT`, `src/multi.c:227-231` `-NOPERM`, `src/blocked.c:318-320` `-UNBLOCKED`, `src/networking.c:5124` `-NOPROTO`, `src/db.c:2350` `-BUSY`, `src/replication.c:1264` `-NOMASTERLINK`; plain text at `src/multi.c:93`.
- **Check:** strings passed to `addReplyError*` have no CRLF and any code is an uppercase word after
  `-`; nothing writes `-ERR` bytes through `addReplyProto`. The shared error objects
  (`src/server.c:2287-2293`) are complete protocol lines with CRLF and go through
  `addReplyErrorObject`, which is the one sanctioned exception.
- **Applies when:** a text protocol carries error lines that clients parse by prefix.
- **Don't apply when:** errors travel as structured objects.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-008: When a client must be closed from a context that cannot free it safely, mark it with `freeClientAsync` (`CLIENT_CLOSE_ASAP`) and let the event loop free it in `beforeSleep`; call `freeClient` only where nothing up the stack still holds it.

- **Rationale:** reply-buffer helpers, IO handlers and loops over the client or replica lists run
  while callers still use the client; deferring the free to a known safe point prevents
  use-after-free.
- **Evidence:**
  - `src/networking.c:2501-2526`: stated: "we are in a context where calling freeClient() is not possible"; the client is queued on `server.clients_to_close`.
  - `src/networking.c:2574-2591`: `freeClientsInAsyncFreeQueue` skips protected clients; `src/server.c:2166-2167` runs it in `beforeSleep`.
  - `src/networking.c:5636-5641`: output-limit close is async "because this function is called from contexts where the client can't be freed safely", sync only from cron.
  - `src/networking.c:4158-4170`: read errors use `freeClientAsync`.
  - `src/networking.c:2306-2311`: `freeClient` on a protected client falls back to async.
  - `src/iothread.c:174-181`: "schedule an async close to avoid freeing the client under an active iterator".
  - `src/replication.c:2042`, `:2056-2057`: inside the loop over `server.slaves`, a failed replica is closed with `freeClientAsync`.
- **Check:** below a request handler, inside a reply helper, or inside an iteration over clients,
  termination uses the async path. Violation: a direct `freeClient` from a buffer-append helper or a
  loop over the client list.
- **Applies when:** objects can be destroyed by events raised while they are on the call stack.
- **Don't apply when:** ownership guarantees no other frame references the object.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-009: Let the protocol parser only record a numeric read-error code on the pending command; one handler turns each code into the client error reply, the log line and the close-after-reply flag.

- **Rationale:** parsing can run on an IO thread that must not reply or log about shared state; one
  switch keeps wording, log level and the close decision consistent per error.
- **Evidence:**
  - `src/networking.c:3282`, `:3296`, `:3303`, `:3332`: `processInlineBuffer` sets `pcmd->read_error` and returns.
  - `src/networking.c:3457-3461`, `:3540-3544`: `processMultibulkBuffer` sets the code and jumps to `readerr`.
  - `src/networking.c:3771-3838`: `handleClientReadError` maps every code to an error reply plus `setProtocolError`, panicking on unknown codes; `src/networking.c:3405-3413` `setProtocolError` logs (level by client kind) and sets `CLIENT_CLOSE_AFTER_REPLY|CLIENT_PROTOCOL_ERROR`.
  - `src/iothread.c:671-673`: for clients coming back from IO threads, the main thread handles the error "since we want to print logs about client information before freeing".
- **Check:** no reply or log call inside the parser functions; every `CLIENT_READ_*` code has a case
  in the handler. Violation: parser code calling the reply API directly.
- **Applies when:** parsing and responding happen in different threads or layers.
- **Don't apply when:** a single-threaded parser can raise errors straight to one top-level catch.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### REDIS-ERR-010: Treat allocation failure as fatal by default: call the aborting allocator and never check its result; use a `try` allocator only where the size comes from a client or file or where there is a real fallback, and turn its failure into an error reply or load error.

- **Rationale:** checking every allocation in a server that cannot run usefully without memory adds
  untested branches; one handler logs and aborts instead. Only allocations an attacker or corrupt file
  can make huge, and the few places that can degrade, are guarded.
- **Evidence:**
  - `src/zmalloc.c:228-235`: default OOM handler prints and `abort()`s; `src/zmalloc.c:283-288` and `:544-548` `zmalloc`/`zrealloc` call it on NULL.
  - `src/intset.c:99`, `src/dict.c:633`, `src/quicklist.c:184`: `zmalloc` results used without a NULL check.
  - `src/dict.c:691-697`: resize uses `ztrycalloc` only when the caller passed `malloc_failed`.
  - `src/object.c:356-369`: `tryCreateRawStringObject`/`tryCreateStringObject` "can return NULL if allocation fails".
  - `src/t_string.c:1495-1509`: LCS checks overflow and `proto_max_bulk_len`, then `ztrymalloc`, replying "Insufficient memory" on failure.
  - `src/t_set.c:575-594`: `setTypeConvertAndExpand(..., panic)`: panic=1 always succeeds, panic=0 returns `C_ERR`.
  - `src/rdb.c:415-418`, `:422-432`: LZF buffers sized from the file use try allocators, failure logged and `goto err`.
  - `src/rdb.c:564-568`, `:577-588`: string lengths read from the file use `tryCreateStringObject`/`ztrymalloc_usable`/`sdstrynewlen`.
  - `src/rdb.c:3117-3121`: `dictTryExpand` failure reported as corruption ("OOM in dictTryExpand").
  - Exceptions by heritage: the originally standalone libraries still check NULL (`src/adlist.c:26-27`, `src/sds.c:119`), and rax reports OOM by returning 0 with `errno = ENOMEM` (`src/rax.c:843-844`, `:892-894`).
- **Check:** in server code a NULL check after `zmalloc` is dead code and a NULL check after `ztry*`
  is mandatory; any allocation sized by decoded input or a client argument uses a try variant with a
  failure branch. Violations: `zmalloc(len_from_file)`, an unchecked `ztry*`, or recovery paths built
  around `zmalloc`.
- **Applies when:** a long-running process for which partial operation under OOM is worse than a
  clean crash and restart, but whose inputs are untrusted.
- **Don't apply when:** library code for unknown hosts, or programs that must degrade gracefully
  under every allocation failure.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-ERR-011: Latch errors: the first failure sets a sticky flag, later operations test it and fail fast or stop, and the flag is cleared only by one explicit path.

- **Rationale:** long chains of reads/writes can be issued without testing each step; a return value
  that is also a legal value can be disambiguated afterwards; writes stop until an operator-visible
  error is fixed; a client in protocol error stops producing output.
- **Evidence:**
  - `src/rio.h:123-131`: `rioWrite` returns 0 at once if `RIO_FLAG_WRITE_ERROR` is set, and sets it on failure.
  - `src/rio.h:163-183`: `rioAbort`, `rioGetReadError` ("any past operation ... since the last call to rioClearError()"), `rioClearErrors`.
  - `src/rdb.c:126-130`, `src/rdb.c:155-157`: stated: `-1`/`INT64_MAX` may be valid, so callers check `rioGetReadError()`; used at `src/rdb.c:3207-3210` and `src/rdb.c:5024`.
  - `src/rio.c:550-553`, `:570`: the multi-connection backend latches a per-target `failed` flag and skips that target afterwards.
  - `src/aof.c:1601-1604`: a failed AOF write sets `aof_last_write_status = C_ERR` "to stop accepting writes as long as the error condition is not cleared"; `src/aof.c:1616-1622` clears it only after a successful write.
  - `src/server.c:5561-5581`: `writeCommandsDeniedByDiskError` is the gate that observes the latched RDB/AOF status before every write command.
  - `src/networking.c:3413`: a protocol error sets `CLIENT_CLOSE_AFTER_REPLY`; `src/networking.c:544` (no more reply appends) and `src/networking.c:3892-3897` (no more commands processed) observe it.
- **Check:** after a failure, does the component retry silently, or enter an error state that later
  calls observe? Look for a flag set on failure, tested at entry, and a single clear path.
- **Applies when:** many sequential I/O steps form one logical operation, or writes must stop until
  an error is fixed.
- **Don't apply when:** each operation is independent and its error is handled immediately.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-012: Report corrupt or short input through one variadic reporter, reached by macros that add `__LINE__`, which decides from context whether to return, run the checker, or exit.

- **Rationale:** loaders call one macro and return; the policy (RESTORE returns an error, disk load
  runs `redis-check-rdb` and exits, diskless short read resumes) lives in one place, and logs show the
  exact source line.
- **Evidence:**
  - `src/rdb.c:39-42`: `rdbReportCorruptRDB(...)` and `rdbReportReadError(...)` wrap `rdbReportError(corruption, __LINE__, ...)`.
  - `src/rdb.c:57-98`: the context switch: RESTORE (log at VERBOSE and return), check mode, file on disk (run checker), diskless corrupt, diskless short read (resume), otherwise exit.
  - `src/rdb.c:250-252`: caller returns after the report with "Never reached." (the report may exit).
  - `src/rdb.c:439`, `:3146`, `:3767`: typical corruption reports.
  - Search: 141 calls of the two macros in `rdb.c`.
- **Check:** in a decoder, every rejection goes through the one reporter. Scattered `exit()`,
  `abort()` or bare log calls in parse code are violations.
- **Applies when:** the same decoder runs in contexts with different failure policies (startup, user
  command, network sync, offline checker).
- **Don't apply when:** there is a single context and the caller can handle errors directly.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-013: Replace a persistent file only by writing a temp file, flushing and fsyncing it, renaming it over the target, then fsyncing the directory; on any failure unlink the temp file.

- **Rationale:** a crash at any point leaves either the old or the new file, never a partial one, and
  the rename itself is durable. Pid-named RDB temp files let the parent rebuild the name and remove a
  dead child's file.
- **Evidence:**
  - `src/util.c:1281-1288`: stated: the five steps (temp file on the same fs, write, fsync, rename, fsync directory); `src/util.c:1289-1325` `fsyncFileDir`.
  - `src/rdb.c:2314`: temp name `temp-%d.rdb`; `src/rdb.c:2273-2279` fflush, fsync, fclose; `src/rdb.c:2321-2342` rename, then `fsyncFileDir`; `src/rdb.c:2283-2289` and `:2333` unlink on failure.
  - `src/rdb.c:2392-2400`: the temp name rebuilt from the child pid for removal.
  - `src/aof.c:558-605`: manifest: write loop, `redis_fsync`, `rename`, `fsyncFileDir`; `src/aof.c:613` unlinks the temp file on failure.
  - `src/aof.c:3291-3308`: AOF rewrite file: fflush, fsync, fclose, rename, unlink on failure.
  - `src/replication.c:2697-2728`: replica: fsync the temp DB, rename over `rdb_filename`, fsync the directory.
  - `src/config.c:1975-2013`: CONFIG REWRITE: `mkostemp`, write, fsync, rename, `fsyncFileDir`, unlink on failure.
- **Check:** every write of a durable file goes through temp + fsync + rename + directory fsync.
  Writing the target in place, renaming before fsync, or skipping the directory sync is a violation.
- **Applies when:** files must survive crashes or power loss in a consistent state.
- **Don't apply when:** the file is a rebuildable cache, or append-only with its own tail recovery
  (the incremental AOF).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-014: Save `errno` before any call that could change it (logging, `close`, `getcwd`, cleanup) and restore it before returning; translate backend codes into meaningful ones (`EWOULDBLOCK` from a send timeout becomes `ETIMEDOUT`).

- **Rationale:** callers test or print `errno` after a failed call; cleanup code must not change it,
  and a timeout should read as a timeout.
- **Evidence:**
  - `src/rdb.c:2247-2256`: `saved_errno` around `strerror`/`getcwd`/`serverLog`.
  - `src/rdb.c:2284-2288`: same around `fclose`/`unlink`; `src/rdb.c:2297-2300` around `stopSaving(0)`.
  - `src/replication.c:274-276`: `old_errno` around `close()`, "This would overwrite our errno. So we saved it."
  - `src/config.c:2010-2013`: `old_errno` around `close`/`unlink` in the config rewrite.
  - `src/util.c:1318-1322`: `save_errno` around `close(dir_fd)` in `fsyncFileDir`.
  - `src/rio.c:337`, `src/rio.c:449`, `src/rio.c:567-568`: `EWOULDBLOCK` turned into `ETIMEDOUT`.
  - `src/rdb.c:2203-2204`, `:2231-2233`: `errno` handed up through the `error` out-parameter, set only once.
- **Check:** in error paths, any libc call between the failing call and the return is bracketed by a
  save/restore of `errno`.
- **Applies when:** functions signal failure through `errno` or report `strerror(errno)` higher up.
- **Don't apply when:** errors are carried in return values or exceptions.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### REDIS-ERR-015: Keep repeated error logs in check with a time-based rate limit or a count cap, and pass user data through the redaction helper (`redactLogCstr`, or a `hide_user_data_from_log` test) before logging it.

- **Rationale:** a full disk or a file with many bad keys must not flood the log, and logs must not
  leak key names or arguments when the operator has asked to hide user data.
- **Evidence:**
  - `src/aof.c:1454`: `AOF_WRITE_LOG_ERROR_RATE 30`; `src/aof.c:1551-1558` log at most once per period.
  - `src/server.c:4997-5002`: a replica that cannot write to disk logs at most once per 10 s.
  - `src/slowlog.c:161-170`: off-CPU warnings "at most one line per second", with a suppressed count.
  - `src/rdb.c:5276-5278`: at most 10 empty-key notices, key passed through `redactLogCstr`.
  - `src/server.h:5189-5190`: `redactLogCstr` returns `"*redacted*"` when `hide_user_data_from_log` is on.
  - `src/db.c:2991`: deleted-key debug log uses `redactLogCstr`.
  - `src/networking.c:3389-3390`: protocol-error query-buffer sample is redacted.
  - `src/replication.c:776-778`: backlog dump skipped when `hide_user_data_from_log` is on.
  - `src/debug.c:1509-1524`: assertion client dump redacts arguments other than command tokens.
- **Check:** logging inside loops or on retried failures is rate- or count-limited; user-supplied
  strings in logs go through the redaction helper.
- **Applies when:** errors can repeat at high frequency or logs may hold sensitive data.
- **Don't apply when:** the event is one-off and fatal.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-ERR-016: Route every fatal error (failed assertion, panic, out-of-memory, fatal signal) through one bug report that has fixed START/END markers, stack traces, INFO, the current client, config and a quick memory test, and that then dies so a core dump is produced; make the handler survive its own failure.

- **Rationale:** a crash in production is often the only evidence of a bug. The fixed markers let
  tooling and the test harness cut the report out of a log. The handler calls code that is not
  async-signal-safe on a process that may be corrupt, so it detects re-entry and bounds its own run
  time.
- **Evidence:**
  - `src/debug.c:1625-1642`: `bugReportStart` writes the START marker once under a mutex; stated: "Signals, asserts and panics all start here."
  - `src/debug.c:2911-2930`: `printCrashReport` logs INFO, current and executing client, debug config, and runs `doFastMemoryTest`.
  - `src/debug.c:2932-2964`: `bugReportEnd` writes the END marker, then `abort()` (or `_exit(1)` under `use_exit_on_panic`), or re-raises the signal with `SIG_DFL`.
  - `src/debug.c:2864-2897`: the same handler for SEGV, BUS, FPE, ILL and ABRT; `src/debug.c:2869-2876` error-checking and recursive mutexes.
  - `src/debug.c:1479-1491`, `:1598-1621`: `_serverAssert` and `_serverPanic` both start the report; a nested one is labelled "RECURSIVE" and skips the full dump.
  - `src/debug.c:2788-2794`: `EDEADLK` on the handler lock switches to a "reduced version of recursive crash report".
  - `src/debug.c:66-70`, `:77-105`: a crash watchdog aborts if the report exceeds its timeout (30 s).
  - `src/server.c:8255-8260`, `:8540`: the OOM handler installed into zmalloc calls `serverPanic`; `src/zmalloc.c:685-687` the hook that lets the library defer to it.
  - `src/redisassert.h:23-24`: library `assert`/`panic` call the same `_serverAssert`/`_serverPanic`.
  - `tests/test_helper.tcl:616`, `tests/support/util.tcl:68`: the test harness finds crashes by the START marker.
- **Check:** list the fatal paths (assert, panic, OOM handler, signal handlers); all reach one report
  routine with fixed markers, include thread stacks and client context, end by dying, detect
  re-entry, and have a time bound. Violations: a fatal path that prints its own ad hoc message and
  exits, or a handler that can recurse or hang.
- **Applies when:** a long-running server whose operators send logs back with bug reports.
- **Don't apply when:** short-lived programs run under a debugger or the platform's crash reporter.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## MEM: Memory and ownership

### REDIS-MEM-001: Allocate and free only through the zmalloc family; give each standalone library its own allocator macros in a small `*alloc.h`/`*_malloc.h` header mapped onto zmalloc; raw `malloc` is confined to code that runs before or outside the wrapper.

- **Rationale:** zmalloc tracks used memory for `maxmemory`, eviction and INFO and routes everything
  to one allocator (jemalloc); a stray `malloc` escapes accounting and may be freed by the wrong
  allocator. The per-library macro layer lets sds, listpack and rax be lifted out with another
  allocator.
- **Evidence:**
  - `src/server.h:5147-5152`: `calloc`, `free`, `malloc`, `realloc` are redeclared `__attribute__ ((deprecated))` for every file that includes the server header.
  - `src/ae.c:53-56`, `src/socket.c:132`: event loop and connections use `zmalloc`/`zfree`.
  - `src/sdsalloc.h:14-35`: stated: "This file is used in order to change the SDS allocator at compile time"; `s_malloc` is `zmalloc`.
  - `src/listpack_malloc.h:22-28`: `lp_malloc` is `zmalloc_usable`; `src/rax_malloc.h:20-27`: `rax_malloc` is `zmalloc`; `src/rax.c:19-23` lets the build override the header.
  - `src/sds.c:1224-1231`: exported `sds_malloc`/`sds_free` for programs that use another allocator.
  - `src/zmalloc.c:28-33`: `zlibc_free` exists to free memory libc itself returned (e.g. `backtrace_symbols`).
  - Search (in-scope `src/*.c`/`*.h`, `rg '(^|[^_a-z])(malloc|calloc|realloc)\('`): raw calls only in `zmalloc.c` itself, `src/setproctitle.c:94`, `:119` (environment copy at process start) and `src/memtest.c:320` (memory test).
- **Check:** `rg '\b(malloc|calloc|realloc|free)\('` finds only allocator internals and documented
  exceptions; deprecation warnings fire on any new raw call in server code. Violation: a plain `malloc`
  in ordinary code, or a library calling libc directly instead of its macro header.
- **Applies when:** the program accounts for its own memory or may swap allocators.
- **Don't apply when:** memory is handed to or received from a library that frees with its own
  allocator; use that library's functions (or `zlibc_free`).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-MEM-002: Never free an object that a running callback may still use: mark it (deleted id, `CONN_FLAG_CLOSE_SCHEDULED`, `CLIENT_PROTECTED`/close-ASAP queue), hold a reference across the callback, and free it only after the callback returns.

- **Rationale:** event handlers routinely close or delete the very object that dispatched them;
  freeing at once would leave the dispatcher with a dangling pointer.
- **Evidence:**
  - `src/ae.c:243-254`: `aeDeleteTimeEvent` only sets `AE_DELETED_EVENT_ID`; `src/ae.c:297-320` frees marked events later, skipping those with a `refcount`; `src/ae.c:335-338` increments `refcount` around `timeProc`; `src/ae.h:68-69` documents it.
  - `src/socket.c:124-130`: `connSocketClose` only sets `CONN_FLAG_CLOSE_SCHEDULED` while `connHasRefs(conn)`; `src/socket.c:188-190` holds a ref around the accept handler; `src/connection.h:142-144` states the contract.
  - `src/networking.c:3236-3249`: `protectClient`: "if the client is freed in a different code path, it is not really released, but only marked for later release"; `src/networking.c:2306-2311` and `:2583` honour it.
  - `src/debug.c:827-829`, `:841-846`: DEBUG RELOAD/LOADAOF protect the calling client while loading processes events.
- **Check:** every destroy function reachable from a callback defers when the object is in use.
  Violation: `free(obj)` inside a handler while the dispatcher still holds `obj`.
- **Applies when:** callbacks can destroy their own source object.
- **Don't apply when:** lifetime is managed by a garbage collector or reference-counted smart
  pointers.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-MEM-003: Share values by reference count: every structure that stores an `robj` holds its own reference (`incrRefCount` on store, `decrRefCount` on removal), and a temporary reference brackets any unlink of an object that may be the same one the table holds.

- **Rationale:** argv objects become stored values without copying and shared `robj`s live in several
  indexes at once (db table, client set, ready list, propagation queue); each owner holds its own
  reference, so removal order never frees a live object.
- **Evidence:**
  - `src/object.c:636-697`: `incrRefCount`/`decrRefCount`; shared objects are immutable, static ones panic on retain, an illegal decrement panics.
  - `src/t_string.c:185-188`: stated: the client still holds `c->argv[i]`, so "increment the refcount from 1 to 2 to ensure both DB and client have valid references".
  - `src/t_string.c:566-567` (GETSET), `:798-799` (MSET), `:1387-1388` (APPEND): `setKey`/`dbAddByLink` then `incrRefCount(c->argv[i])`.
  - `src/t_list.c:1255-1256`: "listTypePop returns an object with its refcount incremented", released after use.
  - `src/blocked.c:416`, `:425`: two increments for the client-side and db-side dict entries; `src/blocked.c:540`, `:551` for ready_keys and the list.
  - `src/multi.c:345`, `:353`: for the db dict and the watched key.
  - `src/pubsub.c:520-521`: "channel may be just a pointer to the same object we have in the hash tables. Protect it...", released at `src/pubsub.c:552`; `src/pubsub.c:628`, `:650` for patterns.
  - `src/db.c:933-935`: retain `kv` before a call that may free it; `src/db.c:3062-3063` propagation takes references to its argv.
  - `src/server.c:3916-3921`: `alsoPropagate` copies argv and takes a reference per element.
- **Check:** count stores of an object into containers against increments; every removal decrements;
  unlink-then-use of a possibly shared key is bracketed by incr/decr. Violation: storing one `robj` in
  two structures with one reference.
- **Applies when:** manual reference counting with objects shared among indexes and requests.
- **Don't apply when:** the language manages object lifetime, or the store always copies.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-MEM-004: Account memory by the allocator's usable size (from the `_usable` calls) into running per-structure and per-client counters updated at every add and remove, and assert they return to their base value on free.

- **Rationale:** memory is reported and used for eviction on every cron tick; incremental counters
  avoid walking structures, usable sizes keep figures exact under jemalloc size classes, and the
  teardown checks catch accounting drift.
- **Evidence:**
  - `src/quicklist.c:184-185`: `node_usable` added to `alloc_size`; `src/quicklist.c:224-225` subtracted via `zfree_usable`; `src/quicklist.c:230` `debugAssert` that the total equals the header block on release.
  - `src/rax.c:168-174`, `:187-191`, `:228-237`: `*rax->alloc_size` adjusted by usable sizes on allocate, free and realloc.
  - `src/sds.c:116-121`: sds allocates with `s_malloc_usable` and sizes its header from the usable size.
  - `src/zmalloc.h:148-165`: stated: after `zmalloc_usable_size()` call `extend_to_usable()`; pointers from the `_usable` family need no extra step.
  - `src/multi.c:356`, `:383`: `watched_keys_mem` add/subtract; `src/pubsub.c:504`, `:526`: `pubsub_names_mem`; `src/multi.c:62-68` moves `argv_len_sum` between counters with a note.
  - `src/networking.c:2390`, `:2395`: `debugServerAssert(c->watched_keys_mem == 0)`, `(c->pubsub_names_mem == 0)`; `src/networking.c:2493`: `serverAssert(c->all_argv_len_sum == 0)`.
  - `src/db.c:140-152`: per-slot `alloc_size` updated incrementally, with `debugServerAssert` against underflow.
- **Check:** each counter field has matching updates at every insert/delete and a check at teardown;
  sizes come from `_usable` calls, not requested sizes; writes into slack after
  `zmalloc_usable_size` are preceded by `extend_to_usable`. Violations: a counter only ever
  increased, requested sizes added to a total, or no teardown check.
- **Applies when:** memory accounting has consumers and the allocator rounds sizes.
- **Don't apply when:** no one consumes the numbers, or a periodic recount is cheap.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### REDIS-MEM-005: Allocate optional structures on first use, and free a shared index entry (or a whole sub-table) when its last user leaves.

- **Rationale:** most clients never use transactions, tracking or pub/sub, and most cluster slots or
  dicts may be empty; lazy creation and last-user cleanup keep idle cost near zero and stop unbounded
  growth of empty entries.
- **Evidence:**
  - `src/multi.c:42-47`: transaction queue created on the first queued command; `src/tracking.c:152-153`: `client_tracking_prefixes` created on first use; `src/tracking.c:174-180`: the tracking table created when the first client enables tracking; `src/networking.c:716-719`: `deferred_reply_errors` created on demand.
  - `src/pubsub.c:539-543`: free the channel entry when the last subscriber leaves; `src/multi.c:376-378`: "Kill the entry at all if this was the only client"; `src/blocked.c:578-587`: remove an empty blocking list "to avoid wasting memory"; `src/tracking.c:60-67`: drop a prefix with no clients.
  - `src/kvstore.h:87-88`: `KVSTORE_ALLOCATE_DICTS_ON_DEMAND`, `KVSTORE_FREE_EMPTY_DICTS`; `src/kvstore.c:229-232` skip pre-creating dicts; `src/kvstore.c:118-123` free an empty dict unless rehashing is paused.
  - `src/dict.c:2283-2286`: a dict's bucket table is allocated on the first insert.
- **Check:** maps from key to set-of-users delete the key when the set empties; rarely used
  per-client containers start NULL. Violations: empty lists left in a global dict, or every client
  allocating structures for features it never uses.
- **Applies when:** many sessions or slots, few of which use a given feature.
- **Don't apply when:** nearly every user needs the structure, so the NULL checks cost more than
  they save.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-MEM-006: State in the header comment of every value-taking API whether it copies or takes ownership, use explicit `TAKE` flags when the caller may choose, and give every per-type duplicate function the same stated contract (same encoding, refcount 1).

- **Rationale:** callers know whether to free what they passed without reading the body, and COPY can
  rely on an exact duplicate without knowing the encoding.
- **Evidence:**
  - `src/t_list.c:145-146`: "There is no need for the caller to increment the refcount of 'value'".
  - `src/t_zset.c:1790-1793`: "The function does not take ownership of the 'ele' SDS string, but copies it if needed."
  - `src/t_hash.c:2281-2295`: copy by default, `HASH_SET_TAKE_FIELD`/`HASH_SET_TAKE_VALUE` pass ownership; `src/server.h:4307-4309` the flags and `HASH_SET_COPY 0`; `src/t_hash.c:2469-2470` frees what it took.
  - `src/t_string.c:77-82`: the `valref` ownership contract of `setGenericCommand`.
  - `src/db.c:420-432`: `dbAdd`: a copy of the key is stored, the value reference is taken over, so "the caller should not free the value"; `src/db.c:607-614` the same for overwrite.
  - `src/networking.c:1450`: "Add sds to reply (takes ownership of sds and frees it)"; the `*Sds` reply functions (`src/networking.c:668`, `:866`, `:1451`, `:1462`) share that convention.
  - Duplicates: `src/object.c:432-439` `dupStringObject`; `src/t_list.c:442-446` `listTypeDup`; `src/t_set.c:619-623` `setTypeDup`; `src/t_zset.c:2096-2100` `zsetDup`; `src/t_hash.c:3778-3782` `hashTypeDup`, each "The resulting object always has refcount set to 1".
- **Check:** every function taking an `sds`/`robj` it might keep says "copies" or "takes ownership";
  where both are possible a flag selects it; every value-type `*Dup` keeps the encoding and returns
  refcount 1 and says so. Violation: an ownership-taking function with no comment.
- **Applies when:** manual memory management crosses API boundaries.
- **Don't apply when:** the language enforces ownership (borrowing rules still deserve a note).
- **Strength:** core
- **Basis:** stated
- **Transfer:** C-family

### REDIS-MEM-007: Pass a transient string where an `robj` is required as a stack object built with `initStaticStringObject` (refcount `OBJ_STATIC_REFCOUNT`), and panic if anyone tries to retain it.

- **Rationale:** no heap allocation for a short-lived argument, and a hard guard against it escaping
  the frame.
- **Evidence:**
  - `src/object.h:101`: `OBJ_STATIC_REFCOUNT` "Object allocated in the stack"; `src/server.h:1174-1180` the macro.
  - `src/object.c:642-643`: `incrRefCount` panics: "You tried to retain an object allocated in the stack".
  - `src/t_hash.c:5073-5075`: HINCRBY wraps the new value for the conversion check; `src/t_set.c:843`, `src/t_hash.c:2194`: member and field wrappers.
  - `src/rdb.c:2111`, `src/aof.c:3210`: key wrappers while saving and rewriting.
  - `src/defrag.c:1206-1207`: key wrapper for a module defrag callback.
  - `src/server.c:3776-3780`: an argv array of stack objects for a command lookup.
- **Check:** temporary `robj` wrappers are static objects and are never stored; any path that could
  retain one hits the panic.
- **Applies when:** APIs take a boxed type but the data is a transient buffer.
- **Don't apply when:** the callee may keep the object.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### REDIS-MEM-008: Move, defragment, re-encode in place, or free on another thread only an object whose refcount is exactly 1; otherwise take the synchronous, non-moving path.

- **Rationale:** refcounting is not thread-safe and other holders keep raw pointers; an object with a
  second reference cannot be moved, changed under them, or freed on another thread.
- **Evidence:**
  - `src/lazyfree.c:215-219`: async free only `if (free_effort > LAZYFREE_THRESHOLD && obj->refcount == 1)`, with the reason stated.
  - `src/defrag.c:1226-1228`: "Don't defrag kvobj's with multiple references".
  - `src/db.c:688-689`: swap value contents in place only when both objects have refcount 1; `src/db.c:754`: defer a free to the IO thread only for refcount 1.
  - `src/object.c:980-983`: stated: "It's not safe to encode shared objects", `if (o->refcount > 1) return o;`.
  - `src/t_string.c:924`: INCR updates the integer in place only when `o->refcount == 1`.
  - `src/networking.c:6117-6125`: when IO-thread cleanup runs, arguments with refcount above 1 are released, not freed there.
- **Check:** code that relocates, frees on another thread, or mutates an object in place first checks
  `refcount == 1`. Violation: such an operation on an object whose refcount it has not checked.
- **Applies when:** objects are shared by refcount and some operations move or free them out of line.
- **Don't apply when:** ownership is unique by construction.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-MEM-009: Free large structures on the lazyfree background thread when their estimated free effort exceeds `LAZYFREE_THRESHOLD`, and free small ones inline.

- **Rationale:** freeing millions of allocations blocks the event loop, but queueing a tiny object
  costs more than freeing it; an effort estimate (allocation count, not bytes) picks the path.
- **Evidence:**
  - `src/lazyfree.c:126-131`: stated reason and `#define LAZYFREE_THRESHOLD 64`.
  - `src/lazyfree.c:133-210`: `lazyfreeGetFreeEffort` per type and encoding.
  - `src/lazyfree.c:348-397`: the same threshold test for the tracking table, the errors rax, scripts, functions and the replication backlog.
  - `src/lazyfree.c:312-332`: `emptyDbAsync` swaps in fresh kvstores and frees the old ones on BIO.
  - `src/db.c:756-758`, `src/db.c:954-958`: keyspace deletes call `freeObjAsync` under the lazyfree configs.
  - Callers in other areas route big frees through it: `src/tracking.c:498` (tracking table), `src/replication.c:326` (backlog), `src/server.c:3678` (error stats rax).
- **Check:** a bulk free of an unbounded structure on the request thread, or every free pushed to a
  thread regardless of size, is a violation.
- **Applies when:** a single-threaded server owns large, pointer-rich structures.
- **Don't apply when:** structures are bounded and small, or the allocator cannot free across
  threads.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## TYP: Types and data layout

### REDIS-TYP-001: End every kind enumeration (an `enum` or a run of numbered `#define`s) with a count member, give the idle or first kind the value 0, and size and bound per-kind arrays with the count member.

- **Rationale:** Zeroed memory is already a valid "none" state, and arrays indexed by the kind
  grow with the enumeration when a member is added, so no literal size has to be kept in step.
- **Evidence:**
  - `src/bio.h:16-21` `BIO_WORKER_NUM` and `src/bio.h:24-33` `BIO_NUM_OPS`, both starting at `= 0`;
    `src/bio.c:71-73` `bio_newjob_cond[BIO_WORKER_NUM]`, `bio_jobs_counter[BIO_NUM_OPS]` (A).
  - `src/server.h:818-824` `NUM_PAUSE_PURPOSES /* This value is the number of purposes above. */`,
    sizing `client_pause_per_purpose[NUM_PAUSE_PURPOSES]` at `src/server.h:2278` and looped over at
    `src/networking.c:5767`; `src/server.h:553` `BLOCKED_NUM` sizing `blocked_clients_by_type` at
    `src/server.h:2682`; `src/server.h:2152` `CHILD_TYPE_NONE 0` (A).
  - `src/latency.h:78-84` `EL_DURATION_TYPE_EL = 0 ... EL_DURATION_TYPE_NUM`; `src/latency.c:712`
    rejects `type >= EL_DURATION_TYPE_NUM`; sizes `duration_stats[]` at `src/server.h:2409` (B).
  - `src/server.h:944-946` `OBJ_TYPE_MAX` after the numbered `OBJ_*` types; `src/db.c:1855`
    `obj_type_name[OBJ_TYPE_MAX]`, `src/db.c:181` loops to it, `src/db.c:1890` asserts
    `o->type < OBJ_TYPE_MAX` (E).
  - `src/hash_entry.c:25-34` flag-bit enum ending `FIELD_SDS_AUX_BIT_ENTRY_MAX`, used in a
    `static_assert` that the bits fit in a byte (D).
- **Check:** Every enumeration used as an index ends in a `_NUM`/`_MAX`/`NUM_` member that sizes
  the arrays and bounds the loops over them; its zero member is the idle or first kind. A violation
  is an array sized with a literal next to an enumeration, or a loop bound written as a number.
  (`CONN_TYPE_MAX` in `src/connection.h:43` is a capacity, not a count member, and is not an
  instance of this rule.)
- **Applies when:** An enumeration indexes tables or lives in zero-initialised memory.
- **Don't apply when:** The enumeration is a bit set or has sparse explicit values.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-TYP-002: Give every discriminated union an explicit tag, either as the first member of every variant or as a type field beside the union, and read the tag before touching a variant.

- **Rationale:** Code can always tell which variant is live; a tag shared as the first member lets
  generic code read it without knowing the variant.
- **Evidence:**
  - `src/bio.c:90-117` `union bio_job` whose every struct begins with `int type`, commented "This
    needs to appear as the first element in all union members"; set at `src/bio.c:186` and read at
    `src/bio.c:301` (A).
  - `src/config.c:264-270` `typeData` union, `src/config.c:298-299` `data` beside `configType
    type`; `src/config.c:946-957` `switch (config->type)` with a panic default (A).
  - `src/server.h:3010-3029` key-spec `bs` and `fk` unions tagged by `begin_search_type` and
    `find_keys_type` (A).
  - `src/t_zset.c:2588-2597` set-operation source with `type` and `encoding` beside the iterator
    union; `src/t_zset.c:2666-2678` branches on them before using a variant (D).
- **Check:** Every union that holds one of several shapes has a tag that code tests before
  access. A violation is a bare union whose variant is implied by context. Unions that are not
  discriminated (one value type known from elsewhere, such as the `dictEntry` value union) are
  outside the rule.
- **Applies when:** One object holds one of several shapes.
- **Don't apply when:** The language has sum types.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### REDIS-TYP-003: Declare every variable or field shared between threads (or with a signal handler) as `redisAtomic`, and touch it only through the `atomic*` macros, reading it into a local first.

- **Rationale:** The type marks the cross-thread fields at the declaration, the macro layer picks
  C11 atomics, `__atomic` or `__sync` per compiler, and plain reads of all other fields stay cheap.
- **Evidence:**
  - `src/atomicvar.h:66-67`, `src/atomicvar.h:95-96`: `redisAtomic` is empty and becomes `_Atomic`
    when C11 atomics exist (A).
  - `src/server.h:2197-2200` `shutdown_asap`, `last_sig_received`; `src/server.h:2359-2364`
    network byte counters; `src/server.h:2753-2755` `unixtime`, `daylight_active` (A).
  - `src/server.c:128-132` `atomicGet(server.shutdown_asap, shutdown_asap)`;
    `src/server.c:7856-7857` set from the signal handler; `src/bio.c:322-334` the bio thread uses
    `atomicGet`/`atomicSet` on `aof_bio_fsync_status` (A).
  - `src/networking.c:4198` `atomicIncr(server.stat_net_input_bytes, network_read)` (B).
  - `src/zmalloc.c:105-115` per-thread `used_memory` and the thread counters declared
    `redisAtomic`, read with `atomicGet`/`atomicGetIncr` at `src/zmalloc.c:121`, `:140`, `:156`;
    `src/dict.c:203` `dict_can_resize`, read at `src/dict.c:847` (C).
  - `src/t_hash.c:329` `bio_pending_drops`, written with `atomicSetRelease` at `src/t_hash.c:354` (D).
  - `src/lazyfree.c:9-10` `lazyfree_objects`, `lazyfreed_objects`, changed with `atomicDecr` at
    `src/lazyfree.c:17`, `:43` (E).
- **Check:** Any variable written by one thread and read by another is declared with the atomic
  marker and accessed only through the macros. A violation is `server.stat_net_input_bytes += n`
  or a plain read of such a field.
- **Applies when:** A mostly single-threaded program shares a few fields with helper threads or
  signal handlers.
- **Don't apply when:** Shared state is protected by locks throughout.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-TYP-004: Index a client-to-key or client-to-queue relation in both directions, and store in each side the list node of its partner so either side can unlink in O(1).

- **Rationale:** A key change must find its clients fast and a client's teardown must find its
  keys fast; a stored node pointer turns both unlinks into constant-time operations.
- **Evidence:**
  - `src/multi.c:279-295` comment on the two WATCH lists and the `listNode` embedded in
    `watchedKey` "to avoid the need for listSearchKey and dictFind"; `src/multi.c:428`
    `redis_member2struct` recovers the struct from the node.
  - `src/blocked.c:418-430` db `blocking_keys` maps key to client list, and the client's
    `bstate.keys` entry stores `listLast(l)`; `src/blocked.c:577` `listUnlinkNode(l,pos)`.
  - `src/networking.c:95-102` `client_list_node` remembered "so removing ... will not require a
    linear scan"; `src/blocked.c:706-707` `postponed_list_node`; `src/iothread.c:822`
    `io_thread_client_list_node`.
  - `src/pubsub.c:469-492` client channel dict plus server channel kvstore of client dicts (both
    directions, by hash lookup rather than stored nodes).
- **Check:** For every list a client is linked into, the client stores its node and removal uses
  it. A violation is `listSearchKey` on a hot path to remove a client from a list it was added to.
- **Applies when:** Many-to-many relations with frequent removal from either side.
- **Don't apply when:** Collections are small or removal is rare.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TYP-005: Start each value in the narrowest or most compact encoding that fits, and convert it in place to a wider or general encoding when a value no longer fits or a configured count or element-size threshold would be crossed, checking before the insert.

- **Rationale:** Most strings, sets and collections are small; per-object width and encoding
  selection saves bytes across millions of keys while large values keep O(1)/O(log n) operations.
- **Evidence:**
  - `src/sds.h:28-55` five header widths `sdshdr5`..`sdshdr64`; `src/sds.c:33-43` `sdsReqType`
    picks the smallest; `src/sds.c:301-306` re-picks on growth (C).
  - `src/intset.c:39-53` encodings ordered int16 < int32 < int64 and `_intsetValueEncoding`;
    `src/intset.c:164-188` `intsetUpgradeAndAdd` (C).
  - `src/listpack.c:34-75` 7-bit uint, 6/12/32-bit string and 13/16/24/32/64-bit integer entry
    encodings; `src/listpack.c:249` `lpEncodeIntegerGetType` (C).
  - `src/t_list.c:40-54` listpack to quicklist when `list_max_listpack_size` would be exceeded;
    `src/t_set.c:1195-1196` and `src/t_set.c:1216-1218` listpack set limit, then
    `target_enc = OBJ_ENCODING_HT`; `src/t_hash.c:1984-2009` field count, value length and
    `lpSafeToAdd`; `src/t_zset.c:1846-1852` checked "*before* executing zzlInsert",
    `src/t_zset.c:1465-1472` creation picks the encoding from size hints (D).
  - `src/ebuckets.c:55` `EB_LIST_MAX_ITEMS` and `src/ebuckets.c:566-567`: a bucket starts as a
    plain list and is converted to a rax once it holds that many items (E).
  - `src/rdb.c:3110-3114` and `src/rdb.c:3335-3337`: loading picks the general encoding up front
    when the stored length exceeds the configured threshold (F).
- **Check:** Each compact encoding has a count limit and a per-element size limit read from
  configuration (or a width that follows the value), and the check runs before an insert that
  could exceed them. A violation is a new compact type with one fixed width, or a conversion check
  placed after the insert.
- **Applies when:** A store holds many small values or collections.
- **Don't apply when:** Values are few or always large; fixed widths are simpler and faster.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-TYP-006: Lay out compact values as one contiguous allocation with the header in the same block, and keep the multi-byte header fields of persisted blobs in a fixed byte order read and written through byte-order helpers.

- **Rationale:** One allocation per small value means one cache miss and no per-element pointers,
  and a blob in a fixed byte order can be written to RDB as-is and loaded without conversion.
- **Evidence:**
  - `src/sds.h:24` and `src/sds.h:64-66`: an `sds` is a `char *` just past its header, reached with
    `s - sizeof(hdr)`; `src/sds.c:444-446` `sdsAllocPtr` (C).
  - `src/intset.h:35-39` `encoding`, `length`, flexible `contents[]`; `src/intset.c:60-73` and
    `src/intset.c:100` convert with `memrev*ifbe`/`intrev32ifbe` on every access (C).
  - `src/listpack.c:27` 6-byte header; `src/listpack.c:85-102` header read and written byte by
    byte, little-endian; `src/listpack.c:224-231` `lpNew` writes header and EOF in one block (C).
  - `src/zmalloc.c:42-51`, `src/zmalloc.c:265-269`: without `malloc_size`, zmalloc keeps its own
    size prefix in front of the returned pointer (C).
  - `src/object.c:222-250` EMBSTR: the `robj` and its `sdshdr8` in one allocation (D).
  - `src/rdb.c:1302-1310` intset and listpack blobs written with `rdbSaveRawString` as they are in
    memory (F).
- **Check:** Compact types have no separate header allocation; header fields of persisted blobs
  are read and written through byte-order helpers, never by casting the blob to a host-order
  struct.
- **Applies when:** Small values are numerous or are serialised as-is.
- **Don't apply when:** Values are large and often changed in the middle; a single blob then costs
  a `memmove` on every change.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-TYP-007: Pack per-node and per-key structs with bit-fields, `__packed__` or spare pointer bits, document the bit layout and intended size beside the struct, and assert the size where it matters.

- **Rationale:** Node overhead is multiplied by the number of nodes or keys; the comment and the
  assert stop a later field addition from silently growing every instance.
- **Evidence:**
  - `src/sds.h:28-55` headers declared `__attribute__ ((__packed__))` (C).
  - `src/dict.c:235-242` bucket bit-fields and `static_assert(sizeof(dictBucket) ==
    DICT_BUCKET_BYTES, "dictBucket must be one cache line")`; `src/dict.h:176` "Keep small vars at
    end for optimal (minimal) struct padding" (C).
  - `src/quicklist.h:38-59` "We use bit fields keep the quicklistNode at 32 bytes", with each
    field's width and the spare bits listed; `src/rax.h:89-92` `iskey:1`, `isnull:1`,
    `iscompr:1`, `size:29` in one `uint32_t` (C).
  - `src/object.h:104-116` `redisObject` with `type:4`, `encoding:5`, refcount, flag and LRU
    bit-fields; `src/object.h:126-132` packed one-byte `kvBits` with its free bits named;
    `src/object.c:27` `static_assert(sizeof(kvBits) == 1, ...)` (D).
  - `src/evict.c:241-251` diagram "16 bits Last access time | 8 bits LOG_C" reusing the 24-bit
    LRU field, decoded at `src/evict.c:313-314` (E).
  - `src/ebuckets.h:130-170` `ExpireMeta`: a 48-bit time split into `expireTimeLo`/`Hi` plus 1-,
    5-, 3- and 4-bit fields, each commented; `src/ebuckets.c:132-135` the low bit of the
    `ebuckets` pointer marks list versus rax (E).
  - `src/kvstore.c:65-79` dict index packed into the low bits of the SCAN cursor, rationale at
    `src/kvstore.c:333-336`, limit asserted at `src/kvstore.c:197-199` (E).
- **Check:** Per-element structs state their size target or bit layout in a comment; flags are
  bit-fields, not separate `int`s; a size target that matters has a `static_assert`. A violation is
  a new per-item field added beside an existing field that has unused bits, or a packed field with
  no layout comment.
- **Applies when:** Structs are instantiated per element or per key, millions of times.
- **Don't apply when:** Structs are singletons or configuration; packing there only hurts
  readability.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-TYP-008: Represent every value as one tagged header (logical `type`, representation `encoding`, refcount, LRU, `void *ptr`), dispatch on `encoding` inside the type layer, and store small integers directly in the pointer field, handling that case wherever a string value is read.

- **Rationale:** A 16-byte header serves every value, representation changes stay invisible above
  the type layer, and numeric strings cost no extra allocation.
- **Evidence:**
  - `src/object.h:104-116` `struct redisObject`; `src/object.h:76-92` the `OBJ_ENCODING_*` list;
    `src/object.c:1328-1347` `strEncoding` names each encoding for OBJECT ENCODING (D).
  - `src/t_list.c:205-213` `listTypeLength` and `src/t_zset.c:1425-1437` `zsetLength` dispatch on
    `encoding` (D).
  - `src/object.c:378-385` shared integers for small values, otherwise
    `o->ptr = (void*)((long)value)`; `src/object.c:989-995` `tryObjectEncodingEx` turns a numeric
    string into INT; `src/server.h:3734` `sdsEncodedObject` (D).
  - `src/t_string.c:658-664` GETRANGE formats an INT value into a stack buffer;
    `src/t_list.c:150-156` `listTypePush` handles INT separately; `src/t_zset.c:721-722` reads an
    INT-encoded range bound directly (D).
  - `src/networking.c:652-660` `addReply` tests `sdsEncodedObject`, else formats the INT (B).
  - `src/defrag.c:386-387` string defrag accepts INT and panics on anything else (E).
  - `src/rdb.c:514-519` `rdbSaveStringObject` and `src/aof.c:2302-2305` write INT values without
    decoding them (F).
- **Check:** Values carry both a type and an encoding tag; code tests `type` for type checks and
  `encoding` only inside the type layer or serialisers; every read of a string value's `ptr` as
  `sds` is guarded by `sdsEncodedObject` or an explicit INT branch. A bare `sdslen(o->ptr)` on a
  value that may be INT is a violation. Command arguments that were never encoded are the accepted
  exception (`src/t_string.c:1395-1397`, "'append' is an argument, so always an sds").
- **Applies when:** A store has many small values of several types and numeric strings are common.
- **Don't apply when:** Values are few and large, or the extra branch on every read outweighs the
  saving.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### REDIS-TYP-009: For base-struct polymorphism, put the base as the first member, say so in a comment, and assert `offsetof(Derived, base) == 0` at compile time.

- **Rationale:** Generic code casts a derived context or header to the base type; the static
  assert turns a reordering into a build error.
- **Evidence:**
  - `src/defrag.c:85-86` "The context passed to the kvstore helper MUST BEGIN with a
    kvstoreIterState"; `src/defrag.c:122` and `src/defrag.c:138`
    `static_assert(offsetof(..., kvstate) == 0, "defragStageKvstoreHelper requires this")`;
    restated at `src/defrag.c:1666-1667`.
  - `src/ebuckets.c:108-111` static asserts that `head` is at offset 0 in all three segment
    headers.
  - `src/kvstore.h:80-85` "embed this structure as the first member in a new, larger structure";
    `src/kvstore.c:200` checks at runtime that the declared metadata size covers the base.
- **Check:** A `(Base *)derived` cast with no layout assertion, or a base member that is not first,
  is a violation.
- **Applies when:** C code emulates inheritance through casts.
- **Don't apply when:** The language has real inheritance or tagged unions.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### REDIS-TYP-010: Number on-disk type codes explicitly, apart from the in-memory enums, never renumber or reuse them, mark superseded variants with suffixes, gate decoding on the file version, and fix the byte order of every multi-byte value written to disk or used as an ordered key.

- **Rationale:** In-memory encodings change freely between releases while files written years ago
  must still load; a fixed byte order keeps files and byte-compared keys portable across
  architectures.
- **Evidence:**
  - `src/rdb.h:52-54` stated: `OBJ_` macros "may change", RDB types "must be fixed because we store
    them on disk"; `src/rdb.h:55-92` explicit numbers 0-36 with retired 8 left unused and
    `_PRE_GA`, `_2`.. `_5` variants; `src/rdb.h:94` "WHEN ADDING NEW RDB TYPE, UPDATE
    rdbIsObjectType(), and rdb_type_string[]".
  - `src/rdb.c:143-163` endian fix applied only for `rdbver >= 9`, kept off for old files on
    purpose; `src/rdb.c:4997-5001` version range check; `src/rdb.c:5363-5364` checksum only for
    `rdbver >= 5`.
  - `src/rdb.c:137-141` signed 64-bit stored little-endian; `src/rdb.c:2197-2199` checksum footer
    the same, reversed on load at `src/rdb.c:5369`; `src/rdb.c:193-206` 32- and 64-bit lengths in
    network order, decoded with `ntohl`/`ntohu64` at `src/rdb.c:239-248`.
  - `src/replication.c:340-343` backlog index rax keys as `htonu64(offset)` so byte order matches
    numeric order, searched the same way at `src/replication.c:901`; `src/networking.c:101` the
    client-id rax key likewise.
- **Check:** Persisted enums have explicit values, retired values stay unused, and decoding
  branches on format version where meaning changed; every raw multi-byte write to a persistent or
  ordered byte buffer goes through an explicit conversion. Writing native `int64_t` memory is a
  violation.
- **Applies when:** Data outlives the binary that wrote it, or crosses machines, or is compared
  bytewise.
- **Don't apply when:** Data is transient and both ends always share the same build.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MAC: Macros and preprocessor

### REDIS-MAC-001: Wrap every statement-like macro in `do { ... } while (0)`, using `break` inside it for an early exit, and parenthesise every use of a parameter.

- **Rationale:** The macro then behaves as one statement after an unbraced `if` and demands a
  trailing semicolon, and expression arguments are not split by operator precedence.
- **Evidence:**
  - `src/atomicvar.h:101-103`, `src/atomicvar.h:107-109`, `src/atomicvar.h:217-221`;
    `src/monotonic.c:18-20` `monotonicLog`; `src/server.h:5195-5198` `serverLog` uses `break` to
    skip a call below the log level (A).
  - `src/dict.h:231-234` `dictFreeVal`; `src/listpack.c:92-102` `lpSetTotalBytes`/
    `lpSetNumElements` and `src/listpack.c:109-117` `ASSERT_INTEGRITY`; `src/quicklist.c:108-131`
    `initEntry`, `resetIterator`, `quicklistUpdateAllocSize`; `src/quicklist.c:271-276`
    `quicklistCompressNode` (C).
  - `src/zset_btree.c:4694-4701` `ZBT_TEST_CHECK`; `src/set_entry.c:121` `CHECK` (D).
  - `src/testhelp.h:31-34` `test_cond`; `src/debug.c:1648-1652` `NOT_SUPPORTED` (G).
  - Search: `while (0)` / `while(0)` macros appear in 16 in-scope files, none in the B, E or F
    files, which use functions instead.
- **Check:** Every `#define` whose body has more than one statement or an `if` uses
  `do { } while (0)`; every use of a parameter in the body is parenthesised. Known lapses:
  `src/dict.h:236-238` `dictFreeKey` is a bare `if` (a following `else` would bind to it),
  `src/rax.c:35-40` `debugf` is a bare `if` block, and `src/server.h:1174-1180`
  `initStaticStringObject` leaves `_var` unparenthesised.
- **Applies when:** C or C++ macros that expand to statements.
- **Don't apply when:** The macro is a pure expression (parenthesise it instead) or can be a
  `static inline` function.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-MAC-002: Silence each unused parameter with `UNUSED(x)` (`((void) x)`) at the top of the function body, one per parameter.

- **Rationale:** Callback signatures are fixed by the table or event loop they plug into, so
  unused parameters are normal; listing them up front tells the reader which inputs the function
  ignores, and `-W` stays clean.
- **Evidence:**
  - `src/server.h:693` `#define UNUSED(V) ((void) V)`; `src/ae.h:41` `AE_NOTUSED`; `src/anet.c:33`
    and `src/zmalloc.c:40` local copies in modules that do not include `server.h` (A, C).
  - `src/socket.c:78`, `src/socket.c:249-250`, `src/socket.c:305-306`; `src/bio.c:432-434`;
    `src/server.c:1610-1612` `serverCron`; `src/config.c:2168`, `src/config.c:3382` (A).
  - `src/db.c:1766` `scanCallback`, `src/db.c:1901` `scanShouldSkipDict` (E).
  - `src/replication.c:1932-1934` `rdbPipeReadHandler`, `src/replication.c:2220` (F).
  - `src/dict.c:2659` own copy in the test block, used at `src/dict.c:2668` (C).
  - Search: `UNUSED(` appears in 67 `.c` files.
- **Check:** Functions with fixed callback signatures mark each ignored parameter at the top of
  the body. A violation is a compiler unused-parameter warning, or an unexplained `(void)x`
  mid-function.
- **Applies when:** C built with `-W`/`-Wunused-parameter` and many callback-shaped functions.
- **Don't apply when:** The language lets you omit parameter names or prefix them with `_`.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-MAC-003: Name every tuning number (budget, size, ratio, sample count) as a subsystem-prefixed UPPER_SNAKE `#define` at file scope, at the top of the file or just above the function that uses it, with its unit in the name or a comment when it is a time, percentage or byte count.

- **Rationale:** The numbers that shape latency and memory are found and changed in one place,
  and the unit says what scale they are on.
- **Evidence:**
  - `src/expire.c:96-99` `ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP 20 /* Keys for each DB loop. */`,
    `..._FAST_DURATION 1000 /* Microseconds. */`, `..._SLOW_TIME_PERC 25 /* Max % of CPU to use. */`;
    `src/evict.c:36-42` `EVPOOL_SIZE`, `EVICTION_OVERUSE_DIVISOR` with explaining comment;
    `src/lazyfree.c:126-131` `LAZYFREE_THRESHOLD 64` with comment; `src/defrag.c:28`
    `DEFRAG_CYCLE_US 500 /* ... (in microseconds) */`; `src/ebuckets.c:44-55` `EB_KEY_SIZE`,
    `EB_SEG_MAX_ITEMS` with rationale (E).
  - `src/server.h:137` `CONFIG_DEFAULT_HZ 10 /* Time interrupt calls/sec. */`;
    `src/server.h:208-214` `PROTO_IOBUF_LEN`, `PROTO_REPLY_CHUNK_BYTES`, `REDIS_AUTOSYNC_BYTES`
    with size comments (A).
  - `src/sds.h:17` `SDS_MAX_PREALLOC (1024*1024)` (C).
  - `src/networking.c:5750` `REPL_FLUSH_THRESHOLD (1024*1024)` (B).
  - `src/aof.c:1203-1204` `AOF_REWRITE_LIMIT_MAX_MINUTES 60 /* 1 hour */`, `src/aof.c:1454`
    `AOF_WRITE_LOG_ERROR_RATE 30 /* Seconds ... */`, `src/replication.c:2339`
    `REPL_MAX_WRITTEN_BEFORE_FSYNC (1024*1024*8) /* 8 MB */` (F): placed just above the using
    function rather than at the top of the file.
- **Check:** A bare numeric literal controlling a budget, size, ratio or sample count inside a
  function body is a violation. Unit comments are expected for times and percentages; counts and
  sizes written as `(1024*1024)` often carry none.
- **Applies when:** Constants tune behaviour and may be revisited.
- **Don't apply when:** The literal is self-evident (0, 1, an array index) or the value is
  user-configurable (then it is a config default instead).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-MAC-004: Put debug and test code behind opt-in `-D` macros that no header and no default build defines, including validating or forced-behaviour twins of a subsystem, and turn them on explicitly per CI job.

- **Rationale:** The release binary carries none of the test scaffolding or expensive
  self-checks, while tests and CI get structural validation, forced code paths and test entry
  points.
- **Evidence:**
  - `src/Makefile:9-14` stated: `REDIS_CFLAGS`/`REDIS_LDFLAGS` carry flags meant only for Redis
    itself, not the dependencies; `src/Makefile:152` `FINAL_CFLAGS` ends in `$(REDIS_CFLAGS)`;
    `src/Makefile:576` `gcov` passes `-DCOVERAGE_TEST` that way (G).
  - `.github/workflows/ci.yml:58` `REDIS_CFLAGS='-Werror -DDEBUG_ASSERTIONS -DREDIS_TEST'`;
    `.github/workflows/daily.yml:245` adds `-DDEBUG_ASSERT_KEYSPACE` (G).
  - `src/server.c:294` `COVERAGE_TEST`, `src/server.c:2492-2496` `DEBUG_ASSERT_KEYSPACE` turns
    keyspace assertions on, `src/server.c:8417` `REDIS_TEST` entry points (A).
  - `src/networking.c:148` `LOG_REQ_RES` request/response logging (B).
  - `src/quicklist.c:238`, `src/quicklist.c:281` `REDIS_TEST`-only code (C).
  - `src/ebuckets.c:22-32` `EB_VALIDATE_STRUCTURE` runs `ebValidate` under
    `REDIS_TEST || EB_VALIDATE_DEBUG`, empty otherwise, called at `src/ebuckets.c:1400`, `:1445`;
    `src/ebuckets.c:34-42` documented `EB_TEST_BENCHMARK` build line (E).
  - `src/defrag.c:149` `#if !defined(DEBUG_DEFRAG_FORCE)` with a twin at `src/defrag.c:197-227`
    that always moves; `src/defrag.c:2155-2157` `DEBUG_DEFRAG_FULLY` stretches the duty cycle;
    enabled by `src/Makefile:143-147` (E, G).
  - Search: no `#define` of `REDIS_TEST`, `DEBUG_ASSERTIONS`, `LOG_REQ_RES`, `COVERAGE_TEST` or
    `DEBUG_ASSERT_KEYSPACE` anywhere under `src/` (0 hits), and none in the default Makefile flags.
- **Check:** List every test or debug conditional; none is defined in a header or in the default
  build flags, and each is settable from the build command line. A violation is test hooks
  compiled into the release build, or an expensive self-check with no switch to turn on full
  validation. Most switches go through `REDIS_CFLAGS` so they do not rebuild the vendored
  dependencies; `DEBUG_DEFRAG` (`src/Makefile:143-147`) is the exception and adds to `CFLAGS`.
- **Applies when:** A C project has debug-only checks, forced code paths or test entry points.
- **Don't apply when:** The checks are cheap and must stay available in production for field
  diagnosis; redis covers that with runtime DEBUG switches instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## PRT: Portability and configuration

### REDIS-PRT-001: Detect platform and allocator capabilities once, in `config.h` and `zmalloc.h`, as `HAVE_*`/`USE_*` macros and `redis_*` wrappers with fallbacks or no-op stubs; everywhere else test the capability or call the wrapper, never the OS.

- **Rationale:** Porting means editing one header; call sites say what they need
  (`HAVE_ACCEPT4`, `redis_fsync`, `HAVE_DEFRAG`) instead of listing which systems have it, and
  builds without the feature still link.
- **Evidence:**
  - `src/config.h:46-54`, `src/config.h:89-109` `HAVE_PROC_*`, `HAVE_EPOLL`, `HAVE_ACCEPT4`,
    `HAVE_PIPE2`; `src/config.h:136-142` `redis_prefetch_read` with a no-op fallback;
    `src/config.h:144-150` `redis_fsync`; `src/config.h:321-343` `redis_set_thread_title` with an
    empty fallback (A).
  - Users: `src/ae.c:30-44` picks the backend by `HAVE_EPOLL` etc.; `src/anet.c:614-634`,
    `src/anet.c:724-741`, `src/anet.c:776-787`; `src/bio.c:269`, `src/bio.c:305`;
    `src/server.c:5476` (A).
  - `src/zmalloc.h:21-39` `HAVE_MALLOC_SIZE` and `zmalloc_size` per allocator, with `#error` for
    too-old tcmalloc/jemalloc at `src/zmalloc.h:28`, `:38`; `src/zmalloc.h:79-91` `HAVE_DEFRAG`,
    `HAVE_ALLOC_WITH_USIZE` derived from jemalloc build flags; `src/zmalloc.c:249-252`,
    `src/zmalloc.c:588-601` branch on them; `src/util.c:1331` `HAVE_FADVISE` (C).
  - `src/defrag.c:27` `#ifdef HAVE_DEFRAG`, `src/defrag.c:2314-2357` stubs return NULL or fall
    back to `zmalloc`/`zfree`; `src/lazyfree.c:46-52`, `src/db.c:1320-1331`,
    `src/db.c:1430-1444` jemalloc purge under `USE_JEMALLOC` (E).
  - `src/rio.c:120-139` `#if HAVE_SYNC_FILE_RANGE`, else `redis_fsync`; `src/rdb.c:5478-5481`,
    `src/aof.c:1904-1907` `#ifdef HAVE_FADVISE`; `src/aof.c:1644-1645` stated: `redis_fsync` is
    `fdatasync()` on Linux (F).
  - Search: across the type, keyspace, persistence, networking and data-structure files
    (`t_*.c`, `db.c`, `expire.c`, `evict.c`, `lazyfree.c`, `defrag.c`, `kvstore.c`, `rdb.c`,
    `aof.c`, `replication.c`, `networking.c`, `object.c`, `sds.c`, `dict.c`, `listpack.c`,
    `quicklist.c`) an OS macro appears once, at `src/object.c:893`.
- **Check:** Outside the configuration headers, `#if defined(__linux__)` and friends are confined
  to platform modules; logic code tests capability macros. A violation is the same OS list
  repeated in several files, or an allocator call with no guard and no stub. Known exceptions test
  OS macros directly: `src/anet.c:132-141` and `src/anet.c:807` (keep-alive and accept errors),
  `src/sds.c:403-410` (`USE_JEMALLOC` to call `je_nallocx`), and the platform modules
  `monotonic.c`, `threads_mngr.c`, `setcpuaffinity.c`.
- **Applies when:** Code builds on several platforms, compilers or allocators.
- **Don't apply when:** The build system already generates a feature header (autoconf, CMake);
  use that instead of hand-written detection.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-PRT-002: Prefer the faster platform primitive and always keep a working portable fallback, chosen at compile time on the capability macro or at runtime when the call reports a specific "unsupported" error.

- **Rationale:** Linux gets `accept4`, `pipe2`, `sync_file_range` and the TSC clock; other
  systems, compilers and old kernels still work through the slower path.
- **Evidence:**
  - `src/anet.c:612-634` `accept4` with flags, else `accept` plus `anetCloexec` and
    `anetNonBlock`; `src/anet.c:724-746` `pipe2`, falling back to `pipe` only on
    `ENOSYS`/`EINVAL` (A).
  - `src/monotonic.c:438-460` tries hardware clocks in order and ends with the POSIX clock;
    `src/monotonic.c:137-147` declines the TSC unless the kernel trusts it (A).
  - `src/atomicvar.h:92-201` C11 atomics, then `__atomic`, then `__sync`, else `#error` (A).
  - `src/util.h:106-130` `add_overflow_ll` uses `__builtin_add_overflow` when present, else an
    inline fallback; `src/util.h:132-134` fallback `static_assert`; `src/zmalloc.c:588-601`
    `free_with_usize`, then `zmalloc_size`, then the size prefix (C).
  - `src/rio.c:120-139` incremental `sync_file_range` writeback, else `redis_fsync` (F).
- **Check:** Fast paths always have a working fallback; runtime fallbacks key on specific errno
  values, not on any failure. A violation is a fast path with no fallback, or a fallback that
  swallows real errors.
- **Applies when:** A better primitive exists only on some platforms or compilers.
- **Don't apply when:** The project supports only platforms that have the primitive.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-PRT-003: Branch on word size by comparing limit macros (`SIZE_MAX`, `LONG_MAX`, `ULONG_MAX`, `UINTPTR_MAX`) rather than testing architecture names.

- **Rationale:** The question is always "how wide is this type"; asking it directly works on any
  ABI.
- **Evidence:**
  - `src/sds.c:37` and `src/sds.c:52` `#if (LONG_MAX == LLONG_MAX)` decides whether type 64
    exists; `src/dict.h:218` `#if SIZE_MAX == UINT64_MAX` picks 7 or 12 bucket slots;
    `src/dict.h:256` `#if ULONG_MAX >= 0xffffffffffffffff` picks the PRNG; `src/util.h:92`
    `log2ceil`; `src/zmalloc.c:46` `PREFIX_SIZE`; `src/listpack.c:936`; `src/quicklist.h:84`;
    `src/util.c:686` `double2ll` checks `DBL_MANT_DIG` and `LLONG_MAX` (C).
  - `src/object.c:1254` 32-bit builds keep the integer behind a pointer instead of in `ptr` (D).
  - `src/defrag.c:1369` the same split on `UINTPTR_MAX` (E).
  - Search: architecture names (`__x86_64__`, `__i386__`, `__aarch64__`, `__LP64__`) in in-scope
    files appear only in `config.h` (byte order and CPU features), `debug.c` (register dumps),
    `monotonic.c` (hardware clocks), and the CRC/LZF/siphash code: instruction-set questions, not
    width questions.
- **Check:** Grep for architecture macros in data-structure and logic code; size decisions test
  `<limits.h>`/`<stdint.h>` macros.
- **Applies when:** Code must build on 32- and 64-bit targets.
- **Don't apply when:** The branch is about an instruction-set feature or byte order, not a type
  width.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-PRT-004: Annotate printf-like declarations with `__attribute__((format(printf, ...)))` under `#ifdef __GNUC__` with a plain prototype in the `#else`, and allocator declarations with `malloc`/`alloc_size`.

- **Rationale:** The compiler checks every format string and knows allocation sizes (for
  `_FORTIFY_SOURCE` and optimisation) without breaking compilers that lack attributes.
- **Evidence:**
  - `src/sds.h:278-283` `sdscatprintf`; `src/util.h:81-86` `snprintf_async_signal_safe`;
    `src/zmalloc.h:95-104` `malloc`, `alloc_size`, `noinline` on the allocators, with the reason
    for `noinline` in a comment (C).
  - `src/server.h:3656-3667` `addReplyErrorFormat*`, `addReplyStatusFormat`;
    `src/server.h:4066-4074` `_serverLog`, `serverLogFromHandler`; `src/server.h:5157-5162`
    `_serverPanic`; `src/monotonic.c:17` the logger callback type (A).
  - `src/rdb.c:54-56` `rdbReportError` (F).
- **Check:** Every variadic function taking a format string carries a `format` attribute, guarded
  for non-GCC compilers; every allocator wrapper carries `malloc`/`alloc_size`. Gaps at this
  commit: `logInvalidUseAndFreeClientAsync` (`src/server.h:3489`), `rejectCommandFormat`
  (`src/server.h:4100`) and `setproctitle` (`src/config.h:222`) have no format attribute, and the
  `zmalloc.h` attributes are unconditional.
- **Applies when:** GCC or Clang is the main compiler.
- **Don't apply when:** The toolchain does not support attributes and no portability guard is
  wanted.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-PRT-005: Build with one fixed warning set (`-pedantic -Wall -W -Wstrict-prototypes -Werror=deprecated-declarations`) and have CI add `-Werror` on every build job.

- **Rationale:** Warnings are treated as defects in CI without forcing `-Werror` on users with
  newer compilers; `-Wstrict-prototypes` is why every parameterless function is written `(void)`,
  and `-Werror=deprecated-declarations` enforces the banned-function list in `fmacros.h`.
- **Evidence:**
  - `src/Makefile:44` `-pedantic`; `src/Makefile:55` the `WARN` line;
    `src/Makefile:63-70` `-std=gnu11`, falling back to `-std=c99`.
  - `.github/workflows/ci.yml:31`, `:58`, `:83`, `:101`, `:119`, `:135`, `:154`, `:178`: every
    build step passes `REDIS_CFLAGS` containing `-Werror`.
  - Search over 100 in-scope `.c` files: 382 function definitions written with `(void)`, none with
    empty `()`.
- **Check:** CI builds with warnings as errors and the warning set includes strict prototypes. In
  the code, any `f()` declaration or definition is a violation.
- **Applies when:** A C codebase is built by many toolchains, from old gcc to the latest clang.
- **Don't apply when:** The code depends on third-party headers that cannot be made warning-clean.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### REDIS-PRT-006: Make the allocator and sanitizer build variables (`MALLOC=`, `SANITIZER=`) where a sanitizer forces libc malloc and an unknown value is a hard error, save the effective flags to `.make-settings`, and rebuild the dependencies whenever the final flags change.

- **Rationale:** Sanitizers and valgrind need the system allocator, so the build picks it
  automatically; mixing objects built with different allocators, sanitizers or LTO settings causes
  confusing failures, so a flag change forces a clean rebuild of the vendored dependencies.
- **Evidence:**
  - `src/Makefile:81-85` jemalloc is the default on Linux, libc elsewhere.
  - `src/Makefile:109-140` each sanitizer adds `-fno-sanitize-recover=all`, and address, undefined
    and memory set `MALLOC=libc`; `src/Makefile:132`, `src/Makefile:135` `$(error ...)` for an
    invalid choice; `src/Makefile:581-582` `valgrind` means `-O0 MALLOC=libc`.
  - `.github/workflows/daily.yml:930`, `:977`, `:1027`, `:1080` CI builds with each sanitizer;
    the thread sanitizer job passes `USE_JEMALLOC=no` itself because the Makefile does not.
  - `src/Makefile:150` `-include .make-settings`; `src/Makefile:444-458` `persist-settings`
    (depends on `distclean`) writes `STD`, `WARN`, `OPT`, `MALLOC`, `PREV_FINAL_*` and rebuilds the
    deps; `src/Makefile:467-473` the comparison that triggers it; `src/Makefile:509` every `.o`
    depends on `.make-prerequisites`.
- **Check:** The build offers a named switch per memory-checking mode that also turns off any
  custom allocator, and changing a global flag then running an incremental build rebuilds
  everything. A violation is instructions to hand-edit flags, a custom allocator left on under
  ASAN, or a stale-object mix after a flag change.
- **Applies when:** Make-based builds with a custom allocator, build-variant switches and vendored
  dependencies.
- **Don't apply when:** The build system already tracks flag changes (CMake, Bazel) or the project
  always uses the system allocator.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## INV: Invariants and assertions

### REDIS-INV-001: Check invariants with assertions that stay on in release builds (`serverAssert`/`serverAssertWithInfo` in server code, the library `assert` from `redisassert.h` in reusable modules), which report expression, file and line; put checks too costly or risky for production in a separate tier (`debugServerAssert`/`debugAssert`) compiled only with `DEBUG_ASSERTIONS` and built in CI; never use `<assert.h>`.

- **Rationale:** a violated invariant in a database is safer as a crash with a report than as silent
  corruption, so cheap checks are never compiled out; `likely()` and `redis_unreachable()` keep the
  passing path to one predicted branch. Walks and hot-path checks still get exercised because CI
  builds the debug tier.
- **Evidence:**
  - `src/server.h:881-884`: stated: "We can print the stacktrace, so our assert is defined this way", then `serverAssertWithInfo`, `serverAssert`, `serverPanic`; none tests `NDEBUG`.
  - `src/server.h:886-894`: stated: debug variants for "assertions that are too computationally expensive or dangerous to run during normal operations", empty without `DEBUG_ASSERTIONS`.
  - `src/redisassert.h:4-6`: stated: "should be included instead of "assert.h" inside libraries used by Redis"; `src/redisassert.h:23` always-on `assert`; `src/redisassert.h:29-33` `debugAssert`.
  - `src/config.h:167-178`: `redis_unreachable`, `likely`, `unlikely` with fallbacks.
  - Always-on uses: `src/server.c:1936`, `src/connection.c:50`, `src/socket.c:199`, `src/bio.c:267`; `src/multi.c:239`, `src/blocked.c:576`; `src/sds.c:113`, `src/dict.c:330`, `src/dict.c:437-438`; `src/t_list.c:274-275` ("Protect from converting when iterating"); `src/db.c:457`, `src/db.c:600`, `src/evict.c:503-504`, `src/kvstore.c:198-199`; `src/replication.c:287`, `:312`, `:443`, `:704`, `src/aof.c:1314`, `:1725`, `src/rdb.c:5292`.
  - Debug tier: `src/sds.c:154`, `src/dict.c:343`, `:430`, `src/quicklist.c:230`, `src/fwtree.c:73`, `src/rax.c:816` (a whole-tree re-walk compiled only under `DEBUG_ASSERTIONS`, used at `src/rax.c:850`); `src/db.c:111`, `:141`, `:819`; `src/object.c:81`, `:258`; `src/rdb.c:424`, `:1324`; `src/networking.c:2390`, `:2395`.
  - `.github/workflows/ci.yml:58`, `.github/workflows/daily.yml:67`, `:930`, `:977`, `:1080`: CI builds with `-DDEBUG_ASSERTIONS`.
  - Searches: `serverAssert` in 60 `src/*.c` files. Zero plain `assert(` in server.c, networking.c, object.c, db.c, t_string.c, t_list.c, t_set.c, t_hash.c, rdb.c, aof.c, replication.c, expire.c, evict.c, lazyfree.c, multi.c, blocked.c, pubsub.c, config.c (each has 2-118 `serverAssert`). Plain `assert(` in server-including files only in `REDIS_TEST` blocks (`src/t_zset.c:6045`, asserts from 6213) and in `src/fwtree.c:68` and `src/estore.c:73`, `:124`, which also include `redisassert.h`, so they get the always-on library macro. `#include <assert.h>` appears in `REDIS_TEST` blocks (`src/util.c:1536`, `src/t_zset.c:6046`) and, as exceptions, in production `src/mstr.c:10` and legacy `src/zipmap.c:60`.
- **Check:** is the assert macro unaffected by `NDEBUG`, and does it record expression and location?
  Do server files use `serverAssert*` and library files `redisassert.h`? Are O(n) or hot-path checks in
  the debug tier, and does some CI job build that tier? Violations: `<assert.h>` in production code, an
  invariant check that vanishes in release without being a deliberate debug-tier check, an O(n) walk
  inside an always-on assert on a hot path, or an assert on a condition a client can cause (that needs
  an error reply).
- **Applies when:** silent corruption is worse than downtime: databases, storage, anything persistent.
- **Don't apply when:** a crash is worse than continuing (code inside someone else's process); there
  return errors. Skip the debug tier if no CI build will ever compile it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-INV-002: End every dispatch over an internal type, encoding or kind with a final `else`/`default` that calls `serverPanic("Unknown ...")`.

- **Rationale:** an unknown encoding means memory corruption or a missing case; `serverPanic` logs
  "Guru Meditation" with `__FILE__:__LINE__`, starts the bug report and is followed by
  `redis_unreachable()`, so a new kind that a dispatcher forgot fails loudly on first use instead of
  misinterpreting memory or writing a bad file.
- **Evidence:**
  - `src/server.h:884`: `#define serverPanic(...) _serverPanic(__FILE__,__LINE__,__VA_ARGS__),redis_unreachable()`; `src/debug.c:1598-1621` `_serverPanic`.
  - `src/t_list.c:166-169`, `src/t_zset.c:1434`, `src/t_hash.c:2463`, `src/t_set.c:146`, `src/object.c:580`, `src/object.c:692` (`default: serverPanic("Unknown object type")`).
  - `src/networking.c:662` (reply object encoding), `src/networking.c:3838` (read-error code), `src/networking.c:3940-3941` (request type); `src/blocked.c:203-204`, `:262-263` if/else chains over `btype`, with `src/blocked.c:41-45` telling implementers which dispatchers to update.
  - `src/expire.c:187-188`, `src/evict.c:178`, `src/defrag.c:1312`, `:1382`.
  - `src/rdb.c:704`, `:767`, `:1255`, `:1319`, `:1376`, `:1796`, `:5576`; `src/aof.c:2307`, `:3133`; `src/replication.c:4091`.
  - `src/bio.c:222-223`, `src/server.c:1499-1500`.
  - Search (`rg -c 'serverPanic\("Unknown' src/*.c`): t_zset 33, t_hash 21, t_list 18, object 13, rdb 11, defrag 6, networking 3, aof 3, blocked 2, server 2, t_set 1, replication 1, evict 1.
- **Check:** every `switch` or if-chain over `->type`, `->encoding` or an internal enum ends in a
  panic branch. Violations: a silent `default: break;`, or a default that returns a neutral value or
  an error code for a state that cannot happen. A tag read from a file or the network is not internal:
  it gets a corruption report or error reply (REDIS-ERR-012) instead.
- **Applies when:** a closed set of internal variants is dispatched in many places.
- **Don't apply when:** the tag comes from untrusted input, the set is open by design, or the compiler
  proves exhaustiveness.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-INV-003: When an assertion is about a client request or a value object in scope, prefer `serverAssertWithInfo(c, o, expr)`, whose report logs the client's flags and arguments and the object's type, encoding and refcount, redacting user data and never dumping `o->ptr`.

- **Rationale:** a bare "expression is not true" rarely says which command or key caused it. The
  context dump logs `argv` with refcounts and object metadata, deliberately not the possibly freed
  `o->ptr`, and honours `hide-user-data-from-log` so crash logs are safe to share.
- **Evidence:**
  - `src/debug.c:1498-1537`: `_serverAssertPrintClientInfo`, with the `*redacted*` path.
  - `src/debug.c:1540-1556`: object info; raw content only under `UNSAFE_CRASH_REPORT`, disabled, with the reason stated.
  - `src/debug.c:1591-1596`: `_serverAssertWithInfo`.
  - Uses: `src/networking.c:3435`, `:3453`, `:3514` (parser state with the client); `src/multi.c:374`, `src/blocked.c:576`, `:591` (client and key); `src/object.c:936`, `:1077`, `src/t_list.c:216`, `src/t_set.c:564`, `src/t_zset.c:1440`, `src/t_zset.c:4100-4104` (type and entry checks); `src/db.c:630`, `:721`; `src/expire.c:827`; `src/rdb.c:517`, `:1807`.
- **Check:** asserts in command handlers, protocol parsing and type-layer entry points pass the
  client or object when one is in scope; the context dump redacts. This is a preference, not a
  universal habit: plain `serverAssert` type checks with an object in scope remain, for example
  `src/db.c:1034`, `src/object.c:443`, `src/defrag.c:633`. A crash dump that prints raw user values
  without a redaction switch is a violation.
- **Applies when:** a server processes requests and its crash reports may leave the organisation.
- **Don't apply when:** the code has no request or object context.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-INV-004: Run whole-structure consistency checks after every command through a runtime bitmask (`server.dbg_assert_flags`) tested under `unlikely()` in `call()`, switched on by DEBUG subcommands or a compile flag, and skipped while state is legitimately inconsistent.

- **Rationale:** incrementally maintained bookkeeping (key-size histograms, per-slot allocation
  sizes, stream stats) can only be checked against a full rescan; doing that after every command finds
  the first command that broke it, and a runtime toggle lets black-box tests arm it without a special
  build.
- **Evidence:**
  - `src/server.h:2867`, `:2870-2873`: the field and the `DBG_ASSERT_*` bits.
  - `src/server.c:4628-4630`: `if (unlikely(server.dbg_assert_flags)) dbgRunAssertions(c->db);`.
  - `src/db.c:243-268`: the dispatcher, stated triggers, skips during nested calls and loading.
  - `src/db.c:163-203`: scan-and-compare that panics printing both histograms.
  - `src/server.c:2492-2496`: on by default under `DEBUG_ASSERT_KEYSPACE`; `.github/workflows/daily.yml:245` a CI build with that flag.
  - `src/debug.c:748-765`: the `KEYSIZES-HIST-ASSERT` and `STREAM-STATS-ASSERT` toggles.
  - `tests/support/util.tcl:1387-1391`: `arm_stream_stats_assert`; `tests/unit/type/set-member-expire.tcl:316`: `r debug keysizes-hist-assert 1`.
- **Check:** derived counters or indexes have a recomputation check that tests can switch on at run
  time. Violations: derived bookkeeping with no verification hook, or a hook that needs a rebuild.
- **Applies when:** counters are updated incrementally on many code paths and must agree with the
  primary data.
- **Don't apply when:** even test suites cannot afford the check per operation, or the value is
  always computed fresh.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-INV-005: Protect a self-restructuring container during iteration: safe iterators and scans pause rehashing with a counter, and unsafe iterators take a state fingerprint that is asserted on release.

- **Rationale:** dict rehashes and compacts incrementally on ordinary operations; a safe iterator or
  scan callback must be able to mutate without entries moving, and misuse of an unsafe iterator should
  be caught instead of silently skipping or repeating entries.
- **Evidence:**
  - `src/dict.h:172-174`, `:178`: `pauserehash` and `pauseAutoResize` counters; `src/dict.h:249-253` pause/resume macros.
  - `src/dict.c:849-850`: "Entries must not move while rehashing is paused."
  - `src/dict.c:1697-1702`: a safe iterator pauses rehashing, an unsafe one takes a fingerprint.
  - `src/dict.c:1544-1550`: stated: a changed fingerprint "means that the user of the iterator performed forbidden operations"; `src/dict.c:1613` asserts it on release.
  - `src/dict.c:2212-2213`, `:2259`: scan pauses rehashing around the callbacks.
  - `src/kvstore.c:118-123`: kvstore will not free an empty dict while its rehashing is paused.
- **Check:** containers that restructure themselves on access have a pause mechanism used by
  iterators and callbacks, and a check for unsafe use. Violation: a self-rehashing container whose
  iterator gives no guarantee or check.
- **Applies when:** a container restructures itself incrementally during normal operations.
- **Don't apply when:** the container never moves elements once inserted.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-INV-006: Never store an empty aggregate: the operation that removes the last element deletes the key (with a `del` notification), and an empty aggregate found in input is discarded.

- **Rationale:** "key exists" and "collection non-empty" mean the same thing, which keeps EXISTS,
  TYPE, blocking pops and expiry simple.
- **Evidence:**
  - `src/t_list.c:800-806`: at length 0 the key is deleted and "del" fired.
  - `src/t_set.c:2273-2278`, `:2293-2295`: SREM.
  - `src/t_hash.c:5575-5577`, `:5591`: HDEL.
  - `src/t_zset.c:2382-2387`, `:2401-2403`: ZREM.
  - `src/t_list.c:1229-1230`: stated: "Recent versions of Redis delete keys of empty lists."
  - `src/expire.c:211`: stated: active expiry of fields/members removes the key "If the key has no more elements".
  - `src/rdb.c:4798-4799`, `:5272-5278`: the loader reports an empty aggregate as `RDB_LOAD_ERR_EMPTY_KEY` and skips it.
- **Check:** after every element removal, the length is tested and the key deleted at zero.
  Violation: a removal path that can leave a zero-length collection in the keyspace.
- **Applies when:** a store auto-creates collections on first insert.
- **Don't apply when:** empty collections are meaningful values in the data model.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-INV-007: Make persisted snapshots self-checking: a magic string and version first, and a trailing CRC64 verified on load, where zero means "checksum disabled".

- **Rationale:** the loader detects truncation, bit rot and wrong file types before trusting the
  data, and checksum cost can be skipped without a format change.
- **Evidence:**
  - `src/rdb.c:2165-2166`: magic `REDIS%04d` with the version; `src/rdb.c:2195-2199`: stated: CRC64 footer, "zero if checksum computation is disabled".
  - `src/rdb.c:4991-5001`: signature and version checked on load.
  - `src/rdb.c:5363-5380`: checksum compared; zero logged as "saved with checksum disabled"; mismatch reported as corruption.
  - `src/aof.c:1921-1925`: the AOF loader sniffs the `REDIS` signature to detect an RDB base.
- **Check:** binary persistence formats carry an identifying header and an integrity footer, and the
  loader checks both before declaring success.
- **Applies when:** files may be truncated, corrupted or confused with other formats.
- **Don't apply when:** the medium already guarantees integrity end to end.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

# redis merged rules: TYP, MAC, PRT, LIM

Evidence paths are relative to the redis checkout at 41eb2cb37. Every reference below was opened
and checked at that commit.

## CTL: Function shape and control flow

### REDIS-CTL-001: Open functions with guard clauses that return early for the no-op, trivial and invalid cases, cheapest first, so the main body runs unindented and can assume real work; the comment often says so ("return ASAP", "Nothing to do").

- **Rationale:** The preconditions read as a list at the top and the normal path is not nested; the common trivial case (already enough room, nothing to delete, empty container, no replicas) costs one comparison.
- **Evidence:**
  - `src/ae.c:185-187` `aeDeleteFileEvent` returns for an unregistered fd; `src/ae.c:371-372` "Nothing to do? return ASAP".
  - `src/socket.c:111`, `:185`, `:213`, `:232` one-line guards at the top of connection methods; `src/connection.h:352` `connUnbindEventLoop`.
  - `src/server.c:2948` no bind address, `src/server.c:5294` shutdown already initiated.
  - `src/sds.c:287-288` "Return ASAP if there is enough space left."; `src/sds.c:376-377` "Return ASAP if the size is already good."
  - `src/listpack.c:1466` and `src/listpack.c:1502` "Nothing to delete, return ASAP."; `src/dict.c:1083-1084` "dict is empty" return; `src/intset.c:127-141` empty set and out-of-range values handled before the binary search; `src/adlist.c:340` rotate returns for length <= 1.
  - `src/evict.c:403-406` "We may return ASAP if there is no need to compute the level"; `src/db.c:3157-3163` `expireIfNeeded` returns early on replicas (comment explains why).
  - `src/replication.c:681-691` `replicationFeedSlaves` returns ASAP when not a top-level master or when the current client is the master.
  - `src/t_set.c:3140-3141` SINTER "Return ASAP if there is an empty set".
  - Search: `return ASAP|nothing to do` (case-insensitive) hits 48 lines in 22 non-excluded files across all areas (e.g. `replication.c` 6, `networking.c` 5, `t_hash.c` 4); most mark an early return.
- **Check:** Look for long `if (ok) { ... }` blocks wrapping a whole function body, or a trivial case handled deep in a loop or after an allocation; those should be inverted into early returns at the top.
- **Applies when:** Functions with preconditions or a frequent no-work input.
- **Don't apply when:** Every early exit would need the same cleanup (use a single cleanup label instead), or the early test costs as much as the work.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-CTL-002: Write request admission as a flat sequence of checks, each ending in a call to one shared rejection function and `return`, before the single place where the request runs.

- **Rationale:** Every refusal goes through `rejectCommand*`, which flags the transaction, counts the rejection, aborts an EXEC and formats the error the same way (stripping CR/LF from user text so it cannot break the protocol); the order of checks is visible top to bottom.
- **Evidence:**
  - `src/server.c:4562-4596` `rejectCommand`, `rejectCommandSds`, `rejectCommandFormat`, the last with `sdsmapchars(s, "\r\n", "  ", 2)`.
  - `src/server.c:4828-4835` unknown command and arity; `src/server.c:4872-4884` auth and MULTI checks; `src/server.c:4967-4970` OOM; `src/server.c:5016-5029` min-replicas and read-only replica; `src/server.c:5083-5092` loading: each is check, `rejectCommand...`, `return C_OK;`.
  - Search: `processCommand` (`src/server.c:4766-5150`) calls `rejectCommand*` 20 times, and its only direct `addReply` is the `QUEUED` reply at `src/server.c:5142`; no other file calls `rejectCommand*`.
- **Check:** In a request dispatcher, every refusal uses the shared reject helper and returns immediately. A violation is a check that builds its own error reply or continues after rejecting.
- **Applies when:** A request passes many independent admission rules.
- **Don't apply when:** Rejection needs per-check cleanup that a shared helper cannot do.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-CTL-003: When a loop body can modify the structure being iterated, use a safe iterator, swap in a fresh container before draining the old one, or re-look up the container and pop one item each step; comment why where the hazard is not obvious.

- **Rationale:** serving one client can block, unblock or free others and push new work, and a key callback can add or delete entries; a plain iterator over a mutating container is a use-after-free. dict makes the contract explicit and catches misuse of unsafe iterators.
- **Evidence:**
  - `src/dict.h:182-185` states the contract: a safe iterator allows `dictAdd`, `dictFind` and other calls while iterating, an unsafe one only `dictNext`; `src/dict.c:1544-1549` unsafe iterators record a fingerprint and assert it is unchanged on release (`src/dict.c:1613`).
  - `src/blocked.c:366-371` swaps `server.ready_keys` for a fresh list before running the old one, explaining that handlers may push new elements.
  - `src/blocked.c:629-646` bounded count, re-lookup each iteration ("may have removed all blocked clients and freed the list"), rotate before reprocessing.
  - `src/multi.c:474` safe iterator over watched keys, and `src/multi.c:505-507` explains why `unwatchAllKeys` is not called inside the loop ("can lead to use-after-free").
  - `src/pubsub.c:662` and `src/pubsub.c:702` safe iterators while unsubscribing removes entries.
  - `src/iothread.c:652-656` pops one client at a time "to guarantee reentrancy safety".
  - `src/db.c:2680` and `src/db.c:2698` safe iterators over `blocking_keys` while `signalKeyAsReady` and unblocking run (no comment: the exception to "comment why").
- **Check:** loops whose body can delete from or append to the iterated container, directly or through callbacks, use one of these patterns. Violation: a plain (unsafe) iterator or a cached `next` pointer over a container the body changes.
- **Applies when:** callbacks inside a loop can change the collection.
- **Don't apply when:** the body is provably read-only on the collection (an unsafe iterator is cheaper and its misuse is caught).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-CTL-004: Parse a command's optional arguments in one loop over `c->argv` that matches each keyword with `strcasecmp`, checks that a value follows before consuming it, rejects conflicting options in the same test, and ends in an `else` that replies with a syntax error and returns.

- **Rationale:** options may come in any order; unknown, truncated or conflicting options are always rejected the same way, with no separate validation pass.
- **Evidence:**
  - `src/t_list.c:1022-1050` LPOS: `moreargs = (c->argc-1)-j`, `strcasecmp`, `&& moreargs` on value options, final `shared.syntaxerr`.
  - `src/t_string.c:1451-1470` LCS, same shape, final syntax error.
  - `src/t_string.c:303-313` comment on mutual exclusion by testing the flags already set, "A bit ugly - but concise", applied in the SET option loop from `src/t_string.c:314`; `src/t_string.c:1052-1075` INCREX rejects BYINT with BYFLOAT inside the keyword test.
  - `src/object.c:1870-1886` MEMORY USAGE SAMPLES.
  - `src/db.c:1934-1978` SCAN options (`j = c->argc - i`, `j >= 2` before a value), final syntax error.
  - `src/networking.c:4883-4886` CLIENT TRACKING options with `moreargs`; `src/server.c:6242-6262` COMMAND LIST FILTERBY with `moreargs == 2`, final syntax error.
  - Search: the `moreargs` idiom appears in `networking.c` (14 lines), `t_list.c` (6), `t_set.c` (6), `t_string.c`, `t_zset.c`, `server.c` (2 each).
- **Check:** each option parser has a terminal `else` that replies with a syntax error and returns; value-taking options check that a value follows; mutually exclusive options are rejected in the keyword test. A violation is a parser that ignores unknown keywords, reads `argv[j+1]` without a bound check, or validates conflicts afterwards in scattered places.
- **Applies when:** commands take keyword options in free order.
- **Don't apply when:** a generated parser exists (here the JSON command schema is documentation, not a parser).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-CTL-005: Drive a non-blocking multi-step protocol with one re-entrant handler over a documented state enum: each step acts, sets the next state and returns, optional steps are skipped by advancing the state, an unexpected state is logged or panics as a state-machine error, and error replies to optional requests are logged as non-critical while transient refusals and "not supported" lead to retry and fallback respectively.

- **Rationale:** the event loop calls the same handler on each readable/writable event; the state variable records progress across calls so no step blocks. A newer replica must interoperate with older masters that do not know newer REPLCONF options, and must not give up permanently when the master is only loading.
- **Evidence:**
  - `src/server.h:574-592` `repl_state` enum with a comment per state and "Handshake states, must be ordered".
  - `src/replication.c:3187-3199` CONNECTING: send PING, set RECEIVE_PING_REPLY, return.
  - `src/replication.c:3308-3309`, `:3341-3342`, `:3359-3360` optional steps skipped by moving the state forward when not configured.
  - `src/replication.c:3327-3338`, `:3363-3373`, `:3406-3415` "(Non critical) Master does not understand REPLCONF ..." logged at NOTICE, then the state advances.
  - `src/replication.c:3435-3441` "state machine error" check before the final step.
  - `src/replication.c:3140-3147` `-NOMASTERLINK`/`-LOADING` give `PSYNC_TRY_LATER`; `src/replication.c:3149-3160` other errors give `PSYNC_NOT_SUPPORTED`; `src/replication.c:3482-3488` falls back to `SYNC`.
  - Second instance: `src/server.h:596-603` `repl_rdb_channel_state` enum; `src/replication.c:4064-4091` `rdbChannelFullSyncWithMaster` switches on it, sets the next state per step and panics on an unknown state.
- **Check:** asynchronous protocol code keeps progress in an explicit enum, not in nested callbacks or blocking reads; each branch sets the next state before returning; every request is classified as required or optional, and an unknown-command error on an optional one leaves the session alive.
- **Applies when:** a handshake has several request/reply rounds over a non-blocking connection, especially between peers of different versions.
- **Don't apply when:** the exchange can block (a separate thread or a one-shot tool), or both ends are always deployed together.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## STA: State and reentrancy

### REDIS-STA-001: Keep process-wide state in fields of the one global `server` struct, read and written directly as `server.field`; give reusable infrastructure and data-structure modules an explicit context object (`aeEventLoop *`, `dict *`, `kvstore *`) instead.

- **Rationale:** The server is one process with one dataset, so one struct holding all runtime
  state is simpler than threading a context through every call chain, and it is the single place
  INFO, CONFIG and the cron read from. The reusable layers stay instantiable and testable because
  they take their state as a parameter.
- **Evidence:**
  - `src/server.h:2175` `struct redisServer {`; `src/server.h:3359` `extern struct redisServer
    server;`; `src/server.c:86` `struct redisServer server; /* Server global state */`.
  - `src/ae.h:79-93` `aeEventLoop` holds all event-loop state and every prototype at
    `src/ae.h:96-116` takes it; the server keeps its one loop in `server.el`
    (`src/server.c:3174`) and passes it in (`src/bio.c:155`).
  - `src/dict.c:944` `dictAdd(dict *d, ...)` and `src/kvstore.c:196` `kvstoreCreate(...)` /
    `src/kvstore.c:837` `kvstoreDictFind(kvstore *kvs, ...)`: containers take their instance.
  - `src/networking.c:318` queues onto `server.clients_pending_write` directly.
  - `src/rdb.c:4811-4822` `loadingSetFlags` sets `server.loading*` fields directly;
    `src/aof.c:1455` `flushAppendOnlyFile(int force)` takes no context and works on
    `server.aof_*` fields.
  - Private bookkeeping that must outlive one call stays file- or function-static instead:
    `src/aof.c:43-46` (`tempIncAofStartReplOffset`, `aof_cmd_duration_at_rewrite`),
    `src/childinfo.c:52-57` CoW statistics, `src/replication.c:3169` `no_compress_checksum`
    across handshake calls (see REDIS-STA-009).
- **Check:** New server-level state is a field in `struct redisServer`; library code takes a
  context pointer. A violation is a second "global context" struct, a context parameter added to a
  single-instance server subsystem, or a reusable library reading `server.` (`src/connection.c`
  and `src/rio.c` include `server.h`; `src/dict.c`, `src/ae.c`, `src/sds.c`, `src/kvstore.c` have
  no `server.` reference: `rg -c '\bserver\.'` over ae/anet/dict/sds/adlist/rax/listpack/
  quicklist/intset/zmalloc/kvstore/monotonic finds none).
- **Applies when:** A single-instance service with one main thread.
- **Don't apply when:** Several instances must coexist in one process, or the code is a library.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-002: Let signal handlers only record what happened (an atomic flag, the signal number, an async-signal-safe log line), and let the periodic cron do the actual work.

- **Rationale:** Shutdown involves saving, logging and freeing, none of which is safe inside a
  handler; the cron runs the same work on the main thread at a safe point.
- **Evidence:**
  - `src/server.c:7855-7857` `sigShutdownHandler` ends with `serverLogRawFromHandler(...)`,
    `atomicSet(server.shutdown_asap, 1)`, `atomicSet(server.last_sig_received, sig)`.
  - `src/server.c:1684-1700` serverCron: "shutting down here in a safe way, as it is not ok doing
    so inside the signal handler", reading `last_sig_received` to pick the shutdown flags.
  - `src/server.c:1961-1968` the same during loading, in `whileBlockedCron`.
  - `src/server.c:201-245` a separate async-signal-safe logger (`serverLogRawFromHandler`,
    `vsnprintf_async_signal_safe`) exists for handlers.
- **Check:** Handlers for control signals contain only atomic stores, handler-safe logging and the
  "insist" exit. A violation is `malloc`, buffered I/O or a save call in a handler. Exceptions the
  code makes deliberately: the second-SIGINT path exits at once after unlinking the temp RDB
  (`src/server.c:7847-7850`), and the crash handlers in `src/debug.c` (SIGSEGV etc.) do heavy
  reporting because the process is dying anyway.
- **Applies when:** Any POSIX program with signal handlers.
- **Don't apply when:** The runtime delivers signals on a normal thread (`signalfd`, a language
  runtime that queues them).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### REDIS-STA-003: Hand results from worker threads to the main thread through a mutex-protected list, and wake the event loop by writing one byte to a non-blocking pipe registered as a readable file event.

- **Rationale:** The main thread never blocks waiting for workers; the pipe folds the notification
  into the normal poll, and a full pipe is harmless because one pending byte already guarantees a
  wake-up. Callbacks run after the lock is dropped.
- **Evidence:**
  - `src/bio.c:75-80` completion list, its mutex and `job_comp_pipe`; `src/bio.c:145` pipe
    created `O_NONBLOCK`; `src/bio.c:155-158` read end registered with `aeCreateFileEvent`.
  - `src/bio.c:353-360` worker appends under the lock, then writes `"A"`, ignoring a full pipe.
  - `src/bio.c:431-460` main thread drains the pipe, swaps the list out under the lock, runs the
    callbacks outside it.
  - `src/server.c:3301-3307` the same pipe registration for module threads; writers at
    `src/module.c:2559` (module code, excluded from the set but the same pattern).
- **Check:** Cross-thread hand-off into the event loop uses a queue plus a loop-integrated
  wake-up, and callbacks run after the lock is released. A violation is the main thread polling a
  shared flag or holding the lock while running callbacks.
- **Applies when:** An event-loop program uses helper threads.
- **Don't apply when:** The platform has a native loop wake-up (`eventfd`) you prefer; the shape
  stays the same.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### REDIS-STA-004: Bracket every reentrant call with paired bookkeeping: save the previous global value (`server.current_client`, `server.executing_client`, a temporary client flag) and restore it afterwards, clearing a flag only if it was not already set, or raise a nesting or reference counter before and lower it after.

- **Rationale:** `call()` recurses (MULTI/EXEC, unblock reprocessing, nested commands) and
  callbacks re-enter the loop; restoring the saved value rather than resetting to a constant keeps
  the outer call's context intact.
- **Evidence:**
  - `src/server.c:4232-4233` and `src/server.c:4553` `call()` saves and restores
    `server.executing_client`; `src/server.c:4324-4329` the same for `allowed_propagate_targets`;
    `src/server.c:4230` with `src/server.c:4482-4486` restores propagation flags "since call() can
    be executed recursively".
  - `src/server.c:1453-1465` `enterExecutionUnit`/`exitExecutionUnit` nesting counter;
    `src/server.c:1912-1923` `blockingOperationStarts`/`Ends` nesting counter.
  - `src/ae.c:336-338` `te->refcount++`/`--` around `timeProc`; `src/socket.c:188-190`
    `connIncrRefs`/`connDecrRefs` around the accept handler.
  - `src/networking.c:3715-3716` and `src/networking.c:3732` save/restore
    `server.current_client`, with the reason at `src/networking.c:3725-3731`.
  - `src/blocked.c:752-753` set, restored on the early-error exit at `src/blocked.c:758` and at
    the end at `src/blocked.c:773`; again at `src/blocked.c:783-784`/`src/blocked.c:796`.
  - `src/multi.c:161-164` / `src/multi.c:266-267` EXEC sets `CLIENT_DENY_BLOCKING` and clears it
    only `if (!(old_flags & CLIENT_DENY_BLOCKING))`; `src/multi.c:171-174` / `src/multi.c:269-272`
    save and restore argv/argc/cmd.
  - `src/pubsub.c:272` and `src/pubsub.c:281` `old_flags` around `CLIENT_PUSHING` (12
    `old_flags` uses in pubsub.c, six helpers); `src/tracking.c:261-262` and `src/tracking.c:320`.
  - `src/db.c:1364-1365` saves `server.current_client` before completing a lazy-freed command;
    `src/expire.c:44-50` execution unit around one active expiry.
  - `src/debug.c:1102-1107` a DEBUG push reply uses the same `old_flags` pattern.
- **Check:** Every global set for the duration of a call is restored to its prior value on every
  exit, including early error returns, and every counter increment has a matching decrement. A
  violation is `server.x = NULL` at the end of a function that may be nested, or
  `flags |= X; ...; flags &= ~X;` without remembering the prior state.
- **Applies when:** Code can be re-entered through callbacks or recursion and keeps context in
  globals or shared flag words.
- **Don't apply when:** The call provably cannot nest, or a language construct (RAII guard,
  `finally` restoring the saved value) scopes the mode.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-005: Use relaxed memory ordering for atomic counters and flags by default, and ask for stronger ordering by name (`atomicGetWithSync`, `atomicSetRelease`, `atomicExchangeAcquire`) only where another thread depends on it.

- **Rationale:** Statistics and flags need atomicity, not ordering; spelling out the stronger forms
  marks the few places where ordering matters, and `atomicIncrGetSingleWriter` documents the
  single-writer shortcut that avoids a locked instruction.
- **Evidence:**
  - `src/atomicvar.h:100-110` the default macros (`atomicIncr`, `atomicGet`, `atomicSet`, ...) use
    `memory_order_relaxed`; `src/atomicvar.h:111-123` the explicitly named `WithSync`, `Release`
    and `Acquire` forms.
  - `src/atomicvar.h:206-222` `atomicIncrGetSingleWriter` with its "SAFETY: the caller MUST
    guarantee that no other thread ever writes" comment.
  - `src/server.c:2135` `atomicSetWithSync(server.running, 0)` where IO threads depend on the
    ordering, against `src/server.c:1644-1647` relaxed `atomicGet` of the network byte counters.
- **Check:** Stronger orderings appear only with a reason nearby; counters use the relaxed form. A
  violation is sequentially consistent operations everywhere "to be safe", or a relaxed store used
  to publish data another thread reads.
- **Applies when:** Code shares counters and flags across threads.
- **Don't apply when:** The team cannot review memory-ordering arguments; use locks instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### REDIS-STA-006: Queue work that is unsafe or wasteful to do mid-command on a server list or flag, and drain it at a fixed point in `beforeSleep`.

- **Rationale:** Finishing a command must not trigger arbitrary nested work (socket writes, frees
  of other clients, re-execution); deferring it to one point before the loop sleeps also batches
  syscalls and groups requests from one loop iteration.
- **Evidence:**
  - `src/blocked.c:174-181` `queueClientForReprocessing` onto `server.unblocked_clients` ("at a
    safe time", comment at `src/blocked.c:158-173`); drained via `blockedBeforeSleep`
    (`src/blocked.c:826`), called from `src/server.c:2048`.
  - `src/networking.c:295-319` `putClientInPendingWriteQueue` flags the client and links it so the
    write happens "before re-entering the event loop"; `src/networking.c:2525` `freeClientAsync`
    queues onto `server.clients_to_close`; both drained by `handleClientsWithPendingWrites()` and
    `freeClientsInAsyncFreeQueue()` in `beforeSleep` (`src/server.c:1996`, the calls at
    `src/server.c:2154` and `src/server.c:2167`).
  - `src/blocked.c:546-552` keys made ready go onto `server.ready_keys`;
    `src/tracking.c:414-419` invalidations aimed at the executing client go onto
    `tracking_pending_keys`; `src/tracking.c:335-339` broadcast keys are sent "when we return to
    the event loop".
  - `src/replication.c:4920-4926` `replicationRequestAckFromSlaves` only sets
    `server.get_ack_from_slaves` so one GETACK covers all WAIT callers "in a given event loop
    iteration"; `src/replication.c:60-74` the master client is queued "for a safe point in
    beforeSleep"; `src/server.c:2101-2106` the AOF buffer filled during commands is written there
    too.
- **Check:** Side effects on other clients, on sockets or on replicas during command execution go
  through a flag plus list (or a flag) and the drain is called from `beforeSleep`. A violation is
  writing to a socket or freeing another client inline from command code.
- **Applies when:** A single-threaded event loop interleaves command execution and IO.
- **Don't apply when:** Each request runs in isolation with no shared loop.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-007: Pair each client work queue with a "client is in this list" flag tested before linking, and keep the server-wide counters in step with the flag transitions.

- **Rationale:** The flag makes enqueue idempotent in O(1), and the counters answer "is anyone
  blocked / subscribed / tracking / watching" in O(1) for fast paths and INFO.
- **Evidence:**
  - `src/blocked.c:177-180` `CLIENT_UNBLOCKED`; `src/networking.c:306-318`
    `CLIENT_PENDING_WRITE`; `src/timeout.c:101-102` and `src/timeout.c:108-109`
    `CLIENT_IN_TO_TABLE` set on insert, tested and cleared on remove.
  - Counters inside the transitions: `src/pubsub.c:407-418` `pubsub_clients` with `CLIENT_PUBSUB`;
    `src/tracking.c:167` and `src/tracking.c:75-76` `tracking_clients` with `CLIENT_TRACKING`;
    `src/blocked.c:82-85` and `src/blocked.c:210-212` `blocked_clients` and
    `blocked_clients_by_type` with `CLIENT_BLOCKED`; `src/multi.c:327` and `src/multi.c:387`
    `watching_clients` keyed on the watched-key list becoming non-empty / empty.
  - `src/server.c:6881-6884` the counters exposed in INFO.
- **Check:** Each queue has a membership flag set on link and cleared on unlink, and each counter
  change sits inside a flag transition. A violation is a client linked twice or a counter changed
  without a flag check. (kvstore keeps a similar membership marker for its rehashing list,
  `src/kvstore.c:150-151` / `src/kvstore.c:165-167`, but without the test-before-link step, so the
  rule is held to the client layer.)
- **Applies when:** Objects move in and out of several work queues.
- **Don't apply when:** The queue is a set that already rejects duplicates cheaply.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-008: Before the main thread touches a client, check which thread owns it (`c->running_tid`) and fetch it back, pause its IO thread around the access, or defer to the owner; shared fields that the main thread reads while an IO thread runs the client get `io_`-prefixed copies the IO thread writes instead.

- **Rationale:** A client is owned by exactly one thread at a time; explicit ownership hand-off
  and duplicated fields avoid locks on the hot path.
- **Evidence:**
  - `src/networking.c:2313-2316` `freeClient` fetches the client from its IO thread first;
    `src/networking.c:2505-2517` `freeClientAsync` pauses the IO thread or enqueues the client to
    main.
  - `src/tracking.c:284-287` and `src/tracking.c:323-330` pause the owning IO thread while
    writing another client's buffer, then resume.
  - `src/iothread.c:398-417` only the main thread may pause/resume, and pauses nest;
    `src/iothread.c:430` asserts it.
  - `src/networking.c:3311-3320`, `src/networking.c:4181-4195` an IO-thread-owned client writes
    `io_repl_ack_time`, `io_lastinteraction`, `io_read_reploff`; `src/iothread.c:51-72` copies them
    back on hand-off to main.
  - `src/networking.c:4012-4016` an IO thread does not run the command; it flags the client and
    hands it to main.
- **Check:** Client access outside its owner thread is preceded by an ownership test and a
  pause/fetch, and pauses are paired with resumes. A violation is reading or writing a client's
  buffers or flags from main while `running_tid` names an IO thread, or an IO thread writing a
  field the main thread reads concurrently without an `io_` copy.
- **Applies when:** Objects migrate between threads without per-object locks.
- **Don't apply when:** Objects are protected by their own mutex or are immutable.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-009: Keep module-level state file-static, exposed only through setter or getter functions, and keep the resume position of incremental background work in function- or file-static variables so each call continues where the last stopped.

- **Rationale:** Each module has a few process-wide knobs and counters (resize policy, hash seed,
  OOM handler, lazy-free counts); accessor functions give one place to change and audit them and
  keep headers free of mutable globals. Cron-driven jobs get a small slice each tick, and a static
  cursor spreads work fairly across databases and slots without a separate state object.
- **Evidence:**
  - `src/dict.c:203` `static redisAtomic dictResizeEnable dict_can_resize` with
    `dictSetResizeEnabled` at `src/dict.c:2399`; `src/dict.c:279` `dict_hash_function_seed` with
    `dictSetHashFunctionSeed` at `src/dict.c:281`.
  - `src/zmalloc.c:235` static `zmalloc_oom_handler` with `zmalloc_set_oom_handler` at
    `src/zmalloc.c:685`; `src/quicklist.c:52` `packed_threshold` with
    `quicklistSetPackedThreshold` at `src/quicklist.c:55`; `src/rax.c:49` `raxDebugMsg` with
    `raxSetDebugMsg` at `src/rax.c:54`.
  - Search: the only `extern` in `sds.h`, `adlist.h`, `intset.h`, `dict.h`, `zmalloc.h`,
    `util.h`, `listpack.h`, `quicklist.h`, `rax.h`, `kvstore.h`, `ebuckets.h`, `estore.h` is
    `src/sds.h:18` `extern const char *SDS_NOINIT`, a constant sentinel.
  - `src/lazyfree.c:9-10` static atomic counters read only through
    `lazyfreeGetPendingObjectsCount`/`lazyfreeGetFreedObjectsCount`/`lazyfreeResetStats`
    (`src/lazyfree.c:109-125`).
  - `src/connection.c:30` static `connTypes[]` changed only through `connTypeRegister`
    (`src/connection.c:32`).
  - Resume points: `src/expire.c:318-322` "This function has some global state in order to
    continue the work incrementally across calls" (`current_db`, `timelimit_exit`,
    `last_fast_cycle`); `src/expire.c:245-253` `currentDb`, `currentSlot`,
    `activeExpirySequence`; `src/evict.c:581` `static unsigned int next_db`;
    `src/server.c:1374-1378` `resize_db`/`rehash_db` so the cron can "start from the successive
    in the next cron loop"; `src/defrag.c:76` file-static `struct DefragContext defrag`.
- **Check:** Grep library headers for non-const `extern` variables and modules for non-static
  globals other modules assign; check incremental jobs keep a cursor. A violation is a global flag
  other modules write directly, an incremental job that restarts from the beginning each tick, or
  hidden statics in a function that can run concurrently.
- **Applies when:** Modules need process-wide configuration, or single-threaded periodic work must
  be spread across calls.
- **Don't apply when:** The state is per instance (it belongs in the instance struct) or the
  function must be reentrant or thread-safe.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-010: End every keyspace write that changed something with the same epilogue, `keyModified(...)`, `notifyKeyspaceEvent(...)` and `server.dirty += <changes>`, skip it when nothing changed, and null the local value pointer with `KSN_INVALIDATE_KVOBJ` after notifications where a handler may reallocate it.

- **Rationale:** WATCH, client-side caching, LRM timestamps, keyspace subscribers and the
  save-trigger counter all learn of every change, and only of real changes; a uniform tail makes a
  missing call stand out. A notification handler can replace the stored object, so a local pointer
  must not be used after it.
- **Evidence:**
  - `src/db.c:1253-1259` `keyModified` bundles the LRM update, `touchWatchedKey` and
    `trackingInvalidateKey`.
  - `src/t_string.c:628-639` SETRANGE runs the epilogue only inside `if (value_len > 0)`.
  - `src/t_list.c:508-522` push (`dirty` per element, `keyModified`, notify);
    `src/t_list.c:594-601` LINSERT only `if (inserted)`.
  - `src/t_set.c:2245-2252` SADD notifies only `if (added)` and adds `added` to dirty.
  - `src/t_zset.c:2335` `server.dirty += (added+updated)` and `src/t_zset.c:2352-2356`
    `keyModified`/notify only `if (added || updated)`.
  - `src/t_hash.c:5585-5592` HDEL, with `KSN_INVALIDATE_KVOBJ(o)` after the notification.
  - `src/expire.c:853-856` EXPIRE and `src/expire.c:931-935` PERSIST, each with
    `KSN_INVALIDATE_KVOBJ`; `src/db.c:1482-1486` DEL only `if (deleted)`; `src/db.c:3015-3016`
    implicit deletes (expire/evict) fire the event and `keyModified` too.
  - `src/server.h:4428-4434` the macro and why it exists; `src/t_string.c:1368-1373` comment
    and two invalidations. Search: `KSN_INVALIDATE_KVOBJ` is used in t_hash.c (7), db.c (4),
    expire.c (2), t_string.c (2).
  - Search counts of `keyModified(` / `notifyKeyspaceEvent`: t_list 10/13, t_set 15/29, t_hash
    12/30, t_string 11/19, t_zset 8/14, db.c 11/16.
- **Check:** Every keyspace mutation in a command is followed by all three calls, and no-op paths
  call none; in functions that use the macro, no use of the local `kvobj *` follows a
  notification. Deliberate exception: `DEBUG POPULATE` calls only `keyModified`
  (`src/debug.c:1021`), as test scaffolding.
- **Applies when:** Several subsystems observe writes.
- **Don't apply when:** There is a single consumer that can diff state itself, or notifications
  are queued and delivered after the command.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-011: Propagate time-dependent, random or implicit effects as explicit deterministic commands: rewrite relative TTLs to absolute `PXAT`/`PEXPIREAT`, blocking and random variants to the operation that actually ran, float results to a `SET` of the value, and implicit deletions to `DEL`/`UNLINK`.

- **Rationale:** Replicas and AOF replay run at another time and with another random state, so
  they must receive the resolved effect, not the request; replicas wait for the master's DEL
  rather than expiring on their own clock.
- **Evidence:**
  - `src/t_string.c:193-207` SET EX/PX becomes `SET ... PXAT <absolute ms>`;
    `src/t_string.c:534-537` GETEX becomes `PEXPIREAT`; `src/t_string.c:1000-1005` INCRBYFLOAT
    becomes `SET key value KEEPTTL` ("differences in float precision or formatting").
  - `src/t_list.c:1356-1359` BLPOP/BRPOP becomes LPOP/RPOP; `src/t_list.c:1687-1696` BLMOVEM
    becomes `LMOVEM ... EXACTLY n`; `src/t_set.c:2772-2773` SPOP becomes SREM of the popped
    member; `src/t_hash.c:5150-5157` HINCRBYFLOAT becomes HSETEX KEEPTTL.
  - `src/db.c:3038-3071` `propagateDeletion`: "the key deletion is centralized in one place",
    forced to AOF and replicas.
  - `src/expire.c:830-832` an already-past EXPIRE is replicated as DEL/UNLINK;
    `src/expire.c:840-851` others rewritten to `PEXPIREAT` with an absolute time.
  - `src/db.c:3156-3177` replicas return `KEY_EXPIRED` without deleting, waiting for the
    master's synthesized DEL; `src/expire.c:668-676` an already-expired EXPIRE from the master is
    kept, not turned into a delete.
  - `src/aof.c:3136-3141` AOF rewrite emits expiries as absolute `PEXPIREAT`.
- **Check:** Commands with relative expiries, random choices, blocking variants or float results
  call `rewriteClientCommandVector`/`rewriteClientCommandArgument` (or `alsoPropagate`) on the
  success path; deletions done by maintenance go through `propagateDeletion`. A violation is such
  a command propagated verbatim.
- **Applies when:** State is replicated or logged by replaying operations.
- **Don't apply when:** Replication ships state, not operations.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-012: Bracket every mutation of a stored value with the derived-statistics updates: read `kvobjAllocSize(o)` before and call `updateSlotAllocSize(..., oldsize, kvobjAllocSize(o))` after when `server.memory_tracking_enabled`, and call `updateKeysizesHist(db, type, oldlen, newlen)` with -1 for a created or deleted key.

- **Rationale:** Per-slot memory and key-size histograms are maintained incrementally instead of
  by scanning, so every size change must report itself.
- **Evidence:**
  - `src/t_list.c:503-525` push: size before, histogram and size after.
  - `src/t_set.c:2226-2230` SADD conversion bracket; `src/t_set.c:2296-2298` SREM,
    `newSize = -1; /* removed */`.
  - `src/t_hash.c:4223-4232` HSETNX.
  - `src/t_zset.c:2304-2308` ZADD; `src/t_zset.c:2403` `newlen = -1; /* means key got deleted */`.
  - `src/t_string.c:630-634` SETRANGE.
  - `src/db.c:472-474` adding a key reports `-1` as the old length and size.
  - Search counts of `if (server.memory_tracking_enabled`: t_list 24, t_set 38, t_hash 41,
    t_zset 32, t_string 4.
- **Check:** Each in-place change to `o->ptr` sits between a size read and an
  `updateSlotAllocSize`; each length change calls `updateKeysizesHist`.
- **Applies when:** Statistics must be exact and cheap to read.
- **Don't apply when:** Sampling or periodic recomputation is acceptable.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### REDIS-STA-013: Decide time-relative questions inside a command (is the key expired, what is the TTL, what base does a relative TTL or timeout add to) against the command's frozen logical time from `commandTimeSnapshot()`, not a fresh clock read.

- **Rationale:** A key must not expire half-way through a command or script; otherwise two
  accesses in one command see different worlds and the propagated stream diverges from what ran.
- **Evidence:**
  - `src/server.c:264-281` doc: "The time the command started is the logical time it runs ...
    we pretend that time freezes"; `src/server.c:1453-1459` `enterExecutionUnit` sets
    `server.cmd_time_snapshot` once at the outermost level.
  - `src/db.c:3082` `keyIsExpired` uses `commandTimeSnapshot()`.
  - `src/expire.c:676` already-expired check, `src/expire.c:863` EXPIRE base time,
    `src/expire.c:896` TTL.
  - `src/t_string.c:258` relative SET/GETEX expiry base; `src/t_set.c:694` member expiry. Search:
    18 uses in t_hash.c, 10 in t_set.c.
  - `src/timeout.c:185` blocking-command timeouts take the same base.
- **Check:** Expiry, TTL or relative-time logic inside command execution that calls `mstime()` or
  `time()` directly. Deliberate exception: background jobs outside a command use the real clock
  (`src/expire.c:421` active expire uses `mstime()`).
- **Applies when:** A request may touch the same time-dependent state more than once, or its
  effects are replayed elsewhere.
- **Don't apply when:** The work runs outside any request.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-014: Pause work that dirties many memory pages (LRU/LFU updates, rehashing, resizing, defrag) while a fork child is alive.

- **Rationale:** RDB/AOF children share pages copy-on-write; touching many pages in the parent
  multiplies memory use.
- **Evidence:**
  - `src/db.c:333-340` no LRU/LFU update "if we have a saving child, as this will trigger a copy
    on write madness".
  - `src/server.c:1370-1373` no rehashing with a child, "as will cause a lot of copy-on-write of
    memory pages"; `src/server.c:807-820` `updateDictResizePolicy` forbids or avoids resizing with
    a child.
  - `src/dict.c:192-202` the dict library's resize switch exists for this: "we use copy-on-write
    and don't want to move too much memory around when there is a child".
  - `src/defrag.c:2147-2151` defrag polls until the child completes; `src/defrag.c:2305-2307` no
    new cycle starts.
- **Check:** Bulk in-place mutation in a forking server with no `hasActiveChildProcess()` check.
- **Applies when:** The process forks for snapshots and relies on copy-on-write.
- **Don't apply when:** Snapshots are not fork-based.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-015: Wrap writes the server makes outside `call()` (active expiry, eviction, field and member expiry) in `enterExecutionUnit`/`exitExecutionUnit` and call `postExecutionUnitOperations()` after each one, the same bracket `call()` uses.

- **Rationale:** These writes are not inside `call()`, so nothing else would flush their
  propagated DELs and post-unit jobs; flushing per deletion keeps them from being wrapped in a
  MULTI/EXEC with unrelated work.
- **Evidence:**
  - `src/server.c:4291` and `src/server.c:4616` `call()` itself enters a unit and runs
    `postExecutionUnitOperationsEx`; `src/server.c:4137-4152` the post step returns while nested,
    then fires jobs and propagates.
  - `src/expire.c:44-52` around one actively expired key; `src/evict.c:742-748` around one
    evicted key.
  - `src/db.c:3048-3056` doc for callers outside `call()`: "the caller must remember to call
    postExecutionUnitOperations, preferably just after a single deletion batch".
  - `src/t_hash.c:6249-6256` and `src/t_set.c:784-789` propagation of an expired hash field or set
    member.
  - `src/expire.c:227-233` explains why the sub-key expiry walk deliberately has no unit around it
    but still drains afterwards.
- **Check:** A background path that calls `propagateDeletion`/`alsoPropagate` without a following
  `postExecutionUnitOperations()`.
- **Applies when:** Side effects are batched per command and some writes run outside commands.
- **Don't apply when:** Every write happens inside the command dispatcher.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-016: Allow at most one fork child at a time: test `hasActiveChildProcess()` before forking, and when busy set a `*_scheduled` flag for the cron to start the work later rather than queueing or failing silently.

- **Rationale:** Two children would double copy-on-write memory and disk I/O; the scheduled flag
  keeps the request alive without blocking.
- **Evidence:**
  - `src/rdb.c:2355` and `src/rdb.c:5619` refuse to fork while a child is active;
    `src/aof.c:3341` the same for AOF rewrite.
  - `src/aof.c:1317-1318` `aof_rewrite_scheduled = 1` when another child exists;
    `src/rdb.c:5814-5818` BGSAVE SCHEDULE sets `rdb_bgsave_scheduled`.
  - `src/replication.c:1437-1443` replication BGSAVE is delayed while another child is active.
  - `src/server.c:1741` and `src/server.c:1884-1891` serverCron starts the scheduled rewrite or
    save once no child runs.
- **Check:** Every fork site checks for a running child and has an explicit deferral path.
- **Applies when:** Background jobs compete for memory or I/O and must not overlap.
- **Don't apply when:** Jobs are light and can run concurrently.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-STA-017: Make fork children run the same synchronous routine the foreground path uses, report back only through the exit code and a fixed-size record on a non-blocking pipe, and leave all state changes to the parent's done handler, which tells success, failure and deliberate cancellation apart.

- **Rationale:** The child works on a copy-on-write snapshot, so changing server state there is
  pointless; the parent owns all bookkeeping, and one code path is exercised both ways.
- **Evidence:**
  - `src/rdb.c:2361-2371` the child calls `rdbSave` (also used by SAVE at `src/rdb.c:5789`) and
    then `exitFromChild`; `src/aof.c:3399-3413` the child calls `rewriteAppendOnlyFile`, exit 0 or
    1.
  - `src/childinfo.c:25-33` the parent opens a non-blocking pipe; `src/childinfo.c:59-98` the
    child writes a zeroed fixed-size struct; `src/childinfo.c:123-147` the parent reassembles
    short reads.
  - `src/rdb.c:5503-5509` the parent updates `dirty`, `lastsave` and status in the done handler.
  - `src/rdb.c:5523-5528` and `src/aof.c:4153-4158` the done handlers count `SIGUSR1` (sent by
    `src/rdb.c:5593` and `src/aof.c:1269`) as a deliberate kill, not a failure.
- **Check:** Child code paths do not update parent-visible state; the result travels by exit
  status or an explicit channel, and only real failures change error status or counters.
- **Applies when:** Fork is used to snapshot in-memory state.
- **Don't apply when:** The worker is a thread sharing memory with the parent.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

# redis merged rules: ERR, MEM, INV

Source: /home/jeremiah/Documents/opensource/redis at 41eb2cb37. Every `file:line` below was opened and
checked at that commit.

## LIM: Limits and input validation

### REDIS-LIM-001: Declare each numeric configuration value's lower and upper bound in the config table and check them in one generic routine; clamp values that are only hints instead of rejecting them.

- **Rationale:** Bounds live next to the default and the field they guard, every config gets the
  same error message, and a new config cannot forget validation.
- **Evidence:**
  - `src/config.c:4318-4369` `createIntConfig(name, alias, flags, lower, upper, field, default,
    ...)` rows such as `"port" ... 0, 65535` at `src/config.c:4319`; `src/config.c:4394`
    `proto-max-bulk-len` with a 1 MB floor.
  - `src/config.c:2422-2466` `numericBoundaryCheck` handles unsigned, signed and percentage forms
    with one message format.
  - `src/config.c:3381-3389` `updateHZ`: "Hz is more a hint from the user, so we accept values out
    of range but cap them"; `src/config.c:733-735` the same on load.
- **Check:** Every numeric setting has declared bounds enforced in one place. A violation is an
  ad-hoc range check inside an individual setter, or a setting with no bounds.
- **Applies when:** There are many user-supplied numeric settings.
- **Don't apply when:** Bounds depend on other settings at runtime; then validate in an apply step.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-LIM-002: Size fixed buffers with a named constant, write into them only through bounded calls that pass `sizeof` (or the same constant), and never call `sprintf`, `strcpy` or `strcat`.

- **Rationale:** Buffers for addresses, numbers, log lines and error text sit on the stack;
  bounded writes rule out overflow, and the named size documents the expected maximum.
- **Evidence:**
  - `src/fmacros.h:44-48` declares `sprintf`, `strcpy` and `strcat` deprecated with "prefer use of
    snprintf / redis_strlcpy / redis_strlcat", turned into errors by
    `-Werror=deprecated-declarations` at `src/Makefile:55` (A, G).
  - `src/anet.c:35-43` `vsnprintf(err, ANET_ERR_LEN, ...)`; `src/anet.c:386-389` `portstr[6]` with
    its length comment and `sizeof`; `src/anet.c:592-601` path length checked before
    `redis_strlcpy`; `src/anet.c:697-698` `snprintf` result checked for truncation (A).
  - `src/connection.h:21-22` `CONN_INFO_LEN`, `CONN_ADDR_STR_LEN`, used at
    `src/connection.h:302-305`; `src/server.c:192-195` `char msg[LOG_MAX_LEN]` with
    `vsnprintf(msg, sizeof(msg), ...)`; `src/socket.c:304`, `:309` `cip[NET_IP_STR_LEN]` passed
    with `sizeof(cip)`; `src/server.h:148`, `src/server.h:158-161` the constants (A).
  - `src/util.h:31` `LONG_STR_SIZE 21`; `src/util.c:1545-1553` `redis_strlcpy(buf, ..., sizeof(buf))` (C).
  - `src/t_string.c:1665-1666` `char buf[LONG_STR_SIZE]` filled with
    `ll2string(buf, sizeof(buf), ...)` (D).
  - `src/rdb.c:59-63` `snprintf(msg, sizeof(msg), ...)` in `rdbReportError` (F; the buffer itself
    is a literal `1024`).
  - Search: no call to `sprintf`, `strcpy`, `strcat` or `vsprintf` in the 100 in-scope `.c` files
    (0 hits; the one match is a comment at `src/sds.c:659`).
- **Check:** No unbounded string calls; every `snprintf`/`strlcpy` into a fixed buffer uses
  `sizeof` or the constant from the declaration. A violation is a literal size that differs from
  the declaration.
- **Applies when:** C code with stack buffers.
- **Don't apply when:** The language has bounds-checked strings.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### REDIS-LIM-003: Bound every length or count from the wire or from user input before allocating for it (`proto_max_bulk_len`, query buffer limit), with much tighter bounds for unauthenticated clients and no bound for the trusted master and AOF clients.

- **Rationale:** The protocol is untrusted: an unauthenticated peer must not be able to make the
  server allocate large buffers or queue large replies, and an authenticated client cannot grow one
  value or a transient buffer beyond the protocol limit; replicated and AOF data is never rejected.
- **Evidence:**
  - `src/networking.c:3456-3462` multibulk count `> INT_MAX` rejected, `> 10` rejected before auth;
    `src/networking.c:3475` initial argv capped at 1024 slots; `src/networking.c:3538-3545` bulk
    length checked against `proto_max_bulk_len` (skipped for `CLIENT_MASTER`), `> 16384` rejected
    before auth (B).
  - `src/networking.c:3281-3283`, `src/networking.c:3440-3442` `PROTO_INLINE_MAX_SIZE` for
    unterminated lines; `src/networking.c:4202-4213` query buffer limit, 1 MB when auth is
    required, not applied to the master; `src/networking.c:5578-5581` output buffer capped at
    1024 bytes before auth; `src/networking.c:3866-3871` pipeline lookahead 1 before auth (B).
  - `src/t_string.c:23-35` `checkStringLength`: `mustObeyClient(c)` bypass, `(uint64_t)` cast
    against overflow, compared with `server.proto_max_bulk_len`; used by SETRANGE and APPEND at
    `src/t_string.c:599`, `src/t_string.c:1398`; `src/t_string.c:1480-1503` LCS rejects inputs
    that could overflow and transient memory above `proto_max_bulk_len` (D).
  - `src/server.c:3820-3822` `mustObeyClient`: the AOF client or a master, the trusted sources
    exempted from the limits; `src/config.c:4394`, `src/config.c:4424` `proto-max-bulk-len` and
    `client-query-buffer-limit` with 1 MB floors (A).
- **Check:** Each length or count parsed from input is compared against a limit before use, with a
  separate small limit when the peer has not authenticated, and every growth driven by a
  client-supplied offset or count goes through such a check. A violation is `malloc(len)` straight
  from a parsed header.
- **Applies when:** Any network-facing parser or command that sizes an allocation from input.
- **Don't apply when:** Input comes only from trusted local sources.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-LIM-004: Check arithmetic on user-supplied or size values for overflow before performing it (a bound pre-check, a wider type or an overflow helper), and reject NaN and infinity in float inputs and results, each with a specific error.

- **Rationale:** Sizes, counts and deadlines come from clients or from data; signed overflow is
  undefined in C, a wrapped size gives a short allocation and a heap overflow, a wrapped deadline
  lands in the past, and a NaN score breaks ordering.
- **Evidence:**
  - `src/multi.c:49` queue capacity doubling capped at `INT_MAX`; `src/networking.c:3588` argv
    doubling with the same cap; `src/timeout.c:156-159` `ftval > LLONG_MAX`,
    `src/timeout.c:173-176` `tval > LLONG_MAX - now` "'tval+now' would overflow";
    `src/networking.c:5645` `reply_bytes < SIZE_MAX-(1024*64)` asserted (B).
  - `src/sds.c:109-114` try path returns NULL, normal path asserts, both against `size_t`
    overflow; `src/sds.c:293`, `src/sds.c:309`; `src/intset.c:106-107`, `src/intset.c:113-114`
    product in `uint64_t` then `assert(size <= SIZE_MAX - sizeof(intset))`; `src/dict.c:682-685`
    "Detect overflows" returns `DICT_ERR`; `src/listpack.c:1099-1101` new size in `uint64_t`, NULL
    above `UINT32_MAX`; `src/zmalloc.c:247-248` requests of `SIZE_MAX/2` or more fail (C).
  - `src/t_string.c:917-921` INCR family "increment or decrement would overflow", the same test at
    `src/t_hash.c:5063-5066`; `src/t_string.c:968-971` DECRBY guards negating `LLONG_MIN`;
    `src/t_string.c:250-261` expire `> LLONG_MAX / 1000` and `add_overflow_ll`;
    `src/t_string.c:826-827` `(long long)kv_count * 2` "to avoid overflow" (D).
  - `src/t_string.c:986-988` INCRBYFLOAT rejects NaN/Infinity; `src/t_zset.c:1805-1808` `zsetAdd`
    rejects a NaN score; `src/t_zset.c:726-727` range bounds reject NaN (D).
  - `src/expire.c:758-770` `when > LLONG_MAX / 1000 || when < LLONG_MIN / 1000` before `*= 1000`,
    and `when > LLONG_MAX - basetime` before `+=`; `src/expire.c:964-981` sub-key expiry bounded
    against `SUBEXPIRE_MAX_ABS_TIME_MSEC`; `src/db.c:2014` SCAN
    `(count > LONG_MAX / 10) ? LONG_MAX : count * 10` (E).
- **Check:** Every `+`, `*` or doubling of a client-influenced value or allocation size is
  preceded by a bound check, done in a wider type, or done through an overflow helper; panicking
  paths assert, `try` paths return failure; each float result from client input is tested with
  `isnan`/`isinf`. A violation is `cap *= 2` with no bound, or an unchecked `len + hdr + 1`.
- **Applies when:** Fixed-width arithmetic on untrusted or large values.
- **Don't apply when:** The language checks overflow or uses arbitrary-precision integers (keep
  the specific error text).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-LIM-005: Enforce per-class client output-buffer limits (hard, and soft for N seconds) right after every append to a client's output, and close a client that exceeds them.

- **Rationale:** A slow reader or a subscriber flood must not consume unbounded server memory;
  checking at the append catches the growth when it happens.
- **Evidence:**
  - `src/networking.c:5574-5631` `checkClientOutputBufferLimits` by client class, soft limit timed
    against `soft_limit_seconds`; `src/networking.c:5643-5669` closes the client and counts
    `stat_client_outbuf_limit_disconnections` (B).
  - `src/networking.c:424`, `src/networking.c:461`, `src/networking.c:520`,
    `src/networking.c:1068`, `src/networking.c:1619`: checks right after appending to the reply
    list or buffer (B).
  - `src/replication.c:636-637` checks a replica after new backlog blocks are added to its output
    (F).
  - `src/config.c:183-187` per-class defaults (normal, replica, pubsub); `src/server.c:1253`
    `clientsCron` re-checks each client (A).
- **Check:** Every path that grows a client's output storage is followed by a limit check. A
  violation is a reply append path with no check.
- **Applies when:** Servers push data to clients faster than clients may read.
- **Don't apply when:** Strict request/response with bounded replies.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-LIM-006: Give each growable structure with a fixed-width size field or a heuristic growth step a named hard cap, defined as a macro beside the code that enforces it.

- **Rationale:** Caps keep header fields from overflowing (listpack's 32-bit total, a 16-bit leaf
  ID), bound preallocation waste, and send large elements to a different representation.
- **Evidence:**
  - `src/sds.h:17` `SDS_MAX_PREALLOC (1024*1024)` used at `src/sds.c:294-298` (C).
  - `src/listpack.c:124-132` `LISTPACK_MAX_SAFETY_SIZE (1<<30)` and `lpSafeToAdd`, "don't wanna
    risk overflow in Total Bytes header field" (C).
  - `src/quicklist.c:69` `SIZE_SAFETY_LIMIT 8192`; `src/quicklist.c:55-61` rejects thresholds near
    4 GB; `src/rax.h:87` `RAX_NODE_MAX_SIZE`, asserted at `src/rax.c:211` (C).
  - `src/zset_btree.c:140-147` leaf count and byte limits ("Keeping a leaf below 4 KB bounds the
    bytes moved by an edit"); `src/zset_btree.c:165-167` `ZBT_INDEX_NARROW_ID_LIMIT
    (UINT16_MAX - 16)` for 16-bit IDs (D).
  - `src/ebuckets.c:50-55` `EB_SEG_MAX_ITEMS`, enforced at `src/ebuckets.c:566`;
    `src/kvstore.c:197-199` at most 2^16 dicts so 48 cursor bits remain, asserted (E).
- **Check:** Each length or count field of limited width has a named maximum and a check before
  growth. A violation is a 32-bit length field with no guard against 4 GB inputs.
- **Applies when:** Structures have fixed-width size fields or grow by heuristic.
- **Don't apply when:** Sizes are already bounded by the type of the field holding them.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-LIM-007: Give each serialised compact encoding an `XValidateIntegrity(blob, size, deep)` function with a cheap header check and an optional full walk, run it whenever a blob is adopted from RDB or RESTORE (deep when configured and by default for untrusted clients), and keep traversal asserting bounds even after validation.

- **Rationale:** Blobs from RDB files, RESTORE and replication become live in-memory encodings
  without re-encoding, so a malformed one would crash far from the load; full checking is costly,
  so its depth follows how far the source is trusted, and runtime asserts turn any remaining
  corruption into a crash instead of an out-of-bounds read.
- **Evidence:**
  - `src/intset.c:305-349` `intsetValidateIntegrity(p, size, deep)`: header, size, empty set,
    then order when `deep` (C).
  - `src/listpack.c:1801-1847` `lpValidateIntegrity(lp, size, deep, entry_cb, cb_userdata)`;
    `src/listpack.c:1745-1791` `lpValidateNext` checks every pointer before reading;
    `src/ziplist.h:63`, `src/zipmap.h:28` the same `(blob, size, deep)` signature (C).
  - `src/listpack.c:109-117` `ASSERT_INTEGRITY` on returned element pointers;
    `src/listpack.c:1469-1475` "lpLength may be unreliable due to corrupt data";
    `src/intset.c:270` assert "avoid division by zero on corrupt intset payload" (C).
  - `src/rdb.c:3069-3078` `sanitize-dump-payload` decides deep validation, skipped when loading an
    RDB or for the master; `src/rdb.c:3765-3771` `lpValidateIntegrity(lp, len, deep, ...)` with a
    corrupt report on failure; `src/rdb.c:3146`, `src/rdb.c:3176`, `src/rdb.c:3195` duplicate set
    members rejected as corrupt (F).
  - `tests/integration/corrupt-dump.tcl:50-55` runs the same payloads with sanitisation switched
    per case (G).
- **Check:** Every compact encoding that is persisted has a validator with shallow and deep modes,
  every loader that adopts a blob calls it before use, and pointer-stepping code asserts the
  pointer stays inside the blob.
- **Applies when:** Binary blobs are read from disk or network and then used in place.
- **Don't apply when:** Data is always rebuilt element by element through checked insert paths.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-LIM-008: Treat every number read from a file, blob or peer as hostile: range-check it before using it as an index, size or count, guard size multiplications, bound line lengths, and check fixed-size fields for exact length.

- **Rationale:** RDB files, AOF files, manifests, serialised blobs and replication replies can be
  corrupted or crafted; an unchecked index is an out-of-bounds access.
- **Evidence:**
  - `src/rdb.c:5053-5060` DB id against `server.dbnum`; `src/rdb.c:5083-5092` slot id range check
    with the reason stated; `src/rdb.c:5121` `repl-id` accepted only at exactly
    `CONFIG_RUN_ID_SIZE` (F).
  - `src/aof.c:1986-1987` `argc < 1` and `argc > SIZE_MAX / sizeof(robj*)` rejected;
    `src/aof.c:311-314` overlong manifest line rejected; `src/aof.c:333-336` file name must be a
    base name, not a path (F).
  - `src/replication.c:3045-3052` `+FULLRESYNC` replid accepted only at exactly
    `CONFIG_RUN_ID_SIZE`, otherwise blanked (F).
  - `src/intset.c:314-330` blob header: unknown encoding rejected and `count*record_size` must
    equal the blob size before any element is read (C).
  - `src/networking.c:3455-3458` multibulk count parsed with `string2ll` and rejected above
    `INT_MAX` before use (B).
- **Check:** Trace each value decoded from external bytes to its first use as an index, size,
  count or path; it needs a bound check first.
- **Applies when:** Parsing anything not produced in the same process run.
- **Don't apply when:** Never; at most the cost of the check changes.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-LIM-009: Parse extensible records forward-compatibly: skip unknown RDB AUX fields, manifest keys and replication capability tokens instead of rejecting them.

- **Rationale:** Newer writers can add metadata without breaking older readers, so rolling
  upgrades and downgrades work.
- **Evidence:**
  - `src/rdb.c:5099-5101` stated: loaders "are required to skip AUX fields they don't
    understand"; `src/rdb.c:5152-5156` unknown fields logged at DEBUG and ignored.
  - `src/aof.c:323-324` "'argc < 6' was done for forward compatibility"; `src/aof.c:346` unknown
    manifest keys fall through.
  - `src/replication.c:3297` "The master will ignore capabilities it does not understand";
    `src/replication.c:1517-1526` the master side does so ("Ignore capabilities not understood by
    this master").
- **Check:** The decoder for key/value or tagged records has an explicit ignore branch for unknown
  tags.
- **Applies when:** Formats and protocols evolve while old and new versions coexist.
- **Don't apply when:** An unknown field changes the meaning of known ones; reject or version-gate
  instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### REDIS-PRF-001: Bound the work done per event-loop pass, or per hot-loop stretch, by an item count or a time budget, resume where the last pass stopped, and read the clock only every N iterations.

- **Rationale:** one main thread serves every client, so periodic jobs (client timeouts, rehashing, expiry, eviction, defrag, accepting connections) must be incremental to keep latency flat. Reading the clock each iteration would itself be costly, so loops gate the check behind a cheap counter (every 16, 64 or 1024 steps). Long jobs in fork children use the same mask for progress reports.
- **Evidence:**
  - Server (A): `src/server.c:1297-1305` `clientsCron` handles `numclients/server.hz` clients per call, rotating the list at `src/server.c:1324-1338`; `src/server.c:1377-1409` `databasesCron` resumes from static cursors and stops at `INCREMENTAL_REHASHING_THRESHOLD_US`; `src/socket.c:303-312` accepts at most `server.max_new_conns_per_cycle` per event (bounded 1-1000 at `src/config.c:4369`); `src/server.c:1603-1605` and `src/server.h:874-879` `run_with_period` throttles cron work.
  - Keyspace (E): `src/expire.c:359-368` budget from a CPU percentage and `server.hz`; `src/expire.c:498-504` "check time limit every 16 iterations"; `src/expire.c:610` `(cycles % 64) == 0 && mstime()-start > 1`; `src/evict.c:753` and `src/evict.c:777-779` every 16 evictions check elapsed time, then hand over to a timer proc; `src/defrag.c:1690` clock read only after 16 iterations, 512 hits or 64 scans; `src/kvstore.c:678-697` rehash bounded by `threshold_us`.
  - Persistence (F): `src/rdb.c:2128-2137` stated: check every 1024 keys "to avoid calling mstime() on each iteration"; `src/aof.c:3221-3230` the same in the AOF rewrite; `src/aof.c:1967-1974` serve clients every 1024 commands during AOF load.
- **Check:** every main-thread loop over a structure that grows with load has a count or time cap and a resume point; a clock read inside a per-element loop sits behind an iteration counter. A violation is iterating all keys or all clients in one cron tick, or calling `ustime()` per element.
- **Applies when:** single-threaded event loops and any latency-sensitive loop over large collections.
- **Don't apply when:** the work runs on its own thread or process with no latency target, or each iteration is already expensive enough that one clock read is noise.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-002: Read time from the cached `server.unixtime`/`mstime`/`ustime` (or `server.lruclock`) on the per-command path, refreshed by the cron or the command loop, and measure durations with the monotonic clock.

- **Rationale:** commands and per-access bookkeeping read the clock many times; a global read is far cheaper than a system call. The comments record the measured gain of the TSC monotonic clock ("+7-9% throughput").
- **Evidence:**
  - Server (A): `src/server.c:1432-1442` the cached-time rationale ("To access a global var is a lot faster than calling time(NULL)"); `src/server.c:4261-4285` `call()` uses the monotonic clock and refreshes cached time only after 10 us or 25 commands; `src/server.c:4337-4343` durations from `getMonotonicUs()`; `src/monotonic.c:40-47` the measurement; `src/monotonic.c:80-82` the one-line TSC reader; `src/ae.c:230`, `:281`, `:293` timers use `getMonotonicUs()`.
  - Clients (B): `src/networking.c:197` and `src/networking.c:3052` `lastinteraction = server.unixtime`.
  - Keyspace (E): `src/evict.c:64-76` `LRU_CLOCK` returns the precomputed `server.lruclock` and falls back to a system call only when the cron is too slow; `src/db.c:3082` expiry checks use `commandTimeSnapshot()` (`src/server.c:269-277`).
- **Check:** hot paths read a cached clock; direct `time()`, `gettimeofday()` or `ustime()` calls appear only in cron, logging, startup or behind an iteration counter (REDIS-PRF-001). A violation is a system call per key or per command.
- **Applies when:** high-rate request processing where second- or millisecond-level time is enough.
- **Don't apply when:** precise wall-clock time per event is required.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-003: Move blocking system calls (closing the last reference to an unlinked or large file, `fsync`) and large frees off the main thread into background worker queues, one FIFO queue per worker.

- **Rationale:** these calls can take seconds; on the event-loop thread they stall every client. FIFO order per worker lets a later job confirm that earlier ones are done.
- **Evidence:**
  - Server (A): `src/bio.c:1-35` the stated purpose (background close, AOF fsync, lazy free) and DESIGN (jobs processed in FIFO fashion); `src/bio.c:303-343` close, fsync and lazy-free handling; `src/bio.h:41-44` the job API; `src/config.c:3528-3534` `bioDrainWorker(BIO_AOF_FSYNC)` before switching to `appendfsync always`.
  - Keyspace (E): `src/lazyfree.c:221`, `:342`, `:352` large values, whole keyspaces and the tracking table freed through `bioCreateLazyFreeJob`.
  - Persistence (F): `src/replication.c:256-281` `bg_unlink` with the mechanism stated (open, unlink, close in a background job); `src/replication.c:2718` old RDB fd closed in the background after the rename; `src/rdb.c:2409` temp RDB removed via `bg_unlink`; `src/rdb.c:5491-5495` page-cache close job after load; `src/aof.c:2156` AOF fd closed in background; `src/aof.c:1252-1254` `aof_background_fsync`.
- **Check:** on the event-loop thread, look for `unlink`/`close` of possibly-last references to large files, `fsync`, or freeing large structures; they go through `bg_unlink`, `bioCreate*Job` or the lazyfree helpers. A direct call needs a stated reason (signal handler, tiny file, `appendfsync always`).
- **Applies when:** an event-loop server performs occasional slow kernel calls or frees.
- **Don't apply when:** the call must complete before replying, or the program is a batch tool where blocking is fine.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-004: Start a hook called on every write, command or event-loop pass with a cheap check that anyone is listening (a counter, `dictSize(...) == 0`, a NULL table), so the common no-consumer case costs a branch.

- **Rationale:** these hooks run on every key modification or loop pass; nearly always nobody is watching, blocked, subscribed, tracking or replicating.
- **Evidence:**
  - Clients (B): `src/notify.c:159-165` class disabled or no pub/sub subscribers returns at once; `src/multi.c:420` and `src/multi.c:471` `dictSize(...->watched_keys) == 0`; `src/blocked.c:508-521` `blocked_clients_by_type` checked before any lookup; `src/blocked.c:270`; `src/tracking.c:375` `TrackingTable == NULL`; `src/tracking.c:733`.
  - Persistence (F): `src/replication.c:693-701` `replicationFeedSlaves` returns at once with no backlog and no replicas.
  - Keyspace (E): `src/expire.c:564-566` `expireSlaveKeys`, run every loop pass, returns when no replica keys carry an expire.
- **Check:** each per-write or per-pass hook begins with an O(1) guard on whether any consumer exists. A violation is a hook that does a hash lookup or allocates before checking.
- **Applies when:** observer hooks on hot paths with usually zero observers.
- **Don't apply when:** observers are almost always present.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-005: Reuse preallocated objects and buffers on hot paths: `shared.*` objects for constant replies, the client's static reply buffer before the reply list, and a fixed stack buffer before the heap for temporaries.

- **Rationale:** most replies and temporaries are small and repetitive; reusing a prebuilt object or a stack buffer avoids an allocation per reply, per read or per call.
- **Evidence:**
  - Server (A): `src/server.c:2271` `createSharedObjects` builds the shared reply objects once; `shared.` is used 146 times in server.c, 29 in db.c, 37 in t_set.c, 50 in t_zset.c, 9 in replication.c.
  - Clients (B): `src/multi.c:98` `shared.ok`, `src/multi.c:152` `shared.execaborterr`, `src/pubsub.c:275` `shared.mbulkhdr[3]`; `src/networking.c:475-496` static buffer tried first, allocated once per client at `src/networking.c:140`; `src/networking.c:43-45` thread-local reusable query buffer.
  - Structures (C): `src/sds.c:592-605` `sdscatvprintf` uses `staticbuf[1024]` and goes to the heap only for longer output; `src/rax.c:58-62` `raxStack` switches from a stack array to the heap when full; `src/rax.c:1809-1811` iterator key starts in `key_static_string`; `src/listpack.c:119-120` `LP_BATCH_STACK_ENTRIES` "keep up to this many entries on the stack, else the heap".
  - Types (D): `src/t_set.c:765` `memvec` with `SME_STACK_SIZE` inline slots; `src/t_hash.c:53` `fieldvec` with `FIELDS_STACK_SIZE` inline slots.
- **Check:** constant replies use shared objects; small replies do not allocate; temporary buffers on hot paths have a stack fast path and the free path tests whether the heap was used (`if (buf != staticbuf)`). A violation is building `"+OK\r\n"` per call, or a `malloc` for a usually tiny temporary.
- **Applies when:** high request rates with many small, repetitive replies or temporaries.
- **Don't apply when:** sizes are usually large or unbounded, stack depth is constrained, or rates are low enough that allocation cost is irrelevant.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### REDIS-PRF-006: Keep client references in long-lived tables as IDs and clean stale entries lazily, rather than removing a client from every table on disconnect.

- **Rationale:** a client may be referenced by many keys; eager cleanup on free would cost O(keys). Readers resolve the ID and skip entries whose client is gone.
- **Evidence:**
  - `src/tracking.c:41-46` stated: "we'll remove the ID reference in a lazy way. Otherwise when a client with many entries in the table is removed, it would cost a lot of time".
  - `src/tracking.c:393-403` `lookupClientByID` and skip when the client is NULL.
  - `src/timeout.c:67-69` stated: "We don't do any cleanup in the Radix tree" for blocked-client timeouts.
- **Check:** where a table stores references to short-lived owners, either removal is eager and O(1) through stored nodes, or readers tolerate dangling IDs. A violation is storing raw pointers with neither.
- **Applies when:** many cheap entries refer to owners that are expensive to scan.
- **Don't apply when:** stale entries would leak unbounded memory with no reaper.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### REDIS-PRF-007: Avoid reallocations by growing ahead and by using the allocator's real block size: buffers grow greedily or in fixed minimum chunks and take over the block's slack, and `realloc` is skipped when the size class would not change.

- **Rationale:** repeated appends must be amortised O(1), and `realloc` costs something even when the size class stays the same.
- **Evidence:**
  - Structures (C): `src/sds.c:294-299` greedy growth doubles below `SDS_MAX_PREALLOC` and adds it above; `src/sds.c:402-410` skips `realloc` when `je_nallocx` says the size class is unchanged; `src/listpack.c:1111-1116` reallocates only if the new size exceeds `lp_malloc_size(lp)`.
  - Clients (B): `src/networking.c:441-449` reply blocks are at least `PROTO_REPLY_CHUNK_BYTES` and "take over the allocation's internal fragmentation"; `src/networking.c:4136-4148` non-greedy growth only for big arguments and first allocation, greedy otherwise.
  - Persistence (F): `src/replication.c:529-536` replication buffer blocks are at least `PROTO_REPLY_CHUNK_BYTES` and take over the usable size.
- **Check:** append paths do not realloc to the exact new size each time; look for a growth factor or minimum chunk and a usable-size check. A violation is a byte-at-a-time `realloc` loop.
- **Applies when:** objects or buffers grow incrementally.
- **Don't apply when:** objects are built once at their final size.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-008: Cache element counts in the container header and read them in O(1), through macros or inline functions where the header is public.

- **Rationale:** length queries are frequent (LLEN, SCARD, DBSIZE, encoding conversions); walking the container for them would be wasteful.
- **Evidence:**
  - Structures (C): `src/adlist.h:33` `len` and `src/adlist.h:37-43` `listLength` and accessor macros; `src/dict.h:164` `ht_used[2]` and `src/dict.h:246` `dictSize`; `src/sds.h:98-100` `sdslen` is `static inline`; `src/quicklist.c:198-202` cached `count` and `alloc_size`; `src/listpack.c:28` `LP_HDR_NUMELE_UNKNOWN` and `src/listpack.c:1155-1163` the 16-bit header count saturates to a sentinel and is then computed on demand.
  - Keyspace (E): `src/kvstore.c:39` `key_count`, kept by `src/kvstore.c:84` and returned by `kvstoreSize` at `src/kvstore.c:290-291`.
  - Types (D): `src/server.h:1933` `zskiplist.length`, maintained at `src/t_zset.c:320`.
- **Check:** a container's size function does not iterate; a count field that can overflow has a sentinel and a slow path. A violation is a length function that walks nodes.
- **Applies when:** counts are read often relative to how often they change.
- **Don't apply when:** maintaining the counter costs more than the rare count.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-009: Convert and presize once for the whole batch before the per-element loop, and pause automatic hash-table resizing during a multi-element delete, resuming and shrinking once afterwards.

- **Rationale:** one conversion or one rehash instead of several while adding many elements, and no repeated shrink-rehash cycles while removing many.
- **Evidence:**
  - Types (D): `src/t_list.c:505` `listTypeTryConversionAppend(lobj,c->argv,2,c->argc-1,...)` before the push loop; `src/t_list.c:1599-1600` "Convert once for the whole batch"; `src/t_set.c:2222` `setTypeCreate(..., c->argc - 2)` and `src/t_set.c:2227` `setTypeMaybeConvert(set, c->argc - 2)`; `src/t_hash.c:1984-1987` convert and `dictExpand(o->ptr, new_fields)`; `src/t_zset.c:2301` `zsetTypeCreate(elements, ...)` and `src/t_zset.c:2306` `zsetTypeMaybeConvert(zobj, elements)`.
  - Pause during deletes (D): `src/t_set.c:2268-2269` and `src/t_set.c:2282-2285` SREM; `src/t_hash.c:5545-5546` and `src/t_hash.c:5564-5566` HDEL; `src/t_zset.c:2378-2379` and `src/t_zset.c:2391-2393` ZREM; skipped when the key was deleted.
  - Persistence (F): `src/rdb.c:3115-3117` "It's faster to expand the dict to the right size asap in order to avoid rehashing"; `src/rdb.c:5243-5244` keyspace presized with `dbExpand`/`dbExpandExpires` from the recorded sizes before loading keys.
  - Debug (G): `src/debug.c:996` DEBUG POPULATE presizes the keyspace with `dbExpand` before its loop.
- **Check:** multi-element write and load paths pass the element count to a create, convert or expand call before their loop; loops calling a hash-table delete per argument are wrapped in `dictPauseAutoResize`/`dictResumeAutoResize` plus `dictShrinkIfNeeded`. A violation is converting or growing inside the per-element loop when the count is known up front.
- **Applies when:** variadic writes or bulk loads into structures that resize.
- **Don't apply when:** counts are unknown in advance, or single-element operations.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-010: Update a value in place when it is unshared (`refcount == 1`) and the encoding allows; otherwise unshare or allocate a new object first.

- **Rationale:** the common case (a private counter or string) avoids an allocation and a keyspace update, while shared objects are never modified under other holders.
- **Evidence:**
  - `src/t_string.c:924-928` INCR reuses an INT object with refcount 1; `src/t_string.c:1322-1326` the same in INCREX.
  - `src/t_string.c:621-622` and `src/t_string.c:1402` SETRANGE and APPEND unshare once, then modify the sds.
  - `src/db.c:1006-1035` `dbUnshareStringValue` contract: copy when shared (`refcount > 1`) or encoded, so the caller may then modify in place.
  - `src/object.c:310-313` `kvobjSet` reuses `ptr` when `refcount == 1`; `src/object.c:983` `tryObjectEncodingEx` never re-encodes a shared object.
- **Check:** in-place mutation is guarded by `refcount == 1` or preceded by an unshare call. A violation is modifying a value's buffer without either.
- **Applies when:** values are reference-counted and often unshared.
- **Don't apply when:** values are immutable by design.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### REDIS-PRF-011: Size small embedded allocations to allocator bins and cache lines, embedding short strings in the object header allocation.

- **Rationale:** one allocation and one cache line per small value.
- **Evidence:**
  - `src/object.c:342-348` "The current limit of 44 is chosen so that the biggest string object we allocate as EMBSTR will still fit into the 64 byte arena of jemalloc."
  - `src/object.c:297-302` embed key and value when the total is `<= CACHE_LINE_SIZE`.
  - `src/object.c:659-665` free fast path computes the size of an embedded string for `zfree_with_size`.
  - `src/object.h:39-43` layout diagram of key and value in one block.
- **Check:** small-object constructors compute their total size against a documented bin or cache-line constant.
- **Applies when:** a known allocator with size classes and many small objects.
- **Don't apply when:** the allocator is unknown or objects are large.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### REDIS-PRF-012: Make keyspace-wide and whole-value decisions from bounded random samples and running averages, not exact scans.

- **Rationale:** eviction, expiry and memory estimates need "good enough" answers in constant memory and time; sampling a few keys and keeping a small pool approximates LRU/LFU, and running averages estimate TTLs and stale-key percentage.
- **Evidence:**
  - Keyspace (E): `src/evict.c:96-101` "Redis uses an approximation of the LRU algorithm that runs in constant memory"; `src/evict.c:139-148` pool sampling of `maxmemory_samples` keys; `src/evict.c:290-300` logarithmic LFU counter with probabilistic increment; `src/expire.c:428-446` sample at most `config_keys_per_loop` keys and `num*20` buckets; `src/expire.c:473-492` 2% running average for `avg_ttl`; `src/expire.c:521-522` 5% running average for `stat_expired_stale_perc`; `src/db.c:877-880` `dbRandomKey` with a 100-try cap.
  - Structures (C): `src/dict.c:1935-1947` `dictGetSomeKeys` exists to "sample" keys quickly for such algorithms.
  - Types (D): `src/object.c:1350-1355` memory usage of aggregates is estimated from `OBJ_COMPUTE_SIZE_DEF_SAMPLES` (5) elements.
- **Check:** look for O(keyspace) scans or sorts that choose a victim or compute a statistic on the request path or in cron. A violation is an exact scan where an approximate answer would serve.
- **Applies when:** datasets are large and approximate choices are acceptable.
- **Don't apply when:** the decision must be exact (quotas, billing, correctness).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-PRF-013: Spread disk writeback during large saves by syncing every fixed number of bytes instead of once at the end.

- **Rationale:** letting the OS buffer gigabytes and flush at once causes I/O bursts that stall other work; regular syncs smooth the load.
- **Evidence:**
  - `src/rio.c:648-659` stated rationale for `rioSetAutoSync`.
  - `src/rio.c:97-105` file writes split at the autosync threshold; `src/rio.c:122-141` `sync_file_range` with a wait on the previous range.
  - `src/server.h:214` `REDIS_AUTOSYNC_BYTES (1024*1024*4) /* Sync file every 4MB. */`; enabled for RDB saves at `src/rdb.c:2263` and for AOF rewrite at `src/aof.c:3275`.
- **Check:** writers of large files flush incrementally by byte count.
- **Applies when:** files of hundreds of MB or more are written while the host does other I/O.
- **Don't apply when:** files are small.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## DOC: Comments and documentation

### REDIS-DOC-001: Put a block comment above every non-trivial function, at its definition, stating its contract: what it does, the meaning of each flag and parameter, every return value (including ambiguous sentinels), ownership and side effects, and what the caller must do afterwards.

- **Rationale:** headers hold bare prototypes and there are no separate API docs, so the definition's comment is the contract and sits next to the code that must honour it. Callers learn whether the function replied, freed, reallocated, or left cleanup to them.
- **Evidence:**
  - Server (A): `src/bio.c:1-35` module purpose and DESIGN; `src/ae.c:352-367` every flag of `aeProcessEvents`; `src/server.c:4758-4766` what `C_OK`/`C_ERR` from `processCommand` mean for the client's life.
  - Clients (B): `src/pubsub.c:461-463` "Returns 1 if ..., or 0 if ..."; `src/multi.c:359-361` "To clean the EXEC dirty flag is up to the caller."; `src/timeout.c:17-20`; `src/networking.c:356-378` `prepareClientToWrite`.
  - Structures (C): `src/sds.c:459-470` usage snippet for `sdsMakeRoomFor`/`sdsIncrLen`; `src/dict.c:1114-1117` `dictUnlink` and the caller's duty to free; `src/listpack.c:1011-1039` `lpInsert` modes and `newp` semantics.
  - Types (D): `src/t_zset.c:1749-1794` `zsetAdd` input flags, output flags, return value and ownership of `ele`; `src/t_string.c:231-243` parameters named in quotes and both returns; `src/t_list.c:98-113`.
  - Keyspace (E): `src/db.c:271-302` `lookupKey` link semantics, side effects and flags; `src/evict.c:519-543` `performEvictions` return values; `src/ebuckets.c:1343-1349` `@param` style in newer code; `src/kvstore.c:395-397`.
  - Persistence (F): `src/rdb.c:126-131` `-1` may be a valid time, so check `rioGetReadError()`; `src/rdb.c:2148-2156` partial output on `C_ERR` and `errno` copied to `error`; `src/aof.c:1866-1872` every loader return code; `src/replication.c:2946-2966` PSYNC return codes and side effects.
- **Check:** each exported or complex static function has a comment covering return values, side effects and caller obligations. Trivial getters and one-line wrappers may go bare (for example `src/db.c:393`). A violation is a function returning several codes, or a pointer that must be reassigned or freed, with no comment saying so.
- **Applies when:** functions have contracts beyond their signature and there is no generated API reference.
- **Don't apply when:** the project uses a doc generator with its own conventions; follow those.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-DOC-002: Record in comments why the code is shaped as it is: rejected alternatives, measured numbers, historical reasons, checks kept "for future defense", and ordering constraints stated at the call site.

- **Rationale:** future readers otherwise undo deliberate choices. Code that looks wrong in isolation (an unsorted timer list, uncounted buffers, a check below a loop, a fixed hook order) carries the reason beside it, so a well-meant fix does not break it.
- **Evidence:**
  - Server (A): `src/socket.c:44-55` why connections are allocated separately, with numbered reasons; `src/ae.c:256-264` why the timer list stays unsorted and the possible optimisations; `src/ae.c:322-326` "we keep it here for future defense"; `src/monotonic.c:40-47` measured throughput gain of the TSC clock; `src/server.c:1669-1679` why LRU clock wrap-around is acceptable.
  - Ordering at the call site (A): `src/server.c:2026`, `:2039`, `:2046`, `:2103` "must be done before ..." in `beforeSleep`; `src/server.c:2209-2210` and `src/server.c:2219-2220` `WARNING` banners "Do NOT add anything below moduleReleaseGIL" / "above moduleAcquireGIL".
  - Keyspace (E): `src/evict.c:321-328` why AOF and replica buffers are not counted (eviction feedback loop); `src/evict.c:672-679` why a check moved below the pool scan and what the old placement got wrong; `src/db.c:2993-3007` why only the delete's memory is measured, and what earlier code did; `src/expire.c:431-440` "this makes this code coupled with dict.c, but it hardly changed in ten years".
  - Persistence (F): `src/replication.c:2646` and `src/replication.c:2649` "must be called after ..." ordering notes.
- **Check:** non-obvious choices (a slower structure, a redundant check, an ignored quantity, a magic constant, an order-sensitive sequence of hooks) carry a reason. A violation is a surprising construct, or a reordering-sensitive sequence, with no comment.
- **Applies when:** long-lived code maintained by changing hands.
- **Don't apply when:** the reason is obvious from the code.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-DOC-003: Give a struct field whose meaning, unit or allowed values is not evident from its name and type a trailing comment; the large shared-state structs comment nearly every field.

- **Rationale:** structs such as `redisServer` and `client` hold hundreds of fields; the declaration is the only reference for each one.
- **Evidence:**
  - Server (A): `struct redisServer` (`src/server.h:2175-2868`) has 491 of 542 field lines with a trailing comment; `typedef struct client` (`src/server.h:1589-1797`) 124 of 139; `redisDb` (`src/server.h:1270-1286`) 13 of 13; `src/ae.h:79-93` `aeEventLoop` comments `maxfd`, `setsize`, `apidata` and leaves `stop`, `flags` bare.
  - Structures (C): `src/quicklist.h:47-59` `quicklistNode` comments every bit-field (units and allowed values such as `RAW==1 or LZF==2`) and leaves `prev`/`next`/`entry` bare.
  - Keyspace (E): `src/kvstore.c:28-44` comments every counter and cursor (`key_count`, `resize_cursor`, `dict_sizes`) and leaves `flags`, `type`, `dicts` bare.
  - Persistence (F): `src/rio.h:38-115` 15 of 26 `rio` fields commented, including every backend counter.
- **Check:** fields whose purpose, unit or value set is not obvious from name and type carry a comment (trailing is the norm). In the global server, client and db structs, expect a comment on almost every field. A violation is a block of uncommented `int` flags or counters.
- **Applies when:** structs act as shared state, configuration records or packed layouts.
- **Don't apply when:** small private structs whose fields are self-explanatory.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-DOC-004: Divide large source files into sections with banner comments (`/*-----...\n * Title\n *-----...*/`, `/*===== Title =====*/` or `/* ----- Title ----- */`).

- **Rationale:** files of thousands of lines become navigable, and the banner shows where new code belongs.
- **Evidence:**
  - Server (A): `src/server.h:911-913` "Data types", `src/server.h:2142-2144` "Global server state"; `src/config.c:29-31`, `src/config.c:325-327`; `src/server.c:83` "Globals", `src/server.c:5246` "Shutdown".
  - Clients (B): `src/networking.c:382-384`, `src/networking.c:643-646`.
  - Types (D): the API/commands banners of REDIS-MOD-006 (`src/t_list.c:13-15`, `src/t_zset.c:2213-2215`).
  - Persistence (F): `src/rio.c:45`, `src/rio.c:94` one banner per backend; `src/replication.c:284` MASTER, `src/replication.c:2177` SLAVE; `src/aof.c:48-50`, `src/aof.c:3320-3322`.
  - Count of banner lines in large files: server.c 14, config.c 12, t_set.c 18, t_hash.c 13, dict.c 13, rax.c 8, replication.c 7, kvstore.c 6. Exceptions: `quicklist.c`, `sds.c`, `defrag.c` and `blocked.c` have none.
- **Check:** files over roughly a thousand lines have section banners and functions sit in the section that names their topic. Absence in an older library file is a weak finding.
- **Applies when:** large files group many related functions.
- **Don't apply when:** files are small or already split by topic.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-DOC-005: Open a non-obvious structure, format or subsystem with a long design comment (at the top of its file or section) describing its parts, invariants and API, with ASCII diagrams and worked examples, and what an implementer of a new variant must update.

- **Rationale:** the design lives next to the code that implements it and is maintained with it; invariants spanning several functions are not recoverable from per-line comments.
- **Evidence:**
  - Clients (B): `src/blocked.c:15-46` API overview and "When implementing a new type of blocking operation ..."; `src/tracking.c:13-15` tracking table design; `src/multi.c:279-281` WATCH design; `src/timeout.c:62-69` radix key layout; `src/notify.c:118-120` notification API.
  - Structures (C): `src/dict.c:22-172` bucket layout, lookup, insert, delete and incremental rehash with diagrams; `src/dict.c:2066-2068` dictScan's cursor algorithm; `src/rax.c:912-920` node-splitting cases drawn as trees; `src/dict.h:16-20` pointer tagging; `src/quicklist.h:38-46` node bit budget.
  - Types (D): `src/object.h:39-43` and `src/object.h:51-55` kvobj layout boxes; `src/object.c:57-65` beside `kvobjCreate`.
  - Keyspace (E): `src/ebuckets.h:9-14` "WHAT IS EBUCKETS?" through the TODO list at `src/ebuckets.h:100-104`; `src/ebuckets.c:65-77` segment box diagram; `src/evict.c:96-101` LRU approximation; `src/evict.c:238-245` LFU bit layout; `src/defrag.c:34-36` stage model.
  - Persistence (F): `src/rdb.h:23-36` length-encoding bit diagram; `src/aof.c:48-77` manifest format with an example.
- **Check:** each data structure or subsystem with its own invariants has a design comment near the top of its file or section. A violation is a complex invariant documented only in commit messages or not at all.
- **Applies when:** structures or subsystems have invariants spanning several functions.
- **Don't apply when:** the structure is standard and named (a plain list); long comments there go stale for no gain.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-DOC-006: Give every command with subcommands a NULL-terminated `const char *help[]` array of synopsis/description line pairs inside its handler, replied with `addReplyHelp`, and answer an unknown subcommand with `addReplySubcommandSyntaxError`.

- **Rationale:** the help text sits next to the dispatch code, so adding a subcommand and documenting it happen in one edit, and every container command answers `HELP` and bad subcommands the same way.
- **Evidence:**
  - Shared helpers: `src/networking.c:1524` `addExtendedReplyHelp`, `src/networking.c:1553` `addReplyHelp`, `src/networking.c:1560-1566` `addReplySubcommandSyntaxError` ("unknown subcommand ... Try %s HELP.").
  - Clients (B): `src/pubsub.c:884-890` help array, `src/pubsub.c:937` syntax error; `src/latency.c:681`, `:700`; `src/slowlog.c:283`, `:348`; `src/networking.c:4556`, `:5108`.
  - Server (A): `src/server.c:6334` COMMAND HELP; `src/config.c:4860` CONFIG HELP. These are table subcommands, so the dispatcher rejects unknown ones with the same "Try X HELP" text (`src/server.c:4640-4651`).
  - Types (D): `src/object.c:1797-1800` OBJECT help, `src/object.c:1842` syntax error.
  - Persistence (F): `src/aof.c:3976` BACKUP help, `src/aof.c:4006` syntax error.
  - Debug (G): `src/debug.c:570-717` the DEBUG help array, about 70 synopsis/description pairs.
- **Check:** each `X SUBCMD` command handles `HELP` through a help array in its handler and ends its own dispatch with the syntax-error helper (or is a table container whose dispatcher does). A violation is a subcommand with no help entry, or a custom error message for an unknown subcommand.
- **Applies when:** a command-style interface has subcommands exposed to users.
- **Don't apply when:** an external CLI or a generated schema owns the help text.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-DOC-007: When a command handler has a header comment, open it with the command's syntax in upper case (`<arg>`, `[optional]`, `a|b`); several files head every handler this way.

- **Rationale:** the C function is matched to the user-facing command and its options without opening the JSON.
- **Evidence:**
  - Types (D): `src/t_list.c:528` `/* LPUSH <key> <element> [<element> ...] */`, `src/t_list.c:548` LINSERT, `src/t_list.c:998` LPOS; `src/t_string.c:426-429` SET; `src/t_string.c:1426` LCS; `src/t_zset.c:3759` ZUNIONSTORE.
  - Keyspace (E): `src/expire.c:861` `/* EXPIRE key seconds [ NX | XX | GT | LT] */`, `:866`, `:906`, `:926`; `src/db.c:1448`, `:1460` FLUSHALL/FLUSHDB; `src/db.c:2836` SWAPDB.
  - Clients (B): `src/pubsub.c:790` SUBSCRIBE, `src/pubsub.c:809` UNSUBSCRIBE.
  - Server (A): `src/server.c:6107`, `:6142`, `:6147`, `:6236` COMMAND subcommands.
  - Coverage (handlers with a syntax comment directly above, by script): t_list.c 23/24, expire.c 10/10, pubsub.c 9/9, server.c 10/14, t_zset.c 21/37, t_set.c 20/31, t_hash.c 13/31, db.c 6/19; low in t_string.c (3/24), multi.c (0/5), config.c (0/5).
- **Check:** for each `*Command(client *c)` with a comment above it, the comment's first line is the command's syntax. A missing comment on a self-describing handler is minor; a header comment that describes the command without its syntax is the violation.
- **Applies when:** handlers implement a textual command language.
- **Don't apply when:** the command table or schema already sits beside the handler.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### REDIS-TST-001: Put a module's C unit tests at the end of its own `.c` file inside `#ifdef REDIS_TEST`, behind one entry point `int <name>Test(int argc, char **argv, int flags)`, register that entry point in the `redisTests[]` table in `server.c`, and run it through the server binary with `redis-server test <name>|all`.

- **Rationale:** Tests in the same file can call `static` helpers and verifiers (for example
  `adjustTypeIfNeeded` in sds, `dictVerify` in dict) without exporting them. Normal builds carry
  none of the test code. One registry and one entry point let CI run every unit test with shared
  flags (`--accurate`, `--large-memory`, `--valgrind`, `--verbose`), under valgrind and the
  sanitizers, with no separate test binary or framework.
- **Evidence:**
  - Search: 29 `.c` files in `src/` contain `#ifdef REDIS_TEST`. In 28 of them the block runs to the
    end of the file (checked by the last non-blank line being its `#endif`). The exception is
    `server.c`, whose block holds the table and the `main` dispatch. 22 headers declare a guarded
    test prototype.
  - `src/ae.c:520-526`: server area. `aeTest` at the file end, with a local `TEST(name)` and
    `UNUSED`.
  - `src/sds.c:1290-1310` and `src/sds.h:336-338`: structures area. Guarded block and guarded
    prototype. The test calls the static inline `adjustTypeIfNeeded` (defined at `src/sds.c:75`)
    at `src/sds.c:1592`.
  - `src/dict.c:2656` and `src/dict.c:2809`, `src/dict.c:2933`: the test block reaches the static
    `dictVerify`.
  - `src/t_zset.c:6045-6047` and `src/t_zset.c:6170`: types area. Guarded block, `zsetTest`.
  - `src/kvstore.h:159-161`, `src/ebuckets.h:302-304`: keyspace area. Guarded prototypes.
  - `src/server.c:8427`: `typedef int redisTestProc(int argc, char **argv, int flags);`.
  - `src/server.c:8439-8467`: the `redisTests[]` table (`{"ae", aeTest}`, `{"sds", sdsTest}`,
    `{"kvstore", kvstoreTest}`, `{"ebuckets", ebucketsTest}`, `{"zset", zsetTest}`, ...).
  - `src/server.c:8486-8531`: `main` handles `test`, parses the flags, runs one test or `all`,
    prints a summary and exits non-zero when `__failed_tests` is set.
  - `.github/workflows/daily.yml:67` and `daily.yml:78`: build with `-DREDIS_TEST`, then
    `./src/redis-server test all --accurate`. `daily.yml:812`: the same under valgrind.
  - Exceptions: `zmalloc_test` breaks the `<name>Test` naming (`src/zmalloc.h:171`,
    `src/server.c:8448`). Some prototypes use `char *argv[]` (`src/sds.h:337`,
    `src/kvstore.h:160`). `zsetTest`, `aeTest` and four excluded-area tests are declared in
    `server.c` (`src/server.c:8428-8433`) rather than in a header. `src/adlist.c` has no test block.
- **Check:** For each low-level module, look for a guarded test function with the shared signature
  at the end of its `.c` file and an entry in `redisTests[]`. A violation is test code outside the
  `REDIS_TEST` guard, a test function not in the table, or a separate test binary for one module.
  A module with tricky internals and no test block is a gap.
- **Applies when:** C code with internal static helpers worth testing directly, where a separate
  test binary would need them exported.
- **Don't apply when:** the language or build already gives tests access to module internals, or a
  standard test layout is expected by tooling.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### REDIS-TST-002: Write C unit-test checks with the project's own tiny helpers, either `test_cond(descr, cond)` and `test_report()` from `testhelp.h`, or a file-local `TEST(name)` heading followed by plain `assert()`, and never with an external test framework.

- **Rationale:** The tests need no dependency and no build changes. `test_cond` counts passes and
  failures, `test_report` exits 1 on any failure, and `assert` (from `redisassert.h`) crashes with
  a stack trace, which the ASAN and valgrind runs pick up.
- **Evidence:**
  - `src/testhelp.h:1-7`: stated, "a really minimal testing framework for C".
  - `src/testhelp.h:22-25`: the shared run flags. `src/testhelp.h:31-45`: the `test_cond` and
    `test_report` macros.
  - `src/sds.c:1315-1316`: structures area, `test_cond` use.
  - `src/t_zset.c:6224`: types area, `test_cond` use.
  - `src/dict.c:2660` and `src/dict.c:3292-3296`: `#define TEST(name)` and a `TEST("...") {` block
    of `assert`s.
  - `src/kvstore.c:966` and `src/kvstore.c:1047`: keyspace area, the same `TEST` style.
  - `src/ae.c:524`: server area, the same local `TEST` macro.
  - `src/zmalloc.c:1258-1271`: includes `redisassert.h`, defines `TEST`, uses `assert`.
  - Search: `#define TEST(name)` is defined locally in 11 files (ae, dict, ebuckets, estore,
    fwtree, kvstore, listpack, quicklist, rax, set_entry, zmalloc). `test_cond(` is used in 9 `.c`
    files. A search for cmocka, check.h, gtest, unity.h and CUnit in `src/` finds nothing.
- **Check:** Unit tests use only these in-house macros. A violation is a third-party test framework
  dependency. The two styles coexist, and `TEST` and `UNUSED` are copied per file rather than
  shared from `testhelp.h`. Treat that duplication as an inconsistency, not a model to copy.
- **Applies when:** you want zero-dependency C unit tests run from the product binary.
- **Don't apply when:** the project already uses a test framework, or needs fixtures and
  parametrisation at scale.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### REDIS-TST-003: Test the server as a black box: each Tcl test unit starts real `redis-server` processes with `start_server`, sends commands over the wire with `r`, and reads internal state only through INFO (`s`) or DEBUG replies; an `assertion:`-prefixed failure fails one test, any other Tcl error aborts the run.

- **Rationale:** The tests exercise exactly what clients see: protocol, persistence and
  replication. The same suite can run against an external server. The server keeps counters for
  internal state (blocked clients, watching clients) so that tests can wait on them without
  sleeping. The error prefix separates "the product misbehaved" from "the test or harness is
  broken", after which later results can't be trusted.
- **Evidence:**
  - `tests/README.md:4-5`: stated, tests start and manipulate local `redis-server` instances.
    `tests/README.md:7-8`: the suite can also run against an external server.
  - Search: all 67 files in `tests/unit/*.tcl` and `tests/unit/type/*.tcl` call `start_server`.
  - `tests/test_helper.tcl:161-168`: `proc r` sends a command to the current server's client.
    `tests/test_helper.tcl:261-268`: `proc s` reads an INFO field. `tests/support/util.tcl:114-116`:
    `status`.
  - `tests/support/util.tcl:1400-1422`: `wait_for_blocked_client` and friends poll the INFO fields
    `blocked_clients` and `watching_clients`.
  - `src/server.c:6881` and `src/server.c:6884`: server area, INFO prints those fields.
    `src/blocked.c:84` and `src/multi.c:327`: clients area, the counters are kept where clients
    block and watch.
  - `tests/unit/multi.tcl:66`: asserts the public `EXECABORT*` error text.
  - `tests/support/test.tcl:9-11`: `fail` raises `assertion:`. `tests/support/test.tcl:13-18`:
    `assert` adds the expression and `info frame` context.
  - `tests/support/test.tcl:333-364`: the prefix check counts an assertion as one failed test and
    re-raises anything else unless `--durable`.
  - `tests/test_helper.tcl:536-546`: an `exception` packet kills clients and servers and exits 1.
- **Check:** Tests of server behaviour drive the shipped binary through its public interface. A
  violation is a test that links against internal C functions to check server behaviour (use
  REDIS-TST-001 for in-process structure tests), a test that waits on internal state with a fixed
  sleep when a counter could be read, or a harness that treats a Tcl error as an ordinary failed
  check and carries on.
- **Applies when:** the product is a network server with a stable wire protocol.
- **Don't apply when:** the unit has no process boundary, or the test framework already
  distinguishes failures from errors (xUnit).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-004: Expose test-only control over internal behaviour as subcommands of the one `DEBUG` command, off by default behind `enable-debug-command`, or as `HIDDEN_CONFIG` entries in the normal config table, each setting a plain `server` field that core code tests where the behaviour happens.

- **Rationale:** Tests need to freeze active expiry, pause cron, stop dict resizing, force reply
  shapes, slow down saves and loads, or crash on demand, all in the production binary rather than
  a special build. One gated command and one config flag keep the switches findable and off in
  production, and each check in core code is a cheap field test.
- **Evidence:**
  - `src/debug.c:568`: the `DEBUG` dispatcher and its help text, with entries such as "this is
    used for testing" (`src/debug.c:572`).
  - `src/debug.c:1130-1133`: `set-active-expire` sets `server.active_expire_enabled`, annotated
    "Can be disabled for testing purposes" at `src/server.h:2419`.
  - `src/debug.c:1328-1330` and `src/debug.c:1375-1376`: `pause-cron` and `dict-resizing`, fields
    marked "(debug)" at `src/server.h:2447-2448`. Server area checks: `src/server.c:1636-1637`
    ("for debug purposes: skip actual cron work if pause_cron is on") and `src/server.c:575-576`.
  - `src/debug.c:1358-1359` sets `server.reply_copy_avoidance_enabled`. Clients area check:
    `src/networking.c:1353`.
  - `src/debug.c:1060-1075`: `DEBUG PROTOCOL <type>` emits every RESP3 reply type on demand, used at
    `tests/unit/protocol.tcl:265` and `tests/unit/protocol.tcl:306-315`.
  - `src/server.h:4444`: `HIDDEN_CONFIG` "(used for tests/debugging)". `src/config.c:1182-1183`:
    hidden configs need an exact name in `CONFIG GET`. `src/config.c:4347-4348`:
    `rdb-key-save-delay` and `key-load-delay` are hidden. `src/config.c:4248`: `use-exit-on-panic`
    is hidden (set by `tests/integration/logging.tcl:133`). Persistence area check:
    `src/rdb.c:1859-1860`.
  - `src/config.c:4309`: `enable-debug-command` defaults to `PROTECTED_ACTION_ALLOWED_NO`, enforced
    at dispatch at `src/server.c:4838-4839`.
  - `tests/unit/tracking.tcl:777` and `tests/unit/tracking.tcl:803`: `debug pause-cron`.
  - Not every hidden config is test-only (18 entries carry the flag, and some are internal tuning),
    and `DEBUG_CONFIG` (`src/server.h:4442`) marks configs dumped for debugging, not test knobs. A
    field may be checked at more than one site (`active_expire_enabled` at `src/server.c:1355` and
    `src/server.c:2057`).
- **Check:** A test that needs to provoke an internal state reaches it through a `DEBUG` subcommand
  or a hidden config that sets a named field. A violation is an `#ifdef TEST` branch that changes
  server behaviour (tests would then run a different binary), a test hook added to a public command
  or enabled by default, or a test that relies on timing to hit a branch a DEBUG switch could force.
- **Applies when:** black-box tests need to control timing or background work in a server.
- **Don't apply when:** the hooks would let an attacker corrupt data and can't be reliably
  restricted.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-005: Build runtime-settable delays, pauses and fault injection into the production save, load and sync paths, as a zero-cost `if (server.x)` check, so black-box tests can widen race windows and reach error paths.

- **Rationale:** Races between a fork child, the parent and replicas can't be hit reliably from
  outside unless the server can be slowed down at chosen points. Error recovery (ENOSPC, a stalled
  fsync) can be tested without filling a disk. When the switch is off, the cost is one field test.
- **Evidence:**
  - `src/rdb.c:1858-1860`: "Delay return if required (for testing)" with `rdb_key_save_delay` per
    saved key. `src/aof.c:3232-3234`: the same in AOF rewrite.
  - `src/rdb.c:5350-5354`: "Loading the database more slowly is useful in order to test certain
    edge cases" (`key_load_delay`). `src/aof.c:2082-2083`: AOF load. `src/replication.c:4373`:
    buffered stream replay.
  - `src/aof.c:1526-1528`: `aof_flush_sleep`. `src/replication.c:1174-1175`,
    `src/replication.c:3975-3976`, `src/replication.c:4344-4345`: `repl_debug_pause` stops the
    process at named points (`REPL_DEBUG_*` flags at `src/server.h:611-614`).
  - `src/debug.c:3056-3060`: `debugDelay` treats a negative value as a statistical sleep, so very
    short per-key delays are possible.
  - `src/aof.c:1405-1434`: `aofFlushFaultInjection`, documented as test-only, returns 1 when a
    fault was injected. `src/aof.c:1460-1461`: it is the first statement of `flushAppendOnlyFile`,
    which returns immediately. `src/debug.c:1183-1192`: `DEBUG AOF-FLUSH-FORCE <ERROR|STALL>` sets
    the flags. This is the only fault-injection helper found, so the helper part of the rule rests
    on one site.
  - `tests/integration/replication.tcl:541` and `tests/integration/replication.tcl:1019`: tests set
    `rdb-key-save-delay` and `key-load-delay`. `tests/integration/aof.tcl:246`:
    `debug aof-flush-sleep`.
- **Check:** Timing-sensitive persistence and replication paths have an off-by-default hook driven
  by a hidden config or `DEBUG`, and tests use it rather than sleeping and hoping. Test-only failure
  simulation sits in one helper per site, called first, not mixed into the normal branches. A
  violation is a test-only branch woven through the real error handling.
- **Applies when:** the system is tested as a black box and has concurrency between processes.
- **Don't apply when:** the code can be unit-tested with injected clocks or a mocked I/O layer.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-006: Make each value's internal encoding visible through `OBJECT ENCODING`, and run each data-type test once per encoding, asserting the active encoding with `assert_encoding`.

- **Rationale:** Each type has a compact encoding and a full encoding that must behave the same.
  Looping the same test body over both, and asserting which one is active, catches divergence
  between them and catches tests that drift onto the wrong encoding.
- **Evidence:**
  - `src/object.c:1817-1820`: `OBJECT ENCODING` replies `strEncoding(kv->encoding)`.
    `src/object.c:1328-1347`: the encoding names.
  - `tests/support/test.tcl:101-107`: `assert_encoding` compares with `object encoding`.
  - `tests/unit/type/set.tcl:20-23`: `foreach type {listpack hashtable}` with
    `assert_encoding $type myset`.
  - `tests/unit/type/list.tcl:83` and `list.tcl:1535`: `foreach type {listpack quicklist}`.
    `tests/unit/type/zset.tcl:3720`: `foreach type {listpack btree}`.
  - `tests/unit/type/hash.tcl:843-855`: `foreach type {listpack ht}` forces the large encoding by
    setting `hash-max-listpack-entries` to 0, then asserts it.
  - First `assert_encoding` per type file: `list.tcl:97`, `set.tcl:23`, `zset.tcl:24`, `hash.tcl:21`,
    `string.tcl:453`.
  - Search: `assert_encoding` on 482 lines in 32 test files.
- **Check:** For each type with more than one representation, the tests are parameterised over
  every representation and assert which one is active. A violation is a new encoding with no test
  variant, or tests that only ever hit the small or the large representation.
- **Applies when:** one abstract type has several concrete representations.
- **Don't apply when:** there is only one representation.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### REDIS-TST-007: Give each data structure that caches derived state a verifier that recomputes its invariants from scratch (counts, ordering, encodings, memory totals) and call it after operations in its tests; give compact encodings a human-readable dump as well.

- **Rationale:** Checking returned values alone misses latent corruption. Recounting catches drift
  in cached counters and memory accounting. A dump gives a quick way to inspect a binary encoding
  that a debugger shows only as bytes.
- **Evidence:**
  - `src/dict.c:2807-2809`: structures area. `dictVerify` checks "presence bits, tags, bucket
    indexes, chains, counters and memory accounting". Called at `src/dict.c:2933` and later tests.
  - `src/intset.c:395-410`: `checkConsistency` checks strict ordering for each encoding width.
  - `src/quicklist.c:1995-2026` and `src/quicklist.c:2028`: `_ql_verify_compress` and
    `_ql_verify_alloc_size` recompute compression state and allocated bytes.
    `src/rax.c:2645-2646`: `_rax_verify_alloc_size` "by calculating actual memory usage".
  - `src/t_zset.c:6049-6060`: types area. `zslDebugVerifyStruct` checks every skiplist invariant
    (levels, pointers, order, spans, length, tail), called after each insert at
    `src/t_zset.c:6208-6209`.
  - `src/ebuckets.c:1717-1723`: keyspace area. `ebValidate` walks the list or rax form. Its call
    after each change is compiled in only under `REDIS_TEST` or `EB_VALIDATE_DEBUG`
    (`src/ebuckets.c:26-30`, see REDIS-MAC-004).
  - Dumps: `src/listpack.h:95` `lpRepr`, `src/quicklist.h:201` `quicklistRepr`, `src/rax.h:260`
    `raxShow`, `src/ziplist.h:61` `ziplistRepr`, `src/ebuckets.c:1712-1713` `ebPrint`.
  - Trace output in the structures compiles to nothing by default: `src/quicklist.c:85-95` `D(...)`
    is empty unless `REDIS_TEST_VERBOSE`. `src/rax.c:29-56`: `debugf` and `debugnode` are empty
    unless `RAX_DEBUG_MSG`, with a runtime on/off switch.
  - Limits: the dump and trace parts are seen in the structures and keyspace areas only, and not
    every structure has a dump (`intset.h` and `kvstore.h` declare none).
- **Check:** Each structure with cached counters or accounting has a verify helper used throughout
  its tests. A violation is tests that only compare returned values for a structure that caches
  derived state. A compact binary encoding with no repr or show function is a gap.
- **Applies when:** structures cache derived state or use binary encodings.
- **Don't apply when:** the structure holds no derived state and prints trivially.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-TST-008: Count each outcome of background and internal work (expiry, eviction, defrag, client eviction, full and partial syncs) in a `server.stat_*` field and expose it in INFO, so tests and operators can observe work that otherwise runs unseen.

- **Rationale:** Active expiry, eviction, defrag and replication run without a client watching.
  Counters make them testable from outside: a test reads the field before and after, or polls it,
  without needing internal access.
- **Evidence:**
  - `src/expire.c:48`, `src/expire.c:502`, `src/expire.c:511`: keyspace area.
    `stat_expiredkeys_active`, `stat_expired_time_cap_reached_count`,
    `stat_expire_cycle_time_used`.
  - `src/db.c:3019-3022`: `stat_expiredkeys` or `stat_evictedkeys` on every expire or evict
    deletion. `src/evict.c:823-831`: eviction exceeded-time stats.
  - `src/defrag.c:158`, `src/defrag.c:167`, `src/defrag.c:1390-1396`: defrag misses, hits, key hits
    and keys scanned.
  - `src/networking.c:6008`: clients area, `stat_evictedclients`.
  - `src/replication.c:1313` and `src/replication.c:1358`: persistence area, `stat_sync_partial_ok`
    and `stat_sync_full`.
  - `src/server.c:7163-7194`: server area. INFO prints `sync_full`, `expired_keys`,
    `expired_time_cap_reached_count`, `evicted_keys`, `evicted_clients`, `active_defrag_hits`.
  - Tests read them: `tests/unit/maxmemory.tcl:40-41` (`evicted_keys`, `evicted_clients`),
    `tests/unit/memefficiency.tcl:196` (`active_defrag_hits`), `tests/unit/expire.tcl:583-586`
    (`expired_keys`), `tests/integration/replication.tcl:658` and `replication.tcl:679`
    (`sync_full`).
- **Check:** A background job whose effect can only be inferred indirectly, with no counter in INFO,
  is a violation. New background work should add a `stat_*` field and an INFO line.
- **Applies when:** background work affects correctness or latency and must be tested.
- **Don't apply when:** the work is trivial and synchronous.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### REDIS-TST-009: Test persistence with binary fixtures of old and corrupt files loaded through the real server, and with whole-dataset round trips compared by `DEBUG DIGEST` across `DEBUG RELOAD`, AOF load and replicas, writing both datasets as text dumps on mismatch.

- **Rationale:** Backward-compatible loading and corruption handling can only be proven against real
  old files. One digest comparison checks every key and value after a round trip, whatever order
  the keys are stored in: per-key SHA1s are XOR-combined so key order doesn't matter, while
  `mixDigest` keeps element order significant inside ordered types. The text dumps make a failure
  debuggable with `diff`.
- **Evidence:**
  - `tests/assets/`: holds `hash-zipmap.rdb`, `hash-ziplist.rdb`, `zset-ziplist.rdb`,
    `list-quicklist.rdb`, `encodings.rdb`, `corrupt_ziplist.rdb`, `corrupt_empty_keys.rdb`,
    `rdb-preamble.aof`.
  - `tests/integration/convert-ziplist-hash-on-load.tcl:6-7`: copies `hash-ziplist.rdb` and starts
    a server on it.
  - `src/rdb.c:5312-5315`: `RDBFLAGS_ALLOW_DUP` is "useful for DEBUG RELOAD special modes".
    `src/debug.c:789-790`: `DEBUG RELOAD MERGE` sets it. `tests/integration/rdb.tcl:4-17`: tests
    `DEBUG RELOAD` options.
  - `src/debug.c:168-185`: `xorDigest`, with the commutativity stated. `src/debug.c:193-213`:
    `mixDigest`, order-preserving.
  - `src/debug.c:470-472`: `computeDatasetDigest` also hashes the DB id.
  - `tests/unit/other.tcl:122-145`: `check_consistency` compares digests and writes
    `/tmp/<name>1.txt` and `2.txt` on mismatch. `tests/unit/other.tcl:149-159`: digest across
    `debug reload`.
  - `tests/integration/block-repl.tcl:36-47`: master and replica digests, with CSV dumps and
    "Run diff -u" on failure. `tests/integration/replication-2.tcl:90`.
  - Search: "debug digest" (case-insensitive) 197 times in 33 test files.
- **Check:** Each retired on-disk encoding still has a fixture and a test that loads it. Persistence
  and replication tests compare a full-content fingerprint. A violation is a round-trip test that
  checks only `DBSIZE` or a handful of keys.
- **Applies when:** a persisted or replicated format has versions in the field and the dataset must
  survive the round trip intact.
- **Don't apply when:** the format has never been released, or hashing the dataset is too costly
  for the test sizes.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-010: Declare a test's environment needs as tags (`needs:debug`, `external:skip`, `tls:skip`, `large-memory`, `needs:repl`, ...) at server, group or test level, decided in one function, and make debug-dependent helpers degrade on their own when the facility is unavailable.

- **Rationale:** The same suite runs against managed and external servers, TLS and sanitizers. Tags
  keep the skip logic in one place, `tags_acceptable`, instead of scattered `if` statements, and
  users can deny tags (`--tags -needs:repl`). Most tests check behaviour, and only some assertions
  look at internals such as refcount, encoding or digest. Putting the skip inside those helpers
  keeps the behavioural part running on servers without DEBUG.
- **Evidence:**
  - `tests/README.md:28-46`: stated, the tag levels and the tag vocabulary.
  - `tests/support/server.tcl:318-389`: `tags_acceptable` holds all the filtering.
  - `tests/support/test.tcl:278-283`: per-test tags are merged with the enclosing ones and checked.
  - `tests/unit/type/incr.tcl:99`: test-level `{needs:debug debug_defrag:skip}`.
    `tests/unit/type/list.tcl:113`: `{needs:debug}`.
  - Search: `external:skip` 678 times in 181 test files, `needs:debug` 287 times in 58.
  - `tests/support/test.tcl:101-107`: `assert_encoding` returns early under `$::ignoreencoding`.
    `tests/support/test.tcl:113-120`: `assert_refcount` returns when `needs:debug` is denied.
  - `tests/support/util.tcl:1374-1379` and `tests/support/util.tcl:1393-1398`: `debug_digest_value`
    and `debug_digest` return dummy values.
  - `tests/support/util.tcl:1381-1387`: stated reason for skipping inside a helper rather than
    tagging the suite ("which would skip every test where DEBUG is unavailable").
  - Doubt: `tests/README.md:57` names a `largemem:skip` tag, but the code
    (`tests/support/server.tcl:378`) and the table at `tests/README.md:39` use `large-memory`.
- **Check:** A test that needs a special environment carries a tag and does not check the
  environment itself. A helper that uses an optional command checks the run mode itself. A
  violation is a test that quietly passes or fails in a mode it doesn't support, or a whole test
  tagged out because one helper needed DEBUG.
- **Applies when:** one suite runs under several deployment modes or capability levels.
- **Don't apply when:** there is only one environment, or the white-box check is the whole point of
  the test (tag it instead).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-011: Wait for asynchronous server effects with `wait_for_condition maxtries delay {expr} else {fail "msg"}`, a bounded poll that ends with a message, not a fixed sleep followed by an assertion.

- **Rationale:** Background work such as lazy free, replication and BGSAVE takes a variable time on
  loaded CI machines. A bounded poll finishes quickly on a fast machine and gives a clear message on
  timeout. Under `--compression` the retry budget is tripled in one place.
- **Evidence:**
  - `tests/support/test.tcl:134-155`: the definition, with the `else` keyword enforced and the
    compression multiplier.
  - `tests/unit/lazyfree.tcl:13-18`: waits for memory to be reclaimed after `UNLINK`.
  - `tests/support/util.tcl:1400-1406`: `wait_for_blocked_client`.
  - `tests/integration/block-repl.tcl:36-47`: waits for master and replica digests to match.
  - Search: `wait_for_condition` 996 times in 150 test files.
  - Fixed sleeps remain where time itself is the subject: a bare `after N` line appears 345 times
    in 84 files, for example `tests/unit/expire.tcl:18` (TTL expiry) and
    `tests/unit/maxmemory.tcl:626` (idle time).
- **Check:** Look for `after N` followed by an assertion about background state. Each is a candidate
  violation. Fixed sleeps that let time pass for a time-based feature are acceptable.
- **Applies when:** tests observe asynchronous server work.
- **Don't apply when:** the elapsed time itself is what is being tested.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### REDIS-TST-012: Scale randomised and stress tests with one `--accurate` switch, `$::accurate` in Tcl and `REDIS_TEST_ACCURATE` in C, keeping default sizes small for per-push CI and running the accurate sizes daily.

- **Rationale:** The same test code serves as a fast smoke check and as a deep fuzz run. The scale
  lives in one flag, not in copies of the test.
- **Evidence:**
  - `tests/test_helper.tcl:80`: `::accurate` "runs fuzz tests with more iterations".
  - `tests/unit/other.tcl:148` and `tests/unit/type/zset.tcl:2483`: iteration counts chosen from
    `$::accurate`. Search: `::accurate` 19 times in 14 test files.
  - `src/testhelp.h:22`: `REDIS_TEST_ACCURATE`. `src/server.c:8490`: `--accurate` sets it.
  - `src/dict.c:3280-3287`, `src/listpack.c:2399`, `src/quicklist.c:2157`: unit tests read it.
  - `.github/workflows/ci.yml:62`: per-push run without `--accurate`. `.github/workflows/daily.yml:72`
    and `daily.yml:78`: daily runs with `--accurate` for both suites.
- **Check:** Fuzz and stress loops read their iteration counts from the run-mode flag. A violation
  is a hard-coded large loop that slows every run, or a separate "long" copy of a test.
- **Applies when:** tests include randomised or iteration-heavy checks.
- **Don't apply when:** all tests are deterministic and fast.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-013: Test the crash path itself with `DEBUG SEGFAULT`, `PANIC`, `ASSERT` and `OOM`, and have the test runner collect post-mortem evidence: crash reports and sanitizer output on failure, SIGSEGV crash reports and client stack traces on a timeout, and a "### Starting test" marker in every server log.

- **Rationale:** Crash reporting otherwise runs only in production emergencies, so triggers let the
  suite check that reports are complete. CI failures, especially hangs, are hard to reproduce, so
  the harness gathers stack traces from both sides before SIGKILL destroys the evidence. Several
  tests share one server, so a server log can only be tied to a failing test through markers.
- **Evidence:**
  - `src/debug.c:720-725`: `SEGFAULT` writes to an mmap'd read-only page, with the reason stated.
    `src/debug.c:726-727`: `PANIC`. `src/debug.c:742-745`: `OOM`. `src/debug.c:746-747`: `ASSERT`
    through `serverAssertWithInfo`.
  - `tests/integration/logging.tcl:86-92` and `tests/integration/logging.tcl:129-138`: tests check
    the crash report for `DEBUG SEGFAULT` and the stack trace for `DEBUG ASSERT`.
  - `tests/support/server.tcl:846-860`: crash log and sanitizer log printed when a server dies
    during a test. `tests/support/server.tcl:76`: `check_sanitizer_errors` on every server stop.
    `tests/support/util.tcl:62`: `crashlog_from_file`.
  - `tests/test_helper.tcl:635-645`: stated reason, then `dump_stuck_servers` sends SIGSEGV to
    every running server. `tests/test_helper.tcl:362-366`: the timeout path calls it, then
    `request_client_stack_traces` (`tests/test_helper.tcl:402`).
  - `tests/test_helper.tcl:780-792`: the client turns SIGUSR1 into a Tcl error, with the reason
    stated.
  - `tests/support/test.tcl:297-321`: the test-name marker, written directly to each server's log,
    or through `debug log` for an external server. It opens with `a`, not `a+`, for a stated
    reason. `tests/support/server.tcl:709-711`: a marker when a server starts. `src/debug.c:775-776`:
    `DEBUG LOG`.
- **Check:** There is a privileged way to trigger each fatal path and a test that uses it. When a CI
  test fails or times out, the log contains the server's stack and the test's stack, and server
  logs show the test boundaries. A violation is a crash handler that has never run in CI, or a
  harness that just kills everything and reports "timeout".
- **Applies when:** a crash handler exists and integration tests drive separate, long-lived server
  processes.
- **Don't apply when:** there is no custom crash handling and the tests run in a single process.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-014: Run test units in parallel across worker processes, each with its own port range, and send tests that cannot share the machine through `run_solo`, which runs them only when every worker is idle.

- **Rationale:** Parallel workers cut wall-clock time, and disjoint port ranges prevent collisions.
  Timing- or memory-sensitive tests opt out without making the whole suite serial. The runner also
  drops to one client on a slow machine to avoid false failures.
- **Evidence:**
  - `tests/test_helper.tcl:106-112`: stated server/client model, 16 clients by default.
  - `tests/test_helper.tcl:317-324`: each client gets its own `--baseport` and `--portcount`.
  - `tests/test_helper.tcl:280-289`: `run_solo`, which runs inline when there is one client, a loop
    or an external server.
  - `tests/test_helper.tcl:734-740`: solo tests are scheduled only when no client is active.
  - `tests/test_helper.tcl:1135-1159`: the slow-computer fallback to one client.
  - `tests/unit/memefficiency.tcl:210`: `run_solo {defrag}`. Search: `run_solo {` in 9 test files.
- **Check:** Parallel tests are isolated by resource (ports, directories) and there is an explicit
  serial lane. A violation is parallel tests sharing fixed ports, or flaky timing tests run
  concurrently.
- **Applies when:** a suite spawns many real server processes.
- **Don't apply when:** the suite is fast enough to run serially.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### REDIS-TST-015: Run the same test suites under every build variant: ASAN with debug assertions on each push, and daily runs with UBSan, MSan, TSan, valgrind, 32-bit, libc malloc, TLS, io-threads and the C unit tests.

- **Rationale:** Many memory and concurrency bugs show only under a particular allocator, word size
  or instrumentation. The variants come from build switches, not from separate test code.
- **Evidence:**
  - `.github/workflows/ci.yml:58-62`: per push, an ASAN build with
    `-DDEBUG_ASSERTIONS -DREDIS_TEST` runs `./runtest`.
  - `.github/workflows/daily.yml:930`, `daily.yml:977`, `daily.yml:1027`, `daily.yml:1080`:
    address, memory, undefined and thread sanitizer builds.
  - `daily.yml:762` and `daily.yml:772`: valgrind build and run. `daily.yml:812`: unit tests under
    valgrind.
  - `daily.yml:412` and `daily.yml:424`: 32-bit build with the unit tests. `daily.yml:155`:
    `MALLOC=libc`. `daily.yml:197`: TLS. `daily.yml:552`: `--config io-threads 4`.
  - `tests/test_helper.tcl:825-826`: `--valgrind` and `--tsan` runner modes.
- **Check:** CI runs the real suite, not just a build, under at least one memory sanitizer with
  debug assertions on. A violation is a sanitizer job that only compiles.
- **Applies when:** C or C++ code with manual memory management or threads.
- **Don't apply when:** the language is memory-safe and single-threaded.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family
