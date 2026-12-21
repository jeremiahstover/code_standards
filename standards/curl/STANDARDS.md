# curl standards

| | |
|---|---|
| Codebase | curl, the libcurl library ([source](https://github.com/curl/curl)) |
| Version | 8.24.1-DEV (development master) |
| Commit | `d8e5ae3e7859` (2026-12-18) |
| Extracted | 2026-12-19 |
| Scope | libcurl's core on one platform: Linux/POSIX, following the HTTP(S) path (HTTP/1.x and HTTP/2) with the OpenSSL backend and the threaded resolver. Left out: the `curl` command-line tool (`src/`); Windows, macOS-specific, VMS, OS/400 and AmigaOS code; TLS backends other than OpenSSL; QUIC/HTTP3; SSH; every protocol other than HTTP; proxies; authentication schemes; cookies, HSTS, alt-svc, MIME, WebSockets and DoH. Rules describe how the core is normally written, not its edge cases. |
| Areas | A public API and handles: `include/curl/`, `easy.c`, `api.c`, `setopt.c`, `getinfo.c`, `easyoptions.c`, `curl_setup.h`, `urldata.h`, `url.c`, `version.c`, `curl_share.c`, `strerror.c` · B multi engine and transfer: `multi*.c`, `transfer.c`, `request.c`, `sendf.c`, `cw-out.c`, `cw-pause.c`, `progress.c`, `select.c`, `conncache.c`, `cshutdn.c`, `ratelimit.c`, `protocol.c` · C connection filters, sockets and DNS: `cfilters.c`, `connect.c`, `cf-*.c`, `peer.c`, `socketpair.c`, `curl_addrinfo.c`, `vdns/` · D HTTP: `http.c`, `http1.c`, `http2.c`, `ngh2_shim.c`, `http_chunks.c`, `content_encoding.c`, `dynhds.c`, `headers.c` · E TLS: `vtls/` · F URL parsing and utilities: `urlapi.c`, `escape.c`, `mprintf.c`, `curlx/`, `bufq.c`, `bufref.c`, `hash.c`, `llist.c`, `splay.c`, `uint-*.c`, `curl_trc.c`, `thrdpool.c`, `thrdqueue.c`, `rand.c`, `parsedate.c` · G testing and build: `tests/`, `scripts/` (including `checksrc.pl`), `lib/memdebug.c`, `configure.ac`, `m4/`, `CMakeLists.txt`. Library files are under `lib/` unless named otherwise. |
| Sampled | `include/curl/curl.h` read for its opening, the `CURLcode` and `CURLoption` definitions and the deprecation machinery; `lib/curl_setup.h` read for its POSIX parts; `lib/vtls/openssl.c` read for its BIO glue, connect steps, send/receive, shutdown, certificate verification, session cache and method table, and searched elsewhere; `lib/easyoptions.c` (generated) searched; `scripts/checksrc.pl` and `tests/runtests.pl` read in part; about a dozen of the 2,239 test data files read in full and the rest searched. Every claim about "all" or "every" rests on a search across `lib/` or the named tree. |
| Rules | 120 (core: 77, local: 43) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the curl source root, and each was opened in the source and confirmed while the set was merged.
A rule is core when its checked evidence spans at least three of the seven areas above.

## Character of the codebase

libcurl is a portable, embeddable transfer library with a stable C interface, used by a very large
number of programs. It must never block its caller, and it must treat everything from the network
as hostile. Most of its rules serve one of those aims.

- **Layers are tables of function pointers.** Protocol handlers, connection filters, client
  readers and writers, and TLS backends are each one table of callbacks. Shared code calls only
  through the table and never tests which implementation it has. A new protocol step, decoder or
  backend is a new table inserted into a chain, not a branch in the transfer loop.
- **Nothing blocks.** Multi-step work is a stored state enum that resumes where it stopped.
  `CURLE_AGAIN` means "not finished, call again", never failure, and only one outer loop waits on
  sockets and timers. Time is read once per step and passed down.
- **One error shape.** Fallible functions return a `CURLcode` named `result`, clear their
  out-parameters on entry and clean up at a single `out:` label. The first error wins. The human
  message is written with `failf()` where the failure is found. Foreign error codes are translated
  at the boundary by one mapping function.
- **The C library is reached through wrappers, and a checker enforces it.** Allocation, string,
  number-parsing, socket and printf calls go through `curlx_` and `Curl_` wrappers.
  `scripts/checksrc.pl` bans about 90 libc functions, rejects typedef'd structs, C++ comments and
  long lines, and runs on every debug build. A suppression must name its warning and count its
  uses.
- **Every input has a limit.** Buffers are created with a maximum, peer-controlled counts have
  named caps, numbers are parsed only by bounded parsers, arithmetic saturates instead of wrapping,
  and narrowing goes through checked helpers. Ambiguous framing is rejected, not guessed at.
- **Debug builds carry the instruments.** Allocation, socket and file tracking, torture runs that
  fail each allocation in turn, `CURL_DBG_*` environment hooks that force rare paths, magic numbers
  on handles, and `DEBUGASSERT`s are all compiled out of release builds. An assertion on an
  "impossible" case is still followed by real handling.
- **A frozen public interface, a configurable inside.** Public codes and options are never removed
  or renumbered, only retired. Features compile out with `CURL_DISABLE_*`, and their entry points
  become same-named stubs so call sites carry no `#ifdef`. A test checks that the build systems,
  the code and the documentation agree on the list.

## Using this set in an audit

- **Core** rules hold across libcurl's core and reflect its general convictions. **Local** rules
  belong to one area (the transfer engine, TLS, the test harness). They are just as deliberate,
  but apply only where the target has a matching part.
- The set covers one platform and one protocol path. Silence on Windows, other protocols or the
  command-line tool means those parts were not read, not that curl has no rules for them.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many of curl's
  practices pay off because a checker or the test harness enforces them: the banned-function list,
  `@unittest` tags and debug hooks are worth little without `checksrc`, `scripts/unittested` and
  tests that use them. Recommend them together, or recommend the idea behind them.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (70 rules)
  apply to PHP or Python code, `C-family` (41) to systems languages, and `C-specific` (9) only to C.
- Exceptions curl itself makes are recorded inside each rule, under Check or Evidence. A target is
  not held to a stricter standard than curl keeps. Several `docs/internals` documents lag the code;
  where a rule's basis is stated, the rule notes any mismatch it found.
- curl is released under its own permissive licence, and checksrc requires a copyright statement in
  each file, which also carries an SPDX licence line. Don't recommend copying that header or any licence grant into code that has
  a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| CURL-MOD-001 | Expose handles to applications only as opaque names (`typedef void` or a forward-declared struct), and define every struct behind them in a private lib/ header. | core |
| CURL-MOD-002 | Make every pluggable layer (protocol handler, connection filter, client writer and reader, TLS backend) a table of function pointers that generic code calls through, keep the implementation's callbacks static, and export only the table and a create/insert function. | core |
| CURL-MOD-003 | Derive a concrete writer or reader from its framework base by making the base struct the first member, named `super`, so the framework pointer can be cast to the concrete type. | local |
| CURL-MOD-004 | Build data transformations as a stack of reader and writer objects, each with a phase, and add a decoder or encoder by inserting an object rather than by branching in the transfer path. | local |
| CURL-MOD-005 | Make `#include "curl_setup.h"` the first include of every library source file, and include system headers only under their `HAVE_*_H` guards. | core |
| CURL-MOD-006 | Wrap the whole body of an optional feature's source file in its feature gate, and list every source file unconditionally in one file list shared by both build systems. | core |
| CURL-MOD-007 | In internal headers, forward-declare the structs a prototype names instead of including the header that defines them, and hide third-party library types behind `void *`. | core |
| CURL-MOD-008 | Split an abstraction's headers into a caller-facing header and a separate implementer-facing header. | local |
| CURL-MOD-009 | Put general-purpose helpers in the `curlx` layer, written to compile without libcurl's internal state, so the test servers and the tool build the same sources. | local |
| CURL-MOD-010 | Keep the fields of a data-structure module's struct private by convention: callers go through the module's functions or accessor macros. | local |
| CURL-MOD-011 | Keep a library function non-static only if another source file uses it, and reserve the `curl_` prefix for documented API, checked against the built library. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| CURL-NAM-001 | Show a function's scope in its prefix: `curl_` for public API, `Curl_` (normally followed by a module stem) for non-static library-internal functions, `curlx_` for the shared helper layer, and a short lower-case module prefix without `Curl_` for file-static functions. | core |
| CURL-NAM-002 | Give recurring roles fixed names: `data` for the transfer, `conn` for the connection, `cf` for a filter, `ctx` for a filter's private state, `result` for a `CURLcode` and `mresult` for a `CURLMcode`. | core |
| CURL-NAM-003 | Name pointer out-parameters with a `p` prefix (`pnread`, `pnwritten`, `pcf`, `pdns`, `presult`). | core |
| CURL-NAM-004 | When a function takes or hands over ownership of memory, say so in its name (`_nodup`, `take`, `memdup0`, `setn` against `setx`). | core |
| CURL-NAM-005 | In test sources, give every file-scope helper a name unique across the test bundle, normally by prefixing the test number (`tNNNN_`). | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| CURL-API-001 | Make every public function that takes an easy or multi handle a thin wrapper that enters the API guard (`CURL_EAPI_ENTER`/`CURL_MAPI_ENTER`, driven by a per-function property table), validates the handle, calls an internal function, and leaves the guard on every path. | core |
| CURL-API-002 | Encode an option's or info item's argument type in its numeric value (a type base plus a sequence number), and dispatch on that range. | local |
| CURL-API-003 | Treat the public API as frozen ABI: never remove or renumber a code or option (retire it as a numbered `OBSOLETE` placeholder and keep the old name as a compatibility define that `CURL_NO_OLDIES` hides), append enum values only with a numbered comment, mark deprecations with `CURL_DEPRECATED(version, "use X")`, and keep deprecated calls working as thin wrappers or accepted no-ops. | core |
| CURL-API-004 | Return a CURLcode from fallible functions, deliver values through out-parameters, and set every out-parameter to its empty value (NULL, 0, FALSE or a stated invalid value) at entry, before any early return. | core |
| CURL-API-005 | Use `CURLE_AGAIN` only for "not finished, call again", never as a failure: non-blocking operations return a status plus `bool *done`, every layer passes `CURLE_AGAIN` up or turns it into `CURLE_OK` with not-done, and a filter's `do_connect` returns at once when already connected, connects the filters below first, and sets connected only when its own step is complete. | core |
| CURL-API-006 | Fetch a transfer's current time once per step with `Curl_pgrs_now(data)`, pass it down as `const struct curltime *pnow`, and give a time-dependent function an `X` or `_now` variant that takes `pnow`. | core |
| CURL-API-007 | Route generic filter operations through numbered events and queries listed in a header table with their arguments and result handling; a filter answers what it knows and passes any other query to `cf->next`, while `destroy`, `shutdown` and `cntrl` never chain to `cf->next` themselves. | core |
| CURL-API-008 | Represent internal time budgets in milliseconds where 0 means "no limit" and a negative value means "already expired", and turn a computed exact 0 into -1. | core |
| CURL-API-009 | Write constructors as `CURLcode X(struct T **pout, ...)` that build into a local, free the partial object on failure at one `out:` label with the same free function used for normal teardown, and finish with `*pout = result ? NULL : obj`. | core |
| CURL-API-010 | Pass strings as pointer-plus-length pairs, supply both from a literal with `STRCONST("lit")`, and give the NUL-terminated convenience variant its own name. | core |
| CURL-API-011 | Make `init` functions for embeddable structs return void, work on caller-provided storage and allocate nothing (allocation waits for first use), and make their `free`/`destroy` safe to call again. | core |
| CURL-API-012 | Lend large scratch buffers owned by the multi handle through borrow/release pairs with a borrowed flag, refuse a second borrow, and assert on release that the same pointer came back. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| CURL-ERR-001 | In a function that holds resources, carry the status in one `CURLcode result`, jump to a single exit label (`out:`) on failure, release everything there and return `result`. | core |
| CURL-ERR-002 | Chain straight-line dependent steps as `if(!result) result = step();` so the first failure skips the rest, and test `result` once at the end. | core |
| CURL-ERR-003 | Report a failure where it is detected, with `failf()` naming the specific cause next to a specific `CURLcode`; use `infof()` for survivable conditions and `CURL_TRC_*` for developer tracing, and clear stale messages with `Curl_reset_fail()` when a racing attempt wins. | core |
| CURL-ERR-004 | Translate a foreign error domain (third-party library, sub-API code type, `CURLMcode`) at the boundary in one mapping function, macro or table with a generic fallback, keeping "too large" distinct from "out of memory". | core |
| CURL-ERR-005 | Let the first fatal error win: when cleanup, flushing or follow-on work also fails, merge its result so it never overwrites an earlier failure (`Curl_1st_fatal`). | core |
| CURL-ERR-006 | Give stateful parsers, protocol sessions, connection filters, client readers/writers and the multi handle a latched failure state: record the first fatal error and fail every later call at once. | core |
| CURL-ERR-007 | Make a growable buffer free itself when an append fails, so callers can return the error at once with no cleanup of their own. | local |
| CURL-ERR-008 | On failure leave the caller's state unchanged: write results into caller-owned objects and out-pointers only after the last point of failure, and build a replacement value before freeing the old one. | core |
| CURL-ERR-009 | Cache a failed name lookup as a negative entry only when the resolver answered authoritatively that the name does not exist, never on a transient or local failure. | local |
| CURL-ERR-010 | When reusing a cached TLS session fails or is refused, log it with `infof` and continue with a full handshake instead of failing the transfer. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| CURL-MEM-001 | Allocate and free only through the `curlx_` allocator macros, which record file and line in memory-debug builds and call the application-replaceable callbacks in release; raw libc allocators are banned by checksrc, and third-party allocator hooks point at curl's allocator. | core |
| CURL-MEM-002 | Free a pointer that outlives the statement with `curlx_safefree(p)`, which frees and sets it to NULL; checksrc flags a hand-written free followed by a NULL assignment. | core |
| CURL-MEM-003 | Wipe secrets (passwords, keys, bearer tokens) and freed handle structs with `curlx_strzero`/`curlx_memzero` before releasing the memory. | core |
| CURL-MEM-004 | Make ownership transfer explicit: a function that takes ownership states in its header whether it does so on every outcome or only on success and honours that on every path; the giver NULLs its pointer at the hand-off, and a local still set at the exit label is freed there. | core |
| CURL-MEM-005 | Make every destroy function accept NULL and partly built objects, and have constructors clean up on failure by calling it; give embedded value types a release-contents function and a `_reset` that empties but may keep allocations. | core |
| CURL-MEM-006 | Allocate a struct and its variable-length strings or data in one block (trailing `char x[1]` member or pointers into the space after the struct), so one free releases everything. | core |
| CURL-MEM-007 | Give destroy, unlink and release functions the holder's pointer by address and leave it NULL, clearing it before teardown; share immutable objects by reference count through `link(&dst, src)` / `unlink(&p)`. | core |
| CURL-MEM-008 | Keep lists and the timeout tree intrusive (the caller embeds the node in its own object, so linking allocates nothing), and have containers release elements only through a caller-supplied destructor, NULL meaning "not owned". | core |
| CURL-MEM-009 | When a struct's pointer member may be either borrowed or owned, record which in a flag and free only when the flag says owned. | core |
| CURL-MEM-010 | When resizing parallel containers together, grow the ones that tolerate being too large before the one that must not be too small, so a failure part-way leaves a consistent state. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| CURL-TYP-001 | Never typedef a struct; refer to structs as `struct name`, and keep typedefs for enums, function types and opaque public handles. | core |
| CURL-TYP-002 | Declare boolean struct members as `BIT(name)` one-bit fields and read them with a `(bool)` cast; give compact numeric members exact-width types and store into them only after a range check. | core |
| CURL-TYP-003 | End an enum that indexes tables or bounds a range with a `_LAST` sentinel that is not a real value, and use it to size the tables and range-check input. | core |
| CURL-TYP-004 | Split per-handle state by who sets it and how long it lives (`data->set` for user options, `data->state` for library-computed state, `data->info` for per-transfer statistics), give each one reset function, and take option defaults from one initializer used at both creation and reset. | local |
| CURL-TYP-005 | Keep long-lived references to transfers and asynchronous owners as ids (`mid`, `resolv_id`) looked up again on every use, with a second id to detect reuse; hand work to threads as self-contained copies tagged with those ids. | core |
| CURL-TYP-006 | Ask a layer about its type and capabilities through its table (compare `cf->cft` with the type's address, test flag bits such as `CF_TYPE_IP_CONNECT` or `PROTOPT_SSL`, query the TLS backend's capability mask through one function), never with `#ifdef`s or name strings at call sites. | core |
| CURL-TYP-007 | Keep per-implementation private state behind a `void *backend` that the generic layer allocates from a size the implementation declares in its table. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| CURL-MAC-001 | When a feature is compiled out, keep each of its functions as a same-name, same-arity stub (macro or function) that yields a neutral value or `CURLE_NOT_BUILT_IN` (or the domain's `*_NOT_BUILT_IN`), so call sites need no `#ifdef`. | core |
| CURL-MAC-002 | State build-time invariants so they fail compilation: a negative-size array typedef for size and range facts, `#error` for impossible or contradictory configuration. | core |
| CURL-MAC-003 | Wrap every multi-statement macro in `do { ... } while(0)` and parenthesise every use of a macro argument. | core |
| CURL-MAC-004 | Turn third-party version and vendor checks into named `HAVE_*` macros defined once at the top of the adapter, each commented with which vendor and version provides it. | local |
| CURL-MAC-005 | Write single-bit flag constants as `(1 << n)` defines sharing a project prefix, and document each bit where the flags are declared. | core |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| CURL-PRT-001 | Write conditional code against feature macros (`HAVE_*`, `USE_*`, `CURL_DISABLE_*`), not OS or compiler names; derive dependent disables in one place in curl_setup.h; choose an implementation from a preference-ordered chain of feature tests that ends in `#error`, behind one internal signature per service. | core |
| CURL-PRT-002 | Reach the C library and system calls only through project wrappers (`curlx_*`, `curl_msnprintf`, `CURL_SOCKET`, `sclose`, `sread`/`swrite`, `SOCKERRNO`, `SOCKE*`); the source checker bans the originals, and a wrapper that must call an original does so under a one-line suppression. | core |
| CURL-PRT-003 | Make every `CURL_DISABLE_<X>` settable from both build systems, used by the code and listed in one document, and keep a test that checks all four agree. | core |
| CURL-PRT-004 | Enforce each dependency's minimum supported version with an `#error` at compile time, matching the floor listed in docs/DEPENDENCIES.md. | core |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| CURL-INV-001 | State assumptions only with `DEBUGASSERT` (compiled out of release builds; `assert` is banned); public `curl_*` entry points check their arguments and return an error, while internal functions state the same preconditions with `DEBUGASSERT`. | core |
| CURL-INV-002 | Follow a `DEBUGASSERT` on something that "cannot happen" but would be unsafe in a release build with code that handles it safely (error return, skip or clamp); mark impossible branches with `DEBUGASSERT(0)` followed by such a return. | core |
| CURL-INV-003 | Give public handles and long-lived structs a magic or `init` value set last in construction, checked on every use (`GOOD_*` macros, debug-only init fields, validators called through `DEBUGASSERT`), and cleared or changed first in destruction. | core |
| CURL-INV-004 | Make parallel tables check themselves against their source of truth: per-row ids with index-matching asserts, debug sync functions for generated tables, size asserts against the enum's `_LAST` value, and enum switches without `default`. | local |
| CURL-INV-005 | Use debug assertions on argument content to enforce calling conventions, and start the values of an enum that replaced a boolean parameter at 2, so a stale `TRUE`/`FALSE` argument trips the assertion. | local |
| CURL-INV-006 | Write set-membership invariants in the struct comment and update every set in each transition; when iterating a set, treat an id that no longer resolves as a recoverable bug: `DEBUGASSERT(0)`, remove it from the set(s), and continue. | local |
| CURL-INV-007 | Treat a zero-byte allocation request as a bug, asserted in the debug allocator. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| CURL-CTL-001 | Drive multi-step non-blocking work with a stored state enum advanced in order, either as `if(state < STEP)`/`if(state == STEP)` blocks that fall through within one call, or as one state-setter with per-state functions and an entry-handler table, and make the failure state terminal. | core |
| CURL-CTL-002 | Write parsers of network input as resumable state machines (state stored in the object, `switch(state)` inside a `while(blen)` loop, bytes used reported through an out-parameter, partial lines carried in a buffer), so the result does not depend on how input is split across calls. | local |
| CURL-CTL-003 | Never block inside a filter or resolver step: return not-done and register interest in a socket (through the pollset) or a timer, and build blocking variants only as wrapper loops around the non-blocking steps. | core |
| CURL-CTL-004 | Put a fixed iteration cap on loops that wait on a peer or drain data, rather than looping until a condition holds. | local |
| CURL-CTL-005 | Walk and edit singly linked lists through a pointer-to-pointer anchor (`struct X **panchor`) so that removal, insertion and append need no special case for the head. | core |
| CURL-CTL-006 | Split a large option switch into per-area handler functions held in a static table and tried in order, each returning `CURLE_UNKNOWN_OPTION` for options it does not own. | local |
| CURL-CTL-007 | Fail CI when any function in the library or tool exceeds a fixed cyclomatic complexity (50) or length (500 lines), with an empty allowlist. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| CURL-STA-001 | Keep no module-level mutable state: put all state in context objects (transfer, connection, multi, share, filter `ctx`) passed as parameters with the transfer handle `data` first; limit process-global state to what `curl_global_init` sets under the global-init lock (the init counter, allocator pointers, one-time seeds and backend-init flags, read-only afterwards); and lock and comment any other unavoidable global. | core |
| CURL-STA-002 | Bracket every crossing into application callbacks (`CURL_CBAPI_START/END`), out of public entry points (`CURL_EAPI_ENTER/LEAVE`, `CURL_MAPI_ENTER/LEAVE`) and into re-entrancy-sensitive library calls (`CF_DATA_SAVE/RESTORE`, busy flags); refuse or defer work requested from inside, and re-fetch afterwards any object the callback could have freed. | core |
| CURL-STA-003 | Assign and clear `data->conn` only in `Curl_attach_connection`/`Curl_detach_connection`, and do connection maintenance by briefly attaching the multi's internal admin handle and detaching it straight afterwards. | local |
| CURL-STA-004 | In threaded or shared-cache code, release the module's own lock before calling callbacks or another locking module unless the contract says the callback runs locked and must not re-enter, and state each shared structure's and function's locking contract where it is declared. | core |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| CURL-LIM-001 | Give every growable buffer or container an explicit maximum at initialisation (`curlx_dyn_init` with a named `DYN_*` limit), and every peer- or application-controlled size or count a limit constant with a comment; exceeding it is an error, not a reallocation. | core |
| CURL-LIM-002 | Cap the length of external strings before copying or converting them; reject option strings and blobs over `CURL_MAX_INPUT_LENGTH`, and check each string against its destination's limit first. | core |
| CURL-LIM-003 | Check arithmetic that could overflow before doing it, in the form that cannot itself overflow (`max - used < n`, `a > MAX / b`), and make time and size conversions saturate at the type's limit instead of wrapping. | core |
| CURL-LIM-004 | Narrow integers or change their signedness only through the `curlx_` conversion helpers or right after an explicit range test, and clamp `size_t` lengths before passing them to library parameters of type `int`. | core |
| CURL-LIM-005 | Parse numbers only with the bounded `curlx_str_number`/`_hex`/`_octal` parsers, passing the largest acceptable value (they take no sign, leading space or base prefix); `atoi`, `strtol` and their relatives are banned. | core |
| CURL-LIM-006 | Validate numeric option arguments by kind: enums against `[X_NONE, X_LAST)`, ports against 0..65535, tunables clamped with `value_range()`, timeouts saturated, booleans normalised with `!!` and logged when above 1. | local |
| CURL-LIM-007 | Reject malformed or ambiguous peer input instead of guessing: conflicting duplicate framing fields, NUL or stray CR in header lines, embedded NUL in peer strings, control bytes in URL components; callers relax a check only through a named flag or mode. | core |
| CURL-LIM-008 | In binary decoders, check the remaining length before every read, advance the cursor only after the check, and reject unknown tags. | local |
| CURL-LIM-009 | Build composite cache keys from length-prefixed fields, so that no field value can forge another field. | local |
| CURL-LIM-010 | Compare secrets with the constant-time `Curl_timestrcmp`, compare paths and other identifiers with exact case-sensitive compares, and reserve case-insensitive compares for names the protocol defines as case-insensitive. | core |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| CURL-PRF-001 | Give small per-call arrays (pollfds, pollset sockets) an inline or on-stack default capacity, and move to the heap only when it is exceeded. | core |
| CURL-PRF-002 | Make tracing cost nothing when it is off: wrap trace-only statements and variables in `VERBOSE()`/`NOVERBOSE()` or `#ifdef CURLVERBOSE`, and test the verbosity check before building a costly message. | core |
| CURL-PRF-003 | Reuse memory: `reset` keeps the allocation, emptied chunks go to a capped spare list or shared pool, buffers grow geometrically to their limit, and I/O buffers are sized to the protocol's natural unit. | core |
| CURL-PRF-004 | Classify or map bytes with an irregular class through a constant 256-entry table indexed by `unsigned char`, never through locale-dependent `<ctype.h>` calls. | local |
| CURL-PRF-005 | Move data in runs: find the longest stretch that needs no change and copy or pass it in one call, and stage formatter output before appending it. | local |
| CURL-PRF-006 | Cache an expensive, configuration-derived object in a shared handle, keyed by the configuration that produced it, with an expiry and an explicit list of conditions that disable caching. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| CURL-DOC-001 | Write only C89 `/* */` comments and keep lines within 79 columns, enforced by checksrc. | core |
| CURL-DOC-002 | Document internal interfaces where they are declared: above each prototype give its contract (parameters, every return code, out-parameter values, ownership, locking, meaning of 0 or NULL), comment each struct field, and comment each state-enum value. | core |
| CURL-DOC-003 | Cite the RFC section, CVE or issue number in the comment beside code whose behaviour a standard or past bug dictates, and say so when the code departs from the standard on purpose. | core |
| CURL-DOC-004 | Explain each cross-file subsystem and each reusable data-structure module in a design document `docs/internals/<NAME>.md`, and keep it in step with the code. | core |
| CURL-DOC-005 | Keep TODO and FIXME notes out of the source and record them in the documentation instead. | core |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| CURL-TST-001 | Tag every function that has a unit test with `@unittest NNNN` in its comment, and make a file-static function testable by declaring it with the `UNITTEST` storage macro (static unless `UNITTESTS`) and a prototype directly above the definition; put test-only helpers under `#ifdef UNITTESTS`, and let a script check the tags against the tests. | core |
| CURL-TST-002 | Give debug builds environment-variable hooks (`CURL_DBG_*` and similar) that force rare conditions, inject faults or fix time and entropy; put every hook under `#ifdef DEBUGBUILD`, parse numeric values with a bounded `curlx_str_number`, and list the variables in `libcurl-env-dbg.md`. | core |
| CURL-TST-003 | Trace through the per-component macros (`CURL_TRC_CF`, `CURL_TRC_M`, `CURL_TRC_READ`, `CURL_TRC_WRITE`, `CURL_TRC_DNS`, `CURL_TRC_SSLS`, ...), never through plain `infof` or `printf`, and write an outcome trace as `name(args) -> result[, outputs]`. | core |
| CURL-TST-004 | Run the source style checker automatically on every debug-build `make`, and make it exit non-zero on any finding. | local |
| CURL-TST-005 | Suppress a checker warning only inline, naming the warning and a counted number of occurrences, and treat a suppression that suppresses nothing as an error. | core |
| CURL-TST-006 | Give the source checker its own regression test whose input breaks every rule at least once and whose output is compared exactly. | local |
| CURL-TST-007 | Write each test case as one declarative data file (server reply, command, expected request bytes, output, exit code) that is valid XML and carries a `<keywords>` section. | local |
| CURL-TST-008 | Never hard-code ports, paths or the test number in a test; use the harness variables (`%HOSTIP`, `%HTTPPORT`, `%LOGDIR`, `%TESTNUMBER`, ...). | local |
| CURL-TST-009 | In debug builds, route every allocation, free, socket, address lookup and FILE operation through logging wrappers that record the source location, and fail any test that leaks, double-frees or leaves a descriptor open. | core |
| CURL-TST-010 | Torture-test error handling by re-running each test once per allocation, failing allocation N on run N, and require a clean error exit with no leak or crash. | local |
| CURL-TST-011 | Keep cross-file consistency checks (headers against docs, build options against code, symbol lists) as ordinary numbered test cases. | local |
| CURL-TST-012 | Replay the existing test suite through alternate API drivers (the event-based socket API, duplicated handles) instead of writing separate tests for them. | local |
| CURL-TST-013 | In libtest programs, make each API call through a macro that prints file, line and error on failure, stores the code in `result` and jumps to the one `test_cleanup:` label, and guard loops with a hang timeout. | local |
| CURL-TST-014 | In unit tests, use `fail_unless`/`fail_if` to record a failure and continue and `abort_unless`/`abort_if` to stop, each printing file, line and the failed expression, and return the failure count. | local |
| CURL-TST-015 | Write parser unit tests as tables of input and expected result that include near-miss inputs which must be rejected. | local |
| CURL-TST-016 | Make a developer build turn on the strict compiler warning set by default, and keep the code building warning-free across compilers. | local |
| CURL-TST-017 | Pin the allocation count and peak allocated bytes of key test cases, so allocation regressions fail the suite. | local |


## MOD: Module structure

### CURL-MOD-001: Expose handles to applications only as opaque names (`typedef void` or a forward-declared struct), and define every struct behind them in a private lib/ header.

- **Rationale:** Applications can never depend on the layout of an easy, multi, share or URL handle, so the internals can change freely without breaking the ABI. multi.h states the policy: exposing complex structs to applications "undoubtably" causes backwards-compatibility problems.
- **Evidence:**
  - `include/curl/curl.h:111-112`: `typedef void CURL; typedef void CURLSH;` (A).
  - `include/curl/multi.h:57`: `typedef void CURLM;`. `include/curl/multi.h:27`: "Do not give away any internals here!". `include/curl/multi.h:250-252`: "we must never expose complex structs to applications" (A).
  - `lib/urldata.h:1130`: `struct Curl_easy` defined only in the internal header. `lib/curl_share.h:44-45`: "this struct is libcurl-private, do not export details" above `struct Curl_share` (A).
  - `lib/setopt.c:2968`: `struct Curl_easy *data = curl;`, where the opaque handle becomes the private struct inside the library (A).
  - `lib/multihandle.h:87`: `struct Curl_multi` defined privately; `lib/multi.c:1275`: `struct Curl_multi *multi = m;` (B).
  - `include/curl/urlapi.h:108`: `typedef struct Curl_URL CURLU;` is an incomplete type; the layout is in `lib/urlapi-int.h:30-45` (F).
  - `include/curl/multi.h:509`: `struct curl_pushheaders;  /* forward declaration only */`; defined at `lib/http2.c:674` (D).
- **Check:** Public headers declare handle types as `void` or as incomplete structs and pass them only by pointer; the struct is defined in a non-installed header or a .c file. Violation: a public header defining the members of a struct the library mutates, or a public function taking or returning such a struct by value.
- **Applies when:** A library ships a stable binary interface to third-party code.
- **Don't apply when:** The types are plain records the caller is meant to fill in or read (curl itself exposes `struct curl_slist`, `struct curl_blob`, `CURLMsg` and `curl_version_info_data` this way), or the code is not a library.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MOD-002: Make every pluggable layer (protocol handler, connection filter, client writer and reader, TLS backend) a table of function pointers that generic code calls through, keep the implementation's callbacks static, and export only the table and a create/insert function.

- **Rationale:** The core engine drives HTTP, HTTP/2, chunked coding, decompression, sockets, DNS and TLS without knowing which is installed. Adding an implementation means filling in one table; each implementation's behaviour stays private to its file, and the rest of libcurl never sees a backend type. vtls.c and openssl.c state the boundary in their opening comments.
- **Evidence:**
  - `lib/http.c:4930-4949`: `const struct Curl_protocol Curl_protocol_http`, positional, each slot commented with its hook name, `ZERO_NULL` in unused slots (D). A search finds 42 `const struct Curl_protocol Curl_protocol_* = {` tables in lib/.
  - `lib/http2.c:2829-2844`: `Curl_cft_nghttp2` filter table of static `cf_h2_*` callbacks (D).
  - `lib/http_chunks.c:467-476` and `:659-670`: chunked decoder and encoder tables, filled with `Curl_cwriter_def_flush` and `Curl_creader_def_*` defaults; `lib/content_encoding.c:711-720`: the identity writer is made only of defaults (D).
  - `lib/cf-socket.c:2088-2103`: TCP filter table built from static `cf_socket_*` callbacks plus `Curl_cf_def_*`; `lib/cf-socket.h:143-146`: the tables are the only exported symbols besides the create functions (C).
  - `lib/cf-ip-happy.c:948-963`, `:965` (static constructor), `:1003` (`Curl_cf_ip_happy_insert_after`, the only exported entry); `lib/vdns/cf-dns.c:483-498`, `:565` (static `cf_dns_insert_after`), `:636` (exported `Curl_dns_cf_add_addr_resolve`) (C). A search finds 22 `struct Curl_cftype Curl_cft_* = {` tables in 18 files, all positional.
  - `lib/sendf.h:117-131` and `:218-252`: `struct Curl_cwtype` / `Curl_crtype`; `lib/sendf.c:478-494`: the generic create allocates `cwriter_size` and calls `cwt->do_init` (B). A search finds 14 `Curl_cwtype` and 9 `Curl_crtype` tables.
  - `lib/vtls/vtls.c:28-30`: "SSL-functions in libcurl should call functions in this source file, and not to any specific SSL-layer". `lib/vtls/openssl.c:25-26`: "No code but vtls.c should ever call or use these functions" (E).
  - `lib/vtls/vtls_int.h:140`: `struct Curl_ssl`; `lib/vtls/openssl.c:5568-5612`: `Curl_ssl_openssl`, the backend's only exported table, slots commented; `lib/vtls/vtls.c:656-660`: `Curl_ssl` chosen at build time; `lib/vtls/vtls.c:1125` and `:1157`: the TLS filter calls `connssl->ssl_impl->send_plain` / `recv_plain` (E).
  - Optional slots: callers NULL-check and fall back. `lib/multi.c:708-711` (`done`), `lib/multi.c:1039-1040` (`proto_pollset`), `lib/transfer.c:726-729` and `:760-764` (`write_resp`, `write_resp_hd`), `lib/cshutdn.c:91`, `lib/url.c:1559` (B, A). `lib/vtls/vtls.c:222-224`, `:262-264`, `:351-354`, `:560-562`: missing `get_channel_binding`, `engines_list`, `random`, `cert_status_request` give OK, NULL, `CURLE_NOT_BUILT_IN`, FALSE; `lib/vtls/vtls_int.h:169-170` marks `adjust_pollset` "Mandatory" (E).
- **Check:** Each implementation has one table instance and a main loop that calls only through it; the table's callbacks are `static`. Protocol and TLS tables are `const` with the slot name in a trailing comment on each line; filter tables are positional too, but are not `const` and carry no slot comments. Optional protocol and TLS hooks may be NULL and every call through them is guarded; writer, reader and filter tables fill unused slots with the framework's `_def_` functions so chain calls never test for NULL. Violations: a `switch(protocol)` or `if(is_http2)` in shared code, a generic module calling a backend function by name, an exported implementation function, an unguarded call through a slot some table leaves NULL, or a NULL where a `_def_` default belongs.
- **Applies when:** Several interchangeable implementations of one role (protocols, codecs, transports, crypto backends) are driven by a common engine or selected at build or run time.
- **Don't apply when:** There is only ever one implementation; the indirection then adds nothing. If designated initialisers are available, use them instead of positional ones with comments.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-MOD-003: Derive a concrete writer or reader from its framework base by making the base struct the first member, named `super`, so the framework pointer can be cast to the concrete type.

- **Rationale:** Single inheritance in C. The framework allocates the size given in the type table and passes the base pointer; the concrete code casts back without a lookup, and one allocation holds both base and private state. `sendf.h` explains that `ctx` is the allocation itself, which avoids alignment problems when downcasting (PR 13054).
- **Evidence:**
  - `lib/sendf.h:133-145`: the comment on `ctx` as "the pointer from the allocation", citing PR 13054 (B).
  - `lib/sendf.c:162-163` and `:172`: `struct cw_download_ctx { struct Curl_cwriter super; ...}` read through `writer->ctx` (B). `lib/cw-out.c:97-98`, `lib/cw-pause.c:67-68`: the same (B).
  - `lib/content_encoding.c:86-87`: `struct zlib_writer { struct Curl_cwriter super; ...`, cast at `:160`, size slot `sizeof(struct zlib_writer)` at `:351` (D).
  - `lib/http_chunks.c:402-403`, `:482-483`; `lib/headers.c:409-410`; `lib/http.c:1451-1452` (D).
  - Search: all 18 `struct X super;` members in lib/ are the first member of a writer or reader context (sendf.c 4, content_encoding.c 3, http_chunks.c 2, ws.c 2, and one each in cw-out.c, cw-pause.c, headers.c, http.c, mime.c, smtp.c, ftp.c).
- **Check:** A new writer or reader context struct starts with `struct Curl_cwriter super;` or `struct Curl_creader super;`, and its type table's size slot is `sizeof` that struct. Violation: the base embedded elsewhere, a different member name, a size slot that does not match, or stage state kept in a separate allocation.
- **Applies when:** C frameworks with several concrete variants of one base type, allocated by the framework.
- **Don't apply when:** The language has inheritance or interfaces.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### CURL-MOD-004: Build data transformations as a stack of reader and writer objects, each with a phase, and add a decoder or encoder by inserting an object rather than by branching in the transfer path.

- **Rationale:** Transfer-encoding, content-encoding, header collection, pause buffering and the 100-continue wait compose in a fixed order whatever was negotiated. The phase decides where an object goes, so the code that adds one never needs to know what else is in the chain.
- **Evidence:**
  - `lib/sendf.c:382-393`: `cwriter_add` inserts a writer as first in its phase, after all lower phases; `docs/internals/CLIENT-WRITERS.md:83-103` states the phases and this ordering (B).
  - `lib/sendf.c:395-414`: the default stack is built from writers (`Curl_cwt_out`, `cw_download`, `cw_raw`); `lib/sendf.c:518-530`: the pause writer is inserted on demand at `CURL_CW_BEFORE_DECODE` (B).
  - `lib/content_encoding.c:928` and `:935`: a writer for the negotiated encoding is created in its phase and added with `Curl_cwriter_add` (D).
  - `lib/headers.c:453-454`: header collector inserted as a `CURL_CW_PROTOCOL` writer (D).
  - `lib/http_chunks.c:678-681`: chunked upload encoder inserted as a `CURL_CR_TRANSFER_ENCODE` reader; `lib/http.c:1548-1550`: Expect: 100-continue is a `CURL_CR_PROTOCOL` reader (D).
- **Check:** Find where an optional processing step is switched on. Compliant code creates an object and inserts it into the reader or writer chain. Violation: a flag tested inside the core read or write loop (`if(gzip) inflate(...)`).
- **Applies when:** A byte stream may pass through a variable, negotiated set of transformations.
- **Don't apply when:** The set of transformations is fixed and small enough to inline.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-MOD-005: Make `#include "curl_setup.h"` the first include of every library source file, and include system headers only under their `HAVE_*_H` guards.

- **Rationale:** curl_setup.h brings in the configure results, feature macros, allocator macros and compiler workarounds that every later include depends on; its banner says such macros must be defined before any system header. Guarded system includes let one source build on systems that lack a header.
- **Evidence:**
  - `lib/curl_setup.h:173-179`: banner, macros that change compiler behaviour must be defined "before any system header file is included".
  - Search: 190 of the 194 `lib/**/*.c` files have `curl_setup.h` as their first include. The four others (`lib/curlx/snprintf.c`, `strparse.c`, `timediff.c`, `timeval.c`) first include their own header, whose first include is `curl_setup.h`.
  - Samples: `lib/easy.c:24`, `lib/setopt.c:24` (A); `lib/multi.c:24` (B); `lib/cfilters.c:24`, `lib/vdns/hostip.c:24` (C); `lib/http.c:24` (D); `lib/vtls/openssl.c:28` (E); `lib/urlapi.c:24` (F). Internal headers do the same: `lib/api.h:26`.
  - Guarded system headers: `lib/cf-socket.c:26-56` (11 headers, each under `#ifdef HAVE_..._H`), `lib/cf-ip-happy.c:26-37`, `lib/peer.c:29-58`, `lib/vdns/dnscache.c:26-41` (C).
  - Search: of 164 includes of `<sys/...>`, `<netinet/...>`, `<arpa/...>`, `<netdb.h>`, `<unistd.h>`, `<fcntl.h>`, `<poll.h>` and similar in `lib/**/*.c`, 160 sit directly under a `HAVE_*` test; the other four are under a platform or feature test (`__DragonFly__`, `USE_EVENTFD`, an Apple QUIC test, and a block in netrc.c).
- **Check:** The first `#include` in each .c file is `curl_setup.h`, or a project header whose first include is. Each POSIX or networking system header sits under `#ifdef HAVE_<NAME>_H`. Violation: a system or project header before `curl_setup.h`, or an unguarded optional system header.
- **Applies when:** C code configured by a generated config header and feature checks for many platforms.
- **Don't apply when:** Code for a single target platform with no build-time configuration.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MOD-006: Wrap the whole body of an optional feature's source file in its feature gate, and list every source file unconditionally in one file list shared by both build systems.

- **Rationale:** The build files stay free of per-feature and per-platform logic. Whether a file contributes code is decided by the same preprocessor symbols the rest of the code uses, a disabled feature compiles to nothing, and the two build systems cannot disagree about which files exist. Dependencies that are too old fail at build time with `#error`.
- **Evidence:**
  - `lib/Makefile.inc:24`: "Shared between CMakeLists.txt and Makefile.am"; `lib/Makefile.am:27` includes it and `lib/CMakeLists.txt:32-33` transforms and includes it; `vauth/digest_sspi.c` is listed unconditionally among portable files (`lib/Makefile.inc:72`). `tests/unit/Makefile.inc:24` carries the same header (G).
  - `lib/memdebug.c:26`: whole file under `#ifdef CURL_MEMDEBUG` (G).
  - `lib/http1.c:26`, `lib/http_chunks.c:26`: `#ifndef CURL_DISABLE_HTTP` right after the setup include; `lib/http2.c:26`, `lib/ngh2_shim.c:26`: `#if !defined(CURL_DISABLE_HTTP) && defined(USE_NGHTTP2)`; `lib/http2.c:52-54`: `#error "nghttp2 1.15.0 or greater required"`; `lib/content_encoding.c:67-69`: zlib minimum (D).
  - `lib/vtls/openssl.c:30`: `#ifdef USE_OPENSSL`; `lib/vtls/vtls_scache.c:26` `#ifdef USE_SSL` closed at `:1376` `#endif /* USE_SSL */`; `lib/vtls/hostcheck.c:26-27`: gate with "these backends use functions from this file" (E).
  - `lib/cf-https-connect.c:26`: `#ifndef CURL_DISABLE_HTTP`; `lib/vdns/asyn-ares.c:26`: `#ifdef USE_RESOLV_ARES` (C).
  - `lib/thrdpool.c:26`, `lib/curl_threads.c:28`: `#ifdef USE_THREADS` (F).
- **Check:** Look for conditional source lists in the build files (`if(USE_X) list(APPEND ...)`); their presence instead of a file-level gate is a deviation. An optional module's body sits inside one gate after the setup include, with the closing `#endif` commented. Violation: an optional file with no top-level gate, or optional code scattered under many small gates.
- **Applies when:** One source tree builds many feature combinations, or a project supports more than one build system.
- **Don't apply when:** The files are large platform ports where compiling an empty object on every platform would slow builds or confuse tooling, or there is one fixed configuration.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MOD-007: In internal headers, forward-declare the structs a prototype names instead of including the header that defines them, and hide third-party library types behind `void *`.

- **Rationale:** Keeps header dependencies shallow, avoids include cycles between modules that refer to each other's types (filters, connections, transfers, DNS entries), and stops a library's types (OpenSSL's ENGINE, OSSL_PROVIDER) from leaking into every file that includes a curl header.
- **Evidence:**
  - `lib/cfilters.h:26-34`: only `curlx/timediff.h` is included, then `struct bufq; struct Curl_cfilter; struct Curl_easy; ...`; `lib/cf-socket.h:28-34`; `lib/vdns/hostip.h:40-48`; `lib/vdns/asyn.h:32-36`; `lib/connect.h:31-32` (C).
  - `lib/vtls/vtls.h:28-34`, `lib/vtls/vtls_config.h:28-30`, `lib/vtls/vtls_scache.h:33-37` (E).
  - `lib/sendf.h:54-56`: `struct Curl_creader; struct Curl_cwriter; struct Curl_easy;` (B).
  - `lib/http.h:50`: `struct dynhds;` (D).
  - `lib/curl_trc.h:26-27`: `struct Curl_easy; struct Curl_cfilter;` (F).
  - `lib/vtls/openssl.h:82-85`: "void instead of ENGINE to avoid bleeding OpenSSL into this header", "void instead of OSSL_PROVIDER"; `lib/vtls/vtls_int.h:117`: `void *backend; /* vtls backend specific props */` (E). The `void *` half is seen only in the TLS layer.
- **Check:** A header includes another project header only when it needs a complete type (a by-value member, an inline function or a macro that touches fields); a type used only through pointers appears as a `struct X;` line. A third-party type appears in a shared internal header only if the header cannot work without it. Violation: a header pulling in a large header just to name a pointer type.
- **Applies when:** C or C++ code with many mutually referring modules or optional third-party dependencies.
- **Don't apply when:** The header needs the complete type.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MOD-008: Split an abstraction's headers into a caller-facing header and a separate implementer-facing header.

- **Rationale:** `vtls.h` is what the rest of libcurl includes (filter add, certinfo, `Curl_ssl_supports`); `vtls_int.h` holds the vtable, the per-filter context struct and the helpers only backends need. Callers cannot depend on backend plumbing they never see.
- **Evidence:**
  - `lib/vtls/vtls.h:186` `Curl_ssl_cfilter_add` and `:209` `Curl_ssl_supports`: caller-side API.
  - `lib/vtls/vtls_int.h:113` `struct ssl_connect_data` and `:140` `struct Curl_ssl`: backend-side only.
  - `lib/vtls/vtls.h:153`: "Functions to be used by SSL library adaptation functions" marks the narrow set backends also use.
  - `lib/vtls/openssl.c:40-41`: the backend includes both headers. Search: `vtls_int.h` is included only by vtls.c, vtls_scache.c, the backend .c files and `lib/vquic/vquic-tls.h`, while 37 lib files include `vtls.h`.
- **Check:** For an abstraction with plug-in implementations, implementer-only types (vtables, per-instance private state) must not appear in the header that ordinary callers include.
- **Applies when:** A module has both consumers and plug-in implementers.
- **Don't apply when:** The module has only consumers.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### CURL-MOD-009: Put general-purpose helpers in the `curlx` layer, written to compile without libcurl's internal state, so the test servers and the tool build the same sources.

- **Rationale:** One implementation of string parsing, buffers, base64, time and address conversion serves the library, the curl tool and the test suite. Keeping these files free of `struct Curl_easy` and library-only facilities is what makes them borrowable.
- **Evidence:**
  - `docs/internals/CURLX.md:9-11`: `curlx_` functions are written "to allow them to be borrowed" by the tool and the tests; `:22-24`: "Do not use `struct Curl_easy` in these files", "Do not use the printf defines", "Make them as stand-alone as possible".
  - `lib/curlx/inet_ntop.c:156-158`: own digit table because it "Cannot use the set from mprintf.c since this needs to work as a curlx function" (F).
  - `lib/curlx/snprintf.h:35-44`: `SNPRINTF` maps to system `snprintf` under `WITHOUT_LIBCURL` and to `curl_msnprintf` otherwise; `lib/curlx/dynbuf.c:192-219`: `curlx_dyn_vaddf` uses the internal printf under `BUILDING_LIBCURL`, else public `curl_mvaprintf`; `lib/curlx/strparse.c:264-277`: case-insensitive helpers left out under `WITHOUT_LIBCURL` (F).
  - Search: `rg Curl_easy lib/curlx` finds 0 hits (F).
  - `tests/server/Makefile.inc:36-43`: the test servers compile `../../lib/curlx/*.c` directly (G).
- **Check:** A file in `lib/curlx/` must not include `urldata.h`, take `struct Curl_easy`, or call a library-only function without a `WITHOUT_LIBCURL`/`BUILDING_LIBCURL` switch. A general helper (string, buffer, number or address handling) defined inside a protocol or transfer module instead of in curlx is a deviation.
- **Applies when:** A project has a library plus tools or tests that need the same low-level utilities.
- **Don't apply when:** There is only one consumer; the build-mode switches are then pure cost.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-MOD-010: Keep the fields of a data-structure module's struct private by convention: callers go through the module's functions or accessor macros.

- **Rationale:** The module can then keep its invariants (null-termination, counts, debug init markers), change its layout, and check use with assertions inside every accessor.
- **Evidence:**
  - `lib/llist.h:30-31`: "none of these struct members should be referenced directly, use the dedicated functions"; members named with a leading underscore at `:34-37`. Search: no `->_head`, `._tail`, `->_size` or `->_dtor` outside llist.c/llist.h.
  - `docs/internals/DYNBUF.md:14-16`: dynbuf members "**MUST NOT** be accessed or modified without using the dedicated dynbuf API"; `docs/internals/BUFREF.md:17-19`: the same for `struct bufref`.
  - `lib/curlx/strparse.h:38-39`: "public struct, but all accesses should be done using the provided functions", with accessors `curlx_str()` and `curlx_strlen()` at `:49-50`.
  - `include/curl/urlapi.h:108`: callers see `CURLU` only as an incomplete type; the layout is in `lib/urlapi-int.h:30-45`.
  - Exception: `lib/mprintf.c:1317` and `:1358` read `b->leng` and `b->toobig` of a dynbuf directly; a search for dynbuf fields outside `lib/curlx/dynbuf.*` finds only these two lines.
- **Check:** For each struct whose header or internals document says "use the functions", search other files for `->field` or `.field` on it. A hit outside the owning module is a violation.
- **Applies when:** A struct carries invariants that a direct write could break.
- **Don't apply when:** Plain records with no invariants (configuration bags, result tuples), where accessors only add noise.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-MOD-011: Keep a library function non-static only if another source file uses it, and reserve the `curl_` prefix for documented API, checked against the built library.

- **Rationale:** A global function used by one file should be `static`, and stray `curl_`-prefixed globals would leak into the public namespace. Checking the linked symbols, not the sources, catches what the compiler cannot.
- **Evidence:**
  - `scripts/singleuse.pl:26-27`: "scan for and detect globally declared functions that are not used from other source files".
  - `scripts/singleuse.pl:240-245`: a global with no user in another file is printed and counted as an error; `:230-234`: "Bad curl-prefix" for a `curl_` symbol not in the `%api` list; `:236`: a whitelist for known exceptions.
  - `.github/workflows/linux.yml:919`: CI runs `./scripts/singleuse.pl --unit` on `libcurl.a`.
  - `tests/unit/README.md:101-102`: functions private to a file "*should* be static".
- **Check:** List the exported symbols of the built library; each must have a user in another object, and each `curl_` symbol must be documented API. Violation: a global with one user, or an undocumented `curl_` symbol, unless it is on the script's whitelist.
- **Applies when:** A C library wants a minimal, stable symbol surface.
- **Don't apply when:** The code is header-only or a single file, or deliberately exports internal helpers to plugins.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## NAM: Naming

### CURL-NAM-001: Show a function's scope in its prefix: `curl_` for public API, `Curl_` (normally followed by a module stem) for non-static library-internal functions, `curlx_` for the shared helper layer, and a short lower-case module prefix without `Curl_` for file-static functions.

- **Rationale:** At any call site the reader can tell whether a function is ABI, visible across libcurl but never exported, a portable helper shared with the tool and tests, or file-private, and the stem says which file to open. It also keeps libcurl's internal globals out of applications' namespace.
- **Evidence:**
  - `docs/internals/CODE_STYLE.md:43-44`: "File-local functions should be made static. We like lower case names."; `lib/vtls/vtls.c:32`: "Curl_ssl_ - prefix for generic ones"; `docs/internals/CONNECTION-FILTERS.md:370-372`: `Curl_cfchain_*()` versus `Curl_conn_*()`.
  - A: `include/curl/easy.h:44`, `:59` public `curl_easy_cleanup`, `curl_easy_getinfo`; `lib/url.h:35-40` `Curl_init_transfer`, `Curl_open`, `Curl_freeset`; `lib/setopt.c:750` `static CURLcode value_range(...)`.
  - B: `lib/multi.c:572` public `curl_multi_add_handle` calls internal `Curl_multi_add_handle` at `:583`. Search of statics per file: conncache.c 24 `cpool_*` and one `conn_upkeep`; multi_ev.c 19 of 19 `mev_*`; cshutdn.c 9 of 9 `cshutdn_*`; cw-out.c and cw-pause.c all `cw_*`; ratelimit.c `rlimit_*`.
  - C: `lib/cfilters.h:380-398` `Curl_conn_is_connected` / `Curl_cfchain_is_connected` pairs and `:263-293` `Curl_cf_def_*`; `lib/cf-https-connect.c:61-107` statics `cf_hc_baller_*`; `lib/vdns/asyn-thrdd.c:130-193` statics `async_thrdd_*`.
  - D: `lib/dynhds.h:61` onward `Curl_dynhds_*`; `lib/http_chunks.h:108` `Curl_httpchunk_*`; `lib/http1.h:47` `Curl_h1_req_*`; statics `lib/http2.c:327` `cf_h2_update_local_win`, `lib/http_chunks.c:407` `cw_chunked_init`.
  - E: `lib/vtls/openssl.h:129` `Curl_ossl_ctx_init` versus `lib/vtls/openssl.c:5130` `static ... ossl_send`; `lib/vtls/vtls_spack.c:43` static `spack_enc8` versus `:185` `Curl_ssl_session_pack`.
  - F: `lib/urlapi.c:1553` `curl_url`, `lib/escape.c:156` `curl_easy_escape`; `lib/bufq.h` `Curl_bufq_*`; `lib/curlx/dynbuf.h:37-60` `curlx_dyn_*`; statics `lib/bufq.c:28` `chunk_*`, `:157` `bufcp_*`, `lib/hash.c:273` `hash_elem_*`.
  - Search: non-static function definitions in `lib/**/*.c` without a `curl_`/`Curl_`/`curlx_` prefix are only `r_freeaddrinfo`/`r_getaddrinfo` (`lib/fake_addrinfo.c:32`, `:136`, a debug shim) plus out-of-scope platform and LDAP files. Static functions carrying `Curl_`: 4 (`lib/altsvc.c:84`, `lib/content_encoding.c:590`, `:596`, `lib/http_chunks.c:372`). multi_ntfy.c spells its statics both `mnfty_` (3) and `mntfy_` (3).
- **Check:** For each function, compare prefix with linkage. Violations: a non-static function without `Curl_`/`curlx_`/`curl_`, a `curl_` name that is not public API, a static function named `Curl_*`, or a static helper whose stem names a different module or is generic (`helper`, `do_it`).
- **Applies when:** A C library with many translation units and a single flat symbol namespace.
- **Don't apply when:** The language has real namespaces or module visibility.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-NAM-002: Give recurring roles fixed names: `data` for the transfer, `conn` for the connection, `cf` for a filter, `ctx` for a filter's private state, `result` for a `CURLcode` and `mresult` for a `CURLMcode`.

- **Rationale:** The same name always means the same kind of object, so any function in the library reads the same way, macros such as `failf(data, ...)` fit naturally, and the two error enums of the multi layer are never confused (`mresult = f(..., &result)` reads unambiguously).
- **Evidence:**
  - Search over lib/: `struct Curl_easy *` is named `data` 2842 times (next: `admin` 39, `easy` 7); `struct Curl_cfilter *` is `cf` 820 times (next: `cf_at` 30); `struct connectdata *` is `conn` 430 times (next: `needle` 6); `CURLcode` locals are `result` 1177 times (next: `hok` 4); `CURLMcode` locals are `mresult` 43 times (next: 1 each of `returncode`, `mresult2`, `failure`); `struct X *Y = cf->ctx` names Y `ctx` 227 times.
  - `lib/setopt.c:2965-2968`: `CURLcode result;` and `struct Curl_easy *data = curl;` (A).
  - `lib/multi.c:2860`: `mresult = multistate_connecting(data, &stream_error, &result);`; `lib/cshutdn.c:456-460`; `lib/multi_ev.c:515` (B).
  - `lib/cf-socket.c:876`, `lib/cf-ip-happy.c:685`, `lib/vdns/cf-dns.c:349`: `struct ..._ctx *ctx = cf->ctx;` (C). `lib/http2.c:293` the same (D).
  - `lib/vtls/openssl.c:5144`, `lib/vtls/vtls_scache.c:1001`: `CURLcode result` (E).
  - Exceptions: the TLS filter calls its private state `connssl` (93 times, e.g. `lib/vtls/openssl.c:565`); `rc` holds foreign-library int returns (`lib/vtls/openssl.c:5535`); the multi's internal handle is `admin`.
- **Check:** Grep declarations of these types and look for other names. Violation: `CURLcode rc`/`res`/`ret`, a `CURLMcode` not called `mresult`, or a transfer handle called `easy`/`handle`, in library-internal code. When two codes of one type are live at once, a qualified name (`xfer_result`) is acceptable.
- **Applies when:** A codebase threads the same few context and status types through most functions.
- **Don't apply when:** Public headers, where the caller's naming applies (curl's public prototypes use `curl`), or context objects vary so much that fixed names would mislead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### CURL-NAM-003: Name pointer out-parameters with a `p` prefix (`pnread`, `pnwritten`, `pcf`, `pdns`, `presult`).

- **Rationale:** Signatures and bodies show which arguments the function writes through; `*pnread = 0;` reads as "set the caller's count", which also makes it easy to check that every return path sets them.
- **Evidence:**
  - Search over lib/: the most common pointer-parameter names starting with `p` include `pnread` 108, `pnwritten` 104, `pnow` 75, `pdns` 43, `pcf` 25. `size_t *pn(written|read|rcvd)` appears in 41 files; unprefixed `size_t *n(written|read)` in 4 (`lib/sendf.c`, `lib/sendf.h`, `lib/http.c`, `lib/pingpong.h`).
  - `lib/multi.c:4106-4112`: `char **pbuf, size_t *pbuflen` set at entry; `lib/multi.c:2730` `CURLcode *presult`; `lib/transfer.c:162-167` `*pnread = 0;`; `lib/cw-out.c:187` (B).
  - `lib/cfilters.h:92-96` `Curl_cft_recv(..., size_t *pnread)`; `lib/vdns/hostip.h:97-104` `uint32_t *presolv_id, struct Curl_dns_entry **pdns` (C).
  - `lib/http1.c:274` `*pnread = 0;`; `lib/http_chunks.c:118` `*pconsumed = 0;`; `lib/dynhds.c:480` `*pcount = 0;` (D).
  - `lib/vtls/vtls_int.h:179-182` `pnread`/`pnwritten`; `lib/vtls/vtls_scache.h:48` `pscache`, `:150` `psession`; `lib/vtls/vtls.c:1306` `**pcf` (E).
  - `lib/bufq.h:165-167`, `:177-178`; `lib/uint-table.c:121` `pkey`; `lib/thrdpool.c:303` `ptpool`; `lib/urlapi.c:2479` `pport` (F).
  - Exceptions: the client-reader interface keeps `size_t *nread` (`lib/sendf.h:222`, `lib/sendf.c:583`); older functions keep other names (`lib/curl_addrinfo.c:112-115` `**result`, `lib/cf-socket.h:56-60` `*sockfd`).
- **Check:** In new or changed signatures, a pointer argument the function assigns through starts with `p`. Do not flag the older unprefixed parameters listed above.
- **Applies when:** C APIs return a status code and deliver values through pointer arguments.
- **Don't apply when:** The language returns tuples or objects, so out-parameters are rare.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### CURL-NAM-004: When a function takes or hands over ownership of memory, say so in its name (`_nodup`, `take`, `memdup0`, `setn` against `setx`).

- **Rationale:** Ownership mistakes (double free, leak) come from guessing. A naming convention lets a reviewer see the transfer at the call site, and the header comment states the failure-path behaviour.
- **Evidence:**
  - `lib/slist.c:45-53`: `Curl_slist_append_nodup` takes ownership of the string; on error "the string argument is NOT released"; the copying counterpart `curl_slist_append` duplicates first (`lib/slist.c:85-87`) (F).
  - `lib/llist.h:69-71`: `Curl_node_take_elem` removes the node and "Does NOT invoke a registered `dtor`"; `lib/curlx/dynbuf.h:58-60`: `curlx_dyn_take`, "Caller has ownership and dynbuf resets" (F).
  - `lib/u8_strset.c:210-211`: `Curl_u8_strset_setn(..., char *str)` takes `str` and frees it even on failure (`:231-233`); `lib/u8_strset.c:240-241`: `Curl_u8_strset_setx(..., const char *str, size_t slen)` copies (F). `lib/bufref.c:131`: `Curl_bufref_memdup0` copies (F).
  - `lib/vtls/vtls_scache.h:180-189`: `Curl_ssl_scache_take` takes a session out of the cache, to be given back with `Curl_ssl_scache_return` (E).
  - `lib/vdns/hostip.h:133`: `Curl_resolv_take_result(..., struct Curl_dns_entry **pdns)`; `lib/vdns/asyn.h:176-183`: `Curl_async_take_result`, "Take the result of an async resolve operation" (C).
- **Check:** For functions taking a `char *` or `void *` they free or keep, or returning memory the caller must free, check that the name or the header comment marks the transfer, and that the failure path frees or keeps the argument as documented.
- **Applies when:** Manual memory management, or any API that mixes borrowing and owning parameters.
- **Don't apply when:** Ownership is enforced by the type system.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-NAM-005: In test sources, give every file-scope helper a name unique across the test bundle, normally by prefixing the test number (`tNNNN_`).

- **Rationale:** libtests and unit tests are compiled into single bundle programs (one translation unit per bundle), so every static name must be unique across all test files. The number prefix makes collisions impossible and ties each helper to its test.
- **Evidence:**
  - `scripts/mk-unity.pl:99-110`: each test file is included and registered as `test_<name>` in `s_entries[]`; `tests/libtest/Makefile.am:67` and `tests/libtest/CMakeLists.txt:43-47` build the bundle with it.
  - `docs/tests/TEST-SUITE.md:300-306`: tests are bundled into single executables, entry points renamed `test_<tool>`, "Other common symbols may also be suffixed the same way."
  - `tests/unit/unit1305.c:44` `t1305_setup`, `:50` `t1305_stop`; `tests/unit/unit1602.c:27` `t1602_mydtor`; `tests/unit/unit3307.c:30` `t3307_read_error`.
  - Search, excluding `test_*` entry points: tests/unit has 129 `tNNNN_` statics and 50 with other names; tests/libtest has 99 `tNNNN_` statics and 229 with other names, mostly file-specific stems (`ev_dl_*`, `usage_h2_pausing`). Names that repeat across files are only `#ifdef` alternatives of one definition.
- **Check:** A file-scope static function or variable in a bundled test source carries its test number or a stem specific to that file. Violation: a generic name (`setup`, `helper`, `cb`) that another test could also define.
- **Applies when:** Many small test programs are merged into one binary or one translation unit.
- **Don't apply when:** Each test is a separate executable or a module with its own scope.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## API: Interface design

### CURL-API-001: Make every public function that takes an easy or multi handle a thin wrapper that enters the API guard (`CURL_EAPI_ENTER`/`CURL_MAPI_ENTER`, driven by a per-function property table), validates the handle, calls an internal function, and leaves the guard on every path.

- **Rationale:** Application callbacks can call back into the API. One guard checks the handle,
  refuses re-entry that the function's table row forbids (`CURLE_RECURSIVE_API_CALL`), caps the
  recursion depth and records which call is active. The rules sit in one table that can be audited
  in one place, not in ad-hoc checks in each function. Keeping the work in an internal function
  lets internal callers skip the guard.
- **Evidence:**
  - `lib/api.h:162-165` (A): `CURL_EAPI_ENTER`/`CURL_EAPI_LEAVE` expand to `Curl_eapi_enter(...) && (curl)` and `Curl_eapi_leave`.
  - `lib/api.h:189-192` (A): the matching `CURL_MAPI_ENTER`/`LEAVE`; `lib/api.h:169` `CURL_MAPI_MAX_RECURSION 15`.
  - `lib/api.c:48-68` (A): `eapi_fn_props[]` with columns `kill rec RO !sc`, one row per guarded function.
  - `lib/api.c:229-240` (A): a function whose row has `recurse == 0` is refused with `CURLE_RECURSIVE_API_CALL` while another call is ongoing.
  - `lib/easy.c:850-860` (A): `curl_easy_perform` = ENTER, `easy_perform(curl, FALSE)`, LEAVE, return.
  - `lib/setopt.c:2962-2981` (A): `curl_easy_setopt` wraps `Curl_vsetopt` the same way.
  - `lib/multi.c:572-587` (B): `curl_multi_add_handle` enters the guard, checks `GOOD_EASY_HANDLE`, calls `Curl_multi_add_handle`, leaves.
  - `lib/multi.c:3032-3042` (B): `curl_multi_perform` wraps the static `multi_perform`.
  - `lib/headers.c:67`, `:137`, `:227`, `:294` (D): `curl_easy_header` and `curl_easy_nextheader` bracketed by ENTER/LEAVE.
  - Searches I ran: `CURL_EAPI_ENTER(` appears 12 times in easy.c, matching the 12 handle-taking `curl_easy_*` definitions there (`curl_easy_init` takes none), plus setopt.c 1, headers.c 2, ws.c 3. `CURL_MAPI_ENTER(` appears 19 times in multi.c against 21 `curl_multi_*` definitions. The two without it are `curl_multi_init` (creates the handle) and `curl_multi_wakeup`, which `lib/multi.c:1702-1710` documents as called from another thread and limits to `GOOD_MULTI_HANDLE` on constant fields: a deliberate exception.
- **Check:** Each exported function that takes a `CURL *` or `CURLM *` has the shape
  `if(ENTER(&guard, h, fn, &res)) { validate; res = internal(...); } LEAVE(&guard); return res;`,
  and its `CURL_EAPI_FN_*`/`CURL_MAPI_FN_*` id has a row in the props table. Violations: an
  exported function that dereferences the handle without the guard, a new function id with no
  table row, or an internal caller that calls the public `curl_*` name. Functions that ignore the
  handle (`curl_easy_escape`, `lib/escape.c:153-163`) or take none (`curl_easy_strerror`) need no
  guard; the share and URL APIs validate their handles without this guard.
- **Applies when:** A library offers a public API on opaque handles and calls application callbacks
  that may call that API again.
- **Don't apply when:** The API is internal only, or callbacks can never re-enter it.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### CURL-API-002: Encode an option's or info item's argument type in its numeric value (a type base plus a sequence number), and dispatch on that range.

- **Rationale:** A varargs setter and getter can pull the right C type out of `va_list` with no
  per-option table, and tools and the typecheck macros can derive each option's type from its
  value.
- **Evidence:**
  - `include/curl/curl.h:1123-1127`: `CURLOPTTYPE_LONG 0`, `OBJECTPOINT 10000`, `FUNCTIONPOINT 20000`, `OFF_T 30000`, `BLOB 40000`.
  - `include/curl/curl.h:1132`: `#define CURLOPT(na, t, nu) na = ((t) + (nu))`.
  - `include/curl/curl.h:2919-2927`, `:2931-2932`: `CURLINFO_STRING 0x100000` ... `CURLINFO_TYPEMASK 0xf00000`; `CURLINFO_RESPONSE_CODE = CURLINFO_LONG + 2`.
  - `include/curl/multi.h:348-360`: multi options use the same `CURLOPT(..., CURLOPTTYPE_*, n)` macro.
  - `lib/setopt.c:2913-2952`: `Curl_vsetopt` branches on `option < CURLOPTTYPE_*` ranges and reads the matching C type. Inside the object-pointer range it still lists non-string pointer options by name, because "different pointer types cannot be identified any other way" (`:2918-2919`): the one stated exception.
  - `lib/getinfo.c:698-714`: `type = CURLINFO_TYPEMASK & (int)info; switch(type)`.
- **Check:** New option or info constants are defined through the type-base macro, never as bare
  numbers. The dispatcher picks the C type from the range. Violation: an option whose numeric range
  disagrees with the C type the setter reads, or a non-`char *` pointer option in the object-pointer
  range missing from the explicit list.
- **Applies when:** A C varargs get/set API over many typed keys.
- **Don't apply when:** Languages with typed overloads or tagged values; small fixed APIs.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### CURL-API-003: Treat the public API as frozen ABI: never remove or renumber a code or option (retire it as a numbered `OBSOLETE` placeholder and keep the old name as a compatibility define that `CURL_NO_OLDIES` hides), append enum values only with a numbered comment, mark deprecations with `CURL_DEPRECATED(version, "use X")`, and keep deprecated calls working as thin wrappers or accepted no-ops.

- **Rationale:** Numeric values and exported symbols are ABI: compiled applications and language
  bindings hard-code them. Old source keeps building unless its author opts in to the strict
  mode, and callers get a compiler warning that names the version and the replacement while old
  binaries keep running.
- **Evidence:**
  - `include/curl/curl.h:516-517` (A): "Always add new return codes last. Never *EVER* remove any. The return codes must remain the same!"
  - `include/curl/curl.h:549` (A): `CURLE_OBSOLETE20, /* 20 - NOT USED */`; `:1282`, `:1341`, `:1384-1385`: `/* 35 = OBSOLETE */` gaps kept in `CURLoption`.
  - `include/curl/curl.h:652-656` (A): `#ifndef CURL_NO_OLDIES` ... `#define CURLE_FUNCTION_NOT_FOUND CURLE_OBSOLETE41`; `lib/curl_setup.h:27-29`: the library always builds itself with `CURL_NO_OLDIES`.
  - `include/curl/curl.h:157-158` (A): deprecated enum values keep their numbers (`CURLSSLBACKEND_NSS CURL_DEPRECATED(8.3.0, "") = 3`, `CURLSSLBACKEND_OBSOLETE4 = 4, /* Was QSOSSL. */`).
  - `include/curl/curl.h:36-44` (A): `CURL_DEPRECATED(version, message)` becomes `__attribute__((deprecated("since " # version ". " message)))`, off when `BUILDING_LIBCURL`; `:1133-1134` `CURLOPTDEPRECATED`; `:1248-1249` `CURLOPT_HTTPPOST ... 7.56.0, "Use CURLOPT_MIMEPOST"`. Search: 26 `CURLOPTDEPRECATED(` uses in curl.h.
  - `include/curl/urlapi.h:36-68` (A): every `CURLUcode` entry carries `/* 1 */` to `/* 32 */`, ending with `CURLUE_LAST`; `:82` `CURLUPART_ZONEID /* added in 7.65.0 */`.
  - `lib/setopt.c:881-883`, `:1971-1974` (A): `CURLOPT_DNS_USE_GLOBAL_CACHE`, `CURLOPT_RANDOM_FILE` and `CURLOPT_EGDSOCKET` still have a `case` and are accepted and ignored.
  - `include/curl/multi.h:316-317` with `lib/multi.c:3532-3542` (B): `curl_multi_socket` is deprecated "Use curl_multi_socket_action()" yet still implemented as a guarded wrapper.
  - `lib/escape.c:35-45` (F): `curl_escape`/`curl_unescape` kept "for ABI-compatibility with previous versions" as one-line wrappers; `lib/escape.c:153-163`: "'data' is ignored since 7.82.0", `(void)curl;`; `lib/parsedate.c:681`: `(void)unused; /* legacy argument from the past that we ignore */`.
- **Check:** Diff public headers between releases. Every old enumerator and option still exists
  with the same number, live or as an OBSOLETE placeholder; new values are appended; exported
  functions keep their parameter lists (ignored parameters are `(void)`-cast). Deprecated
  declarations carry the attribute with a version and a hint, and the setter still has a `case`
  for each deprecated option. Violations: a deleted, reordered or reused number, an option dropped
  so that it now returns `CURLE_UNKNOWN_OPTION`, or a removed exported function.
- **Applies when:** Any library with a binary- or binding-facing interface.
- **Don't apply when:** Internal enums, pre-1.0 APIs with no stability promise, or an old behaviour
  that is a security hazard and must fail loudly.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-API-004: Return a CURLcode from fallible functions, deliver values through out-parameters, and set every out-parameter to its empty value (NULL, 0, FALSE or a stated invalid value) at entry, before any early return.

- **Rationale:** One error channel for every function. Callers can read an out-parameter after any
  return, error included, without tracking which exit set it, and a stale value from an earlier
  loop pass cannot leak through.
- **Evidence:**
  - `lib/url.c:1742` (A): `*pvia_dest = NULL;` first statement; `lib/getinfo.c:162` (A): `*param_charp = NULL;` before the header lookup.
  - `lib/sendf.c:585-588` (B): `*nread = 0; *eos = FALSE;` before `if(!reader) return CURLE_READ_ERROR;`.
  - `lib/multi.c:4111-4116` (B): `*pbuf = NULL; *pbuflen = 0;` before the `!data->multi` failure return.
  - `lib/transfer.c:167`, `lib/request.c:195`, `lib/cw-out.c:187` (B): `*pnread = 0;` / `*pnwritten = 0;` at the top; `lib/sendf.c:726-727` resets them again on the sticky-error path.
  - `lib/vdns/hostip.c:1012-1013` (C): `*presolv_id = 0; *pdns = NULL;` first lines of `Curl_resolv`.
  - `lib/cf-socket.c:1838`, `:1908` (C): `*pnwritten = 0;`, `*pnread = 0;` before any I/O; `lib/curl_addrinfo.c:125`: `*result = NULL; /* assume failure */`.
  - `lib/http1.c:274` (D): `*pnread = 0;` before the argument checks; `lib/http_chunks.c:118`: `*pconsumed = 0; /* nothing's written yet */`; `lib/dynhds.c:480`: `*pcount = 0;` before `if(!nva)`.
  - `lib/vtls/vtls_scache.c:1040-1042` (E): `*ps = NULL;` before the `!scache` early return; `lib/vtls/openssl.c:5148`, `:5247`: `*pnwritten = 0;`, `*pnread = 0;` in the backend.
  - `lib/curlx/base64.c:100-101` (F): `*outptr = NULL; *outlen = 0;` at entry, real values only at `:176-177`; `lib/urlapi.c:1938`: `*part = NULL;` after the argument checks; `lib/uint-table.c:128`: `*pkey = UINT32_MAX;` ("always invalid").
  - Variant: `lib/url.c:2085-2092` (A) assigns `*pneedle` on both branches at a single `out:` label instead of at entry.
  - Deviation found: `Curl_easy_recv` (`lib/easy.c:1335-1337`) returns early before `*n = 0` at `:1344`. The public `curl_easy_recv` (`:1354-1358`) only validates arguments before calling it, so this is a lapse, not a counter-rule.
- **Check:** In each function with pointer out-parameters, the first statements (after
  `DEBUGASSERT`s and NULL-argument checks) assign them, or every exit passes one label that assigns
  them. Violation: any `return` reachable before an out-parameter is written.
- **Applies when:** C-style APIs that return status codes and pass results through pointers.
- **Don't apply when:** The language has multiple returns, options or exceptions; or the parameter
  is an in/out accumulator whose incoming value matters, or is documented as untouched on error
  (`lib/curlx/inet_pton.c:49`: "does not touch `dst' unless it is returning 1").
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### CURL-API-005: Use `CURLE_AGAIN` only for "not finished, call again", never as a failure: non-blocking operations return a status plus `bool *done`, every layer passes `CURLE_AGAIN` up or turns it into `CURLE_OK` with not-done, and a filter's `do_connect` returns at once when already connected, connects the filters below first, and sets connected only when its own step is complete.

- **Rationale:** The whole connect, send, receive, resolve and handshake path is non-blocking and is
  driven by repeated calls from an event loop. One agreed "would block / pending" code keeps
  progress apart from failure at every layer. The shared connect template makes repeated calls
  cheap and harmless and fixes bottom-up connection order.
- **Evidence:**
  - `lib/cfilters.h:604-618` (C): "Return CURLE_AGAIN iff blocked on receiving/sending."
  - `lib/cf-socket.c:1874-1879` (C): `EAGAIN`/`EINTR`/`EINPROGRESS` from `swrite` become `CURLE_AGAIN`.
  - `lib/vdns/hostip.h:90-96` (C): `Curl_resolv` documents `CURLE_AGAIN` as "resolve is asynchronous and not finished yet"; `lib/vdns/cf-dns.c:232-234`: the filter turns it into `CURLE_OK`; `lib/cf-socket.c:1647-1651`: a pending bind resolve becomes `CURLE_OK` with `*done` still FALSE.
  - `docs/internals/CONNECTION-FILTERS.md:79-97` (stated): the connect template, `if(cf->connected) { *done = TRUE; return CURLE_OK; }`, connect `cf->next` first, then `*done = cf->connected = TRUE`. `lib/connect.h:85-88`: "This can be called on an already connected chain with no side effects."
  - `lib/cfilters.c:41-54` (C): `Curl_cf_def_connect` follows the template exactly; `lib/cf-socket.c:1638-1643`, `lib/cf-ip-happy.c:833-839`, `lib/cf-https-connect.c:492-497`, `lib/vdns/cf-dns.c:352-357` open the same way.
  - `lib/http1.c:88-89` with `:283-284` (D): the line detector returns `CURLE_AGAIN` without a newline and the parse loop maps it to `CURLE_OK`; `lib/http2.c:443` flush returns `CURLE_AGAIN` while output stays buffered and `:2243-2244` converts it.
  - `lib/vtls/vtls_int.h:153-154`, `:166-167` (E): backend `shut_down(..., bool *done)` and `do_connect(..., bool *done)`; `lib/vtls/openssl.c:4232-4235`: want-read sets `io_need` and returns `CURLE_AGAIN`; `lib/vtls/openssl.c:5113-5116`: `if(result == CURLE_AGAIN) { *done = FALSE; return CURLE_OK; }`.
  - `lib/multi.c:1895-1907` (B): `protocol_connecting(data, bool *done)` follows the same status-plus-done shape.
  - Second stated meaning, confined to one callback type: `lib/dynhds.h:111-113` (D) "Return CURLE_AGAIN to have header pair ignored."
- **Check:** Look for `if(result)` checks that treat `CURLE_AGAIN` as fatal, blocking calls added to
  avoid it, or a `CURLE_AGAIN` leaking into code that fails on any non-zero result. Each connect
  implementation starts with the `cf->connected` short-circuit and sets `cf->connected` only on the
  success path. Violations: closing a connection or logging an error on `CURLE_AGAIN`; a connect
  that redoes work when called again or marks itself connected before the filters below.
- **Applies when:** Non-blocking I/O, incremental parsers, or layered resumable setup driven by an
  event loop.
- **Don't apply when:** Purely blocking code, code built on async/await, or where a separate channel
  (byte count, enum state) already signals "incomplete".
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-API-006: Fetch a transfer's current time once per step with `Curl_pgrs_now(data)`, pass it down as `const struct curltime *pnow`, and give a time-dependent function an `X` or `_now` variant that takes `pnow`.

- **Rationale:** One clock read serves a whole processing pass, so every decision in the step agrees
  on "now", and the clock is read only when needed. TIME-KEEPING.md prefers passing a const pointer
  to the shared timestamp over copying the struct.
- **Evidence:**
  - `docs/internals/TIME-KEEPING.md:37-39` (stated): "Always use `Curl_pgrs_now(data)` to get the current time of a transfer" and do not use `curlx_now()` directly (loops excepted); `:46-48` prefers the const pointer; `:52-53`: do not store the returned pointer beyond the current invocation.
  - `lib/progress.c:172-176` (B): `Curl_pgrs_now` refreshes and returns `&data->progress.now`; `lib/progress.c:723-743`: `Curl_pgrsUpdateX`/`Curl_pgrsCheckX(data, pnow)` beside `Curl_pgrsCheck(data)`, which calls the X variant.
  - `lib/conncache.c:898` (B): `pnow` passed into pool upkeep.
  - `lib/connect.h:39-43` (C): `Curl_timeleft_now_ms`/`Curl_timeleft_total_now_ms` take `pnow`; `lib/connect.c:418-419`: `pnow = Curl_pgrs_now(data); timeout_ms = Curl_timeleft_now_ms(data, pnow);`.
  - `lib/cf-ip-happy.c:443-444`, `:461` (C): one `pnow` used for the timeout check and the attempt delay; `lib/cf-https-connect.c:215-217`, `lib/vdns/cf-dns.c:278-280`: helpers take `const struct curltime *pnow`.
  - `lib/url.c:2496-2498` (A): `pnow = Curl_pgrs_now(data);` reused for the timer and `url_find_or_create_conn(data, pnow)`.
  - `lib/splay.h:55-58` (F): `Curl_timeouts_next_ms(..., const struct curltime *pnow, ...)`.
  - `lib/http.c:1492` (D), `lib/vtls/openssl.c:3186` (E): time reads in these areas also go through `Curl_pgrs_now(data)`.
  - Searches I ran: `const struct curltime *pnow` appears 82 times in 23 lib/ files; direct `curlx_now(`/`curlx_pnow(` outside lib/curlx/ appears 27 times, mostly in multi-level loops, thread pools and startup.
- **Check:** Transfer-level code that calls `curlx_now()` itself, a helper that reads the clock in a
  loop or in each branch instead of taking `pnow`, or a `pnow` pointer stored in a long-lived
  struct, is a violation.
- **Applies when:** Many functions in one event-loop pass need timestamps and must agree on them.
- **Don't apply when:** Code needs elapsed wall time inside a blocking loop, where a stale timestamp
  would be wrong; read the clock there.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-API-007: Route generic filter operations through numbered events and queries listed in a header table with their arguments and result handling; a filter answers what it knows and passes any other query to `cf->next`, while `destroy`, `shutdown` and `cntrl` never chain to `cf->next` themselves.

- **Rationale:** New questions can be asked of a chain without changing the vtable. The chain
  walker, not each filter, owns event distribution, so a filter cannot visit a neighbour twice. The
  table fixes each event's arguments and how results combine ("first fail" or "ignored").
- **Evidence:**
  - `lib/cfilters.h:105-125` (C): event table with columns `arg1 arg2 return` and the "first fail"/"ignored" definitions; `lib/cfilters.h:166-182`: query table with `res1 res2`.
  - `lib/cfilters.h:36-37`, `:42-43`, `:127-129` (C): "Implementations MUST NOT chain calls to cf->next." on destroy, shutdown and cntrl.
  - `lib/cfilters.c:120-127` (C): `Curl_cf_def_query` passes down or returns `CURLE_UNKNOWN_OPTION`; `lib/cf-socket.c:2083-2085`: the same tail in a concrete filter.
  - `lib/cfilters.c:872-886` (C): `Curl_conn_cf_cntrl` walks the chain itself and skips filters whose `cntrl` is `Curl_cf_def_cntrl`; `lib/cfilters.c:188-189`: `cf->next = NULL` before `destroy` so a filter cannot reach its sub-chain.
  - `lib/http2.c:2804-2826` (D): the HTTP/2 filter answers `CF_QUERY_STREAM_ERROR`, `NEED_FLUSH`, `HTTP_VERSION` and passes the rest down.
  - `lib/vtls/vtls.c:1206-1233` (E): the TLS filter answers `CF_QUERY_SSL_INFO`, `SSL_CTX_INFO`, `ALPN_NEGOTIATED` and passes the rest down.
  - Search: the pass-down expression `cf->next->cft->query(cf->next, data, query, pres1, pres2)` appears 15 times in lib/.
- **Check:** Filter `query` functions end with a pass-down to `cf->next`; `cntrl`, `shutdown` and
  `destroy` never touch `cf->next`. A new event or query gets a row in the header table. Violation:
  a filter that swallows unknown queries, or recurses down the chain in `destroy`.
- **Applies when:** A chain or pipeline of components whose set of cross-cutting questions keeps
  growing.
- **Don't apply when:** The set of operations is small and fixed; plain vtable methods are clearer.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-API-008: Represent internal time budgets in milliseconds where 0 means "no limit" and a negative value means "already expired", and turn a computed exact 0 into -1.

- **Rationale:** One integer carries three states without an extra flag. The 0 to -1 fix-up stops a
  deadline hit exactly from being read as "unlimited".
- **Evidence:**
  - `lib/connect.c:159-163` (C): "If the value is 0, there is no timeout (ie there is infinite time left). If the value is negative, the timeout time has already elapsed."
  - `lib/connect.c:109`, `:131-132`, `:148-149` (C): `/* 0 is "no limit", fake 1 ms expiry */`.
  - `lib/cf-socket.c:2443-2446` (C): "avoid returning 0 as that means no timeout!"
  - `lib/vdns/hostip.c:1015-1019` (C): a negative timeout returns `CURLE_OPERATION_TIMEDOUT` at once; 0 is replaced by the resolve default.
  - `lib/cshutdn.c:63-69` (B): `return 0; /* not started or no limits */` and `return left_ms ? left_ms : -1;`; `lib/cshutdn.c:136-140`: `< 0` means shutdown timeout.
  - `lib/multi.c:1845-1847` (B): `if(timeout_ms < 0)` handles the timed-out transfer.
  - `lib/vtls/vtls.c:1501-1507` (E): blocking TLS shutdown tests `Curl_cshutdn_timeleft_ms(...) < 0` for expiry.
- **Check:** Every computed "time left" that can reach 0 is mapped to -1 before return, and callers
  test `< 0` for expiry and `!x` for unlimited. Violation: a subtraction whose 0 result is returned
  as is. Public interfaces differ: `curl_multi_timeout` uses -1 for "no timeout"
  (`lib/multi.c:3664-3670`), so the convention is internal only.
- **Applies when:** Timeouts are optional and computed by subtraction.
- **Don't apply when:** The language has an option type or a distinct "infinite" value, or the
  value crosses a public API with its own convention.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-API-009: Write constructors as `CURLcode X(struct T **pout, ...)` that build into a local, free the partial object on failure at one `out:` label with the same free function used for normal teardown, and finish with `*pout = result ? NULL : obj`.

- **Rationale:** The caller gets either a complete object or NULL, never a half-built one, and the
  error code says why. One exit and one cleanup function mean the error path needs no knowledge of
  how far construction got.
- **Evidence:**
  - `lib/http.c:4573-4577` (D): `Curl_http_req_make`: `out: if(result && req) Curl_http_req_free(req); *preq = result ? NULL : req;`; the same at `:4694-4698` (`Curl_http_req_make2`) and `:4861-4865` (`Curl_http_resp_make`).
  - `lib/http2.c:2866-2869` (D): `http2_cfilter_add` frees the ctx on failure and sets `*pcf = result ? NULL : cf;`.
  - `lib/cf-setup.c:459-465` (C): `ctx = NULL` once `Curl_cf_create` owns it, then `*pcf = result ? NULL : cf;`; `lib/cf-https-connect.c:772-779`: the same, then `cf_hc_ctx_destroy(data, ctx)` called unconditionally (a no-op when ownership passed); `lib/cf-socket.c:2142-2146`: `out:` frees cf and ctx with `cf_socket_ctx_free` on failure.
  - `lib/sendf.c:470-491` (B): `Curl_cwriter_create(struct Curl_cwriter **pwriter, ...)` ends `*pwriter = result ? NULL : writer;`; `lib/sendf.c:1032` the same for readers.
  - `lib/vtls/vtls.c:1332-1337` (E): the TLS filter constructor: `if(result) cf_ctx_free(ctx); *pcf = result ? NULL : cf;`.
  - Search: `= result ? NULL : ` appears 16 times in lib/ (in B, C, D and E files). Names vary (`_make`, `_create`, `_add`); the shape, not the name, is the rule.
- **Check:** Constructors return a status code and write the object through an out pointer that is
  set on every path; failure cleanup uses the type's ordinary free/destroy function, which accepts
  NULL and partial objects. Violations: returning a pointer where NULL hides several failures,
  leaving `*pout` unset on error, or hand-written partial cleanup that differs from the destroy
  function.
- **Applies when:** Object creation is several fallible steps or can fail for more than one reason.
- **Don't apply when:** The only possible failure is out-of-memory and NULL already says that, or
  the language has RAII.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### CURL-API-010: Pass strings as pointer-plus-length pairs, supply both from a literal with `STRCONST("lit")`, and give the NUL-terminated convenience variant its own name.

- **Rationale:** Header names, values and protocol tokens are slices of larger buffers that are not
  NUL-terminated where the slice ends. Explicit lengths avoid copies and scanning past the slice,
  and the macro stops hand-counted lengths from drifting out of step with the literal.
- **Evidence:**
  - `lib/curl_setup.h:1329-1332` (A): `#define STRCONST(x) x, CURL_CSTRLEN(x)`, commented as for functions that take "string,len".
  - `lib/dynhds.h:81-83`, `:90-96`, `:100-105` (D): `Curl_dynhds_get(name, namelen)` vs `Curl_dynhds_cget(name)`, `add` vs `cadd`, `h1_add_line(line, line_len)` vs `h1_cadd_line(line)`.
  - `lib/http.c:1733`, `:2414` (D): `curlx_str_casecompare2(name, STRCONST("Host"))`, `Curl_checkheaders(data, STRCONST("Content-Length"))`; `lib/http1.c:344`: `curlx_dyn_addn(dbuf, STRCONST("\r\n"))`.
  - `lib/curlx/dynbuf.h:39-42` (F): `curlx_dyn_addn(s, mem, len)` vs `curlx_dyn_add(s, str)`; `lib/curl_trc.c:680-686`: `curlx_str_casecompare2(&out, STRCONST("all"))` and siblings.
  - `lib/vdns/hostip.c:580-581` (C): `tailmatch(peer->hostname, hostname_len, STRCONST(".localhost"))`.
  - `lib/sendf.c:1122` (B): `Curl_bufq_cwrite(&ctx->buf, STRCONST("\r\n"), &n)`; `lib/strerror.c:665` (A): `curlx_strcopy(buf, buflen, STRCONST("No error"))`.
  - Known exception: `lib/http.c:1835-1844` hand-counts `"If-Modified-Since"`, 17 and siblings.
  - The variant's name is not uniform: dynhds marks the NUL-terminated form with a `c` prefix, dynbuf marks the length form with an `n` suffix, and `Curl_bufq_cwrite` (`lib/bufq.h:169-171`) uses `c` for "char" while still taking a length. So the rule is "distinct name", not a fixed affix.
- **Check:** String-taking internal APIs have a length parameter; literals passed to them use
  `STRCONST` rather than a counted number. Violations: `strlen()` on a slice, or magic lengths such
  as `"Content-Length", 14`.
- **Applies when:** Parsing or building protocol text from buffers.
- **Don't apply when:** The language has a native string-slice type.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-API-011: Make `init` functions for embeddable structs return void, work on caller-provided storage and allocate nothing (allocation waits for first use), and make their `free`/`destroy` safe to call again.

- **Rationale:** Embedding containers in larger structs costs nothing and cannot fail, which removes
  a class of error paths at setup. Teardown that leaves no dangling pointer and tolerates a second
  call keeps cleanup code simple.
- **Evidence:**
  - `lib/curlx/dynbuf.c:39-51` (F) with `docs/internals/DYNBUF.md:24` ("it cannot fail"): init sets fields only; allocation happens on the first add (`lib/curlx/dynbuf.c:88-97`, "first invoke").
  - `lib/hash.c:253-271` (F): init sets `h->table = NULL`; the table is allocated lazily at `lib/hash.c:344-348`, as `docs/internals/HASH.md:50-51` states.
  - `lib/llist.c:45-54` (F) with `docs/internals/LLIST.md:104`: "The function is infallible."
  - `lib/dynhds.c:63-72` (D): `Curl_dynhds_init` sets `hds = NULL` and limits only.
  - `lib/request.c:37-40` (B): `Curl_req_init` is a `memset`.
  - `lib/cfilters.c:317-326` (C): `Curl_cfchain_init` assigns fields; `lib/vdns/dnscache.c:848-852`: `Curl_dnscache_init` only calls the (non-allocating) hash init.
  - Teardown: `lib/curlx/dynbuf.c:53-64` (F) "this buffer can be reused"; `lib/hash.c:451-460` with `docs/internals/HASH.md:93-94` "Calling it multiple times is fine"; `lib/uint-table.c:94-100` `memset` to zero after free.
  - Search: 58 `void Curl_*_init(`/`void curlx_*_init(` definitions and prototypes in lib/. The `CURLcode`-returning inits (`Curl_hash_global_init`, `Curl_trc_init`, TLS backend context inits such as `lib/vtls/wolfssl.c:1259`) set up global or external resources, which is the documented boundary below.
- **Check:** Look at every `*_init` for an embeddable struct. Violations: an init that allocates,
  returns an error code, or leaves fields undefined; a free that leaves dangling pointers or crashes
  on a second call.
- **Applies when:** Containers and buffers embedded in other structs, especially in code that must
  handle running out of memory.
- **Don't apply when:** Objects that cannot exist without a resource (an open file, a socket, a TLS
  context); those need a fallible constructor (CURL-API-009).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-API-012: Lend large scratch buffers owned by the multi handle through borrow/release pairs with a borrowed flag, refuse a second borrow, and assert on release that the same pointer came back.

- **Rationale:** Many transfers share one buffer instead of each holding its own. The flag catches
  nested use, and pointers into the buffer are valid only while it is borrowed. The buffers are
  freed when no transfers remain.
- **Evidence:**
  - `lib/multiif.h:84-100`: the buffer "MUST be returned to the multi before it can be borrowed again"; "Pointers into the buffer remain only valid as long as it is borrowed"; `CURLE_AGAIN` if already borrowed.
  - `lib/multi.c:4121-4145`: borrow checks `xfer_buf_borrowed`, reallocates if too small, sets the flag.
  - `lib/multi.c:4148-4155`: release asserts `xfer_buf->data == buf` and clears the flag.
  - `lib/multi.c:4158-4251`: the same pattern for `ulbuf` and `sockbuf`; flags declared at `lib/multihandle.h:192-194`.
  - `lib/transfer.c:206-208`, `:308-309`: borrow at the start, release at `out:`.
  - `lib/multi.c:125-128`: buffers freed when the process set becomes empty.
- **Check:** Every `*_borrow` has a `*_release` on all paths, normally at the `out:` label.
  Violations: a borrowed pointer kept past the function, or a borrow with no release on an error
  path.
- **Applies when:** A single-threaded event loop processes many connections and each step needs a
  large temporary buffer.
- **Don't apply when:** Steps can run concurrently on threads, or the buffer must survive across
  calls.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## ERR: Error handling

### CURL-ERR-001: In a function that holds resources, carry the status in one `CURLcode result`, jump to a single exit label (`out:`) on failure, release everything there and return `result`.

- **Rationale:** Cleanup, unlocking and setting out-parameters are written once, so a new failure
  branch cannot leak or skip a release. Testing with `if(result)` straight after each call keeps
  propagation mechanical.
- **Evidence:**
  - `lib/url.c:2486-2488` `result = url_set_data_origin_and_creds(data); if(result) goto out;`
    (A); `lib/url.c:2085-2089` the `out:` block publishes `*pneedle` only on success.
  - `lib/sendf.c:476-494` `Curl_cwriter_create`: `result` preset to `CURLE_OUT_OF_MEMORY`,
    `goto out` on calloc failure, `out:` sets `*pwriter = result ? NULL : writer` and frees on
    error (B).
  - `lib/cf-socket.c:1555-1571` `out:` closes the socket on error, otherwise publishes it to the
    chain (C).
  - `lib/http2.c:2250-2256` `h2_submit` exit: frees `nva`, sets `*pstream`, cleans the header
    list (D).
  - `lib/vtls/vtls_scache.c:1290-1294` `out:` unlocks only `if(have_lock)` and destroys the
    session; `lib/vtls/openssl.c:4932-4934` `out:` frees the server certificate (E).
  - `lib/thrdpool.c:161-195` `result = CURLE_OUT_OF_MEMORY`, `goto out` on each failure,
    `result = CURLE_OK` just before `out:`, which destroys the half-built slot (F).
  - Search of `lib/`: 277 `out:` labels in 71 files, 1020 `goto out;`. Other labels are rare:
    `fail:` 29 (18 files), `error:` 15, `err:` 3, `bad:` 1 (e.g. `lib/easy.c:153`/`:219`,
    `lib/urlapi.c:1394-1395`/`:1449-1452`).
  - `docs/internals/CODE_STYLE.md:138-150` and checksrc `EQUALSNULL`/`NOTEQUALSZERO`
    (`scripts/checksrc.pl:172`, `:189`) require `if(!result)`/`if(result)` rather than
    comparisons with `CURLE_OK`, `0` or `NULL`.
- **Check:** A function with more than one failure point that acquires memory, a lock, a socket
  or a borrowed buffer has one `result` variable, `goto out` after each failing step, one cleanup
  block and one `return result;`. Violations: cleanup duplicated before several `return`s, an
  early `return` that skips a release, or several differently named status variables. A label
  other than `out` (`fail`, `error`) is a minor deviation, not a violation. checksrc flags
  `== NULL` and `!= 0` comparisons.
- **Applies when:** C code that acquires several resources per function and reports status by
  return code.
- **Don't apply when:** The language has destructors, `defer`, `finally` or exceptions.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### CURL-ERR-002: Chain straight-line dependent steps as `if(!result) result = step();` so the first failure skips the rest, and test `result` once at the end.

- **Rationale:** Long sequences of appends, encoders and setup steps stay flat, need one error
  test, and the error reported is the first one, because no later step runs to overwrite it.
- **Evidence:**
  - `lib/url.c:2518-2521` connection setup, then `if(!result) result = Curl_headers_init(data);`
    (A).
  - `lib/transfer.c:773-777` flush, then `if(!result) result = Curl_cw_out_done(data);`;
    `lib/multi.c:727-728` (B).
  - `lib/connect.c:434-439` pollset set-up chained, then `if(result) goto out;` (C).
  - `lib/http.c:2929-2943` host, auth, reader, resume and range chained, then one
    `if(result) goto out;`; `lib/dynhds.c:378-389` four appends per header (D).
  - `lib/vtls/vtls_spack.c:196-200` the session encoder; `lib/vtls/vtls_scache.c:295-303` CA /
    CApath / CRL key parts (E).
  - `lib/urlapi.c:1903-1912` `uc = urlget_login(); if(!uc) uc = urlget_host(); if(!uc) uc =
    urlget_port(); if(uc) goto error;` (F). The parser variant chains with `||`:
    `docs/internals/STRPARSE.md:9-19` (stated), used at `lib/mprintf.c:154-155`.
  - Search: 177 `if(!result)` / `result = ...` chains in 55 files under `lib/`.
- **Check:** In a sequence of three or more fallible calls with the same cleanup, look for either a
  `result` chain or `goto out` after each step. Violations: nested `if` pyramids, a later call
  whose return value overwrites an earlier unchecked failure.
- **Applies when:** Several fallible steps share one error type and one cleanup path.
- **Don't apply when:** Each step needs its own cleanup (use the exit label of CURL-ERR-001), or
  the language has exceptions or `?`-style propagation.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-003: Report a failure where it is detected, with `failf()` naming the specific cause next to a specific `CURLcode`; use `infof()` for survivable conditions and `CURL_TRC_*` for developer tracing, and clear stale messages with `Curl_reset_fail()` when a racing attempt wins.

- **Rationale:** `failf` fills the application's error buffer only once per transfer (the first
  message wins), so the innermost code, which knows the real cause, must write it. The code is
  for the program, the text is for the human. When several connection attempts race, the losers'
  messages must not survive into a successful transfer.
- **Evidence:**
  - `lib/curl_trc.c:174-196` `Curl_failf`: "for messages stating why we failed"; it copies into
    `errorbuffer` only `if(!data->state.errorbuf)`, i.e. the first message stays;
    `lib/curl_trc.c:198-203` `Curl_reset_fail` clears it (F).
  - `lib/url.c:2143-2145` `failf(data, "URL rejected: %s", ...)` beside the mapped code;
    `lib/easy.c:787-789` "easy handle already used in multi handle" + `CURLE_FAILED_INIT` (A).
  - `lib/cf-socket.c:506-510` "failed to open socket: ..." + `CURLE_COULDNT_CONNECT`;
    `lib/vdns/hostip.c:335-339` `hostip_resolv_failed` writes the message and returns the code
    together (C).
  - `lib/cf-ip-happy.c:489-492` resets old failures when attempts restart; `lib/cf-ip-happy.c:889-890`
    and `lib/cf-https-connect.c:209-211` reset after the winner is chosen (C). Search:
    `Curl_reset_fail` is called only at these three places.
  - `lib/http.c:3137-3138` "Invalid Content-Length" + `CURLE_WEIRD_SERVER_REPLY`;
    `lib/http_chunks.c:144-147` over-long chunk size + `CURLE_RECV_ERROR`; `lib/http.c:3986`
    `infof` for an assumed close; `lib/http2.c:1013` `CURL_TRC_CF` per frame (D).
  - `lib/vtls/openssl.c:4288-4289` "SSL certificate problem: %s" with the X509 reason;
    `lib/vtls/openssl.c:3374-3377` session not accepted: `infof` and continue;
    `lib/vtls/openssl.c:3921` "failf() is already done in client_cert()" avoids a second report (E).
- **Check:** Every error return a user can trigger in a transfer is preceded, at the detection
  site, by a `failf` whose text names the cause. Violations: a bare error return from a site that
  knows the cause, a caller adding a vaguer `failf` on top (it would be lost or would hide the
  real one), `failf` for a condition the transfer survives, or a racing-attempt design that keeps
  a loser's message after success.
- **Applies when:** A library returns codes and also offers one human-readable error string per
  operation.
- **Don't apply when:** Errors are structured values or exceptions that carry their own context;
  hot internal helpers whose caller writes the message.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-004: Translate a foreign error domain (third-party library, sub-API code type, `CURLMcode`) at the boundary in one mapping function, macro or table with a generic fallback, keeping "too large" distinct from "out of memory".

- **Rationale:** Callers handle one vocabulary, a callee's code never leaks into the wrong enum,
  and the mapping decisions (format error vs out of memory vs internal) are made once.
  Applications get the same codes whichever backend is active.
- **Evidence:**
  - `lib/url.c:1173-1185` `Curl_uc_to_curlcode` switch with `default: return CURLE_URL_MALFORMAT;`;
    `lib/easy.c:743-749` multi error mapped to `CURLE_OUT_OF_MEMORY` or a generic code, "The
    other multi errors should never happen" (A).
  - `lib/multi.c:1218-1222` and `lib/multi_ev.c:515-516` `CURLcode` to `CURLMcode`: OOM becomes
    `CURLM_OUT_OF_MEMORY`, anything else `CURLM_INTERNAL_ERROR` (B).
  - `lib/vdns/hostip.c:73-74` `RESOLV_FAIL(for_proxy)` picks the proxy or host code;
    `lib/cf-socket.c:1424-1425` a resolve failure of a bind name becomes `CURLE_INTERFACE_FAILED` (C).
  - `lib/content_encoding.c:440-474` `brotli_map_error`: format errors to
    `CURLE_BAD_CONTENT_ENCODING`, allocation errors to `CURLE_OUT_OF_MEMORY`, fallback
    `CURLE_WRITE_ERROR`; `lib/http2.c:344-349` nghttp2 `rv` reported with `nghttp2_strerror`,
    returned as `CURLE_HTTP2` (D).
  - `lib/vtls/openssl.c:4276-4283` verify-failed reason to `CURLE_PEER_FAILED_VERIFICATION`;
    `:4297-4301` certificate-required alert to `CURLE_SSL_CLIENTCERT`; `:3891-3893` cipher list
    rejected to `CURLE_SSL_CIPHER` (E).
  - `lib/urlapi.c:103-105` `cc2cu(x)`: `CURLE_TOO_LARGE` to `CURLUE_TOO_LARGE`, everything else
    to `CURLUE_OUT_OF_MEMORY`; `lib/curlx/dynbuf.c:202-206` printf's `MERR_TOO_LARGE` back to
    `CURLE_TOO_LARGE` (F).
- **Check:** Find places where a function of one domain returns or assigns a value from another
  enum or from a foreign library. Each should go through the module's one mapping point, which
  has a fallback for unexpected values. Violations: a foreign integer returned as a `CURLcode`,
  a cast between code types, ad hoc mapping repeated at several call sites, or a size-limit
  failure reported as out of memory.
- **Applies when:** Several error-code types or wrapped libraries meet.
- **Don't apply when:** The whole program shares one error type.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-005: Let the first fatal error win: when cleanup, flushing or follow-on work also fails, merge its result so it never overwrites an earlier failure (`Curl_1st_fatal`).

- **Rationale:** The first failure is the cause; later failures are usually its consequences and
  would hide it. `CURLE_AGAIN` is not a failure, so a real error may replace it.
- **Evidence:**
  - `lib/url.h:80-82` "Always eval all arguments, return the first result != (CURLE_OK |
    CURLE_AGAIN) or `r1`"; `lib/url.c:2633-2640` the implementation (A).
  - `lib/easy.c:1267-1268`, `:1273-1274` `curl_easy_pause` merges the send and receive pause
    results (A).
  - `lib/multi.c:725` `result = Curl_1st_fatal(result, Curl_xfer_write_done(...))` in
    `multi_done` (B).
  - `lib/http.c:4059-4060` the delayed header write merged into the earlier result;
    `lib/http2.c:2055-2061` "Do not replace a previous error result NOR a successful result with
    an egress error"; `lib/http2.c:956-958` "If we already encountered an error, skip further
    writes"; `lib/content_encoding.c:125-126` a zlib cleanup error is used only if
    `result == CURLE_OK` (D).
- **Check:** Where a second fallible operation runs after a possible failure (cleanup, flush,
  done handling), its result is merged with `Curl_1st_fatal`, guarded by `if(!result)`, or
  dropped. Violation: `result = cleanup();` straight after an earlier error.
- **Applies when:** Multi-step operations whose cleanup or flushing can also fail.
- **Don't apply when:** Errors are collected into a list on purpose.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-006: Give stateful parsers, protocol sessions, connection filters, client readers/writers and the multi handle a latched failure state: record the first fatal error and fail every later call at once.

- **Rationale:** After a framing error the stream position is unknown and continuing would read
  garbage. After an application callback has failed, calling it again (e.g. while flushing at
  cleanup) can crash application code. After the application's multi-level callback fails, the
  event state it holds can no longer be trusted.
- **Evidence:**
  - `lib/sendf.c:724-729` "Once we have errored, we will return the same error forever";
    `lib/sendf.c:798-806` a bad read-callback return sets `errored` and `error_result` (B).
  - `lib/cw-out.c:235-237` "If we errored once, we do not invoke the client callback again";
    `lib/cw-out.c:424-430` sets `errored` ("See issue #13337") (B).
  - `lib/multi.c:3699-3702` timer callback returning -1 sets `multi->dead` and returns
    `CURLM_ABORTED_BY_CALLBACK`; `lib/multi.c:2767-2774` every transfer is then finished with
    `CURLE_ABORTED_BY_CALLBACK`; `lib/multihandle.h:189-190` `BIT(dead)` "everything needs to
    crash and burn" (B).
  - `lib/cf-socket.c:1557` and `:1758` set `CF_CTX_ST_SOCK_ERR` on failure;
    `lib/cf-socket.c:1644-1645` a later connect call returns `CURLE_COULDNT_CONNECT` at once (C).
  - `lib/http_chunks.c:122-123` `CHUNK_FAILED` returns at once; error paths set
    `ch->state = CHUNK_FAILED` and `last_code` (`:144-147`) (D).
  - `lib/ngh2_shim.c:43-52` `Curl_ngh2_is_fatal` latches `fatal_rv`; wrappers begin
    `if(ngh2->fatal_rv) return ngh2->fatal_rv;` (`:91-92`); `:196-198` re-checks after the call
    because "a callback might trigger a fatal state" (D).
- **Check:** For each incremental parser, session, filter or callback-calling stage, find the
  state or `errored` field: an error must set a terminal state that the entry point tests
  first. Violations: an error return that leaves the state as it was, so the next call resumes
  mid-frame; an application callback that can be called again after it failed; a multi-level
  callback failure that fails only the current transfer.
- **Applies when:** Incremental parsers, protocol sessions, wrappers over libraries with fatal
  error classes, and stages that call user callbacks and may be driven again after a failure.
- **Don't apply when:** The failure ends the object at once and no further calls are possible,
  or the format is self-synchronising and resyncing is an intended feature.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-007: Make a growable buffer free itself when an append fails, so callers can return the error at once with no cleanup of their own.

- **Rationale:** Strings are built in long chains of appends. If any failure leaves the buffer
  freed, there is no leak to miss and no partial string to misuse.
- **Evidence:**
  - `docs/internals/DYNBUF.md:46`, `:56`, `:66`, `:76` "If this function fails it calls
    `curlx_dyn_free` on `dynbuf`" (stated for each append function).
  - `lib/curlx/dynbuf.c:84-87` frees on hitting the size limit; `lib/curlx/dynbuf.c:106-111`
    frees on a realloc failure (F).
  - `lib/mprintf.c:1390-1393` `curlx_dyn_vprintf` frees the buffer on error, keeping the
    contract (F).
  - `lib/urlapi.c:1897-1899`, `:1918-1919` `urlget_url` returns straight after a failed
    `curlx_dyn_addf` on its local buffer (F).
  - `lib/http.c:4089-4092` a local `last_header` buffer: `if(result) return result;` with no
    free (D).
- **Check:** At calls to the `curlx_dyn_add*` functions, an extra free on the error path is
  redundant (common and harmless, e.g. `lib/http.c:4615-4616`). In a new growable-buffer module,
  check that every failing append frees the buffer, or that callers free on error.
- **Applies when:** A string builder used in long append chains.
- **Don't apply when:** Callers need to keep partial output after a failure (streaming writers).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-008: On failure leave the caller's state unchanged: write results into caller-owned objects and out-pointers only after the last point of failure, and build a replacement value before freeing the old one.

- **Rationale:** A failed parse or setter never leaves a half-updated object or a dangling
  previous value; a failed allocation keeps the previous, valid setting. Building first also
  stays correct when the new value points into the old one.
- **Evidence:**
  - `lib/setopt.c:1843-1850` "duplicate first, so that a failure keeps the previous copy", then
    free old and store new; `lib/setopt.c:140-150` credentials parsed into new strings, old ones
    freed only after success; `lib/setopt.c:2132-2135` "free the old after the storing the new in
    case the input is actually pointing back to this" (A).
  - `lib/url.c:2085-2089` `*pneedle` set only `if(!result)` (A).
  - `lib/sendf.c:491` `*pwriter = result ? NULL : writer;`; `lib/select.c:347-356` the larger
    pollfd array is allocated and filled before the old one is freed (B).
  - `lib/cf-socket.c:1555-1567` the socket is published to the filter chain only in the success
    branch of `out:` (C).
  - `lib/vtls/vtls_scache.c:248`, `:354` `*ppeer_key` is NULL until every key part has been
    added; `lib/vtls/openssl.c:2653-2656` `*psession` set only `if(!result)` (E).
  - `lib/urlapi.c:1458-1470` `parseurl_and_replace` parses into a stack `CURLU tmpurl` and
    replaces `*u` only if parsing worked; `lib/urlapi.c:597-613` `u->zoneid` replaced only after
    the host write succeeded; `lib/curlx/strparse.c:69-73` advances `*linep` only on success (F).
- **Check:** For functions with out-parameters, every failing return leaves them NULL/unset (or
  documented). For setters and parsers that modify a long-lived object, no field is written
  before the last point of failure. Violation: `free(field); field = strdup(x);` where the
  strdup can fail, or a field updated before a later step that can still fail.
- **Applies when:** Parsers, decoders, constructors with out-pointers and setters on long-lived
  objects.
- **Don't apply when:** Streaming operations where partial progress is the documented result
  (bufq reads and writes report bytes moved).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-009: Cache a failed name lookup as a negative entry only when the resolver answered authoritatively that the name does not exist, never on a transient or local failure.

- **Rationale:** A timeout, an overloaded server or out-of-memory says nothing about the name;
  caching it would make every later transfer fail for the cache lifetime.
- **Evidence:**
  - `lib/vdns/asyn.h:241-244` `BIT(negative_answer)` "Only such failures may be cached as
    negative entries, not transient or local resolver failures."
  - `lib/vdns/hostip.c:533-536` documents `*pnegative`; `lib/vdns/hostip.c:749-751` and
    `:1096-1102` add a negative entry only when it is set.
  - `lib/vdns/asyn-thrdd.c:355-373` `gai_negative()` accepts only `EAI_NONAME`/`EAI_NODATA`;
    `lib/vdns/asyn-thrdd.c:883-897` negative only when every A/AAAA query answered so.
  - Exception, stated in the code: resolvers that cannot tell the two apart treat every failure
    as negative, `lib/vdns/hostip.c:644-646` and `lib/vdns/asyn-thrdd.c:449-451`.
- **Check:** In any cache of failures, find what sets the negative flag; it must be tied to an
  authoritative "does not exist" answer, with any backend that cannot tell marked as such.
  Violation: caching every failed lookup.
- **Applies when:** Caching results of a remote or fallible lookup, including failures.
- **Don't apply when:** Failures are never cached.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-ERR-010: When reusing a cached TLS session fails or is refused, log it with `infof` and continue with a full handshake instead of failing the transfer.

- **Rationale:** Session resumption only saves round trips; a stale, rejected or unverified
  ticket must never turn into a failed transfer.
- **Evidence:**
  - `lib/vtls/openssl.c:3367-3377` "If OpenSSL does not accept the session from the cache, this
    is not an error. We continue without it."
  - `lib/vtls/openssl.c:3387-3389` session from an unverified connection dropped, connect
    continues.
  - `lib/vtls/openssl.c:4819-4822` server declined resumption: "doing full checks".
  - `lib/vtls/vtls_scache.c:1022-1023` returning a session to the cache ignores the result
    (`(void)Curl_ssl_scache_put(...)`).
  - Narrowed: storing a new session is not best-effort; `lib/vtls/openssl.c:2600-2659`
    propagates allocation failures while creating it.
- **Check:** A failure while applying or verifying a cached session falls back to the normal
  path with an `infof`. Violation: a cache miss, decode failure or refused session propagated as
  a transfer error.
- **Applies when:** A cache or fast path layered over a correct slow path.
- **Don't apply when:** The cached item is itself the required result.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MEM: Memory and ownership

### CURL-MEM-001: Allocate and free only through the `curlx_` allocator macros, which record file and line in memory-debug builds and call the application-replaceable callbacks in release; raw libc allocators are banned by checksrc, and third-party allocator hooks point at curl's allocator.

- **Rationale:** One indirection gives three things: applications can install their own
  allocator (`curl_global_init_mem`), debug builds log every allocation with its source location
  for leak analysis, and the test harness can make a chosen allocation fail, including inside
  nghttp2 and zlib.
- **Evidence:**
  - `lib/curl_setup.h:1503-1511` `curlx_malloc` etc. map to `curl_dbg_*(..., __LINE__, __FILE__)`
    under `CURL_MEMDEBUG`; `:1523-1528` to `Curl_cmalloc` etc. inside libcurl; `:1355-1359` those
    are the replaceable callbacks; `lib/easy.c:250-252` `curl_global_init_mem` installs them (A).
  - `docs/internals/CODE_STYLE.md:337-343` banned-functions section, listing `calloc`, `free`,
    `malloc`, `realloc`, `strdup` (`:370`, `:379`, `:397`, `:406`, `:418`);
    `scripts/checksrc.pl:76`, `:85`, `:103`, `:112`, `:124` the same in `%banfunc`, reported as
    `BANNEDFUNC` (`:157`).
  - Use in every area: `lib/easy.c:1042` (A), `lib/multi.c:4100` (B), `lib/cfilters.c:304` (C),
    `lib/http.c:4540` (D), `lib/vtls/vtls.c:194` (E), `lib/bufq.c:177` (F).
  - `lib/memdebug.c:225` the debug allocator itself calls `Curl_cmalloc`, so user callbacks still
    apply under tracking (G); `tests/unit/unit1602.c:58` tests allocate with `curlx_malloc` too (G).
  - Third-party hooks: `lib/http2.c:485-486` nghttp2 `nghttp2_mem` built from
    `Curl_nghttp2_*`, defined at `:2987-3009` over `Curl_cmalloc`/`Curl_cfree`;
    `lib/content_encoding.c:97-108` zlib `zalloc_cb`/`zfree_cb` ("not a typo, keep it
    curlx_calloc()"); `:611-615` zstd custom memory (D).
  - Search: 972 `curlx_(malloc|calloc|realloc|strdup|free)(` calls in `lib/`. Raw allocator calls
    outside comments: only `lib/vtls/vtls_scache.c:88`, `:98` and `lib/vssh/libssh.c:358`, `:362`,
    each freeing memory a third party allocated, with a checksrc exemption and a reason
    (`lib/vtls/vtls_scache.c:97-98`), plus the Windows-only `lib/curlx/win32-fopen.c:54-55`.
- **Check:** Machine-checked by `scripts/checksrc.pl` (BANNEDFUNC). By hand: every third-party
  library that accepts allocator hooks is given curl's allocator; memory allocated by a foreign
  library is released with that library's or the system's free, marked with a checksrc
  exemption and a comment. Violation: a bare `malloc`/`free` without such a marker.
- **Applies when:** A library that must let applications control memory, or wants leak tracking
  and failure injection in tests.
- **Don't apply when:** Garbage-collected languages, or a program that owns its process and has
  no reason to replace the allocator.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-002: Free a pointer that outlives the statement with `curlx_safefree(p)`, which frees and sets it to NULL; checksrc flags a hand-written free followed by a NULL assignment.

- **Rationale:** A cleared pointer cannot be freed twice or used after free, and a later cleanup
  path can test or free it again safely. Being a macro, it keeps the debug allocator's file and
  line at the call site.
- **Evidence:**
  - `lib/curl_setup.h:1361-1370` the macro, "also assigns NULL to given pointer when free'd" and
    logs at the caller's location.
  - `scripts/checksrc.pl:209`, `:986-990` `USESAFEFREE` "replace curlx_free() + NULL assignment
    with curlx_safefree()".
  - `lib/url.c:163` (A); `lib/multi.c:690`, `:4129` (B); `lib/vdns/asyn-base.c:252` (C);
    `lib/http.c:1939`, `lib/http2.c:2253` (D); `lib/vtls/vtls.c:212`, `lib/vtls/openssl.c:1759`
    (E); `lib/escape.c:303`, `lib/u8_strset.c:275` (F).
  - Search: 305 `curlx_safefree(` uses in 68 files under `lib/`; a PCRE search for
    `curlx_free(x);` followed by `x = NULL;` finds none.
- **Check:** Machine-checked (USESAFEFREE). By hand: struct members and long-lived pointers are
  released with `curlx_safefree`; a plain `curlx_free` is acceptable only for a local that goes
  out of scope or a struct freed in the next statement.
- **Applies when:** C code where freed pointers can be reached again by later cleanup.
- **Don't apply when:** Languages with ownership types or garbage collection.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-003: Wipe secrets (passwords, keys, bearer tokens) and freed handle structs with `curlx_strzero`/`curlx_memzero` before releasing the memory.

- **Rationale:** Freed heap memory can be reused or dumped; zeroing keeps credentials out of later
  allocations and core files. The wipe uses a primitive the compiler cannot remove as a dead
  store. Zeroing a whole handle also makes a later use-after-free fail visibly (its magic is
  gone, see CURL-INV-003).
- **Evidence:**
  - `lib/curl_setup.h:1672-1688` `curlx_memzero_low` mapped to `memset_s`, `explicit_bzero` or
    `memset_explicit`; `lib/curlx/strdup.c:99-124` the fallback calls `memset` through a
    `const volatile` function pointer (F).
  - `lib/setopt.c:148-149` `curlx_strzero(*passwdp); curlx_free(*passwdp);`;
    `lib/url.c:155-160` `CURL_EASY_STR_CLEAR0` for password, key password, bearer and proxy
    passwords (macro at `lib/urldata.h:1206-1207`); `lib/url.c:330-331` the easy handle and
    `lib/curl_share.c:72-73` the share handle zeroed before free (A).
  - `lib/multi.c:3141-3142` the multi handle zeroed before free (B).
  - `lib/urlapi.c:73-74` `free_urlhandle` zeroes the password before freeing it;
    `lib/u8_strset.c:273-275` `unset0` zeroes the value before `curlx_safefree` (F).
  - Search: 39 call sites of `curlx_strzero`/`curlx_memzero`/`CURL_EASY_STR_CLEAR0` across
    `lib/`.
- **Check:** Find fields and variables holding passwords, tokens or keys; every free or
  overwrite of them is preceded by a zeroing call. Public handle structs are zeroed before
  free. Violation: a credential freed or replaced with plain `curlx_free`, or zeroing with plain
  `memset` that the compiler may drop.
- **Applies when:** Code that holds credentials or key material in heap memory.
- **Don't apply when:** Non-sensitive data, where the wipe only costs time.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-MEM-004: Make ownership transfer explicit: a function that takes ownership states in its header whether it does so on every outcome or only on success and honours that on every path; the giver NULLs its pointer at the hand-off, and a local still set at the exit label is freed there.

- **Rationale:** The caller never has to guess whether a failed call consumed its argument, so
  there is no leak or double free on error paths. Clearing the giver's pointer lets the shared
  `out:` cleanup run unchanged without freeing what it no longer owns.
- **Evidence:**
  - On every outcome: `lib/url.h:53-55` "Takes ownership of `meta_data` and destroys it when the
    call fails", honoured at `lib/easy.c:1514-1517` and `lib/url.c:2590-2593` (A);
    `lib/vtls/vtls_scache.h:137-138` "Takes ownership of `sdata` and `sobj` regardless of return
    code", `:168-169` "takes ownership of `s` in all outcomes" (E); `lib/u8_strset.h:74` "takes
    ownership of `str` even on failure" (F); `lib/sendf.h:325` (B).
  - On success only: `lib/thrdqueue.h:72-73` "The caller needs to clear any reference to "item"
    on success" (F), followed at `lib/vdns/asyn-thrdd.c:626-630` `item = NULL;` after a
    successful send (C); `lib/cf-setup.c:459-468` `ctx = NULL` after `Curl_cf_create` succeeds,
    `out:` frees `ctx` if still set (C).
  - Giver clears its pointer: `lib/vdns/dnscache.c:514-524` `dns->addr = *paddr1; *paddr1 = NULL;`
    (C); `lib/dynhds.c:189-196` `entry = NULL` after storing, `out:` frees `entry` if still set;
    `lib/http.c:4638-4639` `req->path = path; path = NULL;` with the unconditional
    `curlx_free(path)` at `:4652` (D); `lib/vtls/openssl.c:2635` `der_session_buf = NULL; /* took
    ownership of sdata */`, `:2646-2647`; `lib/vtls/vtls_scache.c:1096-1101`
    `sobj = NULL; /* peer took ownership */` with the destructor at `out:` (E).
- **Check:** For each function that stores a caller-provided allocation, its header comment says
  whether it takes ownership on failure, and every return path matches. At each call, the giver
  NULLs its pointer right after the hand-off (immediately for "all outcomes", after the success
  test for "on success"), and the exit label frees any local still set. Violations: no
  ownership comment, a callee that leaks its argument on an error path, a caller that frees
  after a consuming call.
- **Applies when:** C code that passes heap objects between modules.
- **Don't apply when:** Ownership is expressed by the type system (RAII, move semantics,
  garbage collection).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-005: Make every destroy function accept NULL and partly built objects, and have constructors clean up on failure by calling it; give embedded value types a release-contents function and a `_reset` that empties but may keep allocations.

- **Rationale:** Error paths need no knowledge of how far construction got: one cleanup path
  serves normal teardown and failed construction, and callers never write `if(p) destroy(p)`.
  Separating release from reset lets embedded, reused objects (per-request header lists, buffer
  queues, pollsets) avoid reallocating.
- **Evidence:**
  - `lib/cf-https-connect.c:125-128` `cf_hc_ctx_destroy` begins `if(ctx)`; the constructor
    sets `ctx = NULL` on success and calls it unconditionally at `out:` (`:772-779`);
    `lib/cf-socket.c:860-862` `cf_socket_ctx_free` guarded, used on the constructor's failure
    path at `:2142-2146` (C).
  - `lib/http.c:4701-4703` `Curl_http_req_free` begins `if(req)` (D).
  - `lib/vtls/vtls.c:209-211` `cf_ctx_free` begins `if(ctx)`; `lib/vtls/vtls_scache.h:164`
    "Destroy a `session` instance. Can be called with NULL.", honoured at
    `lib/vtls/vtls_scache.c:461-463` (E).
  - Release vs reset, stated: `lib/dynhds.h:64-68` "Frees all data held in `dynhds`, but not the
    struct itself" / "May keep allocations around" (D); `lib/bufq.h:135-143` reset "Keep any
    allocated buffer chunks around" / free "all resources" (F); `lib/select.h:129-132` pollset
    cleanup "Free any allocated resources" / reset "to an empty pollset" (B).
  - Narrowed: the names vary (`Curl_bufq_free` and `curlx_dyn_free` release contents of an
    embedded struct; `Curl_dynhds_cleanup` does the same), and contents-release functions on
    embedded structs assert a non-NULL argument instead of accepting NULL
    (`lib/dynhds.c:90-93`).
- **Check:** Each function that frees a heap object it is given begins with a NULL check (or is
  naturally NULL-safe), and constructors call it on their failure path. Embedded types that are
  reused offer a reset that keeps capacity. Violations: callers guarding destroy calls with
  `if(p)`, a constructor with hand-written partial cleanup duplicating the destructor.
- **Applies when:** C code with multi-step constructors and reusable embedded containers.
- **Don't apply when:** Languages with RAII or garbage collection.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-006: Allocate a struct and its variable-length strings or data in one block (trailing `char x[1]` member or pointers into the space after the struct), so one free releases everything.

- **Rationale:** One allocation per object instead of two or three: fewer failure paths, no
  partial-free states, and the data sits next to its metadata. The project states this as a goal
  for peers.
- **Evidence:**
  - `docs/internals/PEERS.md:121-124` the peer "is allocated with space of the `user_hostname`
    ... This keeps the number of allocations the same as before."
  - `lib/peer.h:45` `char user_hostname[1];` and `lib/peer.c:122-124` one `curlx_calloc` for the
    struct and its strings; `lib/curl_addrinfo.c:172-177` addrinfo, sockaddr and canonical name
    in one block; `lib/vdns/dnscache.c:477-480` DNS entry with its hostname (C).
  - `lib/dynhds.c:39-47` one `curlx_calloc(1, sizeof(*e) + namelen + valuelen + 2)` with `name`
    and `value` pointing inside it; `lib/headers.h:38` with `lib/headers.c:376-380`;
    `lib/http.h:209` with `lib/http.c:4540` (D).
  - `lib/multihandle.h:81-84` `struct Curl_fixed_buf { size_t len; char data[1]; }` allocated
    at `lib/multi.c:4098-4100` with an overflow guard (B).
  - `lib/bufq.h:33-41` `buf_chunk` with trailing `x.data[1]`, allocated at `lib/bufq.c:177`;
    `lib/hash.h:44` `char key[1]; /* allocated memory following the struct */` (F).
- **Check:** Records that own short strings or data set once at creation are allocated with
  their payload; the size sum is guarded against overflow (`lib/dynhds.c:39-40`). Violation: a
  separate `strdup` per field of an immutable record.
- **Applies when:** Small records whose variable parts are fixed at creation.
- **Don't apply when:** The variable parts change size or are reassigned independently later.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-007: Give destroy, unlink and release functions the holder's pointer by address and leave it NULL, clearing it before teardown; share immutable objects by reference count through `link(&dst, src)` / `unlink(&p)`.

- **Rationale:** No dangling pointer is left in the holder, a second release is a no-op, and
  clearing first protects callbacks that fire during teardown. Connections, filters and
  resolves can share one peer or DNS entry without copying.
- **Evidence:**
  - `lib/url.c:224-232` `Curl_close(struct Curl_easy **datap)` NULL-checks, then `*datap = NULL;`
    before cleanup; `lib/curl_share.c:139-148` `share_unlink` NULLs `*pshare` before the
    refcount drop (A).
  - `lib/conncache.c:69-78` `cpool_bundle_unlink` NULLs `*pbundle` before dropping the
    refcount (B).
  - `lib/peer.c:312-323` `Curl_peer_link` unlinks the old target first and asserts no
    wraparound; `lib/peer.c:326-340` `Curl_peer_unlink` NULLs `*ppeer` before freeing;
    `lib/vdns/dnscache.c:819-832` `Curl_dns_entry_unlink(data, &dns)` same shape;
    `lib/cfilters.h:333-339` `Curl_conn_cf_discard(**pcf)` "Destroy `*pcf` ... and NULL it" (C).
  - `docs/internals/PEERS.md:126-133` "Code needs to use `Curl_peer_link()` and
    `Curl_peer_unlink()` to keep/release references."
  - `lib/slist.c:142-147` `Curl_slist_safefree(struct curl_slist **plist)` (F).
- **Check:** Internal functions that release an owned or shared object take `T **` and leave it
  NULL; every struct member holding a shared object is set through the link function and
  released through unlink. Violations: a release function taking `T *` that leaves the holder
  dangling, or a shared object assigned with plain `=`.
- **Applies when:** C code where objects are shared or released from several places.
- **Don't apply when:** Exported destructors whose signature is frozen (`curl_easy_cleanup`
  takes `CURL *`), or ownership is strictly tree-shaped.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-008: Keep lists and the timeout tree intrusive (the caller embeds the node in its own object, so linking allocates nothing), and have containers release elements only through a caller-supplied destructor, NULL meaning "not owned".

- **Rationale:** No allocation on insert means list and tree insertion cannot fail. Destructor
  callbacks keep the release policy with the owner instead of the container.
- **Evidence:**
  - `docs/internals/LLIST.md:11-12` designed "to avoid dynamic memory allocation";
    `:33-37` each list needs its own node struct inside the object; `docs/internals/SPLAY.md:70-71`
    "does not allocate any memory".
  - `lib/urldata.h:467-468` the easy handle embeds `struct Curl_tree splaynode` for the timeout
    tree (A).
  - `lib/headers.h:30-31` with `lib/headers.c:390` `Curl_llist_append(&data->state.httphdrs, hs,
    &hs->node)` (D).
  - `lib/vtls/vtls_scache.h:133` with `lib/vtls/vtls_scache.c:925` (E).
  - `lib/thrdpool.c:39-40` node embedded first (F).
  - Destructors: `lib/llist.h:28` with `lib/llist.c:185-186`; `lib/hash.h:30`, `:49-50` a table
    destructor plus a per-element override, applied at `lib/hash.c:298-302`;
    `docs/internals/BUFREF.md:51-53` a NULL destructor for static buffers (F).
  - Narrowed: the hash table is not intrusive; it allocates one element per entry (its key in
    the same block, see CURL-MEM-006).
- **Check:** New list or tree uses embed a node in the element and pass it to the insert call;
  containers that own elements are given a destructor. Violations: allocating a wrapper node per
  insert, or a container freeing elements with `curlx_free` directly.
- **Applies when:** Objects that live in one or a few known collections.
- **Don't apply when:** Elements are values copied into the container, or one object must sit in
  an unbounded number of collections.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-009: When a struct's pointer member may be either borrowed or owned, record which in a flag and free only when the flag says owned.

- **Rationale:** The same struct can point at someone else's data (cheap, for matching or a
  stack buffer) or own a copy (when it must outlive the source), without a second struct type and
  without guessing at cleanup.
- **Evidence:**
  - `lib/urldata.h:606` `BIT(rangestringalloc); /* the range string is malloc()'ed */`;
    `lib/url.c:1523-1534` free the old value only if the flag is set, set it after allocating;
    `lib/url.c:255-256` at close (A).
  - `lib/select.h:190-195` `BIT(allocated_pfds)`: `pfds` may be a caller's stack array
    (`lib/select.c:320-322`); `lib/select.c:334-337` cleanup and `:352-356` growth free only when
    allocated (B).
  - `lib/vtls/vtls_config.h:66` `BIT(deep_copy); /* members are deep copies, eg. owned here */`;
    `lib/vtls/vtls_config.c:114-118` cleanup frees only `if(sslc->deep_copy)`;
    `lib/vtls/vtls_config.c:202-203` the clone asserts `!dest->deep_copy` and sets it;
    `lib/vtls/vtls_config.c:269-271` "For connection matching, we borrow string references" (E).
- **Check:** Structs whose pointers are sometimes borrowed carry an explicit ownership flag that
  every free path tests and every assignment updates. Violation: a free that depends on which
  code path filled the struct, with no marker.
- **Applies when:** A struct is filled sometimes by reference and sometimes by copy.
- **Don't apply when:** You can afford to always copy, or the language tracks borrowing.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MEM-010: When resizing parallel containers together, grow the ones that tolerate being too large before the one that must not be too small, so a failure part-way leaves a consistent state.

- **Rationale:** If a later allocation fails nothing needs rolling back: an oversized bitset
  still works with the old table, but a table larger than its bitsets would not.
- **Evidence:**
  - `lib/multi.c:433-444` "Grow the bitsets first. Should one fail, we do not need to downsize
    the already resized ones", then four bitset resizes before the table resize.
  - `lib/conncache.c:620-626` "Grow bitset first, so table resize failure does not leave a too
    short bitset".
- **Check:** Where several containers are sized together, check the order of the resize calls and
  that every intermediate state is valid.
- **Applies when:** Several separately allocated containers indexed by the same ids.
- **Don't apply when:** The containers are one allocation, or out-of-memory aborts the process.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

## TYP: Types and data layout

### CURL-TYP-001: Never typedef a struct; refer to structs as `struct name`, and keep typedefs for enums, function types and opaque public handles.

- **Rationale:** Writing `struct x` at every use shows the reader the value is an aggregate, keeps
  forward declarations trivial, and avoids giving one type two names. The rule is written down and
  checked by machine.
- **Evidence:**
  - `docs/internals/CODE_STYLE.md:314-335`: "No typedefed structs" section, with an OK and a not-OK example.
  - `scripts/checksrc.pl:1170-1175`: the `TYPEDEFSTRUCT` warning fires on any `typedef struct ... {` line (name declared at `:207`).
  - `lib/api.h:75-76`: `} Curl_eapi_fn;`, a typedef'd enum, which is allowed (area A).
  - `lib/url.h:51`: `typedef void Curl_meta_dtor(...)`, a function type (area A).
  - `lib/cfilters.h:39-92`: the filter callback slots are typedef'd function types (`Curl_cft_destroy_this`, `Curl_cft_connect`, ...) (area C).
  - `lib/sendf.h:105`, `lib/sendf.h:211`: typedef'd enums in the transfer layer (area B).
  - `lib/hash.h:28-33`, `lib/llist.h:28`: typedef'd destructor function pointers and an enum (area F).
  - Search: 7 `typedef struct ... {` definitions in `lib/` and `include/`, and every one has a one-line `/* !checksrc! disable TYPEDEFSTRUCT 1 */` before it and mirrors an OS or SDK type, e.g. `lib/curl_setup.h:1592-1593` (`sockaddr_un` fallback) and `lib/cf-socket.c:981-982` (a Windows struct). The other 5 are Windows-only (`curl_sspi.h`, `schannel*.c/h`).
- **Check:** Run checksrc (TYPEDEFSTRUCT), or grep `typedef struct .*{`. A violation is a typedef with
  a struct body for a project-defined struct, or one that recreates a platform type without its
  counted suppression. Not covered by the check, and allowed: `typedef struct x name;` aliases that
  name third-party contexts (`lib/md5.c:106`) and the public API's typedefs (`CURLU`, `CURLMsg`,
  `curl_version_info_data` in `include/curl/`).
- **Applies when:** C code where it helps readers to tell a value from an aggregate at the point of use, and a checker can enforce the rule.
- **Don't apply when:** C++ (where `struct` is redundant), or when an external API's style needs typedef'd handle names.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### CURL-TYP-002: Declare boolean struct members as `BIT(name)` one-bit fields and read them with a `(bool)` cast; give compact numeric members exact-width types and store into them only after a range check.

- **Rationale:** Handles, connections, filters and streams exist in large numbers and carry many
  flags. The macro packs the flags into bits and gives them all one unsigned type, so there are no
  signed one-bit surprises. The cast makes the bitfield-to-`bool` conversion explicit for compilers
  that warn about it. Narrow integer fields keep the hot structs small, and that is safe only
  because the value is bounded before the store.
- **Evidence:**
  - `lib/curl_setup.h:983-985`: `typedef unsigned int curl_bit; #define BIT(x) curl_bit x:1`.
  - `lib/urldata.h:592-595`: `BIT(really_alive); BIT(this_is_a_follow); ...` in per-handle state (area A).
  - `lib/multihandle.h:183-198`: a run of commented `BIT()` flags in the multi handle (area B); `lib/sendf.c:162-167`, three `BIT()` flags in a client-writer context.
  - `lib/cfilters.h:244-245`, `lib/cfilters.h:256-257`: `BIT(connected)`, `BIT(shutdown)`, `BIT(primary)`, `BIT(ipv6)` (area C).
  - `lib/http2.c:142-150`: eight per-stream flags, each commented (area D).
  - `lib/vtls/vtls_int.h:132-135`: TLS filter flags (area E). `lib/vtls/openssl.h:103-105` states the exception: "This is a bool and not a bitfield because it is passed by address."
  - `lib/urlapi-int.h:41-44`, `lib/thrdpool.c:48-49`: URL and thread-pool flags (area F).
  - Casts on read: `lib/sendf.h:195` `((bool)(d)->req.writer.paused)`, `lib/connect.c:361` `(bool)cf->connected`, `lib/http2.c:1050` `(bool)stream->closed`, `lib/vtls/openssl.c:5127` `(bool)connssl->input_pending`.
  - Narrow fields: `lib/urldata.h:951-953` `uint16_t expect_100_timeout; use_port; low_speed_time;`, stored at `lib/setopt.c:789-791` only after `value_range(&arg, 0, 0, USHRT_MAX)`; `lib/urlapi-int.h:40` `uint16_t portnum`.
  - Search: 448 `BIT(` member declarations in 72 files.
- **Check:** A boolean member in an internal struct is `BIT()`, not `bool` or `int`. A plain
  `bool` needs a stated reason, such as its address being taken. Reading a `BIT` field into a `bool`
  parameter or return value uses `(bool)`. A store into a `uint8_t`/`uint16_t` member follows a
  range check that fits it. Violations: a run of `bool` flags in a per-stream struct, or a
  truncating cast into a narrow field with no prior bound.
- **Applies when:** Structs with many flags that exist in large numbers, or memory-sensitive embedding.
- **Don't apply when:** The flag's address is taken, or several threads write neighbouring flags without a lock (bitfields share a word).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-TYP-003: End an enum that indexes tables or bounds a range with a `_LAST` sentinel that is not a real value, and use it to size the tables and range-check input.

- **Rationale:** Adding an enumerator then resizes every table and moves every validator
  automatically. A single `>= X_LAST` test rejects any out-of-range value that arrives as a cast
  `long`.
- **Evidence:**
  - `lib/urldata.h:464-472`: `EXPIRE_LAST /* not an actual timer, used as a marker only */` sizes `offset_us[EXPIRE_LAST]` and `next[EXPIRE_LAST]` (area A).
  - `lib/api.h:75`, `lib/api.c:48`: `CURL_EAPI_FN_LAST` sizes `eapi_fn_props[CURL_EAPI_FN_LAST]`. `lib/url.c:165`: `for(j = (enum dupblob)0; j < BLOB_LAST; j++)`.
  - `lib/setopt.c:915`, `lib/setopt.c:1098`, `lib/setopt.c:1190`: `(arg < X_NONE) || (arg >= X_LAST)` rejects option values.
  - `lib/multihandle.h:64`: `MSTATE_LAST /* not a true state, never use this */`. `lib/multi.c:143` sizes `state_enter[MSTATE_LAST]`. `lib/multi.c:3743` range-checks `eid >= EXPIRE_LAST` (area B).
  - `lib/multi_ntfy.c:32-34`: `#if CURLMNOTIFY_LAST > 31 #error`. `lib/multi_ntfy.c:147`, `:155`: `type >= CURLMNOTIFY_LAST` rejected.
  - `lib/vtls/vtls.c:168`: `conn_config->version >= CURL_SSLVERSION_LAST` rejected (area E).
  - `lib/vdns/doh.h:84-85`: "AFTER all slot definitions, establish how many we have" `DOH_SLOT_COUNT`, which sizes `probe_mid[DOH_SLOT_COUNT]` (`:107`) and bounds the lookup at `lib/vdns/doh.c:1062-1067` (area C; this one is spelled `_COUNT`).
- **Check:** An array indexed by an enum has its size given by the sentinel, not by a literal, and a
  validator compares against the sentinel, not against the last real enumerator. Violations:
  `table[7]` sized by hand, or a hand-written maximum in a range check.
- **Applies when:** Enums that index tables, are iterated, or arrive from untyped input.
- **Don't apply when:** Bitmask enums. Also public enums where a sentinel would become ABI (curl accepts that for some, such as `CURLUSESSL_LAST`).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-TYP-004: Split per-handle state by who sets it and how long it lives (`data->set` for user options, `data->state` for library-computed state, `data->info` for per-transfer statistics), give each one reset function, and take option defaults from one initializer used at both creation and reset.

- **Rationale:** `curl_easy_duphandle` can copy `set` wholesale, `curl_easy_reset` can wipe it and
  apply the defaults again, and per-perform counters can be zeroed without touching options. Mixing
  the categories breaks those operations. One initializer guarantees that a new handle and a reset
  handle are the same.
- **Evidence:**
  - `lib/urldata.h:636-643`: "This 'UserDefined' struct must only contain data that is set once ... Values that are generated or calculated internally ... MUST be defined within the 'struct UrlState' instead."
  - `lib/urldata.h:345-348`: "All variables in this struct must be initialized/reset in Curl_initinfo()." `lib/getinfo.c:35-42`: `Curl_initinfo` is called from reset, duphandle and the start of a perform.
  - `lib/urldata.h:836-838`: allocated user data is grouped in `set.a`, with the comment "On curl_easy_duphandle() these must be duplicated as well". `lib/easy.c:943-945` copies `set` and then clears `set.a` before deep-copying it.
  - `lib/url.c:335-339`: `Curl_init_userdefined` "may be safely called on a new or existing Curl_easy". It is called from `Curl_open` (`lib/url.c:510`) and from `curl_easy_reset` after `Curl_freeset` and `memset` (`lib/easy.c:1198-1200`).
- **Check:** A field written by `curl_easy_setopt` lives under `set`, with owned allocations in
  `set.a`. A field the library writes during a transfer lives under `state`. A counter reported by
  getinfo lives under `info` and is reset in `Curl_initinfo`. A default appears only in
  `Curl_init_userdefined`. Violations: setopt writing to `state`, the transfer engine changing
  `set`, or a default assigned in `Curl_open` but not on reset.
- **Applies when:** A handle that can be duplicated, reset and reused across operations.
- **Don't apply when:** Short-lived single-use objects.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TYP-005: Keep long-lived references to transfers and asynchronous owners as ids (`mid`, `resolv_id`) looked up again on every use, with a second id to detect reuse; hand work to threads as self-contained copies tagged with those ids.

- **Rationale:** A transfer can be removed or freed while a stream, a socket entry, a queued
  notification or a resolver thread still refers to it. Looking it up by id turns a would-be
  use-after-free into a "no such transfer" branch. Sets of ids can also be iterated while callbacks
  add or remove transfers.
- **Evidence:**
  - `docs/internals/MID.md:14-17`: references to other easy handles "*should* keep their `mid`s instead of a pointer (not all code has been converted as of now)". `:21-28` give the reserved values 0 (admin handle) and the invalid maximum. The doc says `unsigned int`/`UINT_MAX`, while the code uses `uint32_t`/`UINT32_MAX`.
  - `lib/multi.c:4266-4276`: `Curl_multi_get_easy` resolves a `mid`, checks `GOOD_EASY_HANDLE` and drops a stale entry (area B). `lib/multi_ev.c:45`: a socket's transfers are a bitset of mids. `lib/multi_ntfy.c:114-115` and `:189-191`: queued notifications hold a `mid`, and removing a transfer marks its entries `UINT32_MAX`.
  - `lib/http2.c:129`, `lib/http2.c:137`: an HTTP/2 stream stores `xfer_id` and `mid`, not a `Curl_easy *`. `lib/http2.c:289-309`: `cf_h2_get_stream_xfer` resolves `mid` and also requires `data->id == stream->xfer_id`, which detects a recycled `mid` (area D).
  - `lib/vdns/asyn-thrdd.c:149-159`: a resolve work item copies hostname, port and query type and records `item->mid` and `item->resolv_id`. `lib/vdns/asyn-thrdd.c:577-597`: on return the owner is looked up by both ids, and an unmatched item is freed. `lib/vdns/asyn-thrdd.c:283-302`: queued items for a destroyed resolve are removed by id. `lib/vdns/hostip.c:392-401`: resolve ids wrap past `UINT32_MAX`, and 0 is never used (area C).
- **Check:** A new long-lived member that points to a transfer with an independent lifetime is a
  violation. It should be a `uint32_t mid`, resolved with `Curl_multi_get_easy`, plus a second id
  where reuse matters. Data handed to another thread holds no pointers into handle-owned memory,
  and the return path checks the owner by id. MID.md admits that older code has not all been
  converted.
- **Applies when:** Objects are created and destroyed while others refer to them: multiplexed streams, event callbacks, background workers whose requester can disappear.
- **Don't apply when:** Lifetimes are strictly nested, or the requester always outlives and joins the worker.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-TYP-006: Ask a layer about its type and capabilities through its table (compare `cf->cft` with the type's address, test flag bits such as `CF_TYPE_IP_CONNECT` or `PROTOPT_SSL`, query the TLS backend's capability mask through one function), never with `#ifdef`s or name strings at call sites.

- **Rationale:** `cf->ctx` is an untyped `void *`, so comparing the type pointer is the only safe
  way to know which concrete struct it is. Flag bits answer questions such as "is this end-to-end
  encrypted?" without knowing the set of filters or protocols. A run-time capability mask also works
  when the backend is chosen at start-up.
- **Evidence:**
  - `lib/cf-socket.c:2671-2677`: `cf_is_socket` compares `cf->cft` against the four socket types before `ctx` is read. `lib/vdns/cf-dns.c:602-603`, `:661-662`: `cf->cft == &Curl_cft_dns` before the cast. `lib/cfilters.c:938-939`: `Curl_conn_get_first_cf` matches by `cft` (area C).
  - `lib/cfilters.h:192-218`: the `CF_TYPE_*` bits, each documented. `lib/cfilters.c:569-580`: `cf_is_ssl` walks the chain and stops at the first `CF_TYPE_IP_CONNECT`, so TLS to a proxy does not count as end-to-end.
  - `lib/http2.c:2938`: `DEBUGASSERT(cf->cft == &Curl_cft_nghttp2)` before `ctx` is used (area D).
  - `lib/vtls/vtls.c:1564`: `Curl_ssl_cf_is_proxy` tests `CF_TYPE_SSL` and `CF_TYPE_PROXY` flags. `lib/vtls/vtls.c:1768`: matches `cft == &Curl_cft_ssl`. `lib/vtls/vtls.h:36-50`: `SSLSUPP_*` capability bits. `lib/vtls/vtls.c:1453-1456`: `Curl_ssl_supports` returns `Curl_ssl->supports & ssl_option`. `lib/vtls/openssl.c:5571-5591`: OpenSSL's mask, with the `#ifdef`s confined to building it (area E).
  - `lib/setopt.c:661`, `lib/setopt.c:1767`: options check `Curl_ssl_supports(data, SSLSUPP_...)`. `lib/url.c:745`, `lib/url.c:1165`: protocol traits are read from `scheme->flags & PROTOPT_*` (area A).
- **Check:** Every cast of `cf->ctx` to a concrete struct is inside that type's own callbacks or
  follows a `cft == &Curl_cft_x` check. Generic code asks capability questions through flags or
  `Curl_ssl_supports`. Violations: casting another filter's `ctx` without the check, testing a
  filter by its `name` string, or `#ifdef USE_OPENSSL` in generic code to decide a feature.
- **Applies when:** Heterogeneous implementations behind a common header that carries a type pointer, especially when some are chosen at run time.
- **Don't apply when:** The language has checked downcasts or sum types, or only one implementation can ever exist.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-TYP-007: Keep per-implementation private state behind a `void *backend` that the generic layer allocates from a size the implementation declares in its table.

- **Rationale:** The generic TLS filter owns the allocation and lifetime of each backend's state
  without knowing its type. Each backend just casts the pointer.
- **Evidence:**
  - `lib/vtls/vtls_int.h:117`: `void *backend; /* vtls backend specific props */`.
  - `lib/vtls/vtls_int.h:147`: `size_t sizeof_ssl_backend_data;` in `struct Curl_ssl`.
  - `lib/vtls/vtls.c:201`: `ctx->backend = curlx_calloc(1, ctx->ssl_impl->sizeof_ssl_backend_data);`.
  - `lib/vtls/openssl.c:5593`: `sizeof(struct ossl_ctx),` in the OpenSSL table. Other backends do the same: `lib/vtls/gtls.c:2279`, `lib/vtls/wolfssl.c:2218`.
  - `lib/vtls/openssl.c:2027`: `struct ossl_ctx *octx = (struct ossl_ctx *)connssl->backend;` (14 such casts in openssl.c).
- **Check:** The generic context embeds no implementation types, and an implementation never
  allocates its own top-level private block.
- **Applies when:** C plugin designs without inheritance, where the generic layer controls lifetime.
- **Don't apply when:** Languages with subclassing or generics.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

## MAC: Macros and preprocessor

### CURL-MAC-001: When a feature is compiled out, keep each of its functions as a same-name, same-arity stub (macro or function) that yields a neutral value or `CURLE_NOT_BUILT_IN` (or the domain's `*_NOT_BUILT_IN`), so call sites need no `#ifdef`.

- **Rationale:** Callers read the same in every build configuration, conditional compilation stays
  in the header that owns the feature, and reduced builds still compile every call site. Returning
  NOT_BUILT_IN for an entry point lets a caller tell "this build lacks the feature" from "bad
  argument".
- **Evidence:**
  - `docs/internals/CODE_STYLE.md:296-311`: "We also encourage use of macros/functions that possibly are empty or defined to constants when libcurl is built without that feature", with the `#define magic(x) 1` example. `docs/CODE_REVIEW.md:92`: keep `#ifdef`s "as little of a 'maze' as possible".
  - `lib/url.c:807`, `lib/url.c:864-865`: `#define url_match_proxy_use(c, m) ((void)(c), (void)(m), TRUE)`. `lib/url.h:84-95`: `Curl_data_priority_clear_state(x)` empty, `Curl_data_priority_add_child(x, y, z) CURLE_NOT_BUILT_IN`. `lib/easy.c:713-715`: `#define easy_events(x) CURLE_NOT_BUILT_IN`. `lib/setopt.c:1912`: `setopt_ech(x, y) CURLE_NOT_BUILT_IN`. `lib/curl_share.c:193-194`: `CURLSHE_NOT_BUILT_IN` (area A).
  - `lib/vdns/hostip.h:168-180`: without an async resolver, the resolver API maps to `Curl_nop_stmt`, `CURLE_NOT_BUILT_IN`, `TRUE`, `NULL`, `CURLE_OK`. `lib/vdns/asyn.h:199-206`: the same for the async backend (area C).
  - `lib/headers.h:58-62`: `Curl_headers_init(x) CURLE_OK`, and `Curl_headers_push` swallows its arguments with `(void)` casts. `lib/http2.h:66-70`: no-nghttp2 stubs. `lib/headers.c:486-499`: the public `curl_easy_header` returns `CURLHE_NOT_BUILT_IN` with every parameter cast to `(void)`. `lib/content_encoding.c:951-957`: a stub function returning `CURLE_NOT_BUILT_IN` (area D).
  - `lib/vtls/vtls.h:226-241`: "When SSL support is not present, define away these function calls"; `Curl_ssl_random(x, y, z)` is `((void)(x), CURLE_NOT_BUILT_IN)` (area E).
  - `lib/curl_trc.h:228-231`: with verbose strings disabled, `infof(data, ...)` becomes `do { (void)(data); } while(0)`. `lib/curl_trc.h:361-365`: `Curl_trc_is_verbose(d) FALSE`, `CURL_MSTATE_NAME(x) ((void)(x), "-")`. `lib/curl_trc.c:720-816`: stub definitions of every trace function. `lib/urlapi.c:1605-1607`: without IDN, `host_decode`/`host_encode` yield `CURLUE_LACKS_IDN` (area F).
  - `tests/libtest/first.c:149`: `#define memory_tracking_init() Curl_nop_stmt` when memdebug is off (area G).
  - Search: `NOT_BUILT_IN` appears 36 times in `lib/setopt.c`.
- **Check:** The `#ifdef` sits around a feature's definitions, with an `#else` stub of the same name
  and arity, not around its call sites. A stub function casts every parameter to `(void)`. A stub
  macro yields its value directly or after `(void)`-casting the arguments (both forms are common,
  e.g. `lib/vdns/hostip.h:76` `Curl_probeipv6(x) CURLE_OK`). Violations: the same `#ifdef USE_X`
  repeated around each call, or a disabled option vanishing so that it reports UNKNOWN_OPTION
  instead of NOT_BUILT_IN.
- **Applies when:** Build-time optional features with more than one or two call sites.
- **Don't apply when:** The disabled path needs different control flow at the caller, or the feature's absence ought to fail the build. A single call site may be clearer with one `#ifdef`.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-MAC-002: State build-time invariants so they fail compilation: a negative-size array typedef for size and range facts, `#error` for impossible or contradictory configuration.

- **Rationale:** Facts such as "this enum fits in a uint8_t" or "these two backends exclude each
  other" are then checked by every build, not left to a runtime assertion that may never run.
  (The code compiles as C89, without `_Static_assert`.)
- **Evidence:**
  - `lib/api.c:32-37`: three typedefs such as `typedef char mapi_fn_ids_fit_uint8[(CURL_MAPI_FN_LAST <= CURL_CBAPI_FN_START) ? 1 : -1];` (area A).
  - `lib/curl_setup.h:539-540`: `#error "too small curl_off_t"`. `lib/curl_setup.h:1002-1003`: `#error "Debug-enabled builds cannot be combined with NDEBUG"`. `lib/url.c:127-128`: `# error READBUFFER_SIZE is too small`.
  - `lib/hash.c:47-49`: "Curl_hash stores its type in a uint8_t", followed by `typedef char hash_types_fit_uint8[...? 1 : -1];` (area F).
  - `lib/multi_ntfy.c:32-34`: `#error "notification types must fit below the curl_multi_ntfy high flag bit"` (area B).
  - `lib/vdns/asyn.h:46-48`: `#error cannot have both USE_RESOLV_ARES and USE_RESOLV_THREADED defined` (area C).
  - `lib/vtls/vtls.c:671-672`: `#error "Missing struct Curl_ssl for selected SSL backend"` (area E).
- **Check:** Where code packs a value into a fixed-width field, or depends on a combination of
  configuration macros, look for a compile-time guard next to it. Violation: a runtime
  `DEBUGASSERT` for a fact that the preprocessor or the type system could decide.
- **Applies when:** C code with fixed-width packing or coupled configuration switches, especially C89-compatible code.
- **Don't apply when:** C11 or later, where `_Static_assert` reads better (the idea stays, the spelling changes).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### CURL-MAC-003: Wrap every multi-statement macro in `do { ... } while(0)` and parenthesise every use of a macro argument.

- **Rationale:** The macro then behaves as a single statement in an `if`/`else` without braces, and
  arguments bind correctly whatever expression is passed in.
- **Evidence:**
  - `lib/multi_ntfy.h:51-55`: `CURLM_NTFY(d, t)` as `do { if((d) && (d)->multi && ...) ... } while(0)` (area B). `lib/conncache.c:42-61`: `CPOOL_LOCK`/`CPOOL_UNLOCK`, the same shape with `(c)`/`(d)`. `lib/select.h:80-86`: `VERIFY_SOCK(x)`. `lib/request.h:39-50`: single-expression macros, still with `(d)` parenthesised.
  - `lib/curl_trc.h:147-151` and the following trace macros: `infof` and `CURL_TRC_*` are `do { if(...) ...; } while(0)` (area F).
  - `lib/vdns/doh.c:226-233`: `ERROR_CHECK_SETOPT(x, y)` as `do { ... goto error; } while(0)` (area C).
  - `lib/curl_setup.h:1205-1207`: `#define Curl_nop_stmt do {} while(0)`, the project's empty statement.
  - Search: `while(0)` appears in 20 files in `lib/`.
- **Check:** A macro body that holds more than one statement, or an `if` without `else`, is inside
  `do { } while(0)`. Every argument use is in parentheses. An empty statement macro may be written
  either empty (`#define f(x)`, 33 such definitions in `lib/`, e.g. `lib/url.h:87`,
  `lib/vtls/openssl.c:1846`) or as `Curl_nop_stmt` (34 uses in 21 files). Neither form is a
  violation.
- **Applies when:** Writing C function-like macros.
- **Don't apply when:** An inline function would do. Prefer it when you need neither `__LINE__`, token pasting nor type genericity.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### CURL-MAC-004: Turn third-party version and vendor checks into named `HAVE_*` macros defined once at the top of the adapter, each commented with which vendor and version provides it.

- **Rationale:** Function bodies test a capability (`HAVE_SSL_CTX_SET_CIPHERSUITES`), not version
  arithmetic across OpenSSL, LibreSSL, BoringSSL and AWS-LC, and the comment records why the macro
  is set.
- **Evidence:**
  - `lib/vtls/openssl.c:130-140`: "Whether SSL_CTX_set_ciphersuites is available. BoringSSL: no / LibreSSL: supported since 3.4.1 ... / OpenSSL: supported since 1.1.1".
  - `lib/vtls/openssl.c:142-149`: the same for `HAVE_SSL_CTX_SET1_SIGALGS`.
  - `lib/vtls/openssl.h:39-67`: `HAVE_OPENSSL3`, `HAVE_BORINGSSL_LIKE`, `HAVE_KEYLOG_UPSTREAM`, `HAVE_KEYLOG_CALLBACK` (with vendor comment), `HAVE_OPENSSL_EARLYDATA`.
  - `lib/vtls/openssl.c:3898`, `lib/vtls/openssl.c:5576`: code tests the derived names.
  - Search: `OPENSSL_VERSION_NUMBER` appears 3 times in openssl.c (`:89` comment, `:173`, `:4042`), so the leftover inline version tests are few but not zero.
- **Check:** Version-number comparisons appear only where feature macros are derived, at the top of
  the adapter or in its header. A violation is a new `#if OPENSSL_VERSION_NUMBER >= ...` inside a
  function body.
- **Applies when:** Supporting several versions or forks of one dependency.
- **Don't apply when:** Only one dependency version is supported.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### CURL-MAC-005: Write single-bit flag constants as `(1 << n)` defines sharing a project prefix, and document each bit where the flags are declared.

- **Rationale:** Writing the bit position shows the bit directly, so gaps and collisions are easy to
  spot, and the shared prefix ties every flag to the field it belongs in.
- **Evidence:**
  - `lib/vtls/vtls.h:36-50`: `SSLSUPP_CA_PATH (1 << 0)` to `SSLSUPP_ISSUERCERT_BLOB (1 << 14)`, mostly with trailing comments. `lib/vtls/vtls_int.h:105-107`: `CURL_SSL_IO_NEED_*` (area E).
  - `lib/cfilters.h:192-218`: `CF_TYPE_*` `(1 << 0)` to `(1 << 8)`, documented in a block comment above (area C).
  - `lib/sendf.h:43-50`: `CLIENTWRITE_*` with a comment per bit. `lib/protocol.h:214-246`: `PROTOPT_*`. `lib/request.h:35-36`: `REQ_IO_*` (area B).
  - `lib/bufq.h:111-115`: `BUFQ_OPT_*` with a doc comment per bit. `lib/curl_trc.c:541-544`: `TRC_CT_*` (area F).
  - `include/curl/urlapi.h:85-101`: the public `CURLU_*` flags in the same form (area A).
  - Search: 75 `#define X (1 << n)` lines in `lib/` across 14 files. One exception seen: `lib/conncache.c:471-472` `CPOOL_LIMIT_DEST 1`/`CPOOL_LIMIT_TOTAL 2`.
- **Check:** Bitmask constants are written as shifts, not bare decimal or hex, and share a prefix.
  A shared header comments each bit, inline or in a block above (file-local sets such as
  `TRC_CT_*` go without). Violation: `#define FOO_X 0x40` among shift-defined siblings, or an
  undocumented bit in a header.
- **Applies when:** Bitmask flags in C-family code.
- **Don't apply when:** The language has flag enums or bitset types.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

## PRT: Portability and configuration

### CURL-PRT-001: Write conditional code against feature macros (`HAVE_*`, `USE_*`, `CURL_DISABLE_*`), not OS or compiler names; derive dependent disables in one place in curl_setup.h; choose an implementation from a preference-ordered chain of feature tests that ends in `#error`, behind one internal signature per service.

- **Rationale:** Feature tests keep working on new platforms and in reduced builds. One cascade,
  such as `CURL_DISABLE_HTTP` turning off cookies, HSTS and alt-svc, keeps feature combinations
  consistent. A chain that ends in `#error` turns "nothing matched" into a build failure instead of
  a silent miscompile, and one signature per service keeps backend choice out of the callers.
- **Evidence:**
  - `docs/internals/CODE_STYLE.md:291-294`: "Use **#ifdef HAVE_FEATURE** to do conditional code. We avoid checking for particular operating systems or hardware in the #ifdef lines."
  - `lib/curl_setup.h:229-269`: `#ifdef CURL_DISABLE_HTTP` turns on `CURL_DISABLE_ALTSVC`, `_COOKIES`, `_HSTS`, `_WEBSOCKETS` and more (area A). `lib/setopt.c:2546-2560`: setopt dispatch entries are gated by `USE_SSL`, `CURL_DISABLE_PROXY`, `CURL_DISABLE_FTP`.
  - `lib/curlx/nonblock.c:48-90`: `HAVE_FCNTL_O_NONBLOCK`, then `HAVE_IOCTLSOCKET_CAMEL_FIONBIO`, `HAVE_IOCTL_FIONBIO`, ..., ending in `#error "no non-blocking method was found/used/set"` (area F). `lib/curlx/strerr.c:26-31`: `#error` if the `strerror_r` flavour is ambiguous.
  - `lib/socketpair.c:277-288`: `Curl_wakeup_init` picks eventfd, pipe, socketpair or a TCP loopback pair by feature macro (area C). `lib/vdns/hostip.h:183-194`: one `Curl_sync_getaddrinfo` prototype, defined in `lib/vdns/hostip4.c:70` and `lib/vdns/hostip6.c:65` under exclusive guards. `lib/vdns/hostip.c:88-123`: "hostip.c explained" maps `CURLRES_*`/`USE_RESOLV_*` to files. `lib/vdns/asyn.h:50-55`: "All asynch resolvers need to provide these functions."
  - `lib/vtls/vtls.c:666-672`: the backend selection chain ends in `#error "Missing struct Curl_ssl for selected SSL backend"` (area E).
  - Search: 92 of 1967 `#if`/`#elif` lines in `lib/*.c`, `lib/vtls/openssl.c`, `lib/vdns/*.c` and `lib/curlx/*.c` name an OS or compiler (`_WIN32`, `__linux__`, `__APPLE__`, `__GNUC__`, `__clang__`, `_MSC_VER`).
- **Check:** grep core `.c` files for `#if.*(__linux__|__APPLE__|_WIN32|__GNUC__|__clang__)`. The
  few that remain in core files are either compiler-warning pragmas (`lib/http.c:4543`,
  `lib/sendf.c:943`) or socket options that exist only on one OS (`lib/cf-socket.c:2151`
  `__linux__`). A new OS test for something configure could probe, a chain of implementations
  ending in an empty `#else`, or a dependent disable set outside curl_setup.h is a violation.
- **Applies when:** Portable code built on many systems or in reduced configurations, with a configure step that can probe for features.
- **Don't apply when:** Code that is truly platform-specific, such as a Windows-only backend file or a compiler pragma.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-PRT-002: Reach the C library and system calls only through project wrappers (`curlx_*`, `curl_msnprintf`, `CURL_SOCKET`, `sclose`, `sread`/`swrite`, `SOCKERRNO`, `SOCKE*`); the source checker bans the originals, and a wrapper that must call an original does so under a one-line suppression.

- **Rationale:** Thread safety, return conventions, socket error codes and range checking differ
  across libcs and socket APIs, and the wrappers also carry memory tracking and fault injection in
  debug builds. A name-based ban catches every bypass mechanically, and line-scoped suppressions
  show exactly where the exceptions are.
- **Evidence:**
  - `scripts/checksrc.pl:50-144`: `%banfunc` with 93 names, including `malloc` (`:103`), `free` (`:85`), `atoi` (`:74`), `strtol` (`:130`), `socket` (`:117`), `getaddrinfo` (`:89`), `gmtime` (`:91`), `strerror` (`:125`), `snprintf` (`:116`). `scripts/checksrc.pl:1004-1016`: the BANNEDFUNC scan, which exempts member calls (`->`, `.`). `scripts/checksrc.pl:1189-1193`: ERRNOVAR flags bare `EINTR`, `EWOULDBLOCK`, ... with "use SOCK$2". `scripts/checksrc.pl:453-458`: UNUSEDIGNORE warns about a suppression that suppresses nothing (area G).
  - `docs/internals/CODE_STYLE.md:337-341`: "Banned functions ... The `checksrc` script finds and yells about them".
  - `lib/memdebug.c:398-399`: the one real `socket()` call, inside the debug wrapper, under `/* !checksrc! disable BANNEDFUNC 1 */` (area G).
  - `lib/curl_addrinfo.c:109-110`: "There should be no single call to system's getaddrinfo() in the whole library". `:127` routes it through `CURL_GETADDRINFO`, and `:559-560` frees under a suppression. `lib/cf-socket.c:498` `CURL_SOCKET`, `:591` `sclose`, `:1870` `swrite`, `:1926` `sread`, `:1873-1874` `SOCKERRNO`/`SOCK_EAGAIN` (area C).
  - `lib/curlx/timeval.c:253-256`: "Do not use the gmtime_s(), gmtime_r() or gmtime() functions anywhere else but here". `:268-270`: the fallback `gmtime` under a suppression. `lib/curlx/strerr.c:301-302`, `lib/mprintf.c:818-819`: the same for `strerror` and `snprintf` (area F).
  - `lib/vtls/vtls_scache.c:97-98`: `free(abspath); /* allocated by libc, free without memdebug */` under a suppression. `lib/vtls/openssl.c:213`: `curl_msnprintf` (area E).
  - `lib/select.c:230`: `SOCKERRNO == SOCKEINTR` (area B). `lib/http.c:1861`: `curl_msnprintf` (area D).
  - Search: 42 `!checksrc! disable` comments in `lib/`, of which 20 are BANNEDFUNC (all inside wrapper implementations or freeing third-party allocations) and 14 are ERRNOVAR (non-socket `errno` uses, e.g. `lib/idn.c:66`). 208 uses of `SOCKE[A-Z]+` names.
- **Check:** Machine-checked by `scripts/checksrc.pl`. By hand: every direct call to a banned name
  is inside the wrapper that replaces it, or frees memory a foreign allocator returned, and carries
  a one-line suppression. A comment names the allocator where it is not obvious. A suppression that
  covers a whole file, or a bare `errno`/`EINTR` in socket code, is a violation.
- **Applies when:** The project has wrappers (allocator hooks, portable printf, socket shims) and runs a checker on every build.
- **Don't apply when:** The code uses libc directly by design on one known platform. A ban list with no wrappers to point to only produces noise.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-PRT-003: Make every `CURL_DISABLE_<X>` settable from both build systems, used by the code and listed in one document, and keep a test that checks all four agree.

- **Rationale:** With two build systems (autotools and CMake) and dozens of switches, they will drift
  apart unless something checks them. One test cross-references configure, CMake, the CMake config
  template, the sources and the document.
- **Evidence:**
  - `docs/CURL-DISABLE.md:7-13`: "Code defines to disable features and protocols", one `## CURL_DISABLE_X` heading per switch.
  - `configure.ac:4640-4644`: `--disable-cookies` defines `CURL_DISABLE_COOKIES`. `CMakeLists.txt:440`: `option(CURL_DISABLE_COOKIES ...)` (area G).
  - `tests/test1165.pl:151-160`: each configure symbol must be used in code and documented. `:162-172`: the same for CMake symbols. `:174-180`: CMake symbols must reach `curl_config-cmake.h.in`. `:182-190`: every symbol used in code must be settable by both. `tests/data/test1165:12`: it runs as an ordinary test case (area G).
  - `scripts/randdisable:5-8`: builds with random subsets of `--disable-*` options (area G).
  - The switches are consumed across the library: `lib/curl_setup.h:229` (the HTTP cascade, area A), `lib/http.c:27` `#ifndef CURL_DISABLE_HTTP` (area D), `lib/vtls/vtls.c:79` `CURL_DISABLE_PROXY` (area E).
- **Check:** Collect every `CURL_DISABLE_*` from configure.ac, CMakeLists.txt, the sources and
  docs/CURL-DISABLE.md. A name missing from any of them is a violation, and test 1165 reports it.
  In another project, check that an automated test does this cross-check.
- **Applies when:** The project offers build-time feature removal, especially with more than one build system.
- **Don't apply when:** There are only a handful of options in a single build file.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-PRT-004: Enforce each dependency's minimum supported version with an `#error` at compile time, matching the floor listed in docs/DEPENDENCIES.md.

- **Rationale:** An unsupported library then fails the build with a clear message, instead of failing
  at run time or through missing symbols, and the code agrees with the published support floor.
- **Evidence:**
  - `docs/DEPENDENCIES.md:25-47`: "We aim to support these or later versions", for example c-ares 1.16.0, LibreSSL 3.4.1, nghttp2 1.15.0, OpenSSL 3.0.0, zlib 1.2.5.2.
  - `lib/vtls/openssl.c:90-91`: `LIBRESSL_VERSION_NUMBER < 0x3040100fL /* 2021-10-14 */` gives `#error "LibreSSL 3.4.1 or greater required"`. `:94-95`: `#error "OpenSSL 3.0.0 or greater required"` (area E).
  - `lib/http2.c:52-54`: `#error "nghttp2 1.15.0 or greater required"`. `lib/content_encoding.c:67-69`: `#error "zlib 1.2.5.2 or greater required"` (area D).
  - `lib/vdns/asyn-ares.c:63-65`: `#error "c-ares 1.16.0 or greater required"`. `:68-70`: a higher floor when HTTPSRR is used (area C).
- **Check:** Each external library the code includes has a preprocessor floor check near its
  include, with a message naming the version, and that version matches docs/DEPENDENCIES.md.
  Violation: code that silently assumes a newer API, or a floor raised in one place but not the
  other.
- **Applies when:** Code that supports a range of external library versions.
- **Don't apply when:** The build system already pins the dependency exactly.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## INV: Invariants and assertions

### CURL-INV-001: State assumptions only with `DEBUGASSERT` (compiled out of release builds; `assert` is banned); public `curl_*` entry points check their arguments and return an error, while internal functions state the same preconditions with `DEBUGASSERT`.

- **Rationale:** Debug and fuzz builds stop on a broken assumption while release builds pay
  nothing and never abort inside the application. One macro allows a custom handler and refuses
  to build debug with `NDEBUG`. Application code is untrusted and gets a clear error; internal
  callers are under the project's control.
- **Evidence:**
  - `lib/curl_setup.h:1002-1004` `#error` if `DEBUGBUILD` is combined with `NDEBUG`;
    `:1018-1028` `DEBUGASSERT` maps to `CURL_DEBUGASSERT`, `assert`, or `do {} while(0)`.
  - `scripts/checksrc.pl:68`, `:73` `abort` and `assert` are banned functions;
    `docs/CODE_REVIEW.md:68-72` "Conditions that should never be false can be verified with
    `DEBUGASSERT()` ... while not having an impact on final or release builds."
  - Public checks: `lib/api.c:197` the easy-API guard rejects a bad handle; `lib/easy.c:1354-1356`
    `curl_easy_recv` rejects NULL arguments (A); `lib/urlapi.c:1934-1937` `curl_url_get` returns
    `CURLUE_BAD_HANDLE`/`CURLUE_BAD_PARTPOINTER`; `lib/escape.c:165-166` `curl_easy_escape`
    rejects NULL or negative length (F).
  - Internal preconditions: `lib/cfilters.c:1048-1049` (C); `lib/http1.c:57` (D);
    `lib/vtls/openssl.c:4084` state-machine step (E); `lib/curlx/dynbuf.c:41-43` (F);
    `lib/memdebug.c:217` (G).
  - Search: 1202 `DEBUGASSERT(` in 134 files under `lib/`; no direct `assert(` call outside the
    macro definition.
- **Check:** Machine-checked (BANNEDFUNC on `assert`). By hand: assertions have no side effects;
  each exported function returns an error for NULL or out-of-range arguments; internal functions
  assert rather than silently tolerate bad arguments. Violation: an exported function that
  dereferences an unchecked argument, or a direct `assert`.
- **Applies when:** A library that must not abort its host process.
- **Don't apply when:** The program prefers to fail fast on a broken invariant in production.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-INV-002: Follow a `DEBUGASSERT` on something that "cannot happen" but would be unsafe in a release build with code that handles it safely (error return, skip or clamp); mark impossible branches with `DEBUGASSERT(0)` followed by such a return.

- **Rationale:** Debug builds stop at the bug; release builds, where the assertion is gone,
  degrade to an error instead of a crash or memory corruption.
- **Evidence:**
  - `lib/api.c:206-209` "something is fishy, better deny call": `DEBUGASSERT(0)`, error,
    `goto out`; `lib/url.c:2489-2492` "just make really sure" (A).
  - `lib/multi.c:2811-2815` `DEBUGASSERT(data->conn); if(!data->conn) { ... CURLM_INTERNAL_ERROR
    ... }`; `lib/select.c:547-549` invalid socket asserted, then refused (B).
  - `lib/cf-socket.c:372-374` assert `addrlen` fits, then `return CURLE_TOO_LARGE`;
    `lib/cfilters.c:209-212` `failf`, `DEBUGASSERT(0)`, `CURLE_FAILED_INIT` (C).
  - `lib/http1.c:276-278` `DEBUGASSERT(buf); if(!buf) return CURLE_BAD_FUNCTION_ARGUMENT;`;
    `lib/dynhds.c:145-147` (D).
  - `lib/vtls/vtls.c:876-878` `DEBUGASSERT(0); return CURLE_FAILED_INIT;`;
    `lib/vtls/openssl.c:5157-5159` a shorter retry length "is a bug in libcurl" (E).
  - `lib/curlx/strcopy.c:45-51` assert, then the same check with a terminating `else`;
    `lib/hash.c:125-127` (F).
  - Search: 117 `DEBUGASSERT(0|NULL|FALSE)` sites in 46 files; a sample of every ninth site
    showed each followed by a return, `continue` or error path.
- **Check:** Each `DEBUGASSERT(0)`, and each `DEBUGASSERT` on a pointer, length, bound or state
  that a release build could meet, is followed by code that copes with the condition. Plain
  preconditions on internal calling conventions (CURL-INV-001) need no pairing. Violation: an
  assertion followed by an unguarded dereference or copy.
- **Applies when:** Assertions are compiled out in release builds.
- **Don't apply when:** Assertions stay on in production and abort is acceptable.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-INV-003: Give public handles and long-lived structs a magic or `init` value set last in construction, checked on every use (`GOOD_*` macros, debug-only init fields, validators called through `DEBUGASSERT`), and cleared or changed first in destruction.

- **Rationale:** A stale, freed or uninitialised pointer is caught at the first use instead of
  corrupting memory later; debug builds fail hard on what valgrind alone would find.
- **Evidence:**
  - `lib/api.h:28-39` `CURLEASY_MAGIC_NUMBER` and `GOOD_EASY_HANDLE` with `DEBUGASSERT(!(x))` in
    debug ("early warning on things only discovered by valgrind"); `lib/api.h:41`
    `CURLMULTI_MAGIC_NUMBER`; `lib/curl_share.h:38-39` `GOOD_SHARE_HANDLE`; `lib/url.c:487` magic
    set after allocation succeeds; `lib/easy.c:1154` set at the end of duphandle;
    `lib/url.c:262` cleared at close; `lib/curl_share.c:40-43` cleared first "in case the
    application keeps pointer copies"; checked on entry at `lib/api.c:197` (A).
  - `lib/multi_ev.c:37-39`, `:52-54` debug-only `SH_ENTRY_MAGIC`, asserted at `:286`;
    `lib/multi.c:3708` `multi_timeouts_check` called as `DEBUGASSERT(multi_timeouts_check(data))`
    at `:3755` and `:3802` (B).
  - `lib/vtls/vtls_scache.c:62-64` `CURL_SCACHE_MAGIC` and `GOOD_SCACHE`; checked on lookup at
    `:393-397` (`failf`, `DEBUGASSERT(0)`, return NULL); cleared first at `:680-682` (E).
  - `lib/curlx/dynbuf.c:31-33` `DYNINIT 0xbee51da`, set at `:49`, asserted in every function
    (e.g. `:230`); `lib/llist.c:28-31` `LLISTINIT`, `NODEINIT`, `NODEREM`, and `lib/llist.c:168`
    "specific pattern on remove - not zero" (F).
- **Check:** Each opaque handle and long-lived container has a magic or init member, a check at
  every entry point (release-mode for public handles, debug-only for internal structs), the
  value set as the last step of construction and cleared or changed as the first step of
  destruction. Violation: an entry point that uses a handle without the check.
- **Applies when:** C code handing out pointers that applications or other modules may keep
  after free.
- **Don't apply when:** Memory-safe languages, or short-lived internal structs created and freed
  in one function.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-INV-004: Make parallel tables check themselves against their source of truth: per-row ids with index-matching asserts, debug sync functions for generated tables, size asserts against the enum's `_LAST` value, and enum switches without `default`.

- **Rationale:** Tables kept by hand or generated next to an enum drift silently. Each technique
  turns drift into a compiler warning or a debug assertion.
- **Evidence:**
  - `lib/api.c:48-54` each row of `eapi_fn_props` names the function id it describes;
    `lib/api.c:230` `DEBUGASSERT(fn_props->fn == fn);` (A).
  - `lib/easyoptions.c:385-393` debug-only `Curl_easyopts_check()` compares the generated table
    with `CURLOPT_LASTENTRY`; `lib/easygetopt.c:34` `DEBUGASSERT(!Curl_easyopts_check());` (A).
  - `lib/strerror.c:304-316` "By using a switch, gcc -Wall will complain about enum values which
    do not appear ... A table would not have the same benefit." (A).
  - `lib/hash.c:158` `DEBUGASSERT(CURL_ARRAYSIZE(hash_functions) == CURL_HASH_TYPE_LAST);` (F).
- **Check:** For each lookup table keyed by an enum, look for a per-row id plus an assertion, a
  size assertion, a generated-table sync check, or a switch without `default`. Violation: a
  hand-kept array indexed by an enum with nothing tying the two.
- **Applies when:** Tables or switches that must cover every value of an enum.
- **Don't apply when:** The table and enum are generated together from one source in the same
  build step.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### CURL-INV-005: Use debug assertions on argument content to enforce calling conventions, and start the values of an enum that replaced a boolean parameter at 2, so a stale `TRUE`/`FALSE` argument trips the assertion.

- **Rationale:** Cheap mechanical checks catch convention breaches (newlines in log text, using
  the formatter to copy a string, legacy boolean arguments) at the first debug run.
- **Evidence:**
  - `lib/curl_trc.c:174-179` failf messages "SHALL NOT include any LF or CR", asserted with
    `DEBUGASSERT(!strchr(fmt, '\n'))`; the same at `lib/curl_trc.c:274` in `Curl_infof`.
  - `lib/curlx/dynbuf.c:232` `DEBUGASSERT(strcmp(fmt, "%s")); /* use curlx_dyn_add instead */`.
  - `lib/escape.c:219-220` "The values for the enum starts at 2, to make the assert detect legacy
    invokes that used TRUE/FALSE"; `lib/escape.h:29-33` `REJECT_NADA = 2`; `lib/escape.c:234`
    `DEBUGASSERT(ctrl >= REJECT_NADA); /* crash on TRUE/FALSE */`.
  - `lib/urlapi-int.h:52-54` `QUERY_NO` is 2, asserted in range at `lib/urlapi.c:136`.
- **Check:** Look for conventions written in comments ("must not contain", "use X instead") and
  for enums that replaced booleans; each should have an assertion that catches a breach.
- **Applies when:** Conventions the type system cannot express, and parameters whose type
  changed from boolean to enum.
- **Don't apply when:** The convention is already enforced by types.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### CURL-INV-006: Write set-membership invariants in the struct comment and update every set in each transition; when iterating a set, treat an id that no longer resolves as a recoverable bug: `DEBUGASSERT(0)`, remove it from the set(s), and continue.

- **Rationale:** A transfer's state is spread over several id sets, so each transition must move
  the id between all of them together; the comment is the specification. Removing an unresolved
  id heals drifted state instead of retrying it forever, while debug builds still flag it.
- **Evidence:**
  - `lib/multihandle.h:100-101` "A transfer's mid may be present in at most one of
    process/pending/msgsent. The dirty set may overlap with process."
  - `lib/multi.c:2382-2386` to PENDING: remove from process and dirty, add to pending;
    `lib/multi.c:2491-2496` to MSGSENT: remove from process, dirty and pending;
    `lib/multi.c:120-123` entering COMPLETED asserts membership in process, then removes it from
    process and pending ("to be sure").
  - `lib/multi.c:1576-1581` unresolved mid: `DEBUGASSERT(0)`, removed from process and dirty,
    `continue`; `lib/multi.c:1287-1289` the same without removal on the fdset path;
    `lib/conncache.c:355-357` unresolved connection id removed from the bundle.
- **Check:** For each documented invariant, every add to one set comes with the removals the
  comment requires; every loop over set members handles a failed lookup with assert, remove and
  continue. Violation: a transition that updates only one set, or a lookup result dereferenced
  without a NULL check.
- **Applies when:** An object's status is represented by membership in several sets.
- **Don't apply when:** Status is one field; prefer that when lookup performance allows.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-INV-007: Treat a zero-byte allocation request as a bug, asserted in the debug allocator.

- **Rationale:** `malloc(0)` has implementation-defined results; forbidding it removes a
  portability trap and usually reveals a missing length check in the caller.
- **Evidence:**
  - `lib/memdebug.c:217` `DEBUGASSERT(wantedsize != 0);` in `curl_dbg_malloc`.
  - `lib/memdebug.c:245-246` both calloc arguments asserted non-zero.
  - `lib/memdebug.c:328` the same in `curl_dbg_realloc`.
- **Check:** The debug allocator asserts on zero sizes; in callers, allocations whose size can be
  zero add a minimum or a terminator byte (e.g. `+ 2` at `lib/dynhds.c:41`). Violation: an
  allocation sized directly from untrusted input that may be 0.
- **Applies when:** Code with a debug allocator wrapper.
- **Don't apply when:** The code deliberately allocates zero-length objects as unique tokens.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## CTL: Function shape and control flow

### CURL-CTL-001: Drive multi-step non-blocking work with a stored state enum advanced in order, either as `if(state < STEP)`/`if(state == STEP)` blocks that fall through within one call, or as one state-setter with per-state functions and an entry-handler table, and make the failure state terminal.

- **Rationale:** Any step may return "not yet". An ordered stored state lets the function be
  re-entered at the right place without a set of flags, runs the whole sequence in one call when
  nothing blocks, and a sticky failure state stops a failed object being driven again. A single
  setter gives every transition one place to trace and one place for its side effects.
- **Evidence:**
  - `lib/multi.c:135-177` (B): "always use this function to change state"; `mstate()` returns early on no change, traces `"-> [%s] (line %d)"`, assigns, and runs `state_enter[state]` from a table indexed by the enum (`:143-160`).
  - `lib/multi.c:179-183` (B): `multistate(x, y)` passes `__LINE__` in debug builds; `lib/multi.c:2841-2870`: the dispatch `switch(data->mstate)` calls `multistate_init`, `multistate_setup`, `multistate_connect`, ...
  - Search (B): 34 `multistate(` calls in multi.c; the only other `mstate` write is `lib/multi.c:809` (`MSTATE_COMPLETED` during handle removal, skipping the entry handler).
  - `lib/cf-socket.c:762-774` (C): `CF_CTX_ST_INIT` ... `CF_CTX_ST_SOCK_ERR`; `lib/cf-socket.c:1490-1550`, `:1647-1682`: each step under `ctx->state < ...`; `lib/cf-socket.c:1644-1645` and `:1758`: ERR set on failure and returned at once on re-entry.
  - `lib/cf-setup.c:40-49` (C): setup states; guards at `:66`, `:90`, `:125`, `:181`, `:236`, `:305`.
  - `lib/cf-https-connect.c:43-49` (C): states driven by a `switch` with `FALLTHROUGH()` at `:513`, `:533`; `:573-577`: `CF_HC_FAILURE` returns the stored result every time.
  - `lib/vtls/vtls_int.h:82-87` (E): `ssl_connect_1` ... `ssl_connect_done`; `lib/vtls/openssl.c:5056`, `:5068`, `:5089`, `:5107`: the four `if(connecting_state == ...)` blocks; `lib/vtls/openssl.c:4123`: step 1 ends `connecting_state = ssl_connect_2;`.
- **Check:** Resumable functions keep their progress in an enum member, test it with `<`, `==` or a
  `switch` with explicit `FALLTHROUGH()`, advance it explicitly, and leave it unchanged on a
  blocking return. Where a setter exists, no code assigns the field directly. Violations: a
  sequence of boolean "done" flags, a failed state machine that can be driven again, or a new state
  with no entry-table slot.
- **Applies when:** Non-blocking protocols, handshakes or setup sequences driven by an event loop.
- **Don't apply when:** Code can block, coroutines or async/await are available, or there are two or
  three states with no transition side effects.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-CTL-002: Write parsers of network input as resumable state machines (state stored in the object, `switch(state)` inside a `while(blen)` loop, bytes used reported through an out-parameter, partial lines carried in a buffer), so the result does not depend on how input is split across calls.

- **Rationale:** Network reads return arbitrary fragments. A parser that buffers partial lines and
  keeps its state across calls behaves the same on one byte at a time as on a whole buffer.
- **Evidence:**
  - `lib/http_chunks.c:139-150`: `while(blen) { switch(ch->state) {` in the chunk decoder; `lib/http_chunks.h:42-83`: the `ChunkyState` enum; `lib/http_chunks.c:118`: `*pconsumed = 0;` then counted up.
  - `lib/http1.c:102-130`: the request parser keeps a partial line in `parser->scratch` and appends to it on `CURLE_AGAIN`.
  - `lib/http.c:4270-4286`, `:4395-4398`: the response header parser defers a possibly folded header across a buffer boundary with `maybe_folded`.
  - `lib/content_encoding.c:291-303`: the two zlib header bytes are buffered "so that the restart in raw mode depends on the header only, not on how the data is split".
  - I searched lib/ for other resumable byte-stream parsers in scope; the remaining `while(blen)` loops of this shape are in ftp.c, rtsp.c and ws.c (outside the set's scope), so the evidence stays in area D.
- **Check:** Feed the parser the same input whole and one byte per call; results must match. In
  review, no parser assumes a full line or frame is in the current buffer. Violation: `strstr` or
  `memchr` for a terminator in the current chunk with no carry-over.
- **Applies when:** Parsing any streamed protocol or file format.
- **Don't apply when:** Input is always fully buffered first and bounded.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-CTL-003: Never block inside a filter or resolver step: return not-done and register interest in a socket (through the pollset) or a timer, and build blocking variants only as wrapper loops around the non-blocking steps.

- **Rationale:** libcurl drives many transfers from one thread, so one blocking step would stall them
  all. The event loop learns what to wait for from each layer's pollset and timers.
- **Evidence:**
  - `lib/connect.h:85-88` (C): "When not `blocking`, calls may return without error and `*done != TRUE`"; `lib/connect.c:414-454`: the blocking mode is a loop that polls with a capped timeout around the same non-blocking chain connect.
  - `lib/vdns/asyn.h:162-166` (C): `Curl_async_await` "should be avoided since using this risk getting the multi interface to 'hang'".
  - `lib/cf-socket.c:1461-1464` (C): "must be a non-blocking socket for a non-blocking connect"; `lib/cf-socket.c:1691-1697`: writability checked with timeout 0, "not connected yet" returns OK and not-done.
  - `lib/cf-ip-happy.c:551`, `lib/vdns/cf-dns.c:333` (C): `Curl_expire_set(...)` instead of waiting.
  - `lib/vtls/openssl.c:4232-4235` (E): want-read records `io_need` and returns `CURLE_AGAIN`; `lib/vtls/vtls.c:239-252`: `Curl_ssl_adjust_pollset` turns `io_need` into POLLIN or POLLOUT interest.
  - `lib/http2.c:2391-2421` (D): `cf_h2_adjust_pollset` computes read/write interest from flow-control windows and buffered output instead of waiting.
  - `lib/vtls/vtls.c:1485-1512` (E): the blocking TLS shutdown is a bounded loop around the backend's non-blocking `shut_down`.
- **Check:** Filter and resolver callbacks contain no sleeps, blocking connects or polls with a
  non-zero timeout; a filter that waits on I/O reports it through `adjust_pollset` or sets a timer.
  Violation: a `poll(..., timeout > 0)` or `sleep` inside a filter callback.
- **Applies when:** Event-loop driven libraries serving many concurrent operations.
- **Don't apply when:** One operation per thread with blocking semantics by design.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-CTL-004: Put a fixed iteration cap on loops that wait on a peer or drain data, rather than looping until a condition holds.

- **Rationale:** A misbehaving server cannot make a shutdown or drain loop spin forever, and one busy
  transfer cannot hog the multi loop.
- **Evidence:**
  - `lib/vtls/vtls.c:1491`, `:1500` (E): `int what, loop = 10;` and `while(!result && !*done && loop--)` in blocking shutdown.
  - `lib/vtls/openssl.c:1872`, `:1947` (E): `for(i = 0; i < 10; ++i)` reading before sending close notify and reading the peer's close notify; search: the same 10-pass loop in gtls.c, mbedtls.c, wolfssl.c and rustls.c shutdown.
  - `lib/transfer.c:201`, `:289` (B): `int maxloops = 10;` ... `while(maxloops--)`, a bounded receive loop.
  - I searched C, D and F files for further counted caps. The HTTP/2 ingress loop (`lib/http2.c:1943-1971`) is bounded by a byte budget (`data_max_bytes`), not a count, and `lib/pingpong.c:278` is other-protocol code, so the rule stays in two areas.
- **Check:** Loops whose exit depends on remote behaviour carry a count limit as well as any
  timeout. Violation: a `while(!done)` read loop driven only by peer data.
- **Applies when:** Network code reading from untrusted peers.
- **Don't apply when:** The loop is bounded by local data size.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### CURL-CTL-005: Walk and edit singly linked lists through a pointer-to-pointer anchor (`struct X **panchor`) so that removal, insertion and append need no special case for the head.

- **Rationale:** One loop handles head and interior removal, in-order insertion and tail append,
  which removes a common source of list bugs.
- **Evidence:**
  - `lib/cfilters.c:379-383` (C): finding the tail to append a chain; `lib/cfilters.c:424-433`: unlinking one filter; `lib/cfilters.c:505-517`: removing connected setup filters in place.
  - `lib/cf-ip-happy.c:357-372` (C): pruning attempts, updating `running_tail` when the last node goes.
  - `lib/vdns/hostip.c:1133-1142` (C): `Curl_resolv_destroy` removes by id through `**panchor`.
  - `lib/sendf.c:1247-1260` (B): a client reader is inserted in phase order with `while(*anchor && (*anchor)->phase < reader->phase) anchor = &(*anchor)->next; reader->next = *anchor; *anchor = reader;`.
  - `lib/splay.c:343-347` (F): removal from a node's `same` list via `for(panchor = &root->same; *panchor; panchor = &(*panchor)->same)`.
- **Check:** List removal and insertion loops use `**` anchors. Violation: a separate head-removal
  branch duplicating the interior case.
- **Applies when:** Intrusive singly linked lists in C.
- **Don't apply when:** A container library is available, or the list is doubly linked through a
  list module (`Curl_llist`).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### CURL-CTL-006: Split a large option switch into per-area handler functions held in a static table and tried in order, each returning `CURLE_UNKNOWN_OPTION` for options it does not own.

- **Rationale:** Each handler stays small and can be compiled out as a whole. The sentinel lets the
  chain stop at the first handler that claims the option, and the table is ordered by likely use.
- **Evidence:**
  - `lib/setopt.c:1264-1286`: `setopt_long` iterates `setopt_call[]` (`setopt_long_bool`, `_net`, `_http`, `_proxy`, `_ssl`, `_proto`, `_misc`) until a result `!= CURLE_UNKNOWN_OPTION`.
  - `lib/setopt.c:2538-2571`: `setopt_cptr`, "Order by likeliness", table entries `#ifdef`-guarded per feature.
  - `lib/setopt.c:739-740`, `:939-940`: handler switches end `default: return CURLE_UNKNOWN_OPTION;`.
  - `lib/setopt.c:943-947`: a compiled-out handler body returns the sentinel.
- **Check:** No single function handles every option. Sub-handlers end their switch with the
  unknown-option sentinel, and the dispatcher loops over a const table. Violation: a sub-handler
  returning `CURLE_OK` for an option it does not handle, which stops the chain.
- **Applies when:** A key/value configuration API with hundreds of keys split across features.
- **Don't apply when:** A handful of options, where one switch is clearer.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-CTL-007: Fail CI when any function in the library or tool exceeds a fixed cyclomatic complexity (50) or length (500 lines), with an empty allowlist.

- **Rationale:** Large functions hide exit points and state changes. A hard ceiling stops new growth,
  and an empty allowlist means no function is grandfathered.
- **Evidence:**
  - `scripts/top-complexity:63-71`: the script runs over every tracked `*.c` under lib/ and src/.
  - `scripts/top-complexity:79-81`: `%allowlist` is empty; `:85`: `my $cutoff = 50;`; `:109-110`: scores above it count as errors.
  - `scripts/top-length:79-80`: empty allowlist; `:84`: `my $cutoff = 500;`.
  - `.github/workflows/checksrc.yml:164-168`: both scripts run in CI.
  - `docs/CODE_REVIEW.md:122-127` (stated): "A single function should never be large ... we should propose splitting into smaller functions."
- **Check:** Run a complexity tool (pmccabe or similar) over the sources; any function above the
  thresholds is a violation. An allowlist with entries means the rule has slipped.
- **Applies when:** A long-lived code base where functions tend to grow by accretion.
- **Don't apply when:** Generated code (parsers, tables) dominates, or the language's metrics tools
  mis-measure common idioms.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## STA: State and reentrancy

### CURL-STA-001: Keep no module-level mutable state: put all state in context objects (transfer, connection, multi, share, filter `ctx`) passed as parameters with the transfer handle `data` first; limit process-global state to what `curl_global_init` sets under the global-init lock (the init counter, allocator pointers, one-time seeds and backend-init flags, read-only afterwards); and lock and comment any other unavoidable global.

- **Rationale:** libcurl is embedded in multi-threaded hosts and runs many transfers in one thread.
  State on handles makes each one independent and reentrant. The little global state there is
  gets refcounted, so nested users of the library can each call init and cleanup.
- **Evidence:**
  - `lib/easy.c:84-85` (A): "true globals -- for curl_global_init() and curl_global_cleanup()" `static unsigned int initialized;`; `lib/easy.c:90-95`: `global_init_lock()` via `curl_simple_lock`; `lib/easy.c:134-135`: `if(initialized++) return CURLE_OK;`.
  - `lib/easy.c:374-386` (A): `curl_easy_init` takes the lock and runs `global_init` if the application did not.
  - `lib/easy.c:112-116` with `lib/curl_setup.h:1355-1359` (A): the allocator pointers `Curl_cmalloc` ... `Curl_ccalloc`.
  - `lib/version.c:130-136` (A): the static `curl_version()` buffer is written so that repeated calls in several threads produce identical bytes (stated).
  - `lib/hash.c:56-57` (F): `/* set at global init, read-only afterwards */ static size_t hash_seed;`, seeded from `global_init` (`lib/easy.c:181`).
  - `lib/vtls/vtls.c:142-156` (E): `init_ssl` "global init done?" flag, set once from `global_init` (`lib/easy.c:176`).
  - `lib/vdns/hostip.c:199-204` (C): the only other mutable global in the connect area, `curl_jmpenv`, commented "global and unique instance ... not thread-safe" and paired with `curl_jmpenv_lock`.
  - `lib/vdns/dnscache.c:190-211` (C): the DNS cache lives in the share or multi handle and is locked only when shared; `lib/vdns/hostip.c:287-300`: IPv6 availability stored in `multi->ipv6_works`, not a static.
  - `lib/http_chunks.c:74-106` (D): chunker functions take `data` first and keep it (`(void)data;`) even when unused; `lib/content_encoding.c:480` the same in a codec hook.
  - `lib/vtls/vtls_int.h:118` (E): per-connection TLS state, including the current transfer, lives in the filter context.
  - Search I ran: file-scope non-const `static` variables in lib/*.c (excluding vssh/vquic) number 27. Outside Windows/Amiga/other-protocol/debug-only code (memdebug.c, `leakpointer`) they are the init counter and lock, `hash_seed`, `init_ssl`, the keylog file (`lib/vtls/keylog.c:33-36`, opened from the backend's global init, `lib/vtls/openssl.c:1644`), the refcount lock, `curl_jmpenv` and its lock, and per-backend RNG/BIO singletons. Non-static globals add the allocator pointers and the trace-level structs set by `curl_global_trace` (`lib/curl_trc.c:206`).
- **Check:** grep for file-scope non-const variables. Each needs a lock or a comment saying it is set
  only at global init. Internal functions that act on a transfer take `data` first. Violations: a
  `static` cache, counter or flag shared across handles, or global init that is not refcounted.
- **Applies when:** Libraries loaded into arbitrary host processes or serving many concurrent
  sessions.
- **Don't apply when:** Single-use command-line programs with one global context.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-STA-002: Bracket every crossing into application callbacks (`CURL_CBAPI_START/END`), out of public entry points (`CURL_EAPI_ENTER/LEAVE`, `CURL_MAPI_ENTER/LEAVE`) and into re-entrancy-sensitive library calls (`CF_DATA_SAVE/RESTORE`, busy flags); refuse or defer work requested from inside, and re-fetch afterwards any object the callback could have freed.

- **Rationale:** Callbacks may call back into libcurl (for example `curl_easy_pause()` is documented
  as callable from any callback). The guards record that the library is inside a callback so API
  calls not allowed there can be refused, nested filter calls can find their transfer, and
  re-entry into third-party sessions can be detected and deferred instead of corrupting state.
- **Evidence:**
  - `lib/api.h:200-207` (A): `CURL_CBAPI_START/END` and `_MULTI_` pairs call `Curl_cbapi_enter`/`leave`.
  - `lib/cw-out.c:189-192` (B): write callback wrapped in `CURL_CBAPI_START(&guard, data, easy_cw_out_cb)`/`END`; `lib/sendf.c:742-744`: read callback; `lib/progress.c:670-676`: progress callback; `lib/multi.c:2206-2212`: prereq; `lib/multi.c:3696-3698`: timer callback with the `_MULTI_` pair.
  - `lib/multi_ev.c:343-345` (B): "curl_easy_pause() is documented as callable from any callback; it re-enters mev_assess() which may free this 'entry'. Re-fetch."; `lib/multi_ev.c:258-262`: re-fetch after the REMOVE socket callback.
  - `lib/cf-socket.c:484-488`, `:581-583`, `:1112-1116` (C): opensocket, closesocket and sockopt callbacks wrapped; `lib/vdns/hostip.c:359-362`: resolver-start callback.
  - `lib/http_chunks.c:525-528` (D): trailer callback; `lib/http2.c:882-887`: server-push callback.
  - `lib/ngh2_shim.c:189-195` (D): `in_send` set around `nghttp2_session_send`, re-entry refused; `lib/http2.c:2687-2691`: a pause inside an nghttp2 callback defers egress "once the active nghttp2 call returns".
  - `lib/vtls/openssl.c:4005-4008` (E): the SSL_CTX callback wrapped.
  - `lib/curl_trc.c:56-59` (F): the debug callback wrapped.
  - `lib/headers.c:67`, `:137` (D) and `lib/easy.c:855-858` (A): public entry points inside `CURL_EAPI_ENTER/LEAVE` (see CURL-API-001).
  - `lib/cfilters.h:639-685` (C): `CF_DATA_SAVE` saves and sets the filter's current transfer, `CF_DATA_RESTORE` restores it (depth-checked in debug builds), `CF_DATA_CURRENT` reads it; `lib/vtls/openssl.c:580`, `:2669` (E): BIO and new-session callbacks from OpenSSL recover the transfer through `CF_DATA_CURRENT(cf)`, not a global. Search: 8 SAVE uses in vtls.c, 11 in http2.c.
  - Search I ran: `CURL_CBAPI_START`/`CURL_CBAPI_MULTI_START` appears in 18 lib/ files across areas B, C, D, E and F.
- **Check:** Every call through a user-supplied function pointer sits between CBAPI macros; library
  calls that can run callbacks set a busy flag or save the current transfer. Violations: a raw
  `data->set.xxx(...)` callback call with no bracket, or a pointer obtained before a callback used
  afterwards without a re-lookup when the callback could have changed the containing structure.
- **Applies when:** A library calls application or third-party callbacks that are allowed to call
  back into it.
- **Don't apply when:** Callbacks are documented and enforced as never re-entering.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-STA-003: Assign and clear `data->conn` only in `Curl_attach_connection`/`Curl_detach_connection`, and do connection maintenance by briefly attaching the multi's internal admin handle and detaching it straight afterwards.

- **Rationale:** The attach count on a connection (`attached_xfers`) stays correct because one pair
  of functions owns it. Maintenance (upkeep, health checks, shutdown) runs with a real transfer
  context without borrowing a user's transfer.
- **Evidence:**
  - `lib/multi.c:905` and `:928` (stated): "This is the only function that should clear data->conn" / "...assign data->conn".
  - `lib/multi.c:910-923`, `:934-942`: detach decrements `attached_xfers` and clears; attach asserts `!data->conn` and assigns.
  - Search I ran: `->conn = ` on a transfer exists only at `lib/multi.c:922` and `:942`; the other `->conn =` writes in lib/ are on filter chains, socket-hash entries and backend structs.
  - `lib/conncache.c:900-902`, `:1058-1060`, `:1065-1067`: `Curl_attach_connection(admin, conn, FALSE); ...; Curl_detach_connection(admin);`.
  - `lib/cshutdn.c:212-217`, `:457-459`: the same pairing around shutdown and event assessment, asserting `!admin->conn` first.
  - `docs/internals/MID.md:23-25` (stated): the admin handle (`mid` 0) exists "for maintenance operations, like shutting down connections".
- **Check:** Look for `->conn =` writes on a `Curl_easy` outside multi.c, and for an attach of the
  admin handle with no detach in the same function.
- **Applies when:** Objects borrow a shared resource and the resource tracks its users.
- **Don't apply when:** The relationship is fixed at construction and never changes.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-STA-004: In threaded or shared-cache code, release the module's own lock before calling callbacks or another locking module unless the contract says the callback runs locked and must not re-enter, and state each shared structure's and function's locking contract where it is declared.

- **Rationale:** Calling out while holding a lock invites deadlock and lock-order inversion. A written
  contract per structure and per function ("must be locked", "Does NOT need locking", "not thread
  safe") lets callers use it correctly and keeps lock-holding windows inside the owning module.
- **Evidence:**
  - `lib/thrdqueue.c:135-138`, `:164-167` (F): the mutex is released, then `fn_event` is called, commented "avoiding deadlocks"; `lib/thrdqueue.c:297-303`: the pool is signalled "unlocked to avoid deadlocks".
  - `lib/thrdpool.c:115-119` (F): the lock is released around `fn_process(item)`; `:121` calls `fn_return` under the lock, which `docs/internals/THRDPOOL-AND-QUEUE.md:60-66` states: all callbacks except "process" run under the lock, and "no callback must invoke other pool functions".
  - `lib/bufq.h:47-48` (F): "A pool is not thread safe. All bufqs using it are supposed to operate in the same thread."
  - `lib/vtls/vtls_scache.h:75-81` (E): lock contract and "Caller should unlock this mutex as soon as possible"; `:88` "scache mutex must be locked" for `get_obj`; `:165`, `:168` "Does NOT need locking" for destroy and put.
  - `lib/vtls/vtls_scache.c:1009-1011`, `:1044-1067` (E): `put` and `take` lock and unlock around the internal work on a single exit path.
  - `lib/api.c:44-45`, `:265-275` (A): the API guard refuses, with `CURLE_RECURSIVE_API_CALL`, any call marked `no_scache_lock` while the current thread holds the session-cache lock, using `Curl_ssl_scache_is_locked_by_current_thread` (`lib/vtls/vtls_scache.c:745`).
- **Check:** In each function that takes a lock, look for calls through function pointers or into
  other locking modules between acquire and release; each is a violation unless the contract
  documents it. Each shared structure and each function touching it carries a locking note.
- **Applies when:** Code with worker threads, callbacks, or caches shared between handles.
- **Don't apply when:** Strictly single-threaded data.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## LIM: Limits and input validation

### CURL-LIM-001: Give every growable buffer or container an explicit maximum at initialisation (`curlx_dyn_init` with a named `DYN_*` limit), and every peer- or application-controlled size or count a limit constant with a comment; exceeding it is an error, not a reallocation.

- **Rationale:** A hostile server, file or callback could otherwise send unlimited headers,
  trailers, encodings, certificates or paused data. Caps keep memory and work bounded and turn
  exhaustion into a clean error, and a named constant makes each limit reviewable.
- **Evidence:**
  - `docs/internals/DYNBUF.md:24-27`: "The `toobig` value **must** be set to the maximum size we allow this buffer instance to grow to." `lib/curlx/dynbuf.h:62-82`: `MAX_DYNBUF_SIZE` and the named per-use limits (`DYN_HTTP_REQUEST`, `DYN_PAUSE_BUFFER`, `DYN_H1_TRAILER`, ...). `lib/curlx/dynbuf.c:41-43`: `DEBUGASSERT(toobig)` and `toobig <= MAX_DYNBUF_SIZE`. `lib/curlx/dynbuf.c:84-86`: an append past the limit frees the buffer and returns `CURLE_TOO_LARGE` (the doc says `CURLE_OUT_OF_MEMORY`; the code returns TOO_LARGE) (area F).
  - `lib/http.c:2907` `curlx_dyn_init(&req, DYN_HTTP_REQUEST)`. `lib/http_chunks.c:81` `DYN_H1_TRAILER`. `lib/dynhds.c:154-158`: entry-count and byte limits checked before adding. `lib/http.h:152-160`: `MAX_HTTP_RESP_HEADER_SIZE`/`_COUNT` with comments, enforced at `lib/headers.c:370-374`. `lib/http_chunks.h:34-40`: `CHUNK_MAXNUM_LEN` with its reasoning, enforced at `lib/http_chunks.c:143-146`. `lib/content_encoding.c:58-59`: `MAX_ENCODE_STACK 5`, enforced at `:893-896` (area D).
  - `lib/sendf.c:184-210`: per-header, total and 20x cumulative header limits, each returning `CURLE_RECV_ERROR`. `lib/cw-out.c:356-359`: paused writes buffered beyond `DYN_PAUSE_BUFFER` return `CURLE_TOO_LARGE` (area B).
  - `lib/vtls/vtls.h:110`: `MAX_PINNED_PUBKEY_SIZE (1024 * 1024) /* 1 MiB */`, used at `lib/vtls/vtls.c:491` and `:499`. `lib/vtls/vtls.h:142-143`: `CURL_X509_STR_MAX`, `MAX_ALLOWED_CERT_AMOUNT`, enforced at `lib/vtls/openssl.c:394-396`. `lib/vtls/vtls.c:331`: `curlx_dyn_init(&build, CURL_X509_STR_MAX)` (area E).
  - Search: 105 `curlx_dyn_init(` calls in `lib/`, none with a zero limit.
- **Check:** Every dynbuf, bufq or dynhds init passes a maximum, and every loop or container driven
  by peer data has a limit and an error path. A violation is an unbounded growth loop on network
  input. A few caps are still unnamed literals (`lib/http2.c:1518` push headers `> 1000`,
  `lib/http.c:3380` Retry-After `21600`, `lib/vtls/vtls_scache.c:249` `10 * 1024`). They are
  bounded, but new limits should be named.
- **Applies when:** Any code handling untrusted network, file or caller input.
- **Don't apply when:** The input is bounded by construction (compile-time tables, trusted fixed-size records).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-002: Cap the length of external strings before copying or converting them; reject option strings and blobs over `CURL_MAX_INPUT_LENGTH`, and check each string against its destination's limit first.

- **Rationale:** Application-supplied strings may be junk or hostile. One fixed cap blocks huge
  allocations and size-arithmetic overflow further down. Fixed buffers, `uint16_t` length fields
  and OS interfaces have hard limits, so checking first turns oversized input into a clean error
  instead of truncation or overflow.
- **Evidence:**
  - `lib/urldata.h:43-45`: "Max string input length is a precaution against abuse and to detect junk input easier and better." `#define CURL_MAX_INPUT_LENGTH 8000000`.
  - `lib/setopt.c:86-87` in `Curl_setstropt`, the common path for string options. `lib/setopt.c:102-103` in `Curl_setblobopt`. `lib/setopt.c:1573-1575`: "general protection against mistakes and abuse" (area A).
  - `lib/urlapi.c:1376-1377`, `lib/urlapi.c:2353-2356`: URLs and URL parts over the cap give `CURLUE_MALFORMED_INPUT`. `lib/bufref.c:82`: asserts the cap (area F).
  - `lib/cf-socket.c:644-645`: interface option `len > 512` rejected. `lib/cf-socket.c:1314-1317`: interface name `>= 255`. `lib/peer.c:417-420`: hostname over `MAX_URL_LEN`. `lib/vdns/dnscache.c:474-475`: hostname over `UINT16_MAX`. `lib/curl_addrinfo.c:507-510`: unix path checked against `sun_path`, returning `CURLE_TOO_LARGE` (area C).
  - Search: `CURL_MAX_INPUT_LENGTH` is used in 12 files in `lib/`.
- **Check:** Every setter that stores a caller string or blob goes through
  `Curl_setstropt`/`Curl_setblobopt` or makes the same length check. Before each copy of an
  input-derived string into a fixed buffer or narrow length field, a comparison against that
  destination's limit exists. Violations: a `curlx_strdup` of option input with no length check, or
  a hostname copied into a buffer sized by assumption.
- **Applies when:** APIs that accept arbitrary-length strings from callers or peers, and code with fixed-size destinations.
- **Don't apply when:** The protocol or the type already bounds the input's size.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-003: Check arithmetic that could overflow before doing it, in the form that cannot itself overflow (`max - used < n`, `a > MAX / b`), and make time and size conversions saturate at the type's limit instead of wrapping.

- **Rationale:** `used + n > max` wraps on large `n`, while subtracting from the bound cannot. Sizes,
  counters, rates and timeouts come from options and from the network. Saturating turns an extreme
  value into "maximum", which is safe for timeouts and sizes, where a wrapped value would invert
  the logic or shrink an allocation.
- **Evidence:**
  - `lib/ratelimit.c:58-67`: `if(r->rate_per_step > (INT64_MAX / elapsed_steps)) token_gain = INT64_MAX;`, then a capped addition. `lib/progress.c:449-459`: `trspeed` avoids overflowing `size * 1000000`. `lib/multi.c:424-429`: "Make sure the uint arithmetic here works on the corner cases where we are close to max_capacity or UINT_MAX". `lib/conncache.c:616-619`: `if((UINT32_MAX - growth) >= capacity) ... else ncapacity = UINT32_MAX;` (area B).
  - `lib/cf-socket.c:186-191`: `*x < (INT_MAX / 1000)` before scaling, else `INT_MAX`. `lib/cf-socket.c:328-331`: a keepalive product clamped. `lib/cf-socket.c:2061`: milliseconds clamped to `INT_MAX` (area C).
  - `lib/dynhds.c:39`: `if((SIZE_MAX - namelen - valuelen) < (sizeof(*e) + 2))` before allocating. `lib/dynhds.c:155-157`: limit checks written as subtractions (area D).
  - `lib/bufq.c:171-175`, `lib/bufq.c:314-317`: "Check for integer overflow before allocation". `lib/escape.c:172-173`: `len > SIZE_MAX / 16`. `lib/ptrarray.c:71-79`: growth bounded against `UINT32_MAX`. `lib/curlx/timeval.c:182-195`: "For too large diffs it returns max value", saturating to `TIMEDIFF_T_MAX`/`MIN`. `lib/parsedate.c:606-609`, `:615-622`: the timezone adjustment and `time_t` conversion saturate (area F).
- **Check:** Find arithmetic on sizes, counts or times that come from outside. Each `a * b` or
  `a + b` has a guard before it, written in the divided or subtracted form, or the result is
  saturated. Violations: `if(len + n > max)` on untrusted `n`, or `malloc(a * b + c)` with no guard.
- **Applies when:** Integer arithmetic on values from configuration, peers or long-running counters, in languages with fixed-width integers.
- **Don't apply when:** The operands are small compile-time-bounded values, or an exact result is required and overflow must be reported as an error instead of saturated.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-004: Narrow integers or change their signedness only through the `curlx_` conversion helpers or right after an explicit range test, and clamp `size_t` lengths before passing them to library parameters of type `int`.

- **Rationale:** Mixing `curl_off_t`, `ssize_t`, `size_t`, `long` and `int` truncates silently. The
  `_range` helpers clamp, and the plain helpers assert in debug builds, so network-sized values
  cannot turn into huge or negative lengths. OpenSSL's read and write take `int`, so an unclamped
  `size_t` would wrap negative. The build enables `-Wconversion`, which flags bare narrowing.
- **Evidence:**
  - `lib/curlx/warnless.c:187-196`: `curlx_sotouz_range` clamps into `[uzmin, uzmax]`. `lib/curlx/warnless.c:235-242`: `curlx_uztoso` caps at `CURL_OFF_T_MAX`. `lib/curlx/warnless.c:66-70`: `curlx_uztosi` asserts the value fits, then masks. It is for values already known to be in range (area F).
  - `lib/transfer.c:171`: `blen = curlx_sotouz_range(data->req.size - data->req.bytecount, 0, blen);`. `lib/sendf.c:737`: the same in the reader. `lib/multi.c:3832-3835`: a bare narrowing only after capping at `INT_MAX` (area B).
  - `lib/http_chunks.c:202` `curlx_sotouz`. `lib/http2.c:527` `curlx_sztouz`. `lib/http.c:2258-2260` `curlx_sotouz_range` with a `SIZE_MAX` failure test. `lib/http2.c:668-669`: `SSIZE_MAX` check before the cast. `lib/http2.c:2801`: clamp to `INT_MAX` (area D).
  - `lib/vtls/openssl.c:5152`: `memlen = (len > (size_t)INT_MAX) ? INT_MAX : (int)len;`. `lib/vtls/openssl.c:5251`: the same for reads. `lib/vtls/openssl.c:5545`: `curlx_uztosi(length)` for `RAND_bytes`. `lib/vtls/vtls_spack.c:128-130`: a length over `UINT16_MAX` refused before a 16-bit encode (area E).
  - `m4/curl-compilers.m4:830`: `CURL_ADD_COMPILER_WARNINGS([tmp_CFLAGS], [conversion])` in picky builds (area G). CMake does the same at `CMake/PickyWarnings.cmake:103`.
  - Search: the `curlx_` conversion helpers (`uztoui`, `uztosi`, `uztoul`, `sztouz`, `sotouz`, `sotouz_range`, `uztoso`, `sltosi`, `sltoui`, `ultouc`, ...) are called in 31 files in `lib/`.
- **Check:** A `(size_t)` cast of a `curl_off_t`, or an `(int)`/`(unsigned int)` cast of a `size_t`,
  is preceded by a range test or replaced by a helper. Use the `_range` helper, or an explicit
  clamp, when the value may genuinely be out of range. The plain helpers only assert. Violation: a
  bare `(int)len` on a caller- or peer-controlled length.
- **Applies when:** C code that mixes 64-bit offset types with `size_t`/`int` APIs, or bridges libraries of different integer widths.
- **Don't apply when:** The value is provably in range (constants, values already checked), or the language has checked conversions.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### CURL-LIM-005: Parse numbers only with the bounded `curlx_str_number`/`_hex`/`_octal` parsers, passing the largest acceptable value (they take no sign, leading space or base prefix); `atoi`, `strtol` and their relatives are banned.

- **Rationale:** The libc converters quietly accept whitespace, signs and prefixes, and report
  overflow only through `errno`. The project parser fails on all of these and checks the range as
  it goes without overflowing, so ports, scope ids and HTTP fields cannot exceed their
  destination type.
- **Evidence:**
  - `lib/curlx/strparse.c:175-215`: `str_num_base`, one overflow-safe routine (the `cutoff` comparison) for bases 8, 10 and 16, which returns `STRE_NO_NUM` when there are no digits and `STRE_OVERFLOW` past `max`. `lib/curlx/strparse.c:217-223`: "no leading space or minus". `docs/internals/STRPARSE.md:158-166`: "Get an unsigned decimal number not larger than `max`" (area F).
  - `lib/urlapi.c:508-514`: port parsed with max `0xffff`, and any trailing byte rejected. `lib/urlapi.c:700-712`: the caller strips a `0x` prefix itself before `curlx_str_hex`.
  - `lib/peer.c:542-547`: port with max `0xffff`, then `(uint16_t)portparse; /* we know it will fit */`. `lib/vdns/dnscache.c:937-940`. `lib/cf-socket.c:1240-1244`: scope id with `UINT_MAX`. `lib/cf-socket.c:827-828`: percentage capped at 100 (area C).
  - `lib/http_chunks.c:168`: `curlx_str_hex(&p, &ch->datasize, CURL_OFF_T_MAX)`. `lib/http.c:3197`, `lib/http.c:4193`: `curlx_str_number(..., max)`. `lib/http.c:4505-4527`: the 3-digit status code parsed digit by digit (area D).
  - `lib/url.c:1776`: `curlx_str_number(&ptr, &port_to_match, 0xffff)` (area A).
  - `scripts/checksrc.pl:74-75`, `:120`, `:130-131`: `atoi`, `atol`, `sscanf`, `strtol`, `strtoul` banned (area G).
  - Search: 105 calls to `curlx_str_number`/`_hex`/`_octal`/`_numblanks` in 41 files.
- **Check:** Machine-checked for the libc converters. By hand: every numeric parse of external
  input passes a maximum that fits the destination type, and the caller checks what follows the
  digits. Casts down are safe because of that bound. `curlx_str_numblanks` (Content-Length) has no
  `max` argument: it parses 63 bits and the caller must handle `STRE_OVERFLOW`
  (`lib/http.c:3107-3117`). Violation: parsing into a wide type and casting down with no bound.
- **Applies when:** Parsing numbers from URLs, options, environment, files or the network.
- **Don't apply when:** Never; in another language the parser's form changes, but the bound and the strict grammar stay.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-006: Validate numeric option arguments by kind: enums against `[X_NONE, X_LAST)`, ports against 0..65535, tunables clamped with `value_range()`, timeouts saturated, booleans normalised with `!!` and logged when above 1.

- **Rationale:** Option arguments arrive as an untyped `long` through varargs. Each kind gets a fixed
  policy: reject what is meaningless, clamp what is merely extreme, and keep unused boolean values
  free for future meanings.
- **Evidence:**
  - `lib/setopt.c:750-759`: `value_range(long *value, long below_error, long min, long max)` errors below a floor and clamps otherwise. It is used at `lib/setopt.c:789`.
  - `lib/setopt.c:915`, `lib/setopt.c:1190`: `(arg < X_NONE) || (arg >= X_LAST)` gives a bad-argument error.
  - `lib/setopt.c:794-795`: `CURLOPT_PORT` with `(arg < 0) || (arg > 65535)`.
  - `lib/setopt.c:53-62`: `setopt_set_timeout_sec` rejects negatives and saturates at `TIMEDIFF_T_MAX`.
  - `lib/setopt.c:345`: `bool enabled = !!arg;`. `lib/setopt.c:742-745`: an `infof` "reserve other values for future use" for out-of-range booleans.
- **Check:** Every `long` option case checks its range before storing, and narrow stores follow the
  check. Violations: `s->field = (unsigned char)arg;` with no prior check, or a negative timeout
  accepted.
- **Applies when:** Weakly typed configuration interfaces (varargs, string configs, environment variables).
- **Don't apply when:** Strongly typed parameters whose type already enforces the range.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-007: Reject malformed or ambiguous peer input instead of guessing: conflicting duplicate framing fields, NUL or stray CR in header lines, embedded NUL in peer strings, control bytes in URL components; callers relax a check only through a named flag or mode.

- **Rationale:** When curl and an intermediary disagree about message length or target, request
  smuggling and response splitting become possible. A NUL inside a certificate name lets
  `"good.com\0.evil"` compare as `"good.com"`. Control bytes in URL parts allow header injection
  when the parts are put back into protocol messages. Strictness removes the ambiguity.
- **Evidence:**
  - `lib/http.c:3120-3138`: several Content-Length values are accepted only when equal; otherwise "Invalid Content-Length". `lib/http.c:3245-3256`: an exact repeat of Location is ignored, a different one rejected. `lib/content_encoding.c:901-923`: "chunked" must be the last transfer coding (RFC 9112 quoted), and a duplicate is ignored (area D).
  - `lib/http.c:3692-3720`: `Curl_verify_header` rejects NUL, a CR anywhere but before the LF, and a missing colon. `lib/http_chunks.c:263-270`: trailers "must pass the same checks as a regular response header".
  - `lib/vtls/openssl.c:2121-2123`: `!memchr(altptr, '\0', altlen)` before the hostname match. `lib/vtls/vtls.c:1704-1708`: "ALPN: server selected protocol contains NUL. Refusing to continue." `lib/vtls/hostcheck.c:40-41`: compare "with given length, but do not assume they are null-terminated" (area E).
  - `lib/urlapi.c:273-277`: `badoctets` scans for bytes `<= 0x1f` (or 0x20) and 0x7f. `lib/urlapi.c:1271-1272`, `:1298-1299`, `:1332-1333`: give `CURLUE_BAD_FRAGMENT`/`_QUERY`/`_PATH`. `include/curl/urlapi.h:100`: `CURLU_ALLOW_SPACE` is the named opt-in. `lib/urlapi.c:1654-1657`: "this unconditional rejection of control bytes is documented API behavior". `lib/escape.c:213-218`: `Curl_urldecode` modes `REJECT_NADA`/`REJECT_CTRL`/`REJECT_ZERO` (area F).
- **Check:** For each framing-relevant field (length, encoding, location, version), see what
  happens with two differing copies. Any (pointer, length) string from the network that is used as
  a C string is first checked for an interior NUL, or compared strictly by length. Decoding of
  untrusted URL parts uses a reject mode. Violations: last-one-wins or first-one-wins without an
  error, or CR/LF passed through into a component that is later written onto the wire.
- **Applies when:** Implementing a text protocol that can sit behind proxies, or handling peer strings and URLs in C.
- **Don't apply when:** A lenient best-effort reader (debug tools) where rejecting is worse than guessing, or binary-safe payloads where every byte is legal.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-008: In binary decoders, check the remaining length before every read, advance the cursor only after the check, and reject unknown tags.

- **Rationale:** Imported TLS session data comes from files the application supplies. A truncated or
  crafted blob must produce `CURLE_READ_ERROR`, not an out-of-bounds read.
- **Evidence:**
  - `lib/vtls/vtls_spack.c:51`, `:69`, `:89`, `:114`: `if(end - *src < 1|2|4|8)` before each fixed-width read.
  - `lib/vtls/vtls_spack.c:147-148`, `:177-178`: length-prefixed fields checked against the remaining bytes before the copy.
  - `lib/vtls/vtls_spack.c:315-318`: a 64-bit value checked against `CURL_OFF_T_MAX` before narrowing.
  - `lib/vtls/vtls_spack.c:324-326`: `default: /* unknown tag */` is an error. `:330-333`: the mandatory ticket field is required after the loop.
  - Corroboration outside TLS: the DoH response decoder checks `dohlen < (index + n)` before each read (`lib/vdns/doh.c:515-528`, `:658-659`, `:673-674`). It writes the check in additive form, and skips unknown record types, as DNS requires.
- **Check:** Every decoder read follows a bounds check on `end - cursor`. Unknown input is an error,
  not skipped silently, unless the format defines skippable tags.
- **Applies when:** Parsing any binary format that comes from outside the process.
- **Don't apply when:** none
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### CURL-LIM-009: Build composite cache keys from length-prefixed fields, so that no field value can forge another field.

- **Rationale:** A TLS session key concatenates host, CA paths, client certificate, cipher lists and
  so on. Writing `:NAME-len:value` means a value that contains `:` cannot be read as an extra
  field, so two different configurations cannot collide on one key.
- **Evidence:**
  - `lib/vtls/vtls_scache.c:66-72`: "Prefix the length to keep field boundaries unambiguous." The format is `":%s-%zu:%s"`.
  - `lib/vtls/vtls_scache.c:158`, `lib/vtls/vtls_scache.c:168`: the same for the cert and key types.
  - `docs/internals/TLS-SESSIONS.md:53-54`: "the length counts bytes in the value, so delimiters inside a value cannot introduce another field".
  - `lib/vtls/vtls_scache.c:251-253`: the key starts with a fixed `scheme:host:port:KEY-V3` prefix, and the version marker keeps old keys from matching new ones.
- **Check:** A string key built by concatenating variable values is unambiguous, through length
  prefixes, escaping or a structured key. Violation: `host + ":" + path` with unescaped user values.
- **Applies when:** Any key or signature computed over several variable strings.
- **Don't apply when:** Keys are structured types compared field by field.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-LIM-010: Compare secrets with the constant-time `Curl_timestrcmp`, compare paths and other identifiers with exact case-sensitive compares, and reserve case-insensitive compares for names the protocol defines as case-insensitive.

- **Rationale:** Comparing passwords and tokens must not leak their contents through timing, and a
  path must not match a differently cased path. The compare function is chosen deliberately for
  each field.
- **Evidence:**
  - `lib/strcase.c:113-117`: "Curl_timestrcmp() returns 0 if the two strings are identical. The time this function spends is a function of the shortest string, not of the contents." `lib/strcase.c:103-106`: `Curl_safecmp` is the case-sensitive, NULL-safe compare (area F).
  - `lib/vtls/vtls_config.c:163-176`: in one match function, `Curl_safecmp` for `CApath`/`CAfile`/`clientcert`/`key`, `curl_strequal` for `cipher_list`/`curves`/`cert_type`, and `!Curl_timestrcmp(c1->key_passwd, c2->key_passwd)`. `lib/vtls/vtls_scache.c:769-772`: `Curl_safecmp` for the client cert, `Curl_timestrcmp` for the key password (area E).
  - `lib/url.c:892-895`: connection reuse matches credentials through `Curl_creds_same` (area A), which compares user, password, bearer token and SASL fields with `Curl_timestrcmp` (`lib/creds.c:161-170`).
- **Check:** Any comparison of a password, token, key passphrase or user credential uses
  `Curl_timestrcmp` or a function built on it. File paths use `Curl_safecmp`/`strcmp`. A violation
  is `strcmp`/`curl_strequal` on a secret, or `curl_strequal` on a path.
- **Applies when:** Code that matches stored credentials or reuses authenticated state, such as a connection or session cache.
- **Don't apply when:** none
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### CURL-PRF-001: Give small per-call arrays (pollfds, pollset sockets) an inline or on-stack default capacity, and move to the heap only when it is exceeded.

- **Rationale:** Almost all transfers use one or two sockets, so the common case allocates nothing on each poll cycle. The array type records whether it was allocated, so cleanup frees only heap storage.
- **Evidence:**
  - `lib/select.h:104-118`: `EZ_POLLSET_DEF_COUNT 2` with `def_sockets[]`/`def_actions[]` inside `struct easy_pollset`; `lib/select.c:474-481`: `Curl_pollset_init` points at them; `lib/select.c:331-338`: `Curl_pollfds_cleanup` frees only when `allocated_pfds` (B).
  - `lib/multi.c:1544`, `:1557`, `:1571`: `NUM_POLLS_ON_STACK 10`, `struct pollfd a_few_on_stack[...]`, `Curl_pollfds_init(&cpfds, a_few_on_stack, ...)`; `lib/cshutdn.c:294`, `:300`, `:304`: the same (B).
  - `lib/connect.c:340-341`, `:371`: `CF_CONN_NUM_POLLS_ON_STACK 5` (C).
  - `lib/easy.c:611`, `:617`: `struct pollfd fds_on_stack[8]` passed to `Curl_pollfds_init` (A).
  - Out of the areas, `lib/cookie.c:1596-1607` uses the same shape for a match array (`NUM_ON_STACK 16`).
- **Check:** Arrays of pollfds or sockets built on every pass must start from inline or stack storage. Violation: a heap allocation per pass for an array that usually holds a handful of entries, or a free that does not skip the inline storage.
- **Applies when:** A hot path builds small, usually tiny, variable-length arrays.
- **Don't apply when:** Typical sizes are large or unpredictable; the inline buffer then only adds complexity.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### CURL-PRF-002: Make tracing cost nothing when it is off: wrap trace-only statements and variables in `VERBOSE()`/`NOVERBOSE()` or `#ifdef CURLVERBOSE`, and test the verbosity check before building a costly message.

- **Rationale:** Trace calls sit on every hot path (connect, send, recv, each writer). The per-area trace macros test verbosity before formatting, explicit checks guard messages that need extra work, and builds without verbose strings compile all of it away without warnings about variables left unused. CONNECTION-FILTERS.md states the aim.
- **Evidence:**
  - `lib/curl_setup.h:1642-1650`: `VERBOSE(x)` expands to `x` or `Curl_nop_stmt`, `NOVERBOSE(x)` the reverse, and `CURLVERBOSE` is defined with them.
  - `lib/curl_trc.h:152-161`: `CURL_TRC_M` and `CURL_TRC_CF` test `CURL_TRC_M_is_verbose` / `Curl_trc_cf_is_verbose` before calling the formatter; `lib/curl_trc.h:342-348`: the verbosity tests (F).
  - `docs/internals/CONNECTION-FILTERS.md:257-259`: traces "are normally not active and their execution is guarded so that they are cheap to ignore."
  - `lib/cf-socket.c:163` `VERBOSE(char buffer[STRERROR_LEN]);`, `:752-755` with `NOVERBOSE((void)ipaddress)`; `lib/connect.c:399-402`; `lib/cf-ip-happy.c:387`; `lib/connect.c:292` `if(Curl_trc_is_verbose(data))`; `lib/vdns/cf-dns.c:139`; `lib/vdns/asyn-thrdd.c:539`; `lib/cfilters.c:135` (C).
  - `lib/multi.c:167`, `lib/multi_ev.c:256`: `NOVERBOSE((void)lineno)` / `NOVERBOSE((void)cause)` before a trace (B).
  - `lib/http2.c:1112-1113`: frame printer under `#ifdef CURLVERBOSE`, again at `:2210`; `lib/http.c:388` `VERBOSE(const char *ongoing_auth = NULL);`, `:1093` `NOVERBOSE((void)code);` (D).
  - `lib/vtls/openssl.c:1882` `VERBOSE(unsigned long sslerr = ERR_get_error());`; `lib/vtls/openssl.c:4033-4036` and `:4655-4656`: verbose-only code under `#ifdef CURLVERBOSE` (E).
- **Check:** A trace message built with loops, dynbufs or extra queries sits behind a verbosity test; trace output goes through the trace macros, never `printf`; a variable used only in traces is declared in `VERBOSE()` or silenced with `NOVERBOSE((void)x)`. Violation: formatting a message on a hot path regardless of the trace setting, or a trace-only variable that warns in non-verbose builds.
- **Applies when:** Libraries with optional detailed tracing on hot paths, especially ones that must stay small in minimal builds.
- **Don't apply when:** Logging is always on and cheap.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-PRF-003: Reuse memory: `reset` keeps the allocation, emptied chunks go to a capped spare list or shared pool, buffers grow geometrically to their limit, and I/O buffers are sized to the protocol's natural unit.

- **Rationale:** Steady-state transfers then allocate almost nothing, while the caps keep idle memory bounded. Chunks sized to the protocol unit (16 KiB HTTP/2 DATA frames) and drawn from one pool per connection avoid per-stream allocation churn.
- **Evidence:**
  - `lib/curlx/dynbuf.c:123-136`: `curlx_dyn_reset` "Clears the string, keeps the allocation"; `lib/curlx/dynbuf.c:29`, `:88-104`: first allocation of 32 bytes, then doubling, capped at `toobig` (F).
  - `lib/bufq.c:250-260`: `Curl_bufq_reset` moves chunks to `spare`; `lib/bufq.c:328-354`: emptied head chunks go to the pool or spare list, or are freed when over the maximum or under `BUFQ_OPT_NO_SPARES`; `lib/bufq.c:187-199`: the pool keeps at most `spare_max` chunks; `docs/internals/BUFQ.md:177-184` gives the reason (F).
  - `lib/ptrarray.c:28`, `:73-79`: growth starts at 8 and doubles, with each step capped at `CURL_PTRARRAY_MAX_GROW` (F).
  - `lib/http2.c:58-80`: `H2_CHUNK_SIZE` 16K "fits H2 DATA frames well", pool spares sized for a full window; `lib/http2.c:180-182` and `:274-275`: connection queues and per-stream send buffers all draw from `stream_bufcp` (D).
  - `lib/http2.c:1872-1876`: flushing deferred during connect "so that the SETTINGS and other initial frames are sent together with the first request" (D).
  - `lib/multihandle.h:134-136` and `lib/multi.c:4126-4143`: the transfer download, upload and socket buffers are kept lazily in the multi handle and lent to one transfer at a time, reallocated only when a transfer needs a larger size (B).
- **Check:** For buffers used in loops, look for free-then-allocate each round where a reset would do, spare lists or pools with no cap, and magic buffer sizes with no tie to a protocol unit. Violation: `malloc(4096)` per frame, or a per-transfer buffer allocated for every transfer.
- **Applies when:** Long-running clients and servers with repeated similar workloads, or high-throughput multiplexed I/O.
- **Don't apply when:** Short-lived or memory-constrained processes, where retained spares cost more than allocation.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-PRF-004: Classify or map bytes with an irregular class through a constant 256-entry table indexed by `unsigned char`, never through locale-dependent `<ctype.h>` calls.

- **Rationale:** One load per byte, no branch chains, and behaviour that does not depend on the locale. For regular classes (digits, letters, hex) curl uses the comparison macros in `curl_ctype.h`, which are also locale-free; the tables cover classes and mappings that comparisons express badly.
- **Evidence:**
  - `lib/urlapi.c:523-526`: `invalid_host_char[256]`, rows commented with their byte ranges.
  - `lib/escape.c:47-51`: `hextable[256]` with `NOPE` and `_OK_` markers, used to decode and to decide what needs escaping (`lib/escape.c:182`).
  - `lib/curlx/base64.c:40`: `decodetable[256]`.
  - `lib/strcase.c:29` and `:51`: `Curl_touppermap` / `Curl_tolowermap`; `lib/strcase.h:35-39`: "Do not use toupper()/tolower() from <ctype.h>, whose behavior is altered by the current locale", indexing with `(unsigned char)in`.
  - `lib/curlx/strparse.c:167-173`: `curlx_hexasciitable` for hex digit values.
  - Search: no calls to `isalpha`, `isdigit`, `isspace`, `isalnum`, `isxdigit`, `toupper` or `tolower` in lib/. `lib/curl_ctype.h:36-44`: the replacement class macros are range comparisons.
- **Check:** In byte scanners and encoders, look for `<ctype.h>` calls and for long `if(c == 'a' || c == 'b' ...)` chains testing an irregular class. Where a table is used, check that the index is cast to `unsigned char`.
- **Applies when:** Byte-level scanners, encoders and decoders on request or response paths.
- **Don't apply when:** The character classes are Unicode-aware, or a class is a simple range that a comparison expresses clearly.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-PRF-005: Move data in runs: find the longest stretch that needs no change and copy or pass it in one call, and stage formatter output before appending it.

- **Rationale:** The fixed cost of each append or write (bounds check, growth, null-termination, callback) dominates when paid per byte. mprintf.c states this in a comment.
- **Evidence:**
  - `lib/mprintf.c:129-133`: 512-byte stage because "the dynbuf append overhead ... once per byte dominates formatting"; `lib/mprintf.c:662-692`: a block-output callback beside the byte callback; `lib/mprintf.c:694-699`: padding streamed from constant strings (F).
  - `lib/escape.c:179-201`: `curl_easy_escape` counts `nappend` unchanged bytes, then copies them with one `memcpy` (F).
  - `lib/escape.c:272-292`: `Curl_urldecode` copies up to the next `%` with `memchr` and `memcpy` (F).
  - `lib/urlapi.c:177-197`: `urlencode_str` scans a run of unchanged bytes, then makes one `curlx_dyn_addn` (F).
  - `lib/http_chunks.c:197-217`: chunk data is passed to the next writer as one piece per chunk, not byte by byte (D).
- **Check:** In encode, decode and format loops, look for a per-byte append or write call. Where most bytes pass through unchanged, a per-byte append is a deviation.
- **Applies when:** Encoders, decoders and formatters on request or response paths.
- **Don't apply when:** Inputs are tiny, or almost every byte changes.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-PRF-006: Cache an expensive, configuration-derived object in a shared handle, keyed by the configuration that produced it, with an expiry and an explicit list of conditions that disable caching.

- **Rationale:** Loading a CA bundle per connection is costly. The parsed store is reused while CAfile/CApath and the partial-chain setting match and the timeout has not passed, and is never cached when inputs (blobs, CRL files, native CA store, providers) make reuse unsafe.
- **Evidence:**
  - `lib/vtls/openssl.c:3323-3331`: `cache_criteria_met` lists the disqualifiers.
  - `lib/vtls/openssl.c:3193-3216`: `ossl_cached_x509_store_different` compares the stored configuration with the current one.
  - `lib/vtls/openssl.c:3180-3191`: expiry against `ssl_ca_cache_timeout`.
  - `lib/vtls/vtls_scache.c:1052-1053` and `:859-860`: the session cache keeps an age counter and evicts the oldest peer.
- **Check:** A shared cache records the inputs it depends on and refuses reuse when they differ or when the object has expired; the conditions that make an object uncacheable are listed in one place.
- **Applies when:** Costly setup that is identical across many connections or requests.
- **Don't apply when:** The inputs cannot be compared cheaply, or the object is not safe to share.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## DOC: Comments and documentation

### CURL-DOC-001: Write only C89 `/* */` comments and keep lines within 79 columns, enforced by checksrc.

- **Rationale:** The code base stays C89-clean, and narrow columns are easier to read and to view side by side, as CODE_STYLE argues. checksrc makes both mechanical.
- **Evidence:**
  - `docs/internals/CODE_STYLE.md:64-65`: "**//** comments are not allowed ... We use only /* comments */"; `:73`: "Source code in curl may never be wider than 79 columns".
  - `scripts/checksrc.pl:167`: `CPPCOMMENTS` "// comment detected"; `:29` `$max_column = 79`; `:600-604`: `LONGLINE`, exempting lines that contain ` https://`; `:164-165`: spaces inside the comment delimiters (G).
  - `lib/Makefile.am:152-153` and `CMakeLists.txt:567`: checksrc targets; `.github/workflows/checksrc.yml:46` runs it in CI (G).
  - Search: no `//` comments in `lib/**/*.[ch]` or `include/curl/` (all hits are `scheme://` inside block comments or strings), across areas A to F. Lines over 79 columns: 13, nearly all long URLs inside comments (for example `lib/vtls/openssl.c:2880`, `lib/netrc.c:49`); the rest are in Windows or non-OpenSSL backends.
- **Check:** Run checksrc. Violation: a `//` comment, or a line over 79 columns that is not a URL.
- **Applies when:** C code that targets old compilers, or teams that review in split views.
- **Don't apply when:** C99-or-later codebases with different line-length norms.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### CURL-DOC-002: Document internal interfaces where they are declared: above each prototype give its contract (parameters, every return code, out-parameter values, ownership, locking, meaning of 0 or NULL), comment each struct field, and comment each state-enum value.

- **Rationale:** There is no separate internal API reference; the header is the contract other modules read. Callers of non-blocking APIs need to know which codes mean "pending" and what they must release; field comments carry units and invariants the types cannot express; state comments let a reader follow a state machine without reading its implementation.
- **Evidence:**
  - `lib/url.c:131-141`: `get_protocol_family()` header with "Parameters:" and `[in]`, plus "Returns"; `lib/url.c:2291-2298`: list of possible return codes; `lib/urldata.h:951-953`: field comments with units ("in milliseconds", "number of seconds"); `lib/api.h:147-148` (A).
  - `lib/multiif.h:84-100`: borrow API with `@param`, every return code and the pointer-validity rule; `lib/transfer.h:40-51`; `lib/request.h:161-175` (B).
  - `lib/vdns/hostip.h:90-96`: `Curl_resolv` returns OK (`*pdns` set, must be unlinked), AGAIN (`presolv_id` valid), other (`*pdns` NULL); `lib/cfilters.h:604-618`: "Return CURLE_AGAIN iff blocked"; `lib/cfilters.h:333-339`: ownership and return of `Curl_conn_cf_discard`; `lib/connect.h:85-88` (C).
  - `lib/dynhds.h:57-60`: "0 for UINT32_MAX"; `:88-89`: "Does *not* check for duplicate names"; `lib/http_chunks.h:114-131`: `@param` block, and `:42-50` onward a comment on each `ChunkyState` value; field comments `lib/http2.c:96-104`, `lib/headers.h:31-38`, `lib/dynhds.h:46-50` (D).
  - `lib/vtls/vtls_scache.h:52-63`: `@param` list; `:137-146`: "Does NOT need locking", "Takes ownership of `sdata` and `sobj` regardless of return code"; `lib/vtls/vtls.h:173-180`: each return case for channel binding; `lib/vtls/vtls.c:145-150`: `@retval` (E).
  - Search: `@param` appears in 17 of 189 lib/ headers, mostly newer subsystem headers (cfilters.h, multiif.h, transfer.h, request.h, sendf.h, vtls_scache.h); older headers use plain prose comments.
- **Check:** Every non-trivial exported internal function has a comment at its prototype naming its return values and any ownership, locking or NULL rules; struct members have trailing comments, numeric and time members with their unit. Violation: an exported function whose only documentation is its name, documentation only at the definition, or a timeout field with no unit. Judge new code against the `/** @param */` style of the newer headers; older headers are less uniform.
- **Applies when:** Multi-module codebases documented in place rather than by a generated reference.
- **Don't apply when:** Trivial accessors, where the comment would only repeat the name.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### CURL-DOC-003: Cite the RFC section, CVE or issue number in the comment beside code whose behaviour a standard or past bug dictates, and say so when the code departs from the standard on purpose.

- **Rationale:** Readers can check the code against the specification without leaving the file, deliberate leniency is marked as a choice, and odd-looking workarounds and security choices are not "simplified" away so that the bug returns.
- **Evidence:**
  - `lib/cfilters.c:766-778`: pollset gating, "See #21671"; `lib/cfilters.h:620-622`: "See #10336"; `lib/cf-setup.c:276-280`: "See #22225"; `lib/vdns/hostip.c:712`: "RFC 7686"; `lib/vdns/cf-dns.c:309` and `:314`: "HEv3 section 4.2"; `lib/vdns/asyn-thrdd.c:805-809`: glibc bug URL (C).
  - `lib/http.c:1236-1251`: RFC 7231 section 6.4.2 quoted for 301 POST-to-GET, with why curl departs; `lib/http.c:3466-3475`: RFC 9112 ch. 6.1; `lib/content_encoding.c:903-910`: RFC 9112 quoted, and `:917` "Ignore duplicates. See #13451."; `lib/http2.c:1493-1497`: RFC 7540 section 8.2; `lib/http.c:4142-4143`: "RFC 9112 requires a single space ... but the browsers do not"; `lib/http2.c:85`: "See #10988"; `lib/http.c:2270`: "See issue #13229" (D).
  - `lib/vtls/hostcheck.c:55-56`: RFC6125 section 6.4.3; `lib/vtls/vtls_scache.c:1020-1021`: RFC 8446 C.4; `lib/vtls/openssl.c:3827`: "mitigate CVE-2010-4180"; `lib/vtls/openssl.c:3998`: "See: #11800" (E).
  - `lib/cw-out.c:427`: "See issue #13337"; `lib/multi.c:2785`: "See #21547"; `lib/conncache.c:1047`: "RFC 9112, section 9.2" (B).
  - `lib/parsedate.c:32-35`: the RFC 2616, 822 and 850 date formats (F).
- **Check:** Protocol-decision branches, security fixes and platform or interoperability workarounds carry a spec section, CVE or issue reference, or an equally specific explanation. Violation: an unexplained special case for a status code, header or platform.
- **Applies when:** Long-lived code implementing published protocols, with a public issue tracker.
- **Don't apply when:** The reason is obvious from the code, or the format is internal with no external specification.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### CURL-DOC-004: Explain each cross-file subsystem and each reusable data-structure module in a design document `docs/internals/<NAME>.md`, and keep it in step with the code.

- **Rationale:** Cross-cutting design (writer phases, transfer ids, timekeeping, event handling, filter chains, the TLS session cache) does not fit in any one function's comment, and building blocks (dynbuf, bufq, llist, hash) are learned once and used the same way everywhere. The document gives the why and the rules contributors must keep; the header holds the per-function contract.
- **Evidence:**
  - B: `docs/internals/CLIENT-WRITERS.md:100-103` states the phase-insertion rule that `lib/sendf.c:382-393` implements; `docs/internals/MID.md:21-24`, `docs/internals/TIME-KEEPING.md:33-36`, `docs/internals/MULTI-EV.md:125`.
  - C: `docs/internals/CONNECTION-FILTERS.md:370-372` states the `Curl_cfchain_*`/`Curl_conn_*` split visible at `lib/cfilters.h:380-398`; `docs/internals/PEERS.md` exists for `lib/peer.c`.
  - E: `docs/internals/TLS-SESSIONS.md:100-117` ("Put, Take and Return") and `:121-128` (privacy and security of persisted keys); `lib/vtls/vtls_scache.c:1015-1026` implements the documented return rule.
  - F: one section per function in `docs/internals/DYNBUF.md:18` onward, `docs/internals/LLIST.md:93` onward, `docs/internals/HASH.md:17` onward; `docs/internals/BUFQ.md`, `BUFREF.md`, `SPLAY.md`, `UINT_SETS.md`, `STRPARSE.md`, `CURLX.md`, `THRDPOOL-AND-QUEUE.md` also exist.
  - No HTTP document exists (`docs/internals/` has 28 files, none for http.c, http1.c or http2.c), so "each subsystem" holds for the cross-file mechanisms and utility modules, not for every protocol layer.
  - Drift an auditor should expect: `docs/internals/BUFQ.md:23-24` says `pnwritten` is set to -1, but it is a `size_t` (`lib/bufq.h:165-167`); `docs/internals/DYNBUF.md:24-27` says hitting the limit returns `CURLE_OUT_OF_MEMORY`, the code returns `CURLE_TOO_LARGE` (`lib/curlx/dynbuf.c:84-86`); `docs/internals/HASH.md:20-23` gives `size_t slots` against `uint16_t` in `lib/hash.h:70-73`; `docs/internals/LLIST.md:159-162` documents `Curl_node_uremove`, which no longer exists in lib/.
- **Check:** A mechanism whose rules span files, or a building-block module used across the library, has an internals document; its function signatures and stated rules match the header and the code. Missing documents and mismatches are findings.
- **Applies when:** A subsystem's correctness depends on conventions that span files, or internal libraries are used by many contributors.
- **Don't apply when:** The module is small and self-contained; a header comment is enough.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-DOC-005: Keep TODO and FIXME notes out of the source and record them in the documentation instead.

- **Rationale:** TODO comments in source rot unseen; a central list (`docs/TODO.md`) can be read, discussed and pruned.
- **Evidence:**
  - `scripts/checksrc.pl:629-632`: warning `FIXME` on `FIXME|TODO`, message "Avoid $2 comments. Add to documentation instead"; `scripts/checksrc.pl:176` lists it (G).
  - `docs/TODO.md` exists as the central list.
  - Search: 0 occurrences of `TODO` or `FIXME` as words in `lib/`, `include/` and `src/`, covering areas A to F.
- **Check:** Grep source files for TODO and FIXME; any hit is a violation.
- **Applies when:** The project keeps a maintained backlog or TODO document.
- **Don't apply when:** There is no other place to record follow-ups; banning the comment then just loses the information.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

## TST: Testing and debug support

### CURL-TST-001: Tag every function that has a unit test with `@unittest NNNN` in its comment, and make a file-static function testable by declaring it with the `UNITTEST` storage macro (static unless `UNITTESTS`) and a prototype directly above the definition; put test-only helpers under `#ifdef UNITTESTS`, and let a script check the tags against the tests.

- **Rationale:** Internal helpers can be tested directly while staying `static` in the shipped library,
  so the release ABI does not grow to suit tests. The tag tells whoever edits a function which test pins
  its behaviour, and a script keeps the link between code and tests correct in both directions.
- **Evidence:**
  - `lib/curl_setup.h:1555-1559`: `#ifdef UNITTESTS` / `#define UNITTEST` / `#else` / `#define UNITTEST static`.
  - `tests/unit/README.md:107-109`: replace `static` with `UNITTEST` and provide a prototype immediately
    above; `:123-126` the function "must have the `@unittest` tag"; `:128-131` the build generates
    `lib/unitprotos.h` from the `UNITTEST` functions.
  - `scripts/unittested:55`, `:143`, `:163`, `:195`: collects tags, reports tagged functions missing from
    the unit tests, tags naming a test that does not use the function, and functions used by unit tests
    that are "not tagged"; run by every unit-test build (`tests/unit/Makefile.am:81-82`, `:88`;
    `tests/unit/CMakeLists.txt:63-70`).
  - `lib/progress.c:34-38` (area B): `@unittest 1636`, `UNITTEST` prototype, then definition of
    `time2str`; `lib/progress.c:127-133` the same for `pgrs_speedcheck` (`@unittest 1606`).
  - `lib/connect.c:165-170` (area C): `@unittest 1303`, `UNITTEST` prototype and definition of
    `timeleft_now_ms`; same shape at `lib/cf-socket.c:96-101` and `lib/vdns/dnscache.c:61-65`.
  - `lib/urlapi.c:122-130`, `lib/hash.c:86-91`, `lib/splay.c:177-186`, `lib/llist.c:65-73` (area F): tag,
    prototype, definition.
  - `lib/parsedate.c:128-131`: `@unittest 4781` then `checkday`; `tests/unit/unit4781.c:252` calls it.
  - Test-only helpers under `#ifdef UNITTESTS`: `lib/dynhds.c:250-367` (area D), `lib/llist.c:217-229`,
    `lib/uint-bset.c:73-80`, `lib/ptrarray.c:46-60`, `lib/thrdqueue.c:389-398` (area F).
  - Tags on non-static internal functions too: `lib/url.c:149`, `:222`, `:1637` (area A, `@unittest 1620`);
    `lib/multi.c:908`, `:932` and `lib/sendf.c:580` (area B); `lib/http1.c:36`, `lib/http.c:212`,
    `lib/http2.c:2922` (area D); `lib/vtls/vtls.c:295`, `lib/vtls/vtls_config.c:111`,
    `lib/vtls/vtls_scache.c:363`, `lib/vtls/hostcheck.c:122` (area E); `lib/hash.c:250-251`.
  - `lib/select.c:472-473`: one function carrying two tags (`1693`, `2606`).
  - `tests/test-linter.pl:212-213`: a unit test that "uses no private functions or structs" is flagged.
  - Searches over `lib/`: 342 `@unittest` tags in 78 files; `UNITTEST`-qualified definitions in 30 files.
  - Exceptions: a test-only accessor that must be reachable from other files is a plain
    `Curl_` function under `#ifdef UNITTESTS` rather than `UNITTEST` (`lib/splay.c:32-40`,
    `lib/u8_strset.c:192-198`); a provider table drops `const` under `UNITTESTS` so a test-only setter
    can swap entries (`lib/cf-ip-happy.c:64-68`, `:98-112`).
- **Check:** Every function a unit test calls carries an `@unittest NNNN` tag naming a test that uses it
  (`scripts/unittested` checks this mechanically). A file-static function a test needs is declared
  `UNITTEST` with its own prototype directly above, not given a header prototype. Violations: a
  function made non-static or exported in a header only for a test; a test that `#include`s a `.c` file
  to reach statics; test-only helpers compiled into normal builds.
- **Applies when:** A C library wants unit tests of internal helpers without widening its exported
  interface.
- **Don't apply when:** The language has module-private test access (Rust `#[cfg(test)]`, Go package
  tests, package-private or friend visibility), or tests only exercise the public API.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-TST-002: Give debug builds environment-variable hooks (`CURL_DBG_*` and similar) that force rare conditions, inject faults or fix time and entropy; put every hook under `#ifdef DEBUGBUILD`, parse numeric values with a bounded `curlx_str_number`, and list the variables in `libcurl-env-dbg.md`.

- **Rationale:** Short sends, partial writes, slow or failed resolves, failed thread starts and
  time-dependent output are hard to provoke from a test server. A hook in the code makes them routine
  to test, while compiling the hooks out keeps production builds free of test back doors.
- **Evidence:**
  - `docs/libcurl/libcurl-env-dbg.md:20-24`: these variables are "only recognized and used if libcurl
    was built 'debug enabled'", never for production; one heading per variable (e.g. `:128`
    `CURL_SMALLSENDS`).
  - `lib/getinfo.c:257-283` (area A): under `DEBUGBUILD`, `CURL_TIME` and `CURL_DEBUG_SIZE` override
    measured info values, bounded by `TIME_T_MAX` / `LONG_MAX`; `lib/getinfo.c:445-469` the same for the
    `*_TIME_T` items. `lib/easy.c:211-214`: `CURL_GLOBAL_INIT` makes init allocate a deliberate leak.
  - `lib/multi.c:270-283`, `lib/request.c:197-211`, `lib/sendf.c:243-246`, `lib/cshutdn.c:410-419`
    (area B): `CURL_DBG_MAX_TOTAL_CONNECTIONS`, `CURL_SMALLREQSEND` (short first send),
    `CURL_DBG_SUPPRESS_CONNECT_HDS`, `CURL_GRACEFUL_SHUTDOWN`, each inside `#ifdef DEBUGBUILD`.
  - `lib/cf-socket.c:822-855` (area C): `CURL_DBG_SOCK_WBLOCK`, `_WPARTIAL`, `_RBLOCK`, `_RMAX`,
    `_CONNECT_WAIT_MS`, each bounded (100 for percentages); used at `:1840-1857` and `:1909-1924` to
    simulate EWOULDBLOCK and partial I/O; `:492-497` `CURL_DBG_SOCK_FAIL_IPV6`. `lib/cfilters.c:1050-1063`
    `CURL_SMALLSENDS`. `lib/vdns/asyn-thrdd.c:169-190` resolver delay and failure; `lib/vdns/hostip.c:716-725`
    `CURL_DBG_RESOLV_FAIL_IPV6`; `lib/vdns/cf-dns.c:76-86`; `lib/cf-https-connect.c:502-507`.
  - `lib/http.c:3065-3068`, `:3427-3429` (area D): `CURL_ALTSVC_HTTP` / `CURL_HSTS_HTTP` lift the
    HTTPS-only restriction only in `DEBUGBUILD`.
  - `lib/rand.c:90-111`, `lib/curl_trc.c:700-707`, `lib/thrdpool.c:334-343` with `:173-179` (area F):
    `CURL_ENTROPY` seeds a deterministic sequence; `CURL_DEBUG` overrides the trace config;
    `CURL_DBG_THRDPOOL_FAIL_STARTS` fakes failed thread starts.
  - Tests use them (area G): `tests/data/test363:55-57` `CURL_SMALLREQSEND` / `CURL_SMALLSENDS`;
    `tests/data/test2209:27` `CURL_DBG_SOCK_WPARTIAL=50`; `tests/data/test300:32-33` `CURL_BUFFERSIZE`
    (a tool-side hook, `src/config2setopts.c:933-934`, also debug-only).
  - `CMakeLists.txt:265`: a debug-enabled build warns "insecure, do not use in production".
  - Searches: `lib/` has 64 `getenv("CURL_...")` call sites naming 41 variables. A preprocessor-stack
    scan found 48 sites directly under a `DEBUGBUILD` condition and 12 more under macros defined only in
    debug builds (`CURL_GSS_STUB`, `lib/curl_gssapi.c:32-50`; `CURL_MEMDEBUG` / `USE_FAKE_GETADDRINFO`,
    `lib/curl_setup.h:1374-1376`). The remaining sites are `CURL_SSL_BACKEND` (a documented user feature,
    `lib/vtls/vtls.c:764`), a companion `CURL_ENTROPY` test in `lib/rand.c:154`, and two LDAP traces
    (out of scope). 82 test files set one of the library's debug variables in `<setenv>`; 155 require
    the `Debug` feature.
  - Exception: the document is the intended single list but lags slightly: 36 of the 40 debug-only names
    have a heading; `CURL_DEBUG_VERSION`, `CURL_GLOBAL_INIT`, `CURL_HTTPSIG_CREATED` and
    `CURL_STUB_GSS_CREDS` do not. `lib/hsts.c:48` and `lib/altsvc.c:51` widen the gate to
    `DEBUGBUILD || UNITTESTS` so unit tests can fix the clock.
- **Check:** Every `getenv` in library code is either a documented user-facing variable or sits inside
  a `DEBUGBUILD` (or debug-derived) guard; numeric values go through `curlx_str_number` with an upper
  bound; the variable has an entry in the debug-variables document. Violations: a test switch active in
  release builds, an unbounded `atoi`-style read, an undocumented hook.
- **Applies when:** The code handles partial I/O, timeouts, clocks, randomness or resource failures that
  a test server cannot reliably provoke, and a separate debug build is run by the test suite.
- **Don't apply when:** The condition can be produced through injected interfaces (fake sockets,
  clocks) or a test server without touching production code; or production configuration, which must
  not travel through hidden environment variables.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-TST-003: Trace through the per-component macros (`CURL_TRC_CF`, `CURL_TRC_M`, `CURL_TRC_READ`, `CURL_TRC_WRITE`, `CURL_TRC_DNS`, `CURL_TRC_SSLS`, ...), never through plain `infof` or `printf`, and write an outcome trace as `name(args) -> result[, outputs]`.

- **Rationale:** Each component can be switched on at run time on its own (`--trace-config`,
  `curl_global_trace()`), so users and tests see one subsystem's inputs and results without drowning in
  the rest; the macro tests the component's level before formatting anything. A fixed
  `name(args) -> result` shape makes multi-layer logs readable and comparable.
- **Evidence:**
  - `lib/curl_trc.h:152-170` (area F): each macro is `do { if(<component>_is_verbose) Curl_trc_...(...); }
    while(0)`; `lib/curl_trc.c:206-212` one `struct curl_trc_feat` per component, named for selection.
  - `docs/libcurl/curl_global_trace.md:68-158`: one heading per trace component (`tcp`, `ssl`, `http/2`,
    `dns`, `multi`, `read`, `ssls`, `write`, ...); `docs/internals/CONNECTION-FILTERS.md:256-266` filters
    use `CURL_TRC_CF`, guarded so it is inactive unless enabled with `--trace-config`.
  - `lib/sendf.c:447-448`, `lib/sendf.c:1145-1146`, `lib/transfer.c:747-748` (area B):
    `client_write(type=%x, len=%zu) -> %d`, `cr_lc_read(len=%zu) -> %d, nread=%zu, eos=%d`,
    `xfer_write_resp(len=%zu, eos=%d) -> %d`; `lib/multi.c:168` `CURL_TRC_M` on each state change.
  - `lib/connect.c:382` and `lib/cf-ip-happy.c:803` (area C): `Curl_conn_connect(block=%d) -> %d, done=%d`,
    `shutdown -> %d, done=%d`.
  - `lib/http2.c:2251-2252`, `:2064-2072`, `:1799`; `lib/content_encoding.c:929-931`;
    `lib/headers.c:424-425` (area D): `[%d] submit -> %d, %zu`, `cf_recv(len=%zu) -> %d, %zu, ...`,
    `added %s decoder %s -> %d`.
  - `lib/vtls/openssl.c:591-592`, `:620-621` (area E): `ossl_bio_cf_out_write(len=%d) -> %d, %zu` on every
    BIO write and read; `lib/vtls/vtls_scache.c:790`, `:1058` `CURL_TRC_SSLS` for session-cache decisions.
  - Searches over `lib/`: `CURL_TRC_CF` 586 uses, `CURL_TRC_M` 94, `CURL_TRC_DNS` 39, `CURL_TRC_WRITE` 31,
    `CURL_TRC_READ` 28, `CURL_TRC_SSLS` 16. About 233 of the 926 trace calls contain the `-> ` outcome
    form; the rest are progress messages, so the form is required only where a trace reports a result.
  - Compiling traces out when verbose output is disabled is CURL-PRF-002.
- **Check:** Diagnostic output in library code goes through a component trace macro (plain
  `printf`/`fprintf` is also banned by checksrc). A trace that reports a function's outcome names the
  function and its key arguments, then `-> ` and the result code, then any out-values. Violations: an
  unconditional debug print, a new filter or reader/writer whose exit traces omit the result, or a new
  subsystem logging through a generic `infof` that cannot be selected on its own.
- **Applies when:** A layered library runs inside other programs, so logs are the main debugging tool
  and users need to enable one area at a time.
- **Don't apply when:** A small program where a debugger is enough, or a single-component system with
  no need for selective tracing.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-TST-004: Run the source style checker automatically on every debug-build `make`, and make it exit non-zero on any finding.

- **Rationale:** Style faults are caught by the developer's normal build before review, so reviewers
  comment only on what the tool cannot see.
- **Evidence:**
  - `lib/Makefile.am:155-162`: outside CI and when `DEBUGBUILD` is set, `CHECKSOURCES = checksrc`
    (`:158`), a prerequisite of `all-local` (`:162`); comment `:157` "for debug builds, we scan the
    sources on all regular make invokes".
  - `tests/unit/Makefile.am:84-89`: the unit-test build runs checksrc on its sources as part of
    `all-local`.
  - `scripts/checksrc.pl:1280-1289`: prints the totals and `exit 5` on any error or warning.
  - `docs/internals/CODE_STYLE.md:17-20`: checksrc runs "by default by the build system when built after
    `./configure --enable-debug`".
  - `.github/workflows/checksrc.yml:45-46`: CI runs `scripts/checksrc-all.pl`.
  - `docs/CODE_REVIEW.md:50-51`: "Only leave remarks on style deviation once checksrc does not find
    anymore."
- **Check:** There is a project source checker, a developer build runs it without a separate command,
  and a finding fails the build or CI. A linter that only runs on request falls short.
- **Applies when:** The project has written style rules a script can check.
- **Don't apply when:** The checker is slow or noisy enough that wiring it into every build drives people
  to disable it.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TST-005: Suppress a checker warning only inline, naming the warning and a counted number of occurrences, and treat a suppression that suppresses nothing as an error.

- **Rationale:** A counted inline suppression sits next to the code it excuses and covers exactly the
  intended instances, so a blanket disable cannot hide later faults; reporting unused suppressions
  stops the exceptions from going stale when the code changes.
- **Evidence:**
  - `docs/internals/CHECKSRC.md:178-186`: `/* !checksrc! disable LONGLINE 1 */`, used "to make sure only
    the exact intended instances are ignored"; `:189-192` directory-wide ignore files are "a method we
    have transitioned away from".
  - `scripts/checksrc.pl:463-470`: re-enabling a warning that was never triggered reports UNUSEDIGNORE
    "No warning was inhibited!"; `:451-460` the end-of-file check reports unused ignores; `:506-509`
    disabling an already disabled warning is a BADCOMMAND.
  - Inline suppressions in production code, one line each: `lib/curl_addrinfo.c:563` (area C,
    `BANNEDFUNC 1` before `freeaddrinfo`); `lib/vtls/vtls_scache.c:97` (area E, `BANNEDFUNC 1` before
    freeing a `realpath()` result); `lib/mprintf.c:818` and `lib/curlx/timeval.c:269` (area F, the one
    `snprintf` and `gmtime` calls the wrappers must make).
  - Search over `lib/` and `include/`: 42 inline suppressions; 40 have count 1, one has count 4
    (`lib/vtls/rustls.c:117`) and one uses `all` (`lib/vtls/cipher_suite.c:159`, a data table).
    `.checksrc` directory files exist only outside the library (`src/`, `scripts/`, `docs/examples/`,
    `tests/server/` and others); `lib/` and `include/` have none.
- **Check:** Look at how code silences its linters. Blanket file- or directory-level disables in core
  code, or suppressions with no warning name or count, violate the rule; so does a project linter that
  does not report unused suppressions.
- **Applies when:** A project-specific checker with known false positives is enforced in the build or CI.
- **Don't apply when:** The tool cannot detect unused suppressions; counting still helps, but the second
  half cannot be enforced.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### CURL-TST-006: Give the source checker its own regression test whose input breaks every rule at least once and whose output is compared exactly.

- **Rationale:** A regex-based checker breaks silently when edited; a test that triggers each warning
  pins both detection and message text, including the suppression path.
- **Evidence:**
  - `tests/data/test1185:14-15`: runs `checksrc.pl` with two extra banned names on a generated file.
  - `tests/data/test1185:21-22`: the input says "Violate each rule at least once."
  - `tests/data/test1185:81`: the input includes a counted inline suppression, so the ignore path is
    tested.
  - `tests/data/test1185:110`: expected stdout lists exact `file:line:col: warning: ... (LONGLINE)` lines;
    `:253-254` expects "checksrc: 3 errors and 45 warnings" and one suppressed.
- **Check:** For each in-house linter or source generator, look for a test that feeds it known-bad input
  and compares its output. A custom checker with no test is a violation.
- **Applies when:** The project writes its own linters or source generators.
- **Don't apply when:** The checker is a third-party tool tested upstream.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TST-007: Write each test case as one declarative data file (server reply, command, expected request bytes, output, exit code) that is valid XML and carries a `<keywords>` section.

- **Rationale:** One file holds the whole scenario, so tests are easy to copy and review; the harness can
  verify every side (what curl sent, received, wrote and returned); keywords let people run or skip whole
  classes of tests.
- **Evidence:**
  - `docs/tests/FILEFORMAT.md:14-15`: test data files "are syntactically valid XML"; `:260-264`
    `<keywords>` are used for choosing or skipping classes of tests.
  - `tests/data/test1:4-7` keywords; `:10-25` `<reply>`; `:27-37` `<client>` with the command; `:40-46`
    the exact expected request in `<protocol>`.
  - `tests/runtests.pl:1116-1117`: a test "missing the <keywords> section!" is not run.
  - `tests/test-linter.pl:241-242`: reports a file that "lacks <xml> tag"; `:275` a libtest test without
    the `libtest` keyword; `:420` a name over 70 characters.
  - `.github/workflows/checksrc.yml:185`: CI runs `xmllint` on every file with an XML prolog.
  - Searches: all 2,239 `tests/data/test*` files have the XML prolog and a `<keywords>` section; 1,682
    have a `<protocol>` section.
- **Check:** Integration tests are data files carrying the expected wire bytes, not scattered assertions in
  code, and the file format is linted for structure and mandatory metadata.
- **Applies when:** The system under test is a client or server with observable protocol traffic.
- **Don't apply when:** The behaviour is mostly internal computation, better served by unit tests.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TST-008: Never hard-code ports, paths or the test number in a test; use the harness variables (`%HOSTIP`, `%HTTPPORT`, `%LOGDIR`, `%TESTNUMBER`, ...).

- **Rationale:** Test servers run on random ports, so several runs can share a machine and avoid clashes
  with real services; variables keep each test independent of where and in which order it runs.
- **Evidence:**
  - `docs/tests/TEST-SUITE.md:82-85`: "All tests must be written to use the suitable variables instead of
    fixed port numbers".
  - `tests/data/test1:35`: `http://%HOSTIP:%HTTPPORT/%TESTNUMBER`; `:41-42` the expected request uses the
    same variables.
  - `tests/data/test300:37` `%HTTPSPORT`; `tests/data/test1700:51` `%HTTP2PORT`.
  - `docs/tests/FILEFORMAT.md:209`, `:224`: `%LOGDIR` and `%SRCDIR` for paths.
  - `tests/servers.pm:2942-2951`: `subvariables` substitutes the live server ports into the test.
  - Searches: 1,893 of 2,239 test files use `%TESTNUMBER`. 11 contain a literal `localhost:NNNN` or
    `127.0.0.1:NNNN`; in each it is a fake address remapped onto the harness server
    (`127.0.0.1:9000:%HOSTIP:%HTTPPORT`, `--connect-to`) or URL data under test, never a server port.
- **Check:** Grep tests for literal port numbers, absolute paths and hard-coded test IDs; each is a
  violation unless it is input data that the harness redirects or the code under test parses.
- **Applies when:** Tests start local servers or share a machine with other jobs.
- **Don't apply when:** Tests run in isolated containers with fixed, reserved ports.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TST-009: In debug builds, route every allocation, free, socket, address lookup and FILE operation through logging wrappers that record the source location, and fail any test that leaks, double-frees or leaves a descriptor open.

- **Rationale:** Every test run doubles as a leak test at no extra effort, and a failure names the exact
  line that acquired the leaked resource.
- **Evidence:**
  - `lib/curl_setup.h:1374-1376` (area A): `DEBUGBUILD` defines `CURL_MEMDEBUG`; `:1456-1464` `sclose`,
    `CURL_GETADDRINFO`, `CURL_FREEADDRINFO`, `CURL_SOCKET` map to `curl_dbg_*` with `__LINE__, __FILE__`;
    `:1503-1511` `curlx_malloc`/`calloc`/`realloc`/`free`/`strdup` do the same.
  - `lib/curl_addrinfo.c:537-552` and `:569-590` (area C): `curl_dbg_freeaddrinfo` / `curl_dbg_getaddrinfo`
    "strictly for memory tracing", logging `ADDR file:line` records.
  - `lib/memdebug.c:231` (area G): `MEM file:line malloc(size) = ptr`; `:371` free; `:402` `FD ... socket()`;
    `:481` `FILE ... fopen(...)`; `:51-53` the functions "are meant to remain" simple, with analysis done
    by scripts over the log.
  - `tests/memanalyzer.pm:142` "Memory freed twice"; `:348` parses `ADDR` records; `:390` "Leak detected";
    `:405` open file descriptor; `:411` open FILE handles.
  - `tests/runtests.pl:1765-1788`: when the build tracks memory, each test's log is analysed and any
    finding fails the test ("memory FAILED").
  - `docs/tests/TEST-SUITE.md:157-160`: memory is checked "IF curl has been built with the `DEBUGBUILD`
    define set"; `:162-164` valgrind is added when found.
  - Exception: `lib/memdebug.c:55` warns against multi-threaded test programs; such tests opt out with
    `option="no-memdebug"` (`tests/runtests.pl:1769`).
- **Check:** The debug build records allocation and resource events with call sites, library code
  acquires resources only through the wrapped names (a bare `malloc` or `socket` escapes the log), and
  every test run checks the record automatically. Relying on occasional manual sanitizer runs falls
  short.
- **Applies when:** A C library manages its own resources and has a regression suite.
- **Don't apply when:** Sanitizers or a garbage-collected runtime already cover this in every CI run and
  the extra logging adds nothing.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### CURL-TST-010: Torture-test error handling by re-running each test once per allocation, failing allocation N on run N, and require a clean error exit with no leak or crash.

- **Rationale:** Out-of-memory paths are rarely run by ordinary tests. Systematic fault injection at every
  allocation proves each failure is reported and unwound without leaks or crashes.
- **Evidence:**
  - `tests/runner.pm:515`: `torture` counts operations from the memory log (`:530`), then for each N sets
    `CURL_MEMLIMIT=N` (`:580`); fails on a crash or signal (`:623`) or any memory finding (`:637`).
  - `lib/memdebug.c:187`: `countcheck` returns failure when the countdown reaches zero, logs `LIMIT` with
    the call site (`:194`) and sets `errno = ENOMEM` (`:201`).
  - `src/tool_main.c:127` and `tests/libtest/first.c:141`: both test programs read `CURL_MEMLIMIT`.
  - `docs/runtests.md:292-296` the `-t` option; `docs/tests/CI.md:64-65` torture tests run in CI.
  - `tests/data/test590:30-32`: a test opting out with `!torture` states why ("far too slow for torture
    runs").
  - `tests/unit/unit3307.c:72`: a unit test arms `curl_dbg_memlimit(0)` at a chosen point to test one
    specific failure path.
- **Check:** There is a way to make the Nth allocation (or resource acquisition) fail on demand, the whole
  suite is run through it regularly, and tests excluded from it say why.
- **Applies when:** A library promises to survive allocation failure and return an error.
- **Don't apply when:** The program aborts on out-of-memory by policy.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TST-011: Keep cross-file consistency checks (headers against docs, build options against code, symbol lists) as ordinary numbered test cases.

- **Rationale:** Anything that must agree across files (error codes and their docs, option tables,
  type-check macros, symbol versions) drifts unless a test fails; putting the checks in the normal suite
  means every developer and CI run executes them.
- **Evidence:**
  - `tests/data/test1165:12`, `:16`: "Verify configure.ac and source code CURL_DISABLE_-sync", run as
    `test1165.pl`.
  - `tests/data/test1119:12`, `:16`: symbols-in-versions agrees with the headers.
  - `tests/data/test1477:11`, `:15`: error codes in headers agree with `libcurl-errors.3`.
  - `tests/data/test745:13`, `:17`: `typecheck-gcc.h` agrees with `curl.h`.
  - Search: 17 of the `tests/test*.pl` scripts compare two sources of the same fact (1013, 1022, 1119,
    1135, 1139, 1165, 1167, 1175, 1177, 1222, 1276, 1477, 1486, 1488, 1544, 745, 971), each driven by a
    test data file of the same number; others (1140, 1173, 1275) lint a single source.
- **Check:** List the facts duplicated across code, build files and docs; each should be covered by an
  automated check that runs with the normal tests.
- **Applies when:** A project keeps parallel lists (docs, tables, bindings) in sync by hand.
- **Don't apply when:** The duplicate is generated from a single source at build time.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### CURL-TST-012: Replay the existing test suite through alternate API drivers (the event-based socket API, duplicated handles) instead of writing separate tests for them.

- **Rationale:** Several API styles must behave identically; driving the whole suite through each one
  finds divergences without duplicating thousands of tests.
- **Evidence:**
  - `docs/runtests.md:128-132`: `-e`/`--test-event` makes curl drive transfers with the event-based API;
    `:302-305` `--test-duphandle` duplicates the easy handle and uses the duplicate.
  - `docs/tests/TEST-SUITE.md:65-66`: event-based transfers "should work exactly the same"; `:73-78`
    duphandle mode confirms `curl_easy_duphandle()` copies everything.
  - `tests/runner.pm:955-968`: the runner adds `--test-event` / `--test-duphandle` to every curl
    invocation and skips tests that list `test-duphandle` in `<disable>` (`docs/tests/FILEFORMAT.md:710-713`).
  - `src/tool_operate.c:2325-2337`: the tool swaps in `curl_easy_duphandle()` or `curl_easy_perform_ev()`.
  - `lib/easy.c:702`, `:713-715`, `:867`: the event-driven perform engine behind `curl_easy_perform_ev`
    exists only in debug builds and maps to `CURLE_NOT_BUILT_IN` otherwise.
- **Check:** When an API offers more than one way to do the same work, look for a harness mode that
  replays the main suite through each way, with per-test opt-outs.
- **Applies when:** A library exposes equivalent blocking, event-driven or cloned-handle paths.
- **Don't apply when:** The alternate API has different semantics by design.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### CURL-TST-013: In libtest programs, make each API call through a macro that prints file, line and error on failure, stores the code in `result` and jumps to the one `test_cleanup:` label, and guard loops with a hang timeout.

- **Rationale:** Test programs stay short, every failure names its location, cleanup runs on every path
  (keeping the memory checks clean), and a stuck test aborts instead of hanging CI.
- **Evidence:**
  - `tests/libtest/first.h:141-148`: `exe_easy_init` prints `file:line curl_easy_init() failed` and sets
    `result`; `:153-158` the `chk_` variant jumps to `test_cleanup`; `:160-161` the public `easy_init(A)`.
  - `tests/libtest/first.h:96-100`: `TEST_ERR_*` codes mapped onto obsolete `CURLcode` values so they stay
    in range; `:472` `TEST_HANG_TIMEOUT`; `:474-483` the timeout check; `:496-497` `abort_on_test_timeout()`.
  - `tests/libtest/lib1500.c:37-50`: `global_init`, `multi_init`, `easy_init`, `easy_setopt`,
    `abort_on_test_timeout`; `:75` `test_cleanup:`.
  - `tests/libtest/lib516.c:44-47` and `:52`: the same macros and label.
  - `tests/libtest/first.c:308-310`: the exit code is clamped to 125 to avoid shell-reserved values.
  - Searches: 256 of 306 `tests/libtest/lib*.c` files have a `test_cleanup:` label; 235 use the bare
    `easy_setopt` macro.
  - Exception: the comment at `tests/libtest/first.h:112-114` still says the macros need a variable `res`,
    while they assign `result`.
- **Check:** C test programs have one cleanup label and checked-call macros that report location;
  ad-hoc early returns that skip cleanup, and wait loops without a timeout check, are violations.
- **Applies when:** Tests are written in C against a library API with many failure points.
- **Don't apply when:** The test framework has exceptions or deferred cleanup built in.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### CURL-TST-014: In unit tests, use `fail_unless`/`fail_if` to record a failure and continue and `abort_unless`/`abort_if` to stop, each printing file, line and the failed expression, and return the failure count.

- **Rationale:** One run reports every broken check, not just the first; the abort variants guard checks
  whose failure would make the rest meaningless or unsafe.
- **Evidence:**
  - `tests/libtest/unitcheck.h:30-38`: "The fail macros mark the current test step as failed, and
    continue", printing `__FILE__`, `__LINE__` and `#expr`.
  - `tests/libtest/unitcheck.h:70`: abort macros "exit the test" via `goto unit_test_abort`.
  - `tests/libtest/unitcheck.h:111-125`: `UNITTEST_BEGIN(setup)` / `UNITTEST_END(stop)` run teardown on
    every path and return `unitfail`.
  - `tests/unit/unit1602.c:59`: `abort_unless(value, "Out of memory")`; `tests/unit/unit3307.c:104-105` and
    `:116-117` `fail_unless` with messages stating the expected behaviour; `:112` `abort_unless` where
    continuing would be unsafe.
  - Search: 88 of 90 `tests/unit/unit*.c` files use `UNITTEST_BEGIN`.
- **Check:** Unit-test assertions report location and expression, distinguish continue from stop, and
  always run teardown.
- **Applies when:** Writing unit tests in C without an external framework.
- **Don't apply when:** An existing framework already supplies these semantics.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### CURL-TST-015: Write parser unit tests as tables of input and expected result that include near-miss inputs which must be rejected.

- **Rationale:** A table makes coverage visible and cheap to extend; near misses (truncations, extra
  characters, wrong case) catch over-accepting parsers, a common source of security bugs.
- **Evidence:**
  - `tests/unit/unit4781.c:37-40`: `days[]` table; valid names map to 0..6 and near misses such as
    `"wedmesday"`, `"monray"` (`:38-39`), `"monda"` (`:61`), `" monday"` (`:90`), `"monday "` (`:97`)
    map to -1.
  - `tests/unit/unit4781.c:251-257`: a loop over `CURL_ARRAYSIZE(days)` reports each mismatch with input,
    actual and expected values.
  - `tests/unit/unit4781.c:162`: the same for time zones, with wrong-case `"z"` (`:190`) and `"ut"` (`:195`)
    rejected.
  - `tests/unit/unit1397.c:41-75`: hostname-pattern table mixing matches with near misses (`".hello.com"`,
    trailing dots, `"*.e.llo."`) that must fail.
  - Search: 42 of 90 unit test files iterate over a `CURL_ARRAYSIZE` table.
- **Check:** Each parser or classifier unit test has a data table with both accepted and rejected inputs;
  tests that only feed happy-path values fall short.
- **Applies when:** Testing functions that map strings or bytes to values.
- **Don't apply when:** The behaviour cannot be expressed as input/output pairs.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### CURL-TST-016: Make a developer build turn on the strict compiler warning set by default, and keep the code building warning-free across compilers.

- **Rationale:** Developers see the warnings CI enforces as soon as they build, so warning-free code is the
  norm rather than a release chore.
- **Evidence:**
  - `m4/curl-confopts.m4:285-288`: when `--enable-warnings` is not given, "use same setting as
    --enable-debug" (`want_warnings="$want_debug"`).
  - `m4/curl-compilers.m4:802-814`: the clang set (`all extra`, `shadow`, `missing-prototypes`,
    `sign-compare`, `declaration-after-statement`, ...), `:830` `conversion`, `:849` `vla`; the gcc block
    adds the same (`:1111` `conversion`, `:1113` `vla`).
  - `CMakeLists.txt:178`: `PICKY_COMPILER` defaults to ON for every CMake build; `:177` `CURL_WERROR` is
    available.
  - `docs/internals/CODE_STYLE.md:26-28`: "Code that causes warnings is not accepted as-is";
    `docs/tests/CI.md:13-15` every pull request must build "warning-free" on many platforms and compilers.
- **Check:** The debug or developer build configuration enables a broad warning set by default, and CI
  fails on warnings. A build whose warnings are only enabled on request falls short.
- **Applies when:** C or C++ code targets several compilers.
- **Don't apply when:** Third-party code dominates the build and cannot be fixed.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### CURL-TST-017: Pin the allocation count and peak allocated bytes of key test cases, so allocation regressions fail the suite.

- **Rationale:** curl treats extra allocations as a cost ("Do not introduce mallocs in any hot paths").
  Since debug builds count every allocation anyway, the harness turns the count into a regression test.
- **Evidence:**
  - `tests/data/test1:47-50`: `<limits>` with `Allocations: 140` and `Maximum allocated: 136000`.
  - `tests/data/test1560:34-36`: `Allocations: 3750` for the URL API test.
  - `tests/runtests.pl:1807`: reads `<limits>`; defaults of 1000 allocations (`:1808`) and 1,000,000 bytes
    (`:1809`) apply to every memory-tracked test; `:1825` "TOO MANY ALLOCS", `:1833` "TOO MUCH TOTAL
    ALLOCATION".
  - `docs/CODE_REVIEW.md:76-77`: "Can the mallocs be avoided? Do not introduce mallocs in any hot paths."
  - Search: 34 test files carry an explicit `<limits>` block.
  - Exception: `docs/tests/FILEFORMAT.md:800` documents the tag as `<limit>` while the tests and harness use
    `<limits>`.
- **Check:** Tests record allocation counts or peak memory and fail above a stated budget; a
  performance-sensitive library with no such checks lacks the rule.
- **Applies when:** Allocation counts are observable (a tracking allocator) and stable across runs.
- **Don't apply when:** Allocation behaviour depends heavily on platform or third-party libraries, making
  budgets flaky.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language
