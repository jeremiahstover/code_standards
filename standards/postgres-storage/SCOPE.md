# postgres storage: the chosen core

This is the second PostgreSQL set (pass 2 in `standards/postgres/SCOPE.md`). It covers the
**storage engine and transactions**: how data reaches disk and comes back, how changes are logged
and recovered, how transactions decide what each one sees, and the two main access methods built
on them (the heap and the B-tree), on one platform (Linux). It is extracted from its own files
alone and does not draw on the first postgres set. Its rule IDs start `PGSTORE-`.

Source: `~/Documents/opensource/postgres/postgresql-19.0`, PostgreSQL 19.0 release tarball (no git
history). All paths below are relative to that directory; backend paths are under `src/backend/`,
with their headers under `src/include/`.

## What is in

About 64,000 lines of code (`scc`, without comments or blanks; 125,000 lines in all) in the `.c`
files listed below, plus their headers and the `README` files in their directories.

| Area | What | Files |
|---|---|---|
| A buffers and pages | The shared buffer pool, buffer replacement, local buffers, the page layout and checksums, read streams | `storage/buffer/` (README), `storage/page/` (README), `storage/aio/read_stream.c`, `access/common/bufmask.c` |
| B files, storage manager and async I/O | Virtual file descriptors and temporary files, the storage manager and the magnetic-disk implementation, fsync handling, the async I/O framework with its synchronous and worker methods | `storage/smgr/` (README), `storage/file/`, `storage/aio/aio*.c`, `method_sync.c`, `method_worker.c`, `README.md` |
| C write-ahead log | WAL insertion, the WAL record format and reader, recovery and its prefetcher, resource managers, generic WAL, timelines and archiving | `access/transam/` `xlog.c`, `xloginsert.c`, `xlogreader.c`, `xlogrecovery.c` (sampled), `xlogutils.c`, `xlogprefetcher.c`, `rmgr.c`, `generic_xlog.c`, `timeline.c`, `xlogarchive.c`, README |
| D transactions | Transaction and subtransaction state, commit status (clog, subtrans, multixacts, commit timestamps), the SLRU caches they live in, transaction IDs and wraparound, two-phase commit | `access/transam/` `xact.c`, `clog.c`, `subtrans.c`, `multixact.c`, `varsup.c`, `transam.c`, `slru.c`, `twophase.c` (sampled), `commit_ts.c` |
| E heap | The heap access method: tuple insertion, update and deletion, tuple visibility, page pruning and HOT, free-space finding, the visibility map, heap WAL replay, lazy vacuum, tuple forming | `access/heap/` (`heapam.c`, `heapam_handler.c`, `heapam_visibility.c`, `pruneheap.c`, `hio.c`, `heapam_xlog.c`, `visibilitymap.c`, `vacuumlazy.c` sampled, README.HOT, README.tuplock), `access/common/heaptuple.c` |
| F B-tree | The B-tree index: search, insertion and page splits, deletion and page recycling, deduplication, sorting for index builds, WAL replay | `access/nbtree/` (README; `nbtsort.c`, `nbtvalidate.c`, `nbtcompare.c` sampled) |
| G interfaces and tests | The table and index access-method interfaces that sit between the engine and the rest of the server, tuple descriptors and scan keys; and the tests for the engine: recovery TAP tests, isolation tests, and the test modules for AIO, SLRU and wraparound | `access/table/`, `access/index/`, `access/common/tupdesc.c`, `scankey.c`, `relation.c`; `src/test/recovery/` (sampled), `src/test/isolation/` (sampled), `src/test/modules/test_aio`, `test_slru`, `xid_wraparound`, `nbtree` |

## What is out, and why

| Left out | Why |
|---|---|
| The runtime infrastructure (memory, errors, locks, shared memory, processes, GUC) | The first postgres set; here only the hooks into it are described |
| The query pipeline and `commands/` | Pass 3 |
| Other index methods (GIN, GiST, SP-GiST, BRIN, hash), TOAST internals, reloptions | Built on the same framework; the B-tree stands for them |
| Replication and logical decoding, `parallel.c`, `xlogfuncs.c` and other SQL-callable functions | Separate subsystems or thin SQL wrappers |
| The io_uring AIO method, and other platforms' code and `#ifdef` branches | One platform, one portable method set |
| The checkpointer, background writer and WAL writer processes | Process shells around code that is in scope |
| `contrib/` (amcheck, pageinspect) and the client programs (`pg_waldump`, `pg_rewind`) | Outside the server |

Where in-scope code calls into a left-out part, the rules describe the hook, not the left-out code.
