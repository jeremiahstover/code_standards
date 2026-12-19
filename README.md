# code_standards

Coding standards extracted from mature C codebases with strong reputations, for use when
auditing other projects and making recommendations to them.

Each codebase produces **one standards set of its own**. A set is extracted from its codebase
alone and never draws on another codebase or another set. Any comparison across codebases is a
separate step, done afterwards.

## Layout

| Path | Holds |
|---|---|
| `inventory.md` | Each codebase's size, the version analysed, and what counts as its core |
| `method/rule-schema.md` | The rule format and the fixed list of concerns every set uses |
| `method/extraction.md` | The extraction procedure, the same for every codebase |
| `standards/<codebase>/STANDARDS.md` | That codebase's standards set |
| `comparisons/matrix.md` | Principles against codebases: each new set is compared by adding a column here |
| `comparisons/*.md` | Prose comparisons of Lua, musl and SQLite, which found the matrix's first rows |

## Status

| Codebase | Standards set |
|---|---|
| lua | [done](standards/lua/STANDARDS.md): 144 rules (65 core, 79 local) |
| musl | [done](standards/musl/STANDARDS.md): 148 rules (67 core, 81 local) |
| sqlite | [done](standards/sqlite/STANDARDS.md): 137 rules (100 core, 37 local) |
| curl | [done](standards/curl/STANDARDS.md): 120 rules (77 core, 43 local); libcurl's HTTP(S) path on Linux with OpenSSL |
| nginx | [done](standards/nginx/STANDARDS.md): 126 rules (98 core, 28 local); the core (runtime, events, Unix layer, HTTP framework) on Linux |
| redis | [done](standards/redis/STANDARDS.md): 154 rules (107 core, 47 local); the server core (event loop, clients, data structures and types, keyspace, persistence, replication) on Linux |
| SDL | [done](standards/sdl/STANDARDS.md): 161 rules (83 core, 78 local); a chosen core (foundation, public headers, stdlib, threads and time, events, I/O and audio) on Linux, set out in [SCOPE.md](standards/sdl/SCOPE.md) |
| postgres | [done](standards/postgres/STANDARDS.md): 157 rules (86 core, 71 local); the server's runtime infrastructure (memory and errors, data structures, function manager and caches, locks and shared memory, processes and configuration, portability) on Linux, set out in [SCOPE.md](standards/postgres/SCOPE.md), which also lists later passes |
| postgres storage | [done](standards/postgres-storage/STANDARDS.md): 150 rules (98 core, 52 local); the storage engine and transactions (buffers and pages, files and async I/O, the write-ahead log, transactions, the heap, the B-tree, the access-method interfaces) on Linux, set out in [SCOPE.md](standards/postgres-storage/SCOPE.md) |
| postgres query | [done](standards/postgres-query/STANDARDS.md): 145 rules (78 core, 67 local); the query pipeline (parser and analysis, rewriter, executor framework, expression evaluation, executor nodes, planner, portals and utility dispatch) on Linux, set out in [SCOPE.md](standards/postgres-query/SCOPE.md) |
| postgres client | [done](standards/postgres-client/STANDARDS.md): 152 rules (69 core, 83 local); the client side (libpq connections, protocol, authentication and TLS; psql; the shared frontend utilities) on Linux, set out in [SCOPE.md](standards/postgres-client/SCOPE.md) |

## Scope

The analysis reads the source code as it stands at the version listed in `inventory.md`. Git
history is out of scope for now.
