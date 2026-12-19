# postgres storage standards

| | |
|---|---|
| Codebase | PostgreSQL (`~/Documents/opensource/postgres/postgresql-19.0`) |
| Version | 19.0 (release tarball) |
| Commit | n/a (tarball, no git history) |
| Extracted | 2026-12-19 |
| Scope | The server's storage engine and transactions on Linux, as defined in [SCOPE.md](SCOPE.md): the shared buffer pool and page layout; virtual file descriptors, the storage manager and the async I/O framework; the write-ahead log, its record format, reader and recovery; transaction state, commit status, the SLRU caches, transaction IDs and wraparound, and two-phase commit; the heap and the B-tree access methods; the table and index access-method interfaces; and the tests for these. Left out: the runtime infrastructure (the first postgres set, in `standards/postgres/`), the query pipeline and `commands/`, the other index methods, TOAST internals, replication and logical decoding, the io_uring method, the checkpointer and other process shells, client programs, `contrib/` and other platforms. Where in-scope code calls into a left-out part, rules describe only the hook. Rules describe how the code is normally written, not its edge cases. This is the second postgres set; its rule IDs start `PGSTORE-` so it can sit beside the first. |
| Areas | A buffers and pages: `storage/buffer/`, `storage/page/`, `storage/aio/read_stream.c`, `access/common/bufmask.c` · B files, storage manager and async I/O: `storage/smgr/`, `storage/file/`, `storage/aio/` (synchronous and worker methods), `storage/sync/sync.c` as md.c's hook · C write-ahead log: `access/transam/` `xlog*.c`, `rmgr.c`, `generic_xlog.c`, `timeline.c` · D transactions: `access/transam/` `xact.c`, `clog.c`, `subtrans.c`, `multixact.c`, `varsup.c`, `transam.c`, `slru.c`, `twophase.c`, `commit_ts.c` · E heap: `access/heap/`, `access/common/heaptuple.c` · F B-tree: `access/nbtree/` · G interfaces and tests: `access/table/`, `access/index/`, `access/common/` `tupdesc.c`, `scankey.c`, `relation.c`, `src/test/recovery/`, `src/test/isolation/`, and the test modules `test_aio`, `test_slru`, `xid_wraparound` and `nbtree`. Backend paths are under `src/backend/`, with their headers under `src/include/`. |
| Sampled | Read in part: `bufmgr.c`, `fd.c`, `buffile.c`, `method_worker.c`, `xlog.c`, `xlogreader.c`, `xlogrecovery.c`, `xlogprefetcher.c`, `xlogarchive.c`, `xact.c`, `multixact.c`, `twophase.c`, `heapam.c`, `heapam_handler.c`, `heapam_xlog.c`, `vacuumlazy.c`, `heaptuple.c`, the B-tree's sort, split-location, key-preprocessing and validation files, `tupdesc.c`, and the recovery and isolation suites (a few scripts and specs each, the rest searched). Every claim about "all" or "every" rests on a search across the in-scope tree, with the count given in the rule. |
| Rules | 150 (core: 98, local: 52) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the postgresql-19.0 source root, and each was opened in the source and confirmed while the set was
merged. A rule is core when its checked evidence spans at least three of the seven areas above and
the pattern is the normal form across them.

## Character of the codebase

PostgreSQL's storage engine has one overriding duty: after a crash, the data on disk must be
exactly what committed transactions left, no more and no less. Nearly every rule serves that
duty, or serves the many processes that read and change the same pages at once.

- **Log first, then change, inside one critical section.** Everything that can fail (choosing a
  split point, allocating, building tuples on a scratch page) happens first. Then a critical
  section changes the pages, marks them dirty, inserts the WAL record and stamps the page with its
  position, in that fixed order; any error inside becomes PANIC, because a half-logged change
  cannot be undone.
- **Redo is the same code.** The function that changes a page is the one replay calls, the record
  logs its inputs, and replay is idempotent by comparing log positions. Mask functions blank the
  fields allowed to differ, so a debug mode can compare every replayed page with the original
  byte for byte.
- **Everything read from disk is untrusted.** Pages are checked as they enter the buffer pool,
  records are length-, header- and CRC-checked before use, links between pages are verified both
  ways, and corruption is reported with a corruption error naming the block, not just asserted.
- **Locks are short and ordered.** Spinlocks and header locks cover a few instructions; values
  are copied out before slow work; several locks of one kind are taken in
  a fixed order; and after any lock is dropped, shared state is read again from the top.
- **Hints are allowed to be wrong in one direction.** Fields that are not WAL-logged are marked as
  hints, set only when durable, safe to clear, verified before use and masked from comparisons.
- **One shape for each pluggable layer.** Storage managers, resource managers, AIO methods and
  table and index AMs all sit behind a table of callbacks reached through thin generic wrappers,
  and WAL artefacts follow one naming scheme across every resource manager.
- **Comments and READMEs carry the protocol.** Each subsystem's locking and recovery design lives
  in a README beside it; each function states the locks and pins it needs on entry and exit; and
  places that must change together point at each other.
- **Rare windows are made reachable.** Injection points sit at crash and race windows, loaded
  before critical sections; tests drive them deterministically; and assertion builds add
  independent recomputations and Valgrind marking of buffers.

## Using this set in an audit

- **Core** rules hold across postgres's storage engine and reflect its general convictions.
  **Local** rules belong to one area (the heap's visibility rules, the B-tree's page layout, the
  SLRU family, the test suites). They are just as deliberate, but apply only where the target has
  a matching part.
- The set covers only the storage engine and transactions. It is independent of the first
  postgres set, so the two overlap where postgres holds a conviction everywhere (error levels, file
  banners, `static inline` over macros); each states it from its own evidence. Silence on query
  processing, data types or client code means those parts were not read here.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many rules assume a
  storage engine: pages, a write-ahead log, crash recovery and many processes sharing a buffer
  pool. Most targets have none of these; recommend the idea behind a rule only where the target
  has the same problem (for example, write-then-rename for durable files, untrusted input checks
  for anything read back from disk, or short, ordered locking).
- Most rules are both stated and practised: postgres documents these conventions in its READMEs
  and comments, and the code was checked to follow them. Exceptions the code makes are recorded
  inside each rule, under Check or Evidence. A target is not held to a stricter standard than
  postgres keeps.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (113 rules)
  apply to PHP or Python code, `C-family` (29) to systems languages, and `C-specific` (8) only
  to C.
- PostgreSQL is released under the PostgreSQL Licence, and every source file opens with its
  copyright lines (PGSTORE-DOC-001). Don't recommend copying that header or any licence grant into
  code that has a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-MOD-001 | Split a subsystem's header by audience (types-only, public API, and an `*_internal(s).h` that only the subsystem's own files include), say in each header's banner who should include it, and forward-declare struct tags in interface headers instead of including the header that defines them. | core |
| PGSTORE-MOD-002 | Expose a handle or per-operation state to callers only as an opaque pointer typedef, and define its struct in the owning `.c` file or in a narrower header that only the implementing files include. | core |
| PGSTORE-MOD-003 | Start every `.c` file with `#include "postgres.h"`, then system headers, then project headers in one block sorted by path. | core |
| PGSTORE-MOD-004 | Share code that client tools also need from one source, fence the server-only parts with `#ifndef FRONTEND`, and keep server-only error reporting out of the shared parts. | core |
| PGSTORE-MOD-005 | Make one module the only place that calls the OS `open`, `fopen` and `opendir` primitives; everything else opens files through its wrappers. | core |
| PGSTORE-MOD-006 | Have each module that owns shared memory export one `const ShmemCallbacks <Module>ShmemCallbacks` table of file-static request and init (and, where needed, attach) callbacks, and request its memory in the request callback rather than allocate it. | core |
| PGSTORE-MOD-007 | Configure a shared mechanism through one per-client options struct of settings and callbacks registered once, so the generic code never names a client, and give every client of it the same set of lifecycle entry points. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-NAM-001 | Prefix exported functions with their module's or layer's name (`Page*`, `smgr*`, `md*`, `pgaio_*`, `read_stream_*`, `relation_`/`table_`/`index_`/`systable_`, `bt*` for AM callbacks and `_bt_*` for internal cross-file functions), and mark file-private helpers where the module has such a convention. | core |
| PGSTORE-NAM-002 | Name a pointer typedef after the concept and the struct it points to with a `Data` suffix (`Page`/`PageData`, `HeapTuple`/`HeapTupleData`, `Relation`/`RelationData`). | core |
| PGSTORE-NAM-003 | Give positions and identifiers their own typedefs with a named `Invalid<Type>` sentinel and a `<Type>IsValid()` predicate, and test against the named sentinel or the predicate, never a bare literal. | core |
| PGSTORE-NAM-004 | Prefix the members of each enum and each family of flag or code macros with one short uppercase tag naming the type, field or function they belong to, and give the family's masks the same tag. | core |
| PGSTORE-NAM-005 | Name entry-point variants by what differs: `_common`/`Internal`/`Impl` for the shared worker behind thin entry points, `Extended` for a form with more parameters, `try_` for a form that returns NULL instead of raising an error, `simple_` for a form that turns any non-OK result into an ERROR, and `IfAny` for a getter that reads without assigning. | core |
| PGSTORE-NAM-006 | Prefix the fields of on-disk headers and widely passed descriptor structs with a short abbreviation of the struct's name. | core |
| PGSTORE-NAM-007 | Name WAL artefacts by one scheme: resource-manager callbacks `<rmgr>_redo`/`_desc`/`_identify`/`_mask`, opcodes `XLOG_<RMGR>_<OP>`, record structs `xl_<rmgr>_<op>`, sizes `SizeOf<Rmgr><Op>` (or `MinSizeOf...` for variable-length records), per-record flag bits under their own prefix (`XLH_<OP>_*`), block IDs `<RMGR>_<OP>_BLKREF_<BUF>`, and replay helpers `<rmgr>_xlog_<op>`. | core |
| PGSTORE-NAM-008 | Name each subsystem's transaction-boundary hook after the boundary it runs at: `AtStart_`, `AtSubStart_`, `AtCommit_`, `AtAbort_`, `AtCleanup_`, `AtEOXact_`, `AtEOSubXact_`, `AtPrepare_` or `PostPrepare_`, followed by the subsystem name. | core |
| PGSTORE-NAM-009 | Name injection points in lowercase hyphen-separated words that say where the point is and what has just happened or is about to (`nbtree-leave-leaf-split-incomplete`, `commit-before-clog-update`). | core |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-API-001 | Build every WAL record through the staged protocol (begin, register each modified buffer under a small block ID and the data by reference, then one insert call that returns the end position), and have redo fetch each page by the block ID it was registered under. | core |
| PGSTORE-API-002 | In redo, get each page through `XLogReadBufferForRedo` (or its `Extended` form), apply the change only when it returns `BLK_NEEDS_REDO`, and release the buffer whenever it is valid. | core |
| PGSTORE-API-003 | Split a record's info byte between owner and framework with masks, and write every redo routine to dispatch on the masked opcode and end with `elog(PANIC, "<fn>: unknown op code %u", info)`. | core |
| PGSTORE-API-004 | Put the physical change of a page in one function that both normal execution and redo call, log that function's inputs rather than its output, and pair each record-encoding helper with its inverse decoder. | core |
| PGSTORE-API-005 | Put interchangeable implementations (storage managers, resource managers, AIO methods and targets, table and index AMs) behind a table of callbacks that is returned by a handler or indexed by an ID, validated when fetched, with optional callbacks marked and defaulted by their wrapper, and called only through the generic wrappers. | core |
| PGSTORE-API-006 | Write convenience variants as thin wrappers over a single general function or common internal routine that holds the logic and the shared checks. | core |
| PGSTORE-API-007 | Extend a function with an integer flags bitmask of named bits defined next to its prototype, rather than adding more boolean parameters, keeping an older boolean signature as a macro over the flags version. | core |
| PGSTORE-API-008 | Let optional output pointers be NULL and test them before each write, and give the always-present result as the return value. | core |
| PGSTORE-API-009 | Let reusable helpers take the failure policy from the caller (an error level, a `missing_ok`/`noerror` flag or a mode bit, or a returned status and message), and release held resources before either path. | core |
| PGSTORE-API-010 | Return the outcome of a tuple operation that can lose a race as a named result enum, fill a caller-supplied failure-detail struct only on the failure paths, and provide a `simple_` wrapper that raises ERROR for every non-OK result. | local |
| PGSTORE-API-011 | Have mutators of persistent bits report whether they changed anything (or the prior state), and use that answer to decide whether to dirty, WAL-register or stamp the page. | local |
| PGSTORE-API-012 | Pass a reusable pinned buffer by pointer: `InvalidBuffer` on entry means none yet, the callee swaps it for the right page when needed, and the caller releases it at the end. | local |
| PGSTORE-API-013 | Keep in-memory page and tuple transformation helpers free of locking, WAL and buffer handling, and say in their comment what the caller is responsible for. | core |
| PGSTORE-API-014 | Access B-tree pages only through nbtree's buffer wrappers, and let an access-mode argument (`BT_READ`/`BT_WRITE`) decide whether a search may modify the tree, asserting that the writer's extra context is supplied. | local |
| PGSTORE-API-015 | Treat an AIO handle as consumed once its IO is started, allow only one acquired-but-undefined handle per process, and take any wait reference before starting. | local |
| PGSTORE-API-016 | Pass a wait-event identifier into every blocking file operation and bracket each blocking call with `pgstat_report_wait_start`/`pgstat_report_wait_end`, ending the wait on error paths too, and install an error-context callback that names the item being processed where a loop works through log records. | core |
| PGSTORE-API-017 | Give every relation open/close pair an explicit `LOCKMODE`, take the lock before the relcache lookup, and treat `NoLock` as "the caller already holds a lock", asserted in assert builds. | local |
| PGSTORE-API-018 | Let the generic layer own what it acquires at begin and release it at end, so the AM's end callback frees only AM-private state. | local |
| PGSTORE-API-019 | Make an AM-extensible descriptor a generic base struct that the AM embeds as its first member, allocating the larger struct and handing out the base pointer. | local |
| PGSTORE-API-020 | Pass a caller-owned opaque pointer down through a generic routine only so that a client callback can word the error detail if the routine fails. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-ERR-001 | Report can't-happen internal failures with a bare `elog(ERROR)` naming the bad value, followed by a "keep compiler quiet" return where the function needs one, and report failures a user or bad data can cause with `ereport` carrying an `errcode`. | core |
| PGSTORE-ERR-002 | Do everything that can fail before `START_CRIT_SECTION()`, and inside the critical section only change the pages, `MarkBufferDirty`, insert the WAL record (or take a fake LSN), `PageSetLSN`, and update the shared state the record describes, in that order. | core |
| PGSTORE-ERR-003 | Before entering a state other backends wait on (spinlock held, `BM_IO_IN_PROGRESS` set, buffer pinned), do every step that can fail, allocate or block, splitting the work into a reserve step and a commit step that cannot fail. | local |
| PGSTORE-ERR-004 | Choose the error level by what can still be trusted: PANIC inside a critical section, in replay, or when shared state or the log cannot be trusted; FATAL when startup input is unusable; ERROR otherwise; and code that may run inside a critical section signals ordinary refusals by return value and says so in its header. | core |
| PGSTORE-ERR-005 | Report a failed fsync, writeback flush or data-file close at `data_sync_elevel(level)`, which is PANIC unless `data_sync_retry` is set, or at PANIC outright for WAL. | core |
| PGSTORE-ERR-006 | Register every pin, in-progress I/O, open file, AIO handle and counted reference with the current resource owner as it is taken, reserving the owner's slot before acquiring; back this with an end-of-transaction sweep that warns about anything left and releases it. | core |
| PGSTORE-ERR-007 | Low-level layers (file primitives, WAL record parsing, SLRU I/O) return failure with errno or a recorded cause, and the caller restores shared state, releases its locks and then raises the error at the level it chooses. | core |
| PGSTORE-ERR-008 | Save errno before any call that sits between a failing system call and its report, restore it just before reporting or returning, and default it to ENOSPC when a short write left it zero. | core |
| PGSTORE-ERR-009 | Raise file-access errors with `errcode_for_file_access()` and a message of the form `could not <verb> <object> "%s": %m` naming the path. | core |
| PGSTORE-ERR-010 | Cleanup that runs after the commit or abort decision, or that removes files no longer needed on a best-effort basis, reports failure as WARNING or LOG and carries on, never ERROR. | core |
| PGSTORE-ERR-011 | Asynchronous I/O completion never raises: it encodes the failure compactly in the result, logs it to the server log at once, and the issuer raises it later through a report callback. | local |
| PGSTORE-ERR-012 | Create a persistent file atomically: write it under a temporary name, fsync it, close it, then rename it into place with `durable_rename`, removing the temporary on a failed write. | core |
| PGSTORE-ERR-013 | Defer a replay anomaly that later records may explain, and give the verdict at a fixed point: warn about every remaining case, then fail once. | local |
| PGSTORE-ERR-014 | Report detected corruption of stored data with a corruption errcode naming the relation and block (and item where there is one); repair a derived summary after a WARNING, and in maintenance skip the damaged unit at LOG with `Assert(false)` rather than abort the pass. | core |
| PGSTORE-ERR-015 | Make each WAL record of a multi-record structural change leave the structure consistent for readers, mark the intermediate state with a persistent page flag, and let the next ordinary operation finish it. | local |
| PGSTORE-ERR-016 | Before removing old commit-status or multixact segments, advance the oldest-valid limit and WAL-log the truncation, flushing the record where losing it could leave live data pointing at removed entries. | local |
| PGSTORE-ERR-017 | Range-check identifiers that can arrive from SQL (TIDs, toast slice offsets and lengths) at the interface layer before they reach the access method. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-MEM-001 | Allocate an object and its variable-length arrays as one block, declaring the trailing array with `FLEXIBLE_ARRAY_MEMBER` and computing the size from `offsetof` of that member. | core |
| PGSTORE-MEM-002 | State in the header comment of every function that allocates, takes ownership of, or returns a pointer which memory context the result lives in, who frees it, whether inputs are copied or changed, and how long a borrowed pointer stays valid; give each constructor its own free or end function. | core |
| PGSTORE-MEM-003 | Align every buffer that may be passed to data-file or WAL I/O to `PG_IO_ALIGN_SIZE`, whether it lives in shared memory, in a memory context or on the stack. | core |
| PGSTORE-MEM-004 | Do not allocate in code that may run inside a critical section: say so in the header of functions callable there, preallocate their working areas, and do every allocation (including loading an injection point) before `START_CRIT_SECTION()`. | core |
| PGSTORE-MEM-005 | Size per-page work arrays by compile-time page bounds (`MaxHeapTuplesPerPage`, `MaxIndexTuplesPerPage`, `MaxTIDsPerBTreePage`, `INDEX_MAX_KEYS`, `PGAlignedBlock`) and keep them on the stack or in the operation's state struct, never allocating per item. | core |
| PGSTORE-MEM-006 | Run code that allocates freely in a dedicated memory context reset after each unit of work, keep long-lived working areas in a named context created once, and elsewhere free working allocations before returning. | core |
| PGSTORE-MEM-007 | Never change a tuple that points into a shared page outside a critical section; take a private copy and change that. | local |
| PGSTORE-MEM-008 | Allocate a single typed object or a homogeneous array with `palloc_object`/`palloc_array` (and their `0` and `repalloc_array` forms), not `palloc(sizeof(...))` or `palloc(n * sizeof(...))`. | core |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-TYP-001 | Define fields packed into one word (an atomic state word, an encoded result word, or repurposed bits of an on-disk field) with named `_BITS`/`_SHIFT`/`_MASK` macros, check their capacity with `StaticAssertDecl`, and touch them only through accessors. | core |
| PGSTORE-TYP-002 | Read and write fields of on-page and descriptor structs through `static inline` accessors defined beside the struct, and test flag combinations only through named predicates, encoding any extra state as a bit combination that cannot otherwise occur. | core |
| PGSTORE-TYP-003 | Make zero the invalid or idle value of every state, kind and ID type, and make all-zero bits mean "unset" in persistent metadata so a zeroed page is a valid initial state. | core |
| PGSTORE-TYP-004 | Give structs that exist in many copies or sit on hot paths a stated size budget, kept by narrow field types for enum values, and checked by a size assertion or a comment that names the budget. | core |
| PGSTORE-TYP-005 | Define on-disk and WAL structs with fixed-width fields, size them as `offsetof(last field) + sizeof(last field)` (or `offsetof` of a flexible tail), announce optional sub-records with flag bits listed in order in the struct comment, and `memcpy` any field stored unaligned. | core |
| PGSTORE-TYP-006 | Zero every padding byte of a struct that is written to WAL or disk or used as a byte-compared hash key, or state beside the struct that it has none. | core |
| PGSTORE-TYP-007 | Derive page geometry and every page-size-dependent limit from `BLCKSZ` and the header and entry sizes, never from a literal byte count. | core |
| PGSTORE-TYP-008 | Give an index's on-disk format a magic number and version in its metapage, reject versions outside the supported range, keep code paths for every supported older version, and upgrade the metapage in place inside the critical section of the next write that touches it. | local |
| PGSTORE-TYP-009 | Split a shared flag word by owner (system versus access-method-private, caller-visible versus internal) and check the split with a mask. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-MAC-001 | Write helpers as `static inline` functions and keep a macro only where a function cannot do the job, saying why; write statement macros as `do { } while (0)`, put checks in expression macros with `AssertMacro` or `StaticAssertVariableIsOfTypeMacro`, and flag multiple evaluation. | core |
| PGSTORE-MAC-002 | Keep a plug-in registry in one X-macro list header with no include guard, and expand it with a locally defined macro wherever an enum, table or name list is needed. | local |
| PGSTORE-MAC-003 | Declare assert-only checking functions under `#ifdef USE_ASSERT_CHECKING` in the header with a no-op macro in the `#else`, so call sites need no `#ifdef`, and give them no return value. | local |
| PGSTORE-MAC-004 | Write debug-logging macros so the logging code is always compiled and only guarded by a constant `if`, so disabled debug output cannot silently rot. | local |
| PGSTORE-MAC-005 | Give option structs named arguments with a variadic macro that wraps a compound literal, `Foo(.name = ..., .size = ...)`, and let the callee treat zeroed fields as "use the default". | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-PRT-001 | Confine each optional platform facility to the module that owns it, behind a configure-time `USE_*`/`HAVE_*` symbol and a project macro or wrapper that becomes a no-op or fallback when the facility is absent, so callers need no `#ifdef`. | local |
| PGSTORE-PRT-002 | Define the on-disk codes for optional libraries in every build, gate only the library calls with `#ifdef USE_<LIB>`, and fail with "not supported by this build" when a build meets a code it cannot handle. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-INV-001 | Open each function with `Assert`s of the preconditions its header comment states: the lock held and its mode (`LWLockHeldByMeInMode`, `BufferIsLockedByMeInMode`), being inside a critical section, the calling process, the page kind and state, and which argument combinations are legal. | core |
| PGSTORE-INV-002 | Put checks that cost more than a comparison, including cross-checks that recompute a result by an independent route and compare, in validator functions or blocks compiled only under `USE_ASSERT_CHECKING`, and mark variables used only there `PG_USED_FOR_ASSERTS_ONLY`. | core |
| PGSTORE-INV-003 | Tie compile-time layout assumptions and parallel tables together with `StaticAssertDecl` placed beside the definitions they constrain, with a message naming what must stay in sync. | core |
| PGSTORE-INV-004 | Mark state that is changed without WAL as a hint where it is defined, set a "known good" hint only when it is provably durable, change it only through the hint-bit buffer API, verify it before relying on it, treat clearing it as always safe, and mask it in the rmgr's WAL consistency-check routine. | core |
| PGSTORE-INV-005 | Check API misuse with an `elog(ERROR)` that fires in production builds, and internal consistency with `Assert`. | core |
| PGSTORE-INV-006 | Stamp every page a logged action changed with the end position returned by the insert call, and never stamp an all-zeros page. | core |
| PGSTORE-INV-007 | Make redo idempotent by comparing the record's end position with the page LSN before applying a change, and restore a full-page image unconditionally. | core |
| PGSTORE-INV-008 | Where a format carries the same fact twice (a flag and a length, a writer flag and the reader's mode, a stored size and the actual size), check both sides agree and fail hard when they don't. | core |
| PGSTORE-INV-009 | Keep version identifiers strictly increasing (a child timeline greater than its parent) and recheck that order wherever they are read. | local |
| PGSTORE-INV-010 | Write a set-once slot as "if it already holds the new value do nothing, else assert it was zero and store". | local |
| PGSTORE-INV-011 | Assert forbidden flag combinations before storing or acting on them, and note any external checker that relies on the same rule. | core |
| PGSTORE-INV-012 | Treat every stored link followed to another item, page or record as possibly stale: bound-check the target, check its state, verify the reverse link or the identity match (xmin equals the prior xmax), and bound or detect loops. | core |
| PGSTORE-INV-013 | Keep a page-level flag and its separate map bit in a fixed implication (map bit set implies page flag set), clear both in the same critical section and WAL record as the change that invalidates them, and have redo restore that order. | local |
| PGSTORE-INV-014 | In visibility checks, ask "is the transaction still in progress?" before "did it commit?", and decide "aborted" by elimination rather than by asking the abort status. | local |
| PGSTORE-INV-015 | Compute a volatile classification once per item at the start of an operation, cache it, and make every later decision from the cached value. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-CTL-001 | Update a hot shared atomic word with a loop that reads it once, recomputes the new value from the value the failed compare-and-swap returned, and retries, waiting first if the buffer-header lock bit is set. | local |
| PGSTORE-CTL-002 | Never let a switch silently ignore an unexpected value: over an enum, either list every member with no `default` and follow the switch with a "silence compiler" return, or end with a `default:` that raises an error naming the value; over a value decoded from storage or a WAL record, always have the erroring `default:`. | core |
| PGSTORE-CTL-003 | Use `goto` only to restart an operation from a label at the top after waiting or after state changed, to re-enter a loop for backtracking, or to reach one shared exit, error or rejoin label later in the function. | core |
| PGSTORE-CTL-004 | After any step that drops and retakes a lock, read the shared state again from the top (a `for (;;)` with `continue`, or `goto restart`) instead of trusting values read before the gap. | core |
| PGSTORE-CTL-005 | Split a logged multi-item page change into a planning phase that records the intended changes (arrays, a prepared page copy) and an execution phase that applies them, so the critical section holds no decisions. | core |
| PGSTORE-CTL-006 | Give a retry loop that polls other backends' activity, without blocking in a lock wait that is itself interruptible, a `CHECK_FOR_INTERRUPTS` each iteration and a hard iteration cap that raises ERROR or abandons optional work. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-STA-001 | Document beside each shared-memory field, or in a heading over a group of fields, which lock, spinlock or atomic protocol protects it, and at each function which locks or pins the caller must hold. | core |
| PGSTORE-STA-002 | Hold a spinlock or hot lock only long enough to read or update the values; copy what you need into locals under it, release it, and only then do slow or reentrant work such as waiting on another transaction, error reporting, catalog lookups or signals. | core |
| PGSTORE-STA-003 | Read shared state without its lock only where a comment beside the read says why that is safe (a single writer, a harmless stale value, an atomic read, a heuristic or a process-local cached copy), and recheck under the lock before acting on anything correctness depends on. | core |
| PGSTORE-STA-004 | When several locks of one kind must be held together, take them in one fixed, documented order (increasing block number for heap pages; left to right then upward for B-tree pages; one SLRU bank at a time), and release before stepping against the order. | core |
| PGSTORE-STA-005 | In the heap, never hold a buffer content lock across I/O: pin any page you may need (such as the visibility-map page) before locking, recheck under the lock, and if the pin turned out to be missing, unlock, pin, relock and recheck. | local |
| PGSTORE-STA-006 | Snapshot configuration values into an operation's own state when it starts (struct fields or flag bits), rather than re-reading the global setting while it runs. | local |
| PGSTORE-STA-007 | Hold interrupts around every storage-manager dispatch and AIO state change, and assert that interrupts are held wherever a raw file descriptor must stay open. | local |
| PGSTORE-STA-008 | Route every state change of a lock-free shared slot through one function that issues a write barrier before publishing the new state, and give reusable slots a generation counter that readers compare. | local |
| PGSTORE-STA-009 | Where replay may meet files or pages already created, already removed or shorter than expected, accept an `isRedo` argument or test `InRecovery`, and tolerate those cases only then. | core |
| PGSTORE-STA-010 | Document globals and structures that are meaningful only in one process (the startup process, the checkpointer, an IO worker), and assert the calling process where code relies on it. | core |
| PGSTORE-STA-011 | Extend the backing storage for a new ID (zero the page and, for logged SLRUs, WAL-log it) before advancing the shared counter, all under the generator lock, so a failed extension leaves the counter where it was. | local |
| PGSTORE-STA-012 | Set a delay-checkpoint flag on your process across any step whose correctness depends on which side of a checkpoint's redo point it falls (a WAL insert and the SLRU update it describes, or a redo-pointer check and a sync registration), asserting first that the flag was clear. | local |
| PGSTORE-STA-013 | Do optional or opportunistic work only if its lock can be taken without waiting, and otherwise skip it, defer it or fall back to the ordinary path. | core |
| PGSTORE-STA-014 | Set and clear a process-global guard flag in matching begin and end functions, and test it in every entry wrapper it protects. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-LIM-001 | Treat page contents as untrusted: verify every page as it enters the buffer pool (header sanity and checksum, an all-zero page accepted as new), and bound-check the header offsets and line pointers before moving data within a page. | core |
| PGSTORE-LIM-002 | Treat persisted and logged input as untrusted: check a length before allocating for it, the header before the body and the CRC before the contents, with runtime checks that raise a corruption error, not only `Assert`. | core |
| PGSTORE-LIM-003 | Enforce at write time every size limit the reader depends on, raising a normal error before anything is written. | core |
| PGSTORE-LIM-004 | Do arithmetic on narrow or unsigned size fields in a wider signed type or with overflow-detecting helpers, check the result before anything is changed, and clamp derived counts to the destination's range before storing. | core |
| PGSTORE-LIM-005 | Make resource budgets explicit: take the minimum of every applicable cap, raise the result to a floor that guarantees progress, and give fixed reserves and per-process limits named constants. | core |
| PGSTORE-LIM-006 | Compare wrapping 32-bit IDs only through modular helpers (`...Precedes`, `...PrecedesOrEquals`, `...Follows`, `...FollowsOrEquals`), and advance or retreat them through one helper per counter that skips reserved values. | core |
| PGSTORE-LIM-007 | Guard ID exhaustion with tiered limits computed from the oldest live ID (a point to start autovacuum, a warning point, a hard stop a few million short of wraparound) and check them on every assignment. | local |
| PGSTORE-LIM-008 | Cap any single stored item at one third of the usable page so a page always holds a high key and two items, and reject larger items on both insert and bulk build through one check that raises an actionable `ERRCODE_PROGRAM_LIMIT_EXCEEDED` error. | local |
| PGSTORE-LIM-009 | Never compute a comparison result as `a - b` for 32-bit or wider values; compare explicitly and return -1/0/1, or use the `pg_cmp_*` helpers. | core |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-PRF-001 | In hot operations, test the cheapest disqualifying condition first and return early, keep the common case on a small inline fast path with the rare case out of line, and mark rare branches with `likely()`/`unlikely()`. | core |
| PGSTORE-PRF-002 | Hand off fsync work to a background process through a request queue, and fall back to doing it synchronously when the queue is full; requests that must not be lost retry instead. | local |
| PGSTORE-PRF-003 | Keep allocation off the common path: preallocate working areas sized for the common case and grow them only outside the hot path or on a separate oversize path, and let callers opt out of results they do not need. | core |
| PGSTORE-PRF-004 | Make a storage-extension hook that runs under the ID-generator lock return at once unless the new ID is the first on its page (allowing for the first ID after wraparound), and say in its header that it runs under that lock. | local |
| PGSTORE-PRF-005 | Look up shared cached state under a shared lock first, and take the lock exclusively only when the lookup misses or a change is needed, rechecking after the switch. | core |
| PGSTORE-PRF-006 | Cache a looked-up result only when it can never change, and say so where the cache is filled. | local |
| PGSTORE-PRF-007 | Batch per-item work per page or block: one visibility pass, one hint-bit permission, one WAL record and one relation extension cover many items instead of paying the fixed cost per item. | core |
| PGSTORE-PRF-008 | Shape WAL records for volume: register data that describes a page against that page's buffer so a full-page image makes it redundant, and register pages that redo rebuilds from scratch as `REGBUF_WILL_INIT`, with redo rebuilding them through `XLogInitBufferForRedo`. | core |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-DOC-001 | Open every source file with the standard banner (file name, one-line purpose, copyright lines and the file's tree path), and for entry layers and multi-file subsystems add `NOTES`, `INTERFACE ROUTINES`, a file map or a design paragraph. | core |
| PGSTORE-DOC-002 | Give each non-trivial function a header comment stating its behaviour, arguments, return values and the caller's obligations: locks and pins held on entry and on return (including failure exits), whether it may run in a critical section, lifetime of returned pointers, and what cannot be undone. | core |
| PGSTORE-DOC-003 | Keep each subsystem's design, invariants and locking protocol in a README in its source directory, draw binary layouts at the top of the format header, and have code point to them instead of re-explaining. | core |
| PGSTORE-DOC-004 | Where code mirrors, duplicates or must change with code elsewhere, say so at the copy, naming the other place, and where possible at both ends. | core |
| PGSTORE-DOC-005 | Mark known compromises with an `XXX` comment (occasionally `HACK`) that says what is wrong and what would be better. | core |
| PGSTORE-DOC-006 | Explain non-obvious safety reasoning, required step order and rejected alternatives at the point of the code, spelling out the failure scenario they prevent. | core |
| PGSTORE-DOC-007 | Justify each micro-optimisation in a comment that names the cost it avoids (profiles, code generation, vectorisation, branch prediction, cache-line traffic). | core |
| PGSTORE-DOC-008 | Write the implementer's contract beside each callback's declaration in a pluggable interface: what it may assume, what it must guarantee, what must not be held, and what must be provided or updated together. | core |
| PGSTORE-DOC-009 | Wrap indented comment blocks whose layout matters (lists, numbered steps, payload layouts) in `/*----------` markers so pgindent leaves their line breaks alone. | core |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| PGSTORE-TST-001 | Give every resource manager that changes pages a mask function that blanks the fields allowed to differ between primary and replay (LSN, checksum, hint bits, unused space and the AM's own unlogged fields), built from the shared `bufmask.c` helpers, and make redo reproduce the page byte for byte otherwise, so WAL consistency checking can compare whole pages. | core |
| PGSTORE-TST-002 | Put named injection points at failure and race windows that ordinary inputs cannot reach, make a point that fires inside a critical section safe by loading it beforehand (`INJECTION_POINT_LOAD` before the section, `INJECTION_POINT_CACHED` inside), and have tests reach each point deterministically with a `wait` action plus `wait_for_event`/wakeup or by polling `wait_event`, never with a fixed sleep. | core |
| PGSTORE-TST-003 | Tell Valgrind the buffer access rules with client requests: the buffer manager marks a page `NOACCESS` when the backend's last pin is dropped and `DEFINED` on its first pin, an access method that allows page access only under a buffer lock superimposes the same requests in its lock and unlock wrappers, and code that must touch buffer memory without a pin re-marks it for that span. | core |
| PGSTORE-TST-004 | Put expensive self-checks, debug tracing, fault simulation and stress modes behind named compile-time switches (`*_DEBUG`, `DEBUG_*`, `TRACE_*`, `SIMULATE_*`, `STRESS_*`, `CHECK_*`, `*_STATS`), off by default and each confined to its own `#ifdef` block, so a normal build compiles none of it. | core |
| PGSTORE-TST-005 | In assert builds, have each SLRU client run the shared `SlruPagePrecedesUnitTests` on its page-ordering callback when its shared memory is initialised; an SLRU that does not meet the tests' criteria says so in a comment. | local |
| PGSTORE-TST-006 | Expose internals for testing through an extension under `src/test/modules` rather than core SQL functions, guarded so it loads only as intended, and wire each module into both the Makefile and meson builds with the same tests and environment. | local |
| PGSTORE-TST-007 | Make a test skip cleanly, never fail, when the build feature or opt-in it needs is absent (injection points, an optional extension, or a `PG_TEST_EXTRA` entry for expensive tests). | local |
| PGSTORE-TST-008 | Test crash safety by stopping the server hard at a chosen point (immediate stop or a signal to a backend), restarting, and asserting that committed work survives and in-progress work does not. | local |
| PGSTORE-TST-009 | Verify storage tests with invariant checks (amcheck, LSN bounds, primary and standby dump equality) rather than exact physical contents. | local |
| PGSTORE-TST-010 | Write concurrency tests as isolation specs that list explicit permutations and stabilise output with blocker markers rather than alternative expected files. | local |
| PGSTORE-TST-011 | Write TAP scripts with `use strict` and `use warnings FATAL => 'all'`, end them with `done_testing`, have assertion helpers raise `$Test::Builder::Level`, and prefix test names with the variant under test when a script loops over variants. | local |
| PGSTORE-TST-012 | Reach edge-of-range states (XID or multixact wraparound) by fast-forwarding through test helpers or `pg_resetwal`, slowing to single steps near the boundaries the code under test cares about. | local |

## MOD: Module structure

### PGSTORE-MOD-001: Split a subsystem's header by audience (types-only, public API, and an `*_internal(s).h` that only the subsystem's own files include), say in each header's banner who should include it, and forward-declare struct tags in interface headers instead of including the header that defines them.

- **Rationale:** callers of a subsystem need its handles and entry points but must not depend on its shared-state layout, state-word bits or lock helpers. A separate internal header makes the boundary visible in every `#include` list, and a types-only header or a forward declaration lets a header that only passes a pointer stay cheap to include and free of include cycles.
- **Evidence:**
  - `src/include/storage/buf_internals.h:4` "Internal definitions for buffer manager and the buffer replacement strategy". The internal routines of bufmgr.c, freelist.c, buf_table.c and localbuf.c are declared only here (`:550-627`), and the header is included only by the five buffer files (`src/backend/storage/buffer/freelist.c:20`, `buf_table.c:24`, `buf_init.c:18`, `bufmgr.c:56`, `localbuf.c:22`; rg over storage/buffer, storage/page, storage/aio).
  - `src/include/storage/bufmgr.h:158-159`: `WritebackContext` is forward-declared "to avoid having to expose buf_internals.h here"; `:96-97` `SMgrRelation` is forward-declared "to avoid including smgr.h here".
  - `src/include/storage/aio_types.h:4-5` types "useful to include separately, to reduce the 'include burden'"; `src/include/storage/aio.h:6-9` "the header to include when actually issuing AIO ... it might suffice to include aio_types.h"; `src/include/storage/aio_internal.h:4-5` "should only be used by the AIO subsystem internally" (included only by the eight `storage/aio/aio*.c`/`method_*.c` files and the test_aio module, by rg).
  - `src/include/storage/smgr.h:51-54`: fields below a marker "are intended to be private to smgr.c and its submodules. Do not touch them from elsewhere."
  - `src/include/access/xlog_internal.h:6-9`: declarations for manipulating WAL files are "not supposed to be needed by rmgr routines ... So the XLogRecord typedef and associated stuff appear in xlogrecord.h"; `src/include/access/xlog.h:222-223` declares `struct XLogRecData; struct XLogReaderState;` instead of including their headers.
  - `src/include/access/multixact_internal.h:6-8`: definitions "internal to multixact.c, but they are exported here to allow pg_upgrade to write pg_multixact files directly".
  - `src/include/access/heapam.h:47-51`: forward typedefs (`GlobalVisState`, `TupleTableSlot`, `VacuumCutoffs`, `VacuumParams`) in the public heap header.
  - `src/include/access/amapi.h:21-30`: "We don't wish to include planner header files here ... use forward struct references"; `src/include/access/tableam.h:36-42` "forward references in this file"; `src/include/access/genam.h:26-32` the same block.
  - Exception: `src/include/storage/checksum_block_internal.h` has no banner audience note; it is included only inside function bodies (`src/backend/storage/page/checksum.c:33`, `:44`; `src/include/storage/checksum_impl.h:156`).
  - Areas reached: A (buffer), B (AIO, smgr), C (WAL), D (multixact), E (heap), G (AM interfaces).
- **Check:** for a subsystem with internal data structures, look for a public header and an `_internal(s).h`, and a banner line on each saying who includes it. Flag internal structs, bit layouts or lock helpers declared in the public header; flag files outside the subsystem that include its internals header (test modules excepted); flag an `#include` added to an interface header only to name a struct pointer type.
- **Applies when:** a subsystem is included widely and has shared state or helpers whose layout callers must not depend on.
- **Don't apply when:** the module is small enough that all of it is the interface, or the header needs a struct's size or fields (to embed it by value or use it in a static inline body).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-MOD-002: Expose a handle or per-operation state to callers only as an opaque pointer typedef, and define its struct in the owning `.c` file or in a narrower header that only the implementing files include.

- **Rationale:** callers can hold and pass the object without reading or depending on its fields, so the representation can change without touching them; where the struct lives in a narrow header, that header documents who may look inside.
- **Evidence:**
  - `src/include/storage/buf.h:39-44` "BufferAccessStrategyData is private to freelist.c", with the struct defined only at `src/backend/storage/buffer/freelist.c:74`.
  - `src/include/storage/read_stream.h:66-67` `typedef struct ReadStream ReadStream;`, with `struct ReadStream` defined in `src/backend/storage/aio/read_stream.c:95`.
  - `src/include/storage/bulk_write.h:20-21` "Bulk writer state, contents are private to bulk_write.c", defined at `src/backend/storage/smgr/bulk_write.c:61`.
  - `src/include/access/generic_xlog.h:29-30` `typedef struct GenericXLogState GenericXLogState;`, defined in `src/backend/access/transam/generic_xlog.c:64`.
  - `src/include/access/heapam.h:47` `typedef struct BulkInsertStateData *BulkInsertState;`, with the body in `src/include/access/hio.h:21-29` ("state for bulk inserts --- private to heapam.c and hio.c", pointing back to heapam.h for the typedef).
  - `src/include/access/genam.h:98-100` "struct definitions appear in relscan.h" for `IndexScanDesc` and `SysScanDesc` (`src/include/access/relscan.h:146`, `:219`).
  - Exceptions, where callers must embed or fill in the struct: `ReadBuffersOperation` is defined in `src/include/storage/bufmgr.h:131-154`, with its caller-set members marked at `:133`; `HeapScanDescData` is public in `src/include/access/heapam.h:58-106` so the table-AM layer can embed `rs_base` (`:60`).
  - Areas reached: A, B, C, E, G.
- **Check:** for each object a module hands out, the public header should have only `typedef struct X X;` or `typedef struct XData *X;`, and the struct body should appear in one `.c` or a header named as private to the implementing files. A struct body in a widely included header whose fields no outside caller touches is a violation.
- **Applies when:** the object is created and consumed only through the module's functions.
- **Don't apply when:** callers must embed the struct by value or set its fields themselves.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-MOD-003: Start every `.c` file with `#include "postgres.h"`, then system headers, then project headers in one block sorted by path.

- **Rationale:** `postgres.h` sets up types, configuration and portability macros that every later header relies on; a fixed order makes missing or duplicate includes easy to spot.
- **Evidence:**
  - Search: the first `#include` is `"postgres.h"` in all 82 in-scope backend `.c` files (the area files of A to G, io_uring excluded). In the top include block, project headers are in byte order of path in 79 of the 82; the exceptions are `src/backend/access/transam/xlogrecovery.c:65-66` (`pgstat_internal.h` before `pg_lsn.h`), `src/backend/access/transam/xlogutils.c:23-24` (`xlogrecovery.h` before `xlog_internal.h`) and `src/backend/storage/aio/read_stream.c:76-81` (`miscadmin.h` first, `smgr.h` before `read_stream.h`). No file in the 82 puts a system header after a project header.
  - `src/backend/storage/buffer/bufmgr.c:35-46`: `postgres.h`, `<sys/file.h>`, `<unistd.h>`, then `access/tableam.h` onwards, with a conditional include kept in sorted position.
  - `src/backend/access/transam/xloginsert.c:20-32`: `postgres.h`, then `<lz4.h>`/`<zstd.h>` under `#ifdef`, then `access/xact.h` onwards.
  - `src/backend/access/transam/timeline.c:32-44`: `postgres.h`, `<sys/stat.h>`, `<unistd.h>`, then `access/timeline.h` to `utils/wait_event.h`.
  - `src/backend/access/heap/heapam.c:32-57`: `postgres.h`, then `access/heapam.h` to `utils/syscache.h`.
  - Server-only or debug-only headers sit after the sorted block under their own guard (`src/backend/access/transam/xlogreader.c:36-42`, `src/backend/access/transam/xlog.c:111-113`).
  - Areas reached: all seven (A to G).
- **Check:** the first include is the project's base header; system headers follow; project includes form one sorted block. A violation is a system header before the base header, or an unsorted project include list.
- **Applies when:** a project has a base header that configures the compile.
- **Don't apply when:** the project relies on each header being self-contained and has no base header.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-MOD-004: Share code that client tools also need from one source, fence the server-only parts with `#ifndef FRONTEND`, and keep server-only error reporting out of the shared parts.

- **Rationale:** WAL reading, WAL file naming, checksum computation and tuple-header access are needed by stand-alone tools that read WAL or data files. One source avoids two drifting copies of format logic, and the fences keep server-only calls and static inline functions out of tool builds.
- **Evidence:**
  - `src/backend/access/transam/xlogreader.c:14-15` "This file is compiled as both front-end and backend code, so it may not use ereport, server-defined static variables, etc."; `:36-42` backend headers under `#ifndef FRONTEND`, `common/logging.h` otherwise; `:2021-2027` the one hard failure is `elog(ERROR)` in the backend and `pg_fatal` in the frontend.
  - `src/include/access/xlog_internal.h:11-12` "must be includable in both frontend and backend contexts"; `:363-377` `RmgrIdExists`/`GetRmgr` fenced with `#ifndef FRONTEND`. `src/include/access/xlogreader.h:37-39`, `:430-432` the same.
  - `src/include/storage/bufmgr.h:390-397` "Although this header file is nominally backend-only, certain frontend programs like pg_waldump include it ... hence hide these with #ifndef FRONTEND."
  - `src/include/storage/checksum_impl.h:6-9`: the checksum code "exists for the benefit of external programs" that `#include` it (pg_checksums and pg_upgrade do).
  - `src/include/access/transam.h:364-369`: "Some frontend programs include this header ... hence hide them with #ifndef FRONTEND."
  - `src/include/access/htup_details.h:411`, `:1010`: inline tuple-header and attribute accessors fenced with `#ifndef FRONTEND`.
  - Areas reached: A (bufmgr.h, checksum_impl.h), C (xlogreader, xlog_internal.h), D (transam.h), E (htup_details.h).
- **Check:** for a file or header used by tools, every server-only call (error raising, shared state, buffer manager, static inline functions that reference server symbols) sits inside a `#ifndef FRONTEND` region or has a frontend twin. A violation is an unguarded `ereport`, server global or server header in a shared file.
- **Applies when:** format or parsing code is used both inside a server and by offline tools.
- **Don't apply when:** the code is only ever linked into one program; the guards then add noise.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-MOD-005: Make one module the only place that calls the OS `open`, `fopen` and `opendir` primitives; everything else opens files through its wrappers.

- **Rationale:** fd.c can only keep the process under its file-descriptor budget, close least-recently-used files on EMFILE, and release descriptors at abort if every open passes through it.
- **Evidence:**
  - `src/include/storage/fd.h:21-41` "These are NOT JUST RENAMINGS OF THE UNIX ROUTINES. Use them for all file activity", naming `AllocateFile`, `AllocateDir`, `OpenTransientFile` and, as last resort, `AcquireExternalFD`/`ReserveExternalFD`.
  - `src/backend/storage/file/fd.c:1109` `BasicOpenFilePerm` "should be the *only* direct call of open() in the backend" (the call at `:1121`/`:1123`); `:2628` the same for `fopen()` in `AllocateFile` (call at `:2649`).
  - Search: across the 82 in-scope backend `.c` files, no raw `open(`, `fopen(` or `opendir(` call appears outside `storage/file/fd.c`.
  - Users of the wrappers: `src/backend/storage/smgr/md.c:249` `PathNameOpenFile`; `src/backend/storage/file/copydir.c:164`, `:222` `OpenTransientFile`/`CloseTransientFile`; `src/backend/storage/file/buffile.c:167` `OpenTemporaryFile`; `src/backend/access/transam/xlog.c:3270`, `:3298` `BasicOpenFile` for WAL segments; `src/backend/access/transam/slru.c:810`, `:1013` `OpenTransientFile` for SLRU segments.
  - Exception: descriptors from `BasicOpenFile` are not tracked by fd.c, so WAL code closes them with a raw `close()` (`src/backend/access/transam/xlog.c:3384`, `src/backend/access/transam/xlogutils.c:857`).
  - Areas reached: B (fd.c and its users), C (WAL), D (SLRU).
- **Check:** grep for raw `open(`, `fopen(`, `opendir(` outside the file-access module. Each hit is a violation unless it reports itself with an external-descriptor reservation. Closing goes through the wrapper paired with the open (`FileClose`, `CloseTransientFile`, `FreeFile`, `FreeDir`), except for untracked `BasicOpenFile` descriptors.
- **Applies when:** a long-running process holds many files and must respect a descriptor limit or clean up on error.
- **Don't apply when:** short-lived tools that open a handful of files.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-MOD-006: Have each module that owns shared memory export one `const ShmemCallbacks <Module>ShmemCallbacks` table of file-static request and init (and, where needed, attach) callbacks, and request its memory in the request callback rather than allocate it.

- **Rationale:** the shared-memory layer calls every subsystem through the same hook. Modules declare their sizes in `request_fn` and set up contents in `init_fn`, so nobody allocates shared memory ad hoc and setup order stays central.
- **Evidence:**
  - Search: 14 in-scope files define such a table: `src/backend/storage/buffer/buf_init.c:32`, `buf_table.c:38`, `freelist.c:64`; `src/backend/storage/aio/aio_init.c:34` (with `attach_fn`); `src/backend/access/transam/xlog.c:585` (with `attach_fn`), `xlogrecovery.c:314`, `xlogprefetcher.c:207`; `clog.c:115-118`, `subtrans.c:75`, `commit_ts.c:89`, `multixact.c:233`, `varsup.c:39`, `twophase.c:197`; `src/backend/access/nbtree/nbtutils.c:424-427`.
  - `src/backend/storage/buffer/buf_init.c:29-30`, `:74-90`: the callbacks are `static`; `BufferManagerShmemRequest` calls `ShmemRequestStruct` for each area.
  - Search: no in-scope file calls `ShmemInitStruct` or `ShmemAlloc` directly.
  - Test modules follow the same form with a `static const` table and `RegisterShmemCallbacks`: `src/test/modules/test_slru/test_slru.c:51`, `:230`; `src/test/modules/test_aio/test_aio.c:81`, `:150`.
  - Areas reached: A, B, C, D, F, G.
- **Check:** look for one exported, const callback table per module, named after the module, with static callbacks. A violation is a module that allocates shared state from some other entry point, or exports its init function directly.
- **Applies when:** many subsystems must be sized and initialised in a defined phase.
- **Don't apply when:** the program has no shared-memory phase and no central startup.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-MOD-007: Configure a shared mechanism through one per-client options struct of settings and callbacks registered once, so the generic code never names a client, and give every client of it the same set of lifecycle entry points.

- **Rationale:** clog, subtrans, commit_ts and multixact all store fixed-size entries indexed by a wrapping ID. `slru.c` holds the buffering, I/O, truncation and fsync, and knows nothing about transactions: ordering, error detail, fsync routing and directory come in through `SlruOpts`. Because each client has the same Bootstrap/Startup/CheckPoint/Extend/Truncate/redo/sync-forwarder shape, startup, checkpoint and recovery drive every store the same way, and a new store has an obvious template.
- **Evidence:**
  - `src/include/access/slru.h:115-184`: `SlruOpts` with `Dir`, `nslots`, `nlsns`, `sync_handler`, `PagePrecedes`, `errdetail_for_io_error` and tranche IDs.
  - `src/backend/access/transam/clog.c:812-826`, `src/backend/access/transam/subtrans.c:246-259`, `src/backend/access/transam/commit_ts.c:551-564`, `src/backend/access/transam/multixact.c:1795`: each client registers through `SimpleLruRequest(...)` with its own options.
  - `src/test/modules/test_slru/test_slru.c:236-250`: a test module registers its own SLRU the same way.
  - `src/include/access/clog.h:43-50`, `:56` (BootStrapCLOG, StartupCLOG, TrimCLOG, CheckPointCLOG, ExtendCLOG, TruncateCLOG, clogsyncfiletag, clog_redo); `src/include/access/subtrans.h:18-22`; `src/include/access/commit_ts.h:30-41`, `:56`; `src/include/access/multixact.h:142-161`, `:177`: the same lifecycle set in each client (subtrans has no redo and no sync forwarder because it is not WAL-logged or fsynced).
  - `src/backend/access/transam/clog.c:1121-1125` and `src/backend/access/transam/multixact.c:2988-3001`: the sync entry points only forward to `SlruSyncFileTag`.
  - `src/backend/access/transam/README:393-396`: "slru.c is the supporting mechanism for both pg_xact and pg_subtrans."
  - Strength is local: the full pattern (options struct plus the shared lifecycle) is the SLRU family in area D, with G's test module as one more client of it.
- **Check:** in the generic module, search for client-specific identifiers or `if (client == X)` branches; every difference should come through the registered descriptor. For each client, list its public entry points against the family's set. A violation is the generic layer reaching into one client's headers, or a client that does its own buffering or file I/O, or skips a lifecycle step without a comment saying why.
- **Applies when:** one mechanism serves several clients that differ in a few policy points and share an access pattern (append at the head, random reads, truncate at the tail).
- **Don't apply when:** there is a single client and no plan for more, or the clients' access patterns really differ.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## NAM: Naming

### PGSTORE-NAM-001: Prefix exported functions with their module's or layer's name (`Page*`, `smgr*`, `md*`, `pgaio_*`, `read_stream_*`, `relation_`/`table_`/`index_`/`systable_`, `bt*` for AM callbacks and `_bt_*` for internal cross-file functions), and mark file-private helpers where the module has such a convention.

- **Rationale:** in a C codebase with one global namespace the prefix tells the reader at the call site which module or layer is being entered (generic relation, table AM, index AM, storage manager, disk implementation), and keeps modules from colliding.
- **Evidence:**
  - `src/include/storage/bufpage.h:520-540`: every function starts `Page`. `src/include/storage/buf_internals.h:585-598`: `Strategy*` for freelist.c (plus `IOContextForStrategy`) and `BufTable*` for buf_table.c. `src/include/storage/read_stream.h:85-108`: all `read_stream_*`. `src/include/storage/bulk_write.h:33-39`: all `smgr_bulk_*`. `src/backend/access/common/bufmask.c:31`, `:46`, `:70`, `:94`, `:118`: `mask_*`.
  - `src/include/storage/smgr.h:79-119`: every function starts `smgr` (exceptions `AtEOXact_SMgr` and `ProcessBarrierSmgrRelease` at `:120-121`). `src/include/storage/md.h:26-55`: storage functions start `md` (exceptions `ForgetDatabaseSyncRequests`, `DropRelationFiles` at `:57-58`). `src/include/storage/aio.h:278-360`: `pgaio_*`.
  - `src/backend/storage/smgr/md.c:155-165`: file-private helpers `_fdvec_resize`, `_mdfd_segpath`, `_mdfd_openseg`, `_mdfd_getseg`, `_mdnblocks` marked with a leading underscore.
  - `src/include/access/nbtree.h:1151-1154` "external entry points for btree" (`btbuildempty`, `btinsert`, ...); `:1213-1215` `_bt_doinsert` among the internal functions shared between files. Search: all 85 `extern` functions in nbtree.h start `bt` or `_bt`.
  - `src/backend/access/common/relation.c:48` `relation_open`; `src/include/access/tableam.h:943` `table_beginscan`; `src/backend/access/index/indexam.c:257` `index_beginscan`; `src/backend/access/index/genam.c:388` `systable_beginscan`; `src/backend/access/nbtree/nbtree.c:124` `bthandler`.
  - Exceptions: older headers mix styles, e.g. `src/include/access/heapam.h` exports `heap_*` beside `HeapTupleSatisfies*` and `GetBulkInsertState`; `src/include/storage/fd.h:133-151` uses `File*`, `PathName*` and `Allocate*` families.
  - Areas reached: A, B, F, G.
- **Check:** list a module's `extern` functions; each should share the module's prefix and one case style. Flag unprefixed names (`init()`, `compact()`), a function carrying another module's prefix, or an internal helper of a multi-file module exported without the internal marker.
- **Applies when:** writing C or any language without namespaces, especially with layered modules.
- **Don't apply when:** the language has modules or namespaces that already qualify the name.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-NAM-002: Name a pointer typedef after the concept and the struct it points to with a `Data` suffix (`Page`/`PageData`, `HeapTuple`/`HeapTupleData`, `Relation`/`RelationData`).

- **Rationale:** the plain name is what code passes around; the `Data` suffix marks the rare places that deal with the struct by value or need its size.
- **Evidence:**
  - Search: in the in-scope storage and access headers, 41 of 43 pointer typedefs follow `typedef [struct] XData *X;`. The two exceptions are not structs: `typedef void *Block;` (`src/include/storage/bufmgr.h:26`) and `typedef PGIOAlignedBlock *BulkWriteBuffer;` (`src/include/storage/bulk_write.h:28`).
  - `src/include/storage/bufpage.h:80-81` `PageData`/`Page`, `:184-199` `PageHeaderData`/`PageHeader`; `src/include/storage/itemid.h:32` `ItemId`; `src/include/storage/buf.h:44` `BufferAccessStrategy`.
  - `src/include/storage/smgr.h:72` `SMgrRelationData *SMgrRelation`.
  - `src/include/access/xlog_internal.h:55`, `:72` `XLogPageHeader`, `XLogLongPageHeader`.
  - `src/include/access/slru.h:108` `SlruShared`; `src/include/access/twophase.h:31` `GlobalTransaction`.
  - `src/include/access/htup.h:23`, `:27`, `:71` `HeapTupleHeader`, `MinimalTuple`, `HeapTuple`; `src/include/access/heapam.h:107` `HeapScanDesc`.
  - `src/include/access/nbtree.h:72`, `:750`, `:807` `BTPageOpaque`, `BTStack`, `BTScanInsert`.
  - `src/include/access/tupdesc.h:164` `TupleDesc`; `src/include/access/skey.h:75` `ScanKey`; `src/include/access/relscan.h:74` `TableScanDesc`.
  - Areas reached: all seven (A to G).
- **Check:** for each `typedef struct ... *Name`, the struct tag should be `NameData`. A pointer typedef with an unrelated struct name, or a `...Ptr` naming scheme, is a deviation.
- **Applies when:** a type is normally handled by pointer.
- **Don't apply when:** the type is a small value passed by copy (`BufferTag`, `RelFileLocator`).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-NAM-003: Give positions and identifiers their own typedefs with a named `Invalid<Type>` sentinel and a `<Type>IsValid()` predicate, and test against the named sentinel or the predicate, never a bare literal.

- **Rationale:** zero, -1 and `0xFFFFFFFF` all serve as "none" for different types. A typedef documents what an integer means, and a named constant and predicate make the meaning visible and survive a change of encoding.
- **Evidence:**
  - `src/include/access/xlogdefs.h:21-30`: `typedef uint64 XLogRecPtr`; zero is invalid because "no XLOG record can begin at zero"; `InvalidXLogRecPtr`, `XLogRecPtrIsValid`, `XLogRecPtrIsInvalid`. `:47` `LSN_FORMAT_ARGS` statically asserts its argument is an `XLogRecPtr`; `:52`, `:63` `XLogSegNo`, `TimeLineID`.
  - `src/include/storage/buf.h:20-31`: `Buffer`, "Zero is invalid", `InvalidBuffer`, `BufferIsInvalid`; `src/include/storage/bufmgr.h:419` `BufferIsValid`. `src/include/storage/block.h:33`, `:71` `InvalidBlockNumber` (0xFFFFFFFF) and `BlockNumberIsValid`. `src/include/storage/off.h:26`, `:39` `InvalidOffsetNumber`, `OffsetNumberIsValid`.
  - `src/include/access/transam.h:31`, `:41` `InvalidTransactionId`, `TransactionIdIsValid`; `src/include/access/multixact.h:25`, `:29` `InvalidMultiXactId`, `MultiXactIdIsValid`.
  - Search over the 82 in-scope `.c` files: `XLogRecPtrIsValid(` 57 uses and no direct comparison with `InvalidXLogRecPtr`; `MultiXactIdIsValid(` 23 and none; `TransactionIdIsValid(` 94 against 9 direct comparisons. For `Buffer`, `BlockNumber` and `OffsetNumber`, code also compares directly with the named constant (57, 42 and 27 comparisons), which still satisfies the rule's "never a bare literal".
  - Uses: `src/backend/access/transam/xloginsert.c:535`, `src/backend/access/transam/xlog.c:887`, `src/backend/access/transam/timeline.c:553`; `src/backend/storage/buffer/bufmgr.c:5808`; `src/backend/storage/page/bufpage.c:228`; `src/backend/storage/aio/read_stream.c:192` (end of stream returned as `InvalidBlockNumber`); `src/backend/access/transam/generic_xlog.c:429-430` (`InvalidXLogRecPtr` returned when nothing was logged).
  - Areas reached: A, C, D.
- **Check:** values of the domain are declared with the typedef, not the base integer; tests for "none" use the `Invalid*` constant or the predicate. A violation is `if (lsn == 0)`, a comparison with `-1` or `~0`, or a `uint64` local holding an LSN.
- **Applies when:** a plain integer carries a domain meaning and reserves one value to mean "absent".
- **Don't apply when:** the language has an option or nullable type for absence, or every value of the domain is legitimate.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-NAM-004: Prefix the members of each enum and each family of flag or code macros with one short uppercase tag naming the type, field or function they belong to, and give the family's masks the same tag.

- **Rationale:** a bare `NORMAL` or `OVERWRITE` could belong to anything. The tag ties a constant to the argument or field it is valid for, so a `PIV_` flag passed where a `PAI_` flag is expected, or a `BKPBLOCK_` bit tested against `xl_info`, looks wrong.
- **Evidence:**
  - `src/include/storage/bufmgr.h:34-40` `BAS_*`, `:205-223` `BUFFER_LOCK_*`; `src/include/storage/bufpage.h:213-218` `PD_*` ending with `PD_VALID_FLAG_BITS`, `:496-503` `PAI_*` for `PageAddItemExtended` and `PIV_*` for `PageIsVerified`; `src/include/storage/read_stream.h:21-64` `READ_STREAM_*`; `src/include/storage/buf_internals.h:106-127` `BM_*`.
  - `src/include/storage/aio.h:60-77` `PGAIO_HF_*`, `:90-92` `PGAIO_OP_*`.
  - `src/include/access/xloginsert.h:31-43` `REGBUF_*` for `XLogRegisterBuffer`; `src/include/access/xlogrecord.h:157-163` `BKPIMAGE_*` for `bimg_info`, `:196-202` `BKPBLOCK_*` with `BKPBLOCK_FORK_MASK`/`BKPBLOCK_FLAG_MASK`; `src/include/access/xlog_internal.h:75-81` `XLP_*` for `xlp_info`, ending with `XLP_ALL_FLAGS`; `src/include/access/xlog.h:163-180` `CHECKPOINT_*`.
  - `src/include/access/xact.h:189-191` `XACT_XINFO_HAS_*`.
  - `src/include/access/heapam_xlog.h:72-79` `XLH_INSERT_*`.
  - `src/include/access/nbtree.h:77-80` `BTP_*` page flags.
  - Areas reached: A, B, C, D, E, F.
- **Check:** every enumerator and flag macro in a group shares a prefix unique to that group, and the group's masks use it too. Flag constants without a prefix, two groups sharing a prefix, or a flag tested against a field of another family.
- **Applies when:** constants live in a flat namespace.
- **Don't apply when:** the language scopes enum members (`enum class`, Python `Enum`) or keeps typed flag sets apart.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-NAM-005: Name entry-point variants by what differs: `_common`/`Internal`/`Impl` for the shared worker behind thin entry points, `Extended` for a form with more parameters, `try_` for a form that returns NULL instead of raising an error, `simple_` for a form that turns any non-OK result into an ERROR, and `IfAny` for a getter that reads without assigning.

- **Rationale:** callers can tell from the name alone whether failure is reported or raised, whether a call may have side effects, and where the real logic lives.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:1278` `ReadBuffer_common`; `:1373` `StartReadBuffersImpl`, called by `StartReadBuffers` (`:1626`) and `StartReadBuffer` (`:1647`); `src/backend/storage/aio/read_stream.c:759` `read_stream_begin_impl` behind both `read_stream_begin_*` entry points; `src/include/storage/bufmgr.h:325`, `:333-340` `LockBufferInternal` behind inline `LockBuffer`.
  - `src/backend/storage/page/bufpage.c:196` `PageAddItemExtended`, with `PageAddItem` kept as a macro over it (`src/include/storage/bufpage.h:505-508`).
  - `src/backend/access/transam/xlogutils.c:303`, `:362` `XLogReadBufferForRedo` and `XLogReadBufferForRedoExtended`.
  - `src/backend/access/transam/xact.c:429` `GetTopTransactionId` "assigning one if it's not yet set"; `:444` `GetTopTransactionIdIfAny` returns `InvalidTransactionId` if none is assigned (comments at `:422-426`, `:436-442`); `src/include/access/xact.h:443-449` the `IfAny` family; `src/backend/access/transam/xact.c:1348` `RecordTransactionCommit` uses the `IfAny` form to decide whether a commit record is needed.
  - `src/backend/access/heap/heapam.c:2705`, `:3223`, `:4660` `simple_heap_insert`, `simple_heap_delete`, `simple_heap_update`.
  - `src/backend/access/common/relation.c:89` `try_relation_open`, `:173` `relation_openrv_extended(..., missing_ok)`; `src/backend/access/table/table.c:60` `try_table_open`, `:103` `table_openrv_extended`; `src/backend/access/index/indexam.c:153` `try_index_open`; `src/backend/access/table/tableam.c:316`, `:361` `simple_table_tuple_delete`, `simple_table_tuple_update`.
  - Areas reached: A, C, D, E, G.
- **Check:** where two or more public functions share logic, look for one suffixed worker; a new no-error, extended or side-effect-free variant should use these affixes with the same meanings. Flag copy-pasted bodies, a worker named like an entry point, or a getter that sometimes allocates with nothing in its name to say so.
- **Applies when:** one operation has several entry signatures or failure behaviours.
- **Don't apply when:** there is only one caller-facing form, or the variant differs in something else; then use a descriptive suffix (`_ordered`, `_tidrange`).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-NAM-006: Prefix the fields of on-disk headers and widely passed descriptor structs with a short abbreviation of the struct's name.

- **Rationale:** fields stay greppable and self-identifying when the struct is reached through casts into raw pages or WAL buffers, or when base and derived descriptors appear in one expression (`scan->rs_base.rs_rd`).
- **Evidence:**
  - `src/include/storage/bufpage.h:184-197`: `pd_lsn`, `pd_checksum`, `pd_flags`, `pd_lower`, ... in `PageHeaderData`.
  - `src/include/access/xlogrecord.h:43-49`: `xl_tot_len`, `xl_xid`, `xl_prev`, `xl_info`, `xl_rmid`, `xl_crc`; `src/include/access/xlog_internal.h:39-50` `xlp_*` in the WAL page header; `src/include/access/xlogreader.h:45-50` `ws_*` in `WALOpenSegment`, `:382-389` `wre_*` in `WALReadError`; `src/include/access/xlog.h:186-204` `ckpt_*` in `CheckpointStatsData`.
  - `src/include/access/htup_details.h:124`, `:191`: `t_xmin`, `t_infomask2` in the heap tuple header.
  - `src/include/access/nbtree.h:63-70`: `btpo_prev`, `btpo_next`, `btpo_level`, `btpo_flags`, `btpo_cycleid`.
  - `src/include/access/relscan.h:33-50` `rs_*` in `TableScanDescData`; `src/include/access/skey.h:64-73` `sk_*` in `ScanKeyData`; `src/include/access/heapam.h:60` the derived scan embeds `rs_base` under the same prefix.
  - Exceptions: small in-memory working structs often use bare names, e.g. `ReadBuffersOperation` (`src/include/storage/bufmgr.h:134-153`: `rel`, `smgr`, `forknum`) and `IndexBuildResult` (`src/include/access/genam.h:38-42`).
  - Areas reached: A, C, E, F, G.
- **Check:** in a struct that describes persistent data or is passed through many layers, all fields share one 2-4 letter prefix unique to that struct. A violation is a new field without the prefix, or a bare generic name (`len`, `info`) on such a struct.
- **Applies when:** structs are on-disk or wire formats, or descriptors passed widely by pointer.
- **Don't apply when:** small private structs whose fields are only touched in one function or one file.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-NAM-007: Name WAL artefacts by one scheme: resource-manager callbacks `<rmgr>_redo`/`_desc`/`_identify`/`_mask`, opcodes `XLOG_<RMGR>_<OP>`, record structs `xl_<rmgr>_<op>`, sizes `SizeOf<Rmgr><Op>` (or `MinSizeOf...` for variable-length records), per-record flag bits under their own prefix (`XLH_<OP>_*`), block IDs `<RMGR>_<OP>_BLKREF_<BUF>`, and replay helpers `<rmgr>_xlog_<op>`.

- **Rationale:** writer, redo, description and decoding code for one record type can be found and matched by name, and the rmgr table reads as a grid. A reader of a record struct knows which opcode it belongs to, which macro gives the bytes to register and where its replay routine lives.
- **Evidence:**
  - `src/include/access/rmgrlist.h:27-30`: the column header and rows, e.g. `xlog_redo, xlog_desc, xlog_identify`; `src/include/access/xlog.h:247-249` `xlog_redo`/`xlog_desc`/`xlog_identify` beside the CamelCase module API (`XLogInsertRecord` `:225`, `XLogFlush` `:231`); `src/backend/access/transam/generic_xlog.c:478`, `:539` `generic_redo`, `generic_mask` beside `GenericXLogStart`/`GenericXLogFinish` (`:269`, `:337`).
  - `src/include/access/xact.h:170-172` `XLOG_XACT_COMMIT`, `XLOG_XACT_ABORT`; `:321`, `:335` `xl_xact_commit` and `MinSizeOfXactCommit`; `src/include/access/multixact.h:95-121` `XLOG_MULTIXACT_*`, `xl_multixact_create`/`SizeOfMultiXactCreate`, `xl_multixact_truncate`/`SizeOfMultiXactTruncate`; `src/include/access/commit_ts.h:47-56` `xl_commit_ts_truncate`, `SizeOfCommitTsTruncate`, `commit_ts_redo`.
  - `src/include/access/heapam_xlog.h:33-40` `XLOG_HEAP_INSERT` ... `XLOG_HEAP_INPLACE`; `:72-79` `XLH_INSERT_*`; `:115-116` `HEAP_DELETE_BLKREF_HEAP`, `HEAP_DELETE_BLKREF_VM`; `:118-126` `xl_heap_delete` and `SizeOfHeapDelete`; `src/backend/access/heap/heapam.c:3126-3128` the writer uses `SizeOfHeapDelete` and `HEAP_DELETE_BLKREF_HEAP`; `src/backend/access/heap/heapam_xlog.c:331`, `:403` `heap_xlog_delete`, `heap_xlog_insert`.
  - `src/include/access/nbtxlog.h:27-43` `XLOG_BTREE_INSERT_LEAF` ... `XLOG_BTREE_META_CLEANUP`; `xl_btree_insert` with `SizeOfBtreeInsert` (`:79-87`); `src/backend/access/nbtree/nbtxlog.c:158` `btree_xlog_insert`, `:1004` `btree_redo`.
  - Exception: clog and commit_ts opcodes omit the `XLOG_` prefix (`src/include/access/clog.h:53-54` `CLOG_ZEROPAGE`, `CLOG_TRUNCATE`; `src/include/access/commit_ts.h:44-45`).
  - Areas reached: C, D, E, F.
- **Check:** for each WAL record type, find an opcode constant, an `xl_` struct, a size macro and a redo routine sharing the rmgr stem. A violation is a CamelCase redo function, a record struct registered with a bare `sizeof` when it has a flexible tail, an opcode with no matching struct name, or a block reference given as a bare integer.
- **Applies when:** a project has a typed log or wire format with several record kinds per owner and matching write and replay code.
- **Don't apply when:** there are only one or two record types.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-NAM-008: Name each subsystem's transaction-boundary hook after the boundary it runs at: `AtStart_`, `AtSubStart_`, `AtCommit_`, `AtAbort_`, `AtCleanup_`, `AtEOXact_`, `AtEOSubXact_`, `AtPrepare_` or `PostPrepare_`, followed by the subsystem name.

- **Rationale:** `xact.c` calls many subsystems at fixed points in commit, abort, prepare and subtransaction end. A fixed prefix says when a hook runs, so the call sequences in `CommitTransaction`, `PrepareTransaction` and `AbortTransaction` can be read and checked against each other.
- **Evidence:**
  - `src/backend/access/transam/xact.c:336-343`: `AtAbort_Memory`, `AtCleanup_Memory`, `AtCommit_Memory`, `AtStart_Cache`, `AtStart_Memory`, ...
  - `src/backend/access/transam/xact.c:2473-2530`: the run of `AtEOXact_Aio`, `AtEOXact_Buffers`, `AtEOXact_MultiXact`, `AtEOXact_SMgr`, `AtEOXact_Files` in `CommitTransaction`; `:2733`, `:2801` `AtPrepare_MultiXact`, `PostPrepare_MultiXact` in `PrepareTransaction`.
  - `src/backend/storage/buffer/bufmgr.c:4224` `AtEOXact_Buffers`; `src/backend/storage/buffer/localbuf.c:1027` `AtEOXact_LocalBuffers`.
  - `src/backend/storage/smgr/smgr.c:1017` `AtEOXact_SMgr`; `src/backend/storage/file/fd.c:3184`, `:3217` `AtEOSubXact_Files`, `AtEOXact_Files`; `src/backend/storage/aio/aio.c:1203` `AtEOXact_Aio`.
  - `src/include/access/multixact.h:145-147` `AtEOXact_MultiXact`, `AtPrepare_MultiXact`, `PostPrepare_MultiXact`; `src/backend/access/transam/twophase.c:311`, `:351` `AtAbort_Twophase`, `PostPrepare_Twophase`.
  - Areas reached: A, B, D.
- **Check:** hooks called at transaction boundaries use one of the fixed prefixes. A violation is a hook named after what it does (`cleanup_foo`, `foo_reset`) with nothing saying when it runs.
- **Applies when:** one core state machine calls into many subsystems at a few fixed points.
- **Don't apply when:** there are only one or two such hooks.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-NAM-009: Name injection points in lowercase hyphen-separated words that say where the point is and what has just happened or is about to (`nbtree-leave-leaf-split-incomplete`, `commit-before-clog-update`).

- **Rationale:** tests attach to injection points by string. A consistent, grep-friendly scheme says where the point is and at which moment, and the same string is used at the code site and in the test.
- **Evidence:**
  - Search: 21 distinct injection-point names in the in-scope backend files; 19 are lowercase and hyphenated.
  - `src/backend/access/nbtree/nbtinsert.c:1258`, `:1260`, `:2312`; `src/backend/access/nbtree/nbtpage.c:2039`, `:2390`: `nbtree-leave-leaf-split-incomplete`, `nbtree-leave-internal-split-incomplete`, `nbtree-finish-incomplete-split`, `nbtree-finish-half-dead-page-vacuum`, `nbtree-leave-page-half-dead`.
  - `src/backend/access/transam/xact.c:1382`, `:1933` `commit-before-clog-update`, `transaction-abort-after-clog`; `src/backend/access/transam/multixact.c:759` `multixact-create-from-members`.
  - `src/backend/access/transam/xlog.c:7094`, `:7481` `create-checkpoint-initial`, `checkpoint-before-old-wal-removal`.
  - `src/backend/storage/aio/aio.c:538` `aio-process-completion-before-shared`.
  - `src/backend/access/index/genam.c:857` `inplace-before-pin`.
  - Tests use the same strings: `src/test/modules/test_aio/test_aio.c:113`, `src/test/modules/test_slru/t/001_multixact.pl:39`.
  - Exceptions: `src/backend/access/heap/heapam.c:3374` `heap_update-before-pin` and `:6276` `heap_lock_updated_tuple` use function names with underscores.
  - Areas reached: B, C, D, F, G.
- **Check:** a new injection-point name is all lowercase, hyphen-separated, and names the place and the moment (before/after/leave). A violation is a CamelCase or underscore name, or one that names neither place nor moment.
- **Applies when:** adding any named test hook (`INJECTION_POINT`, `_LOAD`, `_CACHED`).
- **Don't apply when:** none; the two underscore names in heapam.c do not follow it.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## API: Interface design

### PGSTORE-API-001: Build every WAL record through the staged protocol (begin, register each modified buffer under a small block ID and the data by reference, then one insert call that returns the end position), and have redo fetch each page by the block ID it was registered under.

- **Rationale:** The insert step, not the caller, decides whether a full-page image is needed, because that depends on checkpoint state known only under the insertion lock; callers therefore hand over references, not finished bytes. Data is referenced, not copied, so registration is cheap inside a critical section. The block ID is the contract between writer and redo routine: it is what lets insertion protect a page against torn writes and lets tools see every changed page.
- **Evidence:**
  - `src/backend/access/transam/README:499-528`: the five-function API (`XLogBeginInsert`, `XLogRegisterBuffer`, `XLogRegisterData`, `XLogRegisterBufData`, `XLogInsert`) with a worked example.
  - `src/backend/access/transam/README:562-565`: "It is important to register every buffer modified by the action with XLogRegisterBuffer, to avoid torn-page hazards."
  - `src/backend/access/transam/xloginsert.c:152-167`: `XLogBeginInsert` refuses a second begin; `:225-239` `XLogResetInsertion` clears the staging area; `:241-246` "This must be called for every page that the WAL-logged operation modifies."
  - `src/backend/access/transam/xloginsert.c:481-540`: `XLogInsert` errors if begin was not called, assembles the record and loops until `XLogInsertRecord` returns a valid end position.
  - `src/backend/access/transam/xlog.c:22-25`: `XLogInsertRecord` is low level; "Most callers should not call this directly".
  - `src/backend/access/transam/xlogutils.c:273-275`: redo addresses a page by "the ID number the block was registered with"; `:478-481` pages not registered "will be invisible to tools that need to know which pages are modified".
  - `src/backend/access/transam/generic_xlog.c:345`, `:388-394`, `:399`: generic WAL begins, registers block `i`, inserts; `:498` its redo reads block `block_id`.
  - `src/backend/access/heap/heapam.c:2153-2180`: `heap_insert` begins, registers the heap page and the VM page under named block IDs (`HEAP_INSERT_BLKREF_HEAP`, `HEAP_INSERT_BLKREF_VM`), inserts.
  - `src/backend/access/nbtree/nbtinsert.c:1342-1409`: insertion registers blocks 0, 1, 2 and inserts; `:2010-2014` the split registers blocks 0 and 1.
  - `src/backend/access/transam/xact.c:6027`, `:6081`: the commit record uses the same begin/insert pair; `src/backend/access/transam/clog.c:1080-1082` likewise for clog truncation.
  - Search: `XLogBeginInsert()` occurs 18 times in the WAL files, 8 in the transaction files, 12 in the heap files and 11 in nbtree; none of those areas builds a record header itself.
  - Areas reached: C (xloginsert.c, generic_xlog.c, xlogutils.c), D (xact.c, clog.c), E (heapam.c), F (nbtinsert.c).
- **Check:** Every WAL write starts with `XLogBeginInsert()` and ends with `XLogInsert()`; no code builds a record header or calls `XLogInsertRecord` directly. For each record type the set of `XLogRegisterBuffer(n, …)` IDs on the write side equals the set of block IDs the redo routine reads. A violation is a page changed in the critical section but not registered, registered data freed or reused before the insert call, or redo touching a page through a non-WAL path.
- **Applies when:** A log writer must make insert-time decisions (full-page images, compression, headers) that depend on shared state, and replay or backup tools need to know which pages a record touched.
- **Don't apply when:** Records are fixed-format and logical (row or statement level), need no insert-time decisions, and replay does not address pages.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-002: In redo, get each page through `XLogReadBufferForRedo` (or its `Extended` form), apply the change only when it returns `BLK_NEEDS_REDO`, and release the buffer whenever it is valid.

- **Rationale:** One helper decides among restore-from-image, already applied, needs redo and page gone, so every redo routine shares the same idempotence and truncation handling instead of re-deriving it.
- **Evidence:**
  - `src/backend/access/transam/xlogutils.c:277-291`: the four `XLogRedoAction` values, and the buffer comes back locked even when no redo is needed.
  - `src/backend/access/transam/xlogutils.c:430`, `:445`, `:447`, `:450`: image restore returns `BLK_RESTORED`, the LSN test returns `BLK_DONE` or `BLK_NEEDS_REDO`, a missing page `BLK_NOTFOUND`.
  - `src/backend/access/transam/generic_xlog.c:498-531`: `if (action == BLK_NEEDS_REDO)` apply, `PageSetLSN`, `MarkBufferDirty`; then every valid buffer is released.
  - `src/backend/access/heap/heapam_xlog.c:56-62`, `:134-136`, `:357`: heap redo tests `== BLK_NEEDS_REDO` (21 such tests in the heap files).
  - `src/backend/access/nbtree/nbtxlog.c:142`, `:177`, `:303`, `:430`: nbtree redo uses the same test (10 in nbtree).
  - Search: no `ReadBuffer(`/`ReadBufferExtended(` call in `heapam_xlog.c`, `nbtxlog.c` or `generic_xlog.c`. Pages a record re-initialises from scratch use the companion `XLogInitBufferForRedo`, documented at `xlogutils.c:353` as always `BLK_NEEDS_REDO`.
  - Areas reached: C (xlogutils.c, generic_xlog.c), E (heapam_xlog.c), F (nbtxlog.c).
- **Check:** Redo code compares the result with `BLK_NEEDS_REDO` before touching page contents and releases the buffer whenever `BufferIsValid`. A violation is redo that reads a page with plain `ReadBuffer`, or applies changes on `BLK_DONE`/`BLK_RESTORED`.
- **Applies when:** Replay must be idempotent and pages may have been restored from images or truncated by later records.
- **Don't apply when:** Replay rebuilds state from scratch and never meets a partly applied page.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-003: Split a record's info byte between owner and framework with masks, and write every redo routine to dispatch on the masked opcode and end with `elog(PANIC, "<fn>: unknown op code %u", info)`.

- **Rationale:** The low four bits carry framework flags, so a handler that forgot to mask them would misread its own record type. An unknown opcode during replay means corrupt WAL or a version mismatch; carrying on would silently diverge from the primary, so recovery stops.
- **Evidence:**
  - `src/include/access/xlogrecord.h:57-63`: the high four bits belong to the rmgr, the low four (`XLR_INFO_MASK`) to the framework.
  - `src/backend/access/transam/xloginsert.c:490-497`: `XLogInsert` PANICs on caller bits outside the allowed set.
  - Search: 13 `& ~XLR_INFO_MASK` sites in `xlog.c`, `xlogreader.c`, `xlogrecovery.c`, `xlogprefetcher.c` (e.g. `xlogrecovery.c:2058`, `:2415`, `xlogprefetcher.c:538`).
  - `src/backend/access/transam/clog.c:1092-1115`: masks, asserts the record has no block references, if/else chain, PANIC. Same shape in `commit_ts.c:997-1025`, `multixact.c:2904-2982`, `xact.c:6470-6551` (xact masks with its own `XLOG_XACT_OPMASK`).
  - `src/backend/access/heap/heapam_xlog.c:1302`, `:1309`, `:1340-1341`: `heap_redo` masks, switches on `info & XLOG_HEAP_OPMASK`, `default: elog(PANIC, …)`; `heap2_redo` at `:1374`.
  - `src/backend/access/nbtree/nbtxlog.c:1006`, `:1055-1056`: `btree_redo` masks and ends with the PANIC default.
  - Search: `rg "unknown op code"` finds the ending in every in-scope redo routine above, and also in out-of-scope ones (`smgr_redo`, `standby_redo`, other index methods).
  - Exceptions: `xlog_redo` (`xlog.c:8432-8826`) masks but ends its if/else chain with no final `else`; `generic_redo` has a single record type and does not dispatch.
  - Areas reached: C (xlogrecord.h, xloginsert.c, xlogrecovery.c), D (clog.c, commit_ts.c, multixact.c, xact.c), E (heapam_xlog.c), F (nbtxlog.c).
- **Check:** Every comparison of a record's info byte with a type code is preceded by `& ~XLR_INFO_MASK` or the rmgr's own opmask; every `*_redo` dispatch (if/else chain or switch) ends with a PANIC naming the function and the opcode; redo for records that never carry block references asserts `!XLogRecHasAnyBlockRefs`. A violation is `XLogRecGetInfo(r) == XLOG_FOO`, or a redo routine that ignores unknown opcodes or ends with `ERROR`/`WARNING`.
- **Applies when:** One header byte is shared between a framework and plug-in record owners, and skipping a record during replay would corrupt state.
- **Don't apply when:** Each party has its own field, or the consumer is a best-effort reader (a dump or inspection tool) that should report and go on.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-004: Put the physical change of a page in one function that both normal execution and redo call, log that function's inputs rather than its output, and pair each record-encoding helper with its inverse decoder.

- **Rationale:** Replay must produce exactly the page that execution produced; sharing the code makes divergence impossible rather than merely tested for, and the inputs are smaller than the result, so records stay small.
- **Evidence:**
  - `src/backend/access/heap/pruneheap.c:459-463`: changes are applied in a critical section, which "also ensures that WAL replay will work the same as the normal case".
  - `src/backend/access/heap/pruneheap.c:1321` and `src/backend/access/heap/heapam_xlog.c:168`: both call `heap_page_prune_execute` (defined `pruneheap.c:2123`).
  - `src/include/access/heapam.h:524-545`: `heap_execute_freeze_tuple`, called at `src/backend/access/heap/heapam.c:7631` and in redo at `src/backend/access/heap/heapam_xlog.c:197`.
  - `src/backend/access/heap/heapam.c:2718` `compute_infobits` and `src/backend/access/heap/heapam_xlog.c:304-307` `fix_infomask_from_infobits`, "the reverse of compute_infobits".
  - `src/backend/access/nbtree/nbtinsert.c:1398-1400`: log `postingoff` and the original tuple; "REDO routine must reconstruct final itup … using _bt_swap_posting()"; `src/backend/access/nbtree/nbtxlog.c:218` redo does so.
  - `src/backend/access/nbtree/nbtdedup.c:262-263`: deduplication logs only the `intervals` array; `src/backend/access/nbtree/nbtxlog.c:509-524` replays with the same `_bt_dedup_*` routines and asserts the intervals match (`:525-526`).
  - `src/backend/access/nbtree/nbtpage.c:1451` and `src/backend/access/nbtree/nbtxlog.c:568`: VACUUM and its redo both build the updated posting tuple with `_bt_update_posting`.
  - `src/backend/access/transam/multixact.c:805` and `:2931`: creating a multixact and its redo both store it with `RecordNewMultiXact`.
  - Exception, stated: nbtree logs the left page's new high key because suffix truncation can run user-defined code (`src/include/access/nbtxlog.h:100-101`).
  - Areas reached: D (multixact.c), E (pruneheap.c, heapam.c, heapam_xlog.c), F (nbtinsert.c, nbtdedup.c, nbtpage.c, nbtxlog.c).
- **Check:** For each record type, compare the do-path and redo-path page edits; both should call the same routine. A violation is two hand-written copies of one page mutation, or a record that logs a derived result when the inputs were available and the derivation is deterministic.
- **Applies when:** A logged change is a deterministic function of a small input plus the existing page.
- **Don't apply when:** The transformation depends on state not available at redo time (catalog lookups, user-defined code that could change, randomness); then log the result.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-005: Put interchangeable implementations (storage managers, resource managers, AIO methods and targets, table and index AMs) behind a table of callbacks that is returned by a handler or indexed by an ID, validated when fetched, with optional callbacks marked and defaulted by their wrapper, and called only through the generic wrappers.

- **Rationale:** One indirect call keeps the door open for other implementations at no noticeable cost. Indexing by a small ID rather than storing pointers lets the choice live in shared memory, where function pointers are not stable across processes. A server-lifetime constant table needs no lifetime management; validating it on fetch makes a missing callback fail at load time; the wrappers hold the shared preconditions and the defaults for optional callbacks, so callers cannot skip them.
- **Evidence:**
  - `src/backend/storage/smgr/smgr.c:128` `static const f_smgr smgrsw[]` with one entry, selected by `smgr_which` (`:276`); `src/backend/storage/smgr/README:13-17` keeps the switch because removing it "would save nothing noticeable".
  - `src/backend/storage/sync/sync.c:94-96` `syncsw[]` indexed by the `SyncRequestHandler` enum; `src/backend/storage/aio/aio.c:84-86` `pgaio_method_ops_table[]` indexed by `IOMETHOD_*`; `src/backend/storage/aio/aio_target.c:25` and `src/backend/storage/aio/aio_callback.c:39` tables indexed by target and callback IDs; `src/include/storage/aio.h:174-191` explains IDs over pointers.
  - `src/include/access/xlog_internal.h:341-342`, `:370-376`: `RmgrTable[]` is indexed by `RmgrId`, and `GetRmgr` validates the ID before returning the entry; `src/backend/access/transam/rmgr.c:62-66`, `:78-82` NULL-check the optional `rm_startup`/`rm_cleanup`; `src/backend/access/transam/xlogrecovery.c:2539-2542` likewise `rm_mask`. `RmgrTable` (`rmgr.c:50`) is not `const` because custom resource managers can be registered.
  - `src/include/access/xlogreader.h:72-117`: `XLogReaderRoutine` callbacks with `XL_ROUTINE(...)` for designated initialisation, and `:192-195` a `private_data` pointer "Not used by XLogReader"; used at `src/backend/access/transam/xlog.c:1077-1081`, stock callbacks at `src/backend/access/transam/xlogutils.c:828`.
  - `src/include/access/tableam.h:310-324`: the table AM struct "must be allocated in a server-lifetime manner, typically as a static const struct", starts with a `NodeTag`, and "it's not appropriate to call the callbacks directly, use the table_* wrapper functions instead"; `src/include/access/amapi.h:229-231`: index AMs allocate theirs statically and "the core code never copies nor frees them".
  - `src/backend/access/heap/heapam_handler.c:2657-2658`, `:2723-2725`: `static const TableAmRoutine heapam_methods` returned by `heap_tableam_handler`; `src/backend/access/nbtree/nbtree.c:126-127`: function-static `static const IndexAmRoutine` in `bthandler`.
  - `src/backend/access/table/tableamapi.c:35-37`: `!IsA(routine, TableAmRoutine)` raises ERROR, then one Assert per required callback; `src/backend/access/index/amapi.c:41-56` the same for index AMs; `tableam.h:318-319` "remember to update when adding a callback".
  - `src/include/access/amapi.h:299-307`: optional fields marked `/* can be NULL */`; `src/include/access/tableam.h:612`, `:828` "Optional callback"; `tableam.h:1664-1670` `table_finish_bulk_insert` NULL-checks; `src/backend/access/index/indexam.c:522-530` (assume no-op) and `:817-819` (assume false) supply the defaults.
  - `src/include/access/tableam.h:908-934`: `table_beginscan_common` runs its checks and then dispatches; `src/backend/access/index/indexam.c:94-106`, `:223-231`: `CHECK_REL_PROCEDURE` and `RELATION_CHECKS` run before `index_insert` dispatches.
  - The table AM wrappers are `static inline` in `tableam.h`, and `src/backend/access/table/tableam.c:4`, `:13-16` holds only "routines too big to be inline functions"; the older index AM layer keeps its wrappers out of line in `indexam.c`.
  - Areas reached: B (smgr.c, sync.c, aio.c, aio_target.c, aio_callback.c), C (rmgr.c, xlog_internal.h, xlogreader.h), E (heapam_handler.c), F (nbtree.c), G (tableam.h, tableamapi.c, amapi.c, indexam.c).
- **Check:** Code that picks among implementations has one table of ops structs and calls through `table[id].op(...)` or the handler-returned pointer, inside a wrapper. Handler-returned tables are `static const`, designated-initialised and node-tagged; every required callback appears in the validator's Assert list; each optional callback is marked where declared and NULL-checked in exactly one wrapper that documents what NULL means. A violation is an `if`/`switch` on the kind at each call site, a raw function pointer stored in shared memory, or a caller outside the wrapper files dereferencing `rd_tableam->`/`rd_indam->`.
- **Applies when:** A subsystem has, or may plausibly gain, alternative implementations, or the selector must survive in shared memory.
- **Don't apply when:** There is one implementation, no realistic second one and no cross-process selector; the table is then ceremony.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-006: Write convenience variants as thin wrappers over a single general function or common internal routine that holds the logic and the shared checks.

- **Rationale:** One body holds the logic, error handling and preconditions, so the variants cannot drift apart. The same device lets recovery, which has no relcache entry, share the code path of normal operation.
- **Evidence:**
  - `src/include/storage/bufmgr.h:101-103`, `:114-118`: `BufferManagerRelation` with `BMR_REL()`/`BMR_SMGR()`, "This allows us to use the same function for both recovery and normal operation".
  - `src/backend/storage/buffer/bufmgr.c:928-938`, `:956-962`: `ReadBufferExtended` and `ReadBufferWithoutRelcache` both call `ReadBuffer_common`.
  - `src/backend/storage/aio/read_stream.c:976-984`, `:1000-1009`: `read_stream_begin_relation` and `read_stream_begin_smgr_relation` both call `read_stream_begin_impl`.
  - `src/backend/storage/smgr/bulk_write.c:87-89`, `:97-100`: `smgr_bulk_start_rel` wraps `smgr_bulk_start_smgr`, which "can be used without a relcache entry".
  - `src/include/storage/smgr.h:123-135`: `smgrread`/`smgrwrite` are inline wrappers over `smgrreadv`/`smgrwritev`; `src/include/storage/fd.h:225-245` `FileRead`/`FileWrite` wrap `FileReadV`/`FileWriteV`.
  - `src/backend/storage/file/fd.c:1092-1096`, `:1565-1569`, `:2680-2684`: `BasicOpenFile`, `PathNameOpenFile`, `OpenTransientFile` pass the default mode to their `…Perm` versions.
  - `src/backend/storage/file/buffile.c:646-667`: `BufFileRead`, `BufFileReadExact`, `BufFileReadMaybeEOF` all call `BufFileReadCommon`.
  - `src/backend/storage/aio/aio.c:162-177`: `pgaio_io_acquire` loops over `pgaio_io_acquire_nb`.
  - `src/backend/access/heap/heapam.c:2705-2708`: `simple_heap_insert` is one call to `heap_insert`.
  - `src/include/access/tableam.h:916-933`, `:942-950`: `table_beginscan_common` holds the flag Asserts and the logical-decoding guard; `table_beginscan` and the other begin variants call it.
  - `src/backend/access/index/indexam.c:278`, `:310`, `:574`: the index begin variants all call `index_beginscan_internal` (`:326`), which takes the relation refcount (`:341`).
  - `src/backend/access/common/relation.c:14-16`: subtype-specific support "should go into their respective files"; `src/backend/access/table/table.c:39-48`: `table_open` is `relation_open` plus `validate_relation_as_table`; `index_open` in `indexam.c` has the same shape.
  - Exception, stated: an operation whose preconditions differ entirely gets its own documented common function (`table_index_fetch_begin`, `tableam.h:1245-1259`).
  - Areas reached: A (bufmgr.c, read_stream.c), B (smgr.h, fd.c, buffile.c, bulk_write.c, aio.c), E (heapam.c), G (tableam.h, indexam.c, table.c, relation.c).
- **Check:** In a family of similar functions, all but one are short wrappers that call the general one; a new variant calls the existing common function rather than repeating its checks or dispatching to the callback itself. A violation is two copies of the same loop, checks or error handling differing in one parameter.
- **Applies when:** Several call shapes (single vs. vectored, default vs. explicit mode, relcache vs. storage handle, blocking vs. non-blocking) share one behaviour.
- **Don't apply when:** The variants differ in real logic, not just defaults.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-007: Extend a function with an integer flags bitmask of named bits defined next to its prototype, rather than adding more boolean parameters, keeping an older boolean signature as a macro over the flags version.

- **Rationale:** Flags keep call sites readable (`PIV_LOG_WARNING | PIV_IGNORE_CHECKSUM_FAILURE` rather than `true, false, true`) and let new options be added without changing every caller.
- **Evidence:**
  - `src/include/storage/bufpage.h:495-508`: `PAI_*` and `PIV_*` bits, and the `PageAddItem` macro mapping two booleans onto `PageAddItemExtended` flags; `src/backend/storage/page/bufpage.c:81-91` documents the flags on `PageIsVerified`.
  - `src/include/storage/bufmgr.h:122-126` `READ_BUFFERS_*` for `StartReadBuffers(..., int flags)` (`:249-253`); `:68-93` `EB_*` for `ExtendBufferedRel(..., uint32 flags)` (`:267-270`).
  - `src/include/storage/read_stream.h:21-28` `READ_STREAM_*`, taken by `read_stream_begin_relation(int flags, …)` (`:85`).
  - `src/include/access/xloginsert.h:32-41`: `REGBUF_*` bits for `XLogRegisterBuffer(…, uint8 flags)`.
  - `src/include/access/heapam.h:36-39` `HEAP_INSERT_*`, taken by `heap_insert(…, uint32 options, …)` (`src/backend/access/heap/heapam.c:2007-2008`).
  - `src/include/access/tableam.h:52` `SO_*` scan options and `:284-286` `TABLE_INSERT_*`.
  - The flags type varies (`int`, `uint32`, `uint8`); the shape does not.
  - Areas reached: A (bufpage.h, bufmgr.h, read_stream.h), C (xloginsert.h), E (heapam.h, heapam.c), G (tableam.h).
- **Check:** Look for functions with two or more adjacent `bool` option parameters added over time; check that flag bits are defined beside the function's prototype with a shared prefix.
- **Applies when:** A function accumulates independent options.
- **Don't apply when:** There is one option whose meaning is obvious at the call site.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-API-008: Let optional output pointers be NULL and test them before each write, and give the always-present result as the return value.

- **Rationale:** Callers that do not need a secondary result (a checksum-failure flag, a statistics count, per-buffer data, an origin node) pass NULL rather than declaring dummies, and the function still returns its primary answer.
- **Evidence:**
  - `src/backend/storage/page/bufpage.c:102-103`, `:117-118`: `checksum_failure_p` is tested before each write.
  - `src/backend/storage/buffer/freelist.c:327`, `:340-342`, `:351`: `StrategySyncStart` fills `complete_passes`/`num_buf_alloc` "if non-NULL pointers are passed".
  - `src/backend/storage/aio/read_stream.c:1175-1176`: `per_buffer_data` filled only if given.
  - `src/backend/storage/buffer/localbuf.c:545-549`: `io_wref` NULL means do not join the in-progress IO.
  - `src/backend/access/transam/commit_ts.c:278-284`, `:300-302`: `TransactionIdGetCommitTsData` returns found/not-found; `*ts` is required, `*nodeid` is filled "if it's not null".
  - `src/backend/access/heap/heapam.c:7916`, `:7970`, `:7998`: `'remaining', if not NULL` and both writes guarded.
  - Exception, stated: an output every caller needs is required, not optional.
  - Areas reached: A (bufpage.c, freelist.c, read_stream.c, localbuf.c), D (commit_ts.c), E (heapam.c).
- **Check:** For each pointer out-parameter documented as optional, every write is guarded by a NULL test. A violation is an unguarded write, or an optional result returned only through a pointer while the return value is unused.
- **Applies when:** Some callers do not need a secondary result.
- **Don't apply when:** The result is always needed; make it required.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-API-009: Let reusable helpers take the failure policy from the caller (an error level, a `missing_ok`/`noerror` flag or a mode bit, or a returned status and message), and release held resources before either path.

- **Rationale:** The same helper is used where an error must abort, where it must only be logged (startup, cleanup), where absence is a normal answer (probing), and in code that cannot raise errors at all; hard-coding one level forces the other callers into workarounds.
- **Evidence:**
  - `src/backend/storage/file/fd.c:780`, `:786`, `:876`: `durable_rename`/`durable_unlink` "Log errors with the caller specified severity"; `:3850` `fsync_fname_ext(…, int elevel)`; `src/include/storage/fd.h:172-173` `ReadDirExtended(…, int elevel)`.
  - `src/backend/storage/file/fd.c:1852`, `:1923`: `error_on_failure` parameters; `:3386` `missing_ok`.
  - `src/backend/storage/smgr/md.c:112-122`: `EXTENSION_FAIL` / `EXTENSION_RETURN_NULL` / `EXTENSION_CREATE` select what happens when a segment is missing.
  - `src/include/storage/aio.h:338-339`: `pgaio_result_report(…, int elevel)` lets the issuer choose.
  - `src/backend/storage/page/bufpage.c:151-152`: `PageIsVerified` reports at WARNING or LOG as the caller's `PIV_LOG_*` flag says.
  - `src/include/access/xlogreader.h:346`: `XLogReadRecord(…, char **errormsg)` returns NULL with a message and leaves reporting to the caller (the reader also runs in client programs).
  - `src/backend/access/index/amapi.c:79-80`, `:89-94`, `:105-110`: under `noerror`, release the syscache entry and return NULL, otherwise `ereport`; `:147-148` `missing_ok`.
  - `src/backend/access/common/relation.c:174`, `:186-190` and `src/backend/access/table/table.c:104-108`: `missing_ok` returns NULL and is passed through.
  - Areas reached: A (bufpage.c), B (fd.c, md.c, aio.h), C (xlogreader.h), G (amapi.c, relation.c, table.c).
- **Check:** Reusable helpers called from more than one kind of context either take `elevel`/a mode flag or return a status for the caller to report. At each early return under `noerror`/`missing_ok`, syscache entries, locks and files are released first. A violation is a shared helper that always raises a fixed-level error and is wrapped in try/catch by callers that wanted a softer outcome.
- **Applies when:** A helper is called from normal paths and from cleanup, startup, probe or error-free contexts.
- **Don't apply when:** The helper has one caller context, or no caller has a legitimate "absent" case.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-010: Return the outcome of a tuple operation that can lose a race as a named result enum, fill a caller-supplied failure-detail struct only on the failure paths, and provide a `simple_` wrapper that raises ERROR for every non-OK result.

- **Rationale:** The executor reacts to concurrent updates differently from catalog code (retry, re-check or error); an enum makes each outcome explicit, the detail struct carries what the caller needs to react, and the `simple_` wrapper serves callers that cannot cope with concurrency.
- **Evidence:**
  - `src/include/access/tableam.h:94-126`, `:169-175`: the `TM_Result` enum and the `TM_FailureData` out struct.
  - `src/include/access/tableam.h:1523-1524`: "do not call this directly unless prepared to deal with concurrent-update conditions. Use simple_table_tuple_delete instead."
  - `src/backend/access/table/tableam.c:316-347`, `:361-396`: `simple_table_tuple_delete`/`_update` switch over the result and end with `elog(ERROR, "unrecognized … status: %u", result)`.
  - `src/backend/access/heap/heapam_visibility.c:482-492`: `HeapTupleSatisfiesUpdate` returns "a more detailed result code … since UPDATE needs to know more than 'is it visible?'".
  - `src/include/access/heapam.h:135-143`: `HTSV_Result` for vacuum.
  - `src/backend/access/heap/heapam.c:2757-2760`, `:2981-2988`: `heap_delete` fills `*tmfd` only when `result != TM_Ok`; `:4739-4744` `heap_lock_tuple` states which failures fill it.
  - `src/backend/access/heap/heapam.c:3223`, `:3254` and `:4660`, `:4692`: `simple_heap_delete`/`simple_heap_update` with the same "unrecognized" default.
  - Local to the table interface and the heap (areas E and G); other areas use result enums but not the failure-struct plus `simple_` wrapper shape.
- **Check:** A new operation that can fail through concurrent activity returns an enum (not a bool), documents which outcomes fill the detail struct, and comes with a `simple_` variant whose switch ends in an "unrecognized" default. A violation is a bool hiding several cases that callers reconstruct.
- **Applies when:** Callers branch on more than two outcomes, some caused by concurrent activity that only some callers can handle.
- **Don't apply when:** The answer is yes/no, or the only failure is a bug or corruption; raise ERROR directly.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-011: Have mutators of persistent bits report whether they changed anything (or the prior state), and use that answer to decide whether to dirty, WAL-register or stamp the page.

- **Rationale:** Bits are often already in the requested state; dirtying or logging only real changes saves I/O and WAL, and the caller cannot know without asking.
- **Evidence:**
  - `src/backend/access/heap/visibilitymap.c:148-149`, `:178-186`: `visibilitymap_clear` "Returns true if any bits have been cleared" and dirties only then.
  - `src/backend/access/heap/visibilitymap.c:256`, `:295-302`: `visibilitymap_set` returns the prior bits and dirties only when they differ.
  - `src/backend/access/heap/heapam.c:2075-2079`, `:2177-2178`: "It's possible the VM bits were already clear"; the result decides whether the VM page is registered in the WAL record.
  - `src/backend/access/heap/heapam_xlog.c:59-60`, `:289-290`: redo stamps the VM page's LSN only when a bit changed.
  - Local to the heap and its visibility map (area E).
- **Check:** Set/clear functions on persistent state return a changed flag or the old value, and callers test it before dirtying or logging. A violation is unconditional dirtying or WAL registration of an idempotent change.
- **Applies when:** Writing state is expensive (I/O, logging) and the write is often a no-op.
- **Don't apply when:** The write is cheap and always needed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-012: Pass a reusable pinned buffer by pointer: `InvalidBuffer` on entry means none yet, the callee swaps it for the right page when needed, and the caller releases it at the end.

- **Rationale:** One visibility-map page covers many heap pages, so keeping the pin across calls avoids repeated pin/unpin cycles; making it in/out keeps ownership with the caller.
- **Evidence:**
  - `src/backend/access/heap/visibilitymap.c:198-218`: `visibilitymap_pin` contract; reuses the old pin if it is the right page, else releases it and reads the new one.
  - `src/backend/access/heap/visibilitymap.c:311-315`: `visibilitymap_get_status`, "The caller is responsible for releasing *vmbuf".
  - `src/backend/access/heap/pruneheap.c:255-258`: "passed by reference so the caller can reuse the pin across calls … Caller is responsible for unpinning *vmbuffer".
  - `src/backend/access/heap/hio.c:466-472`: the same in/out convention for `vmbuffer` and `vmbuffer_other`.
  - `src/backend/access/heap/heapam.c:2198-2199`: the caller releases the pin after the operation.
  - Local to the heap (area E).
- **Check:** Functions that acquire a cached resource on the caller's behalf take a pointer, accept a "none" sentinel, may swap the resource, and document that the caller frees it. A violation is a callee that silently drops the caller's resource, or one that acquires and releases its own on every call in a loop.
- **Applies when:** A cheap-to-keep, expensive-to-acquire resource is needed repeatedly across calls.
- **Don't apply when:** The resource must not outlive one call (for example a lock).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-013: Keep in-memory page and tuple transformation helpers free of locking, WAL and buffer handling, and say in their comment what the caller is responsible for.

- **Rationale:** Pure helpers can be called both from the do-path inside the caller's critical section and from redo, and can be reasoned about without concurrency context.
- **Evidence:**
  - `src/backend/access/nbtree/nbtpage.c:104-105`: `_bt_upgrademetapage` "does purely in-memory image upgrade. Caller is responsible for locking, WAL-logging etc."
  - `src/backend/access/nbtree/nbtdedup.c:997-1006`: `_bt_swap_posting` modifies a private copy and returns a new tuple; the in-place update happens later "inside the same critical section".
  - `src/backend/access/nbtree/nbtdedup.c:864`: `_bt_form_posting` builds a tuple from caller arrays, with no page access.
  - `src/include/access/heapam.h:527-530`: `heap_execute_freeze_tuple`, "Caller is responsible for ensuring that no other backend can access the storage", touches only the tuple header.
  - `src/backend/storage/page/bufpage.c:695`: "Caller had better have a full cleanup lock on page's buffer"; search: `bufpage.c` contains no `XLog`, `LockBuffer` or `MarkBufferDirty` call (0 matches), so every page-layout routine leaves locking and logging to its caller.
  - Areas reached: A (bufpage.c), E (heapam.h), F (nbtpage.c, nbtdedup.c).
- **Check:** Helpers that build tuples or page images take `Page`/tuple arguments rather than `Buffer`, and contain no `XLog*`, lock or `MarkBufferDirty` call; their comment states what the caller must hold. A violation is a helper that both transforms and logs.
- **Applies when:** The same transformation must run under different locking or logging regimes (primary vs. recovery, shared buffer vs. private copy).
- **Don't apply when:** A function exists only to perform one complete logged operation.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-014: Access B-tree pages only through nbtree's buffer wrappers, and let an access-mode argument (`BT_READ`/`BT_WRITE`) decide whether a search may modify the tree, asserting that the writer's extra context is supplied.

- **Rationale:** The wrappers add a page sanity check on every read and Valgrind client requests that make access without a lock detectable; one choke point keeps both guarantees universal. Read paths must work on hot standbys and never create pages; tying side effects to the mode keeps them read-only.
- **Evidence:**
  - `src/backend/access/nbtree/nbtpage.c:845`: "raw LockBuffer() calls are disallowed in nbtree; all buffer lock requests need to go through wrapper functions such as _bt_lockbuf()."
  - Search: `LockBuffer(`/`ConditionalLockBuffer(` calls in nbtree occur only at `nbtpage.c:1070`, `:1107`, `:1124`, `:1146`, inside the wrappers.
  - `src/backend/access/nbtree/nbtpage.c:850-859` `_bt_getbuf` and `:1008-1032` `_bt_relandgetbuf` both run `_bt_checkpage`.
  - `src/backend/access/nbtree/nbtinsert.c:328-335`: the one direct `ReadBuffer` in insertion "Simulate[s] a _bt_getbuf() call" with `_bt_conditionallockbuf` and `_bt_checkpage`; `src/backend/access/nbtree/nbtree.c:1468-1473` vacuum locks with `_bt_lockbuf` and checks non-new pages; `:1759-1763` explains why it reads all-zero pages without the check.
  - `src/backend/access/nbtree/nbtsearch.c:90-96`: `BT_WRITE` may create an empty root and finish incomplete splits; `:107-108` `Assert(access == BT_READ || heaprel != NULL)`.
  - `src/backend/access/nbtree/nbtpage.c:358`, `:880` and `src/backend/access/nbtree/nbtinsert.c:2283`: the same heaprel assertions in `_bt_getroot`, `_bt_allocbuf`, `_bt_finish_split`.
  - Local to nbtree (area F).
- **Check:** Search the module for raw buffer-manager lock calls outside the wrappers; any is a violation, as is a page read that skips `_bt_checkpage` without a comment. Functions that can allocate or restructure take a mode or required context argument and assert it. A violation is a read path that can allocate or repair.
- **Applies when:** A module adds its own invariants or debugging hooks on top of a shared resource API, and one traversal serves readers and writers.
- **Don't apply when:** The wrapper would add nothing beyond the underlying call, or read and write paths are separate functions anyway.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-015: Treat an AIO handle as consumed once its IO is started, allow only one acquired-but-undefined handle per process, and take any wait reference before starting.

- **Rationale:** Handles are reused immediately after completion and their number is fixed; a second undefined handle could exhaust the pool with nothing in flight to wait for, and a handle read after start may already belong to another IO.
- **Evidence:**
  - `src/backend/storage/aio/aio.c:107-113`: only one handle may be handed out but not yet submitted or released; `:143-146` after `pgaio_io_start_*()` the handle "is 'consumed' and may not be referenced", and wait references are taken before.
  - `src/backend/storage/aio/aio.c:198-199`: `elog(ERROR, "API violation: Only one IO can be handed out")`.
  - `src/backend/storage/aio/aio.c:368-370`: `pgaio_io_get_wref` asserts the handle is not yet submitted.
  - `src/backend/storage/aio/README.md:106-108`, `:292-298`: the same contract.
  - `src/include/storage/aio_internal.h:201-208`: `handed_out_io` enforces it.
  - Local to the AIO framework (area B).
- **Check:** After a start call, the issuing code touches only the wait reference and its return struct. A violation is reading handle fields after start, or acquiring two handles before starting either.
- **Applies when:** A fixed pool of reusable async operation slots.
- **Don't apply when:** Handles are individually allocated and reference-counted.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-016: Pass a wait-event identifier into every blocking file operation and bracket each blocking call with `pgstat_report_wait_start`/`pgstat_report_wait_end`, ending the wait on error paths too, and install an error-context callback that names the item being processed where a loop works through log records.

- **Rationale:** Every place a backend can block is visible in monitoring with its own label, down to the SLRU read or the two-phase file sync, without each caller instrumenting itself. A redo failure is diagnosed from the record named in the error context.
- **Evidence:**
  - `src/include/storage/fd.h:137-139` and following: the read/write/sync/truncate APIs take `uint32 wait_event_info`; `src/backend/storage/file/fd.c:2172-2174`, `:2352-2354` bracket `pg_preadv` and `pg_fsync`.
  - `src/backend/storage/smgr/md.c:523`, `:905`, `:1122`: md.c passes `WAIT_EVENT_DATA_FILE_EXTEND/READ/WRITE`.
  - `src/backend/storage/aio/aio_io.c:127-131`: the synchronous AIO path reports `WAIT_EVENT_DATA_FILE_READ`; `src/backend/storage/file/copydir.c:196-198` brackets a raw `read()`.
  - `src/backend/access/transam/timeline.c:136-138`, `:357-359`, `:429-434`: separate events for history read, write and sync.
  - `src/backend/access/transam/xlog.c:2459-2461`: `WAIT_EVENT_WAL_WRITE` around `pg_pwrite`; `:7344-7346` around the checkpoint delay sleep; `src/backend/access/transam/xlogarchive.c:163-182` around the restore command.
  - `src/backend/access/transam/slru.c:889-898`: wait start, and `pgstat_report_wait_end()` on the failure branch (`:892`) as well as after success; also `:1041-1054`, `:1065-1074`, `:1896-1898`.
  - `src/backend/access/transam/twophase.c:1361-1375`, `:1775-1794`, `:1800-1805`; `src/backend/access/transam/clog.c:544-553`.
  - `src/backend/access/transam/xlogrecovery.c:1897-1901`, `:2262`: `rm_redo_error_callback` adds the record being replayed to every error; `src/backend/access/transam/xlogutils.c:124-126` relies on it.
  - Areas reached: B (fd.h, fd.c, md.c, aio_io.c, copydir.c), C (timeline.c, xlog.c, xlogarchive.c, xlogrecovery.c), D (slru.c, twophase.c, clog.c).
- **Check:** Every blocking I/O wrapper has a wait-event parameter; each blocking syscall, sleep or external command sits between start and end calls, and the end runs on the error path too. Long loops over records install an error context. A violation is a bare blocking `pread`/`write`/`fsync`, or a wrapper that hard-codes one event for all callers.
- **Applies when:** A long-running multi-process server whose operators diagnose stalls from live introspection.
- **Don't apply when:** Short-lived batch tools with no monitoring surface, or operations that cannot block.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-API-017: Give every relation open/close pair an explicit `LOCKMODE`, take the lock before the relcache lookup, and treat `NoLock` as "the caller already holds a lock", asserted in assert builds.

- **Rationale:** The lock taken must match the operation; taking it before the lookup ensures the entry reflects any concurrent DDL that has committed; `NoLock` is safe only when a lock is already held, so that is checked.
- **Evidence:**
  - `src/backend/access/common/relation.c:52`: the lockmode is asserted in range.
  - `src/backend/access/common/relation.c:54-56`: the lock is taken before the relcache open.
  - `src/backend/access/common/relation.c:68-70`: `Assert(lockmode != NoLock || IsBootstrapProcessingMode() || CheckRelationLockedByMe(r, AccessShareLock, true))`.
  - `src/backend/access/common/relation.c:206-216`: `relation_close(rel, lockmode)` asserts and releases the same mode.
  - `src/backend/access/table/table.c:126-128` `table_close` and `src/backend/access/index/indexam.c:178-188` `index_close` follow the same shape.
  - Local to the relation-access interface (area G); bootstrap mode is the stated exception.
- **Check:** A new function that hands out a `Relation` locks before the lookup and asserts the `NoLock` precondition; its close takes the same lockmode. A violation is a lookup followed by a lock, or an unasserted `NoLock` path.
- **Applies when:** Adding any function that hands out a relation descriptor.
- **Don't apply when:** In bootstrap mode, which the assertion already exempts.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-018: Let the generic layer own what it acquires at begin and release it at end, so the AM's end callback frees only AM-private state.

- **Rationale:** Reference counts, registered snapshots and the generic descriptor are released in exactly one place, whichever AM is in use.
- **Evidence:**
  - `src/backend/access/index/genam.c:52-54`: the AM's endscan "does *not* call IndexScanEnd --- the higher-level index_endscan routine does that".
  - `src/backend/access/index/indexam.c:407-416`: `index_endscan` calls the AM's `amendscan`, then decrements the relation refcount (`:410`), unregisters a temporary snapshot (`:413`) and calls `IndexScanEnd` (`:416`).
  - `src/backend/access/index/genam.c:144-153`: `IndexScanEnd` frees the generic descriptor.
  - Local to the index AM interface (area G). The table AM's `scan_begin` allocates the whole descriptor itself (`src/include/access/tableam.h:933`), so there the AM frees it.
- **Check:** An AM's end callback frees nothing the generic begin allocated; doing so is a double free.
- **Applies when:** Adding an AM callback pair whose generic wrapper also acquires resources.
- **Don't apply when:** The AM allocates the whole descriptor itself.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-API-019: Make an AM-extensible descriptor a generic base struct that the AM embeds as its first member, allocating the larger struct and handing out the base pointer.

- **Rationale:** The generic layer reads the common fields through the base pointer and the AM casts back to its own type; neither layer needs the other's private fields.
- **Evidence:**
  - `src/include/access/relscan.h:29-31`: `TableScanDescData` is "the base-class for table scans, which needs to be embedded in the scans of individual AMs".
  - `src/include/access/relscan.h:97-99`: `ParallelBlockTableScanDescData` has `base` first; `:126-137` `IndexFetchTableData` is a base to be embedded.
  - `src/include/access/heapam.h:60` `HeapScanDescData` starts with `TableScanDescData rs_base`; `:122` `IndexFetchHeapData` starts with `IndexFetchTableData xs_base`.
  - `src/include/access/genam.h:72-74`: "an index AM could choose to return a larger struct of which this is just the first field".
  - Exception: where the AM state is fully opaque to the generic layer, a `void *opaque` field is used instead (`src/include/access/relscan.h:166`).
  - Local to the AM interfaces and the heap AM (areas E and G); no other area uses the embedded-base form.
- **Check:** The base struct is the first member, so the pointer cast is valid, and the generic layer touches nothing beyond the base.
- **Applies when:** The generic layer has to hold or pass an AM-specific state object.
- **Don't apply when:** The AM state is fully opaque to the generic layer; use an opaque pointer.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGSTORE-API-020: Pass a caller-owned opaque pointer down through a generic routine only so that a client callback can word the error detail if the routine fails.

- **Rationale:** `slru.c` cannot know what a page number means to a client. Callers pass `&xid` or a small context struct, and the client's callback turns it into a useful detail; the engine stays generic and the message still says something.
- **Evidence:**
  - `src/include/access/slru.h:168-176`: the `errdetail_for_io_error(const void *opaque_data)` callback contract.
  - `src/backend/access/transam/slru.c:540-542`: `opaque_data` "is only used for error reporting"; `:1112` passed to the callback inside `ereport`.
  - `src/backend/access/transam/clog.c:822`, `:1056-1058`; `src/backend/access/transam/subtrans.c:255`, `:443-445`: clients register the callback and cast the context back to a transaction ID.
  - `src/backend/access/transam/multixact.c:332`, `:1804`: a small context struct type for the member callback.
  - Local to the SLRU engine and its clients (area D).
- **Check:** Generic routines that report errors for many clients take an opaque context and a client formatting callback and never interpret the context. A violation is a generic error message with no client context, or a generic layer that casts the context to a client type.
- **Applies when:** A shared engine can fail on behalf of clients whose identifiers it cannot interpret.
- **Don't apply when:** The engine has one client or already holds all the context it needs.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## ERR: Error handling

### PGSTORE-ERR-001: Report can't-happen internal failures with a bare `elog(ERROR)` naming the bad value, followed by a "keep compiler quiet" return where the function needs one, and report failures a user or bad data can cause with `ereport` carrying an `errcode`.

- **Rationale:** `elog` messages are untranslated and carry the internal-error SQLSTATE, so they mark
  programming errors and show the offending value for the developer; `ereport` gives clients a
  stable SQLSTATE (`ERRCODE_DATA_CORRUPTED`, `ERRCODE_INSUFFICIENT_RESOURCES`, `ERRCODE_WRONG_OBJECT_TYPE`)
  and a translatable message. The dummy return after an `elog(ERROR)` satisfies the compiler, which
  does not know `elog(ERROR)` never returns at that level.
- **Evidence:**
  - `src/backend/storage/buffer/buf_table.c:165-166`: `/* shouldn't happen */ elog(ERROR, "shared buffer hash table corrupted")`.
  - `src/backend/storage/buffer/freelist.c:494-497`: `elog(ERROR, "unrecognized buffer access strategy: %d", ...)` then `return NULL; /* keep compiler quiet */`.
  - `src/backend/storage/buffer/localbuf.c:272-274`: `ereport` with `ERRCODE_INSUFFICIENT_RESOURCES` for "no empty local buffer available"; `:767-769` `ERRCODE_INVALID_TRANSACTION_STATE`.
  - `src/backend/storage/page/bufpage.c:730-733`: `ERRCODE_DATA_CORRUPTED` for corrupted page pointers.
  - `src/backend/storage/aio/read_stream.c:785-787`: `ERRCODE_FEATURE_NOT_SUPPORTED` for other sessions' temp tables.
  - `src/backend/access/heap/hio.c:359-362`: `elog(ERROR, "page %u of relation \"%s\" should be empty but is not", ...)`; `:534-537` `ereport` with `ERRCODE_PROGRAM_LIMIT_EXCEEDED` for "row is too big".
  - `src/backend/access/heap/visibilitymap.c:170-171`: `elog(ERROR, "wrong buffer passed to visibilitymap_clear")`.
  - `src/backend/access/heap/heapam.c:3253-3254`: `elog(ERROR, "unrecognized heap_delete status: %u", result)`; `:2239-2242` `ereport` with `ERRCODE_INVALID_TRANSACTION_STATE`.
  - `src/backend/access/common/heaptuple.c:1102-1106`: `ereport` with `ERRCODE_TOO_MANY_COLUMNS`.
  - `src/backend/access/nbtree/nbtsearch.c:318-319`: `elog(ERROR, "fell off the end of index \"%s\"", ...)`; `:1502-1505` `/* can't get here, but keep compiler quiet */ elog(ERROR, ...); return false;`; `:2239-2240` `elog(ERROR, "invalid scan direction: %d", ...); start = 0; /* keep compiler quiet */`.
  - `src/backend/access/nbtree/nbtpage.c:2516-2517`: `elog(ERROR, "target page changed status unexpectedly in block %u of index \"%s\"", ...)`.
  - `src/backend/access/table/tableam.c:346-347`: `elog(ERROR, "unrecognized table_tuple_delete status: %u", ...)`; `:278-284` `ereport` with `ERRCODE_INVALID_PARAMETER_VALUE` for a user-supplied TID.
  - `src/backend/access/index/amvalidate.c:213-214`: `/* shouldn't happen */ elog(ERROR, "cache lookup failed for operator %u", ...)`.
  - `src/backend/access/index/indexam.c:923-925`: `elog(ERROR, "missing support function ...")`; `:202-205` `ereport` with `ERRCODE_WRONG_OBJECT_TYPE`.
  - `src/backend/access/table/table.c:148-152`: `ereport` with `ERRCODE_WRONG_OBJECT_TYPE`.
  - Exception: `src/backend/storage/buffer/bufmgr.c:2967-2970` is an `ereport(ERROR)` with no errcode ("unexpected data beyond EOF").
  - Areas reached: A buffers and pages, E heap, F B-tree, G interfaces.
- **Check:** every `ereport` carries `errcode(...)`; every `elog(ERROR, ...)` reports a state only a
  bug or memory corruption could cause and includes the offending value or object; a value-returning
  function whose last branch is an `elog(ERROR)` follows it with a dummy return or assignment. A
  violation is an `elog` that SQL input can reach, an `ereport` without an errcode, or a silent
  fall-through on an impossible value.
- **Applies when:** the error layer distinguishes coded user-facing errors from internal ones.
- **Don't apply when:** there is a single error channel with no codes; stored-data corruption has its
  own form (PGSTORE-ERR-014); test modules' own sanity checks use `elog` throughout.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-ERR-002: Do everything that can fail before `START_CRIT_SECTION()`, and inside the critical section only change the pages, `MarkBufferDirty`, insert the WAL record (or take a fake LSN), `PageSetLSN`, and update the shared state the record describes, in that order.

- **Rationale:** inside a critical section every ERROR becomes a PANIC, because a shared buffer that
  holds an unlogged change must never reach disk; so allocation, size checks, lookups and lock waits
  go first, and the page, its log record and any shared state the record describes change as one
  unit. Dirtying before `XLogInsert` lets the insert take full-page images correctly, and a fake LSN
  on unlogged relations keeps LSN-based change detection working.
- **Evidence:**
  - `src/backend/access/transam/README:437-469`: the seven-step schema; step 2 "Any error during the next three steps must cause a PANIC ... check conditions such as whether there's enough free space on the page before you start the critical section"; step 4 dirty before insert.
  - `src/backend/access/transam/README:550-553`: `XLogEnsureRecordSpace()` "must be called ... outside a critical section".
  - `src/backend/access/transam/xloginsert.c:183-189`: `Assert(CritSectionCount == 0)` because "allocating memory inside a critical section can fail".
  - `src/backend/access/transam/xloginsert.c:1379-1391`: `log_newpage_range` does dirty, register, insert, `PageSetLSN` inside one start/end pair.
  - `src/backend/access/transam/generic_xlog.c:347-410`: the same bracket around apply, register, insert, set LSN.
  - `src/backend/access/transam/xact.c:1474`, `:1593`: one critical section from the commit record through the clog update; `:1861`, `:1905` the same for abort.
  - `src/backend/access/transam/multixact.c:1131-1138`: critical section opened in `GetNewMultiXactId` "until caller has written the data into the just-reserved SLRU space", closed by the caller at `:810`.
  - `src/backend/access/transam/twophase.c:1176-1184`: size limit checked "now, rather than fail" later; the critical section starts at `:1205`.
  - `src/backend/access/heap/heapam.c:2060-2068`: VM buffer locked before "NO EREPORT(ERROR) from here till changes are logged"; `:2100` `MarkBufferDirty`, `:2180-2185` `XLogInsert`, `PageSetLSN`, `:2188` `END_CRIT_SECTION`.
  - `src/backend/access/heap/heapam.c:3011-3016`: replica identity tuple computed "before entering the critical section so we don't PANIC upon a memory allocation failure"; `:5331-5338` new xmax computed before touching the tuple "if multixact.c elogs".
  - `src/backend/access/heap/pruneheap.c:833-837`: freeze plans validated "before entering the critical section"; critical section `:1287`-`:1372`, with `MarkBufferDirty` at `:1352`.
  - `src/backend/access/nbtree/nbtinsert.c:1948-1952`: "NO EREPORT(ERROR) till right sibling is updated" before `START_CRIT_SECTION()`; `:1302-1306` change, then `MarkBufferDirty`; `:1409-1421` `XLogInsert` or else `XLogGetFakeLSN`, `PageSetLSN` on every changed page, `END_CRIT_SECTION`, then buffers released.
  - `src/backend/access/nbtree/nbtpage.c:1198-1204`: posting-list updates (which allocate) generated before "No ereport(ERROR) until changes are logged"; `:2279` "Must mark buffers dirty before XLogInsert".
  - `src/backend/access/nbtree/nbtdedup.c:120`: deduplication builds a temporary page copy and restores it only inside the critical section (`:241-244`).
  - Search: `access/nbtree/` has 10 `START_CRIT_SECTION` sites and 10 `XLogGetFakeLSN` calls, one per section; `access/heap/` has 14 critical sections.
  - Exception: `src/backend/access/transam/xlog.c:7293-7301` leaves the checkpoint's critical section while flushing buffers, because that I/O "could fail ... but there is no reason to force a system panic"; `src/backend/access/heap/visibilitymap.c:475-504` truncates the VM page in a critical section and writes a full-page image only when checksums need it, since the truncation itself is logged at a higher level.
  - Areas reached: C WAL, D transactions, E heap, F B-tree.
- **Check:** between each `START_CRIT_SECTION` and `END_CRIT_SECTION` look for allocation, catalog
  access, buffer reads, size checks or anything else that can `ereport(ERROR)`; check that every
  registered buffer is dirtied before `XLogInsert` and gets `PageSetLSN` before the section ends, and
  that the not-WAL branch takes a fake LSN. A violation is fallible work inside the section, a page
  change or shared-state update outside it, or a buffer released before the section ends. Long I/O
  inside a critical section needs a comment saying why PANIC is right.
- **Applies when:** in-memory state that will be persisted is changed before its log record exists.
- **Don't apply when:** the change is made in private memory and published only after logging, or the
  action fails often for ordinary reasons (file creation; `src/backend/access/transam/README` describes
  a separate design for that).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-003: Before entering a state other backends wait on (spinlock held, `BM_IO_IN_PROGRESS` set, buffer pinned), do every step that can fail, allocate or block, splitting the work into a reserve step and a commit step that cannot fail.

- **Rationale:** an error while a spinlock is held cannot be cleaned up, and blocking after setting
  I/O-in-progress makes other backends stall; reserving the refcount entry, resource-owner slot and
  AIO handle first means the step taken in the waited-on state cannot fail or wait.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:257-261`: reserve with `ReservePrivateRefCountEntry()`, fill with `NewPrivateRefCountEntry()`; "That split lets us avoid doing memory allocations ... called with a spinlock held".
  - `src/backend/storage/buffer/bufmgr.c:2011-2032`: the AIO handle is acquired before `StartBufferIO()` "as pgaio_io_acquire() might block, which we don't want after setting IO_IN_PROGRESS".
  - `src/backend/storage/buffer/bufmgr.c:2105-2108`: "As little code as possible should be added" between `StartBufferIO()` and `smgrstartreadv()`.
  - `src/backend/storage/buffer/bufmgr.c:2557-2562`: refcount entry and resource-owner slot reserved before pinning a victim buffer; `:3288-3289` `PinBuffer` requires both already done.
  - `src/backend/storage/buffer/localbuf.c:135`, `:231`, `:419`: `ResourceOwnerEnlarge` before a local pin; `:826` the pin routine states it "must have been done already".
  - `src/backend/storage/aio/aio.c:118-121`: a handle acquired before an I/O started in a critical section is released with `pgaio_io_release()` if unused.
  - Local: the pattern is the buffer manager's; the AIO note supports it from area B but no third area does.
- **Check:** for each spinlock section or I/O-in-progress window, check that nothing inside allocates,
  takes an LWLock, waits, or can `ereport(ERROR)`, and that reservations precede acquisition. A
  violation is a resource-owner enlarge or handle acquire after the waited-on state is entered.
- **Applies when:** concurrent code holds low-level states that error recovery cannot release or that
  make other workers wait.
- **Don't apply when:** all locks are released automatically on error and waits are cheap.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-004: Choose the error level by what can still be trusted: PANIC inside a critical section, in replay, or when shared state or the log cannot be trusted; FATAL when startup input is unusable; ERROR otherwise; and code that may run inside a critical section signals ordinary refusals by return value and says so in its header.

- **Rationale:** the level is a recovery decision. An ERROR inside a critical section or in redo would
  leave shared state half-changed, so only stopping the server and replaying is safe; a corrupt
  history file means this process cannot start; anything else can be rolled back. Functions callable
  inside critical sections must not throw for expected conditions such as "page is full", or every
  full page would become a PANIC.
- **Evidence:**
  - `src/backend/storage/page/bufpage.c:193`: `PageAddItemExtended` header "!!! EREPORT(ERROR) IS DISALLOWED HERE !!!"; `:213-220` corrupt page pointers raise `PANIC`; `:236-239`, `:293-303` refusals are `WARNING` plus `InvalidOffsetNumber`; `:321-322` no room returns `InvalidOffsetNumber`; `:1403-1404` `PageIndexTupleOverwrite` returns false on insufficient space, "Other errors represent data-corruption problems".
  - `src/backend/storage/buffer/bufmgr.c:2003-2008`: checksum-failure stats prepared early so they can be reported "even in a critical section".
  - `src/backend/access/heap/hio.c:30`: "!!! EREPORT(ERROR) IS DISALLOWED HERE !!! Must PANIC on failure!!!", and `:65-66` `elog(PANIC, "failed to add tuple to page")`; `:499-500` the caller's header: "ereport(ERROR) is allowed here, so this routine *must* be called before any (unlogged) changes".
  - `src/backend/access/heap/heapam_xlog.c:362-366`: `elog(PANIC, "offnum out of range")`, `"invalid lp"` in redo. Search: `elog(PANIC` appears 22 times in `heapam_xlog.c` and twice in `hio.c`, nowhere else in `access/heap/`.
  - `src/backend/access/nbtree/nbtinsert.c:1302-1304`: `PageAddItem` failure inside the critical section is `elog(PANIC)`; `:1725-1728` the same failure on the temporary left page, before the critical section, is only `elog(ERROR)`.
  - `src/backend/access/transam/xlog.c:2475-2478`: WAL write failure is `PANIC`; `:1405-1408` reserved and written WAL space disagreeing is `PANIC`.
  - `src/backend/access/transam/xlogutils.c:380-381`, `:390-393`: a bogus block ID or WILL_INIT mismatch in redo is `PANIC`.
  - `src/backend/access/transam/timeline.c:163-175`, `:193-196`: bad history-file content is `FATAL`; `src/backend/access/transam/xlogrecovery.c:1685-1687`, `:1824-1825` likewise for unusable recovery input.
  - `src/backend/access/transam/slru.c:966-974`: `XLogFlush` wrapped in a critical section so its failure PANICs, "elog(ERROR) is not acceptable here".
  - Areas reached: A buffers and pages, C WAL, D transactions, E heap, F B-tree.
- **Check:** for each error report ask whether the process could continue safely: PANIC must mean
  shared state or the log is suspect, FATAL that this process cannot go on. Functions reachable inside
  a critical section return a failure value for expected conditions and say in their header whether
  ERROR is allowed. A violation is an ERROR raised inside a critical section or redo, or a PANIC for a
  per-request problem.
- **Applies when:** a system has several failure scopes (request, process, whole server).
- **Don't apply when:** every failure ends the program anyway.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-005: Report a failed fsync, writeback flush or data-file close at `data_sync_elevel(level)`, which is PANIC unless `data_sync_retry` is set, or at PANIC outright for WAL.

- **Rationale:** after a failed fsync the kernel may have dropped the dirty data and a retry can
  falsely succeed; the only safe copy left may be the WAL, so the server must crash and replay rather
  than carry on to the next checkpoint.
- **Evidence:**
  - `src/backend/storage/file/fd.c:3971-3992`: definition and rationale; "Any code that reports a failure from fsync() or related functions should filter the error level with this function".
  - `src/backend/storage/smgr/md.c:1478`, `:1538`: fsync failures in `mdimmedsync` and `register_dirty_segment`.
  - `src/backend/storage/sync/sync.c:444-448`: checkpoint fsync failure (md.c's sync hook).
  - `src/backend/storage/file/fd.c:580`, `:654`: failed `sync_file_range`/`msync` writeback at `data_sync_elevel(WARNING)`; `:762` `fsync_fname`; `:1294`, `:1991` failed close of a non-temporary file at `data_sync_elevel(LOG)`, plain `LOG` for temp files.
  - `src/backend/access/transam/timeline.c:430-431`, `:504-505`, `src/backend/access/transam/xlog.c:3572-3573`: history-file and WAL-copy fsyncs use `data_sync_elevel(ERROR)`.
  - `src/backend/access/transam/xlog.c:4394-4395`, `:5276-5277`, `:8894-8904`, `:8981-8983`: fsyncs of live WAL files are `PANIC` directly.
  - `src/backend/access/transam/slru.c:1147-1148`: SLRU fsync failure reported at `data_sync_elevel(ERROR)`.
  - Exceptions: `src/backend/access/transam/xlog.c:3370-3377` (a new WAL segment still under its temporary name) and `src/backend/access/transam/twophase.c:1801-1804` (a recreated two-phase file) report fsync failure at plain `ERROR`.
  - Areas reached: B files and smgr, C WAL, D transactions.
- **Check:** find every report of an fsync, fdatasync, writeback or close failure on durable data; its
  level must go through `data_sync_elevel` or be PANIC. A violation is a hard-coded `ERROR` or
  `WARNING` there; temporary files are exempt.
- **Applies when:** durable data relies on the OS page cache plus fsync, with a log to replay.
- **Don't apply when:** I/O is direct only, or the data is not durable (temporary files).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-006: Register every pin, in-progress I/O, open file, AIO handle and counted reference with the current resource owner as it is taken, reserving the owner's slot before acquiring; back this with an end-of-transaction sweep that warns about anything left and releases it.

- **Rationale:** errors unwind with `longjmp`, so no local cleanup runs; the resource owner is the one
  place that releases resources on error. Reserving the slot first makes registration infallible, so
  an error between acquiring and remembering cannot leak. The end-of-transaction sweep catches code
  that bypassed the owner, as a debugging cross-check.
- **Evidence:**
  - `src/include/storage/buf_internals.h:524-548`: resource-owner descriptors and `ResourceOwnerRemember/ForgetBuffer` and `...BufferIO` wrappers.
  - `src/backend/storage/buffer/bufmgr.c:287-303`: `buffer_io_resowner_desc` and `buffer_resowner_desc`; `:7364-7365` `ResourceOwnerRememberBufferIO` when I/O starts.
  - `src/backend/storage/buffer/bufmgr.c:4217-4221`: `AtEOXact_Buffers` "is just a debugging cross-check that no pins remain"; `:4292-4294` `CheckForBufferLeaks` compiled under `USE_ASSERT_CHECKING`.
  - `src/backend/storage/buffer/localbuf.c:857-859`: `ResourceOwnerRememberBuffer` on a local pin; `:990-996` the local leak check.
  - `src/backend/storage/file/fd.c:1721-1726`: `ResourceOwnerEnlarge` before opening a temp file; `:1532-1546` `RegisterTemporaryFile` requires that and also flags the file `FD_CLOSE_AT_EOXACT` as a "Backup mechanism"; `:1858`, `:1898` the same in the other open paths.
  - `src/backend/storage/file/fd.c:3281-3297`: `CleanupTempFiles` warns "temporary file %s not closed at end-of-transaction" and closes it, and warns about allocated descriptors left at commit.
  - `src/backend/storage/aio/aio.c:219-220`, `:408-416`: AIO handles registered with the resource owner; `:289-302` releasing a handle warns "leaked AIO handle" / "AIO handle was not submitted" unless on error; `:1213-1217` `AtEOXact_Aio` warns about an open batch.
  - `src/backend/access/common/tupdesc.c:802-808`: `IncrTupleDescRefCount` calls `ResourceOwnerEnlarge` before the increment and remembers it after.
  - Areas reached: A buffers and pages, B files and AIO, G interfaces.
- **Check:** every acquire of a pin, I/O slot, file, handle or counted reference is preceded by the
  reserve call and followed by the remember call, and release forgets it; each subsystem with
  per-transaction resources has an end-of-transaction sweep. A violation is acquiring then enlarging,
  a release path that skips the owner, or a sweep that is the only cleanup.
- **Applies when:** errors bypass normal returns (longjmp, exceptions) and resources outlive one call.
- **Don't apply when:** scoped destructors already release every resource on unwind.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-007: Low-level layers (file primitives, WAL record parsing, SLRU I/O) return failure with errno or a recorded cause, and the caller restores shared state, releases its locks and then raises the error at the level it chooses.

- **Rationale:** only the caller knows the right message and level: the same invalid WAL record is the
  normal end of WAL in crash recovery and a hard error elsewhere. An `ereport(ERROR)` from inside an
  SLRU read or write would longjmp out with the slot marked in progress and its lock held; deferring
  the report until state is consistent keeps the shared cache usable.
- **Evidence:**
  - `src/backend/storage/file/fd.c:2253-2259`: the one throw in `FileWriteV` is flagged "really a modularity violation ... we should set errno and return -1".
  - `src/backend/storage/file/fd.c:2359-2363`: `FileZero` "Returns 0 on success, -1 otherwise ... errno is set".
  - `src/backend/storage/smgr/md.c:1898-1902`: md's sync callback returns "-1 on failure, with errno set"; `src/backend/storage/sync/sync.c:416-448` the caller tests it and raises.
  - `src/backend/storage/smgr/md.c:523-537`: md.c tests `FileWrite`'s return and raises with `%m`.
  - `src/backend/access/transam/xlogreader.c:72-84`: `report_invalid_record` formats into `state->errormsg_buf` and sets `errormsg_deferred`; `:1997-2004` `DecodeXLogRecord` returns false pointing at that buffer.
  - `src/backend/access/transam/xlogutils.c:403-406`, `src/backend/access/transam/xlogrecovery.c:2530-2533`: callers turn the buffered message into `ereport(ERROR, ...)`; `src/backend/access/transam/xlogrecovery.c:4058-4069` lowers repeated complaints about the same LSN to DEBUG1.
  - `src/backend/access/transam/slru.c:166-178`: `SlruErrorCause` and the `slru_errcause`/`slru_errno` statics; `:842-847` "we cannot just ereport(ERROR) since caller has put state in shared memory that must be undone".
  - `src/backend/access/transam/slru.c:621-627`, `:756-766`: slot state restored and lock released, then "Now it's okay to ereport if we failed"; `:1092-1094` `SlruReportIOError` is called "after cleaning up shared-memory state".
  - Exception: fd.c throws out-of-memory and the temp-file-limit error itself (`fd.c:2253-2259`).
  - Areas reached: B files and smgr, C WAL, D transactions.
- **Check:** file primitives, record decoders and SLRU physical I/O contain no error raising (other than
  out of memory); they return a status and leave errno or a message in caller-visible state, and the
  caller cleans up before reporting. A violation is a primitive or parser that raises on bad input or
  I/O failure, or a caller that ignores the return value.
- **Applies when:** a primitive serves many callers, or errors unwind non-locally past shared state
  that must not be left in progress.
- **Don't apply when:** every caller treats the failure the same way and unwinding already restores
  state.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-008: Save errno before any call that sits between a failing system call and its report, restore it just before reporting or returning, and default it to ENOSPC when a short write left it zero.

- **Rationale:** `%m` and callers that test errno must see the original failure, not the result of a
  close, unlink or free done on the way out; a write that returns short without setting errno almost
  always means the disk is full, and ENOSPC turns that into a usable message.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:251-263`: "be sure to report the error reported by create, not open".
  - `src/backend/storage/smgr/md.c:396-398`, `:423-425`: errno saved around `register_forget_request`/`register_unlink_segment`; `:1937-1947` around `FileClose`.
  - `src/backend/storage/file/fd.c:1615-1620`: around `FreeVfd` and `free`; `:817-820`, `:3898-3900` around `CloseTransientFile`; `:1224` `ReleaseExternalFD` "is guaranteed not to change errno, so it can be used in failure paths"; `:2295` short writes set ENOSPC for callers that report `%m`.
  - `src/backend/access/transam/timeline.c:370-381`: errno saved, temporary unlinked, `errno = save_errno ? save_errno : ENOSPC`; same at `:421`, `:495`; `src/backend/access/transam/xlog.c:3337`, `:3562`, `:3372-3374`.
  - `src/backend/access/transam/slru.c:1046-1049`: ENOSPC default then errno stashed before `CloseTransientFile`; `:1897-1903` errno saved around `CloseTransientFile` after `pg_fsync`.
  - Areas reached: B files and smgr, C WAL, D transactions.
- **Check:** between a failing call and the `%m` report or errno-returning `return`, any other library
  call is wrapped in `save_errno = errno; ...; errno = save_errno;`, and a short write with errno 0
  sets ENOSPC. A violation is a close, unlink or free between the failure and the report with no save.
- **Applies when:** C code reports errors through errno.
- **Don't apply when:** the error value is captured into a variable immediately and errno is not read
  again.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGSTORE-ERR-009: Raise file-access errors with `errcode_for_file_access()` and a message of the form `could not <verb> <object> "%s": %m` naming the path.

- **Rationale:** the SQLSTATE is derived from errno the same way everywhere, and the uniform message
  shape serves translators and log searches.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:261-263`: `could not create file "%s": %m`.
  - `src/backend/storage/file/fd.c:3881-3883`: `could not open file "%s": %m`.
  - `src/backend/storage/file/copydir.c:166-168`, `:200-202`: `could not open file`, `could not read file`.
  - `src/backend/storage/sync/sync.c:445-448`: `could not fsync file "%s": %m`.
  - `src/backend/access/transam/xlog.c:2475-2478`: `could not write to log file "%s" at offset %u, length %zu: %m`.
  - `src/backend/access/transam/slru.c:1148-1151`: `could not fsync file "%s": %m`.
  - Search: `errcode_for_file_access` appears 79 times in area B (fd.c 33, md.c 20, copydir.c 13, buffile.c 8, sync.c 3, reinit.c 2), 71 in area C (xlog.c 35, timeline.c 15, xlogrecovery.c 9, xlogarchive.c 9, xlogutils.c 3) and 22 in area D (twophase.c 16, slru.c 6). Of the messages following it in those files, 164 begin "could not"; the others are two "cannot create temporary (sub)directory" (`fd.c:1666`, `:1673`) and two that are not file failures (`twophase.c:1457`, `xlogrecovery.c:1006`).
  - Exception: internal can't-happen conditions in the same files use `elog` instead (`md.c:886` "read crosses segment boundary").
  - Areas reached: B files and smgr, C WAL, D transactions.
- **Check:** each file I/O error report has the errcode helper and the fixed message shape with the
  path quoted. A violation is a free-form message, a missing path, or a hard-coded SQLSTATE for a file
  failure.
- **Applies when:** errors are shown to users or collected in logs from many call sites.
- **Don't apply when:** the failure is an internal "can't happen" condition.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-ERR-010: Cleanup that runs after the commit or abort decision, or that removes files no longer needed on a best-effort basis, reports failure as WARNING or LOG and carries on, never ERROR.

- **Rationale:** after the decision it is too late to roll back, and an ERROR would abort the cleanup
  halfway and leave more debris; best-effort removal can simply be retried later.
- **Evidence:**
  - `src/backend/storage/smgr/smgr.c:80-84`: `smgr_unlink` "should use elog(WARNING), rather than erroring out, because we normally unlink relations during post-commit/abort cleanup"; `:590-593` restates it.
  - `src/backend/storage/smgr/md.c:334-335`: "any failure should be reported as WARNING not ERROR"; `:410-412`, `:469-471` `mdunlink` reports at WARNING.
  - `src/backend/storage/file/fd.c:3321-3323`: temp-file removal "report[s] syscall failures with ereport(LOG) and keep[s] going"; `:2034-2037` a failed temp-file unlink at close is `LOG`.
  - `src/backend/access/transam/xact.c:2450-2452`: "This is all post-commit cleanup ... it's too late to abort the transaction. This should be just noncritical resource releasing."
  - `src/backend/access/transam/twophase.c:1685-1686`, `:1735-1739`: after `COMMIT/ROLLBACK PREPARED` the state file is removed and a failure is a `WARNING`.
  - `src/backend/access/transam/xlog.c:4131-4136`: removing an old WAL segment uses `durable_unlink(path, LOG)` and on failure just returns.
  - Areas reached: B files and smgr, C WAL, D transactions.
- **Check:** find post-commit/abort and best-effort removal paths; their failure reports must be
  WARNING or LOG and the loop must go on. A violation is an ERROR raised from an unlink or release in
  such a path.
- **Applies when:** code runs after an irrevocable decision, or does cleanup that can be retried.
- **Don't apply when:** the operation is still part of the transaction and can fail it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-011: Asynchronous I/O completion never raises: it encodes the failure compactly in the result, logs it to the server log at once, and the issuer raises it later through a report callback.

- **Rationale:** completion callbacks run in a critical section and possibly in another backend; they
  cannot throw or allocate, and the waiting backend must not receive someone else's error. A compact
  encoding avoids preallocating error data for many concurrent failures.
- **Evidence:**
  - `src/backend/storage/aio/README.md:378-407`: "AIO Results" and "AIO Errors": completion cannot make the query ERROR out; errors are encoded compactly instead of as `ErrorData`.
  - `src/include/storage/aio.h:235-237`: `complete_shared` "is called in a critical section. Errors can be signalled by the callback's return value".
  - `src/backend/storage/smgr/md.c:1995-2015`: `md_readv_complete` stores errno in `error_data` and calls `pgaio_result_report(..., LOG_SERVER_ONLY)`; `:2049-2057` `md_readv_report` documents the encoding it decodes.
  - `src/backend/storage/aio/aio_callback.c:172-186`: `pgaio_result_report` dispatches to the report callback.
  - `src/backend/storage/buffer/bufmgr.c:8686-8697`: buffer read completion encodes invalid or checksum-failed pages and logs at `LOG_SERVER_ONLY`; `:1733-1735` the issuer raises the stored result at `ERROR` or `WARNING`.
  - Local: the AIO framework (B) and its buffer-manager client (A); no third area has asynchronous completion.
- **Check:** completion callbacks return a status struct and never call a throwing error path; the
  issuer checks the returned status and calls the report function. A violation is `ereport(ERROR)`
  inside a completion callback.
- **Applies when:** asynchronous completions can run in a different context from the issuer.
- **Don't apply when:** completion always runs on the issuing thread at a safe point.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-012: Create a persistent file atomically: write it under a temporary name, fsync it, close it, then rename it into place with `durable_rename`, removing the temporary on a failed write.

- **Rationale:** a reader, or recovery after a crash, must never find a half-written history file, WAL
  segment or state file under its final name; `durable_rename` fsyncs the file and directory so either
  the old or the new file survives a crash.
- **Evidence:**
  - `src/backend/storage/file/fd.c:770-786`: `durable_rename` fsyncs old and target before the rename and the target and directory after, so "no mixed state or truncated files are possible".
  - `src/backend/access/transam/timeline.c:321-330`, `:412-446`: temp name `xlogtemp.<pid>`, write, `pg_fsync`, close, `durable_rename`; `:376` the temporary is unlinked on a failed write.
  - `src/backend/access/transam/timeline.c:473-520`: the same in `writeTimeLineHistoryFile`.
  - `src/backend/access/transam/xlog.c:3290`, `:3558-3577`, `:3661`: WAL segment creation uses the same temp name, unlink on failure, fsync and `durable_rename`.
  - `src/backend/access/transam/xlogarchive.c:405`: a restored file is moved into place with `durable_rename`.
  - `src/backend/access/transam/twophase.c:1762-1763`, `:1801`, `:1806-1817`: two-phase state file written to `<path>.tmp`, fsynced, closed and renamed; it uses plain `rename()` because "CheckPointTwoPhase() fsyncs the parent directory".
  - Areas reached: B files (the `durable_rename` primitive), C WAL, D transactions.
- **Check:** every new persistent file is written under a temporary name and renamed only after fsync
  and close; error paths remove the temporary. A violation is opening the final path for writing, or
  renaming before fsync.
- **Applies when:** files are read by other processes or after a crash.
- **Don't apply when:** the file is scratch data discarded on restart.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-013: Defer a replay anomaly that later records may explain, and give the verdict at a fixed point: warn about every remaining case, then fail once.

- **Rationale:** a WAL reference to a missing page is normal if a later record drops or truncates the
  relation; failing at once would reject valid WAL, never failing would hide corruption.
- **Evidence:**
  - `src/backend/access/transam/xlogutils.c:55-64`: why invalid-page references are remembered and complained about later rather than ignored.
  - `src/backend/access/transam/xlogutils.c:108-121`: once consistency is reached the same event PANICs at once.
  - `src/backend/access/transam/xlogutils.c:245-258`: "emit WARNING messages for all remaining entries and only PANIC after we've dumped all the available info".
  - `src/backend/access/transam/xlogrecovery.c:2214-2221`: the check runs when the consistency point is reached.
  - Local: one mechanism in WAL recovery.
- **Check:** suspicious but explainable events are recorded and cleared by the events that explain
  them; one function reports all leftovers and then fails. A violation is an immediate hard failure on
  such an event before the fixed point, or a leftover that is never checked.
- **Applies when:** the validity of an event depends on what comes later in a stream.
- **Don't apply when:** each event can be judged on its own.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-014: Report detected corruption of stored data with a corruption errcode naming the relation and block (and item where there is one); repair a derived summary after a WARNING, and in maintenance skip the damaged unit at LOG with `Assert(false)` rather than abort the pass.

- **Rationale:** a distinct SQLSTATE lets users and tools recognise corruption, and block numbers make
  the report actionable; `errmsg_internal` keeps developer-level wording out of translation. A
  derived structure such as the visibility map is safe to clear, so continuing after a warning loses
  nothing; aborting VACUUM over one bad page would stop all cleanup of the index, so the release build
  presses on while debug builds stop.
- **Evidence:**
  - `src/backend/storage/page/bufpage.c:730-733`: `ERRCODE_DATA_CORRUPTED` for corrupted page pointers (14 `ERRCODE_DATA_CORRUPTED` sites in `bufpage.c`).
  - `src/backend/storage/buffer/bufmgr.c:8872-8875`: zeroed or checksum-failed pages reported with `ERRCODE_DATA_CORRUPTED`, naming the block range and relation.
  - `src/backend/storage/smgr/md.c:966-970`: a short read of existing blocks is `ERRCODE_DATA_CORRUPTED` naming blocks and file.
  - `src/backend/access/heap/heapam_handler.c:348-353`: `ereport(ERROR, ERRCODE_DATA_CORRUPTED, errmsg_internal(...))` naming xmin, block, offset and table.
  - `src/backend/access/heap/pruneheap.c:895-901`: WARNING with `ERRCODE_DATA_CORRUPTED` and `errcontext("relation \"%s\", page %u, tuple %u")`, then `:952-968` clears `PD_ALL_VISIBLE` and the VM bits.
  - `src/backend/access/heap/pruneheap.c:719-727`: an orphaned heap-only tuple is not removed, "To preserve evidence"; it raises a distinct `elog(ERROR)` naming block and offset instead.
  - `src/backend/access/nbtree/nbtsearch.c:564-570`, `src/backend/access/nbtree/nbtinsert.c:1919-1923`, `:2243-2246`: `ERRCODE_INDEX_CORRUPTED` with `errmsg_internal` naming blocks and index. Search: 19 `ERRCODE_INDEX_CORRUPTED` sites in `access/nbtree/`.
  - `src/backend/access/nbtree/nbtpage.c:813-818`: corruption a user can act on gets a translatable `errmsg` and `errhint("Please REINDEX it.")`; `:156-159` "index is not a btree".
  - `src/backend/access/nbtree/nbtpage.c:2215-2225`, `:2889-2894`, `src/backend/access/nbtree/nbtree.c:1497-1503`: VACUUM page deletion logs at `LOG` with the corruption errcode, releases its buffers, `Assert(false)`, and gives up on that page; `nbtpage.c:2475-2477` "This is known to fail in the field ... Press on with vacuuming rather than just throwing an ERROR".
  - Areas reached: A buffers and pages, B smgr, E heap, F B-tree.
- **Check:** every check that a structural invariant of stored data failed uses the corruption errcode
  and names the object and location; a repairable derived structure is repaired after a WARNING;
  maintenance that can skip one unit logs, releases everything and asserts. A violation is a generic
  internal error or a missing block number for corruption, silently fixing primary data, or an ERROR
  that aborts a whole maintenance pass for one bad page.
- **Applies when:** code reads persistent structures that hardware, bugs or bad operator classes can
  damage.
- **Don't apply when:** the failed condition can only come from a bug in in-memory state (use
  PGSTORE-ERR-001), or continuing could spread the damage.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-015: Make each WAL record of a multi-record structural change leave the structure consistent for readers, mark the intermediate state with a persistent page flag, and let the next ordinary operation finish it.

- **Rationale:** a crash, or an ordinary ERROR such as out of disk, between the steps of a page split
  or page deletion must not corrupt the tree; completing lazily keeps recovery simple and also covers
  failures that were not crashes.
- **Evidence:**
  - `src/backend/access/nbtree/README:666-669`: a split flags the left page `INCOMPLETE_SPLIT`, cleared atomically with the downlink insertion; `:694-700` end-of-recovery completion was dropped because it complicated recovery and missed non-crash failures.
  - `src/backend/access/nbtree/nbtsearch.c:283-286`: `_bt_moveright` finishes incomplete splits it meets when descending for update.
  - `src/backend/access/nbtree/nbtinsert.c:2259-2263`: `_bt_finish_split`: "A crash or other failure can leave a split incomplete".
  - `src/backend/access/nbtree/nbtree.c:1542-1545`: a half-dead leaf "(from interrupted VACUUM) -- finish deleting".
  - `src/backend/access/nbtree/nbtpage.c:2909-2915`: VACUUM normally does not finish splits, since "it's a bad idea for VACUUM to use up more disk space", with one limited exception.
  - Local: the B-tree's split and page-deletion protocols.
- **Check:** for each multi-step structural change, find the flag marking the intermediate state and
  the ordinary code paths that detect and complete it. A violation is an intermediate state with no
  on-page marker, or one that only crash recovery repairs.
- **Applies when:** a structural change spans several pages that cannot be logged as one record.
- **Don't apply when:** the change fits in one atomic record.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-016: Before removing old commit-status or multixact segments, advance the oldest-valid limit and WAL-log the truncation, flushing the record where losing it could leave live data pointing at removed entries.

- **Rationale:** moving the limit stops concurrent lookups from reading pages about to disappear; the
  WAL record lets standbys remove the same files; flushing first ensures a crash cannot replay to a
  point where tuples still refer to truncated clog or multixacts. Commit timestamps skip the flush and
  say so.
- **Evidence:**
  - `src/backend/access/transam/clog.c:973-983`: "Before removing any CLOG data, we must flush XLOG to disk"; `:1000-1018` advance `oldestClogXid`, write the record, then `SimpleLruTruncate`; `:1065-1084` `WriteTruncateXlogRec` ends with `XLogFlush`.
  - `src/backend/access/transam/multixact.c:2789-2810`: log the truncation, update the in-memory limits inside the critical section, then truncate members and offsets; `:2875-2896` the record is flushed.
  - `src/backend/access/transam/commit_ts.c:859-885`: logged before `SimpleLruTruncate`; "we don't need to flush XLOG here".
  - Exception: `src/backend/access/transam/subtrans.c:18-20` writes no WAL because subtransaction data need not survive a crash; multixact moves its limits after writing the record, clog before.
  - Local: the transaction-status SLRUs.
- **Check:** in truncation paths, the limit update and the WAL insert (flushed unless a comment says
  why not) both come before the unlink. A violation is an unlink before the WAL record, or a limit
  moved after the files are gone.
- **Applies when:** old data is removed while recovery or concurrent readers could still refer to it.
- **Don't apply when:** the data is not crash-persistent.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-ERR-017: Range-check identifiers that can arrive from SQL (TIDs, toast slice offsets and lengths) at the interface layer before they reach the access method.

- **Rationale:** an access method indexes pages and arrays with these values, so an unchecked value
  from SQL becomes an out-of-bounds read.
- **Evidence:**
  - `src/backend/access/table/tableam.c:274-284`: "Since this can be called with user-supplied TID, don't trust the input too much", then the AM's `tuple_tid_valid` check and an `ereport` with `ERRCODE_INVALID_PARAMETER_VALUE`; `src/backend/access/heap/heapam_handler.c:113` is the heap's check.
  - `src/include/access/tableam.h:1994-1998`: `table_relation_fetch_toast_slice` validates offset and length before dispatching.
  - `src/test/modules/test_aio/test_aio.c:402-403`: the test helper range-checks its block count before reading.
  - Local: the table-AM interface.
- **Check:** a SQL-reachable path taking a TID, block or offset checks it against the relation's size
  or the datum's length before calling the AM.
- **Applies when:** a value can come from SQL functions, currtid-style lookups or detoast arguments.
- **Don't apply when:** the value was produced internally by the same subsystem and its range is
  already asserted.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MEM: Memory and ownership

### PGSTORE-MEM-001: Allocate an object and its variable-length arrays as one block, declaring the trailing array with `FLEXIBLE_ARRAY_MEMBER` and computing the size from `offsetof` of that member.

- **Rationale:** one allocation and one free per object, better locality, and no partial-failure
  cleanup between the header and its arrays. The same layout serves palloc'd objects, shared-memory
  structs and on-disk formats, whose header sizes are defined by `offsetof` the trailing array.
- **Evidence:**
  - `src/backend/storage/buffer/freelist.c:87-93`: ring `buffers[FLEXIBLE_ARRAY_MEMBER]`, "palloc'd together with the fixed fields of the struct"; `:531-534` `palloc0(offsetof(BufferAccessStrategyData, buffers) + ring_buffers * sizeof(Buffer))`.
  - `src/backend/storage/aio/read_stream.c:165`, `:869-886`: buffers, I/O slots and per-buffer data allocated "in one big chunk" from `offsetof(ReadStream, buffers)`, with `MAXALIGN` between the parts.
  - `src/include/storage/bufpage.h:196`, `:242`: `pd_linp[FLEXIBLE_ARRAY_MEMBER]` and `SizeOfPageHeaderData` as `offsetof(PageHeaderData, pd_linp)`.
  - `src/backend/storage/aio/method_worker.c:242`, `:248`: worker submission queue and control struct sized as `offsetof(..., sqes)` / `offsetof(..., workers)` plus the array.
  - `src/backend/access/transam/xlogreader.c:1948-1950`: decoded record laid out as `offsetof(DecodedXLogRecord, blocks)` plus the block array, with the data after it in the same allocation.
  - `src/backend/access/transam/multixact.c:1555-1558`: cache entry allocated as `offsetof(mXactCacheEnt, members) + nmembers * sizeof(MultiXactMember)`.
  - `src/backend/access/transam/twophase.c:255`: shared two-phase state sized from `offsetof(TwoPhaseStateData, prepXacts)`.
  - `src/backend/access/common/heaptuple.c:1123`, `:1134-1138`: tuple header length from `offsetof(HeapTupleHeaderData, t_bits)`, and the `HeapTupleData` and tuple body "allocated in one chunk".
  - `src/backend/access/nbtree/nbtutils.c:571-572`: B-tree vacuum state sized as `offsetof(BTVacInfo, vacuums)` plus one slot per backend.
  - `src/backend/access/common/tupdesc.c:238-240`: tuple descriptor with its `compact_attrs` and attribute arrays in one allocation from `offsetof(struct TupleDescData, compact_attrs)`.
  - Areas reached: A buffers and pages, B AIO, C WAL, D transactions, E heap, F B-tree, G interfaces.
- **Check:** look for a struct followed by a separate allocation for an array whose length is fixed
  at creation; check the size arithmetic uses `offsetof(..., member)` rather than `sizeof(struct)`.
  A violation is a fixed-length array allocated apart from its header, or a size computed with
  `sizeof` that counts padding after the last fixed field.
- **Applies when:** the array length is known when the object is created.
- **Don't apply when:** the array grows after creation (those are separate allocations grown with
  `repalloc`, as in `xloginsert.c`'s registered-buffer arrays).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGSTORE-MEM-002: State in the header comment of every function that allocates, takes ownership of, or returns a pointer which memory context the result lives in, who frees it, whether inputs are copied or changed, and how long a borrowed pointer stays valid; give each constructor its own free or end function.

- **Rationale:** with region-based allocation a result's lifetime is its context, and arrays and
  tuples cross between commit, prepare, redo and scan code, some borrowed, some freshly palloc'd,
  some sorted in place. The comment is the only contract against double frees and stale pointers.
  A dedicated free function keeps callers from depending on the representation even when it is
  just `pfree`.
- **Evidence:**
  - `src/backend/storage/buffer/freelist.c:422`: `GetAccessStrategy` "The object is allocated in the current memory context"; `:604-605` `FreeAccessStrategy` "A simple pfree would do at the moment, but we would prefer that callers don't assume that much".
  - `src/backend/storage/page/bufpage.c:363-364`: `PageGetTempPage` returns an uninitialised page, "caller must do that"; `:420-433` `PageRestoreTempPage` copies it back and frees it.
  - `src/backend/storage/aio/read_stream.c:1422`: "the caller is responsible for freeing the strategy's memory"; `:1484-1492` `read_stream_end` releases and frees the stream.
  - `src/backend/storage/smgr/bulk_write.c:317`: `smgr_bulk_write` "NB: this takes ownership of 'buf'!"; `:337-344` "There is no function to free the buffer ... don't rely on it".
  - `src/backend/access/transam/generic_xlog.c:268-271`, `:433`, `:443-447`: `GenericXLogStart` allocates the state, and both `GenericXLogFinish` and `GenericXLogAbort` free it.
  - `src/backend/access/transam/xlogutils.c:592`, `:641-645`: "Caller must free the returned entry with FreeFakeRelcacheEntry()".
  - `src/backend/access/transam/xlogreader.c:107-108`, `:161-179`: `XLogReaderAllocate` paired with `XLogReaderFree`, which releases every buffer it made.
  - `src/backend/access/transam/xlogprefetcher.c:366-367`, `:395-400`: `XLogPrefetcherAllocate` / `XLogPrefetcherFree`.
  - `src/backend/access/transam/xact.c:5890-5891`: array "allocated in TopTransactionContext; the caller should *not* pfree() it".
  - `src/backend/access/transam/multixact.c:712`: "the passed members[] array will be sorted in-place"; `:1158-1160` "newly palloc'ed array ... It's the caller's responsibility to free it".
  - `src/backend/access/transam/twophase.c:1028`: "The data is copied, so the caller is free to modify it afterwards"; `:1295-1296` returns "the palloc'd contents of the file".
  - `src/backend/access/common/heaptuple.c:1086`: `heap_form_tuple` "The result is allocated in the current memory context" (the same sentence on six more functions in the file, e.g. `:1185`, `:2114`).
  - `src/backend/access/heap/heapam.c:2308-2309`: `heap_multi_insert` "leaks memory into the current memory context. You can create a temporary context before calling this"; `src/backend/access/heap/heapam_handler.c:2394` "Caller is responsible for freeing the returned tuple".
  - `src/backend/access/nbtree/nbtdedup.c:999-1003`: `_bt_swap_posting` "Modifies newitem, so caller should pass their own private copy ... Returns new posting list tuple, which is palloc()'d in caller's context".
  - `src/include/access/nbtree.h:911-912`: `BTVacuumPostingData` "itup field is the original posting list tuple on input, and palloc()'d final tuple ... on output"; `src/backend/access/nbtree/nbtpage.c:1421-1422` "Caller should free the tuples when its done".
  - `src/backend/access/index/indexam.c:879-880`: "the return value points into cached data that will be lost during any relcache rebuild!".
  - `src/backend/access/index/genam.c:507-509`: the returned tuple "should be presumed inaccessible after next getnext() or endscan() call".
  - `src/backend/access/common/scankey.c:27-29`, `:71-73`, `:96-98`: on all three init functions, "CurrentMemoryContext at call should be as long-lived as the ScanKey itself".
  - Areas reached: A buffers and pages, B smgr, C WAL, D transactions, E heap, F B-tree, G interfaces.
- **Check:** each function that returns allocated memory, returns a pointer into a cache, buffer or
  page, takes a pointer it will free, or changes an input array says so in its header comment;
  each `*Allocate`/`*Start`/`*Create`/`begin` function has a named release function. A violation is
  a returned pointer with no statement of who frees it or what invalidates it, or a constructor
  whose result the caller must free piecemeal.
- **Applies when:** allocation lifetimes are not managed by the language, or an API hands out
  pointers into internal buffers.
- **Don't apply when:** a garbage collector or ownership types manage all memory, though stating
  in-place mutation of inputs is still worthwhile.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGSTORE-MEM-003: Align every buffer that may be passed to data-file or WAL I/O to `PG_IO_ALIGN_SIZE`, whether it lives in shared memory, in a memory context or on the stack.

- **Rationale:** direct I/O requires aligned buffers, and one buffer allocated unaligned anywhere on
  the path makes direct I/O fail. `c.h` states the convention on `PGIOAlignedBlock`: use it for any
  page buffer that "might be accessed as a page or passed to an SMgr I/O function", and use the
  aligned allocation functions with `PG_IO_ALIGN_SIZE` when allocating from a memory context.
- **Evidence:**
  - `src/backend/storage/buffer/buf_init.c:86`: the shared buffer pool requested with `.alignment = PG_IO_ALIGN_SIZE`.
  - `src/backend/storage/buffer/localbuf.c:961-963`: local buffers allocated with `MemoryContextAllocAligned(..., PG_IO_ALIGN_SIZE, 0)`.
  - `src/backend/storage/buffer/bufmgr.c:5388`: block copy between relations uses a stack `PGIOAlignedBlock`.
  - `src/backend/storage/smgr/bulk_write.c:49`: static `PGIOAlignedBlock zero_buffer`; `:349` bulk-write buffers from `MemoryContextAllocAligned(..., PG_IO_ALIGN_SIZE, 0)`; `src/include/storage/bulk_write.h:28` `BulkWriteBuffer` is a `PGIOAlignedBlock *`.
  - `src/backend/storage/smgr/md.c:495-497`: "If this build supports direct I/O, the buffer must be I/O aligned", asserted on every extend; `:1826` zero-fill buffer from `palloc_aligned(BLCKSZ, PG_IO_ALIGN_SIZE, ...)`.
  - `src/backend/access/transam/xlog.c:5020-5021`: extra padding of `Max(XLOG_BLCKSZ, PG_IO_ALIGN_SIZE)` reserved for the WAL buffers, `:5086-5090` aligned "for O_DIRECT"; `:3483` segment copy through a stack `PGAlignedXLogBlock` (aligned to `PG_IO_ALIGN_SIZE`, `src/include/c.h:1238-1241`).
  - `src/backend/access/transam/generic_xlog.c:66-67`: page images `PGIOAlignedBlock images[...]` "properly aligned, must be first"; `:274-276` the state allocated with `palloc_aligned(..., PG_IO_ALIGN_SIZE, 0)`.
  - The heap and B-tree reach file I/O through these paths: `src/backend/access/nbtree/nbtsort.c:618` and `src/backend/access/heap/rewriteheap.c:684` take their pages from `smgr_bulk_get_buf`.
  - Exceptions: `src/backend/storage/file/buffile.c:100-103` keeps a `PGAlignedBlock` with an XXX that it "Should ideally use PGIOAlignedBlock" (temporary files are not opened for direct I/O); SLRU pages (`src/backend/access/transam/slru.c:224`) are `BUFFERALIGN`ed and never use direct I/O.
  - Areas reached: A buffers and pages, B smgr, C WAL.
- **Check:** trace each buffer passed to `smgrwrite`/`smgrextend`/`smgrstartreadv` or written to a
  WAL file back to its declaration or allocation. A violation is `palloc(BLCKSZ)`, `char
  buf[BLCKSZ]` or `PGAlignedBlock` on that path.
- **Applies when:** the code may run with O_DIRECT or another alignment-sensitive I/O path.
- **Don't apply when:** all I/O goes through the OS page cache with no alignment requirement, as
  for temporary files and SLRU here.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-MEM-004: Do not allocate in code that may run inside a critical section: say so in the header of functions callable there, preallocate their working areas, and do every allocation (including loading an injection point) before `START_CRIT_SECTION()`.

- **Rationale:** an allocation failure inside a critical section becomes a PANIC, so the
  memory a critical section needs must already exist when it starts. The memory-context layer
  enforces it at run time; only contexts explicitly marked with
  `MemoryContextAllowInCriticalSection` are exempt.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:1291`: `mdtruncate` "Guaranteed not to allocate memory, so it can be used in a critical section"; `:1676-1682` `_fdvec_resize` never shrinks its array so `mdtruncate` can keep that promise.
  - `src/backend/storage/aio/README.md:397-407`: completion callbacks encode errors compactly because an `ErrorData` "would require allocating memory"; `src/backend/storage/aio/aio_init.c:190-226` handles and their iovecs are preallocated in shared memory.
  - `src/backend/access/transam/xloginsert.c:184-189`: `XLogEnsureRecordSpace` "must be called before entering a critical section, because allocating memory inside a critical section can fail", with `Assert(CritSectionCount == 0)`; `:1418-1445` `InitXLogInsert` preallocates the registration arrays and header scratch once.
  - `src/backend/access/transam/xact.c:1381-1382`: "Load the injection point before entering the critical section", with only `INJECTION_POINT_CACHED` used inside (`:1554`); the same pair in `src/backend/access/transam/multixact.c:758-759`/`:775` and `src/backend/access/transam/twophase.c:2370`/`:2379`.
  - `src/backend/access/heap/heapam.c:3011-3015`: "Compute replica identity tuple before entering the critical section so we don't PANIC upon a memory allocation failure".
  - `src/backend/access/nbtree/nbtinsert.c:1497-1498`, `:1529-1534`: a page split builds its new left page in a stack `PGAlignedBlock` and acquires the right buffer before any change to the original page.
  - Exceptions, each marked: `src/backend/storage/sync/sync.c:138-148` allows the pending-fsync hash context in a critical section ("we make an exception"), and `src/backend/access/transam/xlog.c:5128-5139` does the same for the `WAL_DEBUG` context.
  - Areas reached: B smgr and AIO, C WAL, D transactions, E heap, F B-tree.
- **Check:** functions documented or used as callable inside a critical section contain no
  allocator calls on any path; callers move allocations, tuple construction and injection-point
  loading above `START_CRIT_SECTION()`. A violation is a `palloc`/`repalloc` reachable between
  `START_CRIT_SECTION()` and `END_CRIT_SECTION()` in a context not marked as allowed.
- **Applies when:** there are regions where any failure must escalate to a crash.
- **Don't apply when:** no such regions exist.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-MEM-005: Size per-page work arrays by compile-time page bounds (`MaxHeapTuplesPerPage`, `MaxIndexTuplesPerPage`, `MaxTIDsPerBTreePage`, `INDEX_MAX_KEYS`, `PGAlignedBlock`) and keep them on the stack or in the operation's state struct, never allocating per item.

- **Rationale:** a page holds a bounded number of items, so a fixed bound removes allocation, its
  failure paths and its frees from hot paths and from critical sections. The heap caps line
  pointers at `MaxHeapTuplesPerPage` partly so these arrays stay reasonably sized.
- **Evidence:**
  - `src/backend/access/heap/README.HOT:264-268`: line pointers "arbitrarily capped at MaxHeapTuplesPerPage" partly "to keep various work arrays ... reasonably sized"; `src/include/access/htup_details.h:764-771` the same reason on the macro.
  - `src/backend/access/heap/pruneheap.c:72-76`, `:106-129`: fixed arrays in `PruneState`; `:1547` `chainitems[MaxHeapTuplesPerPage]`; `:2637-2642` WAL-building arrays on the stack.
  - `src/include/access/heapam.h:105`, `:337`, `:501-502`: the same bound in scan, prune-result and batch structs.
  - `src/backend/access/heap/heapam_xlog.c:409-413`: redo builds the tuple in a stack union of `MaxHeapTupleSize`.
  - `src/include/access/nbtree.h:176-178`: `MaxTIDsPerBTreePage` "is used to size the per-page temporary buffers".
  - `src/backend/access/nbtree/nbtinsert.c:1497-1498`: `PGAlignedBlock leftpage_buf, rightpage_buf` as split workspace.
  - `src/backend/access/nbtree/nbtpage.c:1552-1553`: `deletable[MaxIndexTuplesPerPage]`, `updatable[MaxIndexTuplesPerPage]`.
  - `src/backend/access/nbtree/nbtxlog.c:41-42`: `items[MaxIndexTuplesPerPage]`, `itemsizes[MaxIndexTuplesPerPage]` in redo.
  - `src/backend/access/nbtree/nbtsearch.c:889`: `ScanKey startKeys[INDEX_MAX_KEYS]`.
  - `src/backend/storage/page/bufpage.c:707`: `PageRepairFragmentation` uses `itemidbase[MaxHeapTuplesPerPage]`; `:1170-1171` the index variant uses `[MaxIndexTuplesPerPage]` arrays; `:577` a stack `PGAlignedBlock scratch`.
  - Exception: `src/backend/access/nbtree/nbtinsert.c:2879-2880` pallocs the `MaxTIDsPerBTreePage`-sized delete arrays once per call rather than on the stack (sized by the bound, not per item).
  - Areas reached: A buffers and pages, E heap, F B-tree.
- **Check:** in per-page processing, arrays indexed by item or key number are declared with the
  page or key bound; look for `palloc`/`repalloc` inside the per-item loop or critical section. A
  violation is a dynamically grown array or a magic-number size where a page bound exists.
- **Applies when:** the element count has a hard structural upper bound of modest size (page,
  block, frame).
- **Don't apply when:** the bound is large enough that a stack array risks overflow.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-MEM-006: Run code that allocates freely in a dedicated memory context reset after each unit of work, keep long-lived working areas in a named context created once, and elsewhere free working allocations before returning.

- **Rationale:** redo, page deletion and rewrites call many allocating helpers; resetting one
  context per unit bounds memory without auditing every path. Named long-lived contexts are
  attributable in memory reports. Per-tuple routines that run in a statement-long context free
  what they allocate so small leaks do not accumulate.
- **Evidence:**
  - `src/backend/access/nbtree/nbtxlog.c:25`: `static MemoryContext opCtx; /* working memory for operations */`, switched in at `:1009`, reset after every record at `:1058-1059`, created in `btree_xlog_startup` (`:1065-1067`) and deleted in `btree_xlog_cleanup` (`:1073`).
  - `src/backend/access/nbtree/nbtpage.c:1827-1829`: `_bt_pagedel` "NOTE: this leaks memory ... better to run it in a temp context that can be reset frequently"; `src/backend/access/nbtree/nbtree.c:1310` creates `pagedelcontext`, `:1734-1735` resets and enters it per page, `:1417` deletes it.
  - `src/backend/access/nbtree/nbtinsert.c:273-276`, `:1452`: "/* be tidy */" frees; `src/backend/access/nbtree/nbtpage.c:1286`, `src/backend/access/nbtree/nbtdedup.c:220`, `:277`, `src/backend/access/nbtree/nbtree.c:1679`: "can't leak memory here" / "cannot leak memory here" frees on per-call paths.
  - `src/backend/access/heap/rewriteheap.c:244-250`: "To ease cleanup, make a separate context that will contain the RewriteState struct itself plus all subsidiary data"; `src/backend/access/heap/heapam.c:2308-2309` tells callers of the leaking `heap_multi_insert` to wrap it in a temporary context; `src/backend/access/heap/heapam_handler.c:1593` resets the per-tuple context in the index-build scan loop.
  - `src/backend/access/transam/xloginsert.c:137-138`, `:1419-1424`: the "WAL record construction" context under `TopMemoryContext`, created once.
  - `src/backend/access/transam/multixact.c:1547-1552`: the "MultiXact cache context", created on first use and living as long as the transaction.
  - `src/backend/storage/buffer/localbuf.c:944-951`: `LocalBufferContext` created once so local buffer memory "is easily recognizable in MemoryContextStats output".
  - `src/backend/storage/smgr/md.c:193-195`: the "MdSmgr" context created once in `mdinit`; `src/backend/storage/file/reinit.c:60-67` a temporary context "Just to be sure we don't leak any memory".
  - Areas reached: A buffers, B smgr and files, C WAL, D transactions, E heap, F B-tree.
- **Check:** functions documented as leaking are called only inside a context reset per unit;
  long-lived per-process working areas live in a named context; per-tuple routines outside such
  contexts free their allocations on every return path. A violation is a leaky routine called in a
  long-lived context or loop, or an unnamed long-lived allocation in `TopMemoryContext`.
- **Applies when:** an allocator offers cheap bulk reset and work comes in bounded units.
- **Don't apply when:** the allocator has no cheap bulk reset, or the language manages memory.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-MEM-007: Never change a tuple that points into a shared page outside a critical section; take a private copy and change that.

- **Rationale:** page memory is shared and stable only while locked, and a change to it must be
  WAL-logged in a critical section. Working on a copy leaves the page untouched until the logged
  change, so a failure beforehand has no lasting effect.
- **Evidence:**
  - `src/backend/access/nbtree/nbtinsert.c:1209-1210`: "use a mutable copy of itup as our itup from here on": `itup = CopyIndexTuple(origitup)`.
  - `src/backend/access/nbtree/nbtdedup.c:999-1001`: `_bt_swap_posting` "Modifies newitem, so caller should pass their own private copy"; `:1052` it builds the new posting list from `CopyIndexTuple(oposting)`, never in the page item.
  - `src/backend/access/nbtree/nbtxlog.c:215-217`, `:342-343`: redo does the same, "Use mutable, aligned newitem copy in _bt_swap_posting()".
  - Local to F B-tree: the B-tree's posting-list and insertion code.
- **Check:** any function that writes through an `IndexTuple` argument documents that it needs a
  private copy, and callers pass a `CopyIndexTuple` result. A violation is an in-place edit of a
  page item outside a critical section.
- **Applies when:** data lives in shared buffers and is changed under a logging protocol.
- **Don't apply when:** the data is backend-private.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-MEM-008: Allocate a single typed object or a homogeneous array with `palloc_object`/`palloc_array` (and their `0` and `repalloc_array` forms), not `palloc(sizeof(...))` or `palloc(n * sizeof(...))`.

- **Rationale:** the macros take the type name, so the size and the cast cannot disagree; the
  allocator header introduces them as "easier notation and more type safety".
- **Evidence:**
  - `src/include/utils/palloc.h:101-107`: the macros, "Variants with easier notation and more type safety".
  - `src/backend/storage/buffer/bufmgr.c:4928`, `:5010`: `palloc_array(SMgrRelation, ...)`, `palloc_array(RelFileLocator, n)`.
  - `src/backend/storage/smgr/bulk_write.c:104`: `palloc_object(BulkWriteState)`; `src/backend/storage/file/buffile.c:121`, `:301`, `:313` object, array and `repalloc_array`.
  - `src/backend/access/transam/timeline.c:91`: `palloc_object(TimeLineHistoryEntry)`; `src/backend/access/transam/twophase.c:692` `palloc_array(GlobalTransactionData, num)`.
  - `src/backend/access/heap/heapam.c:1200`, `:1269`: `palloc_object(HeapScanDescData)`, `palloc_array(ScanKeyData, nkeys)`.
  - `src/backend/access/nbtree/nbtsort.c:341`, `:372`: `palloc_object(IndexBuildResult)`, `palloc0_object(BTSpool)`.
  - `src/backend/access/index/genam.c:84`, `:97`, `:101`: scan descriptor and key arrays.
  - Search (in-scope `.c` files of areas A-G): 88 macro uses against 29 open-coded `sizeof` allocations (22 `palloc`, 7 `repalloc`). The open-coded form remains mostly in `src/backend/access/nbtree/nbtpreprocesskeys.c` (8), `src/backend/access/common/tupdesc.c:465-490` (3) and the `repalloc` growth paths in `xloginsert.c:204`, `:217`.
  - Areas reached: A buffers, B smgr and files, C WAL, D transactions, E heap, F B-tree, G interfaces.
- **Check:** new code allocating one struct or an array of one type uses the macros. A violation is
  `palloc(sizeof(T))`, `(T *) palloc(n * sizeof(T))` or `repalloc(p, n * sizeof(T))`.
- **Applies when:** allocating a single struct or a homogeneous array.
- **Don't apply when:** the size is variable-length (a header plus a flexible array); compute it with
  `offsetof` (PGSTORE-MEM-001), as `xlogprefetcher.c:224` does.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

## TYP: Types and data layout

### PGSTORE-TYP-001: Define fields packed into one word (an atomic state word, an encoded result word, or repurposed bits of an on-disk field) with named `_BITS`/`_SHIFT`/`_MASK` macros, check their capacity with `StaticAssertDecl`, and touch them only through accessors.

- **Rationale:** several small values share one word so that they can be changed together by a single compare-and-swap (the buffer state), returned in one 8-byte result (AIO), or squeezed into an existing on-disk field without a format change (B-tree pivot and posting tuples). Naming every width and mask keeps the bit arithmetic in one place, the static assertions catch a field that outgrows its space at compile time, and the accessors keep every reader agreeing on the encoding.
- **Evidence:**
  - `src/include/storage/buf_internals.h:33-55`: layout comment for the 64-bit buffer state ("Combining these values allows to perform some operations without locking"), `BUF_*_BITS`, and `StaticAssertDecl` that the parts sum to at most 64.
  - `src/include/storage/buf_internals.h:57-93`: `_ONE`, `_MASK`, `_SHIFT` macros and the `BUF_STATE_GET_REFCOUNT`/`BUF_STATE_GET_USAGECOUNT` accessors; `:102-127` every flag defined through `BUF_DEFINE_FLAG(n)`; `:130-133`, `:146-147` asserts that `MAX_BACKENDS_BITS` and `BM_MAX_USAGE_COUNT` fit their fields.
  - `src/backend/storage/buffer/bufmgr.c:8453-8454`, `:8502-8505`: the AIO read error word is encoded with `READV_COUNT_BITS`/`READV_COUNT_MASK`, with `StaticAssertDecl` that it fits `PGAIO_RESULT_ERROR_BITS`.
  - `src/include/storage/aio_types.h:96-122`: `PgAioResult` takes its bitfield widths from `PGAIO_RESULT_ID_BITS`/`STATUS_BITS`/`ERROR_BITS`, asserted to total 32 and `sizeof(PgAioResult) == 8`; `src/include/storage/aio.h:203-205` asserts `PGAIO_HCB_MAX` fits `PGAIO_RESULT_ID_BITS`.
  - `src/include/access/nbtree.h:463-467`: `BT_OFFSET_MASK`, `BT_STATUS_OFFSET_MASK`, `BT_PIVOT_HEAP_TID_ATTR`, `BT_IS_POSTING` over the reused `t_tid` offset; `:473-474` `StaticAssertDecl(BT_OFFSET_MASK >= INDEX_MAX_KEYS, ...)`.
  - `src/include/access/nbtree.h:504-511`: `BTreeTupleSetPosting` asserts five preconditions before writing the packed field; `:550-556` explains why `BTreeTupleGetDownLink` cannot assert pivot-ness; `:575-577` the one macro accessor (`BTreeTupleGetNAtts`) is a macro only "to avoid including rel.h".
  - Areas reached: A (buf_internals.h, bufmgr.c), B (aio_types.h, aio.h), F (nbtree.h).
- **Check:** for each packed word, every field has a named width and mask (or a bitfield whose width is a named macro), no code shifts or masks by a literal outside the accessors, and a static assertion covers the total width and each value that must fit. A violation is a new flag or field added without updating the asserted total, or a caller testing the raw word with a hand-written mask.
- **Applies when:** several small values must be read and changed atomically together, or space in a fixed format is tight.
- **Don't apply when:** a lock already protects the fields and a plain struct is simpler, or a dedicated field can be added without a format change.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-TYP-002: Read and write fields of on-page and descriptor structs through `static inline` accessors defined beside the struct, and test flag combinations only through named predicates, encoding any extra state as a bit combination that cannot otherwise occur.

- **Rationale:** accessors hide representation details (the packed page size and version, the endian-dependent LSN, the buffer tag's fork fields) so a layout change touches one header. Named predicates encode compound conditions once (`P_IGNORE` is deleted or half-dead), and because nobody tests raw bits, impossible combinations can safely carry extra states such as frozen or composite datum.
- **Evidence:**
  - `src/include/storage/bufpage.h:301-305`, `:324-331`: `PageGetPageSize` and `PageSetPageSizeAndVersion` on the packed `pd_pagesize_version`; `:410-420` `PageGetLSN`/`PageSetLSN` over `PageXLogRecPtr`; `:422-468` `Has`/`Set`/`Clear` (or `Is`/`Set`/`Clear`) for each `pd_flags` bit.
  - `src/include/storage/buf_internals.h:170-238`: `BufTagGetRelNumber`, `BufTagGetForkNum`, `BufTagSetRelForkDetails`, `InitBufferTag`, `BufferTagsEqual`.
  - `src/backend/access/common/bufmask.c:54-61`: masking code clears hint flags through `PageClearFull`, `PageClearHasFreeLinePointers`, `PageClearAllVisible`, not by bit operations.
  - `src/include/access/htup_details.h:228-230`: `HEAP_XMIN_FROZEN` is `COMMITTED|INVALID`; `:245-251` `HEAP_IS_DATUM` reuses `XMAX_COMMITTED|XMAX_INVALID`, a "combination of bits [that] never occurs in a heap tuple"; `:253-266` `HEAP_XMAX_IS_LOCKED_ONLY` folds in the pg_upgrade encoding; `:268-293` `HEAP_LOCKED_UPGRADED`; `:676-683` `HeapTupleHeaderIsHotUpdated` also checks the invalid bits.
  - `src/backend/access/heap/heapam_visibility.c:316`, `:1174` and `src/backend/access/heap/pruneheap.c:711`: callers use the predicates, not raw masks.
  - `src/include/access/nbtree.h:219-229`: the `P_*` predicate set, including the compound `P_IGNORE` at `:226`; used at `src/backend/access/nbtree/nbtsearch.c:307`, `nbtinsert.c:1144`, `nbtpage.c:1926`. Flags are set and cleared by direct bit operations (`nbtinsert.c:1580`). Search: raw `btpo_flags &` tests in `src/backend/access/nbtree/` occur only at `nbtpage.c:117` (inside an `Assert`) and `nbtree.c:1583` (`BTP_SPLIT_END`, which has no predicate).
  - Areas reached: A (bufpage.h, buf_internals.h, bufmask.c), E (htup_details.h and callers), F (nbtree.h and callers).
- **Check:** grep callers for `->pd_flags`, `->pd_pagesize_version`, `->pd_lsn`, `->btpo_flags &`, raw `t_infomask &` tests of multi-bit states, and direct `tag.forkNum`; each use outside the defining header (and the module that owns the layout) should be justified by a missing accessor. Setting or clearing a single flag bit directly is accepted for B-tree page flags. A violation is a hand-written mask test where a predicate exists, or code testing one bit of a combined state.
- **Applies when:** a struct's layout is persistent or likely to change, or a flag word is tested in many places.
- **Don't apply when:** the struct is a private scratch record inside one function, or a flag is tested in one place only.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TYP-003: Make zero the invalid or idle value of every state, kind and ID type, and make all-zero bits mean "unset" in persistent metadata so a zeroed page is a valid initial state.

- **Rationale:** zeroed or uninitialised memory then reads as "invalid" and trips assertions instead of looking like a real operation, and storage created by zeroing (new SLRU pages, a page whose write was lost in a crash) is already correctly initialised. Allocators skip zero where it could otherwise be handed out.
- **Evidence:**
  - `src/include/storage/aio.h:89-90`: `PGAIO_OP_INVALID = 0` "intentionally the zero value, to help catch zeroed memory"; `:118-119` the same for targets; `:194` `PGAIO_HCB_INVALID = 0`; `src/include/storage/aio_internal.h:48` `PGAIO_HS_IDLE = 0`.
  - `src/include/storage/aio.h:107`, `:123`, `:203`: `PGAIO_OP_COUNT`, `PGAIO_TID_COUNT`, `PGAIO_HCB_MAX` bounds; `src/backend/storage/aio/aio_callback.c:200-201` asserts `> INVALID && < COUNT`.
  - `src/backend/storage/file/fd.c:190-191`, `:216-219`: `VfdCache[0]` is a list header, so `File` 0 is invalid; `src/backend/storage/aio/aio_init.c:209` handle generations start at 1, asserted non-zero at `src/backend/storage/aio/aio.c:371`, `:902`.
  - `src/include/storage/buf.h:20-25`: "Zero is invalid" for `Buffer`; `src/include/storage/itemid.h:38`: `LP_UNUSED` is 0.
  - `src/include/access/xlogdefs.h:23-28`: `InvalidXLogRecPtr` is 0, and bootstrap guarantees no record begins at zero; `src/backend/access/transam/slru.c:447` relies on "InvalidXLogRecPtr is bitwise-all-0".
  - `src/include/access/clog.h:19-27`: "all-zeroes is the initial state", `TRANSACTION_STATUS_IN_PROGRESS` is 0x00; `src/backend/access/transam/README:379-381` top-level transactions leave pg_subtrans entries at zero; `src/backend/access/transam/subtrans.c:115-118` asserts the slot was zero before storing a parent.
  - `src/backend/access/transam/multixact.c:899-902` (offset 0 is skipped when allocating) and `:1283-1286` (a zero offset read back raises a corruption error).
  - Exception: `InvalidBlockNumber` is `0xFFFFFFFF` (`src/include/storage/block.h:33`), because block 0 is a real block.
  - Areas reached: A (buf.h, itemid.h), B (aio, fd.c), C (xlogdefs.h), D (clog.h, subtrans.c, multixact.c, slru.c).
- **Check:** each enum's first member is `*_INVALID`/`*_IDLE`/`*_UNUSED` with value 0, an enum that is range-checked has a `_COUNT`/`_MAX` bound, and for each on-disk or shared entry type the zero value is the default or invalid value. A violation is a meaningful state at value 0, or a zeroed page that claims a state that was never written.
- **Applies when:** values live in memory or storage that is zero-initialised, reused, or can be zero after a lost write.
- **Don't apply when:** zero is a natural, valid member of the domain (block numbers, offsets into a file) and the invalid value must lie elsewhere.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TYP-004: Give structs that exist in many copies or sit on hot paths a stated size budget, kept by narrow field types for enum values, and checked by a size assertion or a comment that names the budget.

- **Rationale:** these structs are replicated in preallocated shared memory, sorted, or touched per tuple, so each byte costs memory or cache lines. Enum fields stored as `uint8` avoid compiler-dependent enum width and signedness; a stated budget makes the cost of adding a field visible.
- **Evidence:**
  - `src/include/storage/buf_internals.h:318-320`: keep `BufferDesc` below 64 bytes, "fairly important for performance"; `:374-387` padded to a 64-byte cache line.
  - `src/backend/storage/page/itemptr.c:20-24`: "We really want ItemPointerData to be exactly 6 bytes", with `StaticAssertDecl`.
  - `src/include/storage/aio_internal.h:96-120`: `PgAioHandle` stores state, target and op as `uint8` ("We don't use the underlying enums ... to avoid wasting space"; bitfields were tried and rejected for code quality).
  - `src/include/storage/aio_types.h:101-122`: `PgAioResult` uses `uint32` bitfields because "some compilers treat enums as signed", with `StaticAssertDecl(sizeof(PgAioResult) == 8, ...)`. Exception in the same file: `:68` stores `ForkNumber forkNum:8` as an enum bitfield ("don't waste 4 byte for four values").
  - `src/backend/access/heap/heapam.c:8718-8720`: `StaticAssertDecl(sizeof(TM_IndexDelete) <= 8, ...)` "keep swaps cheap"; `src/include/access/heapam.h:492-497`: `BatchMVCCState` exists because more arguments would spill to the stack on x86-64.
  - `src/include/access/tupdesc.h:59-60`: "Currently, this struct is 8 bytes. Any code changes which enlarge this struct should be considered very carefully", with `bool` bitfields at `:76-80`; `src/include/access/tableam.h:183-185` keeps `TM_IndexDelete` small so sorting is fast.
  - Areas reached: A (buf_internals.h, itemptr.c), B (aio_internal.h, aio_types.h), E (heapam.c, heapam.h), G (tupdesc.h, tableam.h).
- **Check:** does a change add a field to a struct whose comment or assertion states a size? Was the budget re-justified or the assertion updated? In dense shared arrays, enum values are stored in fixed small integer types. A violation is a raw enum field in a dense shared struct, or growth of a budgeted struct with no comment.
- **Applies when:** the struct is per-buffer, per-I/O, per-tuple or per-item, replicated in shared memory, sorted, or passed in hot loops.
- **Don't apply when:** the struct is per-scan or per-relation setup state, or rarely instantiated.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-TYP-005: Define on-disk and WAL structs with fixed-width fields, size them as `offsetof(last field) + sizeof(last field)` (or `offsetof` of a flexible tail), announce optional sub-records with flag bits listed in order in the struct comment, and `memcpy` any field stored unaligned.

- **Rationale:** `sizeof` would count trailing padding that is never written, wasting space in every record. Records are assembled from fragments that are not aligned, so casting a pointer into them would fault on strict-alignment machines; ordering optional parts by alignment saves space without misaligned access. The "follows if" comments are the record's format specification, shared by the writer and redo.
- **Evidence:**
  - `src/include/access/xlogrecord.h:41-55`: `XLogRecord` with `uint32`/`uint8` fields and `SizeOfXLogRecord` via `offsetof(XLogRecord, xl_crc) + sizeof(pg_crc32c)`; `:98-115` "we don't attempt to align the XLogRecordBlockHeader struct! So, the struct must be copied to aligned local storage before use".
  - `src/backend/access/transam/xloginsert.c:899-918`: headers `memcpy`'d into the scratch buffer with the `SizeOf...` lengths; `src/backend/access/transam/xlogreader.c:1714-1721` `COPY_HEADER_FIELD` is a bounded `memcpy`, used for every header field (14 occurrences in the file).
  - `src/include/access/xact.h:219-225`: `xl_xact_assignment` with a `FLEXIBLE_ARRAY_MEMBER` and `MinSizeOfXactAssignment` from `offsetof`; `:238-240` chunks sized as multiples of `int`; `:245-254` `xinfo` kept 4 bytes so following records need no alignment care; `:321-334` the ordered "follows if XINFO_HAS_..." list.
  - `src/include/access/multixact.h:100-108`: `xl_multixact_create` with a flexible tail and `SizeOfMultiXactCreate` from `offsetof`.
  - `src/include/access/heapam_xlog.h:126`, `:162`, `:176`, `:262`, `:324`: `SizeOf...` in the `offsetof` form (search: all 12 `SizeOf` macros in the file use it); `:306-312` "we have to pay close attention to alignment ... 'snapshot_conflict_horizon' is stored unaligned ... the freeze plans appear first".
  - `src/backend/access/heap/heapam_xlog.c:119-120`: "memcpy() because snapshot_conflict_horizon is stored unaligned"; `src/backend/access/heap/pruneheap.c:2754-2756` the writer registers the horizon after the fixed part.
  - `src/include/access/nbtxlog.h:79-87`: `xl_btree_insert` with "NEW TUPLE ALWAYS FOLLOWS AT THE END" and `SizeOfBtreeInsert`; `:68-70` the "Backup Blk N" table, matched by the registrations at `src/backend/access/nbtree/nbtinsert.c:1363`, `:1379`, `:1386`; `:304-308` blocks 0-4 of unlink-page, registered in that order at `src/backend/access/nbtree/nbtpage.c:2723-2745`.
  - Exception: a record with no trailing padding may use `sizeof` (`src/include/access/multixact.h:121`, `SizeOfMultiXactTruncate`, all fields 4 or 8 bytes in size order).
  - Areas reached: C (xlogrecord.h, xloginsert.c, xlogreader.c), D (xact.h, multixact.h), E (heapam_xlog.h, heapam_xlog.c, pruneheap.c), F (nbtxlog.h, nbtinsert.c, nbtpage.c).
- **Check:** structs written to disk or WAL use explicit-width types; their written length is a `SizeOf...` macro, not `sizeof`, unless the struct has no trailing padding; optional parts are flagged and documented in order; readers never dereference a cast pointer into an unaligned field. A violation is `((XLogRecordBlockHeader *) ptr)->id`, `sizeof(struct)` registered for a struct with a flexible or padded tail, or optional fields whose order is visible only in the writer.
- **Applies when:** binary formats are written byte-packed, in volume, and read on any architecture.
- **Don't apply when:** the format is text or self-describing, or produced by a serialisation library.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-TYP-006: Zero every padding byte of a struct that is written to WAL or disk or used as a byte-compared hash key, or state beside the struct that it has none.

- **Rationale:** padding is written as-is and covered by the CRC, and hash tables created with `HASH_BLOBS` compare keys byte by byte. Uninitialised bytes would leak memory contents, make records differ between identical operations, and make equal keys miss each other. In heap tuples, zero alignment padding is what lets readers tell a pad byte from a short varlena header.
- **Evidence:**
  - `src/include/access/xlogrecord.h:48`: "2 bytes of padding here, initialize to zero".
  - `src/backend/access/transam/xloginsert.c:108-111`: `hdr_scratch` palloc'd so "padding bytes [are] zeroed"; `:206-211` new `registered_buffers` slots zeroed "because they are included in WAL data".
  - `src/backend/access/transam/xlog.c:7111`: `MemSet(&checkPoint, 0, sizeof(checkPoint))` before filling the checkpoint record.
  - `src/backend/access/transam/xlogutils.c:145`: "we currently assume xl_invalid_page_key contains no padding" for a `HASH_BLOBS` key (`:142`).
  - `src/backend/storage/smgr/md.c:102-109`: `INIT_MD_FILETAG` memsets the `FileTag` before setting fields; it is the key of the `HASH_BLOBS` pending-fsync table at `src/backend/storage/sync/sync.c:150-156`. `src/include/storage/relfilelocator.h:54-56` states `RelFileLocator` "*must not*" have padding because it is used in hash keys.
  - `src/backend/access/transam/slru.c:159-161`: `INIT_SLRUFILETAG` memsets its `FileTag` the same way.
  - `src/backend/access/common/heaptuple.c:28-33`: "we have to require that alignment padding bytes be zero"; `:1135-1138` `heap_form_tuple` allocates the tuple with `palloc0`.
  - Areas reached: B (md.c, sync.c), C (xlogrecord.h, xloginsert.c, xlog.c, xlogutils.c), D (slru.c), E (heaptuple.c).
- **Check:** each struct that is logged, written or hashed as raw bytes is zero-filled (`MemSet`, `memset`, `palloc0`, `= {0}`) before its fields are set, or a comment states it has no padding. A violation is a stack struct filled field by field and then logged or used as a `HASH_BLOBS` key.
- **Applies when:** structs are serialised by raw copy or compared byte-wise.
- **Don't apply when:** each field is serialised individually, or keys use a field-wise hash and compare function.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-TYP-007: Derive page geometry and every page-size-dependent limit from `BLCKSZ` and the header and entry sizes, never from a literal byte count.

- **Rationale:** the block size is a build-time option. Limits written as expressions stay correct for every configured size, and putting the ID-to-page mapping in one inline function and one modulo macro per store means a change to the block or entry size reaches every user at once. The `int64` page number leaves room for 64-bit IDs.
- **Evidence:**
  - `src/backend/access/transam/clog.c:63-67`: `CLOG_XACTS_PER_PAGE (BLCKSZ * CLOG_XACTS_PER_BYTE)`; `:83-91` `TransactionIdToPage` returning `int64` and the `TransactionIdToPgIndex`/`Byte`/`BIndex` macros.
  - `src/backend/access/transam/subtrans.c:54-67`: `SUBTRANS_XACTS_PER_PAGE (BLCKSZ / sizeof(TransactionId))` and the same helper pair.
  - `src/backend/access/transam/commit_ts.c:61-79`: `COMMIT_TS_XACTS_PER_PAGE` from `BLCKSZ / SizeOfCommitTimestampEntry`, which excludes struct padding.
  - `src/include/access/htup_details.h:755`: `MaxHeapTupleSize (BLCKSZ - MAXALIGN(SizeOfPageHeaderData + sizeof(ItemIdData)))`; `:770` the per-page tuple count from `BLCKSZ`.
  - `src/include/access/nbtree.h:165-169`: `BTMaxItemSize` from `BLCKSZ`, `SizeOfPageHeaderData`, `ItemIdData` and `BTPageOpaqueData`; `:1133-1134` `BTGetTargetPageFreeSpace` as `BLCKSZ * (100 - fillfactor) / 100`.
  - `src/backend/access/nbtree/nbtdedup.c:358`, `:422`: free-space targets `BLCKSZ / 16` and `BLCKSZ / 24`; `src/backend/access/nbtree/nbtsort.c:669`; `src/backend/access/nbtree/nbtinsert.c:1748` copies a page with `BLCKSZ`.
  - Areas reached: D (clog.c, subtrans.c, commit_ts.c), E (htup_details.h), F (nbtree.h, nbtdedup.c, nbtsort.c, nbtinsert.c).
- **Check:** search space accounting for byte-count literals; each should be an expression of `BLCKSZ` and struct sizes, and page arithmetic for a store should go through its `*_PER_PAGE` constant and `...ToPage`/`...ToEntry` helpers. A violation is a hard-coded 8192 or a fraction of it, or page arithmetic written out at a call site.
- **Applies when:** storage units are configurable at build time, or fixed-size records are packed into fixed-size pages.
- **Don't apply when:** the size is fixed by an external format.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-TYP-008: Give an index's on-disk format a magic number and version in its metapage, reject versions outside the supported range, keep code paths for every supported older version, and upgrade the metapage in place inside the critical section of the next write that touches it.

- **Rationale:** pg_upgrade keeps old indexes, so new code must accept old formats without a rebuild. Metapage-only upgrades (version 2 to 3) are done lazily by the next writer, which spreads the cost and needs no separate pass; changes that would need every page rewritten (version 4's heap-TID key space) are kept as alternative code paths until a REINDEX.
- **Evidence:**
  - `src/include/access/nbtree.h:125-153`: version history comment ("metapage will be automatically upgraded to version 3 on the first insert"); `BTREE_MAGIC`, `BTREE_VERSION 4`, `BTREE_MIN_VERSION 2`, `BTREE_NOVAC_VERSION 3`.
  - `src/backend/access/nbtree/nbtpage.c:155-169`: magic checked, and any version outside [MIN, current] raises `ERRCODE_INDEX_CORRUPTED`.
  - `src/backend/access/nbtree/nbtinsert.c:1309-1311`, `:2552-2553`; `src/backend/access/nbtree/nbtpage.c:277-278`, `:461-462`, `:2697-2699`: "upgrade meta-page if needed" (`btm_version < BTREE_NOVAC_VERSION`) inside each metapage-writing critical section.
  - `src/backend/access/nbtree/nbtinsert.c:854`, `:922`: insert-location search branches on `itup_key->heapkeyspace` (version 4) versus the version 2/3 path.
  - Area reached: F only.
- **Check:** every metapage reader validates magic and version range; every metapage writer upgrades an old version before logging; code that depends on a newer format tests the version (or a flag derived from it). A violation is code that assumes the newest format unconditionally.
- **Applies when:** persistent data outlives the code version that wrote it.
- **Don't apply when:** data is always rebuilt on upgrade.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TYP-009: Split a shared flag word by owner (system versus access-method-private, caller-visible versus internal) and check the split with a mask.

- **Rationale:** access methods and internal code can add flags without colliding with caller-visible bits, and callers cannot pass internal bits.
- **Evidence:**
  - `src/include/access/skey.h:108-114`: "sk_flags bits 0-15 are reserved for system-wide use ... Bits 16-31 are reserved for use within individual index access methods"; `src/include/access/nbtree.h:1104-1106` the B-tree's `SK_BT_*` flags start at `0x00010000`.
  - `src/include/access/tableam.h:47-75`: `ScanOptions` values written as `1 << n`; `:84-94` `SO_INTERNAL_FLAGS` "shouldn't be passed by callers"; `:921-922` `table_beginscan_common` asserts no internal flag came from the caller.
  - `src/include/access/nbtree.h:460`: the B-tree claims the AM-reserved index tuple bit as `INDEX_ALT_TID_MASK INDEX_AM_RESERVED_BIT`.
  - Areas reached: G (skey.h, tableam.h), F (nbtree.h); two areas, so local.
- **Check:** does a new flag fall inside its owner's range? Is any caller-facing flag argument masked or asserted against the internal bits? A violation is an AM flag in the system range, or an internal flag accepted from callers unchecked.
- **Applies when:** several parties add flags to one shared bitmask.
- **Don't apply when:** the bitmask has a single owner.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## MAC: Macros and preprocessor

### PGSTORE-MAC-001: Write helpers as `static inline` functions and keep a macro only where a function cannot do the job, saying why; write statement macros as `do { } while (0)`, put checks in expression macros with `AssertMacro` or `StaticAssertVariableIsOfTypeMacro`, and flag multiple evaluation.

- **Rationale:** inline functions type-check their arguments and evaluate them once. The macros that remain are the cases that need a header the defining file cannot include, accept more than one type, use the caller's local variables or stringification, or must be usable as an expression. Those macros are written to behave like one statement or one expression, check what they can, and warn when an argument is evaluated twice.
- **Evidence:**
  - `src/include/storage/bufpage.h:244-468`: page accessors are `static inline`; `:476-485` "These two require \"access/transam.h\", so left as macros", with `PageSetPrunable` as `do { } while (0)`; `:364-368` `PageGetSpecialPointer` kept as a comma expression that runs the validation function.
  - `src/include/storage/buf_internals.h:170-264`: tag and partition helpers inline; `src/include/storage/checksum_impl.h:137-141` `CHECKSUM_COMP` in `do { } while (0)`; `src/include/storage/bufmgr.h:388-397` inline functions hidden under `#ifndef FRONTEND`, with the reason.
  - `src/backend/access/transam/xlog.c:591-596`: `INSERT_FREESPACE` headed "Beware multiple evaluation!"; `:641-646` and `src/backend/access/transam/xlogreader.c:1714-1721` statement macros in `do { } while (0)`.
  - `src/include/access/xlogdefs.h:47`: `LSN_FORMAT_ARGS` begins with `StaticAssertVariableIsOfTypeMacro((lsn), XLogRecPtr)`; `src/include/access/xlog.h:114-118` `XLogArchivingActive()` asserts the setting combination with `AssertMacro`.
  - `src/include/access/htup_details.h:717-728`: "These are used with both HeapTuple and MinimalTuple, so they must be macros"; the header has 62 `static inline` functions. `src/backend/access/heap/heapam_visibility.c:141`, `:198` `SetHintBitsExt`/`SetHintBits` inline, with `:205-210` an exported wrapper.
  - `src/include/access/nbtree.h:575-577`: `BTreeTupleGetNAtts` is a macro "to avoid including rel.h"; `:1011-1019` `BTScanPosUnpin*` in `do { } while (0)`.
  - `src/backend/access/index/indexam.c:73-82`: `RELATION_CHECKS` as `do { } while (0)`; `:84-89` `SCAN_CHECKS` a comma expression of `AssertMacro`; `:91-103` `CHECK_*_PROCEDURE` report the callback name with `CppAsString`. `src/include/access/tupdesc.h:172-188` uses a helper macro only inside an inline function and `#undef`s it; `:243-253` `PinTupleDesc`/`ReleaseTupleDesc` in `do { } while (0)`.
  - Search: 22 `while (0)` statement macros in `src/include/access` and `src/include/storage`.
  - Areas reached: A (bufpage.h, buf_internals.h, checksum_impl.h, bufmgr.h), C (xlog.c, xlogreader.c, xlogdefs.h, xlog.h), E (htup_details.h, heapam_visibility.c), F (nbtree.h), G (indexam.c, tupdesc.h).
- **Check:** each function-like macro has a reason it is not an inline function; statement macros use `do { } while (0)`; expression macros use `AssertMacro`, not `Assert`; macros that evaluate an argument twice say so; arguments are parenthesised. A violation is a new single-type macro accessor where an inline function would do, a bare `{ }` macro, or unflagged double evaluation.
- **Applies when:** the C dialect has `static inline`.
- **Don't apply when:** the macro must be generic over types, expand to a declaration, or appear in a constant expression.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGSTORE-MAC-002: Keep a plug-in registry in one X-macro list header with no include guard, and expand it with a locally defined macro wherever an enum, table or name list is needed.

- **Rationale:** the order of entries is the on-disk resource manager ID, so every derived table must come from one list; adding a column or a consumer cannot make them disagree.
- **Evidence:**
  - `src/include/access/rmgrlist.h:16`: "there is deliberately not an #ifndef RMGRLIST_H here"; `:18-25` entry order defines the IDs stored in WAL, new entries go at the end, changes may need an `XLOG_PAGE_MAGIC` bump.
  - `src/include/access/rmgr.h:22-31`: `PG_RMGR` defined to emit `symname,` to build the `RmgrIds` enum, then `#undef`.
  - `src/backend/access/transam/rmgr.c:46-52`: `PG_RMGR` redefined to emit `RmgrData` initialisers, "must be kept in sync with RmgrData definition".
  - Area reached: C only (the other X-macro lists in the tree belong to runtime infrastructure).
- **Check:** every table indexed by the registry ID is generated from the list header; no hand-written parallel array exists. A violation is a second list of rmgr names or IDs.
- **Applies when:** several parallel tables (enum, names, function pointers) must stay in step.
- **Don't apply when:** there is only one table.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGSTORE-MAC-003: Declare assert-only checking functions under `#ifdef USE_ASSERT_CHECKING` in the header with a no-op macro in the `#else`, so call sites need no `#ifdef`, and give them no return value.

- **Rationale:** expensive self-checks run only in assert builds while callers stay unconditional and readable; a production build pays nothing. With no return value, no production code can come to depend on the check.
- **Evidence:**
  - `src/include/access/transam.h:358-362`: `AssertTransactionIdInAllowableRange` with `#define ... ((void)true)` in the `#else`; defined at `src/backend/access/transam/varsup.c:657-704`, which "intentionally does not expose a return value, to avoid code being introduced that depends on the return value".
  - `src/include/access/slru.h:230-234`: `SlruPagePrecedesUnitTests` with a `do {} while (0)` stub; defined under the same `#ifdef` at `src/backend/access/transam/slru.c:1663-1757`; called unguarded at `src/backend/access/transam/clog.c:832`, `subtrans.c:265`, `multixact.c:1829`, `commit_ts.c:580`.
  - Search: these are the only two `#ifdef USE_ASSERT_CHECKING ... #else #define` stubs in `src/include/access`, `src/include/storage` and the in-scope backend directories; other areas call assert-only checkers inside `Assert(...)` or guard the call (`src/include/storage/bufmgr.h:287-289` declares `AssertBufferLocksPermitCatalogRead` with no stub).
  - Area reached: D only.
- **Check:** `rg -n "USE_ASSERT_CHECKING" src/include/access/`: each guarded extern checker has an `#else` no-op macro. A violation is a call site wrapped in its own `#ifdef`, or a debug-only function whose result production code uses.
- **Applies when:** debug-only checks are called from many places.
- **Don't apply when:** the check is one line, where a plain `Assert` is enough, or it is a boolean checker naturally called inside `Assert(...)`.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGSTORE-MAC-004: Write debug-logging macros so the logging code is always compiled and only guarded by a constant `if`, so disabled debug output cannot silently rot.

- **Rationale:** code hidden by `#ifdef` stops compiling unnoticed; a constant condition keeps it type-checked at no run-time cost when disabled.
- **Evidence:**
  - `src/include/storage/aio_internal.h:366-376`: why AIO's verbose logging is a build-time switch (`PGAIO_VERBOSE`); `:378-394` `pgaio_debug` "intentionally still compiles the code, guarded by a constant if (0), if verbose logging is disabled".
  - `src/include/storage/aio_internal.h:396-406`: `pgaio_debug_io` builds on it with a fixed prefix format.
  - `src/backend/storage/aio/aio.c:395-397`, `src/backend/storage/aio/aio_callback.c:103-106`: used for every state change and callback (18 uses across `aio.c`, `aio_callback.c` and `method_worker.c`).
  - Exception: the older `DO_DB` in `src/backend/storage/file/fd.c:176-186` expands to `((void) 0)` when `FDDEBUG` is off.
  - Area reached: B only (the AIO subsystem).
- **Check:** debug macros expand to `do { if (FLAG) ... } while (0)` rather than to nothing under `#ifndef`. A violation is a debug macro whose disabled form drops its arguments.
- **Applies when:** verbose debug logging is normally off.
- **Don't apply when:** the debug code depends on symbols that only exist in debug builds.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### PGSTORE-MAC-005: Give option structs named arguments with a variadic macro that wraps a compound literal, `Foo(.name = ..., .size = ...)`, and let the callee treat zeroed fields as "use the default".

- **Rationale:** registration calls take many optional fields. Designated initialisers make each argument self-labelling, and fields left out are zeroed, which the callee treats as the default (a tranche id of 0 gets a new tranche).
- **Evidence:**
  - `src/include/access/slru.h:216-219`: `SimpleLruRequest(...)` expands to `SimpleLruRequestWithOpts(&(SlruOpts){__VA_ARGS__})`; used at `src/backend/access/transam/clog.c:812-826`, `subtrans.c:246`, `multixact.c:1795`, `:1810`, `commit_ts.c:551`.
  - `src/backend/access/transam/slru.c:284-294`: zero tranche ids replaced by newly allocated tranches.
  - `src/include/access/xlogreader.h:117`: `XL_ROUTINE(...)` as `&(XLogReaderRoutine){__VA_ARGS__}`; used at `src/backend/access/transam/xlog.c:1078` and `src/backend/access/transam/twophase.c:1426-1428`.
  - Hook shape: the shared-memory request macro `ShmemRequestStruct` (runtime infrastructure) has the same form and is called that way across the engine, e.g. `src/backend/access/transam/varsup.c:49-52`, `src/backend/storage/buffer/buf_init.c:76`, `src/backend/storage/aio/aio_init.c:146`.
  - Areas reached: D (slru.h, slru.c and the SLRU clients), C (xlogreader.h, xlog.c); calls to the infrastructure macro elsewhere do not count, so local.
- **Check:** look for options-like calls with long positional argument lists, and for callees that give zeroed fields a meaning. A violation is a positional options call where a named-argument macro exists, or a callee that treats zero as a real setting.
- **Applies when:** C99 or later, with calls that have many optional parameters.
- **Don't apply when:** the function has two or three required arguments.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

## PRT: Portability and configuration

### PGSTORE-PRT-001: Confine each optional platform facility to the module that owns it, behind a configure-time `USE_*`/`HAVE_*` symbol and a project macro or wrapper that becomes a no-op or fallback when the facility is absent, so callers need no `#ifdef`.

- **Rationale:** prefetch advice, direct I/O, flush hints, fsync variants and SIMD checksums exist only on some builds. Keeping the `#ifdef` inside the buffer and file layers lets the storage manager, the buffer manager's callers and the sync code be written once.
- **Evidence:**
  - `src/backend/storage/buffer/localbuf.c:65-70`, `:96-103`: `PrefetchLocalBuffer` "No-op if prefetching isn't compiled in", with `#ifdef USE_PREFETCH` around `smgrprefetch`; `src/backend/storage/buffer/bufmgr.c:727-737` the same in `PrefetchSharedBuffer`, and `:780-786` the header documents the no-prefetch result.
  - `src/backend/storage/aio/read_stream.c:891-904`: read-ahead advice enabled only `#ifdef USE_PREFETCH`.
  - `src/backend/storage/page/checksum.c:39-46`, `:51-64`: `USE_AVX2_WITH_RUNTIME_CHECK` picks an AVX2 body at first call through a function pointer initialised to a chooser, with a portable fallback.
  - `src/include/storage/fd.h:88-92`: `FILE_POSSIBLY_DELETED` folds platform errno differences; used at `src/backend/storage/smgr/md.c:692-693`, `:1866-1867` and `src/backend/storage/sync/sync.c:444`. `src/include/storage/fd.h:101-124`: `PG_O_DIRECT` maps to `O_DIRECT`, an emulation flag, or 0; `md.c:181-182` just ORs it in.
  - `src/backend/storage/file/fd.c:537-541`: `pg_flush_data` "compile all alternatives that are supported on the current platform, to find portability problems more easily"; `:389-434` `pg_fsync` chooses writethrough or plain fsync.
  - Exceptions: callers that keep extra state for a facility fence that state too (`src/backend/access/heap/heapam.c:177-189`, `:8243`, `:8369` index-delete prefetch bookkeeping under `USE_PREFETCH`), and the WAL sync-method code tests `O_SYNC`/`O_DSYNC` itself (`src/backend/access/transam/xlog.c:178-186`, `:8862-8866`).
  - Areas reached: A (localbuf.c, bufmgr.c, read_stream.c, checksum.c), B (fd.h, fd.c, md.c, sync.c); the heap and WAL code have the exceptions above, so local.
- **Check:** `#ifdef USE_*`/`HAVE_*` blocks sit inside the module that owns the facility, and its interface is the same whether the symbol is defined or not. A violation is `#ifdef WIN32` or raw `O_DIRECT` in the storage manager, or a caller wrapping a call to a wrapper that already degrades to a no-op.
- **Applies when:** a feature depends on the OS, CPU or build options.
- **Don't apply when:** the feature is mandatory on every supported platform.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRT-002: Define the on-disk codes for optional libraries in every build, gate only the library calls with `#ifdef USE_<LIB>`, and fail with "not supported by this build" when a build meets a code it cannot handle.

- **Rationale:** WAL written by a build with LZ4 must be recognised, and refused clearly, by one without it; the format cannot depend on build options.
- **Evidence:**
  - `src/include/access/xlogrecord.h:160-163`: `BKPIMAGE_COMPRESS_PGLZ/LZ4/ZSTD` defined unconditionally.
  - `src/backend/access/transam/xloginsert.c:814-828`, `:1059-1079`: `#ifdef USE_LZ4` ... `#else elog(ERROR, "LZ4 is not supported by this build")`, the same for zstd.
  - `src/backend/access/transam/xlogreader.c:2136-2165`: restoring a full-page image reports "compressed with %s not supported by build" and returns failure.
  - `src/include/access/xlog.h:89-100`: the default method for `wal_compression=on` is chosen from what is compiled in, while the `WalCompression` enum members exist in every build.
  - Area reached: C only (TOAST compression has the same shape but is outside the set).
- **Check:** format constants and enum members exist regardless of configuration; `#ifdef` blocks wrap only calls into the library and always have an `#else` that reports the missing feature. A violation is an enum member or flag that exists only under `#ifdef`.
- **Applies when:** optional dependencies affect a persistent or exchanged format.
- **Don't apply when:** the option affects only in-process behaviour.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## INV: Invariants and assertions

### PGSTORE-INV-001: Open each function with `Assert`s of the preconditions its header comment states: the lock held and its mode (`LWLockHeldByMeInMode`, `BufferIsLockedByMeInMode`), being inside a critical section, the calling process, the page kind and state, and which argument combinations are legal.

- **Rationale:** the header comment tells callers the contract; the entry assertion turns it into a check that runs in every assert-enabled build (the whole test suite) and fails at the boundary where the contract was broken, at no release-build cost. Lock preconditions in particular are invisible at call sites.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:3167-3168,3189-3190`: `MarkBufferDirty` comment "Buffer must be pinned and exclusive-locked", then `Assert(BufferIsPinned(buffer))` and `Assert(BufferIsLockedByMeInMode(buffer, BUFFER_LOCK_EXCLUSIVE))`.
  - `src/backend/storage/page/bufpage.c:473,486`: `compactify_tuples` "Callers must ensure that nitems is > 0", then `Assert(nitems > 0)`.
  - `src/backend/storage/buffer/freelist.c:508,516`: "ring_size_kb must not be negative", then `Assert(ring_size_kb >= 0)`.
  - `src/backend/storage/aio/read_stream.c:330-336`: "This should only be called with a pending read", with asserts on the pending read and the pin limit.
  - `src/backend/storage/aio/aio_io.c:158-161`, `src/backend/storage/aio/aio_target.c:66-67`: handle state, ownership and target asserted at entry.
  - `src/backend/access/transam/xloginsert.c:263-270`: a registered buffer must be dirty and exclusively or share-exclusively locked; `:1297-1298` `Assert(CritSectionCount > 0)` ("Shared buffers should be modified in a critical section").
  - `src/backend/access/transam/xlog.c:2339-2340`: `XLogWrite` asserts it runs in a critical section.
  - `src/backend/access/transam/xlogreader.c:2212-2216`, `src/backend/access/transam/xlogprefetcher.c:358`: `Assert(AmStartupProcess() || !IsUnderPostmaster)` for replay-only code.
  - `src/backend/access/transam/xlogutils.c:535-536`: `Assert(InRecovery)` before extending a relation without the extension lock.
  - `src/backend/access/transam/slru.c:394,402`, `:547,556`, `:698,709`: "Bank lock must be held at entry, and will be held at exit", then `Assert(LWLockHeldByMeInMode(..., LW_EXCLUSIVE))`; `src/backend/access/transam/clog.c:667,679-681` the same for `TransactionIdSetStatusBit`.
  - `src/backend/access/heap/visibilitymap.c:173,290`, `src/backend/access/heap/heapam_visibility.c:215-220` (with the reason), `src/backend/access/heap/pruneheap.c:890`: `Assert(BufferIsLockedByMeInMode(..., BUFFER_LOCK_EXCLUSIVE))`; these are all four `BufferIsLockedByMeInMode` uses in `access/heap/` (rg count).
  - `src/backend/access/nbtree/nbtinsert.c:1149-1161`: `_bt_insertonpg` asserts child buffer iff internal page, attribute counts, no posting tuple, MAXALIGNed size, no incomplete split.
  - `src/backend/access/nbtree/nbtsearch.c:358-359`: "Requesting nextkey semantics while using scantid seems nonsensical", `Assert(!key->nextkey || key->scantid == NULL)`.
  - `src/backend/access/nbtree/nbtpage.c:2141-2143`: `_bt_mark_page_halfdead` asserts a non-rightmost, non-root, live, empty leaf; `src/backend/access/nbtree/nbtdedup.c:438-440` empty state, base not a pivot.
  - `src/backend/access/common/relation.c:52`: lock mode range; `src/backend/access/index/indexam.c:266` valid snapshot, `:375-376` key counts unchanged on rescan, `:450` MVCC-like snapshot for restrpos.
  - `src/include/access/tableam.h:1101-1102`: scan direction; `:1144-1145` "Ensure table_beginscan_tidrange() was used".
  - Exception: some stated preconditions are not asserted, e.g. `src/backend/access/transam/commit_ts.c:255` ("Caller must hold the correct SLRU bank lock") has no lock assertion in `TransactionIdSetCommitTs`.
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** for each "must"/"caller must hold"/"should only be called" in a function comment, find the matching `Assert` at the top of the body. A violation is a documented precondition with no assertion, or a lock assertion with no comment saying what the caller holds.
- **Applies when:** the project has an assert-enabled build that its tests run against, and functions depend on locks, modes or calling context set up by callers.
- **Don't apply when:** the precondition cannot be checked cheaply; or users can break it from SQL or input data, which needs a runtime error instead (see PGSTORE-INV-005).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-002: Put checks that cost more than a comparison, including cross-checks that recompute a result by an independent route and compare, in validator functions or blocks compiled only under `USE_ASSERT_CHECKING`, and mark variables used only there `PG_USED_FOR_ASSERTS_ONLY`.

- **Rationale:** an `Assert` vanishes in release builds but the loop that feeds it does not; wrapping the whole block (and declaring validators only under the guard) keeps release builds free of the cost and of unused-function warnings. Duplicated logic (encode and decode, reserve and copy, fast and full predicate, cache and source) is a known hazard, and recomputing one side catches drift where it happens rather than far downstream.
- **Evidence:**
  - `src/backend/storage/page/bufpage.c:491-508`: a loop verifying the caller's `presorted` claim, under the guard.
  - `src/backend/storage/aio/read_stream.c:338-363`: queue and forwarded-buffer consistency loops under the guard.
  - `src/backend/storage/buffer/bufmgr.c:8546-8567`: "The encoding is complicated enough to warrant cross-checking it against the decode function", decode and compare under the guard; `:8341` `PG_USED_FOR_ASSERTS_ONLY`; `:2678-2685` final victim-buffer checks.
  - `src/backend/access/transam/xlog.c:1189-1195`: "Check that the conversions ... work consistently in both directions", three asserts; `:2979-2984` `Assert(!XLogNeedsFlush(record))` after `XLogFlush` to keep duplicated checks consistent; `:2612-2630` atomic re-reads of write/flush/insert positions under the guard.
  - `src/backend/access/transam/xloginsert.c:1404-1415`: under the guard, the largest assembled record must be decodable by the reader; `:291-307` a duplicate-registration loop under the guard.
  - `src/backend/access/transam/xlogreader.c:1992-1993`: decoded size never exceeds the precomputed bound.
  - `src/backend/access/heap/pruneheap.c:735-745`: "We should now have processed every tuple exactly once", loop under the guard; `:1377-1395` the prune result cross-checked against `heap_page_is_all_visible`, which `src/include/access/heapam.h:470-476` declares and `src/backend/access/heap/vacuumlazy.c:3572-3599` defines only under the guard; `pruneheap.c:2285-2292` `page_verify_redirects`; `:2130,2145` `PG_USED_FOR_ASSERTS_ONLY`.
  - `src/backend/access/heap/heapam.c:68-73,3340-3342`: lock-protocol checkers declared and called only under the guard.
  - `src/backend/access/nbtree/nbtdedup.c:30-32,1076-1078`: `_bt_posting_valid` declared and defined only under the guard and called only inside `Assert` (`:694`, `:900` and four more); `:69` `PG_USED_FOR_ASSERTS_ONLY`; `src/backend/access/nbtree/nbtreadpage.c:109,3671` `_bt_verify_keys_with_arraykeys` likewise, called in `Assert` at `:2197,2507`.
  - `src/backend/access/nbtree/nbtpage.c:3114`: a guarded block verifying the safexid ordering assumed elsewhere.
  - `src/include/access/tupdesc.h:200-204` with `src/backend/access/common/tupdesc.c:125-155`: `TupleDescCompactAttr` calls `verify_compact_attribute` under the guard, which rebuilds the cached entry and asserts `memcmp` equality.
  - `src/backend/access/index/genam.c:340-341`: "assert tableam agrees that all items are deletable".
  - Debug check under another switch: `src/backend/access/transam/generic_xlog.c:250-262` re-applies the computed delta under `WAL_DEBUG` and raises ERROR on mismatch.
  - Areas reached: A, C, E, F, G.
- **Check:** look for loops, helper calls or re-reads of shared state whose only purpose is feeding `Assert`; they must be inside `#ifdef USE_ASSERT_CHECKING`, with validators declared under the same guard and having no release caller. Where two routines must stay in step, one should assert the other's result. A violation is a costly loop in a plain `Assert` argument, an assert-only helper compiled into release builds, or duplicated logic with no cross-check.
- **Applies when:** an invariant is cheap to state but costly to verify, or the same quantity is computed in two places, and an assert-enabled build exists.
- **Don't apply when:** the check guards against corrupt input and must run in production; or the verification would change behaviour (take locks, do I/O the production path does not).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-INV-003: Tie compile-time layout assumptions and parallel tables together with `StaticAssertDecl` placed beside the definitions they constrain, with a message naming what must stay in sync.

- **Rationale:** a page size, bit budget or added enum member that breaks an assumption fails the build instead of corrupting data at run time, and the message tells the person who broke it what to fix.
- **Evidence:**
  - `src/include/storage/bufpage.h:510-518`: `BLCKSZ` must be a multiple of `sizeof(size_t)`, kept in the header "to make sure that StaticAssertDecl() works across various combinations of platforms and compilers".
  - `src/include/storage/buf_internals.h:54-55,130-133,146-147`: the buffer-state bit fields must fit in 64 bits and hold `MAX_BACKENDS` and `BM_MAX_USAGE_COUNT`.
  - `src/backend/storage/page/itemptr.c:23-24`: `ItemPointerData` must be exactly 6 bytes.
  - `src/backend/storage/buffer/bufmgr.c:8502-8505`: readv error encoding must fit `PGAIO_RESULT_ERROR_BITS`.
  - `src/backend/storage/aio/aio.c:92-93`: "io_method_options out of sync with pgaio_method_ops_table"; `src/include/storage/aio.h:204-205` `PGAIO_HCB_MAX` must fit `PGAIO_RESULT_ID_BITS`; `src/include/storage/aio_types.h:117-122` result bit widths sum to 32 and the struct is 8 bytes.
  - `src/backend/storage/smgr/md.c:75-76`: "RELSEG_SIZE must fit in an integer".
  - `src/backend/access/transam/clog.c:310-311`: group-update threshold must not exceed the PGPROC cached-subxid count.
  - `src/include/access/htup_details.h:480-481`, `src/backend/access/heap/heapam.c:8719-8720`, `src/backend/access/heap/vacuumlazy.c:3306-3307`: speculative-token constant, element size, power-of-two prefetch size.
  - `src/include/access/nbtree.h:473-474`: "BT_OFFSET_MASK can't fit INDEX_MAX_KEYS".
  - `src/backend/access/table/tableam.c:470-471`: `MaxBlockNumber` bound for the parallel-scan block arithmetic.
  - Search: 23 `StaticAssertDecl`/`StaticAssertStmt` uses in 17 in-scope files under the storage, transam, heap, nbtree, table, index and common directories and their headers.
  - Areas reached: A, B, D, E, F, G.
- **Check:** every array indexed by an enum, every bit-packing scheme and every assumption about type sizes or `BLCKSZ` divisibility has an adjacent static assertion whose message names both sides. A violation is parallel tables indexed by the same enum, or a hand-packed bit layout, with no size check.
- **Applies when:** layout or table sizes depend on build-time constants or on several definitions agreeing.
- **Don't apply when:** the value is only known at run time (use a runtime check), or the relationship can be expressed by construction (one table).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-INV-004: Mark state that is changed without WAL as a hint where it is defined, set a "known good" hint only when it is provably durable, change it only through the hint-bit buffer API, verify it before relying on it, treat clearing it as always safe, and mask it in the rmgr's WAL consistency-check routine.

- **Rationale:** hints can be lost in a crash, reset by a racing update, or differ between primary and standby. A wrongly set hint gives wrong answers while a missing one only costs a recheck, so hints are designed to be safe to lose; routing writes through the hint API respects the checksum and locking rules, and masking stops consistency checking from reporting false mismatches.
- **Evidence:**
  - `src/include/storage/bufpage.h:205-211`: `PD_HAS_FREE_LINES` "should be considered a hint rather than the truth, since changes to it are not WAL-logged"; `PD_PAGE_FULL` "just a hint"; `:167` `pd_prune_xid` "is a hint field".
  - `src/backend/storage/page/bufpage.c:279-283`: "the hint is wrong, so reset it"; `:1011-1029` "Since this is just a hint, we must confirm..." and "The hint is wrong, but we can't clear it here since we don't have the ability to mark the page dirty".
  - `src/backend/storage/buffer/README:63-81`: hint bits may be set under a share-exclusive lock through `BufferBeginSetHintBits`/`BufferFinishSetHintBits`/`BufferSetHintBits16`; they are only hints, so losing one to a conflicting update does no harm.
  - `src/backend/access/common/bufmask.c:46-62`: `mask_page_hint_bits` masks `pd_prune_xid`, `PD_PAGE_FULL` and `PD_HAS_FREE_LINES` "since they can be set without emitting any WAL".
  - `src/backend/access/heap/heapam_visibility.c:115-125`: a committed hint only when the commit record is flushed first; "We can always set hint bits when marking a transaction aborted"; enforced at `:153-165` ("not flushed and no LSN interlock, so don't set hint").
  - `src/backend/access/heap/pruneheap.c:1936-1949`: a page is not marked all-visible unless the tuple is hinted xmin-committed, "See SetHintBits".
  - `src/backend/access/heap/heapam_xlog.c:1389,1403-1415`: `heap_mask` masks the page hints and the tuple commit hint bits.
  - `src/backend/access/nbtree/nbtinsert.c:704-709`: `ItemIdMarkDead` and `BTP_HAS_GARBAGE` set between `BufferBeginSetHintBits` and `BufferFinishSetHintBits`; `src/backend/access/nbtree/nbtutils.c:356-379` `_bt_killitems` the same, "BTP_HAS_GARBAGE flag, which is likewise just a hint".
  - `src/backend/access/nbtree/nbtree.c:1692-1700`: clearing `btpo_cycleid` "like a hint-bit update because there's no need to WAL-log it", `MarkBufferDirtyHint`.
  - `src/backend/access/nbtree/nbtxlog.c:1088-1116`: `btree_mask` masks page hints, leaf LP flags, `BTP_HAS_GARBAGE` ("just an un-logged hint bit"), `BTP_SPLIT_END` and the cycle ID, each with its reason.
  - Areas reached: A, E, F.
- **Check:** for each field written without WAL, its definition says "hint", readers do not depend on it for correctness (or verify it first), writes go through the hint API, a "known good" value is set only after durability is proven, and the rmgr mask function blanks it. A violation is an unlogged write that is not masked, a masked field that is actually logged, or a reader trusting a hint without confirming it.
- **Applies when:** some state is cached on pages for speed, can be recomputed from primary data and is not crash-safe.
- **Don't apply when:** every change is logged, or the state is primary data.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-005: Check API misuse with an `elog(ERROR)` that fires in production builds, and internal consistency with `Assert`.

- **Rationale:** a caller breaking the contract of a shared facility should get a clean error, not silent corruption in a release build; internal invariants of the module itself are cheap to check in assert builds and assumed elsewhere.
- **Evidence:**
  - `src/backend/storage/aio/aio.c:198-199`: "API violation: Only one IO can be handed out"; `:1093-1094` nested batch mode; `:258` release in unexpected state.
  - `src/backend/storage/aio/aio_callback.c:91-96`: `Assert(cb_id <= PGAIO_HCB_MAX)` for the internal bound, then `elog(ERROR)` for out-of-range IDs and callbacks without a completion function.
  - `src/backend/storage/smgr/md.c:885-886,1102-1103`: "read/write crosses segment boundary".
  - `src/backend/storage/buffer/bufmgr.c:3178-3179`: "bad buffer ID" before the internal `Assert`s at `:3189-3190`.
  - `src/backend/access/transam/xloginsert.c:155-164`: `XLogBeginInsert` asserts its internal state is empty, then raises ERROR if called during recovery or twice; `:487-488` "XLogBeginInsert was not called"; `:423` "no block with id %d registered".
  - `src/backend/access/heap/visibilitymap.c:170-173,287-290`: "wrong buffer passed to visibilitymap_clear/set" as ERROR, then the lock precondition as `Assert`.
  - `src/backend/access/index/indexam.c:101-105`: `CHECK_SCAN_PROCEDURE` raises ERROR when an AM lacks a required callback.
  - Internal checks as asserts: `src/backend/storage/aio/aio_io.c:158-161`, `src/backend/storage/smgr/smgr.c:313`.
  - Areas reached: A, B, C, E, G.
- **Check:** externally callable entry points test caller-controlled preconditions (wrong handle, wrong order of calls, out-of-range IDs) with a production check; internal helpers use asserts. A violation is an `Assert` as the only guard against a documented caller mistake at a module boundary.
- **Applies when:** a library-style subsystem is used by many callers, including extensions.
- **Don't apply when:** the check is too expensive for production (gate it under `USE_ASSERT_CHECKING`, see PGSTORE-INV-002).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-INV-006: Stamp every page a logged action changed with the end position returned by the insert call, and never stamp an all-zeros page.

- **Rationale:** the page LSN is what the buffer manager compares against flushed WAL before writing the page (WAL before data), and what redo compares to skip records already applied; setting it on a new all-zeros page would make the page look initialised.
- **Evidence:**
  - `src/backend/access/transam/README:407-418`: each page is marked with the LSN of the latest record affecting it, and WAL must be flushed up to it before the page is written.
  - `src/backend/access/transam/xloginsert.c:1386-1389`, `src/backend/access/transam/generic_xlog.c:399-409`: `PageSetLSN` on every registered page with the returned position.
  - `src/backend/access/transam/xloginsert.c:1210-1217`, `:1265-1274`: "The page may be uninitialized. If so, we can't set the LSN because that would corrupt the page"; `:1360-1368` "Completely empty pages are not WAL-logged ... We want the page to stay empty".
  - `src/backend/access/transam/xlogutils.c:408-415`: the same guard after restoring an image in redo.
  - `src/backend/access/heap/heapam.c:2180-2185`: insert stamps the heap page and the modified VM page with the returned `recptr` inside the critical section; 19 `PageSetLSN` calls in `heapam.c` (rg count).
  - `src/backend/access/nbtree/nbtinsert.c:1415-1419`: insert stamps metapage, child and target page; `:2088-2093` split stamps all four pages.
  - Areas reached: C, E, F.
- **Check:** after each insert call, every page registered in it gets `PageSetLSN` with the return value, guarded by `!PageIsNew` where the page may be empty. A violation is a registered page left with its old LSN, or an LSN taken from any other value.
- **Applies when:** a page store uses a write-ahead log with per-page sequence numbers.
- **Don't apply when:** the log does not cover pages (purely logical logs).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-007: Make redo idempotent by comparing the record's end position with the page LSN before applying a change, and restore a full-page image unconditionally.

- **Rationale:** recovery may replay records whose effect is already on disk; the LSN test skips them. An image is trusted over the page because it passed a CRC check while the page may be torn.
- **Evidence:**
  - `src/backend/access/transam/README:420-422`: a change is already applied "if the page LSN is >= the log entry's WAL location".
  - `src/backend/access/transam/xlogutils.c:444-447`: `if (lsn <= PageGetLSN(...)) return BLK_DONE; else return BLK_NEEDS_REDO`.
  - `src/backend/access/transam/xlogutils.c:293-300`: an image with `BKPIMAGE_APPLY` is restored "even if the page in the database appears newer".
  - `src/backend/access/transam/xlogrecovery.c:2516-2522`: the consistency check skips pages already ahead of the record.
  - `src/backend/access/heap/heapam_xlog.c:136`: heap redo applies a change only on `BLK_NEEDS_REDO` (21 such tests in the file, rg count).
  - `src/backend/access/nbtree/nbtxlog.c:142,177`: B-tree redo the same (10 tests in the file).
  - Areas reached: C, E, F.
- **Check:** each redo path either restores an image or obtains the page through the LSN test and applies an incremental change only when the test says it is needed. A violation is redo that applies an incremental change without the test.
- **Applies when:** replay may meet pages that already contain the change.
- **Don't apply when:** replay always starts from a known-empty state.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-008: Where a format carries the same fact twice (a flag and a length, a writer flag and the reader's mode, a stored size and the actual size), check both sides agree and fail hard when they don't.

- **Rationale:** a flag that disagrees with its length means a corrupt record or a writer/redo bug; catching it at the boundary stops it being misread as valid data.
- **Evidence:**
  - `src/backend/access/transam/xlogreader.c:1812-1827`: `BKPBLOCK_HAS_DATA` set iff `data_length > 0`, checked both ways; `:1849-1908` four cross-checks of hole flag, offset, length and compression.
  - `src/backend/access/transam/xlogutils.c:384-393`: PANIC if `BKPBLOCK_WILL_INIT` and the redo routine's zeroing mode disagree, either way.
  - `src/backend/access/transam/xlog.c:1405-1408`: PANIC if the bytes written differ from the space reserved.
  - `src/backend/access/transam/twophase.c:1389-1393`: the stored `total_len` must equal the file size, with `ERRCODE_DATA_CORRUPTED`.
  - `src/backend/access/nbtree/nbtpage.c:557-560,660-663`: the root page's level must match the level recorded in the metapage.
  - Areas reached: C, D, F.
- **Check:** for each pair of fields that encode the same fact, the decoder tests both directions; where a writer flag implies reader behaviour, the reader verifies the flag. A violation is a decoder that trusts a length without checking its flag, or vice versa.
- **Applies when:** a format or protocol encodes the same fact twice.
- **Don't apply when:** the redundancy can be removed instead (often better).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-INV-009: Keep version identifiers strictly increasing (a child timeline greater than its parent) and recheck that order wherever they are read.

- **Rationale:** monotonic timeline IDs let any reader detect WAL from a wrong history with a single comparison.
- **Evidence:**
  - `src/backend/access/transam/timeline.c:316`: `Assert(newTLI > parentTLI)`; `:172-175`, `:193-196` FATAL unless history IDs increase and stay below the child's.
  - `src/backend/access/transam/timeline.c:258-262`: new IDs are chosen so that "(result + 1) is not a known timeline".
  - `src/backend/access/transam/xlogreader.c:1343-1368`: the page TLI must never go backwards across successive pages.
  - `src/backend/access/transam/xlogrecovery.c:2373-2380`: a switch to a lower or unknown timeline in a checkpoint record PANICs.
  - Local: only the WAL area (C) has such a version sequence.
- **Check:** every reader of the version sequence verifies monotonicity, and allocation guarantees a fresh, larger ID. A violation is code that accepts a lower ID without error.
- **Applies when:** histories can fork and later be compared.
- **Don't apply when:** there is only ever one linear history.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-010: Write a set-once slot as "if it already holds the new value do nothing, else assert it was zero and store".

- **Rationale:** recovery and racing backends may write the same entry twice. Allowing an equal rewrite makes replay safe, and asserting the old value was zero catches a slot being changed from one valid value to another, which would corrupt the structure.
- **Evidence:**
  - `src/backend/access/transam/subtrans.c:110-120`: "we shouldn't ever be changing the xid from one valid xid to another valid xid", compare, `Assert(*ptr == InvalidTransactionId)`, store.
  - `src/backend/access/transam/multixact.c:869-875`, `:903-909`: "should already be set to the correct value, or not at all".
  - `src/backend/access/transam/clog.c:686-703`: the variant for a status with legal transitions: the recovery repeat is a no-op and only allowed transitions are asserted.
  - Local: the SLRU-backed transaction-status files (area D).
- **Check:** writes to persistent slots that are logically written once are guarded by a compare and an assertion on the old value. A violation is an unconditional overwrite with no check, or an assertion that fails on a legitimate replay repeat.
- **Applies when:** entries are logically written once, but writes may be replayed or raced.
- **Don't apply when:** entries are legitimately updated many times.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-011: Assert forbidden flag combinations before storing or acting on them, and note any external checker that relies on the same rule.

- **Rationale:** illegal bit combinations corrupt state silently; asserting them where they would be written keeps them off disk, and the cross-reference keeps checker and writer in step.
- **Evidence:**
  - `src/backend/access/heap/visibilitymap.c:162-164`: "Must never clear all_visible bit while leaving all_frozen bit set"; `:283-284` "Must never set all_frozen bit without also setting all_visible bit".
  - `src/backend/access/heap/hio.c:49-56`: no `HEAP_XMAX_COMMITTED` with `HEAP_XMAX_IS_MULTI`; "detected as corruption by the contrib/amcheck logic, so if you disable this assertion, make corresponding changes there".
  - `src/backend/access/heap/pruneheap.c:1258-1260`: all-frozen implies all-visible, and all-visible implies no LP_DEAD items.
  - `src/backend/access/heap/heapam_handler.c:253-261`: `update_indexes` consistent with the result and the tuple's HOT status.
  - `src/backend/access/transam/xloginsert.c:250-251`: "NO_IMAGE doesn't make sense with FORCE_IMAGE".
  - `src/backend/access/nbtree/nbtpage.c:372-373`: `btm_allequalimage` only with a version above `BTREE_NOVAC_VERSION`; `src/backend/access/nbtree/nbtpreprocesskeys.c:1105-1107` an array key flag never with the equality strategy at that point.
  - Areas reached: C, E, F.
- **Check:** where flags with dependent meanings are set or passed in, look for assertions on the legal combinations. A violation is setting a dependent flag with no check on its prerequisite.
- **Applies when:** several flags have implication or exclusion relationships.
- **Don't apply when:** the flags are independent.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-012: Treat every stored link followed to another item, page or record as possibly stale: bound-check the target, check its state, verify the reverse link or the identity match (xmin equals the prior xmax), and bound or detect loops.

- **Rationale:** pruning may free and reuse the slot a link points to, sibling links are the first thing damaged by torn writes or bugs, and a stale record can look valid after a torn WAL page; holding a pin is not enough. Cross-checking turns silent corruption or an infinite loop into an end of chain or a report.
- **Evidence:**
  - `src/backend/access/heap/README.HOT:171-181`: when following a HOT chain, be prepared for an unused, dead or redirected line pointer and "check that XMIN of the tuple matches the XMAX of the tuple we left"; checking this is "much more robust" than relying on the pin.
  - `src/include/access/htup_details.h:97-103`: the same rule for any `t_ctid` chain.
  - `src/backend/access/heap/pruneheap.c:1568-1581,1611-1616`: bounds, already-processed and xmin/priorXmax checks in `heap_prune_chain`; `:2412-2433` again in `heap_get_root_tuples`.
  - `src/backend/access/heap/heapam.c:1862-1867`, `:8622-8626`: the xmin check in `heap_get_latest_tid` and in index-deletion chain walking.
  - `src/backend/access/nbtree/nbtinsert.c:1917-1925`: split checks the right sibling's left link, else `ERRCODE_INDEX_CORRUPTED`.
  - `src/backend/access/nbtree/nbtpage.c:2566-2569`: unlink: "Its left link must point back to the target page"; `:2457-2467` the left-sibling walk invalidates a link that points to itself or a deleted page to keep the loop progressing.
  - `src/backend/access/nbtree/nbtsearch.c:2057-2064`: backward scan: "Without this check, we risk going into an infinite loop"; `:2017` at most four right hops.
  - `src/backend/access/transam/xlogreader.c:1178-1190`: a record's `xl_prev` must equal the previous record's position, guarding against "a stale but valid-looking WAL record".
  - Areas reached: C, E, F.
- **Check:** every loop that follows a stored pointer validates range, state and identity (or the partner link) before trusting the target, and has a progress check or hop limit. A violation is dereferencing a stored link with only a range check, or a sibling update without the reverse-link check.
- **Applies when:** stored references can outlive their targets, slots are reused, or persistent structures use bidirectional links.
- **Don't apply when:** targets are immutable or reference-counted and never reused.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-013: Keep a page-level flag and its separate map bit in a fixed implication (map bit set implies page flag set), clear both in the same critical section and WAL record as the change that invalidates them, and have redo restore that order.

- **Rationale:** if the visibility-map bit could be set while the page flag is clear, a later change to the page would not know to clear the map bit, and index-only scans would return wrong rows or vacuum would advance relfrozenxid wrongly.
- **Evidence:**
  - `src/backend/access/heap/visibilitymap.c:37-62`: map changes are not separately WAL-logged; incorrectly set bits "can lead to data corruption and wrong results"; "it is critical that the heap-page level PD_ALL_VISIBLE bit be correctly set and cleared along with the VM bits".
  - `src/backend/access/heap/visibilitymap.c:68-73`: clear the bit "in the same critical section that logs the page modification".
  - `src/backend/access/heap/heapam.c:2073-2081`: insert clears the map bit and `PD_ALL_VISIBLE` inside the critical section opened at `:2068`, and records `XLH_INSERT_ALL_VISIBLE_CLEARED` at `:2132-2133`.
  - `src/backend/access/heap/heapam_xlog.c:204-213`: redo: "we must never end up with the visibility map bit set and the page-level PD_ALL_VISIBLE bit unset".
  - `src/backend/access/heap/pruneheap.c:1309-1310`: "it is forbidden for the VM to be set and PD_ALL_VISIBLE to be clear".
  - Local: the heap and its visibility map (area E).
- **Check:** for any pair of redundant persistent flags, the implication is stated, every writer changes both together under one log record, and replay preserves the order. A violation is a writer that clears one without the other, or outside the critical section.
- **Applies when:** a summary structure duplicates per-page state and is consulted to skip reading the page.
- **Don't apply when:** the summary is advisory only and never used to skip correctness checks.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-014: In visibility checks, ask "is the transaction still in progress?" before "did it commit?", and decide "aborted" by elimination rather than by asking the abort status.

- **Rationale:** commit is recorded in pg_xact before the transaction leaves the process array, so the reverse order can see a just-committed transaction as crashed; and transactions that were running at a crash are never marked aborted, so the abort status cannot be asked.
- **Evidence:**
  - `src/backend/access/heap/heapam_visibility.c:13-35`: the rule and both reasons, including the MVCC variant ("do not check pg_xact until after deciding that the xact is no longer in progress").
  - `src/backend/access/heap/heapam_visibility.c:345-356`: in-progress, then did-commit, else "it must have aborted or crashed".
  - `src/backend/access/heap/heapam_visibility.c:1005-1016`: the MVCC variant tests the snapshot first, then the commit log.
  - `src/backend/access/heap/heapam_visibility.c:1185-1208`: the vacuum variant: "Not in Progress, Not Committed, so either Aborted or crashed".
  - Local: heap tuple visibility (area E).
- **Check:** in code that reads transaction status to decide visibility, the in-progress test comes before the committed test, and no abort-status call decides the outcome. A violation is a `TransactionIdDidCommit` before the in-progress test, or a `TransactionIdDidAbort` used to decide visibility.
- **Applies when:** status lives in two places updated in a known order.
- **Don't apply when:** status is read from a single atomic source.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-INV-015: Compute a volatile classification once per item at the start of an operation, cache it, and make every later decision from the cached value.

- **Rationale:** recomputing visibility mid-operation can give a different answer (a horizon moves, an inserter aborts), and decisions taken on inconsistent answers corrupt the page.
- **Evidence:**
  - `src/backend/access/heap/pruneheap.c:576-581`: "Determining HTSV only once for each tuple is required for correctness ... RECENTLY_DEAD can turn to DEAD ... or INSERT_IN_PROGRESS can change to DEAD".
  - `src/backend/access/heap/pruneheap.c:118-120`: "Tuple visibility is only computed once for each tuple, for correctness and efficiency reasons".
  - `src/backend/access/heap/pruneheap.c:1623`, `:1925`: chain processing and later bookkeeping read only the cached `htsv[]`.
  - `src/backend/access/heap/vacuumlazy.c:3587-3596`: the assert-only cross-check passes `allow_update_vistest` false so the horizon cannot move between the two computations.
  - Local: heap pruning (area E).
- **Check:** in multi-pass algorithms over shared data, look for the same predicate evaluated twice on one item. A violation is a second evaluation whose answer can differ from the first.
- **Applies when:** the classification depends on concurrently changing state.
- **Don't apply when:** the inputs are frozen for the operation's duration.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## CTL: Function shape and control flow

### PGSTORE-CTL-001: Update a hot shared atomic word with a loop that reads it once, recomputes the new value from the value the failed compare-and-swap returned, and retries, waiting first if the buffer-header lock bit is set.

- **Rationale:** Pins, usage counts and dirty bits change far more often than anything else; a CAS loop avoids taking the buffer-header spinlock on every pin, and reusing the returned value avoids an extra load per retry.
- **Evidence:**
  - `src/backend/storage/buffer/freelist.c:249-253`, `:280-282`, `:290`, `:302`: the clock sweep, "Do this using a CAS loop, to avoid having to lock the buffer header", reads once, waits on `BM_LOCKED`, CASes.
  - `src/backend/storage/buffer/freelist.c:668-678`: the same in the ring, "See equivalent code in PinBuffer()".
  - `src/backend/storage/buffer/bufmgr.c:3196-3209`: `MarkBufferDirty`; `:3324-3353` `PinBuffer`.
  - `src/include/storage/buf_internals.h:478-495`: the CAS loop in the header-unlock helper.
  - `src/backend/access/transam/clog.c:496-529`: the group-update list push reads `clogGroupFirst` once and retries a CAS on the returned value (no lock bit there).
  - Local: search finds `pg_atomic_compare_exchange` loops only in the buffer manager (9 sites) and once in clog.c (areas A and D).
- **Check:** Each CAS loop reads the old value once before the loop, uses the value returned by the failed CAS, and handles the locked bit where the word has one. A violation is a loop that re-reads with a plain load each time or ignores the lock bit.
- **Applies when:** A hot shared word is updated by many processes.
- **Don't apply when:** Contention is low and a lock is simpler.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-CTL-002: Never let a switch silently ignore an unexpected value: over an enum, either list every member with no `default` and follow the switch with a "silence compiler" return, or end with a `default:` that raises an error naming the value; over a value decoded from storage or a WAL record, always have the erroring `default:`.

- **Rationale:** Omitting `default` on a full switch lets the compiler warn when a member is added; where a default exists it turns a bad value into a diagnosable error instead of a silent no-op. Values read from disk or WAL can be corrupt and must always be caught.
- **Evidence:**
  - `src/backend/storage/aio/aio.c:281`, `:831`: `switch ((PgAioHandleState) ioh->state)` with every state; `:936-950` every `PGAIO_RS_*` case, then `return NULL; /* silence compiler */`.
  - `src/backend/storage/aio/aio_io.c:124`, `:179`, `:201`: `switch ((PgAioOp) ioh->op)`; `src/backend/storage/smgr/smgr.c:1084-1097` lists every op including `PGAIO_OP_INVALID: pg_unreachable()`. `aio_io.c:231-232` uses a `default: pg_unreachable()` instead.
  - `src/backend/access/heap/heapam_visibility.c:1736-1754`: a full switch on `snapshot_type` with no default, then `return false; /* keep compiler quiet */`.
  - `src/backend/access/heap/pruneheap.c:1658-1659`, `:2026-2027`, `:2771-2772`: in-memory enums with `default: elog(ERROR, "unexpected …"/"unrecognized prune reason: %d", …)`.
  - `src/backend/access/heap/heapam_xlog.c:1340-1341` and `src/backend/access/nbtree/nbtxlog.c:1055-1056`: switches over decoded WAL opcodes end `default: elog(PANIC, "… unknown op code %u", info)`.
  - `src/backend/access/table/tableam.c:346-347` and `src/backend/access/heap/heapam.c:3253-3254`: `default: elog(ERROR, "unrecognized … status: %u", result)`.
  - Areas reached: B (aio.c, aio_io.c, smgr.c), E (heapam_visibility.c, pruneheap.c, heapam_xlog.c, heapam.c), F (nbtxlog.c), G (tableam.c).
- **Check:** For each switch over an enum or a decoded value: if it has no default it lists every enumerator and is followed by an unreachable return; if it has a default, the default raises an error (or `pg_unreachable()`) naming the value. Switches over values from storage or records always have the erroring default. A violation is a `default: break;` that hides missing cases.
- **Applies when:** C code dispatches on enums and on decoded data, with `-Wswitch` available.
- **Don't apply when:** The language checks exhaustiveness itself, or the switch intentionally handles a few values of a large enum and documents that the rest need nothing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-CTL-003: Use `goto` only to restart an operation from a label at the top after waiting or after state changed, to re-enter a loop for backtracking, or to reach one shared exit, error or rejoin label later in the function.

- **Rationale:** Restart-after-wait must drop all derived state and redo the work; a label at the top says that more plainly than a wrapping loop. A parser with many failure points needs one place that sets the error result, and a fast path that rejoins the slow path avoids duplicating the tail. All other control flow stays structured.
- **Evidence:**
  - `src/backend/access/transam/xlogreader.c:1717`, `:1795`, `:1997-2004`: `COPY_HEADER_FIELD` jumps to `shortdata_err`, checks jump to `err`; `:589`, `:757` `goto restart` after an overwritten continuation record.
  - `src/backend/access/transam/xlogarchive.c:73`, `:77`, `:272`: early cases `goto not_available`; `src/backend/access/transam/xlogutils.c:500`, `:546`: the recent-buffer fast path jumps to `recent_buffer_fast_path`.
  - `src/backend/access/transam/slru.c:1472`, `:1537` and `:1584`, `:1632`: `restart:` labels re-entered after the lock was dropped.
  - `src/backend/access/heap/heapam.c:2824`, `:2905`, `:2942`: `l1:` re-entered after waiting for a concurrent updater (also `l2:` at `:3502`).
  - `src/backend/access/nbtree/nbtinsert.c:163`, `:235`: `search:` after waiting for a conflicting transaction; `src/backend/access/nbtree/nbtree.c:1463`, `:1766` `backtrack:`; `src/backend/access/nbtree/nbtutils.c:357`, `:382` `goto unlock_page` to the shared exit.
  - `src/backend/access/table/tableam.c:479`, `:516`: `retry:` after rechecking shared state.
  - Areas reached: C (xlogreader.c, xlogarchive.c, xlogutils.c), D (slru.c), E (heapam.c), F (nbtinsert.c, nbtree.c, nbtutils.c), G (tableam.c).
- **Check:** Each `goto` targets either a restart label at the top of the operation (backward jump) or a single exit/error/rejoin label below (forward jump). A violation is a jump into the middle of unrelated logic, or several scattered labels in one function.
- **Applies when:** C functions with several failure exits needing the same cleanup, or operations that must restart from scratch after releasing locks.
- **Don't apply when:** The language has structured cleanup (destructors, `defer`, `finally`), or a simple loop expresses the retry equally clearly.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGSTORE-CTL-004: After any step that drops and retakes a lock, read the shared state again from the top (a `for (;;)` with `continue`, or `goto restart`) instead of trusting values read before the gap.

- **Rationale:** While the lock was released, other processes may have read, written or evicted the slot, updated the tuple or moved a counter; rechecking from the top is simpler than reasoning about every interleaving.
- **Evidence:**
  - `src/backend/access/transam/slru.c:42-45`: the rule stated in the header, "reacquire the control lock, and then recheck state (since arbitrary things could have happened while we didn't have the lock)".
  - `src/backend/access/transam/slru.c:559`, `:580-581`: "Now we must recheck state from the top" with `continue`; `:1357-1361` "loop back and try again".
  - `src/backend/access/transam/varsup.c:184-187` and `src/backend/access/transam/multixact.c:1100-1102`: "Re-acquire lock and start over", re-reading the counter.
  - `src/backend/access/heap/heapam.c:2895-2905`: after waiting, check for xmax change "and start over if so" with `goto l1`.
  - `src/backend/access/nbtree/nbtinsert.c:225-235`: after waiting for the other transaction, "start over" with `goto search`.
  - Areas reached: D (slru.c, varsup.c, multixact.c), E (heapam.c), F (nbtinsert.c).
- **Check:** Find every lock release followed by a re-acquire inside one function; values derived before the release are read again afterwards. A violation is use of a slot number, status, tuple header field or counter value read before the gap.
- **Applies when:** A lock is dropped for I/O, sleeping, waiting on another transaction or reporting in the middle of an operation.
- **Don't apply when:** The lock is held for the whole operation.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-CTL-005: Split a logged multi-item page change into a planning phase that records the intended changes (arrays, a prepared page copy) and an execution phase that applies them, so the critical section holds no decisions.

- **Rationale:** Decisions can fail or take long; recording them first keeps the critical section short and lets the same plan drive the WAL record and its replay.
- **Evidence:**
  - `src/backend/access/heap/pruneheap.c:459-463`: "scan the page and make lists of items to change, then apply the changes within a critical section".
  - `src/backend/access/heap/pruneheap.c:1528-1538`: `heap_prune_chain` does not change the page; it only fills the `redirected[]`, `nowdead[]`, `nowunused[]` arrays.
  - `src/include/access/heapam.h:406-414`: `heap_prepare_freeze_tuple`, `heap_pre_freeze_checks`, `heap_freeze_prepared_tuples` as separate prepare, check and execute steps; `src/backend/access/heap/heapam.c:7558-7564` keeps the costly checks out of the prepare step.
  - `src/backend/access/nbtree/nbtpage.c:1166`, `:1197-1204`: `_bt_delitems_vacuum` receives the caller's `deletable`/`updatable` arrays and builds the new posting tuples before `START_CRIT_SECTION`.
  - `src/backend/access/transam/generic_xlog.c:291-292`, `:347-380`: callers modify the page image returned by `GenericXLogRegisterBuffer`; `GenericXLogFinish` copies the images into the buffers inside the critical section.
  - Areas reached: C (generic_xlog.c), E (pruneheap.c, heapam.h, heapam.c), F (nbtpage.c).
- **Check:** For logged multi-item page changes, look for decision logic between `START_CRIT_SECTION` and `END_CRIT_SECTION`. A violation is mutating the page while still deciding what to do.
- **Applies when:** A batch of changes must be applied atomically and logged.
- **Don't apply when:** The change is a single trivial store.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-CTL-006: Give a retry loop that polls other backends' activity, without blocking in a lock wait that is itself interruptible, a `CHECK_FOR_INTERRUPTS` each iteration and a hard iteration cap that raises ERROR or abandons optional work.

- **Rationale:** A retry that depends on other backends' progress can livelock on a bug or under hostile load; the cap turns a hang into a diagnosable error or a skipped optimisation, and the interrupt check keeps the loop cancellable.
- **Evidence:**
  - `src/backend/access/index/genam.c:843-855`: the in-place update loop runs `CHECK_FOR_INTERRUPTS()` and `if (retries++ > 10000) elog(ERROR, "giving up after too many tries to overwrite row")`.
  - `src/backend/access/heap/vacuumlazy.c:3202-3223`: the truncation lock loop checks interrupts and, past a retry limit, gives up truncating.
  - `src/test/modules/test_aio/test_aio.c:285`, `:305`: a test helper's retry loop capped at 100 iterations before `elog(ERROR, …)`.
  - Loops that wait through `XactLockTableWait` or similar (`heapam.c` `goto l1`, `nbtinsert.c` `goto search`) are cancellable through the wait and are not capped; `src/backend/access/table/tableam.c:479-516` retries only after re-reading state another backend has just written.
  - Local: found in the index interface and lazy vacuum (areas E and G).
- **Check:** A new `for (;;)`/`goto retry` whose exit depends on concurrent activity, and which does not sleep in an interruptible lock wait, has both an interrupt check and a cap. A violation is an uncapped polling loop.
- **Applies when:** The loop's exit condition depends on other backends and nothing else bounds it.
- **Don't apply when:** The loop is bounded by a local count (pages, items), or each iteration blocks in an interruptible wait for the conflicting party to finish.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## STA: State and reentrancy

### PGSTORE-STA-001: Document beside each shared-memory field, or in a heading over a group of fields, which lock, spinlock or atomic protocol protects it, and at each function which locks or pins the caller must hold.

- **Rationale:** The locking protocol of shared state is spread over many functions; the comment is the only place it lives, and it is what lets a reviewer check a change. Grouping fields by lock tells every reader which lock to take and makes lock-free access stand out; for related atomics the write and read order matters too.
- **Evidence:**
  - `src/include/storage/buf_internals.h:329`, `:335-336`, `:347`, `:355-356`: "The buffer header spinlock needs to be held", "never changes after initialization, so does not need locking".
  - `src/backend/storage/buffer/freelist.c:34`: "Spinlock: protects the values below".
  - `src/backend/storage/buffer/buf_table.c:6-10`: "the routines in this file do no locking of their own"; `:93`, `:121`, `:151` state the lock each function's caller holds.
  - `src/backend/storage/page/bufpage.c:695`, `:832-833`, `:1500-1501`: the page lock each routine's caller needs; `src/backend/storage/buffer/bufmgr.c:2196` "No locks are held either at entry or exit".
  - `src/backend/access/transam/xlog.c:432-433`: "To read these fields, you must hold an insertion lock. To modify them, you must hold ALL the locks"; `:459`, `:470`, `:474` per-field "Protected by …" or "accessed using atomics".
  - `src/backend/access/transam/xlog.c:2599-2606`: write `Write`, barrier, then `Flush`; read in the opposite order.
  - `src/include/access/transam.h:202-203`, `:212`, `:218`, `:230`, `:236`, `:251`: one struct whose field groups are each headed "These fields are protected by <lock>".
  - `src/backend/access/transam/multixact.c:128-134`, `src/backend/access/transam/twophase.c:176-178`, `src/backend/access/transam/commit_ts.c:105-107`, `src/include/access/slru.h:45-46`: the protecting lock named over each shared struct.
  - Areas reached: A (buf_internals.h, freelist.c, buf_table.c, bufpage.c, bufmgr.c), C (xlog.c), D (transam.h, multixact.c, twophase.c, commit_ts.c, slru.h).
- **Check:** Every field of a shared struct has, directly or in a block heading, its protecting lock or atomic protocol; every function touching shared pages or structures says what the caller holds, or that it takes none. A violation is a new shared field with no protection note, or a field read under a different lock from the one named.
- **Applies when:** Data is shared between processes or threads.
- **Don't apply when:** The data is private to one thread or process.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGSTORE-STA-002: Hold a spinlock or hot lock only long enough to read or update the values; copy what you need into locals under it, release it, and only then do slow or reentrant work such as waiting on another transaction, error reporting, catalog lookups or signals.

- **Rationale:** Spinlocks spin rather than sleep and are not released on error, and a hot LWLock or buffer lock held across a wait, a catalog access or an `ereport` can deadlock against the same structure or stall every backend that needs it. Working from a snapshot avoids both.
- **Evidence:**
  - `src/backend/storage/buffer/README:144-155`: no other lock "of any sort should be acquired while buffer_strategy_lock is held"; the buffer header spinlock is never held "for more than a few instructions".
  - `src/backend/storage/buffer/freelist.c:153-161`: only a modulo, a CAS and an increment under the spinlock.
  - `src/backend/storage/buffer/bufmgr.c:257-261`: refcount entries are reserved in advance to avoid allocation "called with a spinlock held"; `:3394-3396` `PinBuffer_Locked` callers reserve first.
  - `src/backend/access/transam/varsup.c:116-128`: "copy all the shared values we'll need in this path" and release `XidGenLock` before signals, warnings and `get_database_name()`; `src/backend/access/transam/multixact.c:1022-1033` the same.
  - `src/backend/access/transam/multixact.c:1243-1250`, `:2712-2716` and `src/backend/access/transam/commit_ts.c:326-330`: take the lock just long enough to copy counters.
  - `src/backend/access/nbtree/nbtinsert.c:219`, `:228-230`: release the leaf before `SpeculativeInsertionWait`/`XactLockTableWait`; `:648-650` release locks before `BuildIndexValueDescription`, which "could make catalog accesses … and cause deadlocks".
  - `src/backend/access/nbtree/nbtsearch.c:1992-1993` and `src/backend/access/nbtree/nbtree.c:1389`, `:1755`: interrupts and vacuum delay are checked only while no buffer lock is held.
  - Areas reached: A (README, freelist.c, bufmgr.c), D (varsup.c, multixact.c, commit_ts.c), F (nbtinsert.c, nbtsearch.c, nbtree.c).
- **Check:** Inside each `SpinLockAcquire`/`LockBufHdr` section look for anything but trivial inline work; inside each hot LWLock or buffer-lock section look for waits, `ereport`, catalog lookups, allocation, signals or `CHECK_FOR_INTERRUPTS`. A violation is such a call between acquire and release.
- **Applies when:** Short-term locks coexist with long waits and reentrant lookups.
- **Don't apply when:** The slow work must be atomic with the state it reports.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-003: Read shared state without its lock only where a comment beside the read says why that is safe (a single writer, a harmless stale value, an atomic read, a heuristic or a process-local cached copy), and recheck under the lock before acting on anything correctness depends on.

- **Rationale:** Avoiding a lock on a hot path often matters more than an occasional wrong guess, but the reason an unlocked read is safe is not visible in the code, so it is written where the read happens, and correctness decisions are retaken under the lock.
- **Evidence:**
  - `src/backend/access/transam/commit_ts.c:161-166`: "An unlocked read here is fine, because … only called by the recovery process, which is also the only process which can change the flag"; `:827-829` likewise.
  - `src/backend/access/transam/varsup.c:305-310`: "safe to read nextXid without a lock, because this is only called from the startup process".
  - `src/backend/access/transam/slru.c:1474-1478`: "we don't care if we read a slightly outdated value".
  - `src/backend/access/heap/pruneheap.c:312-317`: free space checked without a lock, "Avoiding taking a lock seems more important"; `:340-345` rechecked under the lock.
  - `src/backend/access/heap/visibilitymap.c:357-360`: "A single byte read is atomic"; `src/backend/access/heap/hio.c:614-615` "we'll have to recheck after acquiring the lock".
  - `src/backend/access/transam/xlog.c:272`, `:287`: the local `RedoRecPtr` copy may be "arbitrarily out of date" and must be rechecked after obtaining a WAL insertion lock; `:878-895` the recheck returns `InvalidXLogRecPtr` so `XLogInsert` recomputes (`xloginsert.c:522-535`).
  - `src/backend/access/transam/xlogrecovery.c:177-186`: local copies where "False actually means 'not known, need to check the shared state'".
  - `src/backend/access/nbtree/nbtpage.c:385`, `:400-403`: the cached fast root is checked against the page and thrown away when stale; `src/backend/access/nbtree/nbtinsert.c:356`, `:379` the cached rightmost leaf likewise.
  - Areas reached: C (xlog.c, xloginsert.c, xlogrecovery.c), D (commit_ts.c, varsup.c, slru.c), E (pruneheap.c, visibilitymap.c, hio.c), F (nbtpage.c, nbtinsert.c).
- **Check:** Find reads of shared fields outside their documented lock, and local caches of shared state; each has an adjacent comment saying why it is safe and where the locked recheck happens. A violation is an unexplained unlocked read, or a stale or unlocked value used for a correctness decision without a recheck.
- **Applies when:** Hot paths consult shared state for hints or fast-path checks.
- **Don't apply when:** The lock is cheap and uncontended, or the state changes often enough that retries would dominate.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-004: When several locks of one kind must be held together, take them in one fixed, documented order (increasing block number for heap pages; left to right then upward for B-tree pages; one SLRU bank at a time), and release before stepping against the order.

- **Rationale:** A global order makes deadlock between concurrent updates, splits, deletions and root changes impossible; holding one bank at a time rules out ordering deadlocks between banks altogether.
- **Evidence:**
  - `src/backend/access/heap/hio.c:453-459`: "buffers of a relation must be locked in increasing page number order", done by `RelationGetBufferForTuple`; `:641-657` the two branches by block order.
  - `src/backend/access/heap/hio.c:150-154`: `GetVisibilityMapPins` swaps to respect the order; `src/backend/access/heap/heapam.c:4161` VM buffer locks taken "in VM block order to avoid deadlocks".
  - `src/backend/access/nbtree/README:106-110`: locking the next page before releasing the current one is "safe when moving right or up, but not when moving left or down".
  - `src/backend/access/nbtree/nbtinsert.c:1910`: "the locks in the standard order: left to right"; `:2477-2481` readers release the metapage before the root, writers lock the root before the metapage.
  - `src/backend/access/nbtree/nbtpage.c:2429-2430`: "lock the pages we need to modify in the standard order: moving right, then up"; `:1969-1971` drop the leaf lock before going left; `src/backend/access/nbtree/nbtxlog.c:816` redo keeps "the same standard left-to-right order".
  - `src/backend/access/transam/multixact.c:131-133`: "we avoid holding more than one of these locks at a time"; `:942-948` swap bank locks with `if (lock != prevlock)`; `src/backend/access/transam/clog.c:606-608`, `src/backend/access/transam/subtrans.c:323-328`, `src/backend/access/transam/slru.c:1398-1402` the same swap.
  - Areas reached: D (multixact.c, clog.c, subtrans.c, slru.c), E (hio.c, heapam.c), F (README, nbtinsert.c, nbtpage.c, nbtxlog.c).
- **Check:** At every point holding two or more same-kind locks, the order matches the documented one; any step against it is preceded by a release and followed by a recheck. A violation is taking two page locks in caller-dependent order, acquiring a left sibling while holding its right neighbour, or taking a second SLRU bank lock while the first is held.
- **Applies when:** Operations may hold more than one peer lock at once.
- **Don't apply when:** Only one lock is ever held at a time.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-005: In the heap, never hold a buffer content lock across I/O: pin any page you may need (such as the visibility-map page) before locking, recheck under the lock, and if the pin turned out to be missing, unlock, pin, relock and recheck.

- **Rationale:** A content lock held during a disk read blocks every backend on that page; the pin-first-then-recheck loop keeps lock hold times to memory operations.
- **Evidence:**
  - `src/backend/access/heap/visibilitymap.c:73-83`: the protocol and its race stated ("we don't want to hold the buffer lock over any I/O").
  - `src/backend/access/heap/heapam.c:2811-2814`: pin the VM page, then lock; `:2829-2836` the unlock/pin/relock fix-up "to avoid holding the buffer lock across an I/O".
  - `src/backend/access/heap/hio.c:183-187`: "We must unlock both buffers before doing any I/O"; `:367-371` "we don't want to do IO while holding a buffer lock".
  - `src/backend/access/heap/pruneheap.c:328-334`: pin the VM page "before taking the heap cleanup lock".
  - `src/backend/access/heap/heapam_xlog.c:264-267`: redo releases the heap page before FSM/VM I/O.
  - Local to the heap (area E). Elsewhere the buffer manager writes a page under its own share lock, and nbtree couples locks while moving right.
- **Check:** Between acquiring and releasing a heap page lock, look for any call that may read another page. A violation is reading or pinning an uncached page while holding a heap page's content lock.
- **Applies when:** Fine-grained locks protect cached pages that may need disk reads.
- **Don't apply when:** Everything is in memory and never evicted.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-006: Snapshot configuration values into an operation's own state when it starts (struct fields or flag bits), rather than re-reading the global setting while it runs.

- **Rationale:** A setting can change mid-operation, and AIO completion may run in another process with different settings; the snapshot keeps one operation consistent.
- **Evidence:**
  - `src/backend/storage/aio/read_stream.c:917-923`: "Capture stable values for these two GUC-derived numbers for the lifetime of this stream".
  - `src/backend/storage/buffer/bufmgr.c:1982-2000`: `zero_damaged_pages` and `ignore_checksum_failure` turned into read flags because the completion callback may run with "a different value".
  - `src/backend/access/transam/xact.c:2188-2191`: the transaction's read-only, deferrable and isolation settings are copied from their defaults when it starts.
  - Local to the buffer manager, read streams and transaction start (areas A and D).
- **Check:** Long-running or asynchronous operations read each setting once at start into their own state; later reads of the global variable inside the operation are violations.
- **Applies when:** Configuration can change while work is in flight, or work moves between processes.
- **Don't apply when:** Configuration is fixed for the process lifetime.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGSTORE-STA-007: Hold interrupts around every storage-manager dispatch and AIO state change, and assert that interrupts are held wherever a raw file descriptor must stay open.

- **Rationale:** Interrupt processing can trigger `smgrreleaseall()` and close file descriptors, and most of this code is not reentrant; holding interrupts at the dispatch layer protects every implementation at once.
- **Evidence:**
  - `src/backend/storage/smgr/smgr.c:43-53`: why `HOLD_INTERRUPTS()`/`RESUME_INTERRUPTS()` live in smgr.c rather than md.c.
  - `src/backend/storage/smgr/smgr.c:466-468`: a typical bracketed dispatch. Search: 23 `HOLD_INTERRUPTS`/`RESUME_INTERRUPTS` pairs; 24 of the 26 `smgrsw[…]` dispatches sit inside one. `smgrtruncate` (`:904`) is documented to run inside the caller's critical section (`:870`), and `smgrfd` (`:997`) asserts instead.
  - `src/backend/storage/smgr/smgr.c:997`, `:1076`: `Assert(!INTERRUPTS_CAN_BE_PROCESSED())` before using a raw FD.
  - `src/backend/storage/aio/aio.c:388-393`: every handle state update asserts interrupts are held; `src/backend/storage/aio/aio_io.c:163-167` before starting IO.
  - Local to the storage manager and AIO (area B).
- **Check:** Each call into a non-reentrant lower layer is bracketed or runs inside a critical section; functions that use raw FDs assert. A violation is a dispatcher that calls the implementation without holding interrupts.
- **Applies when:** Asynchronous interrupt handlers can reenter the subsystem.
- **Don't apply when:** No asynchronous reentry is possible.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-008: Route every state change of a lock-free shared slot through one function that issues a write barrier before publishing the new state, and give reusable slots a generation counter that readers compare.

- **Rationale:** Other processes read handles without locks; the barrier makes the fields visible before the state, and the generation tells a waiter its IO is done if the slot was reused.
- **Evidence:**
  - `src/include/storage/aio_internal.h:38`, `:106`: "State changes should all go through pgaio_io_update_state()".
  - `src/backend/storage/aio/aio.c:386-405`: `pg_write_barrier()` then the store. Search: `aio.c:405` is the only assignment to a handle's `state` in `storage/aio/`.
  - `src/backend/storage/aio/aio.c:559-571`: `pgaio_io_was_recycled` reads the state, `pg_read_barrier()`, compares the generation.
  - `src/include/storage/aio_types.h:40-46`: wait references carry the generation.
  - `src/backend/storage/aio/aio_funcs.c:76-126`: lock-free snapshot: read generation, copy, recheck state and generation.
  - Local to AIO (area B).
- **Check:** No direct writes to the state field outside the update function; readers of a reused slot compare a generation. A violation is assigning the state directly, or waiting on a slot index alone.
- **Applies when:** Lock-free shared slots are reused across operations.
- **Don't apply when:** All access is under one lock.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-009: Where replay may meet files or pages already created, already removed or shorter than expected, accept an `isRedo` argument or test `InRecovery`, and tolerate those cases only then.

- **Rationale:** WAL replay re-executes operations whose effects may already be on disk, or that reference files a later record dropped; normal operation must still treat these as errors.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:220`, `:229-230`, `:255-256`: `mdcreate` accepts an existing file only when `isRedo`; `:326` `mdunlink` "unsurprising for the relation to be already gone".
  - `src/backend/storage/smgr/md.c:1310-1316`: `mdtruncate` ignores a bogus request only `InRecovery`, else ERROR; `:1807-1808` segments created only with `EXTENSION_CREATE_RECOVERY` during recovery.
  - `src/backend/storage/smgr/smgr.c:534-535`: `smgrdounlinkall` documents `isRedo`.
  - `src/backend/access/transam/slru.c:868-882`: a missing SLRU file reads as zeroes only `InRecovery`; otherwise the open fails.
  - `src/backend/access/transam/xlogutils.c:529`, `:536`, `:560`: missing or short pages during redo are recorded with `log_invalid_page` (in a function that asserts `InRecovery`) and become PANIC (`:119`, `:257`) if still unresolved when recovery reaches consistency.
  - Areas reached: B (md.c, smgr.c), C (xlogutils.c), D (slru.c).
- **Check:** Tolerance of missing or existing files and short relations is conditioned on a redo flag or `InRecovery`. A violation is an unconditional "ignore ENOENT" in a normal path.
- **Applies when:** The same code serves live operation and log replay.
- **Don't apply when:** There is no replay.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-010: Document globals and structures that are meaningful only in one process (the startup process, the checkpointer, an IO worker), and assert the calling process where code relies on it.

- **Rationale:** A backend-wide global looks system-wide; reading `InRecovery` or the pending-fsync table in the wrong process gives a wrong answer, not an error.
- **Evidence:**
  - `src/backend/access/transam/xlogutils.c:39-45`, `:52`: `InRecovery` "is only ever true in the startup process"; use `RecoveryInProgress()` elsewhere; `standbyState` "Only valid in startup process".
  - `src/include/access/xlog_internal.h:391-397`: exported recovery flags "Only valid in the startup process".
  - `src/backend/access/transam/xlogreader.c:2216` and `src/backend/access/transam/xlogprefetcher.c:358`: `Assert(AmStartupProcess() || !IsUnderPostmaster)`; `src/backend/access/transam/xlogrecovery.c:2175-2178` "assume that we are called in the startup process, and hence don't need a lock".
  - `src/backend/access/transam/varsup.c:305-310` and `src/backend/access/transam/twophase.c:464`: the same assertion where a startup-only assumption is relied on.
  - `src/backend/storage/sync/sync.c:127-132`: the pending-operations table exists only "if we are standalone … or if we are a checkpointer"; `:490` `RememberSyncRequest` asserts it.
  - `src/backend/storage/aio/method_worker.c:626`: `Assert(MyBackendType == B_IO_WORKER)`.
  - Areas reached: B (sync.c, method_worker.c), C (xlogutils.c, xlog_internal.h, xlogreader.c, xlogprefetcher.c, xlogrecovery.c), D (varsup.c, twophase.c).
- **Check:** Each process-scoped global states its scope at its definition or declaration; functions that rely on it assert the process or say why they need not. A violation is a process-specific global read from shared code with no note.
- **Applies when:** A multi-process server shares source between process roles.
- **Don't apply when:** Every global means the same in every process.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-011: Extend the backing storage for a new ID (zero the page and, for logged SLRUs, WAL-log it) before advancing the shared counter, all under the generator lock, so a failed extension leaves the counter where it was.

- **Rationale:** If the counter moved first and extension failed, an ID would exist with no clog, commit-timestamp or offsets slot behind it. Extending first means the next caller simply tries again.
- **Evidence:**
  - `src/backend/access/transam/varsup.c:199-209`: `ExtendCLOG`, `ExtendCommitTs`, `ExtendSUBTRANS`, then advance `nextXid`, which "must not happen until after we have successfully completed ExtendCLOG()".
  - `src/backend/access/transam/multixact.c:1109`, `:1129`, `:1141-1144`: extend offsets and members; "As in GetNewTransactionId(), this must not happen until after file extension has succeeded".
  - `src/backend/access/transam/clog.c:944-967`: `ExtendCLOG` zeroes the page and writes `CLOG_ZEROPAGE` under the bank lock.
  - `src/backend/access/transam/commit_ts.c:821-850` and `src/backend/access/transam/subtrans.c:372-391`: the same extension step; subtrans is not WAL-logged, so it only zeroes.
  - Local to transaction-ID and multixact allocation (area D).
- **Check:** In every ID allocator, storage extension comes before the counter increment, inside the same lock. A violation is an increment followed by an extension that can fail.
- **Applies when:** Each issued ID needs backing storage that can fail to allocate.
- **Don't apply when:** IDs need no per-ID storage.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-012: Set a delay-checkpoint flag on your process across any step whose correctness depends on which side of a checkpoint's redo point it falls (a WAL insert and the SLRU update it describes, or a redo-pointer check and a sync registration), asserting first that the flag was clear.

- **Rationale:** A checkpoint that set its redo point after the WAL record but flushed the SLRU pages before the update would lose the update on crash; a bulk write that checked the redo pointer and then registered its fsync could miss a checkpoint in between. Setting the flag makes the checkpoint wait; the assertion catches nesting.
- **Evidence:**
  - `src/backend/access/transam/xact.c:1454-1455`, `:1473-1475`, `:1590-1593`: `DELAY_CHKPT_IN_COMMIT` set inside the commit critical section after asserting it clear, cleared before `END_CRIT_SECTION`.
  - `src/backend/access/transam/multixact.c:778-785`, `:807`: `DELAY_CHKPT_START` "between the WAL record and the update of the OFFSETs and MEMBERs pages"; `:2786-2787`, `:2812` truncation.
  - `src/backend/access/transam/twophase.c:1207-1208`, `:1251` (prepare), `:2376-2377`, `:2444` (commit prepared), `:2505-2506`, `:2532`.
  - `src/backend/storage/smgr/bulk_write.c:199-219`: `DELAY_CHKPT_START` across the redo-pointer comparison and `smgrregistersync`.
  - The checkpoint side waits for these flags at `src/backend/access/transam/xlog.c:7332-7365`.
  - Local: set only in the transaction modules and bulk write (areas D and B).
- **Check:** Every path that writes WAL and then updates checkpoint-flushed state, or that decides from the redo pointer and then acts, sets one of the delay-checkpoint flags in between, with `Assert((MyProc->delayChkptFlags & X) == 0)` before it. A violation is such a sequence with no interlock and no comment explaining why none is needed.
- **Applies when:** Checkpoints flush in-memory state and set a recovery start point that could fall between a log record and the change it describes.
- **Don't apply when:** The change is replayed in full from the log wherever the checkpoint falls.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-013: Do optional or opportunistic work only if its lock can be taken without waiting, and otherwise skip it, defer it or fall back to the ordinary path.

- **Rationale:** Opportunistic pruning, fast paths and cache refreshes run on ordinary operations; blocking there would turn housekeeping into contention. Skipping is safe because the work can be done later or the slow path does it anyway.
- **Evidence:**
  - `src/backend/access/heap/README.HOT:228-239`: "try to acquire the buffer cleanup lock without blocking … the housekeeping has to be postponed".
  - `src/backend/access/heap/pruneheap.c:337`: `if (!ConditionalLockBufferForCleanup(buffer)) return;`; `src/backend/access/heap/vacuumlazy.c:1430-1439` VACUUM settles for reduced processing without the cleanup lock.
  - `src/backend/access/nbtree/nbtpage.c:900-904`, `:912`: a page from the FSM is taken only if it can be locked conditionally; otherwise "we may reasonably assume it's not free"; `src/backend/access/nbtree/nbtinsert.c:328-330` the rightmost-leaf fast path likewise.
  - `src/backend/access/transam/clog.c:337-349`: update our own status if the lock is free at once, else try the group update.
  - `src/backend/access/transam/xlog.c:3200-3204`: "if the lock is busy, just return a conservative guess".
  - Areas reached: C (xlog.c), D (clog.c), E (README.HOT, pruneheap.c, vacuumlazy.c), F (nbtpage.c, nbtinsert.c).
- **Check:** For background, opportunistic or fast-path work, look for blocking lock calls; each should be a conditional acquire with a documented fallback. A violation is optional cleanup that waits on a lock held by foreground work.
- **Applies when:** The work is beneficial but deferrable, or a slower correct path exists.
- **Don't apply when:** The work is required for correctness now.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-STA-014: Set and clear a process-global guard flag in matching begin and end functions, and test it in every entry wrapper it protects.

- **Rationale:** Logical decoding must not run user-table scans while `CheckXidAlive` is set; the guard works only if every entry path checks it and every catalog scan sets and clears its flag symmetrically.
- **Evidence:**
  - `src/backend/access/index/genam.c:429` and `:628`: `systable_beginscan` sets `bsysscan` when `CheckXidAlive` is valid, `systable_endscan` resets it; `:717`, `:777` the ordered-scan pair does the same.
  - `src/include/access/tableam.h:930-931`, `:1255-1256`, `:1354-1355`: the same `if (unlikely(TransactionIdIsValid(CheckXidAlive) && !bsysscan)) elog(ERROR, …)` in scan begin, index-fetch begin and fetch-row-version.
  - Local to the table and index interfaces (area G).
- **Check:** A new table-AM entry point that reads tuples repeats the guard; a new catalog-scan pair sets and resets `bsysscan`. A violation is a read path with no guard, or a set without a matching reset.
- **Applies when:** Adding table-AM wrappers that read user data, or a new systable-style scan API.
- **Don't apply when:** The wrapper only writes; writes are not possible during decoding.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## LIM: Limits and input validation

### PGSTORE-LIM-001: Treat page contents as untrusted: verify every page as it enters the buffer pool (header sanity and checksum, an all-zero page accepted as new), and bound-check the header offsets and line pointers before moving data within a page.

- **Rationale:** checksums are only valid on disk, so the point of entry is the one place a page can be checked; all-zero pages arise legitimately after a crash during extension. Later, a corrupt pointer followed by `memmove` would overwrite neighbouring shared buffers and spread the damage, so page-editing code checks again and turns corruption into an error.
- **Evidence:**
  - `src/backend/storage/page/README:15-17`: "The checksum is valid when the page leaves the shared pool and is checked when it later re-enters".
  - `src/backend/storage/page/bufpage.c:63-89`: `PageIsVerified` is called when a page has just been read, and allows zeroed pages, with the crash scenario explained; `src/backend/storage/buffer/bufmgr.c:8647-8648` runs it before the buffer becomes valid.
  - `src/backend/storage/buffer/bufmgr.c:4601-4602`, `src/backend/storage/buffer/localbuf.c:203`, `src/backend/storage/smgr/bulk_write.c:282`: `PageSetChecksum` immediately before each write.
  - `src/backend/storage/page/bufpage.c:718-733`: "It's worth the trouble to be more paranoid here ... So, check everything", ordering and alignment of `pd_lower`/`pd_upper`/`pd_special` with `ERRCODE_DATA_CORRUPTED`; `:757-762` per-line-pointer check; `:788-792` total length; the same "paranoia seems justified" checks at `:1066-1077`, `:1201-1212`, `:1307-1318`, `:1419-1430`.
  - `src/backend/access/common/bufmask.c:76-82`: the same sanity check before masking a page.
  - `src/backend/access/nbtree/nbtpage.c:801-829`: `_bt_checkpage` relies on the read-time check, then rejects the all-zero page the buffer pool accepted and a wrong-sized special area with `ERRCODE_INDEX_CORRUPTED`.
  - Areas reached: A (README, bufpage.c, bufmgr.c, localbuf.c, bufmask.c), B (bulk_write.c), F (nbtpage.c).
- **Check:** every read path into a buffer calls the verifier before marking the buffer valid, every write path sets the checksum last, every function that moves bytes within a page runs the header check first, and an access method that needs a formatted page rejects a zero page itself. A violation is a page edit that trusts the `pd_*` fields unchecked.
- **Applies when:** blocks cross an unreliable I/O boundary and drive pointer arithmetic.
- **Don't apply when:** the storage layer already guarantees integrity end to end, or the data has just been validated by the same function.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-002: Treat persisted and logged input as untrusted: check a length before allocating for it, the header before the body and the CRC before the contents, with runtime checks that raise a corruption error, not only `Assert`.

- **Rationale:** recycled WAL segments contain plausible-looking garbage, and on-disk data can be corrupt in production builds, where assertions are compiled out. An unchecked length would drive a huge allocation, an unchecked link an infinite loop, and unchecked content would be replayed or trusted as real.
- **Evidence:**
  - `src/backend/access/transam/xlogreader.c:191-192`: the record buffer "should *never* be called for xl_tot_len until the header of the record has been fully validated"; `:654-686` the header (or `xl_tot_len`) is checked before any oversized allocation.
  - `src/backend/access/transam/xlogreader.c:1146-1191`: length, rmgr ID and prev-link checked; `:1197-1229` "We do not believe the contents of an XLOG record ... until we've checked the CRCs".
  - `src/backend/access/transam/xlogarchive.c:189-218`: a restored file's size is checked against the expected size; `src/backend/access/transam/timeline.c:158-175`: each history line is parsed with field-count and order checks.
  - `src/backend/access/transam/twophase.c:1338-1353`: file size bounded by the header size and `MaxAllocSize` before `palloc`, and CRC alignment checked; `:1383-1405` magic, stored length and CRC checked.
  - `src/backend/access/transam/multixact.c:1283-1286`, `:1327-1346`: zero, equal, inverted and oversized offsets raise `ERRCODE_DATA_CORRUPTED`; `src/backend/access/transam/subtrans.c:185-192`: a parent link that does not precede its child raises ERROR rather than looping.
  - `src/backend/access/heap/heapam.c:6957-6961`, `:6973-6977`: multixact IDs read from tuples during freezing are checked against the cutoffs with `ERRCODE_DATA_CORRUPTED`.
  - `src/backend/access/nbtree/nbtpage.c:812-829`: zero or malformed index pages raise `ERRCODE_INDEX_CORRUPTED` with a REINDEX hint.
  - Areas reached: C (xlogreader.c, xlogarchive.c, timeline.c), D (twophase.c, multixact.c, subtrans.c), E (heapam.c), F (nbtpage.c).
- **Check:** in each reader, find where lengths from input reach an allocation, copy or loop bound; a bounds or integrity check that runs in release builds must come first. A violation is an allocation sized by an unvalidated input field, or an `Assert` as the only guard on persisted data.
- **Applies when:** reading anything that crossed a crash, a disk or an archive.
- **Don't apply when:** the data was produced in memory by the same process and never left it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-003: Enforce at write time every size limit the reader depends on, raising a normal error before anything is written.

- **Rationale:** a record or file the reader cannot decode would make WAL unrecoverable or a prepared transaction uncommittable; refusing it at write time turns a recovery or commit failure into an ordinary error.
- **Evidence:**
  - `src/include/access/xlogrecord.h:65-74`: `XLogRecordMaxSize` chosen so the reader can allocate a whole record in one chunk.
  - `src/backend/access/transam/xloginsert.c:990-1001`: "make sure that we will not emit records larger than the sizes advertised to be supported"; `:437-441` per-block data capped at `UINT16_MAX`; `:947-957` main data at `PG_UINT32_MAX`; `:197-198` block IDs capped at `XLR_MAX_BLOCK_ID`; `:870-878` narrowing a length to `uint16` re-asserted.
  - `src/backend/access/transam/xloginsert.c:1404-1416`: the reader's worst-case decode space for a maximal record is asserted to be a valid allocation; `src/backend/access/transam/xlogreader.c:1662-1690` computes that space.
  - `src/backend/access/transam/twophase.c:1176-1184`: "If the data size exceeds MaxAllocSize, we won't be able to read it in ReadTwoPhaseFile. Check for that now".
  - `src/include/access/htup_details.h:24-34`: `MaxTupleAttributeNumber` chosen so the header and null bitmap fit the `uint8` `t_hoff`; `src/backend/access/common/heaptuple.c:1102-1106` refuses more columns when forming a tuple.
  - Areas reached: C (xlogrecord.h, xloginsert.c, xlogreader.c), D (twophase.c), E (htup_details.h, heaptuple.c).
- **Check:** every field width or reader buffer bound has a matching check on the write side, raised before anything is written. A violation is a writer that can produce a value the reader rejects.
- **Applies when:** writer and reader are separate code paths over a persistent format.
- **Don't apply when:** the format is self-describing with unbounded lengths and a streaming reader.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-004: Do arithmetic on narrow or unsigned size fields in a wider signed type or with overflow-detecting helpers, check the result before anything is changed, and clamp derived counts to the destination's range before storing.

- **Rationale:** `uint16` page offsets, `int16` queue counters and 32-bit block numbers wrap silently; widening first makes a corrupt or large value compare as negative or too big instead of wrapping. Discovering an overflow after the page or file has been changed would need a PANIC; checking first keeps the failure a clean ERROR.
- **Evidence:**
  - `src/backend/storage/page/bufpage.c:308-322`: "do arithmetic as signed ints, to avoid mistakes if, say, alignedSize > pd_upper"; `:914-918`, `:941-945`, `:965-969` the same in each free-space function.
  - `src/backend/storage/aio/read_stream.c:810-811`, `:833-835`: caps to `PG_INT16_MAX` "to avoid overflowing below"; `:1231-1236`, `:1268-1274` "wider temporary value, due to overflow risk", then clamped.
  - `src/backend/storage/buffer/localbuf.c:396-405`: `(uint64) first_block + extend_by` checked against `MaxBlockNumber` before extending; `src/backend/storage/smgr/md.c:567-577` the same against `InvalidBlockNumber`.
  - `src/backend/access/transam/xloginsert.c:103`: main-data length accumulated in `uint64`; `:945-958` checked against `PG_UINT32_MAX` before narrowing.
  - `src/backend/access/common/heaptuple.c:276-309`: `pg_add_size_overflow` and "tuple is too big" before allocation; `src/backend/access/heap/hio.c:530-537` "If we're gonna fail for oversize tuple, do it right away".
  - Areas reached: A (bufpage.c, read_stream.c, localbuf.c), B (md.c), C (xloginsert.c), E (heaptuple.c, hio.c).
- **Check:** subtraction of two unsigned page offsets, doubling of an `int16`, addition of a count to a block number, or summing of user-controlled lengths without widening or an overflow helper is a violation, as is a size check that comes after the first change.
- **Applies when:** compact integer types store sizes and counts, or sizes derive from user data.
- **Don't apply when:** the language has checked arithmetic, or sizes are compile-time constants.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-LIM-005: Make resource budgets explicit: take the minimum of every applicable cap, raise the result to a floor that guarantees progress, and give fixed reserves and per-process limits named constants.

- **Rationale:** several independent limits (pin share, strategy ring, I/O concurrency, type width, memory allocation size, OS descriptors) apply at once; taking the minimum respects all of them, and the floor avoids deadlock or uselessness when the configuration is tiny. Named reserves keep the process from hitting OS limits in code it does not control and keep one class of user from starving the others.
- **Evidence:**
  - `src/backend/storage/aio/read_stream.c:833-858`: `Min()` over I/O concurrency, `PG_INT16_MAX`, strategy limit and pin limit, then `Max(1, ...)` "We need at least one to make progress"; `:410-411` `buffer_limit = 1; /* guarantee progress */`.
  - `src/backend/storage/buffer/freelist.c:570-571`: "Callers should combine this number with other relevant limits and take the minimum"; `:525-526` ring capped at 1/8 of shared buffers; `src/backend/storage/buffer/localbuf.c:953-958` local buffer chunk capped by remaining buffers and `MaxAllocSize`.
  - `src/backend/storage/file/fd.c:115-139`: `NUM_RESERVED_FDS` and `FD_MINFREE` with reasons; `:1177-1181` external descriptors limited to `max_safe_fds / 3`, `:2586-2597` allocated descriptors to another third; `:2261-2279` `temp_file_limit` checked before the write.
  - `src/backend/storage/aio/aio_init.c:104-118`: I/O concurrency is the proportional pin share raised to at least 1 and capped at 64; `src/include/storage/aio_internal.h:30` `PGAIO_SUBMIT_BATCH_SIZE`; `src/include/storage/aio.h:267` `PGAIO_HANDLE_MAX_CALLBACKS`.
  - `src/backend/access/transam/xlog.c:4716-4726`: WAL buffers are 1/32 of shared buffers, capped at one segment, with a floor of 8.
  - `src/backend/access/transam/slru.c:235-240`: SLRU buffer autotuning is a minimum of caps with a floor of one bank; `src/backend/access/transam/clog.c:783` `Min(Max(16, transaction_buffers), CLOG_MAX_ALLOWED_BUFFERS)`.
  - Areas reached: A (read_stream.c, freelist.c, localbuf.c), B (fd.c, aio_init.c, aio headers), C (xlog.c), D (slru.c, clog.c).
- **Check:** each computed batch size, buffer count or concurrency limit applies all relevant caps and has a floor; each pooled OS resource has a named cap and accounting. A violation is an unbounded array of open handles, or a computed limit that can reach zero.
- **Applies when:** a batch, look-ahead or cache size is computed from configuration, or a long-running server shares OS-imposed limits.
- **Don't apply when:** a single fixed limit applies, or the process is short-lived.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-006: Compare wrapping 32-bit IDs only through modular helpers (`...Precedes`, `...PrecedesOrEquals`, `...Follows`, `...FollowsOrEquals`), and advance or retreat them through one helper per counter that skips reserved values.

- **Rationale:** XIDs and multixact IDs wrap around, so "older" means a signed 32-bit difference below zero, while special XIDs compare unsigned; a raw `<` on wrapped IDs would truncate live data. Reserved values (invalid, bootstrap, frozen, multixact 0) must never be handed out, and doing the skip in one helper per counter keeps it from being forgotten. Counters that must not wrap raise `ERRCODE_PROGRAM_LIMIT_EXCEEDED` instead.
- **Evidence:**
  - `src/include/access/transam.h:259-321`: `TransactionIdPrecedes` and friends (unsigned compare for permanent XIDs, `int32` difference otherwise); `src/include/access/multixact.h:30-56` `MultiXactIdPrecedes`/`PrecedesOrEquals`.
  - `src/include/access/transam.h:90-96`, `:124-138`: `TransactionIdAdvance` and `FullTransactionIdAdvance` step over special XIDs; `src/backend/access/transam/multixact.c:102-112` `NextMultiXactId`/`PreviousMultiXactId` skip 0.
  - SLRU truncation compares pages through ID-aware callbacks: `src/backend/access/transam/clog.c:1022-1053`, `subtrans.c:423-440`, `commit_ts.c:952-965`, `multixact.c:2818-2839`.
  - `src/backend/access/transam/xact.c:5533-5544`: subtransaction IDs refuse to wrap; `src/backend/access/transam/multixact.c:1117-1126`: 64-bit member offsets are checked for wrap anyway; `src/backend/access/transam/varsup.c:564-596`: OID wrap skips the reserved range, "relying on unsigned comparison".
  - `src/backend/access/heap/heapam.c:6474`, `:6958`: heap code compares XIDs and multixacts through the helpers (64 uses across `src/backend/access/heap/`).
  - `src/backend/access/transam/xlog.c:5958`, `:8529`, `:8597`: WAL code retreats and compares XIDs through `TransactionIdRetreat` and `TransactionIdPrecedes`.
  - Exceptions stated in the code: a sort comparator cannot use wraparound order, which "does not respect the triangle inequality" (`src/backend/access/transam/multixact.c:1411-1416`); member pages "never wrap around, so use the numbers verbatim" (`:2841-2850`); the B-tree stores 64-bit `FullTransactionId`s in deleted pages and compares them directly (`src/backend/access/nbtree/nbtpage.c:3126`).
  - Areas reached: C (xlog.c), D (transam.h, multixact.h, clog.c, subtrans.c, commit_ts.c, multixact.c, xact.c, varsup.c), E (heapam.c).
- **Check:** `rg` for `<`, `>`, `<=`, `>=` or `++` on ID-typed variables; each should go through a helper or carry a comment such as "relying on unsigned comparison". A violation is a raw relational operator or bare increment on a wrapping ID.
- **Applies when:** any identifier space wraps around or has reserved values.
- **Don't apply when:** the IDs are 64-bit and never wrap, or the comparison is a sort order that only needs to be consistent.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-007: Guard ID exhaustion with tiered limits computed from the oldest live ID (a point to start autovacuum, a warning point, a hard stop a few million short of wraparound) and check them on every assignment.

- **Rationale:** running past wraparound loses data silently. The tiers give automatic cleanup a chance first, then warn, then refuse new IDs while leaving a margin for repair. The multixact code repeats the transaction code on purpose and points back to it.
- **Evidence:**
  - `src/backend/access/transam/varsup.c:105-182`: checks at assignment against `xidVacLimit`, `xidWarnLimit` and `xidStopLimit`, with hints telling the operator what to run, and "Note that this coding also appears in GetNewMultiXactId".
  - `src/backend/access/transam/varsup.c:400-442`: limit computation (stop 3M and warn 100M before the wrap limit, vacuum from `autovacuum_freeze_max_age`), stored in shared state.
  - `src/backend/access/transam/multixact.c:1012-1103`: the same tiers for multixacts ("pretty much the same protections in GetNewTransactionId"); `:2118-2154` their computation.
  - `src/include/access/transam.h:222-226`: the limits as shared fields with one-line meanings.
  - Area reached: D only.
- **Check:** ID allocators compare the next ID against precomputed limits held in shared state, and the error tells the operator what to do. A violation is an allocator with no exhaustion check, or one that only fails at the hard limit.
- **Applies when:** a finite ID space is reclaimed by background cleanup.
- **Don't apply when:** IDs are effectively unbounded (64-bit offsets).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-008: Cap any single stored item at one third of the usable page so a page always holds a high key and two items, and reject larger items on both insert and bulk build through one check that raises an actionable `ERRCODE_PROGRAM_LIMIT_EXCEEDED` error.

- **Rationale:** the split algorithm assumes three items fit; admitting a larger item could make a later split impossible, so the limit is enforced at the door with a message that names the limit and suggests a workaround.
- **Evidence:**
  - `src/include/access/nbtree.h:155-169`: "We actually need to be able to fit three items on every page, so restrict any one item to 1/3", and `BTMaxItemSize`.
  - `src/backend/access/nbtree/nbtinsert.c:842-845`: `if (unlikely(insertstate->itemsz > BTMaxItemSize)) _bt_check_third_page(...)`; `src/backend/access/nbtree/nbtsort.c:835-837` the build path calls the same function.
  - `src/backend/access/nbtree/nbtutils.c:1147-1160`: `ERRCODE_PROGRAM_LIMIT_EXCEEDED`, the limit in the message, and a hint to index an MD5 hash.
  - `src/backend/access/nbtree/README:791-795`: the same rule in the design document.
  - Area reached: F only.
- **Check:** every path that adds user-derived items to pages (insert and build) checks the size limit with the same function. A violation is a path that relies on the page-add call failing later.
- **Applies when:** variable-size items share fixed-size pages under an algorithm with a minimum fan-out.
- **Don't apply when:** oversized items are moved out of line instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-LIM-009: Never compute a comparison result as `a - b` for 32-bit or wider values; compare explicitly and return -1/0/1, or use the `pg_cmp_*` helpers.

- **Rationale:** subtraction overflows for wide integers and silently corrupts ordering. Callers of the B-tree support functions must accept any negative or positive value, which a stress build checks by returning extreme values.
- **Evidence:**
  - `src/backend/access/nbtree/nbtcompare.c:25-28`: "routines that work on 32-bit or wider datatypes can't just return 'a - b'. That could overflow"; `:65-71` `#ifdef STRESS_SORT_INT_MIN` makes the results `INT_MIN`/`INT_MAX`; `:206-213` `btint4cmp` returns `A_GREATER_THAN_B`/`0`/`A_LESS_THAN_B`, while the 16-bit `btint2cmp` subtracts after widening to `int32` (`:134`).
  - `src/backend/access/nbtree/nbtinsert.c:3063`, `nbtpage.c:1501`, `nbtsplitloc.c:600`, `nbtutils.c:158`: qsort comparators return `pg_cmp_u32`/`pg_cmp_s16`/`pg_cmp_s32`.
  - `src/backend/storage/buffer/bufmgr.c:7551-7566`, `:7659-7667`: `rlocator_comparator` and `buffertag_comparator` compare each field explicitly and return -1/1.
  - `src/backend/access/transam/multixact.c:1424-1432`: `mxactMemberComparator` compares XIDs and status explicitly.
  - `src/backend/access/heap/heapam.c:8678-8686`: `index_delete_sort_cmp` returns `(blk1 < blk2) ? -1 : 1`; `src/backend/access/heap/vacuumlazy.c:2019` uses `pg_cmp_u16`.
  - Areas reached: A (bufmgr.c), D (multixact.c), E (heapam.c, vacuumlazy.c), F (nbtcompare.c and the comparators).
- **Check:** search comparators for `return a - b`-style results on types of 32 bits or more. A violation is any such subtraction; subtraction of values narrower than `int` after widening is accepted.
- **Applies when:** writing three-way comparators.
- **Don't apply when:** the operands are narrower than the result type.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### PGSTORE-PRF-001: In hot operations, test the cheapest disqualifying condition first and return early, keep the common case on a small inline fast path with the rare case out of line, and mark rare branches with `likely()`/`unlikely()`.

- **Rationale:** WAL insert and flush, buffer pinning, page pruning and visibility checks run for every change, page or tuple. A cached check, an early return or a predicted branch avoids a lock, a function call or a mispredict on the common path, and keeping the rare path out of line stops it bloating the caller.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:415-421` `GetPrivateRefCountEntrySlow` is `pg_noinline`, "big enough to not be worth inlining"; `:508-535` the inline one-entry lookup in front of it; `:7582-7588` `LockBufHdr` tries the lock once with `likely()` before setting up spin-delay; `:7620` `WaitBufHdrUnlocked` is `pg_noinline`.
  - `src/include/storage/bufmgr.h:327-340`: inline `LockBuffer` handles `BUFFER_LOCK_UNLOCK` in the header so the branch folds away when `mode` is constant.
  - `src/backend/storage/aio/read_stream.c:1037-1043`: a fast path for all-cached scans under `likely(stream->fast_path)`.
  - `src/backend/access/transam/xlog.c:2827-2829` `XLogFlush` "Quick exit if already known flushed"; `:1561-1566` returns before reading the insert position; `:803`, `:858` `unlikely`/`likely` on the special-record and normal-insert branches; `src/include/access/xlog_internal.h:373` `unlikely(!RmgrIdExists(rmid))`; `src/backend/access/transam/xlogreader.c:449`; `src/backend/access/transam/xlogprefetcher.c:996`.
  - `src/backend/access/heap/pruneheap.c:250-251` "It's important that it fall out quickly if there's not any use in pruning"; `:285-305` recovery, then the prune hint, then the horizon test, in order of cost.
  - `src/backend/access/heap/heapam_visibility.c:236-238`: `likely()` early return for the pre-9.0 moved flags; `src/backend/access/heap/visibilitymap.c:210-214` reuses the pinned map page if it is the right one.
  - `src/backend/access/index/amapi.c:136-139`: "shortcut for common case" returns the btree strategy before the generic catalog-driven lookup.
  - Areas reached: A, C, E, G.
- **Check:** in a hot function, cheap disqualifiers come before expensive calls and lock acquisition; a large rarely taken body is out of line; special-case or error branches carry a hint. A violation is a lock or expensive lookup taken before a check that could have avoided it.
- **Applies when:** a function runs per change, per page or per tuple, or is measured as hot.
- **Don't apply when:** the code runs rarely; hints and split paths then only add complexity.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-PRF-002: Hand off fsync work to a background process through a request queue, and fall back to doing it synchronously when the queue is full; requests that must not be lost retry instead.

- **Rationale:** checkpoint-time fsyncs batch many writes into one per file, but a durable write must never be dropped because the queue was full.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:1509-1557` `register_dirty_segment`: "try to pass off the fsync request to the checkpointer process. If that fails, just do the fsync locally"; the local `FileSync` is counted as a backend fsync.
  - `src/backend/storage/sync/sync.c:575-619` `RegisterSyncRequest`: local table, forward to the checkpointer, or retry when `retryOnError` is set.
  - `src/backend/storage/smgr/md.c:1573`, `:1587`: unlink and forget requests pass `retryOnError = true` because they cannot be dropped.
  - `src/backend/access/transam/slru.c:1062-1066`: SLRU segment writes do the same, "No space to enqueue sync request. Do it synchronously."
  - Strength is local: seen in areas B and D only.
- **Check:** deferred durability work has a guaranteed fallback path. A violation is a full queue that silently drops a sync request.
- **Applies when:** durability work can be batched by a helper process.
- **Don't apply when:** every write is synced inline.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRF-003: Keep allocation off the common path: preallocate working areas sized for the common case and grow them only outside the hot path or on a separate oversize path, and let callers opt out of results they do not need.

- **Rationale:** WAL record construction runs inside critical sections where allocation is forbidden; buffer pinning can run under a spinlock; B-tree descent and vacuum run per page or tuple. Designing the interface so the common case does not allocate avoids both failures and allocation churn.
- **Evidence:**
  - `src/include/access/xloginsert.h:22-29`: a minimum working area; "you must call XLogEnsureRecordSpace() first to allocate more working memory". `src/backend/access/transam/xloginsert.c:169-189` `XLogEnsureRecordSpace` is for "the exceptional cases" and asserts `CritSectionCount == 0`; `:1240-1245` callers needing many blocks call it before the loop.
  - `src/backend/access/transam/xlogreader.c:62-66`: a default decode buffer "large enough that typical users ... won't often need to use the 'oversized' memory allocation code path"; `:428-440`, `:522-525` allocation only for records that do not fit.
  - `src/backend/storage/buffer/bufmgr.c:242-261`: a small fixed array tracks pins with an overflow hash table, since "in most scenarios the number of pinned buffers will not exceed REFCOUNT_ARRAY_ENTRIES", and a reserve step lets the later fill "avoid doing memory allocations ... called with a spinlock held".
  - `src/backend/access/nbtree/nbtsearch.c:82-85`: the `returnstack` flag "allows callers that don't need a descent stack to avoid palloc churn".
  - `src/backend/access/nbtree/nbtree.c:1776-1778`: returns NULL "in the common case where no changes are needed ... we avoid allocating memory here as an optimization".
  - `src/backend/access/nbtree/nbtdedup.c:943-945`: avoids calling `_bt_form_posting()` "to save ourselves a second memory allocation".
  - Areas reached: A, C, F.
- **Check:** hot-path buffers are allocated at initialisation; any growth function asserts it is not in a critical section; per-item allocation happens only on the oversize path; functions that often produce nothing return a sentinel, and optional outputs sit behind a flag. A violation is `palloc` in the record-registration path, or an allocation whose result common callers discard.
- **Applies when:** a hot or allocation-forbidden path needs scratch space, or a per-row function often has nothing to return.
- **Don't apply when:** sizes vary so widely that preallocation would waste much memory, or the call is rare.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRF-004: Make a storage-extension hook that runs under the ID-generator lock return at once unless the new ID is the first on its page (allowing for the first ID after wraparound), and say in its header that it runs under that lock.

- **Rationale:** the hook runs on every ID assignment while a hot lock is held. With thousands of IDs per page, the early test turns almost every call into one comparison.
- **Evidence:**
  - `src/backend/access/transam/clog.c:935-955`: `ExtendCLOG` "is called while holding XidGenLock. We want it to be very fast most of the time"; "No work except at first XID of a page. But beware: just after wraparound, the first XID of page zero is FirstNormalTransactionId."
  - `src/backend/access/transam/subtrans.c:363-383`: `ExtendSUBTRANS`, the same header and test.
  - `src/backend/access/transam/commit_ts.c:809-841`: `ExtendCommitTs`, the same, after an unlocked "module not enabled" check.
  - `src/backend/access/transam/multixact.c:2284-2304`: `ExtendMultiXactOffset` under `MultiXactGenLock`, with `FirstMultiXactId` as the wraparound case.
  - Strength is local: the SLRU clients of area D only.
- **Check:** every `Extend*` hook starts with a page-boundary test and has a header naming the lock it runs under. A violation is an extension hook that takes a bank lock on every call.
- **Applies when:** a hook runs on a hot path under a contended lock and only rarely has work to do.
- **Don't apply when:** the hook has work on most calls.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRF-005: Look up shared cached state under a shared lock first, and take the lock exclusively only when the lookup misses or a change is needed, rechecking after the switch.

- **Rationale:** lookups far outnumber changes. Searching under a shared lock lets readers run in parallel; because the lock is released before the exclusive one is taken, the state is checked again afterwards.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:2224-2263`: `BufferAlloc` looks the tag up under the mapping partition lock in `LW_SHARED`, pins and returns on a hit, and on a miss releases it; `:2273-2280` it later takes the lock `LW_EXCLUSIVE` to insert and handles the case where another backend inserted the same tag first. `:719-722` the same shared lookup elsewhere.
  - `src/backend/access/transam/slru.c:638-687` `SimpleLruReadPage_ReadOnly`: "Try to find the page while holding only shared lock"; on a miss, "switch to normal exclusive lock and do regular read". `:1187-1196`: concurrent LRU-count updates under the shared lock are accepted, "the absolute worst possible consequence is a nonoptimal choice of page to evict".
  - Read-only SLRU callers use that entry point: `src/backend/access/transam/clog.c:754-756`, `src/backend/access/transam/subtrans.c:144-146`, `src/backend/access/transam/commit_ts.c:345-346`.
  - `src/backend/access/nbtree/nbtpage.c:406-440` `_bt_getroot`: reads the metapage with `BT_READ`, trades the read lock for a write lock only when the root must be created, and rechecks for a concurrent creation.
  - Areas reached: A, D, F.
- **Check:** read-only lookups take the shared mode; code that upgrades rechecks the condition after taking the exclusive lock. A violation is a pure read path that takes the lock exclusively, or an upgrade with no recheck.
- **Applies when:** a shared cache or structure is read far more than written and a shared lock mode exists.
- **Don't apply when:** writes are frequent, or a hit must update state that needs exclusive access.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRF-006: Cache a looked-up result only when it can never change, and say so where the cache is filled.

- **Rationale:** visibility checks ask about the same transaction over and over, so caching its status pays off; but caching an in-progress or sub-committed status would give wrong answers later.
- **Evidence:**
  - `src/backend/access/transam/transam.c:27-35`: a single-item cache for transaction-status lookups; `:81-91` "DO NOT cache status for unfinished or sub-committed transactions! We only cache status that is guaranteed not to change."; `:322-329` the commit LSN is served from that cache.
  - `src/backend/access/transam/multixact.c:514-516`: a "false" result from `MultiXactIdIsRunning` "is certain not to change, because it is not legal to add members to an existing MultiXactId".
  - `src/backend/access/transam/commit_ts.c:98-100`, `:316-324`: the last commit's timestamp is cached and served before reading the SLRU.
  - `src/backend/access/heap/heapam_visibility.c:115-125`: tuple hint bits, a per-tuple cache of commit status, are set for a committed transaction only once its commit record is known to be flushed, and always for an aborted one.
  - Strength is local: seen in areas D and E only.
- **Check:** at each memo or cache fill, look for a guard excluding states that can still change. A violation is a cache filled with a transient state.
- **Applies when:** lookups are repeated and some results are final.
- **Don't apply when:** no result is final.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRF-007: Batch per-item work per page or block: one visibility pass, one hint-bit permission, one WAL record and one relation extension cover many items instead of paying the fixed cost per item.

- **Rationale:** fixed costs (calls across translation units, lock or permission acquisition, record headers, relation extension) dominate when paid per tuple.
- **Evidence:**
  - `src/backend/access/heap/heapam_visibility.c:1676-1687`: `HeapTupleSatisfiesMVCCBatch` "is more efficient than doing HeapTupleSatisfiesMVCC() one-by-one", because it avoids a cross-translation-unit call per tuple and sets hint bits once.
  - `src/backend/access/heap/heapam_visibility.c:82-90`: the hint-bit permission is amortised across a page.
  - `src/backend/access/heap/heapam.c:2303-2306`: `heap_multi_insert` writes "just a single WAL record covering all of them" and locks the page once.
  - `src/backend/access/heap/hio.c:214-222`: extend "By multiple pages, if beneficial".
  - `src/backend/access/heap/pruneheap.c:2529-2531`: freeze plans are deduplicated "so that each distinct set of processing steps is only stored once in the WAL record".
  - `src/backend/access/nbtree/nbtree.c:1666-1667`: "We issue just one _bt_delitems_vacuum() call per page, so as to minimize WAL traffic."
  - `src/backend/access/transam/xloginsert.c:1240-1245`: pages are logged in batches, one WAL record per batch of `XLR_MAX_BLOCK_ID` pages.
  - Areas reached: C, E, F.
- **Check:** look for loops that call a per-item function with fixed overhead (a lock, a WAL record, an extension) that could be paid once per page. A violation is one WAL record per tuple where the tuples share a page.
- **Applies when:** items come naturally in groups (pages, blocks).
- **Don't apply when:** batching would hold locks much longer than the per-item cost saved.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-PRF-008: Shape WAL records for volume: register data that describes a page against that page's buffer so a full-page image makes it redundant, and register pages that redo rebuilds from scratch as `REGBUF_WILL_INIT`, with redo rebuilding them through `XLogInitBufferForRedo`.

- **Rationale:** data registered against a buffer is dropped when that buffer gets a full-page image, and a page that redo recreates entirely needs no image at all.
- **Evidence:**
  - `src/backend/access/transam/README:492-497`: "If XLogInsert decides that a full-page image of a block needs to be taken, the data associated with that block is not included"; `:575-578` `REGBUF_WILL_INIT` "suppresses a full page image, but the redo routine must re-generate the page from scratch". `src/backend/access/transam/xloginsert.c:702-708` implements the omission.
  - `src/backend/access/transam/generic_xlog.c:386-395`: generic WAL registers each page's delta as buffer data, or a forced image for a full rewrite.
  - `src/backend/access/heap/heapam.c:2118-2127`: when the tuple is the first on a new page, the record carries `XLOG_HEAP_INIT_PAGE` and the buffer is registered `REGBUF_WILL_INIT`; `:2167-2170` the tuple data is registered against the heap buffer; `src/backend/access/heap/heapam_xlog.c:446` redo rebuilds it with `XLogInitBufferForRedo`.
  - `src/include/access/nbtxlog.h:90-95`: a split logs the right page's items so XLogInsert does not "think the right page is new and store its whole page image"; `src/backend/access/nbtree/nbtinsert.c:2014` the right page is registered `REGBUF_WILL_INIT`; `:2025-2027` the new item is shown as belonging to the left page "so that it is not stored if XLogInsert decides it needs a full-page image"; `src/backend/access/nbtree/nbtdedup.c:258-260` "The intervals array is not in the buffer, but pretend that it is"; `src/backend/access/nbtree/nbtxlog.c:283-284` redo reconstructs the right page from scratch; `src/backend/access/nbtree/nbtpage.c:2296`, `:2723` further `REGBUF_WILL_INIT` pages, rebuilt at `nbtxlog.c:759`, `:838`.
  - Areas reached: C, E, F.
- **Check:** for each record, data describing a page is registered with that page's block, and blocks rebuilt by redo use `REGBUF_WILL_INIT` on the do side and init-for-redo on the redo side. A violation is main-data payload that duplicates a page image, or a `WILL_INIT` block that redo reads incrementally.
- **Applies when:** designing records for a physiological WAL with full-page images.
- **Don't apply when:** the log has no full-page images.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## DOC: Comments and documentation

### PGSTORE-DOC-001: Open every source file with the standard banner (file name, one-line purpose, copyright lines and the file's tree path), and for entry layers and multi-file subsystems add `NOTES`, `INTERFACE ROUTINES`, a file map or a design paragraph.

- **Rationale:** a reader landing in any file learns where they are, what the file is for and which functions are its entry points before reading code; the path survives copying. For metadata stores the design paragraph also states the crash-recovery contract up front.
- **Evidence:**
  - Search over the 82 in-scope backend `.c` files: all 82 open with a comment naming the file in its first lines and giving its `src/backend/...` path; 81 carry the copyright lines (`src/backend/access/transam/rmgr.c:1-7` does not); 68 label the path `IDENTIFICATION`, while 13 transam files and `tableamapi.c` give it unlabelled (e.g. `src/backend/access/transam/xloginsert.c:1-18`). Headers give the path without the label (`src/include/storage/bufpage.h:1-13`).
  - `src/backend/storage/aio/aio.c:1-37`: banner with a map of the AIO files (`:13-27`) and a pointer to README.md.
  - `src/backend/storage/file/fd.c:9-33`: `IDENTIFICATION`, `NOTES:` and `INTERFACE ROUTINES`.
  - `src/backend/access/transam/clog.c:14`, `src/backend/access/transam/subtrans.c:18`, `src/backend/access/transam/commit_ts.c:9`, `src/backend/access/transam/multixact.c:27`: each SLRU-backed module's banner has an "XLOG interactions" paragraph saying what it logs and why that is enough ("There are no XLOG interactions" for subtrans).
  - `src/backend/access/heap/heapam.c:10-25` and `src/backend/access/heap/visibilitymap.c:10-23`: `IDENTIFICATION`, `INTERFACE ROUTINES`, `NOTES`.
  - `src/backend/access/nbtree/nbtpage.c:11-14` `IDENTIFICATION` then `NOTES` on page layout; `src/backend/access/nbtree/nbtsort.c:6` `NOTES` on the build algorithm.
  - `src/backend/access/table/tableam.c:10-13`, `src/backend/access/index/indexam.c:10-37`, `src/backend/access/common/relation.c:10-13`: `IDENTIFICATION`, `INTERFACE ROUTINES`, `NOTES`.
  - Areas reached: all seven (A to G).
- **Check:** every `.c` and `.h` starts with the banner in this shape; files exporting several entry points list them, and modules owning persistent state say how it survives a crash. A violation is a file with no purpose line or path, or a stale routine list.
- **Applies when:** a multi-file codebase with many contributors.
- **Don't apply when:** the project mandates a different header (an SPDX licence line, for example); keep it short in tiny files.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-DOC-002: Give each non-trivial function a header comment stating its behaviour, arguments, return values and the caller's obligations: locks and pins held on entry and on return (including failure exits), whether it may run in a critical section, lifetime of returned pointers, and what cannot be undone.

- **Rationale:** lock, pin, ordering and irreversibility contracts are not expressible in C types and are where storage bugs come from; the header is where reviewers check callers against them.
- **Evidence:**
  - Search (heuristic over function definitions at column 0): the share of definitions preceded by a header comment is 93% in A, 77% in B, 92% in C, 91% in D, 86% in E, 78% in F, 86% in G.
  - `src/backend/storage/buffer/freelist.c:168-182` `StrategyGetBuffer`: what the caller must ensure and that the buffer is pinned on return; `src/backend/storage/aio/read_stream.c:1020-1027` `read_stream_next_buffer`: lifetime of `*per_buffer_data`.
  - `src/backend/storage/smgr/smgr.c:860-873` `smgrtruncate`: "can't be rolled back", caller must hold AccessExclusiveLock, critical-section use; `src/backend/storage/smgr/md.c:1288-1299` `mdtruncate`: "Guaranteed not to allocate memory, so it can be used in a critical section"; `src/backend/storage/aio/aio.c:155` lifetime of `*ret`.
  - `src/backend/access/transam/xlog.c:2323-2324` "Must be called with WALWriteLock held"; `:1541-1543` call order before acquiring the lock; `src/backend/access/transam/xlogutils.c:277-288` the return codes, and the buffer is locked on return; `src/backend/access/transam/generic_xlog.c:441` "caller is responsible for releasing locks/pins".
  - `src/backend/access/heap/pruneheap.c:253` "Caller must have pin on the buffer, and must *not* have a lock on it"; `:1113`; `src/backend/access/heap/hio.c:32`; `src/backend/access/heap/heapam_visibility.c:10-11`.
  - `src/backend/access/nbtree/nbtsearch.c:76`, `:87` `_bt_search() -- ...`: the leaf buffer "is locked and pinned. No locks are held on the parent pages"; `src/backend/access/nbtree/nbtinsert.c:1485` returns the right sibling "pinned and write-locked"; `src/backend/access/nbtree/nbtpage.c:2342` "Must hold pin and lock on leafbuf at entry"; `src/backend/access/nbtree/nbtsearch.c:1972` state on return, including the no-page case.
  - `src/backend/access/table/table.c:30` the dashed `table_open` header; `src/include/access/tableam.h:1520-1541` `table_tuple_delete` with an "NB:" warning and "Input parameters:"/"Output parameters:" lists.
  - The comment often opens with the function's name (nbtree uses `name() -- purpose`, the interface layer a dashed form), but this varies by area and is not a rule.
  - Areas reached: all seven (A to G).
- **Check:** each exported or cross-file function has a header comment; a function taking or returning a buffer or locked object names the lock and pin state on entry and exit. A violation is a constraint (lock, ordering, critical section, irreversibility) discoverable only by reading callers.
- **Applies when:** functions carry contracts beyond their types, or resources pass across calls and are released by someone other than the acquirer.
- **Don't apply when:** trivial accessors or one-line wrappers whose name says it all, or resources scoped lexically (RAII, `with` blocks).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-DOC-003: Keep each subsystem's design, invariants and locking protocol in a README in its source directory, draw binary layouts at the top of the format header, and have code point to them instead of re-explaining.

- **Rationale:** rules that span many functions (buffer access rules, WAL-before-data, HOT chains, tuple locking, the B-tree concurrency argument) need one narrative home; code comments cite it and stay local.
- **Evidence:**
  - `src/backend/storage/buffer/README:43` "Buffer access rules:" (numbered rules to `:111`); `src/backend/storage/page/README:15` "The checksum is not valid at all times on a data page!!"; `src/backend/storage/buffer/freelist.c:431` "See buffer/README for rationales"; `src/backend/storage/buffer/bufmgr.c:925`, `:1172`, `:5768`.
  - `src/include/storage/bufpage.h:31-43`: the page layout drawn as a box diagram.
  - `src/backend/storage/aio/README.md`, referenced from `src/backend/storage/aio/aio.c:7`, `:27`; `src/backend/storage/smgr/README`.
  - `src/backend/access/transam/README:399-405` "notes about non-obvious aspects of its design", `:437` the schema for a WAL-logged action; `src/backend/access/transam/xloginsert.c:9-10` "See access/transam/README for details", `:255-257` "violating one of the rules in access/transam/README"; `src/include/access/xlogrecord.h:20-40` the record layout, `:210-211` structs "here just for documentation purposes".
  - `src/backend/access/transam/xact.c:6` "See src/backend/access/transam/README for more information."
  - `src/backend/access/heap/README.HOT` and `src/backend/access/heap/README.tuplock`; `src/backend/access/heap/heapam.c:4746` "See README.tuplock for a thorough explanation of this mechanism."
  - `src/backend/access/nbtree/README:6` names the published algorithm implemented; `src/backend/access/nbtree/nbtpage.c:1809`, `src/backend/access/nbtree/nbtinsert.c:1483`, `src/include/access/nbtree.h:37` point to it.
  - Areas reached: A, B, C, D, E, F.
- **Check:** a subsystem with cross-function rules has a README covering them; each binary format has a layout comment; code relying on a README rule cites it. A violation is a cross-file invariant stated only in one function's comment, or explained differently in several.
- **Applies when:** invariants or protocols span several functions or files.
- **Don't apply when:** the module is self-contained enough for its own header comments.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-DOC-004: Where code mirrors, duplicates or must change with code elsewhere, say so at the copy, naming the other place, and where possible at both ends.

- **Rationale:** parallel paths (commit and prepare, XID and multixact limits, size calculations and the code that fills the space) must evolve in step, and the cross-reference is the only thing that warns someone editing one of them.
- **Evidence:**
  - `src/backend/storage/buffer/freelist.c:279`, `:668` "See equivalent code in PinBuffer()"; `:433-434` "if you change the ring size for BAS_BULKREAD, see also SYNC_SCAN_REPORT_INTERVAL"; `src/backend/storage/buffer/bufmgr.c:2297` "remaining code should match code at top of routine"; `src/backend/storage/buffer/localbuf.c:180` "Like FlushBuffer(), just for local buffers."
  - `src/backend/access/transam/rmgr.c:46` "must be kept in sync with RmgrData definition in xlog_internal.h", and the other end at `src/include/access/xlog_internal.h:330-331`; `src/backend/access/transam/xlog.c:1144-1145` the space calculation "must match the code in CopyXLogRecordToWAL".
  - `src/backend/access/transam/xact.c:2283` "if you change this routine, better look at PrepareTransaction too!" and `:2572` the reverse; `:1343` "see RecordTransactionCommitPrepared also"; `:760-761`; `src/backend/access/transam/varsup.c:111` "this coding also appears in GetNewMultiXactId", with `src/backend/access/transam/multixact.c:1016` pointing back; `src/backend/access/transam/subtrans.c:425`, `src/backend/access/transam/commit_ts.c:931` "Analogous to CLOGPagePrecedes()".
  - `src/include/access/nbtree.h:285` "keep the two in sync"; `src/backend/access/nbtree/nbtdedup.c:509`, `:943` "This calculation needs to match the code used within _bt_form_posting()"; `:827` "needs to match nbtsplitloc.c"; `src/backend/access/nbtree/nbtsearch.c:1028`.
  - Areas reached: A, C, D, F.
- **Check:** for deliberately duplicated logic or coupled constants, each copy names the other. A violation is a near-copy, or a pair of sites that must change together, with no pointer, or with a pointer on one side only where both are editable.
- **Applies when:** duplication is deliberate, or two places must change together.
- **Don't apply when:** the duplication can be factored out at no cost.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-DOC-005: Mark known compromises with an `XXX` comment (occasionally `HACK`) that says what is wrong and what would be better.

- **Rationale:** readers can tell deliberate trade-offs from oversights, and future work is findable by grep.
- **Evidence:**
  - Search: 69 `XXX` markers across the in-scope backend `.c` files, in all seven areas (A 9, B 6, C 11, D 12, E 24, F 3, G 4).
  - `src/backend/storage/buffer/bufmgr.c:1121` "XXX: Should we control this via a flag?".
  - `src/backend/storage/smgr/md.c:238` "XXX this is a fairly ugly violation of module layering"; `src/backend/storage/aio/aio.c:488`, `:823`; `src/include/storage/aio_internal.h:132`, `:373`; `src/backend/storage/sync/sync.c:600-604`.
  - `src/backend/access/transam/xlog.c:3732` "XXX this is currently extremely conservative"; `src/backend/access/transam/xact.c:1416`, `:1860` "XXX do we really need a critical section here?".
  - `src/backend/access/index/indexam.c:606` "XXX: we should assert that a snapshot is pushed or registered"; `src/backend/access/index/genam.c:511`; `src/backend/access/table/tableam.c:750` "HACK:".
  - Areas reached: all seven (A to G).
- **Check:** a known shortcut carries an `XXX` naming the problem and the better design. A violation is a bare TODO with no reason, or an obvious layering violation with no comment.
- **Applies when:** the code knowingly falls short of the ideal.
- **Don't apply when:** debt is tracked only in an issue tracker by policy, or the code is simply unfinished; that needs a fix, not a marker.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-DOC-006: Explain non-obvious safety reasoning, required step order and rejected alternatives at the point of the code, spelling out the failure scenario they prevent.

- **Rationale:** many storage and recovery choices (keep an empty first segment, PANIC on fsync failure, advance the counter only after extending clog) look wasteful or wrong until the crash or concurrency scenario is written down; recording it stops them being "fixed" back.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:285-300`: a numbered scenario for why the first segment is truncated rather than unlinked until the next checkpoint; `:1433-1439` why inactive segments are synced too.
  - `src/backend/storage/file/fd.c:3974-3983`: why fsync failure must PANIC unless `data_sync_retry` is set.
  - `src/backend/storage/aio/aio.c:1067-1071`: the deadlock scenario that batch mode must avoid.
  - `src/backend/access/transam/xlog.c:2957-2971`: why a flush request past the end of WAL is ERROR, not PANIC ("This scenario actually happened in the field several times with 7.1 releases").
  - `src/backend/access/transam/xlogutils.c:506-512`: why missing files are created during replay; the earlier design "risks losing valuable data".
  - `src/backend/access/transam/xlogarchive.c:85-89`: why the archived copy is not compared with the local one.
  - `src/backend/access/transam/varsup.c:203-208`, `:211-215`: the counter advances only after `ExtendCLOG()` succeeds, and the XID goes into the ProcArray before the lock is released.
  - `src/backend/access/transam/xact.c:2442-2446` "must be done _before_ releasing locks we hold and _after_ RecordTransactionCommit"; `:2454-2458` the ordering of post-commit cleanup.
  - `src/backend/access/transam/twophase.c:1570-1577` "The order of operations here is critical"; `:1237-1243`; `src/backend/access/transam/clog.c:1000-1002`.
  - Areas reached: B, C, D.
- **Check:** code that looks redundant, wasteful or order-sensitive for safety reasons has a comment naming the scenario or the required order and why; a surprising choice names the rejected alternative. A violation is a defensive step or reorder-sensitive sequence with no explanation.
- **Applies when:** crash-safety, concurrency or recovery code, or code embodying hard-won decisions.
- **Don't apply when:** the code is obvious and its steps really are independent.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-DOC-007: Justify each micro-optimisation in a comment that names the cost it avoids (profiles, code generation, vectorisation, branch prediction, cache-line traffic).

- **Rationale:** an odd-looking construct (looping past a match, testing modes by `if` instead of `switch`, padding a struct) would otherwise be "simplified" back.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:330-333` "iterating till the end of the array allows compiler-autovectorization"; `:530-534` inlining the miss case "empirically doesn't seem worth it"; `:6624-6628` "While a switch (mode) would be nice, at least gcc generates considerably worse code for it"; `:7582-7584` "shows up in profiles".
  - `src/include/storage/bufmgr.h:327-332`: branch prediction; `src/backend/storage/aio/read_stream.c:535`, `:684` "without using % operator"; `src/backend/storage/page/bufpage.c:452-453` "can often be fairly hot"; `src/include/storage/checksum_impl.h:75` vectorisation.
  - `src/backend/access/transam/xlog.c:379-384`: the insertion-lock array stride is a power of 2 so "individual slots don't cross cache line boundaries"; `:415-421` padding keeps rarely updated fields off the contended cache line; `:1419-1424` lock affinity avoids bouncing cache lines.
  - `src/backend/access/heap/heapam_visibility.c:1683-1687`: why the batch form is faster; `:1173` "run infomask-only check first, for performance".
  - Areas reached: A, C, E.
- **Check:** every non-obvious construct chosen for speed has an adjacent comment giving the reason.
- **Applies when:** performance tricks reduce readability.
- **Don't apply when:** the code is the obvious form.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-DOC-008: Write the implementer's contract beside each callback's declaration in a pluggable interface: what it may assume, what it must guarantee, what must not be held, and what must be provided or updated together.

- **Rationale:** extension authors and other implementers see only the header. A rule that lives only in the core implementation is invisible to them.
- **Evidence:**
  - `src/include/storage/aio.h:213-239`: `PgAioHandleCallbacks` documents each callback; `complete_shared` "is called in a critical section" and runs in whichever backend completed the IO.
  - `src/include/access/xlogreader.h:72-115`: `XLogReaderRoutine` states what `page_read` "shall" read and return and what `segment_open`/`segment_close` must set.
  - `src/include/access/slru.h:156-176`: `PagePrecedes` "must use modular arithmetic" for SLRUs that truncate; `errdetail_for_io_error` "is expected to call errdetail()".
  - `src/include/access/tableam.h:387-402` "Implementations must either provide both of these functions, or neither"; `:851-855` "not acceptable to hold deadlock prone resources such as lwlocks"; `:318-319` "remember to update when adding a callback"; `src/include/access/amapi.h:289-293` new properties "should also (usually) be exposed via the property API".
  - Areas reached: B, C, D, G.
- **Check:** each callback member of an interface struct has a comment saying what it may assume and what it must guarantee, including locking and critical-section constraints. A violation is a callback whose constraints appear only in the core code that calls it.
- **Applies when:** adding or changing a callback in a pluggable interface.
- **Don't apply when:** the callback is internal-only and has exactly one implementation.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGSTORE-DOC-009: Wrap indented comment blocks whose layout matters (lists, numbered steps, payload layouts) in `/*----------` markers so pgindent leaves their line breaks alone.

- **Rationale:** pgindent reflows indented comments as plain text; the dash marker preserves hand-laid-out lists of cases and steps.
- **Evidence:**
  - `doc/src/sgml/sources.sgml:42-52`: pgindent "will re-flow indented comment blocks as though they were plain text. If you want to preserve the line breaks in an indented block, add dashes like this"; `src/tools/pgindent/README:112-118` the same.
  - `src/backend/storage/file/fd.c:1053`, `src/backend/storage/smgr/bulk_write.c:145`.
  - `src/backend/access/transam/xlog.c:824-836`: the numbered two-step insertion protocol; `src/backend/access/transam/varsup.c:101`, `src/backend/access/transam/multixact.c:1007`.
  - `src/backend/access/heap/heapam.c:6623-6630`: a bulleted list of differences from `heap_update`.
  - `src/backend/access/nbtree/nbtsearch.c:956` the start-key rules; `src/backend/access/nbtree/nbtinsert.c:924` the (a)/(b)/(c) list; `:1088` a function header with a list; `src/include/access/nbtxlog.h:228` `/*----` around a payload layout.
  - Search: such markers (outside banners) appear 3 times in B, 7 in C, 2 in D, 9 in E and 8 in F of the area `.c` files.
  - Areas reached: B, C, D, E, F.
- **Check:** an indented comment containing a list, numbered steps or alignment is dash-protected. A violation is a list comment the formatter will merge into a paragraph.
- **Applies when:** the project runs an automatic comment reflower.
- **Don't apply when:** no formatter touches comments, or the block starts in column 1 (which pgindent preserves anyway).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## TST: Testing and debug support

### PGSTORE-TST-001: Give every resource manager that changes pages a mask function that blanks the fields allowed to differ between primary and replay (LSN, checksum, hint bits, unused space and the AM's own unlogged fields), built from the shared `bufmask.c` helpers, and make redo reproduce the page byte for byte otherwise, so WAL consistency checking can compare whole pages.

- **Rationale:** comparing the replayed page with a full-page image taken on the primary catches redo bugs that would otherwise surface later as silent divergence. The comparison only works if fields legitimately set without WAL are masked, and if redo rebuilds pages in the same physical layout; the mask function also documents which fields are not WAL-logged.
- **Evidence:**
  - `src/backend/access/transam/xloginsert.c:654-655` sets `XLR_CHECK_CONSISTENCY` when `wal_consistency_checking` is on for the rmgr; `:717-726` forces an image for each changed block; `:793-800` the image is applied at replay only when `BKPIMAGE_APPLY` is set (so a check-only image is never applied).
  - `src/backend/access/transam/xlogrecovery.c:1982-1983` calls `verifyBackupPageConsistency` after redo; `:2539-2542` masks both images with `rm_mask`; `:2545-2550` `memcmp` and `elog(FATAL, "inconsistent page found ...")`.
  - `src/include/access/rmgrlist.h:37-39,48` heap, heap2, btree and generic rmgrs register `heap_mask`/`btree_mask`/`generic_mask`; the rmgrs that change no buffer pages (XLOG, Transaction, CLOG, MultiXact, CommitTs, ...) pass NULL.
  - `src/backend/access/common/bufmask.c:31-37` LSN and checksum, `:46-62` page-header hint fields "since they can be set without emitting any WAL", `:69-85` unused space, `:93-108` line-pointer flags, `:116-129` deleted-page content.
  - `src/backend/access/heap/heapam_xlog.c:1382-1390` `heap_mask` starts from the shared helpers; `:1402-1414` tuple hint bits, `:1416-1420` command id (replay uses `FirstCommandId`), `:1422-1436` speculative token, `:1439-1444` states what is deliberately not masked, `:1446-1456` alignment padding.
  - `src/backend/access/nbtree/nbtxlog.c:1081-1089` `btree_mask` starts from the shared helpers; `:1093-1101` LP flags on leaves, `:1103-1116` `BTP_HAS_GARBAGE`, `BTP_SPLIT_END` and cycle id. `src/backend/access/transam/generic_xlog.c:539-544` `generic_mask`.
  - `src/backend/access/nbtree/nbtxlog.c:305-311` split redo rebuilds the left page in item order: "Retaining the same physical order makes WAL consistency checking possible"; `src/backend/access/nbtree/nbtinsert.c:1816-1817` and `:2575-2576` the do-path "*must* insert ... in item-number order, for the benefit of `_bt_restore_page()`".
  - `src/test/recovery/t/027_stream_regress.pl:36-42` runs the regression suite on a standby with `wal_consistency_checking = all` when opted into.
  - Areas: A (bufmask.c), C (xloginsert.c, xlogrecovery.c, generic_xlog.c), E (heapam_xlog.c), F (nbtxlog.c, nbtinsert.c), G (027_stream_regress.pl).
- **Check:** every rmgr whose redo modifies buffer pages has a non-NULL mask callback that calls the `bufmask.c` helpers it needs; every page field the do-path sets without WAL is masked there, and no WAL-logged field is masked; redo builds pages in the same physical order as the do-path. A violation is a new page-level rmgr with a NULL mask, an unlogged hint left unmasked, or redo that produces the same logical content in a different layout.
- **Applies when:** a system replays physical logs onto pages and could diverge silently from the original.
- **Don't apply when:** replay is logical and results are compared at a higher level, or nothing compares replayed state with the original.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TST-002: Put named injection points at failure and race windows that ordinary inputs cannot reach, make a point that fires inside a critical section safe by loading it beforehand (`INJECTION_POINT_LOAD` before the section, `INJECTION_POINT_CACHED` inside), and have tests reach each point deterministically with a `wait` action plus `wait_for_event`/wakeup or by polling `wait_event`, never with a fixed sleep.

- **Rationale:** commit, checkpoint, split and AIO races are too narrow to hit by timing, and interrupted multi-step changes are otherwise reached only by real crashes. A named point lets a test stop a backend exactly there. Loading the point first avoids allocation or file access inside a critical section, where both are forbidden. Waiting for the event instead of sleeping keeps tests stable on slow machines.
- **Evidence:**
  - `src/backend/storage/aio/aio.c:538` `INJECTION_POINT("aio-process-completion-before-shared", ioh)`; `src/backend/storage/aio/method_worker.c:884-888` "To be able to exercise the reopen-fails path, allow injection points".
  - `src/backend/access/transam/xlog.c:7093-7095` "Run these points outside the critical section", with `INJECTION_POINT_LOAD("create-checkpoint-run")`, then `:7253` `INJECTION_POINT_CACHED`; `:6267`, `:7481`, `:7866`, `:7943` points around promotion cleanup, old WAL removal and restartpoints.
  - `src/backend/access/transam/xact.c:1381-1382` "Load the injection point before entering the critical section", `:1550-1554` cached point between the commit WAL flush and the clog update; `:1933` `transaction-abort-after-clog`; `src/backend/access/transam/multixact.c:758-759`, `:775`; `src/backend/access/transam/twophase.c:2370-2379` (load, `START_CRIT_SECTION`, cached).
  - `src/backend/access/nbtree/nbtinsert.c:1256-1260` points between a page split and the parent insert, `:2312` on the finish-incomplete-split path; `src/backend/access/nbtree/nbtpage.c:2390` between page-deletion stages, `:2039` on the repair path.
  - `src/backend/access/index/genam.c:857` and `src/backend/access/heap/heapam.c:3374` plain points outside any critical section.
  - Every injection point in the in-scope transam, heap, nbtree and index files and in AIO has at least one test naming it (search of `src/test` per point name; e.g. `create-restart-point` in `041_checkpoint_at_promote.pl`, `checkpoint-before-old-wal-removal` in `046`/`047`, `create-checkpoint-run` in `050`, `transaction-abort-after-clog` in `injection_points/specs/multixact-aborted-updater.spec:37`).
  - `src/test/recovery/t/041_checkpoint_at_promote.pl:68` attach with `'wait'`, `:89` `wait_for_event('checkpointer', 'create-restart-point')`, `:106` `injection_points_wakeup`; `src/test/modules/test_slru/t/001_multixact.pl:39`, `:48` the same for `multixact-create-from-members`; `src/test/recovery/t/057_snapshot_commit_race.pl:71-72`, `:81-83` attach then `poll_query_until` on `wait_event = 'commit-before-clog-update'`; `src/test/modules/test_aio/t/001_aio.pl:85-118` `query_wait_block` polls `pg_stat_activity.wait_event`. `wait_for_event` appears in 8 recovery scripts (search).
  - `src/test/modules/nbtree/sql/nbtree_incomplete_splits.sql:22`, `:28`, `:109` `injection_points_set_local()`, the finish point attached as `'notice'` and the leave-incomplete point as `'error'`; `nbtree_half_dead_pages.sql:42`, `:48`, `:60` the same pattern for page deletion.
  - `doc/src/sgml/xfunc.sgml:3911-3922` states the load-then-cached form for critical sections.
  - Exception: the AIO points fire as plain `INJECTION_POINT` inside a critical section (`aio.c:523-532` "Expects to be called in a critical section"); there the test module preloads them in every process instead, `src/test/modules/test_aio/test_aio.c:112-125` and `:131-142` "Pre-load the injection points now, so we can call them in a critical section".
  - Sleeps in the TAP scripts that attach injection points occur only inside bounded polling loops for a condition (e.g. `041_checkpoint_at_promote.pl:110-119` polls the log), not as the synchronisation itself.
  - Areas: B (aio.c, method_worker.c), C (xlog.c), D (xact.c, multixact.c, twophase.c), E (heapam.c), F (nbtinsert.c, nbtpage.c), G (genam.c and the tests).
- **Check:** each hard-to-reach failure or race window in commit, checkpoint, structural-change or I/O completion code has a named point and a test that uses it; any point reachable inside `START_CRIT_SECTION` is either loaded before the section and fired with `INJECTION_POINT_CACHED`, or preloaded by its test module in every process. A test that needs a backend at a point uses a `wait` action and waits for the event. A violation is an un-preloaded plain `INJECTION_POINT` inside a critical section, a point no test names, or a test that sleeps a fixed time hoping the other process got there.
- **Applies when:** correctness depends on ordering across processes or on crash timing in windows too narrow to hit by chance.
- **Don't apply when:** the path is reachable with ordinary inputs, or the injection framework cannot be compiled out of production builds.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TST-003: Tell Valgrind the buffer access rules with client requests: the buffer manager marks a page `NOACCESS` when the backend's last pin is dropped and `DEFINED` on its first pin, an access method that allows page access only under a buffer lock superimposes the same requests in its lock and unlock wrappers, and code that must touch buffer memory without a pin re-marks it for that span.

- **Rationale:** the buffer pool is one big shared allocation, so Valgrind cannot see misuse on its own. The client requests turn "touched an unpinned buffer" (or, in the B-tree, "dereferenced a page pointer after unlocking") into a reported error in test runs, at no cost to builds without `USE_VALGRIND`.
- **Evidence:**
  - `src/backend/storage/buffer/bufmgr.c:3502-3513` NOACCESS when the private refcount reaches zero, noting that AM code may already have marked it; `:3545-3556` DEFINED on the first pin; `:5664-5667` the same in the second unpin path.
  - `src/backend/storage/buffer/localbuf.c:848-855` DEFINED on local-buffer pin, `:892-893` NOACCESS on unpin.
  - `src/backend/storage/buffer/bufmgr.c:8636-8646`, `:8667-8670` AIO completion of a buffer this process does not pin marks it DEFINED for verification and NOACCESS again after; `src/backend/storage/aio/method_worker.c:893-909` an IO worker, which never pins, marks the iovecs UNDEFINED before reading into them.
  - `src/backend/access/nbtree/nbtpage.c:845` "raw LockBuffer() calls are disallowed in nbtree"; `:1066-1092` `_bt_lockbuf` marks DEFINED, with the comment that nbtree's requests "are superimposed on top of the bufmgr.c buffer pin client requests"; `:1098-1111` `_bt_unlockbuf` checks DEFINED then marks NOACCESS; `:1047-1052` `_bt_relbuf`, `:1124-1128` `_bt_conditionallockbuf`, `:978-985` `_bt_allocbuf` repeats the request where it cannot use the wrapper. The only `LockBuffer`/`ConditionalLockBuffer` calls in `access/nbtree/` are inside these wrappers (search).
  - `src/backend/storage/page/bufpage.c:336-348` `VALGRIND_CHECK_MEM_IS_DEFINED` on every item added to a page; `src/backend/storage/aio/read_stream.c:278-284` per-buffer data made UNDEFINED before each callback, `:1297-1323` the previous entry wiped or made NOACCESS "to trip up client code that is holding a dangling pointer".
  - `src/include/pg_config_manual.h:240-247` states the design: detection of "buffer accesses that take place without holding a buffer pin (or without holding a buffer lock in the case of index access methods that superimpose their own custom client requests ...)".
  - The heap uses only the pin-level requests; the lock-level layer is nbtree's.
  - Areas: A (bufmgr.c, localbuf.c, bufpage.c, read_stream.c), B (method_worker.c), F (nbtpage.c).
- **Check:** every pin/unpin path in the buffer manager carries the matching request; in an AM that adopts the lock-level layer, every lock-state transition goes through a wrapper with the request; any code reading or writing buffer memory without holding a pin re-marks it and restores the mark after. A violation is a new unpin path without NOACCESS, or a raw `LockBuffer` in nbtree.
- **Applies when:** the program manages its own memory pool with access rules (pins, locks) that a memory checker cannot infer, and tests run under such a checker.
- **Don't apply when:** no memory checker is used, or the language runtime already enforces memory access.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-TST-004: Put expensive self-checks, debug tracing, fault simulation and stress modes behind named compile-time switches (`*_DEBUG`, `DEBUG_*`, `TRACE_*`, `SIMULATE_*`, `STRESS_*`, `CHECK_*`, `*_STATS`), off by default and each confined to its own `#ifdef` block, so a normal build compiles none of it.

- **Rationale:** rare paths (short reads, ineffective suffix truncation, extreme comparator results) and costly cross-checks can be exercised by building with one define, without runtime cost, GUCs or format changes in production builds.
- **Evidence:**
  - `src/backend/storage/smgr/md.c:499-502` "This assert is too expensive to have on normally" under `CHECK_WRITE_VS_EXTEND` (also `:563`, `:1075`); `:914-916` `SIMULATE_SHORT_READ` and `:1131-1133` `SIMULATE_SHORT_WRITE` cap transfers at 4096 bytes. `src/backend/storage/file/fd.c:176-186` `FDDEBUG` tracing macro; `src/backend/storage/aio/method_worker.c:68-69` commented-out `PGAIO_WORKER_SHOW_PS_INFO`.
  - `src/include/access/xlog.h:152-154`, `src/backend/access/transam/xlog.c:144-146` the `XLOG_DEBUG` run-time flag exists only under `WAL_DEBUG`; `xlog.c:1046-1110` each inserted record is reassembled, decoded and described; `src/backend/access/transam/generic_xlog.c:247-261` the computed delta is re-applied and compared, `elog(ERROR, "result of generic xlog apply does not match")`; `src/backend/access/transam/xlogrecovery.c:1725-1740` each replayed record is logged. `src/backend/access/transam/xlogprefetcher.c:552` `XLOGPREFETCHER_DEBUG_LEVEL`.
  - `src/backend/access/transam/multixact.c:303-312` `MULTIXACT_DEBUG` turns `debug_elog*` into `elog`, otherwise empty macros.
  - `src/backend/access/heap/visibilitymap.c:166-168` `TRACE_VISIBILITYMAP` (also `:270`, `:333`, `:436`).
  - `src/backend/access/nbtree/nbtutils.c:712-715` `DEBUG_NO_TRUNCATE` "Force truncation to be ineffective for testing purposes"; `src/backend/access/nbtree/nbtpreprocesskeys.c:2437-2440` `DEBUG_DISABLE_SKIP_SCAN`; `src/backend/access/nbtree/nbtpage.c:3057-3062` `DEBUG_BTREE_PENDING_FSM` sleeps to make recycling likely; `src/backend/access/nbtree/nbtcompare.c:65-67` `STRESS_SORT_INT_MIN`; `src/backend/access/nbtree/nbtsort.c:305` `BTREE_BUILD_STATS`, `:73-76`, `:1416` `DISABLE_LEADER_PARTICIPATION`.
  - `src/backend/storage/buffer/bufmgr.c:3940-3944` `BGW_DEBUG` (seven blocks); `src/backend/storage/buffer/localbuf.c:508-510` `LBDEBUG`; `src/backend/storage/page/bufpage.c:885-888` `CLOBBER_FREED_MEMORY` fills truncated line pointers with 0x7F.
  - `src/include/pg_config_manual.h:357`, `:363`, `:368` documents switches such as `WAL_DEBUG` as commented-out defines.
  - Search over the in-scope directories for `#ifdef` on such names: 64 sites, every one a self-contained block; most are a few lines, the `WAL_DEBUG` blocks in `xlog.c` are larger (up to ~65 lines) but still one block each.
  - Areas: A (bufmgr.c, localbuf.c, bufpage.c), B (md.c, fd.c, method_worker.c), C (xlog.c, generic_xlog.c, xlogrecovery.c, xlogprefetcher.c), D (multixact.c), E (visibilitymap.c), F (nbtree files).
- **Check:** debug logging, costly checks and forced rare paths sit inside an `#ifdef` on a switch named for what it does, undefined by default; a self-check under the switch compares results rather than only printing where it can. A violation is debugging code left unconditional, fault simulation with no switch, or a switch that changes the on-disk format.
- **Applies when:** optimisations or rare I/O conditions hide code paths that tests rarely reach, or a check is too slow for assertion builds.
- **Don't apply when:** the check is cheap enough for always-on assertions, or the path can be forced by a run-time test hook such as an injection point.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGSTORE-TST-005: In assert builds, have each SLRU client run the shared `SlruPagePrecedesUnitTests` on its page-ordering callback when its shared memory is initialised; an SLRU that does not meet the tests' criteria says so in a comment.

- **Rationale:** wraparound page comparison has edge cases at the 2^31 boundary that ordinary tests never reach, and a wrong `PagePrecedes` makes `SimpleLruTruncate` delete live segments. Running the property checks at every assert-build start catches a broken callback immediately.
- **Evidence:**
  - `src/backend/access/transam/slru.c:1664-1739` `SlruPagePrecedesTestOffset` asserts the ordering at "opposite ends" of the XID space and that no live segment may be deleted; `:1740-1756` `SlruPagePrecedesUnitTests` with the criteria it assumes and the SLRUs it does not apply to (multixact members, notify).
  - `src/include/access/slru.h:158-164` the `PagePrecedes` contract ends "Use SlruPagePrecedesUnitTests() in SLRUs meeting its criteria"; `:230-234` the function compiles to an empty statement without `USE_ASSERT_CHECKING`.
  - `src/backend/access/transam/clog.c:829-833` `CLOGShmemInit`; `src/backend/access/transam/subtrans.c:262-266` `SUBTRANSShmemInit`; `src/backend/access/transam/commit_ts.c:580`; `src/backend/access/transam/multixact.c:1826-1834` offsets tested, members excluded with a comment.
  - Area: D only (the other caller, `storage/lmgr/predicate.c:1316`, is outside the set's scope).
- **Check:** every SLRU's init callback calls `SlruPagePrecedesUnitTests`, or a comment explains why the SLRU does not meet the criteria. A violation is a new truncating SLRU whose callback is never tested.
- **Applies when:** a callback has an algebraic contract that can be checked mechanically and cheaply.
- **Don't apply when:** the checks are too slow to run at startup, or the contract cannot be stated as properties.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TST-006: Expose internals for testing through an extension under `src/test/modules` rather than core SQL functions, guarded so it loads only as intended, and wire each module into both the Makefile and meson builds with the same tests and environment.

- **Rationale:** functions that corrupt pages, perform raw AIO or burn transaction IDs would be unsafe in core; as a test extension they exist only in test clusters. Both build systems are supported, so a test wired into one only silently does not run for half the developers.
- **Evidence:**
  - `src/test/modules/test_aio/test_aio.c:6-9` "It'd not generally be safe to export these functions to SQL, but for a test that's fine"; `:144-151` `_PG_init` returns unless loaded through `shared_preload_libraries`.
  - `src/test/modules/test_slru/test_slru.c:30-38` `PG_FUNCTION_INFO_V1` wrappers over SLRU calls; `:215-222` `_PG_init` errors unless preloaded, because it needs shared memory.
  - `src/test/modules/xid_wraparound/xid_wraparound.c:30`, `:51` `consume_xids`, `consume_xids_until`.
  - `src/test/modules/test_aio/test_aio--1.0.sql:3-4`, `test_slru/test_slru--1.0.sql:1-2`, `xid_wraparound/xid_wraparound--1.0.sql:3-4` the `\echo Use "CREATE EXTENSION ..." \quit` guard.
  - `src/test/modules/test_aio/Makefile:13`, `:15` `TAP_TESTS = 1` and `export enable_injection_points`; `src/test/modules/test_aio/meson.build:24-39` the same environment and the four TAP scripts; `src/test/modules/nbtree/meson.build:3-5` and `src/test/modules/nbtree/Makefile:17-27` gate the same feature in both systems; `src/test/modules/Makefile:18,53,58,62` and `src/test/modules/meson.build:14,19,55,61` register the four in-scope modules.
  - Search: 59 of 59 directories under `src/test/modules` have both a Makefile and a meson.build.
  - Area: G only.
- **Check:** a new test hook lives in a test module's extension, not in core; if it needs shared memory it refuses to load without preloading; its SQL script has the `\echo ... \quit` guard; the module and each test appear in both build files with matching environment exports. A violation is a test-only SQL function in core, or a test listed in only one build system.
- **Applies when:** a test needs to call or perturb internals that SQL cannot reach, in a project with more than one supported build system.
- **Don't apply when:** existing SQL or an existing inspection extension can observe the behaviour.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TST-007: Make a test skip cleanly, never fail, when the build feature or opt-in it needs is absent (injection points, an optional extension, or a `PG_TEST_EXTRA` entry for expensive tests).

- **Rationale:** developer and buildfarm builds vary in configure options, and resource-hungry tests (XID wraparound, WAL consistency checking) must be opted into; a missing feature should show as a skip, not a failure.
- **Evidence:**
  - `src/test/recovery/t/041_checkpoint_at_promote.pl:22-25` `plan skip_all` unless `enable_injection_points` is `yes`; `:41-43` skip if the `injection_points` extension is not installed. All 10 TAP scripts in `src/test/recovery/t` and `src/test/modules/test_slru/t` that call `injection_points_attach` check `enable_injection_points` (search).
  - `src/test/modules/test_aio/t/001_aio.pl:1883-1889` a `SKIP` block for the injection tests only, so the rest still runs.
  - `src/test/modules/xid_wraparound/t/001_emergency_vacuum.pl:10-13` `plan skip_all` unless `PG_TEST_EXTRA` contains `xid_wraparound`; all four xid_wraparound TAP scripts do this (search).
  - `src/test/recovery/t/027_stream_regress.pl:36-42` WAL consistency checking switched on only when `PG_TEST_EXTRA` asks.
  - `src/test/modules/nbtree/meson.build:3-5` `subdir_done()` without injection points; `src/test/modules/nbtree/Makefile:22-27` prints a message instead of running.
  - Area: G only.
- **Check:** a new test that uses injection points, an optional extension or heavy resources gates itself with `skip`/`skip_all` (or `subdir_done`) before creating nodes. A violation is a test that fails on a build without the feature.
- **Applies when:** a test depends on an optional build feature, an extension, or more than ordinary time and disk.
- **Don't apply when:** the test uses only always-built features.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-TST-008: Test crash safety by stopping the server hard at a chosen point (immediate stop or a signal to a backend), restarting, and asserting that committed work survives and in-progress work does not.

- **Rationale:** WAL, SLRU and two-phase durability show only across a real crash; a clean shutdown would checkpoint and hide the bugs.
- **Evidence:**
  - `src/test/recovery/t/013_crash_restart.pl:79-86` a live backend's pid is obtained to send it SIGQUIT; `:92-100` a row inserted in a transaction left in progress; `:244-247` "Make sure the committed rows survived, in-progress ones not".
  - `src/test/modules/test_slru/t/001_multixact.pl:39`, `:48`, `:56` stop a backend at an injection point, then `stop('immediate')`.
  - `src/test/recovery/t/060_multixact_crashed_updater.pl:38-42` "Kill the server to leave the updating transaction as crashed" with `stop('immediate')` after `PREPARE TRANSACTION`, then checks the crashed updater is ignored after restart.
  - Search: `stop('immediate')` appears in 21 of the 58 recovery TAP scripts.
  - Area: G only.
- **Check:** a change to WAL, SLRU, checkpoint ordering or two-phase state has a test that crashes the server mid-operation and checks both the committed and the in-progress outcome. A violation is a durability test that only uses a clean shutdown.
- **Applies when:** the change affects what must survive a crash.
- **Don't apply when:** the change is purely in memory with no persistence implications.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-TST-009: Verify storage tests with invariant checks (amcheck, LSN bounds, primary and standby dump equality) rather than exact physical contents.

- **Rationale:** exact page layouts change with block size and unrelated tweaks; invariants catch real corruption and survive such changes.
- **Evidence:**
  - `src/test/modules/nbtree/sql/nbtree_incomplete_splits.sql:4-11` states it: "instead of checking the exact contents, we check those invariants"; `:76-97` `verify()` counts rows and calls `bt_index_parent_check`.
  - `src/test/modules/nbtree/sql/nbtree_half_dead_pages.sql:67`, `:72` `bt_index_parent_check` after each step.
  - `src/test/recovery/t/016_min_consistency.pl:138-141` asserts minRecoveryPoint is not older than the highest page LSN read offline.
  - `src/test/recovery/t/027_stream_regress.pl:99-121` `pg_dumpall` of primary and standby, then `compare_files`; `:152-155` the same for the catalogs.
  - Exception: tests whose subject is an on-disk format check it directly, e.g. `src/test/modules/test_slru/t/002_multixact_wraparound.pl:39-42` writes a zeroed segment by hand.
  - Area: G only.
- **Check:** a new storage test asserts invariants or equivalence rather than exact block numbers, offsets or row order. A violation is a test that breaks when the block size changes.
- **Applies when:** testing index structure, recovery consistency or replication correctness.
- **Don't apply when:** the test is specifically about an on-disk format.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TST-010: Write concurrency tests as isolation specs that list explicit permutations and stabilise output with blocker markers rather than alternative expected files.

- **Rationale:** explicit permutations pin down the interleaving a bug needs instead of running every ordering; blocker markers make lock-wait output deterministic; variant `.out` files are a maintenance nuisance and can hide real behaviour changes.
- **Evidence:**
  - `src/test/isolation/README:98` step names unique across the spec; `:147-149` blocking is detected through `pg_locks`; `:154-161` variant expected files are "discouraged since the extra files are a nuisance", markers preferred; `:163-185` the marker syntax.
  - `src/test/isolation/specs/tuplelock-update.spec:33-36` a comment explaining its blocker markers, then the annotated permutation.
  - `src/test/isolation/specs/horizons.spec:1-8` a warning against racy pruning assertions; `:95-109` a commented, explicit permutation.
  - Search: 127 of 141 specs list explicit permutations; 13 use blocker markers; 9 of 150 expected files are variants.
  - Area: G only.
- **Check:** a new spec lists its permutations and passes with a single expected file, using markers where completion order would otherwise vary. A violation is a new `_1.out` variant added to absorb a timing difference.
- **Applies when:** testing lock waits, visibility across sessions, or pruning and vacuum horizons.
- **Don't apply when:** the scenario needs a crash or a wait inside a critical section; use a TAP test with injection points (PGSTORE-TST-002, PGSTORE-TST-008).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGSTORE-TST-011: Write TAP scripts with `use strict` and `use warnings FATAL => 'all'`, end them with `done_testing`, have assertion helpers raise `$Test::Builder::Level`, and prefix test names with the variant under test when a script loops over variants.

- **Rationale:** fatal warnings stop Perl mistakes from passing silently; `done_testing` catches scripts that die early; the Level adjustment makes a failure point at the caller; variant prefixes tell apart failures from per-method loops.
- **Evidence:**
  - Search: in `src/test/recovery/t`, 58 of 58 scripts `use strict` and call `done_testing`; 55 of 58 use fatal warnings (`043_no_contrecord_switch.pl:6`, `045_archive_restartpoint.pl:6` and `048_vacuum_horizon_floor.pl:11` use plain `use warnings`). The 10 scripts under `src/test/modules/{test_aio,test_slru,xid_wraparound}/t` all have all three.
  - `src/test/modules/test_aio/t/001_aio.pl:61-63` `psql_like` sets `local $Test::Builder::Level = $Test::Builder::Level + 1`; `:85-87` `query_wait_block` does the same; 33 test names in the file start with `"$io_method: "`.
  - Area: G only.
- **Check:** a new `.pl` test has the strict and fatal-warnings preamble and ends in `done_testing`; helpers that call `ok`/`is` raise the Level; loops over variants prefix names. A violation is a script without fatal warnings or with a fixed plan count.
- **Applies when:** writing any new TAP test.
- **Don't apply when:** never within this test suite.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGSTORE-TST-012: Reach edge-of-range states (XID or multixact wraparound) by fast-forwarding through test helpers or `pg_resetwal`, slowing to single steps near the boundaries the code under test cares about.

- **Rationale:** consuming 2^31 XIDs one at a time is impractical, but jumping blindly past an SLRU page boundary would skip the code being tested.
- **Evidence:**
  - `src/test/modules/xid_wraparound/xid_wraparound.c:165-197` `XidSkip` computes how far `nextXid` can jump without crossing a clog, subtrans or commit-timestamp page switch or the uint32 wrap; `:208-214` "Go slow near the 'interesting values'".
  - `src/test/modules/xid_wraparound/t/001_emergency_vacuum.pl:71` `consume_xids_until('2000000000'::xid8)`; `t/002_limits.pl:60` `consume_xids(1000000000)`.
  - `src/test/modules/test_slru/t/002_multixact_wraparound.pl:22-26` `pg_resetwal --multixact-ids 0xFFFFFFF8`; `:39-42` writes a zeroed SLRU segment for the start position; `:76-83` asserts every multixact is readable after wraparound.
  - Area: G only.
- **Check:** a fast-forward helper steps one unit at a time near the boundaries it can affect. A violation is a helper that jumps straight across a page or wraparound boundary it is meant to exercise.
- **Applies when:** a test needs a counter near its limit.
- **Don't apply when:** the limit is small enough to reach naturally within the test's time budget.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language
