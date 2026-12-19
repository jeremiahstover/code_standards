# postgres: the chosen core

PostgreSQL is about a million lines of C, and no single part of it is "the core" the way an event
loop is for nginx or redis. This set covers the **runtime infrastructure** of the server: the
layer every other subsystem is built on (memory, errors, the basic data structures, function calls
and catalog caches, locks and shared memory, the process model and configuration, and the
portability layer), on one platform (Linux). The storage engine and the query pipeline sit on top
of it and are covered by later sets (see "Later passes" below).

Source: `~/Documents/opensource/postgres/postgresql-19.0`, PostgreSQL 19.0 release tarball (no git
history). All paths below are relative to that directory.

## What is in

About 64,000 lines of code (`scc`, without comments or blanks; 114,000 lines in all) in the `.c`
files listed below, plus about 10,600 lines of code in their headers under `src/include/`. Each
area includes the headers that declare its files and any `README` in its directories.

| Area | What | Files |
|---|---|---|
| A memory and errors | Memory contexts and their allocators, portals as memory owners, error reporting (`ereport`/`elog`, `PG_TRY`), assertions, log formats, resource owners | `src/backend/utils/mmgr/` (`mcxt.c`, `aset.c`, `generation.c`, `slab.c`, `bump.c`, `alignedalloc.c`, `memdebug.c`, `portalmem.c`, README), `src/backend/utils/error/`, `src/backend/utils/resowner/` |
| B data structures | Lists, bitmapsets and value nodes, the node support functions and their generator, the backend's own library of containers, the dynamic hash table, string buffers and hashing | `src/backend/nodes/` (`list.c`, `bitmapset.c`, `value.c`, `makefuncs.c`, `copyfuncs.c`, `equalfuncs.c`, `outfuncs.c`, `readfuncs.c`, `read.c`, `gen_node_support.pl`, README), `src/backend/lib/` (`ilist.c`, `dshash.c`, `rbtree.c`, `pairingheap.c`, `bloomfilter.c`, `integerset.c`, README), `src/backend/utils/hash/dynahash.c`, `src/common/stringinfo.c`, `psprintf.c`, `hashfn.c` |
| C function manager and caches | Calling SQL-callable C functions, set-returning functions, loading extensions, the catalog and system caches, cache invalidation, the relation cache | `src/backend/utils/fmgr/` (`fmgr.c`, `funcapi.c`, `dfmgr.c`, README), `src/backend/utils/cache/` (`catcache.c`, `syscache.c`, `inval.c`, `lsyscache.c`, `relcache.c`, sampled) |
| D locks and shared memory | Spinlocks, lightweight locks, the heavyweight lock manager and deadlock detection, the per-process structure, condition variables, shared memory set-up, dynamic shared memory and its message queues, latches and wait events, inter-process signals, shared invalidation | `src/backend/storage/lmgr/` (`lwlock.c`, `lock.c`, `lmgr.c`, `proc.c`, `s_lock.c`, `condition_variable.c`, `deadlock.c`, README, README.barrier), `src/backend/storage/ipc/` (`shmem.c`, `shmem_hash.c`, `ipci.c`, `ipc.c`, `latch.c`, `waiteventset.c`, `procsignal.c`, `pmsignal.c`, `dsm.c`, `dsm_impl.c`, `shm_mq.c`, `shm_toc.c`, `barrier.c`, `sinval.c`, `sinvaladt.c`) |
| E process model and configuration | The postmaster and how it starts, tracks and stops child processes, background workers, interrupt handling, the backend main loop and start-up, process-wide globals, the configuration system (GUC) and timeouts | `src/backend/main/main.c`, `src/backend/postmaster/` (`postmaster.c`, `pmchild.c`, `launch_backend.c`, `fork_process.c`, `bgworker.c`, `auxprocess.c`, `interrupt.c`), `src/backend/tcop/postgres.c`, `backend_startup.c`, `src/backend/utils/init/` (`postinit.c`, `miscinit.c`, `globals.c`), `src/backend/utils/misc/` (`guc.c`, `guc_funcs.c`, `guc_tables.c`, `guc_parameters.dat`, `timeout.c`, README) |
| F portability | The port library of replacement and wrapper functions, the base headers every file includes, atomics, and the build-time configuration headers | `src/port/*.c`, `src/include/c.h`, `postgres.h`, `postgres_fe.h`, `port.h`, `pg_config_manual.h`, `src/include/port/` (Linux and generic parts, `atomics/`) |
| G build, tests and conventions | The Meson and autoconf builds, the regression driver and Perl test framework, test modules for the infrastructure above, fault injection points, pgindent and the other source checks, CI, and the developer documentation of coding conventions | `meson.build`, `meson_options.txt`, `configure.ac` (sampled), `src/test/regress/pg_regress.c`, `src/test/perl/`, `src/test/modules/` (`test_shm_mq`, `test_dsa`, `test_dsm_registry`, `test_resowner`, `test_bitmapset`, `test_rbtree`, `test_integerset`, `test_bloomfilter`, `test_shmem`, `test_lwlock_tranches`, `injection_points`, `worker_spi`), `src/backend/utils/misc/injection_point.c`, `src/tools/pgindent/`, `src/tools/ci/`, `src/tools/pginclude/`, `doc/src/sgml/sources.sgml` (coding conventions and the error message style guide) |

## What is out, and why

| Left out | Size (code) | Why |
|---|---|---|
| Storage and transactions: the buffer manager, storage manager, files, pages, async I/O, WAL and transactions (`access/transam/`), the heap, B-tree and the shared access-method code | ~70,000 | A natural second set of its own, about the same size as this one |
| The query pipeline: parser, rewriter, planner, executor, utility commands (`commands/`), `nodeFuncs.c` | ~150,000 plus `commands/` | The largest part; a later set, sampled |
| Data types and functions (`utils/adt/`) | ~120,000 | Hundreds of SQL functions in a repeated shape; a later set could sample it |
| Other access methods (GIN, GiST, SP-GiST, BRIN, hash), replication, logical decoding, statistics, text search, regex, snowball, JIT | ~150,000 | Subsystems with their own conventions |
| Other caches and misc (`typcache.c`, `plancache.c`, partition caches, `procarray.c`, `predicate.c`, autovacuum, the checkpointer and the other auxiliary processes) | ~30,000 | Belong with the storage or query sets |
| Client side: `libpq`, `psql`, the other programs in `src/bin/`, `src/fe_utils/` | ~71,000 | Frontend code, a separate set |
| Procedural languages (`src/pl/`), `contrib/` | ~100,000 | Extensions built on the core |
| Windows, macOS and other platforms' code and `#ifdef` branches | — | One platform |

Where in-scope code calls into a left-out part (for example the postmaster starting the
checkpointer, or the relation cache calling into an access method), the rules describe the hook,
not the left-out code.

## Later passes

Each later pass is a set of its own, extracted from its own files alone. Its scope file
says which pass it is, and its rule IDs have a prefix of their own (`PGSTORE-` for pass 2, `PGQUERY-` for pass 3, `PGCLIENT-` for pass 4)
so the sets can sit side by side.

| Pass | Covers | Size (code) |
|---|---|---|
| 2 storage and transactions, done as [postgres-storage](../postgres-storage/SCOPE.md) | `storage/buffer`, `storage/smgr`, `storage/file`, `storage/page`, `storage/aio`, `access/transam`, `access/heap`, `access/nbtree`, `access/common` | ~70,000 |
| 3 query pipeline, done as [postgres-query](../postgres-query/SCOPE.md) | `parser/`, `rewrite/`, `executor/`, `tcop/pquery.c` and `utility.c`, with `optimizer/` and `commands/` sampled | ~80,000 read in full, the rest sampled |
| 4 client, done as [postgres-client](../postgres-client/SCOPE.md) | `src/interfaces/libpq`, `src/bin/psql`, `src/fe_utils`, `src/common` | ~71,000 |
