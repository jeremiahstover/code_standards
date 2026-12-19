# postgres client standards

| | |
|---|---|
| Codebase | PostgreSQL (`~/Documents/opensource/postgres/postgresql-19.0`) |
| Version | 19.0 (release tarball) |
| Commit | n/a (tarball, no git history) |
| Extracted | 2026-12-19 |
| Scope | PostgreSQL's client side on Linux with OpenSSL, as defined in [SCOPE.md](SCOPE.md): the libpq client library (connections, the version 3 wire protocol, query execution in its blocking, asynchronous and pipeline forms, authentication and transport security); the psql interactive terminal (main loop, backslash commands, variables, describe commands, tab completion, the table printer); the shared frontend utilities in `fe_utils/` and the frontend-relevant parts of `src/common/`; and the tests for these. Left out: the server (the first three postgres sets, in `standards/postgres/`, `standards/postgres-storage/` and `standards/postgres-query/`), OAuth, the non-OpenSSL crypto fallbacks, the other client programs (`pg_dump`, `pgbench` and so on), ECPG, and Windows and other platforms. Where in-scope code calls into a left-out part, rules describe only the hook. Rules describe how the code is normally written, not its edge cases. This is the fourth postgres set; its rule IDs start `PGCLIENT-` so it can sit beside the others. |
| Areas | A libpq connections: `interfaces/libpq/` `fe-connect.c`, `fe-misc.c`, `fe-cancel.c`, `libpq-fe.h`, `libpq-int.h`, `pqexpbuffer.c`/`.h` · B libpq queries and protocol: `fe-exec.c`, `fe-protocol3.c`, `fe-lobj.c`, `fe-trace.c`, `libpq-events.c`/`.h`, `fe-print.c` · C libpq authentication and security: `fe-auth.c`, `fe-auth-scram.c`, `fe-secure.c`, `fe-secure-common.c`, `fe-secure-openssl.c`, `fe-secure-gssapi.c`, `fe-gssapi-common.c`; `common/` `scram-common.c`, `saslprep.c`, `cryptohash_openssl.c`, `hmac_openssl.c`, `base64.c` · D psql core: `bin/psql/` `startup.c`, `mainloop.c`, `command.c`, `common.c`, `input.c`, `prompt.c`, `variables.c`, `settings.h`, `help.c`, `copy.c`, `large_obj.c`, `psqlscanslash.l`; `fe_utils/` `psqlscan.l`, `conditional.c` · E psql describe, completion and printing: `bin/psql/` `describe.c`, `tab-complete.in.c`, `crosstabview.c`; `fe_utils/` `print.c`, `mbprint.c` · F shared frontend utilities: `fe_utils/` `string_utils.c`, `simple_list.c`, `option_utils.c`, `parallel_slot.c`, `cancel.c`, `connect_utils.c`, `query_utils.c`, `recovery_gen.c`; `common/` `fe_memutils.c`, `logging.c`, `file_utils.c`, `jsonapi.c`, `wchar.c`, `encnames.c`, `exec.c`, `pg_prng.c`, `ip.c`, `compression.c`, `controldata_utils.c`, `config_info.c`, `username.c`, `rmtree.c` · G tests: libpq's `t/` and `test/`, the test modules `libpq_pipeline`, `test_escape`, `test_json_parser` and `test_saslprep`, psql's `t/`, and the `ssl` and `authentication` suites. Paths are under `src/`, with headers under `src/include/`. |
| Sampled | Read in part: `fe-connect.c`, `fe-exec.c`, `saslprep.c`, `command.c`, `common.c` (psql), `help.c`, `psqlscan.l`, `describe.c`, `tab-complete.in.c`, `print.c`, `jsonapi.c`, `wchar.c`, `encnames.c`, `test_json_parser`, and the `ssl` and `authentication` suites. Every claim about "all" or "every" rests on a search across the in-scope tree, with the count given in the rule. |
| Rules | 152 (core: 69, local: 83) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the postgresql-19.0 source root, and each was opened in the source and confirmed while the set was
merged. A rule is core when its checked evidence spans at least three of the seven areas above and
the pattern is the normal form across them.

## Character of the codebase

PostgreSQL's client side is a library that must never take down the program it lives in, and
programs built on it that may. Most of its rules follow from that split, and from treating
everything that crosses the wire, or comes from a user, as untrusted.

- **The library never exits or prints.** libpq allocates with plain `malloc`, checks every result
  and turns failure into an error on the connection; a build-time symbol check keeps `exit()` out of
  it. The programs use an exiting allocator and a shared logger instead. Code shared by both
  returns failure and leaves reporting to a thin wrapper.
- **Errors are appended once, where they are found.** libpq appends translated messages to the
  connection's error buffer through one helper and never overwrites it; callers pass on only the
  status. Even the error path cannot fail for lack of memory: it falls back to static objects.
- **Handles are opaque and forgiving.** The public header shows only incomplete types, entry
  points accept a NULL handle, and the API is append-only, with stubs for obsolete functions and
  feature macros for new ones.
- **Everything from the peer is bounded and parsed strictly.** Lengths are checked against fixed
  protocol maxima before allocating, size arithmetic is overflow-checked, numbers and text reject
  trailing garbage and bad encodings, and a server that breaks the protocol is dropped. Security
  decisions fail closed.
- **User values never reach SQL or the shell unquoted.** Each destination syntax has its own
  quoting function, escapers check multibyte encodings so a quote cannot be smuggled, and
  generated catalog queries qualify every name with `pg_catalog.` so a hostile `search_path`
  cannot redirect them.
- **Compiled-out features stay visible.** Optional libraries are gated on configure probes, never
  version numbers, and a missing feature's options are still recognised and rejected with "not
  supported by this build".
- **Unexpected values never pass silently.** Switches over internal enums omit `default` so the
  compiler catches new values; switches over external codes report the unknown one. Asserts cover
  only what the caller guarantees, with a safe fallback in production builds.
- **Tests run against real servers.** Perl TAP tests start their own clusters, check stdout,
  stderr and exit status, match error text, and compare libpq's built-in protocol trace, which has
  a regression mode that hides unstable values.

## Using this set in an audit

- **Core** rules hold across postgres's client side and reflect its general convictions.
  **Local** rules belong to one area (the wire protocol, TLS and authentication, psql's
  interpreter, the TAP test suites). They are just as deliberate, but apply only where the target
  has a matching part.
- The set covers only the client side. It is independent of the other postgres sets, so they
  overlap where postgres holds a conviction everywhere (message style, file banners, hooks,
  assertions); each states it from its own evidence. Silence on the server means it was not read
  here.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many rules fit any
  library that other programs embed, any client of a network protocol, or any program that builds
  SQL or shell text from user input; those transfer well to PHP or Python code. Rules about psql's
  interpreter fit a target only where it has a comparable command loop.
- Most rules are both stated and practised: postgres documents these conventions in header
  comments, READMEs and build files, and the code was checked to follow them. Exceptions the code
  makes are recorded inside each rule, under Check or Evidence. A target is not held to a stricter
  standard than postgres keeps.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (103 rules)
  apply to PHP or Python code, `C-family` (35) to systems languages, and `C-specific` (14) only to
  C.
- PostgreSQL is released under the PostgreSQL Licence, and every source file opens with its
  copyright lines (PGCLIENT-DOC-001). Don't recommend copying that header or any licence grant into
  code that has a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-MOD-001 | Begin every source file with exactly one environment header as its first include: `postgres_fe.h` for frontend-only code, the `#ifndef FRONTEND` / `postgres.h` / `#else` / `postgres_fe.h` pair for code shared with the server, or `c.h` for environment-neutral code; then system headers, then project headers. | core |
| PGCLIENT-MOD-002 | Keep code that exits or prints out of the client library: the exiting allocator and the stderr logger are excluded from libpq's build, a build-time symbol check fails libpq if it references `exit()`, and frontend-only modules refuse a server build with `#error`. | core |
| PGCLIENT-MOD-003 | Give a component one public header that declares its objects only as incomplete (opaque) types, and keep the struct bodies in an internal header or the `.c` file, with that internal header warning that it is unstable; where a few cooperating implementations need the internals, give them a separate `_int.h` header. | core |
| PGCLIENT-MOD-004 | Write `src/common` code once so the same file compiles for the client and the server, switching on `FRONTEND` only for the base include, the allocator and the failure behaviour (frontend returns a status, backend throws). | core |
| PGCLIENT-MOD-005 | Keep shared code (libpq, `fe_utils`, `src/common`) free of any calling program's globals; take program-specific behaviour through a callback or callback struct plus an opaque `void *` passthrough that is handed back on every call, and let a NULL callback mean "do nothing". | core |
| PGCLIENT-MOD-006 | Put each pluggable implementation behind a neutral interface and choose it by which file is compiled, keeping provider-specific calls and `#ifdef`s in the implementation file and one dispatcher; likewise keep protocol-version-specific message code in its own file behind version-neutral API functions. | local |
| PGCLIENT-MOD-007 | Keep shared and public headers from dragging dependencies into their users: forward-declare or opaquely type what they only point to, return `void *` for third-party objects, put optional heavy calls in caller-side macros, and `#ifdef` away calls only one build can link. | core |
| PGCLIENT-MOD-008 | Collect a file's forward declarations in one place: static prototypes in a single block before the first function definition (never scattered later), and, in a header shared by several source files, `extern` declarations grouped under `/* === in file.c === */` banners naming the defining file. | core |
| PGCLIENT-MOD-009 | Control the library's exported symbols with an explicit, numbered export list, appending new entries with the next number and never renumbering or reusing one. | local |
| PGCLIENT-MOD-010 | Keep a source file that a build-time generator rewrites compilable and correct untransformed, and fence what the generator touches with literal marker comments. | local |
| PGCLIENT-MOD-011 | Build test driver programs as never-installed executables registered as test prerequisites in both build systems; frontend drivers start with `postgres_fe.h` and may use internal headers and helpers, while code that must run inside the server is a separate loadable extension called through SQL. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-NAM-001 | Prefix functions by visibility and layer: `PQ` for the application API, `pq` for libpq-internal functions shared across files, a layer prefix for each internal layer (`pqsecure_` dispatch, `pgtls_` and `pg_GSS_` implementations, `pq_` provider-neutral helpers, `pg_fe_` frontend authentication, `pg_<module>_` for `src/common` primitives), no prefix for `static` functions, and a trailing `3` for protocol-version-3 functions. | core |
| PGCLIENT-NAM-002 | Give every enum's constants one shared upper-case prefix that names the enum (`CONNECTION_`, `PGRES_`, `PGASYNC_`, `PGEVT_`, `PSQL_ECHO_`, `PSCAN_`, `PRINT_`), with nested families such as `PSQL_ECHO_HIDDEN_` kept distinct. | core |
| PGCLIENT-NAM-003 | Name each opaque public handle `typedef struct pg_<thing> PG<thing>`: a lower-case `pg_` struct tag with a `PG`-prefixed CamelCase type name. | local |
| PGCLIENT-NAM-004 | Name function variants with fixed suffixes in the file's own case style: `_internal`/`Internal` for the shared worker behind several entry points, `Conn` for the connection-aware form of an older connection-less function, `_v` for the `va_list` form, `_extended` for a flags argument, `_mul`/`_array` for checked count-times-size, `Enc` for an explicit-encoding form, `NoError` for the non-exiting form, and `_or_exit` for the exiting form. | core |
| PGCLIENT-NAM-005 | Give frontend stand-ins for server facilities the server's own names (`palloc`, `pfree`, `pstrdup`, `MCXT_ALLOC_*`, `MaxAllocSize`), and give wrappers that add project behaviour to a libc call a `pg_` prefix. | local |
| PGCLIENT-NAM-006 | Name functions by role family, with the user-visible command attached: `exec_command_<cmd>` for each backslash-command parser, `do_<op>` for the operation it performs, `<var>_hook` / `<var>_substitute_hook` for variable hooks, `describeX`/`listX` for `\d` commands with the command in a comment on both prototype and definition, and `print_<format>_text` / `print_<format>_vertical` / `<format>_escaped_print` for each output format. | local |
| PGCLIENT-NAM-007 | Refer to wire message types by the named `PqMsg_*` constants, never by character literals. | core |
| PGCLIENT-NAM-008 | Name the variables, fields and functions that implement a published algorithm with the specification's own terms, even where they break the usual snake_case. | local |
| PGCLIENT-NAM-009 | Name TAP scripts `t/NNN_topic.pl`, list each one explicitly in `meson.build`, and spell options to the project's installed programs in long form, pairing option and value with a fat comma. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-API-001 | Build every blocking libpq call as a wait loop over the non-blocking primitives (`Start`/`Poll`, `PQsend*`/`PQgetResult`), so the blocking and non-blocking forms share one code path. | local |
| PGCLIENT-API-002 | Make public entry points and destructors accept a NULL handle and return a documented neutral value (NULL, 0, -1, `CONNECTION_BAD`, `PGRES_FATAL_ERROR`, a fixed message) instead of crashing. | core |
| PGCLIENT-API-003 | Return a connection object even when setup fails, carrying the failure status and message; reserve NULL for out-of-memory on the object itself, and require the caller to free the object in every case. | local |
| PGCLIENT-API-004 | Keep the public API append-only: never remove or renumber an enum value, keep obsolete functions as working stubs, announce each new feature with a `LIBPQ_HAS_*` macro, and keep documented poor behaviour with a comment naming compatibility as the reason. | core |
| PGCLIENT-API-005 | Implement a family of variants as thin wrappers over one static workhorse that takes the differing choice as a flag or extra parameter. | core |
| PGCLIENT-API-006 | Write the core of a fallible operation so it returns failure with an error code or message (through an out-parameter, a result field or the context's error buffer), never by printing or exiting; offer "report and exit" only as a thin wrapper or a flag on top. | core |
| PGCLIENT-API-007 | Keep a negative outcome (no match, not ready, timed out, rejected input) apart from "could not carry out the operation" in the return value, using a three-way int, a separate out-parameter or a result enum. | core |
| PGCLIENT-API-008 | Give every out-parameter a defined value on failure: set result pointers, lengths and flags to their failure value on entry, before any exit; write value parsers as `bool Parse(value, name, *result)` that store into `*result` only on success and stay silent when `name` is NULL. | core |
| PGCLIENT-API-009 | Represent stateful objects as handles to a hidden or pointer-typedef'd struct with a fixed lifecycle family (create/init/update/final/free/error; create/destroy plus documented reset or finish), where each verb's relation to the others is documented. | core |
| PGCLIENT-API-010 | Expose a process-wide customisation point as a file-static (or exported) function pointer with a setter, and make NULL mean the default: either the setter maps NULL to an exported default, or every call site checks for NULL. | core |
| PGCLIENT-API-011 | Plug interchangeable strategies in as a `const` struct of function pointers chosen once per connection, and document each callback's inputs, outputs, ownership and lifetime in the header next to the member. | local |
| PGCLIENT-API-012 | In psql, send user-entered SQL only through the "front door" `SendQuery` and internally generated SQL only through the "back door" `PSQLexec`, each owning its own echo, logging, transaction and result-variable policy. | local |
| PGCLIENT-API-013 | Pass print options down by `const` pointer; a caller that needs a variant copies the global option struct into a local and edits the copy. | local |
| PGCLIENT-API-014 | Build tables through the `printTableInit` / `printTableAdd*` / `printTable` / `printTableCleanup` sequence, with the cell array sized up front from the column and row counts. | local |
| PGCLIENT-API-015 | Identify event-callback registrations by the callback's address, allow each once per object, and deliver teardown events only to callbacks whose setup event succeeded. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-ERR-001 | Report a libpq failure by appending a translatable, newline-free message to the connection's error buffer through `libpq_append_conn_error` (or `libpq_append_error` for a bare buffer), then return the failure code; never overwrite the buffer, and clear it only at the start of a connection attempt or query cycle, and not while pipelined commands are still queued. | core |
| PGCLIENT-ERR-002 | Have the layer that detects a failure write the message once, and have callers pass on only the failure status, with a comment saying the message is already set; a caller that wants a generic fallback adds it only if the callee added nothing. | core |
| PGCLIENT-ERR-003 | In frontend programs report every diagnostic through the `pg_log_error` / `pg_log_warning` / `pg_log_info` / `pg_log_debug` macros and `pg_fatal`, not `fprintf(stderr, ...)` and `exit()`; pass library- and server-composed text only as a `"%s"` argument, and in psql relay it verbatim at info level, since it already carries its own severity. | core |
| PGCLIENT-ERR-004 | Write messages in lower case with no trailing period or newline, quote names as `\"%s\"`, use `%m` for errno text and the form "could not <verb> <object>"; prefix errors from a backslash command with the command name; pass untranslatable words (option, function, keyword and product names) as `%s` arguments, and add a `translator:` comment where a placeholder is unclear. | core |
| PGCLIENT-ERR-005 | Split a frontend diagnostic into a one-line primary message plus optional detail and hint parts, emitted in that order with the matching `_detail` / `_hint` macro; detail and hint are full sentences. | local |
| PGCLIENT-ERR-006 | Never let an error path fail for lack of memory: fall back to a static error object or string (an out-of-memory `PGresult`, a fixed message, a broken-buffer test), give the matching free function a check that skips the static fallback, and let a NULL error-message pointer mean "out of memory" so the caller can free memory before translating. | core |
| PGCLIENT-ERR-007 | Keep `errno` truthful: save it on entry and restore it before each retry of a `%m` format and after any call that may change it; set `errno = 0` before a call that can fail without setting it, and decide from `errno` afterwards. | core |
| PGCLIENT-ERR-008 | Retry an interrupted socket call on `EINTR` in place, and treat `EAGAIN`/`EWOULDBLOCK` as "no data yet" rather than as an error. | local |
| PGCLIENT-ERR-009 | After a hard socket-write failure, record it on the connection and claim the data was sent; drop all later writes, keep reading, and report the write error only if no server error or result arrives first. | core |
| PGCLIENT-ERR-010 | Keep the first useful error: skip cleanup calls that would overwrite it, save `errno` before cleanup that must run, and deliberately replace only an error known to be useless. | local |
| PGCLIENT-ERR-011 | Inside the input parser, record an error by appending its text and calling `pqSaveErrorResult`, build the error `PGresult` only when results are handed over, consume a malformed or unexpected message by its declared length and keep parsing; abandon the connection only when message framing is lost. | local |
| PGCLIENT-ERR-012 | When a connection step fails, set `conn->status = CONNECTION_BAD` and append the message together, typically at one shared `oom_error` or `error_return` label. | local |
| PGCLIENT-ERR-013 | Clear the OpenSSL error queue before each OpenSSL operation whose result will be inspected, and drain it right after `SSL_get_error`. | local |
| PGCLIENT-ERR-014 | Decide psql's recovery by whether input is interactive: an interactive session reports the error and continues, while a script stops with an exit code that names the cause (`EXIT_USER` for `ON_ERROR_STOP` or Ctrl-C, `EXIT_BADCONN` for a lost connection). | local |
| PGCLIENT-ERR-015 | Flush all stdio with `fflush(NULL)` before starting a child process, and after a user-requested shell command or pipe finishes, publish its wait status through `SetShellResultVariables`. | local |
| PGCLIENT-ERR-016 | Give a function with several failure exits a result variable initialised to failure, one cleanup label at the end, and set the result to success only just before the label. | core |
| PGCLIENT-ERR-017 | In psql's describe and completion code, fail only for real errors: a describe command returns `false` only for a failed query or a bad pattern and logs "server too old" while returning `true`; background helpers such as tab completion fail silently; misuse of the table-builder API ends the process. | local |
| PGCLIENT-ERR-018 | Treat a failed `fsync` or `syncfs` as fatal, but report and skip open, stat and read failures met while walking a directory tree. | local |
| PGCLIENT-ERR-019 | In test drivers, check every library call on the spot and abort with the library's message on the first unexpected outcome; make negative tests assert the error text, and say so in a comment where a test checks only the status. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-MEM-001 | In libpq and in shared code that libpq links, allocate with plain `malloc`/`calloc`/`strdup`, check every result, and turn failure into an out-of-memory error or failure code; never call an exiting allocator; where a constructor must always return a usable pointer, return a static sentinel that later calls recognise as out of memory. | core |
| PGCLIENT-MEM-002 | In frontend programs allocate through the exiting `pg_malloc` family, using the typed forms (`pg_malloc_object`, `pg_malloc0_object`, `pg_malloc_array`, `pg_malloc0_array`, `pg_realloc_array`, and `palloc_object`/`palloc_array` in shared files) whose count-times-size product is overflow-checked; keep plain `pg_malloc(bytes)` for byte buffers, and do not test the result for NULL. | core |
| PGCLIENT-MEM-003 | Build text in a `PQExpBuffer` by appending freely, then test its broken (out-of-memory) state once before the contents are used; test the return of `enlargePQExpBuffer` before writing into the buffer directly. | core |
| PGCLIENT-MEM-004 | State in the comment of every function that passes a pointer across its boundary who owns it afterwards and how long it must live: copied, borrowed, transferred, caller-frees (and with what), or must-not-free. | core |
| PGCLIENT-MEM-005 | Release memory that libpq allocated with libpq's own function (`PQfreemem`, `PQclear`, `PQconninfoFree`), and copy such data with `pg_strdup` before handing it to code that will `free()` it or keep it past the libpq release. | core |
| PGCLIENT-MEM-006 | After releasing a resource held in a long-lived struct, reset the field to its empty value (NULL, `PGINVALID_SOCKET`, `GSS_C_NO_CREDENTIAL`, zero length) so release is idempotent; hang per-connection security resources off the connection and release them in one close routine. | core |
| PGCLIENT-MEM-007 | Build a new object in a local variable and attach it to the long-lived handle only once it is complete; on failure free only what was not yet attached. | core |
| PGCLIENT-MEM-008 | Split connection teardown into a close function that releases transient per-connection state and a free function that releases what lives as long as the object, and document that they must not overlap. | local |
| PGCLIENT-MEM-009 | Wipe stored passwords and crypto contexts with `explicit_bzero` before freeing them, and zero the output buffer of an encoder that fails. | local |
| PGCLIENT-MEM-010 | Allocate the contents of a `PGresult` from the result's own block allocator, and store a small struct together with its strings in one allocation, so one call frees everything. | local |
| PGCLIENT-MEM-011 | Mark table cells the printer must free with a parallel `cellmustfree` flag array, allocated only when the first owned cell is added, and release flagged cells in the cleanup function. | local |
| PGCLIENT-MEM-012 | Make test drivers free every result, buffer and connection they create, so leak checkers run clean on them. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-TYP-001 | Order enums and option fields so that the all-zeroes value is the default or "not set" state, and say so where it matters. | core |
| PGCLIENT-TYP-002 | Express repeated, uniform behaviour as static tables of structs, written with designated initializers where rows are sparse or enum-keyed, with one piece of code walking the table; check an enum-keyed table's completeness with a static assertion. | core |
| PGCLIENT-TYP-003 | Terminate static tables and keyword lists with a sentinel entry (a `NULL` pointer, a `NULL`-keyed row, or a zero version) and walk them to the sentinel. | core |
| PGCLIENT-TYP-004 | Store user-supplied connection options as the raw strings given, validate enumerated ones against their full spellings once, and afterwards test them by first character with a comment naming the value, or through a derived enum where first letters collide. | local |
| PGCLIENT-TYP-005 | Hold fixed-length key material in stack or struct arrays sized by a `*_MAX_KEY_LEN` macro defined as the largest supported digest, and pass the actual key length alongside. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-MAC-001 | When one source file serves several builds (backend and frontend, libpq and programs) or mirrors a twin file, put a block of shim macros at the top that gives each facility one neutral spelling, and write the body against those names. | local |
| PGCLIENT-MAC-002 | Write every multi-statement macro as `do { ... } while (0)` with parenthesised arguments, keep real logic in an out-of-line helper the macro calls, and define helper macros beside their only user (inside the function, `#undef`'d at its end, when only that function uses them). | core |
| PGCLIENT-MAC-003 | Hide the implicit arguments of a long rule list behind function-local variadic macros that pass the local state and an argument count from `VA_ARGS_NARGS`. | local |
| PGCLIENT-MAC-004 | Embed catalog code constants into client SQL with `CppAsString2(CONSTANT)` rather than writing the literal value. | local |
| PGCLIENT-MAC-005 | In C test drivers, reach failure-reporting helpers through macros that pass `__LINE__`, and compile progress tracing only under a `DEBUG_OUTPUT` switch that expands to nothing otherwise. | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-PRT-001 | Gate optional library features on configure-probed `HAVE_*`/`USE_*` symbols or on the library's own constant being defined, never on version-number comparisons, and give each guarded feature a working fallback or a clear "not supported" message. | core |
| PGCLIENT-PRT-002 | Keep a compiled-out feature's option names and keywords recognised in every build, and reject only the values that need the missing feature, with a message saying this build does not support it. | core |
| PGCLIENT-PRT-003 | Hide platform differences behind project macros and helpers defined in one place (socket error access, socket-option spellings, byte order), test for features rather than operating systems in the main code path, and keep the platform include block at the top of the file. | core |
| PGCLIENT-PRT-004 | Gate behaviour on the server's version by comparing the integer version (`PQserverVersion()`, `pset.sversion`, `conn->sversion`) with six-digit `PG_VERSION_NUM` constants; order multi-way ladders newest first, name a threshold that is reused, and mark temporary compatibility code with the version at which it can go. | core |
| PGCLIENT-PRT-005 | Mark each user-facing message for translation exactly once: wrap literals in `_()` or `libpq_gettext()` at the print site, pass them bare to functions declared as gettext triggers in `nls.mk`, and mark SQL text with `gettext_noop` so it is translated only when printed. | core |
| PGCLIENT-PRT-006 | Obtain encoding IDs from the linked libpq at run time instead of compiling them in, when code outside libpq may run against a different libpq than it was built with. | local |
| PGCLIENT-PRT-007 | Avoid behaviour the C standard leaves to the implementation, such as `malloc(0)` and `realloc(NULL, ...)`, and comment the workaround. | local |
| PGCLIENT-PRT-008 | Gate tests on build features exported by the build as environment variables, probe every other prerequisite before use, and skip with a reason naming what is missing. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-INV-001 | Use `Assert` only for conditions the code or its caller guarantees (caller pre-validation, internal consistency, counters that must balance, coincidences of protocol constants), with a comment naming the guarantee where it is not obvious; check anything from the server, the user, a file or a public argument at run time. | core |
| PGCLIENT-INV-002 | State a function's caller obligations as `Assert`s at its entry (non-NULL arguments, positive counts, legal combinations, required call order), mark assertion-only variables `PG_USED_FOR_ASSERTS_ONLY`, and check size coupling between declarations with `StaticAssertDecl`. | core |
| PGCLIENT-INV-003 | Where a broken assumption should be caught in development but must not crash a production build, `Assert` it and then continue on a safe fallback: an "internal error" failure, a default value, or a harmless no-op. | core |
| PGCLIENT-INV-004 | Mark branches believed unreachable with `Assert(false)` and a "should not happen" comment, or `pg_unreachable()`; in the flex scanners, which have no error framework, write a "can't get here" `fprintf(stderr, ...)` followed by `exit(1)`. | core |
| PGCLIENT-INV-005 | Fail closed on security decisions: treat any unrecognised, unexpected or unverifiable input as a refusal, and say so in a comment where a lenient reading would have been possible. | core |
| PGCLIENT-INV-006 | Pass every authentication request from the server through one policy function that checks it against the user's requirements before any method handler runs or any secret is sent. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-CTL-001 | Route a function's cleanup and error exits through forward `goto` to labels in one block at the end, named for their purpose (`cleanup`, `error`, `fail`, `sendquery_cleanup`), with a separate `oom_error` label where an out-of-memory message is added. | core |
| PGCLIENT-CTL-002 | Never let an unexpected `switch` value pass silently: over an internal enum, list every value with no `default` (so the compiler warns about a missing case) and put a safe fallback after the switch; over codes from outside (wire bytes, library return codes, server statuses), end with a `default` that reports the unknown value or maps it to an "unknown" state. | core |
| PGCLIENT-CTL-003 | Write a non-blocking handshake as one poll function that switches on the stored state, where each case either returns the I/O it is waiting for or sets the next state and jumps back to the top. | local |
| PGCLIENT-CTL-004 | Parse incoming protocol messages tentatively through a cursor reset to the committed start, and commit only after the whole message has been processed; on a short read return "need more data" with no side effects and restart from the message start next time. | local |
| PGCLIENT-CTL-005 | Compute a variable-sized output exactly before allocating it, by running the same logic twice (measure, then fill) or by a sizing pass, instead of growing a buffer. | core |
| PGCLIENT-CTL-006 | Dispatch psql backslash commands from one `if/else if` chain of `strcmp` tests with each command's aliases in the same test; give every handler the same signature and `backslashResult` return, and do post-processing common to all commands once, after the chain. | local |
| PGCLIENT-CTL-007 | In an inactive `\if` branch, parse and consume exactly the same input as in the active branch, but perform no side effects: no command action, no variable substitution, no backtick execution, no query. | local |
| PGCLIENT-CTL-008 | Write each list-style describe command in one fixed sequence: init buffer, `addQueryComment`, build the SELECT, `validateSQLNamePattern`, `ORDER BY`, `PSQLexec`, `termPQExpBuffer`, set title and translation, `printQuery`, `PQclear`. | local |
| PGCLIENT-CTL-009 | Give a C test driver one function per named test, dispatch from `main` by name, and provide a `tests` mode that lists the names the TAP script runs. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-STA-001 | Keep all libpq session state in the connection object (or objects it owns); allow file-scope mutable state only for application hooks, once-only objects created under a mutex, and legacy connection-less APIs whose comment says so. | core |
| PGCLIENT-STA-002 | Document process-global or static state where it is defined: say it is non-reentrant or not thread-safe, what goes wrong, and how to avoid it; where a callback API offers no context pointer, pass state through such documented file statics and reset them at the start of each top-level call. | core |
| PGCLIENT-STA-003 | Drive libpq query processing as an explicit state machine on the connection, and have every entry point check the state and refuse with an error when the call is not valid in it. | local |
| PGCLIENT-STA-004 | Let signal-handler code touch only `volatile sig_atomic_t` flags, a `volatile` pointer that the main code clears before freeing its target, strings translated in advance and `write()`, and mark every function meant to be callable from a handler with a CAUTION comment. | core |
| PGCLIENT-STA-005 | Handle SIGINT in psql in tiers: bracket server waits with `SetCancelConn`/`ResetCancelConn`; poll `cancel_pressed` in long client-side loops (per printed row, per described object); and `siglongjmp` only while blocked on input, with `sigint_interrupt_enabled` set immediately before the blocking read and cleared immediately after. | local |
| PGCLIENT-STA-006 | Reset all per-attempt connection state in one place before each new attempt, so nothing learned from one server leaks into the connection to the next. | local |
| PGCLIENT-STA-007 | Suppress SIGPIPE in libpq per call and per thread, using `MSG_NOSIGNAL` where available and otherwise blocking it with `pthread_sigmask` around the write and consuming any SIGPIPE it generated, never by changing the process's signal disposition. | local |
| PGCLIENT-STA-008 | Keep psql's session state in one global settings struct (`pset`); hold per-query modifiers there as "one-shot" fields cleared in a single cleanup block after every query attempt; and make the reentrant main loop save the global fields it changes on entry and restore them on exit. | local |
| PGCLIENT-STA-009 | Let a psql variable's internal C mirror be written only by that variable's assign hook, give every special variable a hook (a no-op if need be), and use a substitute hook to normalise values and the assign hook to validate. | local |
| PGCLIENT-STA-010 | Isolate each TAP script: give it its own freshly initialised cluster and objects, never depend on another script having run, and shield it from the developer's environment and locale. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-LIM-001 | Bound every length or count received from the peer by a fixed protocol maximum before allocating or reading by it, with tighter limits before the server is authenticated, and believe large lengths only for message types that can legitimately be large. | core |
| PGCLIENT-LIM-002 | Overflow-check every computed size (`pg_add_size_overflow`, or an explicit `SIZE_MAX`/`INT_MAX`/`MaxAllocSize` test before adding, multiplying or doubling), keep buffer sizes within `INT_MAX`, and reject a `size_t` that must travel as a 32-bit field rather than truncate it. | core |
| PGCLIENT-LIM-003 | Parse numbers and peer text strictly: reject empty input, trailing garbage, out-of-range values, embedded NULs and length mismatches, through one strict helper per input kind whose error names the option; check enumerated values against an explicit list with a shared message. | core |
| PGCLIENT-LIM-004 | Walk client-encoded text by character in its encoding, never assuming that non-first bytes of a multibyte character cannot look like ASCII; in escapers, verify each non-ASCII character and replace an invalid lead byte with a sequence the server is guaranteed to reject. | core |
| PGCLIENT-LIM-005 | Never splice user values into SQL, shell or connection-string text directly: use one quoting function per destination syntax, layer them when one syntax is nested in another, use connection-aware escapers, route name patterns through `processSQLNamePattern`, and refuse values that cannot be quoted safely. | core |
| PGCLIENT-LIM-006 | Write client-generated catalog SQL to be safe under a hostile `search_path`: qualify every catalog table, function and operator with `pg_catalog.`, and start every utility connection by setting a secure search path. | core |
| PGCLIENT-LIM-007 | Bound the resources that query results can drive (output columns, completion rows) with an explicit, documented limit, checked as data arrives. | local |
| PGCLIENT-LIM-008 | Size encode and decode buffers with the matching length function before the call, and pass the destination length to the encoder, which checks it on every write. | local |
| PGCLIENT-LIM-009 | Compare secret-derived values (nonces, signatures, proofs) with `timingsafe_bcmp`, and keep `memcmp`/`strcmp` for public data. | local |
| PGCLIENT-LIM-010 | Check public API arguments with real run-time tests (NULL strings, counts against documented maxima, required companion arrays, index ranges), each reported with its own message. | local |
| PGCLIENT-LIM-011 | Treat a server response that breaks the protocol (lost message framing, an impossible field, an unrequested COPY, a non-PostgreSQL reply at startup) as a broken or malicious server: report it and abandon the connection rather than guess or resynchronise. | core |
| PGCLIENT-LIM-012 | Test input handlers with systematically malformed input and with sentinel bytes past the declared length, and test secret-file permission checks with owner-only fixtures plus a deliberately over-permissive copy. | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-PRF-001 | Avoid small allocations and small system calls in the connection I/O path: grow buffers geometrically, send in pipe-sized (8 KB) chunks, enlarge once for a whole incoming message, recycle command-queue entries on a freelist, and in pipeline mode flush only past a threshold. | local |
| PGCLIENT-PRF-002 | In small, very frequently called helpers, mark the error or rare branch `unlikely()` (and the common one `likely()`), move the error body into a `pg_noinline pg_noreturn` helper, and test the level inside debug-logging macros before the arguments are evaluated. | local |
| PGCLIENT-PRF-003 | Do only the work the common case needs: put a commented fast path for plain input (ASCII, nothing to quote, already lower case) ahead of the general loop, and let a pre-scan that only feeds a yes/no decision stop as soon as the answer is known. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-DOC-001 | Open every source file with the standard banner: the file name or component, a one-line purpose, the copyright lines and the file's path from the tree root (often under `IDENTIFICATION`); libpq, fe_utils, src/common and the lexers use the dashed `/*-----` box, psql's own files a shorter plain `/*` block. | core |
| PGCLIENT-DOC-002 | Give every non-trivial function a header comment that states its return convention, where errors are reported, who owns any returned memory, and what the caller must have set up or must not assume; keep the full comment on the public wrapper and point to it from the implementation. | core |
| PGCLIENT-DOC-003 | Where logic or data is duplicated deliberately (a server counterpart, a sister function, the SGML documentation), put a "keep in sync" comment at each copy that names the other place, preferably on both sides. | core |
| PGCLIENT-DOC-004 | Explain the reason behind non-obvious code in comments (the history, the failure it prevents, the compatibility it preserves), and mark known debts and doubts with `XXX`. | core |
| PGCLIENT-DOC-005 | Cite external sources by name where the code follows or works around them (RFC numbers and sections, CVE ids, library versions, upstream issue links, mailing-list threads, algorithm references), and say explicitly where and why the code departs from a spec. | core |
| PGCLIENT-DOC-006 | Comment the fields of structs shared between functions or modules, with a trailing comment per field or a block comment over a field or group, and always state value encodings (such as 0=off 1=on 2=always) and what NULL means; leave only self-evident fields bare. | core |
| PGCLIENT-DOC-007 | Open block comments whose layout matters (lists, tables, ASCII diagrams, translator notes, callback contracts) with a dashed first line (`/*----`) so pgindent leaves their line breaks alone. | core |
| PGCLIENT-DOC-008 | Open each test file with a comment saying what it tests and how to read any test table, explain every workaround, odd placement or probabilistic assertion in a comment, and give each separately run test suite or module a README covering how to run it, how to add a test, and safety caveats. | local |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| PGCLIENT-TST-001 | Build protocol tracing into the library at the message boundaries: trace each outgoing message where it is finished and each incoming message only after its handler has read it, and give the tracer a regression mode that redacts run-to-run values at the source so tests can compare traces byte for byte. | core |
| PGCLIENT-TST-002 | Treat client error-message text as tested behaviour: TAP tests drive each refused connection and match the expected message text on stderr, not just the failure. | local |
| PGCLIENT-TST-003 | Gate test suites that expose services to other local users, need host changes, or are expensive behind named `PG_TEST_EXTRA` keywords, skip them with a stated reason, and keep a cheap counterpart in the default run. | local |
| PGCLIENT-TST-004 | Test parsers, negotiation and escaping through small C driver programs that use only the public API, fed by table-driven TAP scripts, with a dedicated escaping driver that runs invalid and boundary encodings through every escaping function. | local |
| PGCLIENT-TST-005 | Make psql's own hidden queries inspectable: echo every internal query under `ECHO_HIDDEN` (with a print-only mode), label each with `addQueryComment` and lay its SQL out on indented lines, and keep the last error result for re-display at full verbosity. | local |
| PGCLIENT-TST-006 | Exclude flex-generated scanner sections from coverage with `LCOV_EXCL_START`/`LCOV_EXCL_STOP`, keeping the hand-written C after the rules inside coverage. | local |
| PGCLIENT-TST-007 | Test terminal-only features through a pty-driven TAP session, skipping the whole file with a stated reason when the build or platform lacks what the test needs. | local |
| PGCLIENT-TST-008 | Give rarely taken alternative paths a compile-time debugging switch that routes ordinary calls through them, so the whole existing test suite exercises them. | local |
| PGCLIENT-TST-009 | Begin every Perl test file with the copyright line, `use strict;` and `use warnings FATAL => 'all';`, and end every TAP script with `done_testing();`. | local |
| PGCLIENT-TST-010 | In every Perl test helper that makes assertions, raise `$Test::Builder::Level` by one, so failures are reported at the caller's line. | local |
| PGCLIENT-TST-011 | Drive tests from tables of inputs and expected outputs with one assertion per row, and expand cross products mechanically so that a combination without an expectation fails. | local |
| PGCLIENT-TST-012 | Assert a program run's exit status, stderr and stdout as separate checks: on success, status zero, empty stderr and the expected output; on failure, non-zero status and the expected stderr. | local |
| PGCLIENT-TST-013 | Synchronise with the server by polling observable state (pg_stat_activity, log offsets, query results), never by fixed sleeps, and size deliberately long waits from `PG_TEST_TIMEOUT_DEFAULT`. | local |
| PGCLIENT-TST-014 | Verify client protocol behaviour from the server's log as well as the client's result, reading only log lines written since the step began. | local |
| PGCLIENT-TST-015 | Compare deterministic output byte for byte against checked-in expected files, and keep the recipe that regenerates committed fixtures beside them. | local |
| PGCLIENT-TST-016 | On failure, identify the case and show the actual value: put the varying parameters in the test name, dump the actual output escaped or as a unified diff, and print status codes by name. | local |
| PGCLIENT-TST-017 | When a C driver runs many sub-cases in one process, give its output a fixed machine-splittable grammar (TAP lines, or NUL-separated runs) and have the Perl wrapper parse it strictly, failing on anything it cannot map. | local |
| PGCLIENT-TST-018 | Run the same driver against every build flavour and protocol version the code supports. | local |
| PGCLIENT-TST-019 | Drive server-side failures that clients must survive through injection points, guarded by a check that the extension is installed. | local |
| PGCLIENT-TST-020 | Use reserved test names and addresses for hosts, and connect by `hostaddr` to loopback while presenting the test name, so TLS name checks run without DNS. | local |

## MOD: Module structure

### PGCLIENT-MOD-001: Begin every source file with exactly one environment header as its first include: `postgres_fe.h` for frontend-only code, the `#ifndef FRONTEND` / `postgres.h` / `#else` / `postgres_fe.h` pair for code shared with the server, or `c.h` for environment-neutral code; then system headers, then project headers.

- **Rationale:** The first include fixes the whole compilation environment (configuration macros, portability shims, basic types, which allocator and error machinery exist). Putting it first, in one of three fixed shapes, makes every translation unit compile the same way whatever later headers pull in, and shows at a glance which worlds a file must build in.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:15-28`: `postgres_fe.h`, then `<ctype.h>`/`<fcntl.h>`/`<limits.h>`, then the platform block, then `common/int.h`, `libpq-fe.h`, `libpq-int.h`, `mb/pg_wchar.h`.
  - `src/interfaces/libpq/fe-connect.c:16`, `src/interfaces/libpq/fe-auth.c:23`, `src/interfaces/libpq/fe-secure-openssl.c:23`: `postgres_fe.h` first in the library and security files.
  - `src/common/scram-common.c:16-20`: the four-line `FRONTEND` switch for a file built into both libpq and the server; the same shape at `src/common/file_utils.c:16-20` and `src/common/jsonapi.c:14-18`.
  - `src/common/wchar.c:13`, `src/common/pg_prng.c:20`: plain `c.h` for code that needs neither allocator nor error reporting.
  - `src/bin/psql/describe.c:14-32`: `postgres_fe.h`, `<ctype.h>`, then project headers; `src/fe_utils/print.c:18` the same.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:16`, `src/test/modules/test_escape/test_escape.c:10`: test drivers follow the same first line.
  - Search: the first preprocessor line of all 62 area `.c`/`.l` files in areas A-F is one of the three forms, with two commented exceptions: `src/interfaces/libpq/fe-lobj.c:16-23` puts `<io.h>` first inside `#ifdef WIN32` with a comment saying why, and `src/common/exec.c:18-24` defines `_DARWIN_BETTER_REALPATH` first, with a comment quoting the macOS man page. `src/common/fe_memutils.c:16-20` and `src/common/logging.c:11-15` put the `#ifndef FRONTEND` / `#error` guard (MOD-002) before `postgres_fe.h`.
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** The first non-comment preprocessor line of each `.c` file is one of the three forms. A violation is a system or module header before it, a file shared with the server that includes only `postgres_fe.h`, or an out-of-order include without a comment saying why.
- **Applies when:** One source tree compiles the same files into more than one runtime (server, client tools, client library), or has a central configuration header every file depends on.
- **Don't apply when:** A single-target project whose configuration comes in through compiler flags.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-MOD-002: Keep code that exits or prints out of the client library: the exiting allocator and the stderr logger are excluded from libpq's build, a build-time symbol check fails libpq if it references `exit()`, and frontend-only modules refuse a server build with `#error`.

- **Rationale:** libpq runs inside other people's programs; a library that exits on out-of-memory or writes to the caller's stderr takes control away from the application. Excluding those modules from the shared-library build, and checking the built library's symbols, turns the policy into a build failure. The `#error` guard stops the opposite mistake of compiling frontend-only modules into the server. Library-bound code therefore uses malloc and returns a status instead.
- **Evidence:**
  - `src/interfaces/libpq/libpq_check.pl:7-9`: the script "checks that exit() is not called, because client libraries must not terminate the host application"; `src/interfaces/libpq/Makefile:132-143` and `src/interfaces/libpq/meson.build:95-104` run it on every build (skipped only for coverage builds and AIX).
  - `src/interfaces/libpq/pqexpbuffer.c:9-12`: libpq's string buffer "does not rely on palloc() nor elog(), nor psprintf.c which will exit() on error".
  - `src/interfaces/libpq/fe-connect.c:8310-8318`: the thread-lock callback has no error return, so a mutex failure is only `Assert`ed rather than turned into an exit.
  - `src/common/meson.build:101-105`: logging.c is excluded from the shared library because "it is not appropriate for general purpose libraries such as libpq to report errors directly"; fe_memutils.c "because libpq must not exit() on allocation failure".
  - `src/common/fe_memutils.c:16-18` and `src/common/logging.c:11-13`: `#ifndef FRONTEND` / `#error "This file is not expected to be compiled for backend code"`.
  - `src/common/saslprep.c:34-46` and `src/common/cryptohash_openssl.c:36-47`: in the frontend build these use malloc "to be able to return a failure status back to the caller" (`SASLPREP_OOM`), never the exiting `pg_malloc`.
  - `src/common/jsonapi.c:31-53`: the libpq build of the JSON parser (`JSONAPI_USE_PQEXPBUFFER`) swaps in malloc and PQExpBuffer and returns `JSON_OUT_OF_MEMORY`.
  - `src/include/common/file_utils.h:35-43`: frontend-program-only declarations (`fsync_fname`, `durable_rename` ...) sit inside `#ifdef FRONTEND`; likewise `src/common/compression.c:459-520` for `parse_compress_options`.
  - Areas reached: A, C, F.
- **Check:** For each module, list which builds it goes into; any module that calls `exit()` or prints to stderr must not be in the library build. The built library has no undefined `exit`. Frontend-only files carry the `#error` guard. Code shared with the library returns an out-of-memory status instead of calling an exiting allocator.
- **Applies when:** Code is shared between programs (which may die on error) and a library (which must return errors).
- **Don't apply when:** Everything is a program, or everything is a library.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-MOD-003: Give a component one public header that declares its objects only as incomplete (opaque) types, and keep the struct bodies in an internal header or the `.c` file, with that internal header warning that it is unstable; where a few cooperating implementations need the internals, give them a separate `_int.h` header.

- **Rationale:** Applications and general callers reach the objects only through accessors, so every field of every struct can change without breaking the ABI or other modules. The internal header exists so the library's own files (and a determined application) can see the layout, with an explicit warning. A component with known extension points (a second lexer on the same state) gets exactly the access it needs through an `_int.h` file, and APIs that few users need go in their own header.
- **Evidence:**
  - `src/interfaces/libpq/libpq-fe.h:207-232`: `PGconn`, `PGcancelConn`, `PGresult`, `PGcancel` declared as `typedef struct pg_x PGx;`, each with "The contents of this struct are not supposed to be known to applications".
  - `src/interfaces/libpq/libpq-fe.h:234-241`: the one exception, `PGnotify`, is a public struct with a comment justifying it ("Ideally this would be an opaque typedef, but it's so simple that it's unlikely to change"). Option and record types the caller fills or iterates (`PQprintOpt`, `PQconninfoOption`) are also public by design.
  - `src/interfaces/libpq/libpq-int.h:4-10`: "internal definitions meant to be used only by the frontend libpq library ... much more likely to break across PostgreSQL releases"; the bodies of `struct pg_result` (`:165`) and `struct pg_conn` (`:373`) live there.
  - `src/interfaces/libpq/fe-cancel.c:31` and `:40`: `struct pg_cancel_conn` and `struct pg_cancel` are defined only in the `.c` file that uses them.
  - `src/interfaces/libpq/fe-exec.c:3439-3447`: "accessor funcs for PGresult", e.g. `PQresultStatus`, instead of field access.
  - `src/interfaces/libpq/libpq-events.h:4-6`: the events API is in its own header because it is "not interesting to ordinary users of libpq".
  - `src/include/common/cryptohash.h:29-30` and `src/include/common/hmac.h:20-21`: "opaque context, private to each cryptohash implementation"; the body is at `src/common/cryptohash_openssl.c:63` and `src/common/hmac_openssl.c:59`.
  - `src/include/fe_utils/psqlscan.h:26-30`: "Abstract type for lexer's internal state" and an abstract save type; `src/include/fe_utils/psqlscan_int.h:6-7` declares the struct "used by psqlscan.l and shared by other lexers compatible with it, such as psqlscanslash.l", and `:153-161` lists functions "only meant for use within compatible lexers"; `src/bin/psql/psqlscanslash.l:33` is the only psql file that includes it.
  - Areas reached: A, B, C, D.
- **Check:** Every handle type in a public header is `typedef struct x X;` with no body; struct bodies live in an internal header or the `.c` file; every field an application needs has an accessor. A public struct body without a justifying comment, or a struct body moved into a widely included header "because one other file needs it", is a violation.
- **Applies when:** A library or component whose interface outlives its internals, or which has a small, known set of extension points.
- **Don't apply when:** Plain value types whose layout is the contract (option structs the caller fills, result records the caller iterates).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MOD-004: Write `src/common` code once so the same file compiles for the client and the server, switching on `FRONTEND` only for the base include, the allocator and the failure behaviour (frontend returns a status, backend throws).

- **Rationale:** SCRAM, SASLprep, base64, the hash wrappers and the file and JSON helpers must behave the same on both sides of the connection. One source file avoids drift; the only legitimate differences are how memory is allocated and how failure is reported.
- **Evidence:**
  - `src/common/scram-common.c:16-20` the include switch; `:241-246` the frontend returns NULL where the backend calls `elog(ERROR)`.
  - `src/common/cryptohash_openssl.c:41-47` `ALLOC`/`FREE` macros switch on `FRONTEND`; `:155-161` `ereport(ERROR ...)` in the backend against `return NULL` in the frontend. `src/common/hmac_openssl.c:17-21`, `:36-48` the same pattern.
  - `src/common/saslprep.c:22-27`, `:34-46` palloc in the backend, malloc in the frontend, which "return SASLPREP_OOM on out-of-memory"; `src/include/common/saslprep.h:23` documents `SASLPREP_OOM` as "(only in frontend)".
  - `src/common/base64.c:15-19` the include switch.
  - `src/common/controldata_utils.c:90-100`: `ereport(ERROR)` in the backend, `pg_fatal` in frontend programs.
  - `src/common/rmtree.c:25-32`: maps `pg_log_warning` to `elog(WARNING)` in the backend so the body is shared.
  - `src/test/modules/test_saslprep/test_saslprep.c:14`, `:24`, `:56`: the server-side build of the same `pg_saslprep` that libpq uses is tested through a loadable extension; `src/test/modules/test_json_parser/meson.build:22-31` builds a second driver "compiled against the shared-library flavor of jsonapi".
  - Exceptions, by design: `src/common/wchar.c`, `encnames.c` and `pg_prng.c` use plain `c.h` (no allocator or error machinery); `fe_memutils.c` and `logging.c` are frontend-only (MOD-002). Search: the other 14 in-scope `src/common` files all open with the switch.
  - Areas reached: C, F, G.
- **Check:** Each shared file opens with the two-way include switch, and every allocation and failure path goes through a macro or an `#ifdef FRONTEND` branch, so the frontend never calls palloc or ereport and the backend never returns an out-of-memory status.
- **Applies when:** Logic is shared between a library that must not abort and a host whose error handling throws.
- **Don't apply when:** The code is used on one side only.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MOD-005: Keep shared code (libpq, `fe_utils`, `src/common`) free of any calling program's globals; take program-specific behaviour through a callback or callback struct plus an opaque `void *` passthrough that is handed back on every call, and let a NULL callback mean "do nothing".

- **Rationale:** The SQL lexer and the `\if` stack are shared with other frontends, libpq with every client, the JSON parser with the server. Because none of them touches psql's `pset` or any other program's state, a caller that wants extra behaviour supplies a callback and its own context, and one that wants none passes NULL. psql uses the passthrough to hand its conditional stack to its own callback, so the lexer suppresses variable substitution in inactive branches without knowing what a branch is.
- **Evidence:**
  - `src/include/fe_utils/psqlscan.h:6-10`: the lexer "can now be used by other frontend programs" and can take add-on lexers; `:63-70` `PsqlScanCallbacks` with `get_variable(..., void *passthrough)`, which "can be NULL if no variable substitution is wanted".
  - `src/fe_utils/psqlscan.l:725-730`: the lexer calls the callback only if it is non-NULL and passes `cb_passthrough` back.
  - `src/bin/psql/mainloop.c:20-22` psql's callback table; `:70-72` and `src/bin/psql/startup.c:406-411` the lexer is created with it and the `ConditionalStack` is set as passthrough; `src/bin/psql/common.c:186-199` `psql_get_variable` casts the passthrough back and returns NULL in an inactive branch.
  - `src/include/fe_utils/conditional.h:7-10`: the stack is used by psql's and pgbench's interpreters.
  - `src/interfaces/libpq/libpq-fe.h:253-255` and `:468-474`: notice receiver and processor callbacks take `void *arg`, registered with `PQsetNoticeReceiver(conn, proc, arg)`.
  - `src/include/common/jsonapi.h:133-163`: `JsonSemAction` holds `void *semstate` plus action callbacks, "Any of these actions can be NULL"; `:165-172` callers keep "what state they need in semstate".
  - Search: no file under `src/fe_utils/` or `src/common/` includes psql's `settings.h` or refers to `pset.` (0 hits).
  - Areas reached: A, D, F.
- **Check:** Shared modules do not include a program's settings header or reference its globals. Where they need program-specific behaviour, look for a callback table plus a context pointer passed back unchanged, and a NULL check before each call. A violation is a shared module that includes a program header or carries `#ifdef PSQL`-style switches.
- **Applies when:** A parser, state machine or library is, or may become, used by more than one program.
- **Don't apply when:** The code is used by exactly one program and the indirection would only hide control flow.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-MOD-006: Put each pluggable implementation behind a neutral interface and choose it by which file is compiled, keeping provider-specific calls and `#ifdef`s in the implementation file and one dispatcher; likewise keep protocol-version-specific message code in its own file behind version-neutral API functions.

- **Rationale:** The rest of libpq and the SCRAM code call one set of names whatever TLS or crypto library is built in, so adding or removing a provider means adding or removing a file, and callers do not change. The same split lets the wire format change while the public API file stays stable.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure-common.c:7-9`: fe-secure.c holds "the interfaces that the rest of libpq call", this file holds "support routines that are used by the library-specific implementations such as fe-secure-openssl.c".
  - `src/interfaces/libpq/fe-secure.c:166-190`: `pqsecure_read` dispatches to `pgtls_read`, `pg_GSS_read` or `pqsecure_raw_read`; the `USE_SSL`/`ENABLE_GSS` `#ifdef`s live in this dispatcher.
  - `src/interfaces/libpq/libpq-int.h:823-831` the dispatch layer (`pqsecure_*`) and `:839-848` "The SSL implementation provides these functions" (`pgtls_*`).
  - `src/interfaces/libpq/fe-secure-common.c:273`: the shared host-name check calls back into the provider through `pgtls_verify_peer_name_matches_certificate_guts`.
  - `src/include/common/cryptohash.h:29-37` a generic API; `src/common/cryptohash_openssl.c:7` and `src/common/hmac_openssl.c:6` "should only be used if code is compiled with OpenSSL support".
  - Search: outside `fe-secure-openssl.c`, OpenSSL calls (`SSL_*`, `EVP_*`, `X509_*`) appear in no libpq `.c` file except two comment lines in `fe-misc.c:764-766`; `USE_OPENSSL` appears only in `fe-secure.c` (non-OpenSSL stubs) and `libpq-int.h` (struct fields). GSSAPI is not pluggable: `gss_*` calls also appear in `fe-auth.c` and `fe-connect.c`.
  - `src/interfaces/libpq/fe-protocol3.c:4`: the file holds "functions that are specific to frontend/backend protocol version 3"; `src/interfaces/libpq/fe-exec.c:2039`, `:2844`, `:2883`, `:2971`, `:3045` the API functions check state and then call `pqParseInput3`, `pqGetCopyData3`, `pqGetline3`, `pqEndcopy3`, `pqFunctionCall3`.
  - Areas reached: B, C (libpq's security and protocol layers only).
- **Check:** Look for a generic header or dispatcher and one file per provider. A violation is a provider-specific call or `#ifdef USE_OPENSSL` in a file that is neither the implementation nor the single dispatcher, or message parsing written directly in a public API function.
- **Applies when:** The code supports, or may later support, more than one provider for a service (TLS, hashing) or more than one version of a wire protocol behind a stable API.
- **Don't apply when:** There is only ever one provider or protocol version, and the extra layer would only add indirection.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-MOD-007: Keep shared and public headers from dragging dependencies into their users: forward-declare or opaquely type what they only point to, return `void *` for third-party objects, put optional heavy calls in caller-side macros, and `#ifdef` away calls only one build can link.

- **Rationale:** Shared modules are linked into libpq and many small programs, and public headers are included by every application. Every include or call they make becomes a dependency of all of them (OpenSSL, GSSAPI, backend-only symbols).
- **Evidence:**
  - `src/interfaces/libpq/libpq-fe.h:23-30`: the public header includes only `<stdint.h>`, `<stdio.h>` and `postgres_ext.h`; `:439`, `:447`, `:459` `PQsslStruct`, `PQgetssl` and `PQgetgssctx` return `void *`, so applications need no OpenSSL or GSSAPI headers. The OpenSSL includes are in the internal `libpq-int.h:69-76`.
  - `src/include/common/cryptohash.h:29-30` and `src/include/common/hmac.h:20-21`: opaque contexts keep OpenSSL types out of the generic header (it includes nothing from OpenSSL).
  - `src/include/common/file_utils.h:33`: `struct iovec; /* avoid including port/pg_iovec.h here */`.
  - `src/include/common/jsonapi.h:66-74`: "Don't depend on the internal type header for strval"; the buffer type is chosen by macro.
  - `src/include/common/pg_prng.h:41-48`: `pg_prng_strong_seed` is a macro "so that the pg_strong_random() call is in the caller", otherwise programs "would nonetheless be forced to pull in pg_strong_random.c and thence OpenSSL".
  - `src/common/jsonapi.c:2538-2549`: "#ifdef it away so the frontend doesn't try to link against backend functionality".
  - Areas reached: A, C, F.
- **Check:** In shared and public headers, look for includes used only to name a pointer type, third-party types in public signatures, and calls that force a heavy library on every consumer. A violation is a header or module that pulls in a library some of its users do not otherwise need.
- **Applies when:** A utility layer or library header is linked into, or included by, many binaries with different dependency budgets.
- **Don't apply when:** A single application where all dependencies are always present.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MOD-008: Collect a file's forward declarations in one place: static prototypes in a single block before the first function definition (never scattered later), and, in a header shared by several source files, `extern` declarations grouped under `/* === in file.c === */` banners naming the defining file.

- **Rationale:** Functions can then be defined in reading order (entry point first, helpers after), the file's private interface is visible in one place, and a reader of a shared header finds the defining file without searching; a new function lands next to its siblings.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:453-456` onward: the static prototype block before the first definition.
  - `src/interfaces/libpq/fe-secure-openssl.c:69-80`: static prototypes for the OpenSSL helpers.
  - `src/bin/psql/command.c:62-182`: one `exec_command_<name>` prototype per command, then the helpers.
  - `src/bin/psql/crosstabview.c:82-96`: prototypes for every static helper, with the public entry point defined first at `:106-107`; `src/fe_utils/print.c:272-289` under a `/* Local functions */` heading; `src/bin/psql/tab-complete.in.c:1473-1521` `/* Forward declaration of functions */`.
  - `src/fe_utils/string_utils.c:24`: a one-line block in a small file.
  - Search: across all 62 area `.c`/`.l` files in areas A-F, no static prototype appears after the first function definition. Files without a block (for example `src/interfaces/libpq/fe-trace.c`, `src/common/wchar.c`) define each helper before its first use instead.
  - `src/interfaces/libpq/libpq-fe.h:334`, `:489`, `:500`, `:679`, `:703`, `:723`, `:747`, `:859`, `:865` and `src/interfaces/libpq/libpq-int.h:725`, `:749`, `:770`, `:789`, `:793`, `:823`, `:918`: every declaration group of the two shared libpq headers sits under a `=== in <file> ===` banner. psql and fe_utils have one header per source file, so the banner form occurs only there.
  - Areas reached: A, C, D, E, F (the static-prototype placement); the banner form applies only where several source files share one header, which in scope is libpq's two headers.
- **Check:** No static prototype after the first function definition; a static function called before its definition has its prototype in the top block. In a header shared by several `.c` files, each block of `extern` declarations is preceded by a `=== in <file> ===` banner and every function in it is defined in that file.
- **Applies when:** C files with several private helpers; headers shared by several source files.
- **Don't apply when:** Languages without forward declarations, or one header per source file.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PGCLIENT-MOD-009: Control the library's exported symbols with an explicit, numbered export list, appending new entries with the next number and never renumbering or reusing one.

- **Rationale:** Only listed functions become part of the shared-library ABI, so internal `pq*` functions stay hidden even though they are `extern` across libpq's files; stable ordinals keep old binaries working.
- **Evidence:**
  - `src/interfaces/libpq/exports.txt:1-2`: "Functions to be exported by libpq DLLs".
  - `src/interfaces/libpq/exports.txt:3` `PQconnectdb 1` through `:213` `PQgetThreadLock 211`; checked: the numbers run 1 to 211 with no gap or reuse.
  - `src/interfaces/libpq/Makefile:99` `SHLIB_EXPORTS = exports.txt`; `src/interfaces/libpq/meson.build:41` builds the export file from it.
  - Areas reached: A only (libpq is the one shared library in scope).
- **Check:** The library has a version script or export file; new public functions are appended with the next number; no function outside it is reachable from applications.
- **Applies when:** Shipping a shared library whose internal functions must cross files.
- **Don't apply when:** Header-only or statically linked internal code.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MOD-010: Keep a source file that a build-time generator rewrites compilable and correct untransformed, and fence what the generator touches with literal marker comments.

- **Rationale:** `gen_tabcomplete.pl` turns a very long else-if chain into a switch only because some compilers handle many-arm switches better. Keeping the input valid C means the logic can be read, debugged and built without the generator, and the markers bound what the script may assume.
- **Evidence:**
  - `src/bin/psql/tab-complete.in.c:8-13`: the file "will compile and work as-is if SWITCH_CONVERSION_APPLIED is not defined", but is expected to go through gen_tabcomplete.pl.
  - `src/bin/psql/tab-complete.in.c:1407-1414` the `/* Insert tab-completion pattern data here. */` slot under `#ifdef SWITCH_CONVERSION_APPLIED`; `:2013` and `:2079-2087` the two code paths; `:2198` `/* BEGIN GEN_TABCOMPLETE */` and `:5751` `/* END GEN_TABCOMPLETE */`.
  - `src/bin/psql/gen_tabcomplete.pl:6-40`: the matching contract (the markers, the allowed if-condition forms, the data line).
  - Areas reached: E only.
- **Check:** A generator-input file carries a header note naming the generator, explicit begin/end markers, and an `#ifdef` that selects the untransformed path when the generator has not run.
- **Applies when:** Generated code works around compiler limits or precomputes tables from hand-written source.
- **Don't apply when:** The input is a language that is never valid source on its own (grammars, `.l` files).
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-MOD-011: Build test driver programs as never-installed executables registered as test prerequisites in both build systems; frontend drivers start with `postgres_fe.h` and may use internal headers and helpers, while code that must run inside the server is a separate loadable extension called through SQL.

- **Rationale:** Test drivers are meaningless to end users. Keeping them out of the install tree while making the test target depend on them means a run always uses a freshly built driver and an install never ships one. Using the frontend environment keeps drivers short and consistent with the code they test; server-side checks (SASLprep over every code point) run where that code runs.
- **Evidence:**
  - `src/interfaces/libpq/test/meson.build:19` and `:38` `'install': false` for `libpq_uri_regress` and `libpq_testclient`, `:42` `testprep_targets += libpq_test_deps`; `src/interfaces/libpq/test/Makefile:17` plain `PROGS`, no install rule.
  - `src/test/modules/libpq_pipeline/meson.build:17` `'install': false`, `:20` `testprep_targets += libpq_pipeline`; `src/test/modules/libpq_pipeline/Makefile:9` `NO_INSTALL = 1`.
  - `src/test/modules/test_escape/meson.build:15`, `:18` and `src/test/modules/test_escape/Makefile:12`: the same pair.
  - `src/test/modules/test_json_parser/meson.build:18`, `:30`, `:49`: `'install': false` for all three drivers (this module does not add them to `testprep_targets`).
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:16` `postgres_fe.h` first, `:21` `catalog/pg_type_d.h`, `:172` `psprintf`, `:263` `pg_malloc_array`; `src/test/modules/test_escape/test_escape.c:10-21` `postgres_fe.h` then `common/jsonapi.h`, `fe_utils/psqlscan.h`, `fe_utils/string_utils.h`, `utils/memdebug.h`.
  - `src/test/modules/test_saslprep/test_saslprep.c:14` `postgres.h`, `:24` `PG_MODULE_MAGIC`, `:56` `PG_FUNCTION_INFO_V1(test_saslprep)`.
  - Areas reached: G only.
- **Check:** Every test-only executable has an install opt-out in each build system and the test target depends on it; the first include of each test `.c` file is the environment header for the side it runs on. A violation is a test program in an installed bin directory, or a test that runs whatever binary is on PATH.
- **Applies when:** The project has helper programs that exist only to drive tests.
- **Don't apply when:** The helper is also a supported user tool, or the test's point is that the public API alone suffices (then include only the public header).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## NAM: Naming

### PGCLIENT-NAM-001: Prefix functions by visibility and layer: `PQ` for the application API, `pq` for libpq-internal functions shared across files, a layer prefix for each internal layer (`pqsecure_` dispatch, `pgtls_` and `pg_GSS_` implementations, `pq_` provider-neutral helpers, `pg_fe_` frontend authentication, `pg_<module>_` for `src/common` primitives), no prefix for `static` functions, and a trailing `3` for protocol-version-3 functions.

- **Rationale:** From the name alone a reader knows whether changing a function breaks applications, other libpq files, one layer, or only the current file.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:716-723`: "We use the convention "pqXXX" for internal functions, vs. the "PQxxx" names used for application-visible routines."
  - `src/interfaces/libpq/fe-exec.c:2279` `PQexec` (public); `:564` `pqResultAlloc` and `src/interfaces/libpq/fe-trace.c:625` `pqTraceOutputMessage` (internal); `src/interfaces/libpq/fe-protocol3.c:504` `handleSyncLoss`, `:519` `getRowDescriptions`, `src/interfaces/libpq/fe-print.c:341` `do_field` (static, unprefixed).
  - `src/interfaces/libpq/fe-protocol3.c:899` `pqGetErrorNotice3`, `:1920` `pqGetCopyData3`, `:2085` `pqEndcopy3`, `:2178` `pqFunctionCall3`, `:2426` `pqBuildStartupPacket3`: the version suffix.
  - `src/interfaces/libpq/fe-auth.c:1408` `PQencryptPasswordConn`, `:1533` `PQchangePassword` (exported); `:1068` `pg_fe_sendauth`, `:1288` `pg_fe_getusername` (internal auth).
  - `src/interfaces/libpq/fe-secure.c:103` `PQsslInUse`, `:138` `pqsecure_open_client`, `:340` `pqsecure_raw_write`; `src/interfaces/libpq/fe-secure-openssl.c:97` `pgtls_open_client`, `:119` `pgtls_read`; `src/interfaces/libpq/fe-secure-gssapi.c:93` `pg_GSS_write`; `src/interfaces/libpq/fe-secure-common.h:21-28` `pq_verify_peer_name_matches_certificate*`.
  - `src/include/common/hmac.h:23-28` `pg_hmac_*`, `src/include/common/cryptohash.h:32-37` `pg_cryptohash_*`, `src/include/common/base64.h:14-17` `pg_b64_*`, `src/include/common/pg_prng.h:50` `pg_prng_uint64`.
  - Provider-specific public API carries a suffix: `src/interfaces/libpq/fe-secure-openssl.c:1936` `PQdefaultSSLKeyPassHook_OpenSSL`.
  - Exceptions: `PQsendQueryContinue` (`libpq-int.h:765`), `PQnfn` (`:766`) and `PQsendCancelRequest` (`:791`) are internal but `PQ`-named; fe-exec.c keeps `PQ` on several statics (`fe-exec.c:67-82`, e.g. `PQsendQueryStart`, `PQexecStart`); `src/interfaces/libpq/exports.txt` also exports the PQExpBuffer functions, `pqsignal` (`:119`) and `lo_*` under their own names. `src/interfaces/libpq/fe-secure-gssapi.c:488` names the GSS open routine `pqsecure_open_gss`.
  - Areas reached: A, B, C, F.
- **Check:** Sort each non-static function into a layer and compare its prefix with that layer's. Every function an application can call is `PQ`-prefixed (or one of the listed legacy families); non-static internal functions use `pq` or their layer prefix; new code adds no `static PQ...` functions and no internal `PQ` names.
- **Applies when:** A C library with no namespaces, several internal layers and a public ABI.
- **Don't apply when:** The language has modules or namespaces that already express visibility and layer.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-NAM-002: Give every enum's constants one shared upper-case prefix that names the enum (`CONNECTION_`, `PGRES_`, `PGASYNC_`, `PGEVT_`, `PSQL_ECHO_`, `PSCAN_`, `PRINT_`), with nested families such as `PSQL_ECHO_HIDDEN_` kept distinct.

- **Rationale:** C enum constants share one namespace; the prefix tells a reader which type a bare constant belongs to and keeps the many state machines from being mixed up.
- **Evidence:**
  - `src/interfaces/libpq/libpq-fe.h:63-205`: every public enum follows it: `CONNECTION_*` (`ConnStatusType`), `PGRES_POLLING_*`, `PGRES_*` (`ExecStatusType`), `PQTRANS_*`, `PQERRORS_*`, `PQSHOW_CONTEXT_*`, `PQPING_*`, `PQ_PIPELINE_*`.
  - `src/interfaces/libpq/libpq-int.h:214-227` `PGASYNC_*`, `:320-328` `PGQUERY_*`.
  - `src/interfaces/libpq/libpq-events.h:27-35` `PGEVT_*`.
  - `src/include/common/saslprep.h:20-26` `SASLPREP_*`.
  - `src/bin/psql/settings.h:43-84` `PSQL_ECHO_*`, `PSQL_ECHO_HIDDEN_*`, `PSQL_ERROR_ROLLBACK_*`, `PSQL_COMP_CASE_*`, `PSQL_SEND_*`; `src/bin/psql/command.h:15-22` `PSQL_CMD_*`; `src/include/fe_utils/psqlscan.h:35`, `:44`, `:57` `PSCAN_*`, `PROMPT_*`, `PQUOTE_*`; `src/include/fe_utils/conditional.h:31` `IFSTATE_*`; `src/bin/psql/psqlscanslash.h:17` `OT_*`; `src/bin/psql/startup.c:47-51` `ACT_*`.
  - `src/include/fe_utils/print.h:28-41` `PRINT_*` for `printFormat`.
  - Exceptions: `src/bin/psql/settings.h:86-92` `HistControl` uses a lower-case `hctl_` prefix; `src/include/common/cryptohash.h:19-27` names hash types `PG_MD5`, `PG_SHA1` ... under the generic `PG_` prefix.
  - Areas reached: A, B, C, D, E.
- **Check:** List every enum: all of its enumerators share an upper-case prefix that no other enum uses (a nested family may extend a parent prefix). A violation is an unprefixed enumerator (`NONE`, `ERROR`) or two unrelated enums sharing one prefix.
- **Applies when:** C or another language with flat enum namespaces.
- **Don't apply when:** The language scopes enumerators (`enum class`, Python `Enum`).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-NAM-003: Name each opaque public handle `typedef struct pg_<thing> PG<thing>`: a lower-case `pg_` struct tag with a `PG`-prefixed CamelCase type name.

- **Rationale:** The tag and the type name are visibly different, and every handle an application holds is namespaced with `PG`.
- **Evidence:**
  - `src/interfaces/libpq/libpq-fe.h:211` `typedef struct pg_conn PGconn;`, `:217` `pg_cancel_conn PGcancelConn`, `:225` `pg_result PGresult`, `:232` `pg_cancel PGcancel`.
  - `src/interfaces/libpq/libpq-int.h:165` `struct pg_result` and `:373` `struct pg_conn`; `src/interfaces/libpq/fe-cancel.c:31` `struct pg_cancel_conn`, `:40` `struct pg_cancel`.
  - Other libpq types do not share one tag style: `pgNotify` (`libpq-fe.h:241`), `_PQprintOpt` (`:260`), `pgresAttValue` (`libpq-int.h:133`), `PQExpBufferData` (`pqexpbuffer.h:44`); internal typedefs such as `pgParameterStatus` (`libpq-int.h:276`) and `pg_conn_host` (`:367`) lack the `PG` type prefix; the three oldest public enums (`ConnStatusType`, `PostgresPollingStatusType`, `ExecStatusType`) have none.
  - Areas reached: A only.
- **Check:** Every new opaque handle in the public header is declared `typedef struct pg_<thing> PG<thing>;`.
- **Applies when:** A C library exporting handle types into an application's namespace.
- **Don't apply when:** Languages with namespaces.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### PGCLIENT-NAM-004: Name function variants with fixed suffixes in the file's own case style: `_internal`/`Internal` for the shared worker behind several entry points, `Conn` for the connection-aware form of an older connection-less function, `_v` for the `va_list` form, `_extended` for a flags argument, `_mul`/`_array` for checked count-times-size, `Enc` for an explicit-encoding form, `NoError` for the non-exiting form, and `_or_exit` for the exiting form.

- **Rationale:** A reader can tell from the name what a variant adds or drops, and all variants of one operation sort together.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:104-111` `pqGets_internal` behind `pqGets`/`pqGets_append`; `:650-654` `pqReadData_internal`, the "Workhorse for pqReadData()".
  - `src/interfaces/libpq/fe-exec.c:4107` `PQescapeStringInternal` shared by `:4213` `PQescapeStringConn` and `:4235` `PQescapeString`; `:4471` `PQescapeByteaInternal` behind `:4595` `PQescapeByteaConn` and `:4611` `PQescapeBytea`; `src/interfaces/libpq/fe-lobj.c:647` `lo_import_internal`.
  - `src/interfaces/libpq/fe-auth.c:1408` `PQencryptPasswordConn` beside `:1365` `PQencryptPassword`.
  - `src/fe_utils/print.c:3101-3108` `PageOutputInternal`, the "Private version" behind `PageOutput`.
  - `src/fe_utils/option_utils.c:120-125` `check_mut_excl_opts_internal`: "Don't call this directly. Use the check_mut_excl_opts() macro"; macro at `src/include/fe_utils/option_utils.h:29-32`.
  - `src/include/common/logging.h:97-102` `pg_log_generic` / `pg_log_generic_v`.
  - `src/include/common/fe_memutils.h:40` `pg_malloc_extended`, `:49-52` `pg_malloc_mul` ..., `:67` `pg_malloc_array`; `src/common/fe_memutils.c:29` `pg_malloc_internal`.
  - `src/include/fe_utils/string_utils.h:27-30` `fmtId` / `fmtIdEnc`, `:36-39` `appendStringLiteral` / `appendStringLiteralConn`, `:46-47` `appendShellString` / `appendShellStringNoError`; `src/include/common/username.h:12-13` `get_user_name` / `get_user_name_or_exit`.
  - Areas reached: A, B, C, E, F.
- **Check:** For each family of related functions, variant names differ only by these suffixes. A violation is `fmtId2`, `get_user_name_safe`, or a macro-wrapped implementation exposed under a plain name.
- **Applies when:** An API offers the same operation with different error, argument, encoding or allocation behaviour.
- **Don't apply when:** Languages with overloading or keyword arguments where one name suffices.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-NAM-005: Give frontend stand-ins for server facilities the server's own names (`palloc`, `pfree`, `pstrdup`, `MCXT_ALLOC_*`, `MaxAllocSize`), and give wrappers that add project behaviour to a libc call a `pg_` prefix.

- **Rationale:** Same names let one source file compile against either runtime without an `#ifdef` at each call. The `pg_` prefix marks "the project's version of the libc call, with project semantics", so it is never confused with the raw call.
- **Evidence:**
  - `src/include/common/fe_memutils.h:24-31` flags "deliberately named the same as the backend flags"; `:77-84` "Equivalent functions, deliberately named the same as backend functions"; `:22` `MaxAllocSize` made "the same as the backend's value" (`:18-20`).
  - `src/common/fe_memutils.c:116-118`: "Frontend emulation of backend memory management functions. Useful for programs that compile backend files."
  - Shared files call the server names: `src/common/compression.c:254` `palloc`, `src/common/rmtree.c:67` `palloc_array`, `src/common/config_info.c:44` `pstrdup`; psql frontend code does too: `src/bin/psql/command.c:955` `pfree`, `:2811` `pstrdup`.
  - `pg_` wrappers: `src/include/common/fe_memutils.h:37-42` `pg_strdup`, `pg_malloc`, `pg_free`; `src/common/exec.c:282-283` `pg_realpath`; `src/include/common/ip.h:23` `pg_getaddrinfo_all`; `src/include/common/file_utils.h:55` `pg_pwritev_with_retry`.
  - Areas reached: F (definitions) and D (use).
- **Check:** A frontend replacement for a server facility reuses the server name; a wrapper that adds behaviour to a libc call is `pg_<call>`. A violation is `fe_alloc()` or an unprefixed `realpath_wrapper()`.
- **Applies when:** Code is shared between two runtimes with parallel facilities.
- **Don't apply when:** There is only one runtime, or the two facilities behave differently enough that a shared name would mislead.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-NAM-006: Name functions by role family, with the user-visible command attached: `exec_command_<cmd>` for each backslash-command parser, `do_<op>` for the operation it performs, `<var>_hook` / `<var>_substitute_hook` for variable hooks, `describeX`/`listX` for `\d` commands with the command in a comment on both prototype and definition, and `print_<format>_text` / `print_<format>_vertical` / `<format>_escaped_print` for each output format.

- **Rationale:** The families separate parsing a command from doing the work, so `do_*` functions can be reached from the command line, from `-c` and from each other; a fixed pair of printer names makes a missing orientation visible and keeps the format dispatch mechanical; and the command-to-function mapping is one grep away.
- **Evidence:**
  - `src/bin/psql/command.c:62-160` one `exec_command_<name>` prototype per command; `:165-167` `ignore_slash_options`, `ignore_slash_filepipe`, `ignore_slash_whole_line`; `:174-180` `do_connect`, `do_edit`, `do_shell`, `do_watch`.
  - `src/bin/psql/copy.c:268` `do_copy`; `src/bin/psql/large_obj.c:142`, `:176`, `:239` `do_lo_export`, `do_lo_import`, `do_lo_unlink`; `src/bin/psql/startup.c:613` `-P` calls `do_pset` directly.
  - `src/bin/psql/startup.c:868-1217`: hook functions all named `<var>_hook` or `<var>_substitute_hook` (e.g. `:915` `fetch_count_substitute_hook`, `:923` `fetch_count_hook`), registered from `:1227`.
  - `src/bin/psql/describe.h:12-13` `/* \da */ describeAggregates`, `:26-27` `/* \dT */`, `:70-71` `/* \dt, \di, \ds, \dS, etc. */ listTables`; checked: all 40 prototypes in the file carry such a comment. Definitions open with the command: `src/bin/psql/describe.c:73-78` `\da`, `:144-149` `\dA`, `:219-224` `\db`, `:638-643` `\dT`.
  - `src/fe_utils/print.c:438` `print_unaligned_text`, `:529` `print_unaligned_vertical`, `:1883` `print_csv_text`, `:1923` `print_csv_vertical`, `:1996` `print_html_text`, `:2085` `print_html_vertical`; escapers `:1843` `csv_escaped_print`, `:1955` `html_escaped_print`, `:2171` `asciidoc_escaped_print`, `:2395` `latex_escaped_print`, `:2813` `troff_ms_escaped_print`; dispatch pairs at `:3680-3735`, where `PRINT_LATEX_LONGTABLE` reuses `print_latex_vertical` (`:3724-3728`).
  - Areas reached: D, E.
- **Check:** In a command interpreter, argument-parsing handlers and operation functions have distinct prefixes; each format value has a `_text` and a `_vertical` printer (or a documented reuse); each exported describe function carries its `\cmd` comment at prototype and definition. A violation is a handler that does the work inline and is then copied when a second entry point needs it.
- **Applies when:** An interpreter or CLI with many commands, some reachable from several entry points, or one data model rendered through several formats.
- **Don't apply when:** Commands are trivial one-liners, or a table already documents the command-to-function mapping.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-NAM-007: Refer to wire message types by the named `PqMsg_*` constants, never by character literals.

- **Rationale:** Several frontend and backend messages share a type byte; names make direction and meaning explicit wherever a message is built, parsed or traced.
- **Evidence:**
  - `src/include/libpq/protocol.h:19-27`: the constants (`PqMsg_Query 'Q'`, `PqMsg_Parse 'P'` ...).
  - `src/interfaces/libpq/fe-protocol3.c:38-46` `VALID_LONG_MESSAGE_TYPE` and `:153` `id == PqMsg_NotificationResponse`.
  - `src/interfaces/libpq/fe-exec.c:1472` `pqPutMsgStart(PqMsg_Query, conn)`, `:1585` `PqMsg_Parse`; `src/interfaces/libpq/fe-trace.c:659-661` `case PqMsg_ParseComplete:`.
  - `src/interfaces/libpq/fe-auth.c:137` `PqMsg_GSSResponse`, `:665` `PqMsg_SASLInitialResponse`, `:860` `PqMsg_PasswordMessage`; `src/interfaces/libpq/fe-connect.c:4026` `PqMsg_AuthenticationRequest`.
  - Search: `PqMsg_` occurs 44 times in fe-protocol3.c, 27 in fe-exec.c, 40 in fe-trace.c, 9 in fe-connect.c, 5 in fe-auth.c; `pqPutMsgStart('` occurs nowhere (the other calls pass a variable). Not covered: payload values (`fe-protocol3.c:1784-1790` switches on transaction-status letters) and the one-byte replies to SSL and GSS negotiation requests, which are not protocol messages (`fe-connect.c:3806-3829` `SSLok == 'S'`).
  - Areas reached: A, B, C.
- **Check:** `pqPutMsgStart(` calls and `case` labels or comparisons on message ids use `PqMsg_` constants. A violation is `case 'T':` on a message type.
- **Applies when:** Code encodes or decodes a protocol with single-byte or numeric message codes.
- **Don't apply when:** The protocol is text with self-describing keywords.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-NAM-008: Name the variables, fields and functions that implement a published algorithm with the specification's own terms, even where they break the usual snake_case.

- **Rationale:** A reviewer checking the code against RFC 5802 or RFC 3454 can match each line to the spec without a translation table; for security code, being checkable against the spec matters more than uniform style.
- **Evidence:**
  - `src/common/scram-common.c:38` `scram_SaltedPassword`, `:112` `scram_H`, `:142` `scram_ClientKey`, `:172` `scram_ServerKey`: RFC 5802 names inside an otherwise snake_case API.
  - `src/interfaces/libpq/fe-auth-scram.c:66` field `SaltedPassword`, `:68-69` `client_first_message_bare`, `client_final_message_without_proof`, `:80` `ServerSignature`; `:770-772` locals `StoredKey`, `ClientKey`, `ClientSignature`.
  - `src/common/saslprep.c:1159-1185` `contains_RandALCat`, `RandALCat_codepoint_ranges`, `LCat_codepoint_ranges`, from RFC 3454 section 6, which the comment at `:1144-1157` quotes.
  - Areas reached: C only.
- **Check:** Where code implements an RFC, its identifiers appear in the RFC. A violation is a renamed concept (`derived_key` for SaltedPassword) a reader has to map by hand.
- **Applies when:** The code implements a cryptographic or protocol specification.
- **Don't apply when:** The specification's names collide with existing project identifiers or are ambiguous outside the spec.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-NAM-009: Name TAP scripts `t/NNN_topic.pl`, list each one explicitly in `meson.build`, and spell options to the project's installed programs in long form, pairing option and value with a fat comma.

- **Rationale:** The number fixes run order and leaves gaps for later insertions; the explicit list shows reviewers the suite and means an unregistered script does not silently run under one build system only. Long options are self-describing in a test read years later, and `'--opt' => value` makes the argument list scan as a set of settings.
- **Evidence:**
  - `src/interfaces/libpq/meson.build:158-163` `t/001_uri.pl` to `t/006_service.pl`; `src/bin/psql/meson.build:77-80` `001_basic`, `010_tab_completion`, `020_cancel`, `030_pager` (numbered with gaps); `src/test/authentication/meson.build:12-18`; `src/test/ssl/meson.build:13-16`.
  - Search: all 18 TAP scripts in the area's `t/` directories match `NNN_topic.pl` and each is listed in its directory's `meson.build` (`src/test/ssl/t/SSL/` is a directory of Perl modules, not scripts).
  - `src/bin/psql/t/001_basic.pl:224-228` `'--no-psqlrc'`, `'--set' => 'ON_ERROR_STOP=1'`, `'--command' => ...`; `src/bin/psql/t/020_cancel.pl:27`; `src/interfaces/libpq/t/005_negotiate_encryption.pl:677` `'--no-password', '--command' => 'SELECT current_enc()'`; `src/test/ssl/t/001_ssltests.pl:648-653` `'--field-separator' => ','`, `'--dbname' => ...`.
  - Exceptions: test drivers that only take short options use them (`src/test/modules/libpq_pipeline/t/001_libpq_pipeline.pl:38` `'-r'`, matching `getopt(argc, argv, "r:t:")` at `libpq_pipeline.c:2192`; the test_json_parser scripts), as do external tools (`src/bin/psql/t/030_pager.pl:23` `'wc', '-l'`).
  - Areas reached: G only.
- **Check:** Every file in `t/` matches `^\d{3}_[a-z0-9_]+\.pl$` and appears in the build's test list; options passed to the project's installed programs use the long form. A violation is an unnumbered or unlisted script, or `'-c'` passed to psql.
- **Applies when:** Tests are separate scripts run by a harness and invoke the project's own CLI programs.
- **Don't apply when:** The harness discovers tests by naming convention and has no ordering need; the program has no long options; the short form is what is under test.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## API: Interface design

### PGCLIENT-API-001: Build every blocking libpq call as a wait loop over the non-blocking primitives (`Start`/`Poll`, `PQsend*`/`PQgetResult`), so the blocking and non-blocking forms share one code path.

- **Rationale:** The asynchronous form is the real implementation; the blocking form only starts, waits on the socket and polls or collects again. Behaviour cannot drift between the two forms, and the connect, cancel and reset APIs all reuse the same wait loop.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:824-833`: `PQconnectdb` is `PQconnectStart` followed by `pqConnectDBComplete`.
  - `src/interfaces/libpq/fe-connect.c:2821-2891`: `pqConnectDBComplete` waits with `pqWaitTimed` according to the last poll result, then calls `PQconnectPoll` (or `PQcancelPoll`) again; it contains no protocol logic.
  - `src/interfaces/libpq/fe-connect.c:2765-2773`: `pqConnectDBStart` runs the first poll step itself "because callers expect a success return from this routine to mean that we are in PGRES_POLLING_WRITING".
  - `src/interfaces/libpq/fe-cancel.c:189-195`: `PQcancelBlocking` is `PQcancelStart` then the same `pqConnectDBComplete`; `:237-240` `PQcancelPoll` hands every state but the last to `PQconnectPoll`.
  - `src/interfaces/libpq/fe-exec.c:2279-2286`, `:2302-2308`, `:2327-2331`, `:2348-2354`: `PQexec`, `PQexecParams`, `PQprepare` and `PQexecPrepared` are each `PQexecStart` + the matching `PQsend*` + `PQexecFinish`.
  - `src/interfaces/libpq/fe-protocol3.c:2135-2139`: `pqEndcopy3` returns early in non-blocking mode and otherwise waits with `PQgetResult`.
  - Exception: the fast-path `PQfn` keeps its own protocol path and is refused in pipeline mode (`src/interfaces/libpq/fe-exec.c:3032-3036`).
  - Areas: A and B (libpq connections and queries). Consumers such as `src/fe_utils/parallel_slot.c:255-275` also wait over `PQconsumeInput`/`PQisBusy`, but they do not offer two forms, so the rule stays local to libpq.
- **Check:** For each operation offered in blocking and non-blocking form, the blocking function contains only start, wait and poll/collect calls. A violation is protocol sending or message parsing written inside the blocking function.
- **Applies when:** An API offers both synchronous and event-loop-friendly forms of the same operation.
- **Don't apply when:** Only one form is offered, or the blocking form needs a fundamentally different protocol (as `PQfn` does).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-002: Make public entry points and destructors accept a NULL handle and return a documented neutral value (NULL, 0, -1, `CONNECTION_BAD`, `PGRES_FATAL_ERROR`, a fixed message) instead of crashing.

- **Rationale:** Constructors return NULL on out-of-memory, and callers often pass the result straight on (`PQresultStatus(PQexec(...))`). NULL tolerance turns that into a reported failure rather than a crash and keeps error checks in one place.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:7605-7611`: `PQstatus(NULL)` returns `CONNECTION_BAD`; `:7668-7672` `PQerrorMessage(NULL)` returns "connection pointer is NULL".
  - `src/interfaces/libpq/fe-connect.c:5321-5329`: `PQfinish(NULL)` is a no-op; `:7489-7493` `PQconninfoFree(NULL)` likewise.
  - `src/interfaces/libpq/fe-cancel.c:374-375`, `:556-562`: `PQgetCancel` and `PQcancel` check for a missing object.
  - `src/interfaces/libpq/pqexpbuffer.c:113-121`, `:145-148`: `destroyPQExpBuffer` and `resetPQExpBuffer` accept NULL.
  - `src/interfaces/libpq/fe-exec.c:732-734`: `PQclear` "As a convenience, do nothing for a NULL pointer"; `:3444-3445` `PQresultStatus(NULL)` is `PGRES_FATAL_ERROR`; `:3460-3461` the error message is "".
  - `src/interfaces/libpq/fe-trace.c:37-38`, `:51-52`; `src/interfaces/libpq/libpq-events.c:46-47`, `:102-103`; `src/interfaces/libpq/fe-lobj.c:852-854`: tracing, events and large objects return early on a NULL connection.
  - `src/interfaces/libpq/fe-lobj.c:75-76`: `lo_open` relies on `PQresultStatus(NULL)` being an error.
  - `src/common/hmac_openssl.c:175-176`, `:221-222`, `:247-248` return -1 on a NULL context, `:316-317` make free a no-op, `:338-339` make `pg_hmac_error(NULL)` return "out of memory"; `src/common/cryptohash_openssl.c:182-183`, `:328-329`, `:355-356` do the same. `src/interfaces/libpq/fe-auth-scram.c:779` relies on it: `*errstr = pg_hmac_error(NULL); /* returns OOM */`.
  - `src/fe_utils/conditional.c:32-33`: `conditional_stack_reset` returns at once on NULL.
  - Exceptions: `PQcancelReset` (`src/interfaces/libpq/fe-cancel.c:337-345`) and `PQcancelPoll` (`:226-237`) dereference their argument without a check.
  - Areas: A, B, C, D.
- **Check:** The first statement of each public function or destructor taking a handle tests it for NULL and returns the failure or empty value of that function's return convention.
- **Applies when:** C APIs whose constructors may return NULL and whose callers chain calls.
- **Don't apply when:** Internal functions whose callers already guarantee a valid handle (checking there hides bugs), or languages with non-null types or exceptions that reject the argument.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-API-003: Return a connection object even when setup fails, carrying the failure status and message; reserve NULL for out-of-memory on the object itself, and require the caller to free the object in every case.

- **Rationale:** The caller can always read why a connection failed with `PQerrorMessage`, and has one cleanup rule (always `PQfinish`). NULL alone could not say whether memory ran out or the server refused.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:860-868`: "If NULL is returned, a malloc error has occurred ... If the status field of the connection returned is CONNECTION_BAD, an error has occurred. In this case you should call PQfinish on the result".
  - `src/interfaces/libpq/fe-connect.c:766-767`: "You should call PQfinish (if conn is not NULL) regardless of whether this call succeeded".
  - `src/interfaces/libpq/fe-connect.c:4696-4704`: `PQconnectPoll` keeps the socket open on error; it is closed in `PQfinish`, "which is compulsory even after an error".
  - `src/interfaces/libpq/fe-cancel.c:76-80`, `:176-179`: `PQcancelCreate` returns a failed `PGcancelConn` with a message (including for a NULL connection and for out-of-memory after the object exists) rather than NULL.
  - `src/interfaces/libpq/fe-cancel.c:383-398`: the older `PQgetCancel` explains why returning NULL was the wrong design: "no way for the caller to distinguish "out of memory" from "server did not send a cancel key"", and names `PQcancelCreate` as the modern form.
  - Areas: A only (connection and cancel-connection constructors).
- **Check:** Constructors that can fail for reasons other than allocation return an object with an error state and message; their documentation says the destructor must be called on every non-NULL result.
- **Applies when:** Object creation can fail in ways the caller wants explained.
- **Don't apply when:** The language has exceptions or result types that carry the error.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-004: Keep the public API append-only: never remove or renumber an enum value, keep obsolete functions as working stubs, announce each new feature with a `LIBPQ_HAS_*` macro, and keep documented poor behaviour with a comment naming compatibility as the reason.

- **Rationale:** libpq is linked by unknown applications built against older headers. Append-only enums and stubs keep them working; feature macros let applications test for features at compile time instead of comparing versions; a compatibility comment stops a later maintainer from "fixing" behaviour that callers depend on.
- **Evidence:**
  - `src/interfaces/libpq/libpq-fe.h:82-86`: "values which become unused should never be removed, nor should constants be redefined".
  - `src/interfaces/libpq/libpq-fe.h:104`: `CONNECTION_SETENV, /* This state is no longer used. */`; `:125` `PGRES_POLLING_ACTIVE /* unused; keep for backwards compatibility */`; `:175-178` the `PGPing` order "should not be altered".
  - `src/interfaces/libpq/libpq-fe.h:32-70`: `LIBPQ_HAS_PIPELINING`, `LIBPQ_HAS_ASYNC_CANCEL` and the rest, grouped by the release that added them.
  - `src/interfaces/libpq/fe-connect.c:7585-7595`: `PQtty` "No longer does anything, but the function remains for API backwards compatibility".
  - `src/interfaces/libpq/fe-exec.c:155-157`: `PQmakeEmptyPGresult` keeps a vestigial error-message copy because "that behavior is documented for outside callers"; `:2382-2384` silently discards unread results, "probably poor design, but it's here for backward compatibility"; `:2432-2436` returns the last result "For backwards compatibility".
  - `src/interfaces/libpq/fe-protocol3.c:2148-2153`: `PQendcopy` reports errors as notices "For backwards-compatibility reasons".
  - `src/interfaces/libpq/fe-lobj.c:149-157`: `lo_truncate` keeps its `size_t` signature and rejects values over `INT_MAX`.
  - `src/interfaces/libpq/fe-print.c:64-66`, `:170-175`: `PQprint` is kept for external users and examines only `PAGER` "in the name of backwards compatibility".
  - `src/interfaces/libpq/fe-secure.c:110-131`: `PQinitSSL` and `PQinitOpenSSL` are no-ops that remain "for backwards API compatibility"; `src/interfaces/libpq/fe-auth.c:1357-1362` keeps `PQencryptPassword`, marked deprecated in favour of `PQencryptPasswordConn`.
  - `src/interfaces/libpq/exports.txt:1-12`: every exported function has a fixed ordinal number.
  - Areas: A, B, C.
- **Check:** Diffs never delete or reorder public enum members or exported functions; each new public function or enum value comes with a `LIBPQ_HAS_*` macro; odd public behaviour carries a comment naming the compatibility reason. A violation is changing such behaviour without a deprecation or release note.
- **Applies when:** A widely linked library with a long compatibility promise.
- **Don't apply when:** Internal APIs, or projects that break compatibility on major versions.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-API-005: Implement a family of variants as thin wrappers over one static workhorse that takes the differing choice as a flag or extra parameter.

- **Rationale:** Variants (with or without flush, literal or identifier, with or without an OID, explicit or default encoding) differ in one decision; a single body keeps the logic in one place.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:1433-1442`: `PQsendQuery`/`PQsendQueryContinue` call `PQsendQueryInternal(conn, query, newQuery)`.
  - `src/interfaces/libpq/fe-exec.c:3303-3316`: `PQpipelineSync`/`PQsendPipelineSync` call `pqPipelineSyncInternal(conn, immediate_flush)`.
  - `src/interfaces/libpq/fe-exec.c:4417-4427`: `PQescapeLiteral`/`PQescapeIdentifier` call `PQescapeInternal(..., as_ident)`.
  - `src/interfaces/libpq/fe-exec.c:2996-3006`: `PQfn` calls `PQnfn` with `-1` for the buffer size.
  - `src/interfaces/libpq/fe-lobj.c:626-644`: `lo_import`/`lo_import_with_oid` call `lo_import_internal`.
  - `src/interfaces/libpq/fe-connect.c:788-799`, `:841-850`: `PQpingParams` and `PQping` differ only in the start call and share `internal_ping`.
  - `src/fe_utils/string_utils.c:248-251`, `:296-299`: `fmtId`/`fmtQualifiedId` call `fmtIdEnc`/`fmtQualifiedIdEnc` with `getFmtEncoding()`.
  - Areas: A, B, F.
- **Check:** Look for near-duplicate public functions; they should share a body and differ only in the argument they pass.
- **Applies when:** Two or more entry points differ in a small, nameable choice.
- **Don't apply when:** The variants diverge in most of their logic; a flag-driven body then becomes harder to read than two functions.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-API-006: Write the core of a fallible operation so it returns failure with an error code or message (through an out-parameter, a result field or the context's error buffer), never by printing or exiting; offer "report and exit" only as a thin wrapper or a flag on top.

- **Rationale:** Interactive tools want to die with a message, but libpq, shared `src/common` code and callers that retry must see the failure and report it their own way (`pg_log_*`, a libpq error buffer, `ereport`). Building the dying form on the returning form serves both without duplicating logic. Context-free primitives hand back a static string, which needs no freeing and still works when memory is exhausted.
- **Evidence:**
  - `src/fe_utils/string_utils.c:575-589`: "appendShellString() simply prints an error and dies ... appendShellStringNoError() omits those characters ... and returns false"; the first calls the second.
  - `src/common/username.c:26-28`: `get_user_name` "On error, returns NULL and sets *errstr to point to a palloc'd message", built at `:43-45`; `:73-86` `get_user_name_or_exit` wraps it and exits.
  - `src/fe_utils/connect_utils.c:32-33`, `:109-116`: `connectDatabase` takes `fail_ok`; it returns NULL when set and otherwise calls `pg_fatal`.
  - `src/include/common/compression.h:39`: `char *parse_error; /* NULL if parsing was OK, else message */`; `src/common/compression.c:137-140` "The caller may free this error message"; `:388` `validate_compress_specification` returns the message or NULL.
  - `src/include/common/jsonapi.h:146-149`: actions return `JsonParseErrorType`; `src/common/jsonapi.c:2447-2456` `json_errdetail` builds the message on request.
  - `src/common/scram-common.c:33-35`: "Returns 0 on success, -1 on failure with *errstr pointing to a message"; set at `:53`, `:69`, `:268`, `:281`.
  - `src/common/hmac_openssl.c:329-339` and `src/common/cryptohash_openssl.c:342-356`: `pg_*_error` returns "a static string".
  - `src/interfaces/libpq/fe-auth-scram.c:908-916`, `:931`, `:940`: `pg_fe_scram_build_secret` follows the same `errstr` contract; `src/interfaces/libpq/fe-auth.c:834-838`, `:1474-1478` fold it into "could not encrypt password: %s".
  - `src/interfaces/libpq/fe-connect.c:6198-6206`: `PQconninfoParse` reports through `char **errmsg`, "a malloc'd string on failure".
  - Areas: A, C, F.
- **Check:** In libpq and in files compiled for both backend and frontend, look for output or exit calls outside `#ifdef FRONTEND` blocks; for functions that exit on error, ask whether a non-exiting core exists. A violation is a shared parser that prints its own errors, or an operation whose only implementation calls `exit()`.
- **Applies when:** Library-style code with several kinds of caller.
- **Don't apply when:** Application code with one well-defined error channel, or an operation only ever used where termination is the only sane outcome.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-007: Keep a negative outcome (no match, not ready, timed out, rejected input) apart from "could not carry out the operation" in the return value, using a three-way int, a separate out-parameter or a result enum.

- **Rationale:** A certificate that does not match, a signature that does not verify, a password SASLprep rejects, a timeout or a would-block each needs different handling from an out-of-memory or library error. Merged into one value, the code could not phrase an accurate message and could mistake an internal failure for a permitted result.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure-common.c:80-81`: "Returns 1 if the name matches, and 0 if it does not. On error, returns -1"; the IP variant at `:150-151` says the same.
  - `src/interfaces/libpq/fe-auth-scram.c:838-845`: `verify_server_signature` returns false only for a processing error and reports the comparison through `bool *match`; the caller at `:275-287` handles each case with its own message.
  - `src/include/common/saslprep.h:20-26`: `SASLPREP_OOM`, `SASLPREP_INVALID_UTF8`, `SASLPREP_PROHIBITED`; `src/interfaces/libpq/fe-auth-scram.c:126-142` fails only on OOM and uses the raw password for the other two.
  - `src/interfaces/libpq/fe-auth-sasl.h:28-34`: the SASL exchange status is an enum (`SASL_COMPLETE`, `SASL_FAILED`, `SASL_CONTINUE`, `SASL_ASYNC`), not a bool.
  - `src/interfaces/libpq/fe-misc.c:1173`: `pqWaitTimed` "Returns -1 on failure, 0 if the socket is readable/writable, 1 if it timed out".
  - `src/interfaces/libpq/fe-exec.c:2708-2709`: `PQputCopyData` returns 1, 0 if data could not be sent yet, or -1 on error; `:2827-2830` `PQgetCopyData` separates "no row yet" (0), end of copy (-1) and error (-2).
  - Areas: A, B, C.
- **Check:** For each predicate or I/O call that can fail internally (allocation, library call, socket error), see whether the return type can express every outcome. A violation is a `bool` predicate that returns false on both "no match" and "malloc failed".
- **Applies when:** A check calls anything that can fail, and failure and refusal lead to different handling or messages.
- **Don't apply when:** The predicate is pure and cannot fail.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-008: Give every out-parameter a defined value on failure: set result pointers, lengths and flags to their failure value on entry, before any exit; write value parsers as `bool Parse(value, name, *result)` that store into `*result` only on success and stay silent when `name` is NULL.

- **Rationale:** Functions with many exits must never leave the caller with an uninitialised pointer or length that it later frees or trusts, so outputs are set first. Value parsers instead leave the caller's current setting intact on failure, so an assign hook can reject a bad value without resetting state, and the NULL-name form lets callers probe ("is this a boolean?") without printing a spurious error.
- **Evidence:**
  - `src/interfaces/libpq/fe-auth-scram.c:217-218`: `*output = NULL; *outputlen = 0;` at the top of `scram_exchange`.
  - `src/common/saslprep.c:1061-1062`: "Ensure we return *output as NULL on failure".
  - `src/interfaces/libpq/fe-secure-common.c:95`, `:169`: `*store_name = NULL;` before checks that can return early; `src/interfaces/libpq/fe-secure-openssl.c:380` `*len = 0;`; `src/interfaces/libpq/fe-auth.c:1072` `*async = false;`.
  - `src/interfaces/libpq/fe-connect.c:8246`: `pqParseIntParam` sets `*result = 0` before parsing and stores the value only at `:8269`.
  - `src/bin/psql/variables.c:96-106`: "store it in *result. Otherwise don't clobber *result" and "Pass name == NULL to suppress the error report".
  - `src/bin/psql/variables.c:167-172`: `errno = 0; strtol`, then `*end == '\0' && end != value && numval == (int) numval` before `*result` is written; `:184-229` the same contract for doubles with min/max.
  - `src/bin/psql/startup.c:983`, `:1032`: probes with `name == NULL`; `src/bin/psql/command.c:658-660`, `:3724` `\connect -reuse-previous=` and `\if` reuse `ParseVariableBool` with a descriptive name.
  - `src/fe_utils/option_utils.c:43-46`, `:81-82`: `option_parse_int` stores into `*result` only after every check passes.
  - Areas: A, C, D, F.
- **Check:** In functions with pointer out-parameters, either the first statements assign them, or the function is a parser documented as leaving `*result` untouched on failure. A violation is a `return` before an out-parameter is first written, a parser that writes a default into `*result` on failure, or one that always prints.
- **Applies when:** A function returns data through pointers and has more than one exit, or user-supplied settings are validated before being committed.
- **Don't apply when:** The caller always aborts on failure, so the extra contract buys nothing.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-API-009: Represent stateful objects as handles to a hidden or pointer-typedef'd struct with a fixed lifecycle family (create/init/update/final/free/error; create/destroy plus documented reset or finish), where each verb's relation to the others is documented.

- **Rationale:** Callers pass handles, not structs, so implementations (OpenSSL objects, lexer internals) can change without touching callers. Separate lifecycle verbs let one long-lived object be reused across many inputs, and documenting that, say, `reset` empties without freeing lets error recovery do just one step.
- **Evidence:**
  - `src/include/common/hmac.h:20-28`: "opaque context, private to each HMAC implementation", `typedef struct pg_hmac_ctx pg_hmac_ctx;` and `pg_hmac_create/init/update/final/free/error`; `src/include/common/cryptohash.h:29-30` does the same.
  - `src/interfaces/libpq/fe-auth-sasl.h:46-66`: SASL mechanism state is a `void *` returned by `init()` and passed back to the other callbacks.
  - `src/interfaces/libpq/pqexpbuffer.h:51`: `typedef PQExpBufferData *PQExpBuffer`; `:92-130` pairs `createPQExpBuffer`/`destroyPQExpBuffer` and `initPQExpBuffer`/`termPQExpBuffer`, with `resetPQExpBuffer` to empty.
  - `src/include/fe_utils/psqlscan.h:27`, `:73-74`: `typedef struct PsqlScanStateData *PsqlScanState`, `psql_scan_create`/`psql_scan_destroy`.
  - `src/fe_utils/psqlscan.l:1345-1352`: `psql_scan_finish` "does not reset the lexer scan state; that can be done by psql_scan_reset(), which is an orthogonal operation", and "It is legal to call this when not scanning anything"; `:1370-1379` when to call `psql_scan_reset`.
  - `src/include/fe_utils/conditional.h:65-77`: `typedef struct ConditionalStackData *ConditionalStack` with create/reset/destroy; `src/fe_utils/conditional.c:26-47` `reset` empties the stack without freeing it and `destroy` calls `reset` then frees.
  - `src/bin/psql/variables.h:72-75`: `typedef struct _variable *VariableSpace` with `CreateVariableSpace`.
  - Areas: A, C, D.
- **Check:** Look for pointer-typedef or incomplete-struct handles with paired lifecycle functions. A violation is a struct body exposed where only a handle is needed, a struct passed by value across modules, or a "reset" that also frees, so callers cannot reuse the object.
- **Applies when:** An object owns resources and is reused across many inputs, or wraps a third-party library.
- **Don't apply when:** Objects are short-lived value types, or callers need stack allocation of a stable layout for speed.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-API-010: Expose a process-wide customisation point as a file-static (or exported) function pointer with a setter, and make NULL mean the default: either the setter maps NULL to an exported default, or every call site checks for NULL.

- **Rationale:** A program (psql, an application) changes one behaviour of a shared module (where a buffer comes from, what to print before a log line, what to do on Ctrl-C, how to lock or prompt) without the module knowing about the program. Exporting the default lets applications wrap it instead of replacing it blind, and the NULL rule means the module never calls through a NULL pointer.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:516`: `pgthreadlock_t pg_g_threadlock = default_threadlock;`; `:8338-8348` `PQregisterThreadLock` maps NULL to `default_threadlock` and returns the previous handler; `:8351-8355` `PQgetThreadLock`.
  - `src/interfaces/libpq/fe-auth.c:1588-1606`: `PQauthDataHook` initialised to `PQdefaultAuthDataHook`; `PQgetAuthDataHook`; `PQsetAuthDataHook` maps NULL to the default.
  - `src/interfaces/libpq/fe-secure-openssl.c:1936-1963`: `PQdefaultSSLKeyPassHook_OpenSSL`, `PQgetSSLKeyPassHook_OpenSSL`, `PQsetSSLKeyPassHook_OpenSSL`; `:1975-1978` falls back to the default at call time when the hook is NULL. `src/interfaces/libpq/fe-secure.c:482-501` keeps the three functions as stubs in builds without OpenSSL, so the API is always present.
  - `src/fe_utils/string_utils.c:28`: `PQExpBuffer (*getLocalPQExpBuffer) (void) = defaultGetLocalPQExpBuffer;` with `:37-39` "You can replace this with a custom version by setting the getLocalPQExpBuffer function pointer".
  - `src/common/logging.c:26-27`: `log_pre_callback`, `log_locus_callback`; setters at `:197-207`; called only when set at `:258-262`.
  - `src/fe_utils/cancel.c:68`: `cancel_callback`, set by `setup_cancel_handler` at `:185`, called only if non-NULL at `:159-160`.
  - Areas: A, C, F.
- **Check:** Each global hook pointer has one setter and either a default installed for NULL or a NULL check at every call site. A violation is a hook called without a NULL fallback, or `#ifdef PSQL`-style program knowledge inside a shared module in place of a hook.
- **Applies when:** A library or shared module lets programs override one behaviour across the process.
- **Don't apply when:** The callback is per-object or per-instance in multi-threaded code; store it in the object instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-011: Plug interchangeable strategies in as a `const` struct of function pointers chosen once per connection, and document each callback's inputs, outputs, ownership and lifetime in the header next to the member.

- **Rationale:** New SASL mechanisms slot in without changing the negotiation code. The header becomes the full contract for an implementer, including ownership (`output` is malloc'd) and lifetime (`free` runs at connection drop, not at exchange end).
- **Evidence:**
  - `src/interfaces/libpq/fe-auth-sasl.h:43-151`: `pg_fe_sasl_mech` with `init`/`exchange`/`channel_bound`/`free`, each documented with "Input parameters" and "Output parameters" blocks; `:95` "A malloc'd buffer"; `:141-142` "called when the connection is dropped, not when the exchange is completed".
  - `src/interfaces/libpq/fe-auth-scram.c:24-38`: static implementations behind one exported `const pg_fe_sasl_mech pg_scram_mech`.
  - `src/interfaces/libpq/fe-auth.c:503`, `:539`: the negotiation code stores `&pg_scram_mech` in `conn->sasl` (`:546` stores the OAuth mechanism the same way) and afterwards calls only through it (`:622`, `:639`, `:736`, `:1036`).
  - Areas: C only.
- **Check:** Variant behaviour is chosen once by storing a vtable pointer, and the callbacks are static in the implementation file. A violation is a `switch (mechanism)` repeated at each call site, or a callback whose ownership rules exist only in the implementation.
- **Applies when:** There are two or more interchangeable strategies with the same lifecycle.
- **Don't apply when:** There is one variant and no plan for more.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-012: In psql, send user-entered SQL only through the "front door" `SendQuery` and internally generated SQL only through the "back door" `PSQLexec`, each owning its own echo, logging, transaction and result-variable policy.

- **Rationale:** User queries are subject to single-step, `ECHO`, autocommit `BEGIN`, `ON_ERROR_ROLLBACK` savepoints and the `ERROR`/`SQLSTATE`/`ROW_COUNT` variables. Internal queries must not disturb those but must stay visible under `-E`. Two named entry points keep the two policies from mixing.
- **Evidence:**
  - `src/bin/psql/common.c:1116-1120`: "This is the "front door" way to send a query ... To send "back door" queries (generated by slash commands, etc.) in a controlled way, use PSQLexec()".
  - `src/bin/psql/common.c:650-651`: `PSQLexec` "is the way to send "backdoor" queries ... It is subject to -E but not -e".
  - `src/bin/psql/common.c:477-478`: result variables are set "only to the results of queries entered by the user, not queries generated by slash commands".
  - `src/bin/psql/large_obj.c:75`, `:105`: `BEGIN`/`COMMIT` for large-object commands go through `PSQLexec`; `src/bin/psql/command.c:2565` `\password` looks up `CURRENT_USER` the same way.
  - `src/bin/psql/startup.c:372` and `:393`: the `-1` wrapper uses `PSQLexec("BEGIN")`, while `-c` queries use `SendQuery`.
  - `src/bin/psql/describe.c`: 78 `PSQLexec` calls (search), the only way the describe commands query the server.
  - Areas: D and E (both psql).
- **Check:** Grep for direct `PQexec` on the session connection outside these two functions and the transaction-control code inside `SendQuery`. A violation is a backslash command that calls `SendQuery` for its own SQL (clobbering `ROW_COUNT`), or a user query routed around `SendQuery`.
- **Applies when:** An interactive client runs both user statements and its own helper statements on one session.
- **Don't apply when:** The tool sends only user statements.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-API-013: Pass print options down by `const` pointer; a caller that needs a variant copies the global option struct into a local and edits the copy.

- **Rationale:** `pset.popt` is the user's `\pset` state; a describe command that wants a title, no footer or no expanded mode must not leak that into later queries. Struct copy plus `const` parameters make that impossible by construction.
- **Evidence:**
  - `src/include/fe_utils/print.h:227-230`: `printTable(const printTableContent *...)`, `printQuery(..., const printQueryOpt *opt, ...)`.
  - `src/bin/psql/describe.c:82`: `printQueryOpt myopt = pset.popt;`, then `:135-136` edits the copy; 43 such copies in the file (search).
  - `src/bin/psql/describe.c:1594`, `:1638-1640`: copies `pset.popt.topt` and turns off `default_footer` and `expanded`.
  - `src/bin/psql/crosstabview.c:292`, `:441`: `printQueryOpt popt = pset.popt;`.
  - Search: no assignment into `pset.popt` fields in `describe.c` or `crosstabview.c`.
  - Areas: E only.
- **Check:** No code assigns into `pset.popt` fields to tailor one command's output; print entry points take options as `const` pointers.
- **Applies when:** Global user preferences feed a shared renderer and individual callers need per-call overrides.
- **Don't apply when:** The change is meant to persist (that is what `\pset` itself does).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-API-014: Build tables through the `printTableInit` / `printTableAdd*` / `printTable` / `printTableCleanup` sequence, with the cell array sized up front from the column and row counts.

- **Rationale:** A single builder lets every caller (query results, `\d` details, crosstab) reach every format, pager and log-file path; fixing the size at init removes reallocation and lets the add functions detect overruns.
- **Evidence:**
  - `src/include/fe_utils/print.h:215-228`: the builder API.
  - `src/fe_utils/print.c:3198-3207`: "Must be called before any other printTable method ... you must call printTableCleanup"; `:3221-3230` allocates `ncolumns * nrows` cells; `:3306-3309` `printTableAddCell` reports when the count is exceeded.
  - `src/fe_utils/print.c:3771-3825`: `printQuery` itself uses the sequence.
  - `src/bin/psql/crosstabview.c:303`, `:423`, `:427`: init, print, and cleanup under the `error:` label.
  - `src/bin/psql/describe.c:2143-2144` sets `printTableInitialized = true` and `:3756-3757` cleans up only then.
  - Areas: E only.
- **Check:** Each `printTableInit` is matched by exactly one `printTableCleanup` on every path, including error paths; callers never allocate `cells` themselves.
- **Applies when:** Several producers feed one tabular renderer.
- **Don't apply when:** Output is streamed with an unknown row count (the builder needs `nrows`).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-API-015: Identify event-callback registrations by the callback's address, allow each once per object, and deliver teardown events only to callbacks whose setup event succeeded.

- **Rationale:** The address is the lookup key for instance data; tracking `resultInitialized` means a callback never sees DESTROY for an object it failed to set up.
- **Evidence:**
  - `src/interfaces/libpq/libpq-events.c:24-26`: "The same proc can't be registered more than once ... because we use the proc address to identify the event"; `:49-53` rejects duplicates.
  - `src/interfaces/libpq/libpq-events.c:82-88`: the registration is rolled back if `PGEVT_REGISTER` fails; `:193-206` `RESULTCREATE` is fired only where not yet initialised and sets the flag on success.
  - `src/interfaces/libpq/fe-exec.c:742-743`: "only send DESTROY to successfully-initialized event procs"; `:386-387` copies fire only for initialised events, and `:402-405` copied event arrays start with the flag cleared.
  - Areas: B only.
- **Check:** Teardown loops test a per-callback "initialised" flag; registration fails on duplicates.
- **Applies when:** A library lets applications attach callbacks and per-object data.
- **Don't apply when:** Callbacks are stateless and idempotent.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## ERR: Error handling

### PGCLIENT-ERR-001: Report a libpq failure by appending a translatable, newline-free message to the connection's error buffer through `libpq_append_conn_error` (or `libpq_append_error` for a bare buffer), then return the failure code; never overwrite the buffer, and clear it only at the start of a connection attempt or query cycle, and not while pipelined commands are still queued.

- **Rationale:** One failure often has several causes (several hosts, several encryption methods, several errors in one query cycle). Appending keeps all of them, so the final message tells the whole story. One helper handles translation, the trailing newline, errno preservation and a buffer already broken by out-of-memory, so message catalogs hold one form of each string and translators never see newlines. In pipeline mode the buffer belongs to the command already queued, so clearing it would lose that command's errors.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:674-685`: the buffer "is cleared at the start of any connection attempt or query cycle; after that, all code should append messages to it, never overwrite"; `:928-933` `pqClearConnErrorState` is the one reset macro.
  - `src/interfaces/libpq/fe-connect.c:879-883`: "All subsequent steps during connection initialization will only append to that buffer"; `:2410-2431` `emitHostIdentityInfo` speculatively appends "connection to server ... failed: " (without a newline, on purpose) so later errors are attributed to that server.
  - `src/interfaces/libpq/fe-misc.c:1513-1540` `libpq_append_error` and `:1542-1569` `libpq_append_conn_error`: "A newline is automatically appended; the format should not end with a newline", `Assert(fmt[strlen(fmt) - 1] != '\n')` (`:1554`), saves errno (`:1550`), returns at once on a broken buffer (`:1556-1557`), translates (`:1564`), adds the newline (`:1568`).
  - Typical calls: `src/interfaces/libpq/fe-cancel.c:85`; `src/interfaces/libpq/fe-exec.c:1455`; `src/interfaces/libpq/fe-protocol3.c:506-507`; `src/interfaces/libpq/fe-lobj.c:144-146`; `src/interfaces/libpq/fe-auth-scram.c:228`, `:233`; `src/interfaces/libpq/fe-secure-common.c:99`; `src/interfaces/libpq/fe-secure-gssapi.c:208`.
  - Search: `libpq_append_conn_error(` occurs 96 times in fe-connect.c, 7 in fe-misc.c, 6 in fe-cancel.c, 42 in fe-exec.c, 35 in fe-protocol3.c, 23 in fe-lobj.c, 40 in fe-auth.c, 24 in fe-auth-scram.c, 54 in fe-secure-openssl.c, 9 in fe-secure-common.c, 8 in fe-secure-gssapi.c; no `printfPQExpBuffer(&conn->errorMessage, ...)` exists in libpq.
  - Query-cycle resets guarded by the queue: `src/interfaces/libpq/fe-exec.c:1695-1701` ("in pipeline mode with something already queued, the error buffer belongs to that command and we shouldn't clear it"), `:2368-2374`, `:3024-3030`, `:4226-4227`, `:4266-4267`; unguarded resets where pipelining cannot apply: `src/interfaces/libpq/fe-lobj.c:660-661`, `:856-857`, `src/interfaces/libpq/fe-auth.c:1418` (`PQencryptPasswordConn`).
  - Exceptions, each commented: untranslated developer-only or "not supposed to happen" messages are appended raw with their own `\n` (`src/interfaces/libpq/fe-connect.c:2726-2735`, `src/interfaces/libpq/fe-misc.c:341-342`, `src/interfaces/libpq/fe-secure-openssl.c:157-159`, `src/interfaces/libpq/fe-secure-gssapi.c:122-123`, `src/interfaces/libpq/fe-auth.c:471-472`); where a translated message must be built by hand the newline is added after translation ("keep newline out of translated string", `src/interfaces/libpq/fe-secure.c:412-417`); the buffer is also cleared after a successful connection because clients expect it empty (`src/interfaces/libpq/fe-connect.c:4525-4530`), in `pqClosePGconn` (`:5303`) and to replace a known-useless error (ERR-010); the deprecated `PQrequestCancel` writes into the existing buffer because it "dare not try to expand" it (`src/interfaces/libpq/fe-cancel.c:748-749`, `:763-767`).
  - Areas: A (fe-connect.c, fe-misc.c, fe-cancel.c, libpq-int.h), B (fe-exec.c, fe-protocol3.c, fe-lobj.c), C (fe-auth*.c, fe-secure*.c).
- **Check:** Error paths call the append helper with a format that has no trailing `\n`, then return the failure value. A violation is `printfPQExpBuffer`, `resetPQExpBuffer` or direct assignment on the error buffer mid-cycle, a translated format ending in `\n`, an `appendPQExpBufferStr` to the error buffer without a trailing `\n`, a user-facing condition sent through the untranslated raw path, or a query-cycle reset not guarded by an empty command queue.
- **Applies when:** An object accumulates diagnostics across a multi-step operation, especially one that retries over alternatives and has translated messages.
- **Don't apply when:** Each operation reports exactly one error through a return value or exception, or errors are structured values rather than text.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-002: Have the layer that detects a failure write the message once, and have callers pass on only the failure status, with a comment saying the message is already set; a caller that wants a generic fallback adds it only if the callee added nothing.

- **Rationale:** Messages accumulate in one buffer (libpq) or go straight to stderr (psql, frontend utilities). If every layer added its own text, users would see duplicated or contradictory lines. The comment tells the reader why no message appears at a failure return, and function headers say whether the function reports its own errors.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:693`, `:927` `return -1; /* errorMessage already set */`; `:722-724` "pqsecure_read set the error message for us"; `:1187-1188` `return -1; /* errorMessage is already set */`.
  - `src/interfaces/libpq/fe-connect.c:896-898` `/* errorMessage is already set */`; `:3124-3125` and `:3616-3617` `goto error_return; /* message already logged */`.
  - `src/interfaces/libpq/libpq-int.h:855-862`: the TLS layer contract, "On failure, this function is responsible for appending a suitable message to conn->errorMessage".
  - `src/interfaces/libpq/fe-auth.c:1119-1123` "Error message already filled in."; `:1231-1234` "pg_SASL_init already set the error message"; `:1551-1554` "PQescapeLiteral() already registered the error"; `:1249`, `:1256-1263` records `errorMessage.len` and appends "error in SASL authentication" only if it has not grown.
  - `src/interfaces/libpq/fe-auth-scram.c:628` "read_attr_value() has appended an error string"; `:490` "error message is already set on error"; `src/interfaces/libpq/fe-secure-openssl.c:108` "initialize_SSL already put a message in conn->errorMessage".
  - `src/bin/psql/variables.c:277-279` "Returns true if successful, false if not; in the latter case a suitable error message has been printed"; `src/bin/psql/common.c:56` "On error, reports suitable error message and returns false"; `src/bin/psql/startup.c:657-658` `exit(EXIT_FAILURE); /* error already printed */`; `src/bin/psql/copy.c:428-431` "we already reported the error".
  - `src/bin/psql/command.c:515`: backslash handlers turn the bool into `success ? PSQL_CMD_SKIP_LINE : PSQL_CMD_ERROR` and print nothing more (29 occurrences in command.c).
  - `src/common/file_utils.c:329` "Errors are already reported directly by get_dirent_type()"; `src/common/rmtree.c:77-78` `case PGFILETYPE_ERROR: /* already logged, press on */`; `src/common/rmtree.c:45-47` "The details of the problem are reported already".
  - Areas: A (fe-misc.c, fe-connect.c), C (fe-auth.c, fe-auth-scram.c, fe-secure-openssl.c), D (psql), F (file_utils.c, rmtree.c).
- **Check:** Follow a failure path from a leaf to the top: exactly one message should be produced. A failure return with no message nearby carries a comment naming who set it, and the callee's header says it reports. A violation is a caller that appends or logs a vague "operation failed" after a callee has already explained the failure, with no length check.
- **Applies when:** Layered code shares one error channel and the lowest layer knows the specific cause.
- **Don't apply when:** Each layer deliberately wraps errors with its own context (exception chaining, a caller adding a file name); then chain the context into one message rather than printing a second line.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-003: In frontend programs report every diagnostic through the `pg_log_error` / `pg_log_warning` / `pg_log_info` / `pg_log_debug` macros and `pg_fatal`, not `fprintf(stderr, ...)` and `exit()`; pass library- and server-composed text only as a `"%s"` argument, and in psql relay it verbatim at info level, since it already carries its own severity.

- **Rationale:** One entry point gives every tool the same "progname: error: ..." prefix, colour, verbosity filtering and translation. libpq's messages already contain "ERROR:" or "FATAL:" and a trailing newline, so logging them at error level would add a second "error:"; passing them through `"%s"` stops `%` in server text from being read as a format directive.
- **Evidence:**
  - `src/include/common/logging.h:104-107` "Preferred style is to use these macros to perform logging; don't call pg_log_generic[_v] directly"; `:150-156` `pg_fatal` is log plus `exit(1)`.
  - F: `src/fe_utils/option_utils.c:69`, `src/fe_utils/query_utils.c:33`, `src/common/file_utils.c:69`, `src/fe_utils/recovery_gen.c:141`, `src/common/controldata_utils.c:97-99`.
  - E: `src/bin/psql/crosstabview.c:127`, `:133`, `:160`, `:232`, `src/bin/psql/describe.c:319`, `:327` report through `pg_log_error`.
  - D, relaying libpq text: `src/bin/psql/common.c:1189`, `:1207`, `:1279`, `:1391`; `:457-460` `AcceptResult` prints `PQerrorMessage` with `pg_log_info("%s", ...)` only if non-empty; `src/bin/psql/copy.c:486`, `:739`; `src/bin/psql/large_obj.c:157`, `:192`, `:254`; `src/bin/psql/command.c:2601`, `:4288`; notices take the same route through `NoticeProcessor` (`src/bin/psql/common.c:282-286`, installed at `src/bin/psql/startup.c:329`). Search: every `PQerrorMessage`/`PQresultErrorMessage` use in `src/bin/psql/*.c` is a `"%s"` argument.
  - Where the failure must be attributed, the libpq text is still a `"%s"` argument but prefixed at error level: `src/bin/psql/command.c:4300` (`"\\connect: %s"` in a script), `src/bin/psql/copy.c:467`, `src/fe_utils/query_utils.c:33` (`"query failed: %s"`).
  - Search for raw `fprintf(stderr` in the D, E and F files: the sanctioned exceptions are the exiting allocator (`src/common/fe_memutils.c:41` and its other OOM and size-error paths), which the logger itself calls (`src/common/logging.c:339`); the logger's own output (`src/common/logging.c:269-356`); the signal-safe `write_stderr` (`src/fe_utils/cancel.c:26-37`); the backend/frontend shim (`src/common/exec.c:69-70`); "can't get here" exits in the flex scanners (`src/fe_utils/psqlscan.l:1324`, `:1338`, `src/bin/psql/psqlscanslash.l:678`); and table-builder misuse (ERR-017). Remaining exceptions: `src/bin/psql/common.c:372-395` (interactive "Attempting reset: ... Succeeded." progress text), `src/common/username.c:83`, `src/fe_utils/string_utils.c:584-587`, `:757`.
  - Areas: D (psql core), E (crosstabview.c, describe.c), F (fe_utils, src/common).
- **Check:** Grep frontend code for `fprintf(stderr` and for `exit(` after a message: each hit should be the allocator, the logger, a signal handler, a shim, or a "can't get here" exit. Every use of `PQerrorMessage`/`PQresultErrorMessage` should be a `"%s"` argument. A violation is `pg_log_error(PQerrorMessage(conn))`, or psql wrapping server text in its own sentence where no attribution is needed.
- **Applies when:** A family of command-line tools shares one support library and displays errors composed by a server or library.
- **Don't apply when:** Library code, which must not print (libpq reports through its error buffer instead); programs whose stderr format is externally fixed.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-004: Write messages in lower case with no trailing period or newline, quote names as `\"%s\"`, use `%m` for errno text and the form "could not <verb> <object>"; prefix errors from a backslash command with the command name; pass untranslatable words (option, function, keyword and product names) as `%s` arguments, and add a `translator:` comment where a placeholder is unclear.

- **Rationale:** Uniform messages read as one product, translate consistently and can be matched by scripts and tests. The logger and the libpq helper add the prefix and newline themselves. In a script with many commands the `\cmd:` prefix tells the user which one failed. Translators cannot alter a literal token that arrives as an argument, and one template serves every name.
- **Evidence:**
  - Enforced newline rule: `src/common/logging.c:246` `Assert(fmt[strlen(fmt) - 1] != '\n')`; `src/interfaces/libpq/fe-misc.c:1554` the same for libpq.
  - F: `src/common/file_utils.c:69` "could not open file \"%s\": %m", `:304`, `:520`; `src/fe_utils/recovery_gen.c:141`, `:144`; `src/common/rmtree.c:63`, `:97`; `src/common/controldata_utils.c:98`, `:111`, `:133`.
  - D: `src/bin/psql/startup.c:352` "could not open log file \"%s\": %m"; `src/bin/psql/command.c:575` `"\\%s: missing required argument"` (14 times in command.c), `:740`; `src/bin/psql/copy.c:98`, `:253` `"\\copy: ..."`; `src/bin/psql/large_obj.c:65`, `:84` the operation name is passed in as the prefix; `src/bin/psql/variables.c:480-492` `PsqlVarEnumError` "just exists to standardize the wording", used at `src/bin/psql/startup.c:1016` and `src/bin/psql/command.c:5239`. Search: 70 `pg_log_error("\\` calls across `src/bin/psql/*.c` carry a command prefix (9 in crosstabview.c, 2 in describe.c).
  - Identifiers as arguments: `src/fe_utils/option_utils.c:76-77`, `:99-100` (`"syncfs"`); `src/common/file_utils.c:133-134`; `src/common/compression.c:176-177` (`"LZ4"`); `src/common/exec.c:405-406` (`"pclose"`); `src/interfaces/libpq/fe-exec.c:1461-1462`, `:3034` ("%s not allowed in pipeline mode"); `src/interfaces/libpq/fe-lobj.c:144-145`, `:207-208`; `src/interfaces/libpq/fe-protocol3.c:1501-1506`, `:1526`.
  - Translator comments: `src/interfaces/libpq/fe-protocol3.c:1101`, `:1120`; four in `src/bin/psql/describe.c`.
  - Search, lower-case rule: in libpq 28 of 375 `libpq_append_(conn_)error` formats start with a capital, and all but one (`src/interfaces/libpq/fe-secure-openssl.c:1456`, a second explanatory sentence) are acronyms or names (SSL, OpenSSL, GSSAPI, PQexec); in the F files 0 of 50 `pg_log_*`/`pg_fatal` formats start with a capital; in the D files 12 of 188 do (for example `src/bin/psql/command.c:2592` "Passwords didn't match.", `:3952`, `src/bin/psql/common.c:666` "You are currently not connected to a database.", `src/bin/psql/copy.c:467` starting with COPY).
  - Exception: the "nothing found" and "server too old" reports in `src/bin/psql/describe.c` are written as capitalised full sentences ending in a period (36 of the 49 formats in the E files, for example `:160` "The server (version %s) does not support access methods.", `:1543` "Did not find any relation named \"%s\".").
  - Areas: A, B, C (libpq), D (psql core), F (fe_utils, src/common).
- **Check:** Grep message format strings. Flag a capital first letter (other than acronyms, names and the describe.c sentence family), a trailing period or `\n`, `strerror(errno)` where `%m` would do, an unquoted file or variable name, a backslash-command error without its prefix, and an option, function or keyword spelled inside a translatable format.
- **Applies when:** A tool emits many diagnostics and ships translations.
- **Don't apply when:** A house style says otherwise (the value lies in consistency, not these choices), or messages are untranslated internal diagnostics or dictated by an external protocol.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-005: Split a frontend diagnostic into a one-line primary message plus optional detail and hint parts, emitted in that order with the matching `_detail` / `_hint` macro; detail and hint are full sentences.

- **Rationale:** The primary line stays short and greppable; supporting facts and suggested fixes go on separately labelled lines, mirroring the server's message style.
- **Evidence:**
  - `src/include/common/logging.h:56-80`: "A log message can have several parts ... When emitting multiple parts, do so in the order of this enum"; primary: "Try to keep it to one line".
  - `src/fe_utils/query_utils.c:33-34` `pg_log_error("query failed: %s", ...)` then `pg_log_error_detail("Query was: %s", query)`; `:59` the same.
  - `src/fe_utils/parallel_slot.c:325-327` error then `pg_log_error_hint("Try fewer jobs.")`.
  - `src/bin/psql/startup.c:728` and `src/bin/psql/command.c:266`: `pg_log_error_hint("Try \"%s --help\" ...")`, `("Try \\? for help.")`.
  - Exceptions that pack several sentences into one string with `\n`: `src/common/controldata_utils.c:171-174`, `src/bin/psql/variables.c:489-491` (`PsqlVarEnumError`).
  - Strength local: verified in D (psql) and F only; libpq has no detail/hint channel and the E files use none.
- **Check:** Multi-line information is split across primary, detail and hint calls, not packed into one string with `\n`; detail and hint start with a capital and end with a period.
- **Applies when:** Tools that print diagnostics a human must act on.
- **Don't apply when:** Machine-parsed output.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-006: Never let an error path fail for lack of memory: fall back to a static error object or string (an out-of-memory `PGresult`, a fixed message, a broken-buffer test), give the matching free function a check that skips the static fallback, and let a NULL error-message pointer mean "out of memory" so the caller can free memory before translating.

- **Rationale:** Callers can always inspect a status and a message; a NULL would be confused with "no more results" or print "(null)" while reporting another failure. Translating a message itself needs memory, so helpers leave the message NULL and the caller frees the partial result first, which "greatly improves the odds that gettext() will succeed".
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:49-54` static const `OOM_result`; `:854` "in no case (not even OOM) do we return NULL"; `:904-918` the fallback; `:735-737` `PQclear` ignores it; `:254-256`, `:458-460`, `:546-548` mutators refuse it.
  - `src/interfaces/libpq/fe-protocol3.c:544`, `:565`, `:609` `errmsg = NULL; /* means "out of memory" */`; `:651-664` and `:863-870` clear the result, then translate; `src/interfaces/libpq/fe-exec.c:1258-1262` (`pqRowProcessor` leaves `*errmsgp` NULL), `:529-531` (`PQsetvalue`).
  - `src/interfaces/libpq/fe-connect.c:7674-7680`: `PQerrorMessage` returns a fixed "out of memory" text if the error buffer is broken.
  - `src/interfaces/libpq/fe-secure-openssl.c:1577-1581` "We don't want to return NULL ever", `static char ssl_nomem[]`; `:1591-1593` returned on malloc failure; `:1630-1639` falls back to `strerror_r` and then "SSL error code %lu"; `:1643-1648` `SSLerrfree` skips the static buffer.
  - `src/common/cryptohash_openssl.c:355-356` a NULL context reports "out of memory"; `:362-376` and `src/common/hmac_openssl.c:345-359` a NULL OpenSSL reason falls back to a fixed message per error state.
  - Areas: A (fe-connect.c), B (fe-exec.c, fe-protocol3.c), C (fe-secure-openssl.c, cryptohash_openssl.c, hmac_openssl.c).
- **Check:** Trace every return of an error-result or error-string function and confirm that none can yield NULL, and that the paired free cannot free the static fallback. Helpers that can fail with OOM do not format an OOM message themselves. A violation is `printf("%s", ERR_reason_error_string(e))` with no NULL check, or a result constructor that returns NULL on OOM.
- **Applies when:** Errors are reported as heap objects or looked-up strings, and NULL already has another meaning.
- **Don't apply when:** The language aborts or throws on allocation failure, or messages come from a closed static table.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-ERR-007: Keep `errno` truthful: save it on entry and restore it before each retry of a `%m` format and after any call that may change it; set `errno = 0` before a call that can fail without setting it, and decide from `errno` afterwards.

- **Rationale:** Error reporting must not clobber the `errno` it is reporting, and a signal handler calling into libpq must not disturb the interrupted code. Some POSIX calls (`readdir`, `getpwuid`, `strtol`, `popen`, a short `write`) signal failure only through `errno` or a short count, so a stale value would give a wrong `%m`.
- **Evidence:**
  - `src/interfaces/libpq/pqexpbuffer.h:165-166` "callers must be sure to preserve their entry-time errno when looping, in case the fmt contains "%m""; `src/interfaces/libpq/pqexpbuffer.c:237`, `:249`.
  - `src/interfaces/libpq/fe-misc.c:1521`, `:1533` and `:1550`, `:1562` in the error helpers; `:1462-1491` `libpq_binddomain`, because "bindtextdomain() does not preserve errno".
  - `src/interfaces/libpq/fe-cancel.c:550`, `:560`, `:700`, `:735`: `PQcancel` saves and restores the socket errno on every exit.
  - `src/interfaces/libpq/fe-lobj.c:718-727`: errno saved before `lo_close` so the reported read error is the original one.
  - `src/common/logging.c:236`, `:333`, `:341` "malloc might change errno".
  - `src/common/file_utils.c:308` `while (errno = 0, (de = readdir(dir)) != NULL)` then `:337-338` `if (errno) pg_log_error(...)`; same idiom at `:160` and `src/common/rmtree.c:69`, `:104`.
  - `src/common/username.c:39` "clear errno before call" before `getpwuid`, `:45` distinguishes errno from "user does not exist"; `src/bin/psql/command.c:715-723` the same.
  - `src/fe_utils/option_utils.c:57`, `:74` and `src/bin/psql/variables.c:167-169`: errno cleared before `strtoint`/`strtol`; `src/common/exec.c:360`, `:369` and `src/bin/psql/copy.c:292`, `:311` cleared before `popen`.
  - `src/common/controldata_utils.c:234-242`: "if write didn't set errno, assume problem is no disk space" (`ENOSPC`).
  - Areas: A (pqexpbuffer, fe-misc.c, fe-cancel.c), B (fe-lobj.c), D (psql), F (src/common, fe_utils).
- **Check:** Functions that format with `%m`, or that can run from a signal handler, save errno on entry and restore it before each retry and on exit. Every `readdir` loop uses the comma-expression idiom and checks errno afterwards; a short-write check sets `ENOSPC` when errno is zero. A violation is `while ((de = readdir(d)) != NULL)` with no errno check, or a cleanup call between a failure and its `%m` report with no saved errno.
- **Applies when:** C code that reports errno-based errors or runs in signal context.
- **Don't apply when:** Languages or wrapped APIs without a global error variable.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-ERR-008: Retry an interrupted socket call on `EINTR` in place, and treat `EAGAIN`/`EWOULDBLOCK` as "no data yet" rather than as an error.

- **Rationale:** Signals in the host application must not surface as connection errors, and a non-blocking socket that would block is normal.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:703-716`: `case EINTR: goto retry3;`, `EAGAIN`/`EWOULDBLOCK` return the count read so far.
  - `src/interfaces/libpq/fe-misc.c:1029-1041`: in `pqSendSome`, "Anything except EAGAIN/EWOULDBLOCK/EINTR is trouble"; `EAGAIN` breaks to wait, `EINTR` continues.
  - `src/interfaces/libpq/fe-misc.c:1256-1259`: `do result = PQsocketPoll(...) while (result < 0 && SOCK_ERRNO == EINTR);`.
  - `src/interfaces/libpq/fe-cancel.c:654-660`, `:667-677`, `:689-694`: `connect`, `send` and `recv` each retried on `EINTR`.
  - `src/interfaces/libpq/fe-connect.c:3499-3511`: `EINPROGRESS` or `EINTR` from a non-blocking `connect()` means "wait for write-ready".
  - Strength local: all verified instances are in area A.
- **Check:** Each socket syscall's error path tests `EINTR` and loops; `EAGAIN` is never reported as an error.
- **Applies when:** Code making blocking or non-blocking socket calls inside a host application.
- **Don't apply when:** Runtimes that already hide `EINTR`.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-ERR-009: After a hard socket-write failure, record it on the connection and claim the data was sent; drop all later writes, keep reading, and report the write error only if no server error or result arrives first.

- **Rationale:** A write fails most often because the server closed the connection after sending an error message, and many TCP stacks race over which is reported first. Reading that message first gives the user the real cause instead of "broken pipe". Once a write has failed, message framing is lost, so nothing more is sent.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure.c:323-337`: the design stated, including the TCP race and why it sits below the SSL layer; `:357-358` `if (conn->write_failed) return len;`; `:408-421`, `:423-436` set `write_failed`, save `write_err_msg`, then `n = len` ("Now claim the write succeeded").
  - `src/interfaces/libpq/fe-secure.c:276-285`: TLS and GSS management errors are not deferred, with the reason.
  - `src/interfaces/libpq/fe-misc.c:962-968` "callers should soldier on until we have read what we can from the server ... write_err_msg should be reported only when we are unable to obtain a server error first"; `:977-997` once `write_failed` is set, discard writes and keep absorbing input.
  - `src/interfaces/libpq/libpq-int.h:513-514` the `write_failed` and `write_err_msg` fields; `src/interfaces/libpq/fe-connect.c:702-704` reset only with the rest of the per-attempt state.
  - `src/interfaces/libpq/fe-exec.c:2127-2136` "If we had a write error, but nothing above obtained a query result or detected a read error, report the write error"; `:818-843` `pqSaveWriteError`.
  - Areas: A (fe-misc.c, fe-connect.c, libpq-int.h), B (fe-exec.c), C (fe-secure.c).
- **Check:** On a write error the code still drains incoming data and prefers a server-sent error. A violation is a lowest-level write that turns a hard error straight into a caller error, or a client that reports EPIPE immediately.
- **Applies when:** Request/response protocols where the peer may send an explanation just before it closes the connection.
- **Don't apply when:** Fire-and-forget writes, or nothing can be read after a failure.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-ERR-010: Keep the first useful error: skip cleanup calls that would overwrite it, save `errno` before cleanup that must run, and deliberately replace only an error known to be useless.

- **Rationale:** After a failure, cleanup calls can add misleading errors; the aim is to report the cause, not the cleanup's complaint.
- **Evidence:**
  - `src/interfaces/libpq/fe-lobj.c:705-712`: after a failed `lo_write` the transaction is aborted, so `lo_close` is skipped, else "we'd overwrite the useful error result with a useless one".
  - `src/interfaces/libpq/fe-lobj.c:716-727`: errno saved, `lo_close` run, then "deliberately overwrite any error from lo_close".
  - `src/interfaces/libpq/fe-lobj.c:808-827`: skip `lo_close` after a failed `lo_read`, and "if we already failed, don't overwrite that msg with a close error".
  - Strength local: verified only in fe-lobj.c (area B).
- **Check:** In error paths with cleanup, errno is copied before the cleanup and the reported message names the original cause; any reset of the error buffer is commented as replacing a known-useless error.
- **Applies when:** Cleanup operations can themselves fail and report into the same channel.
- **Don't apply when:** Errors are returned as values rather than accumulated.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-ERR-011: Inside the input parser, record an error by appending its text and calling `pqSaveErrorResult`, build the error `PGresult` only when results are handed over, consume a malformed or unexpected message by its declared length and keep parsing; abandon the connection only when message framing is lost.

- **Rationale:** Making a `PGresult` at the point of failure might itself fail under out-of-memory, so a flag is set and the result is materialised later from the accumulated text. Consuming by declared length keeps the client in step with the stream so the query cycle can end with a proper error; once a length is implausible the boundaries are unknown and only dropping the connection is safe.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:798-806` (rationale: "we can't rely on that working under out-of-memory conditions"), `:808-815` (`pqSaveErrorResult` drops the pending result and sets `error_result`), `:874-902` (`pqPrepareAsyncResult` materialises it), `:2116-2121`.
  - `src/interfaces/libpq/fe-protocol3.c:214-215`, `:405-408`, `:446-454`: append, save, discard the unexpected message.
  - `src/interfaces/libpq/fe-protocol3.c:666-680`: "Show the message as fully consumed", `conn->inCursor = conn->inStart + 5 + msgLength`, "Return zero to allow input parsing to continue".
  - `src/interfaces/libpq/fe-protocol3.c:468-477`: contents disagree with length, "trust the specified message length as what to skip"; `:2384-2395` the same in the function-call loop.
  - `src/interfaces/libpq/fe-protocol3.c:97-106`, `:498-509`: an implausible length means sync loss, and `handleSyncLoss` abandons the connection.
  - Strength local: verified only in fe-exec.c and fe-protocol3.c (area B).
- **Check:** Parser error paths append text, call the save function and advance the cursor to `inStart + 5 + msgLength`; they do not allocate an error result. A violation is returning with the cursor mid-message, or dropping the connection on a recoverable content error.
- **Applies when:** Errors are detected inside a state machine parsing a length-prefixed stream that cannot return them directly.
- **Don't apply when:** The detecting code can return an error directly, or the protocol has no length framing.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-012: When a connection step fails, set `conn->status = CONNECTION_BAD` and append the message together, typically at one shared `oom_error` or `error_return` label.

- **Rationale:** Status and message must agree: callers test the status, then read the message. Putting both at one label keeps them from drifting apart.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:2184-2187` `oom_error: conn->status = CONNECTION_BAD; libpq_append_conn_error(conn, "out of memory"); return false;`.
  - `src/interfaces/libpq/fe-connect.c:1310-1316`: wrong number of hosts, status then message then `return false`.
  - `src/interfaces/libpq/fe-connect.c:4694-4704` `error_return:` sets `CONNECTION_BAD` and returns `PGRES_POLLING_FAILED` after callers have appended the message.
  - `src/interfaces/libpq/fe-cancel.c:176-179` `oom_error:` sets status and message.
  - `src/interfaces/libpq/fe-misc.c:832-842`: `definitelyEOF` appends the message and falls into `definitelyFailed`, which drops the connection and sets `CONNECTION_BAD`.
  - Strength local: verified only in area A.
- **Check:** Every failing return from a connection-setup function is preceded by both a status assignment and an appended message, or by a comment that a callee already appended one.
- **Applies when:** An object carries both a status flag and an error text.
- **Don't apply when:** Errors are returned by value.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-ERR-013: Clear the OpenSSL error queue before each OpenSSL operation whose result will be inspected, and drain it right after `SSL_get_error`.

- **Rationale:** The OpenSSL error queue is per thread and shared with every other OpenSSL user in the process. Stale entries make `SSL_get_error` give wrong answers, and draining after each call avoids leaving entries behind for other users.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure-openssl.c:129-139`: comment and `ERR_clear_error()` before `SSL_read`; `:143-151`: "we always do [call ERR_get_error] ... this is the earliest possible point".
  - `src/interfaces/libpq/fe-secure-openssl.c:279-283` (`SSL_write`) and `:1374-1383` (`SSL_connect`) follow the same sequence.
  - `src/common/cryptohash_openssl.c:143-148`: clear before creating the context; `:213-218`: clear again after a failed init, because FIPS builds can queue two errors.
  - `src/common/hmac_openssl.c:131-136`: clear before creating the context.
  - Strength local: all instances are in area C.
- **Check:** Each `SSL_read`, `SSL_write`, `SSL_connect` or context creation is preceded by `ERR_clear_error()`, and each `SSL_get_error` is followed by one `ERR_get_error()`. A violation is an OpenSSL call whose error is read from a queue nobody cleared.
- **Applies when:** Code uses OpenSSL, or any library with thread-local error state, inside a process shared with other users of it.
- **Don't apply when:** The library returns errors directly instead of through a global queue.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-ERR-014: Decide psql's recovery by whether input is interactive: an interactive session reports the error and continues, while a script stops with an exit code that names the cause (`EXIT_USER` for `ON_ERROR_STOP` or Ctrl-C, `EXIT_BADCONN` for a lost connection).

- **Rationale:** A user at a terminal can see and fix a failure; a script cannot, and continuing it after a lost connection or a failed `\connect` could run later statements against the wrong database. Distinct exit codes let calling scripts tell "your SQL failed" from "the server went away".
- **Evidence:**
  - `src/bin/psql/settings.h:192-202`: `EXIT_SUCCESS`, `EXIT_FAILURE`, `EXIT_BADCONN 2`, `EXIT_USER 3`.
  - `src/bin/psql/common.c:364-370`: with no connection and non-interactive input, log "connection to server was lost" and `exit(EXIT_BADCONN)`; interactive sessions try `PQreset`.
  - `src/bin/psql/command.c:4277-4327`: a failed `\connect` keeps the old connection when interactive; in a script it closes the old connection and releases `dead_conn` "so that a script cannot accidentally reuse parameters it did not expect to".
  - `src/bin/psql/mainloop.c:88-97`, `:137-141`: Ctrl-C in a script gives `EXIT_USER`, interactive input just resets the buffer.
  - `src/bin/psql/mainloop.c:587-594`: script mode maps `!success && die_on_error` to `EXIT_USER` and a lost `pset.db` to `EXIT_BADCONN`.
  - Strength local: psql only (area D).
- **Check:** Each error branch that could leave the session inconsistent consults the interactive flag, and script mode ends with a documented exit code. A violation is script mode carrying on after a failed connection change, or every failure collapsing to exit code 1.
- **Applies when:** One program serves both interactive and batch use.
- **Don't apply when:** The program is batch-only or interactive-only.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-015: Flush all stdio with `fflush(NULL)` before starting a child process, and after a user-requested shell command or pipe finishes, publish its wait status through `SetShellResultVariables`.

- **Rationale:** An unflushed buffer would be duplicated into, or interleaved with, the child's output. Exposing `SHELL_ERROR` and `SHELL_EXIT_CODE` lets scripts react to failures in `\!`, `\o |cmd`, `\g |cmd`, `\copy ... program` and backticks the way `ERROR` works for SQL.
- **Evidence:**
  - Search: all 10 `popen`/`system` calls in psql and the table printer are preceded by `fflush(NULL)`, for example `src/bin/psql/common.c:68-69`, `src/bin/psql/copy.c:291-293`, `:309-312`, `src/bin/psql/prompt.c:324-325`, `src/bin/psql/psqlscanslash.l:841-842`, `src/bin/psql/command.c:3311-3313`, `:4710-4711`, `:5882`, `:6004-6006`, `src/fe_utils/print.c:3159-3161`.
  - `src/bin/psql/common.c:512-529`: `SetShellResultVariables` documents its wait-status argument.
  - Called after each user-requested `pclose`/`system`: `src/bin/psql/copy.c:394`, `src/bin/psql/common.c:119`, `:160`, `src/bin/psql/psqlscanslash.l:900-901`, `src/bin/psql/command.c:3352`, `:5908`.
  - Exceptions: the editor (`src/bin/psql/command.c:4710-4711`), prompt backticks (`src/bin/psql/prompt.c:324-325`) and the pager flush but do not set the variables.
  - Strength local: psql core (D), with only the pager flush in E.
- **Check:** Every `popen`/`system` call is preceded by `fflush(NULL)`; for user-visible commands the `pclose`/`system` result goes to the shell-result variables.
- **Applies when:** A program interleaves its own buffered output with child processes.
- **Don't apply when:** Output is unbuffered, or the child's output is fully captured and never shares a stream.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-ERR-016: Give a function with several failure exits a result variable initialised to failure, one cleanup label at the end, and set the result to success only just before the label.

- **Rationale:** Every path, success or failure, runs the same cleanup, so a new early exit cannot leak a buffer, a `PGresult` or a half-built table, and forgetting to set the result fails safe.
- **Evidence:**
  - `src/bin/psql/crosstabview.c:109` `bool retval = false;`, `:128` `goto error_return;`, `:268` result set, `:273-279` label frees trees and arrays; `:301`, `:402` `goto error;`, `:424` `retval = true;`, `:426-429`.
  - `src/bin/psql/describe.c:1591`, `:1737`, `:3751` `retval = true;`, `:3753-3766` `error_return:` cleanup including `PQclear(res)`; describe.c has 15 `error_return:` labels and 64 `goto error_return`.
  - `src/interfaces/libpq/fe-connect.c:6853` `bool retval = false;`, `goto cleanup` from `:6862` to `:7062`, `:7066` `retval = true;`, `:7068-7072` `cleanup:`.
  - `src/interfaces/libpq/fe-secure-gssapi.c:99` `ssize_t ret = -1;`, `goto cleanup` at `:203`, `:210`, `:219`, `:245` `ret = bytes_encrypted;`, `:247-251` `cleanup:` releases the GSS buffer.
  - `src/fe_utils/print.c:894` `goto cleanup;` and `:1179-1200`: the same single label in a function with no result.
  - Areas: A (fe-connect.c), C (fe-secure-gssapi.c), E (crosstabview.c, describe.c, print.c).
- **Check:** Functions holding more than one resource use one exit label; the success assignment is the last statement before it. A violation is a `return` from the middle that skips releasing a held resource, or a result initialised to success.
- **Applies when:** C functions that acquire several resources and can fail between acquisitions.
- **Don't apply when:** The language has scoped destructors or `defer`, or the function holds nothing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PGCLIENT-ERR-017: In psql's describe and completion code, fail only for real errors: a describe command returns `false` only for a failed query or a bad pattern and logs "server too old" while returning `true`; background helpers such as tab completion fail silently; misuse of the table-builder API ends the process.

- **Rationale:** describe.c promises to work against every server from 9.2 up and to degrade rather than fail, so a missing feature is information, not a script error. An error printed while the user is typing corrupts the readline line, so completion offers nothing instead. Overrunning the declared table size is a caller bug that the print library, with no error channel, cannot survive.
- **Evidence:**
  - `src/bin/psql/describe.c:4-8`: "all functions in this file will succeed when working with servers of versions 9.2 and up. It's okay to omit irrelevant information for an old server, but not to fail outright"; `:156-164` `\dA` on pre-9.6 logs the refusal with `formatPGVersionNumber` and returns `true`; the same shape at `:4415-4418`, `:4930-4933`, `:5009-5012`, `:6582-6585`, `:6729-6732`, `:6986-6989` (all seven "does not support" blocks return `true`); `:130-133`, `:203-206` return `false` only when `PSQLexec` fails.
  - `src/bin/psql/tab-complete.in.c:6934-6935` "returning NULL if there was any error"; `:6943-6944` NULL without a usable connection; `:6950-6958` "Printing an error while the user is typing would be quite annoying, so we don't", with the message kept under `#ifdef NOT_USED`; `:6159` callers use a result only if `PGRES_TUPLES_OK`; `:2117-2130` no match falls back to an empty completion.
  - `src/fe_utils/print.c:3223-3229` cell-count overflow, `:3264-3270` too many headers, `:3307-3312` too many cells, `:3736-3739` "invalid output format (internal error)": translated message to stderr and `exit(EXIT_FAILURE)`; `src/fe_utils/mbprint.c:318-319`, `:379-380` `exit(1); /* Screwup */`.
  - Strength local: area E only.
- **Check:** A version check in a describe function that returns `false`; completion code that calls the logger; table-builder overruns that truncate silently instead of exiting.
- **Applies when:** A client supports a range of server versions, runs helpers inside an input callback, or has a utility layer with no error return whose misuse can only be a caller bug.
- **Don't apply when:** The user explicitly asked for the operation and needs to know it failed, or the condition can be caused by user data.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-018: Treat a failed `fsync` or `syncfs` as fatal, but report and skip open, stat and read failures met while walking a directory tree.

- **Rationale:** A lost fsync means data may not be durable and the program cannot safely claim success. A tree walk should do as much as it can and report every problem rather than stop at the first unreadable entry.
- **Evidence:**
  - `src/common/file_utils.c:392-397` "Ignores errors trying to open unreadable files ... All other errors are fatal"; `:438-443` log and `exit(EXIT_FAILURE)` on fsync failure; `:58`, `:73-78` "syncfs() errors are fatal".
  - `src/common/file_utils.c:285` walkdir: "Errors are reported but not considered fatal"; `:326-333`.
  - `src/common/controldata_utils.c:268-269` `pg_fatal("could not fsync file ...")`.
  - `src/common/rmtree.c:45-47` "Returns true if successful, false if there was any problem ... reported already"; `:77-78` "already logged, press on".
  - Strength local: area F only.
- **Check:** Every fsync failure path ends in exit; every tree-walk error path logs and continues. A violation is an fsync error that only logs, or a walker that aborts on one unreadable file.
- **Applies when:** Tools that write data that must survive a crash.
- **Don't apply when:** Scratch or cache data where durability does not matter.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-ERR-019: In test drivers, check every library call on the spot and abort with the library's message on the first unexpected outcome; make negative tests assert the error text, and say so in a comment where a test checks only the status.

- **Rationale:** A driver that continues after a failed call produces cascades of confusing errors; stopping at the first deviation with `PQerrorMessage` attached points at it, and the non-zero exit is what the TAP wrapper checks. A connection or command can fail for many reasons, so matching the message proves it failed for the reason under test.
- **Evidence:**
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:579-580`, `:583-585`, `:587-588`: every pipeline call followed by `pg_fatal(... PQerrorMessage(conn))`; `:522-528`: an expected failure checked against the exact message.
  - `src/test/modules/test_escape/test_escape.c:863-868`, `:948-952`: failed encoding switch or connection prints the error and `exit(1)`.
  - `src/test/modules/test_json_parser/test_json_parser_incremental.c:148-152`; `src/test/modules/test_json_parser/test_json_parser_perf.c:59`, `:84`.
  - Commented exception: `src/test/modules/libpq_pipeline/libpq_pipeline.c:1179-1184` (a nonblocking send may fail).
  - `src/interfaces/libpq/t/003_load_balance_host_list.pl:31-34`, `src/interfaces/libpq/t/001_uri.pl:76-77`, `src/test/ssl/t/001_ssltests.pl:252-255`, `src/bin/psql/t/001_basic.pl:388-392`: expected stderr patterns.
  - Status-only exceptions, each marked "No checks of the error message, only the status code.": `src/test/authentication/t/001_password.pl:60`, `src/test/authentication/t/002_saslprep.pl:56`.
  - Strength local: area G only.
- **Check:** No libpq or parser call in a driver has its return ignored without a comment; each `connect_fails`/`psql_fails_like`-style call carries an expected-message pattern or sits under a comment explaining why not.
- **Applies when:** Writing programs and scripts whose only job is to exercise a library's success and rejection paths.
- **Don't apply when:** The driver deliberately collects all failures in one run (as `test_escape.c` does per vector), or message text is deliberately unstable and the status alone is the contract.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MEM: Memory and ownership

### PGCLIENT-MEM-001: In libpq and in shared code that libpq links, allocate with plain `malloc`/`calloc`/`strdup`, check every result, and turn failure into an out-of-memory error or failure code; never call an exiting allocator; where a constructor must always return a usable pointer, return a static sentinel that later calls recognise as out of memory.

- **Rationale:** libpq runs inside other people's processes, so it may not exit or longjmp; every allocation failure becomes an ordinary failure the application can see. Fields are either NULL or valid, so the caller's usual cleanup still works. Some messages include the size requested, to diagnose an absurd size sent by the server.
- **Evidence:**
  - `src/common/meson.build:101-105`: `fe_memutils.c` is left out of the shared-library build "because libpq must not exit() on allocation failure", and `logging.c` because libraries should not report errors directly.
  - Search: no `pg_malloc`/`pg_strdup`/`palloc`/`pstrdup` call in any `src/interfaces/libpq/*.c` file (one mention, in a comment, `pqexpbuffer.c:11`).
  - A: `src/interfaces/libpq/fe-connect.c:1268-1271` `calloc`, `goto oom_error`; `:1013-1019` `strdup` checked; `:5030-5045` `pqMakeEmptyPGconn` checks all initial buffers and frees the half-built object; `src/interfaces/libpq/fe-cancel.c:116-118`, `:143-145`.
  - B: `src/interfaces/libpq/fe-exec.c:164-166`, `:614-616`, `:1329-1334`.
  - C: `src/interfaces/libpq/fe-auth.c:77-83` ("out of memory allocating GSSAPI buffer (%d)"), `:715-721`, `:826-831`; `src/interfaces/libpq/fe-auth-scram.c:107-121`, `:371-376`, `:616-621`; `src/interfaces/libpq/fe-secure-common.c:107-112`; `src/interfaces/libpq/fe-gssapi-common.c:103-108`; `src/interfaces/libpq/fe-secure-gssapi.c:510-517`.
  - F: `src/common/ip.c:185-194` raw `calloc`, return `EAI_MEMORY` (used by libpq at `src/interfaces/libpq/fe-connect.c:3070`); `src/fe_utils/string_utils.c:949-951` `return false; /* out of memory */`; `src/common/jsonapi.c:31-33` "In libpq, use malloc and PQExpBuffer, and return JSON_OUT_OF_MEMORY", `:293-295` sentinels `failed_oom`/`failed_inc_oom`, `:388-389` "this function is guaranteed to return a valid JsonLexContext", checked at `:763-764`, `:880-881`; `src/common/logging.c:339-347` the logger asks for `MCXT_ALLOC_NO_OOM` and falls back to printing the raw format.
  - Commented exceptions: `src/interfaces/libpq/fe-connect.c:3303-3305` "we purposely ignore strdup failure"; `src/interfaces/libpq/fe-misc.c:1002-1004` and `src/interfaces/libpq/fe-secure.c:411` "strdup failure is OK, we'll cope later"; `src/interfaces/libpq/fe-exec.c:1483-1484` stores the query text "if possible".
  - Areas: A, B, C (libpq), F (ip.c, jsonapi.c, string_utils.c, logging.c).
- **Check:** Every `malloc`/`calloc`/`realloc`/`strdup` in library-reachable code is followed by a NULL test that sets an error and returns, or carries a comment saying why failure is harmless. A violation is an unchecked allocation, or `pg_malloc`/`pstrdup` reachable from a libpq entry point.
- **Applies when:** Library code embedded in host applications, and code shared between programs and such a library.
- **Don't apply when:** Standalone programs where exiting on out-of-memory is acceptable (MEM-002).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MEM-002: In frontend programs allocate through the exiting `pg_malloc` family, using the typed forms (`pg_malloc_object`, `pg_malloc0_object`, `pg_malloc_array`, `pg_malloc0_array`, `pg_realloc_array`, and `palloc_object`/`palloc_array` in shared files) whose count-times-size product is overflow-checked; keep plain `pg_malloc(bytes)` for byte buffers, and do not test the result for NULL.

- **Rationale:** The typed macros fix the result type and keep the element type next to the count, and the `_mul` functions they expand to reject any product that overflows or exceeds `SIZE_MAX / 2`, which also catches a negative int promoted to `size_t`. Because the allocator exits on out-of-memory, call sites need no NULL checks; the one place that wants to survive asks explicitly with `MCXT_ALLOC_NO_OOM`.
- **Evidence:**
  - `src/include/common/fe_memutils.h:33-36` "these exit(1) on failure (except pg_malloc_extended with MCXT_ALLOC_NO_OOM)"; `:54-75` typed macros "with easier notation and more type safety".
  - `src/common/fe_memutils.c:183-204`, `:214-223`: overflow-checked `add_size`/`mul_size`, "if an argument was a negative signed int before promotion ... we will detect that as an error"; `:33-35` normalises `malloc(0)`.
  - D: `src/bin/psql/startup.c:256-257`, `:762`; `src/bin/psql/variables.c:57`, `:357`; `src/fe_utils/conditional.c:20`, `:55`; `src/fe_utils/psqlscan.l:1112`, `:1506`, `:1609`; `src/bin/psql/copy.c:102`; `src/bin/psql/command.c:540` `pg_realloc_array`; `src/bin/psql/large_obj.c:203-205` the explicit `MCXT_ALLOC_NO_OOM` with a NULL check.
  - E: `src/bin/psql/crosstabview.c:251`, `:253`, `:318`; `src/fe_utils/print.c:695-706`, `:3219`, `:3230`, `:3351`; `src/bin/psql/describe.c:3896`, `:5427`; byte buffers with plain `pg_malloc` at `src/bin/psql/tab-complete.in.c:6663`, `:6682`, `:7015`.
  - F: `src/fe_utils/simple_list.c:30`, `src/fe_utils/string_utils.c:839-840`, `src/common/config_info.c:42`, `src/common/rmtree.c:67`, `src/common/controldata_utils.c:82`.
  - Search: no raw `malloc`/`calloc`/`realloc`/`strdup` call in the D or E files; no `pg_malloc(n * sizeof(T))` or `pg_malloc(sizeof(T))` in them; the only NULL test after a `pg_malloc*` in the D files is the `MCXT_ALLOC_NO_OOM` case.
  - Areas: D (psql core), E (describe, crosstab, printer), F (fe_utils, src/common).
- **Check:** `pg_malloc(n * sizeof(T))` for an array of `T`, a raw `malloc` in frontend program code, or an `if (p == NULL)` after a `pg_` allocation without `MCXT_ALLOC_NO_OOM`, is a violation.
- **Applies when:** A project has, or can add, an abort-on-OOM allocator wrapper with overflow-checked array helpers.
- **Don't apply when:** A library must return out-of-memory to its caller (MEM-001).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-MEM-003: Build text in a `PQExpBuffer` by appending freely, then test its broken (out-of-memory) state once before the contents are used; test the return of `enlargePQExpBuffer` before writing into the buffer directly.

- **Rationale:** `PQExpBuffer` does not abort on out-of-memory: the buffer becomes "broken", pointing at a static empty string, and later operations are no-ops. Failure is sticky, so one check after a run of appends catches any failure, and the static string is read-only, so a write into a broken buffer faults instead of corrupting memory. Without the check, a truncated or empty string would be executed or returned as valid.
- **Evidence:**
  - `src/interfaces/libpq/pqexpbuffer.h:39-41` "data points to a statically allocated empty string, and len = maxlen = 0"; `:53-68` `PQExpBufferBroken`, `PQExpBufferDataBroken`, "all operations except resetting or deleting it are no-ops".
  - `src/interfaces/libpq/pqexpbuffer.c:37-41` `oom_buffer`, `:49-64` `markPQExpBufferBroken` with the read-only rationale at `:55-60`; `:177-178`, `:271-272` operations return at once on a broken buffer.
  - A: `src/interfaces/libpq/fe-connect.c:7001-7020` URI parsing appends to `hostbuf`/`portbuf` in a loop and `:7024` checks once; `:5036-5040`, `:7679-7680` the connection's own buffers checked at creation and when read.
  - D: `src/bin/psql/mainloop.c:77-80`, `:397-398` `pg_fatal("out of memory")`; `src/bin/psql/input.c:223-227`; `src/bin/psql/psqlscanslash.l:516-525` ("a buffer enlargement failure during lexing can leave mybuf broken even if initialization succeeded"), `:830-835` (refuses to touch an already-broken buffer), `:880-884`.
  - F: `src/fe_utils/recovery_gen.c:89-90`, `:109-110`; `src/fe_utils/string_utils.c:359-360`, `:465-466`, `:541-542` `if (!enlargePQExpBuffer(...)) return;` before raw writes; `src/common/jsonapi.c:1611-1614`, `:2573-2575`.
  - Areas: A (pqexpbuffer, fe-connect.c), D (psql), F (fe_utils, jsonapi.c).
- **Check:** Appends are not individually checked, but a broken-state test follows the sequence before `->data` is used; writes through `buf->data + buf->len` are preceded by a successful `enlargePQExpBuffer`. A violation is using the contents of a growable buffer with no broken check, or raw writes past `len` with no enlarge.
- **Applies when:** Code builds strings piecemeal and must handle out-of-memory without aborting.
- **Don't apply when:** The buffer type exits or throws on failure.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-MEM-004: State in the comment of every function that passes a pointer across its boundary who owns it afterwards and how long it must live: copied, borrowed, transferred, caller-frees (and with what), or must-not-free.

- **Rationale:** With plain `malloc` and no ownership types, the written contract is the only protection against leaks, double frees and dangling pointers; the printer, for example, stores pointers into `PGresult`s without copying.
- **Evidence:**
  - A: `src/interfaces/libpq/libpq-fe.h:279-281` "All fields except "val" point at static strings ... "val" is either NULL or a malloc'd current-value string. PQconninfoFree() will release both"; `src/interfaces/libpq/fe-connect.c:6198-6203` `*errmsg` is "a malloc'd string on failure (use PQfreemem to free it)"; `:5135` "conn->Pfdebug is not ours to close or free"; `src/interfaces/libpq/pqexpbuffer.h:116-119` returned data "looks like a plain malloc'd string".
  - B: `src/interfaces/libpq/fe-exec.c:2678` "the CALLER is responsible for FREE'ing the structure returned"; `:4624-4628` the buffer "may subsequently be used as an argument to the function PQfreemem".
  - C: `src/interfaces/libpq/fe-secure-openssl.c:1575` "The result must be freed after use, using SSLerrfree"; `src/common/scram-common.c:203` "caller is responsible for freeing it".
  - E: `src/fe_utils/print.c:3202-3203` title not duplicated, `:3247-3248` headers, `:3287-3294` cells not duplicated unless `mustfree`, `:3337-3338` footers strdup'd, `:324-325` "caller must free"; `src/bin/psql/crosstabview.c:436` "The returned pointer is not to be freed"; `src/bin/psql/tab-complete.in.c:6970-6971` "caller must free() both of these", `:6675-6676`.
  - F: `src/fe_utils/simple_list.c:60` "The given string is copied", `:159` "Caller must ensure that the pointer remains valid"; `src/common/exec.c:348-350`; `src/fe_utils/parallel_slot.c:422-424` "must remain valid for the lifetime of the returned array", `:452-453` "turns over ownership of an open connection"; `src/include/common/jsonapi.h:141-144`; `src/common/jsonapi.c:2450-2451` "The returned pointer should not be freed"; `src/fe_utils/string_utils.c:821-822` "Caller should free this even on error return".
  - Areas: A, B, C, E, F.
- **Check:** Every function returning or retaining a pointer has a sentence on ownership and lifetime. A violation is a function returning `char *` with no word on whether, or with what, to free it.
- **Applies when:** Manual memory management with mixed borrowed and owned pointers.
- **Don't apply when:** The language manages lifetimes and the type says it (garbage collection, ownership types).
- **Strength:** core
- **Basis:** stated
- **Transfer:** C-family

### PGCLIENT-MEM-005: Release memory that libpq allocated with libpq's own function (`PQfreemem`, `PQclear`, `PQconninfoFree`), and copy such data with `pg_strdup` before handing it to code that will `free()` it or keep it past the libpq release.

- **Rationale:** libpq's memory belongs to libpq (on some platforms it is a separate runtime, which is why `PQfreemem` exists), so mixing frees is unsafe. Re-copying at the boundary keeps a callee's API to one ownership rule instead of passing "which free" around.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:4061-4066`: `PQfreemem` "safely frees memory allocated", needed mostly on Windows; `src/interfaces/libpq/libpq-fe.h:279-281`.
  - D: `src/bin/psql/common.c:240-246` "Rather than complicate the lexer's API with a notion of which free() routine to use, just pay the price of an extra strdup()" (`pg_strdup(escaped_value); PQfreemem(escaped_value)`); `src/bin/psql/copy.c:455` `PQfreemem(buf)` after `PQgetCopyData`; `src/bin/psql/command.c:4017-4025` "both val strings were allocated by libpq, so the least messy way ... is to swap them", later `PQconninfoFree` (`:4072`); `src/bin/psql/common.c:2749` "Take a copy of the value, as it is freed by PQconninfoFree()"; `:1440` `PQfreemem(escname)`.
  - F: `src/fe_utils/recovery_gen.c:189` copies the value with `pg_strdup`, then `:219`, `:234` `PQconninfoFree`; `:112`.
  - G: `src/test/modules/libpq_pipeline/libpq_pipeline.c:253`, `:286` `PQconninfo` result released with `PQconninfoFree`.
  - Areas: D (psql), F (recovery_gen.c), G (libpq_pipeline), with the convention stated in A and B.
- **Check:** Each pointer returned by a libpq function ends in the matching libpq release, or is copied first. A violation is `free()` on a `PQescape*`, `PQgetCopyData` or `PQconninfo*` result, or keeping a `val` pointer after `PQconninfoFree`.
- **Applies when:** Code consumes buffers allocated by a library with its own deallocator.
- **Don't apply when:** The library documents that plain `free()` is correct.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MEM-006: After releasing a resource held in a long-lived struct, reset the field to its empty value (NULL, `PGINVALID_SOCKET`, `GSS_C_NO_CREDENTIAL`, zero length) so release is idempotent; hang per-connection security resources off the connection and release them in one close routine.

- **Rationale:** Close, reset and free paths can run in different orders and more than once, and connections are retried and reset. Reset fields make a second release harmless and catch later misuse ("to catch programming errors"), and one idempotent close routine can tear down a partial set-up without each error path working out what exists.
- **Evidence:**
  - A: `src/interfaces/libpq/fe-connect.c:538-540` close the socket, then `conn->sock = PGINVALID_SOCKET`; `:550-553` free command queues, heads set to NULL; `:573-597` GSS credentials, context and buffers released and reset; `:715-720` `be_cancel_key = NULL; be_cancel_key_len = 0`; `:5174-5175`, `:5229-5233`; `src/interfaces/libpq/pqexpbuffer.c:131-136` `termPQExpBuffer` leaves the buffer "validly empty".
  - B: `src/interfaces/libpq/fe-exec.c:766-772` `PQclear` zeroes pointer fields "to catch programming errors"; `:786-791` `pqClearAsyncResult`; `:1411-1415`; `src/interfaces/libpq/fe-protocol3.c:1589-1594`, `:1629-1633`.
  - C: `src/interfaces/libpq/fe-secure-openssl.c:1533-1568` `pgtls_close` frees and sets NULL `conn->ssl`, `conn->peer`, `conn->engine`; `:106-110` when initialisation fails the caller runs `pgtls_close`; `src/interfaces/libpq/fe-secure-gssapi.c:691-697` relies on `pqDropConnection` to drop the GSS buffers; `src/interfaces/libpq/fe-auth-sasl.h:141-142` mechanism state is freed "when the connection is dropped, not when the exchange is completed"; `src/interfaces/libpq/fe-auth.c:151-153`.
  - D: `src/bin/psql/common.c:1317-1318`, `:1334-1335` per-query `pset` fields freed and set to NULL.
  - Areas: A, B, C, D.
- **Check:** In release functions for struct members, each `free`/`close` is followed by resetting the member; each security resource stored on the connection has a single release site. A violation is a member freed without reset, or a resource freed on some error paths but not others.
- **Applies when:** Members of objects that outlive one use of the resource.
- **Don't apply when:** Locals about to go out of scope, or the final free of the whole struct.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MEM-007: Build a new object in a local variable and attach it to the long-lived handle only once it is complete; on failure free only what was not yet attached.

- **Rationale:** The handle never points at a half-built object, so a failure leaves it in its previous consistent state.
- **Evidence:**
  - B: `src/interfaces/libpq/fe-lobj.c:863-867` "We don't store it into the PGconn until it's successfully filled", attached at `:1011-1014`; `src/interfaces/libpq/fe-protocol3.c:623-624` and `:646-649` "Discard unsaved result, if any"; `:1763-1768` (getCopyStart); `src/interfaces/libpq/fe-exec.c:1493-1501` queue entry appended only after the send succeeds, else recycled.
  - C: `src/interfaces/libpq/fe-secure-openssl.c:803-811` the SSL context is created in a local, freed on every failure path (for example `:1052`), and attached to the connection only through `SSL_new` at `:1067`.
  - D: `src/bin/psql/command.c:4235` the new connection is built in `n_conn`; `:4277-4329` on failure it is finished and `pset.db` is left unmodified (interactive case); `:4338` `pset.db = n_conn` only after success.
  - Areas: B, C, D.
- **Check:** Assignments of new objects into `conn->...` or other long-lived state come after the last failure check; error paths free the local only if it differs from the attached one.
- **Applies when:** Objects are cached on a long-lived context.
- **Don't apply when:** The object must be visible during construction (for example to re-entrant callbacks).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-MEM-008: Split connection teardown into a close function that releases transient per-connection state and a free function that releases what lives as long as the object, and document that they must not overlap.

- **Rationale:** `PQreset` and `PQcancelReset` reuse the object: they close and reconnect with the same parameters. A clear division says where each new field is released.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:5050-5058` `freePGconn`: "this should not overlap any functionality with pqClosePGconn() ... If a value ought to be cleared/freed during PQreset(), do it there not here".
  - `src/interfaces/libpq/fe-connect.c:5266-5273` `pqClosePGconn`: "reset or release all transient state, but NOT the connection parameters".
  - `src/interfaces/libpq/fe-connect.c:644-656` `pqDropServerData` is kept apart from `pqDropConnection` because server data must outlive loss of the socket until a new attempt starts.
  - `src/interfaces/libpq/fe-connect.c:5322-5327` `PQfinish` is close plus free; `:5336-5340` `PQreset` is close plus reconnect; `src/interfaces/libpq/fe-cancel.c:336-345` `PQcancelReset` reuses `pqClosePGconn`.
  - Strength local: area A only.
- **Check:** Each field of the object is released in exactly one of the teardown functions, matching its lifetime.
- **Applies when:** Objects that can be reset and reused.
- **Don't apply when:** Objects that are only ever created and destroyed.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-MEM-009: Wipe stored passwords and crypto contexts with `explicit_bzero` before freeing them, and zero the output buffer of an encoder that fails.

- **Rationale:** Freed memory can be reused or dumped; a wipe the compiler may not remove keeps secrets out of later allocations and core files, and a failed encode leaves no partial secret behind.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:5087-5091` `pgpass`, `:5103-5107` `sslpassword`, `:5167-5172` each per-host password; `:8057`, `:8084` the `.pgpass` line buffer on both exit paths.
  - `src/common/cryptohash_openssl.c:153`, `:338` and `src/common/hmac_openssl.c:146`, `:325`: `explicit_bzero(ctx, sizeof(...))` before freeing.
  - `src/common/base64.c:44-46`, `:103-105`, `:210-212`: "result buffer zeroed for safety" on error (with `memset`, as the buffer stays live).
  - Exception: `src/interfaces/libpq/fe-auth-scram.c:181-203` `scram_free` frees the SASLprep'd password with plain `free`, so the rule holds for stored connection passwords and the src/common primitives, not for every buffer that holds a secret.
  - Strength local: areas A and C only.
- **Check:** Every free of a connection field holding a password, or of a crypto context, is preceded by `explicit_bzero`. A plain `free(conn->pgpass)`, or a plain `memset` immediately before `free`, is a violation.
- **Applies when:** Code holds credentials or key material in memory.
- **Don't apply when:** The data is public, such as a certificate hash.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MEM-010: Allocate the contents of a `PGresult` from the result's own block allocator, and store a small struct together with its strings in one allocation, so one call frees everything.

- **Rationale:** Per-field `malloc` "was remarkably expensive"; a trivial arena reduces malloc/free calls and fragmentation and makes freeing simple. A struct with its strings in one block cannot be partly freed and can be released with a single `PQfreemem`.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:90-141`: design comment, including why the tuple-pointer array is still malloc'd separately (`:107-110`: it must be enlarged with `realloc`).
  - `src/interfaces/libpq/fe-exec.c:563-564` `pqResultAlloc`; `:680-688` `pqResultStrdup`; `:756-761` `PQclear` frees the block chain; `src/interfaces/libpq/fe-protocol3.c:561-562`, `:605-606`, `:967` the parser allocates into the result.
  - `src/interfaces/libpq/fe-protocol3.c:1681-1700` `PGnotify` with relname and extra after the struct, "so it can all be freed at once"; `src/interfaces/libpq/fe-exec.c:1114-1130` parameter status "as a single malloc block", freed at `:1109` ("frees name and value strings too"); `:1070-1078` `PGMessageField` with flexible `contents` in result space.
  - Strength local: area B only.
- **Check:** Code filling a `PGresult` uses `pqResultAlloc`/`pqResultStrdup`, never bare `malloc` for subsidiary data; structs that own short strings are sized `sizeof(struct) + strlen(...) + n` and freed once.
- **Applies when:** Many small objects share one lifetime.
- **Don't apply when:** Sub-objects need independent lifetimes or reallocation, or strings are edited in place.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MEM-011: Mark table cells the printer must free with a parallel `cellmustfree` flag array, allocated only when the first owned cell is added, and release flagged cells in the cleanup function.

- **Rationale:** Most cells point straight into a `PGresult`, but some (locale-formatted numbers, built defaults) are fresh allocations; a lazily created flag array tracks ownership per cell at no cost for the common all-borrowed table.
- **Evidence:**
  - `src/include/fe_utils/print.h:175` `bool *cellmustfree`.
  - `src/fe_utils/print.c:3322-3329` lazy allocation; `:3390-3404` cleanup frees flagged cells; `:3803-3806` a `format_numeric_locale` result added with `mustfree = true`; `:3293-3294` freeing of translatable cells is not supported.
  - `src/bin/psql/describe.c:2194` `printTableAddCell(&cont, default_str, false, mustfree)`.
  - Strength local: area E only.
- **Check:** Any cell built with an allocation is added with `mustfree = true` and `translate = false`; borrowed cells pass `false`.
- **Applies when:** A container holds a mix of borrowed and owned pointers.
- **Don't apply when:** All elements share one owner (an arena or the container itself).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-MEM-012: Make test drivers free every result, buffer and connection they create, so leak checkers run clean on them.

- **Rationale:** Drivers run under Valgrind and leak sanitizers; a driver that leaks would hide leaks in the library. The JSON driver has a switch to change token ownership so the sanitizer can be pointed at the parser.
- **Evidence:**
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:118-124` the consume helper `PQclear`s; `:284-286` frees keyword arrays and `PQconninfoFree`; `:2306-2309` `PQfinish` and `fclose`.
  - `src/test/modules/test_escape/test_escape.c:852-857` all five buffers destroyed at `out:`; `:203-204`; `:963` `PQfinish`.
  - `src/test/modules/test_json_parser/test_json_parser_incremental.c:26-28` `-o` exists "in combination with a leak sanitizer"; `:235-237` frees file, buffer and lexer; `:289-290`, `:351-352` free tokens when the lexer does not own them; `src/test/modules/test_json_parser/test_json_parser_perf.c:74`, `:81` free the lexer each iteration.
  - Strength local: area G only.
- **Check:** Every `PQexec`/`PQgetResult` result reaches `PQclear`, every `create*` has its `destroy*`, and the connection is finished before exit.
- **Applies when:** Test programs will be run under memory checkers.
- **Don't apply when:** A throwaway program that is never run under a leak checker.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## TYP: Types and data layout

### PGCLIENT-TYP-001: Order enums and option fields so that the all-zeroes value is the default or "not set" state, and say so where it matters.

- **Rationale:** structs are commonly zero-filled (`MemSet`, `memset`, `calloc`, `pg_malloc0`, static storage), so a zero value that means "default" lets them start in correct behaviour with no explicit setup. Where no default makes sense, value 0 is an explicit "nothing chosen" sentinel, so a forgotten initialisation is caught rather than silently choosing a mode.
- **Evidence:**
  - `src/bin/psql/settings.h:37-38`: "these enums should generally be chosen so that zero corresponds to the default behavior"; `:43` `PSQL_ECHO_NONE`, `:73` `PSQL_SEND_QUERY`, `:88` `hctl_none = 0`, `:96` `TRI_DEFAULT` come first.
  - `src/bin/psql/command.h:17`: `PSQL_CMD_UNKNOWN = 0`; `src/include/fe_utils/conditional.h:31`: `IFSTATE_NONE = 0`.
  - `src/bin/psql/startup.c:166`: "We rely on unmentioned fields of pset.popt to start out 0/false/NULL".
  - `src/include/fe_utils/print.h:30`: `PRINT_NOTHING = 0, /* to make sure someone initializes this */`, honoured at `src/fe_utils/print.c:3662-3663`; `print.h:101` `UNICODE_LINESTYLE_SINGLE = 0`; `print.h:131` `line_style` "NULL for default".
  - `src/fe_utils/print.c:3893-3904`: `get_line_style` "mainly exists to preserve the convention that a printTableOpt struct can be initialized to zeroes to get default behavior".
  - `src/interfaces/libpq/libpq-int.h:238` `SERVER_TYPE_ANY = 0, /* Any server (default) */`, `:250` `LOAD_BALANCE_DISABLE = 0 ... (default)`, `:257` `PG_BOOL_UNKNOWN = 0`; the connection object is zeroed at creation, `src/interfaces/libpq/fe-connect.c:4988-4989` "Zero all pointers and booleans".
  - `src/include/common/compression.h:23`: `PG_COMPRESSION_NONE` first; `src/common/jsonapi.c:403`: the lexer context is `memset` to zero before use.
  - Areas reached: A (libpq-int.h, fe-connect.c), D (settings.h, command.h, conditional.h, startup.c), E (print.h, print.c), F (compression.h, jsonapi.c).
- **Check:** for each enum stored in a struct that is zero-initialised, the first (zero) enumerator is the default or an explicit "none/unknown/not set" value. A violation is a zero value that selects an active or unusual mode.
- **Applies when:** structs are commonly zero-filled or statically allocated.
- **Don't apply when:** every instance is built by one constructor that sets every field explicitly.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TYP-002: Express repeated, uniform behaviour as static tables of structs, written with designated initializers where rows are sparse or enum-keyed, with one piece of code walking the table; check an enum-keyed table's completeness with a static assertion.

- **Rationale:** adding a case becomes one table row instead of new code; designated initializers tie each row to its key or field regardless of order and let unset fields default to zero/NULL; the static assertion catches a missing enum row at compile time; and every consumer that walks the same table cannot miss a field.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:178-198`: `internalPQconninfoOption` maps each keyword to its environment variable, default and `connofs` "Offset into PGconn struct"; `:200-203` rows use `offsetof(struct pg_conn, ...)`; the same table is walked by `fillPGconn` (`:1003-1011`, store through `(char *) conn + option->connofs`), `pqCopyPGconn` (`:1041-1050`), `conninfo_add_defaults` (`:6674-6698`, env-var fallback) and `PQconninfo` (`:7468-7479`).
  - `src/bin/psql/tab-complete.in.c:113-128`: `SchemaQuery` exists because "we don't want to repeat it each time"; `:474-481`, `:519-535`, `:697-705` entries with `.catname =`, `.selcondition =` initialisers; one assembler, `_complete_from_query` at `:5924-6262`.
  - `src/common/wchar.c:1865-1907`: `pg_wchar_table[]` keyed `[PG_SQL_ASCII] = ...` through `[PG_SHIFT_JIS_2004] = ...`; `src/common/encnames.c:308-310` `pg_enc2name_tbl` keyed the same way, `:410-446` `pg_enc2icu_tbl`, and `:448-449` `StaticAssertDecl(lengthof(pg_enc2icu_tbl) == PG_ENCODING_BE_LAST + 1, "pg_enc2icu_tbl incomplete")`.
  - `src/test/modules/test_escape/test_escape.c:41-50` `pe_test_escape_func` with named capability flags, `:396-400` the table with `.name =`, `.reports_errors =`; `:443-444` `TV`/`TV_LEN` macros build rows, taking the length from `sizeof(string) - 1` so embedded NULs count.
  - `src/test/modules/test_json_parser/test_json_parser_incremental.c:72-82`: `JsonSemAction` callbacks by designated initializer; `src/test/modules/test_saslprep/test_saslprep.c:125-137`: code-point ranges as a `static const` struct array with per-row comments.
  - Exception: tables searched by key in sorted order (the sorted encoding-name table in `encnames.c`) are positional, because order is what the search relies on.
  - Areas reached: A (fe-connect.c), E (tab-complete.in.c), F (wchar.c, encnames.c), G (test_escape, test_json_parser, test_saslprep).
- **Check:** families of near-identical code or calls (option copying, query variants, test cases) are data plus one walker. Arrays indexed by an enum use `[ENUM] =` initializers, and a table that must be complete has a `StaticAssertDecl` on its length. A violation is copy-pasted near-identical code, or a positional initializer list whose order must match an enum defined elsewhere.
- **Applies when:** many cases share one shape and differ only in values.
- **Don't apply when:** the cases differ in structure, or there are only one or two of them.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TYP-003: Terminate static tables and keyword lists with a sentinel entry (a `NULL` pointer, a `NULL`-keyed row, or a zero version) and walk them to the sentinel.

- **Rationale:** sentinel-terminated arrays can be written as static initialisers and walked with a single pointer, and libpq's keyword/value API uses the same convention, so every loop over such a list looks alike.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:419-421`: `PQconninfoOptions` ends with "Terminating entry --- MUST BE LAST"; loops such as `:1003` stop at `option->keyword == NULL`; `:735-737` `PQconnectdbParams` "takes two NULL terminated arrays", walked at `:6544`.
  - `src/bin/psql/startup.c:274-275` and `src/bin/psql/command.c:4231-4232`: psql ends its keyword/value arrays with `NULL`; `src/fe_utils/connect_utils.c:83-84` does the same, followed by `Assert(i <= lengthof(keywords))`.
  - `src/include/fe_utils/print.h:169`, `:171`: headers and cells are "NULL-terminated array"; `src/fe_utils/print.c:460`, `:474` loop `for (ptr = cont->headers; *ptr; ptr++)`; `src/fe_utils/mbprint.c:289` "lines[i].ptr == NULL indicates the end of the array", set at `:382`.
  - `src/bin/psql/tab-complete.in.c:102-105`: `VersionedQuery` arrays end with `min_server_version = 0`; `:1368` `{NULL} /* end of list */`; `:371-375` `COMPLETE_WITH` builds `{ __VA_ARGS__, NULL }`.
  - `src/fe_utils/string_utils.c:820-821`: `SplitGUCList` returns "a malloc'd, null-terminated array of pointers".
  - Exceptions: arrays that cross the query API with a separate count (`PQexecParams` and its `nParams`) are counted, not terminated; `printTableContent` keeps `ncolumns`/`nrows` for the table's shape beside its NULL-terminated arrays (`print.h:167-171`).
  - Areas reached: A (fe-connect.c), D (startup.c, command.c), E (print.h, print.c, mbprint.c, tab-complete.in.c), F (connect_utils.c, string_utils.c).
- **Check:** static lists and keyword lists end in a documented sentinel, and loops stop on it. A missing terminator in a static list, or a loop over such a list that relies on a hard-coded length, is a finding.
- **Applies when:** static tables and string lists in C.
- **Don't apply when:** the data may legitimately contain the sentinel value, the element count is part of a protocol message, or the language has sized slices.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-TYP-004: Store user-supplied connection options as the raw strings given, validate enumerated ones against their full spellings once, and afterwards test them by first character with a comment naming the value, or through a derived enum where first letters collide.

- **Rationale:** the original text can be reported back (`PQconninfo`), copied into a cancel connection and reparsed on reset, and a parse error names the option and its text. Once the value is known to be one of a closed set with distinct first letters, a one-character test is cheap; the trailing comment keeps it readable and greppable by the full value.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:386-387`: `connect_timeout`, `pgtcp_user_timeout` "(numeric string)"; `:400-405` keepalive settings as `char *`.
  - `src/interfaces/libpq/fe-connect.c:2810-2813`: `connect_timeout` parsed with `pqParseIntParam` when the blocking loop starts; `:2499-2502`, `:2517-2522` keepalive values parsed when the socket is set up; `src/interfaces/libpq/fe-cancel.c:414-419` `PQgetCancel` parses the same strings for the cancel path.
  - `src/interfaces/libpq/fe-connect.c:1744-1746`, `:1783-1788`: `channel_binding` and `sslmode` validated by full `strcmp` against every allowed value.
  - `src/interfaces/libpq/fe-auth.c:448` `conn->channel_binding[0] == 'r' && /* require */`, `:500` `!= 'd' /* disable */`, `:913` `sslcertmode[0] == 'r' /* require */`; `src/interfaces/libpq/fe-auth-scram.c:404`, `:545` `channel_binding[0] != 'd' && /* disable */`; `src/interfaces/libpq/fe-secure-openssl.c:985` `sslmode[0] == 'v' /* "verify-ca" or "verify-full" */`, `:1012` `sslcertmode[0] == 'd' /* disable */`; `src/interfaces/libpq/fe-connect.c:1797-1808` a `switch (conn->sslmode[0])` with each case commented.
  - Where values share a first letter, the code tells them apart in full (`src/interfaces/libpq/fe-secure-common.c:263` `strcmp(conn->sslmode, "verify-full")`), or derives an enum: `target_session_attrs` ("primary", "prefer-standby") becomes `target_server_type` at `fe-connect.c:2006-2030`, `load_balance_hosts` becomes `load_balance_type` at `:2081-2097`.
  - The naming comment is consistent in the authentication and TLS files; several first-character tests in `fe-connect.c` have none (`:1840`, `:3272`, `:3684`).
  - Local: areas A and C only.
- **Check:** option fields in the connection struct are `char *`; typed values are separate derived fields (`target_server_type`, `load_balance_type`). A first-character test is a violation if the value was not validated against a closed set first, if two allowed values share that character and the test must tell them apart, or (in the auth and TLS code) if it has no comment naming the value.
- **Applies when:** configuration that must be echoed back or re-applied, with small closed value sets.
- **Don't apply when:** values are free-form or the set may grow to collide (use an enum), or the value is parsed on a hot path.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### PGCLIENT-TYP-005: Hold fixed-length key material in stack or struct arrays sized by a `*_MAX_KEY_LEN` macro defined as the largest supported digest, and pass the actual key length alongside.

- **Rationale:** no allocation, so no out-of-memory path in the middle of a crypto computation; supporting a longer hash means raising one macro, and the length argument keeps the code ready for several hashes.
- **Evidence:**
  - `src/include/common/scram-common.h:26-30`: `SCRAM_MAX_KEY_LEN` "should be the maximum of SCRAM_SHA_*_KEY_LEN among the hash methods supported".
  - `src/common/scram-common.c:47-48` `uint8 Ui[SCRAM_MAX_KEY_LEN]`, `Ui_prev[...]`; `:213-215` `salted_password`, `stored_key`, `server_key`, with `key_length` passed separately (`:209`).
  - `src/interfaces/libpq/fe-auth-scram.c:62-66`, `:80`: state holds `key_length` and `SaltedPassword[SCRAM_MAX_KEY_LEN]`, `ServerSignature[SCRAM_MAX_KEY_LEN]`; `:770-772`, `:849-850` locals sized the same way.
  - Local: area C only.
- **Check:** look for digest buffers sized by a literal (`uint8 buf[32]`) or a single-algorithm constant where several algorithms are possible, or uses that assume the maximum length instead of the passed one.
- **Applies when:** fixed-size digests and keys from a small set of algorithms.
- **Don't apply when:** sizes are unbounded or come from the peer; allocate and bound-check those instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## MAC: Macros and preprocessor

### PGCLIENT-MAC-001: When one source file serves several builds (backend and frontend, libpq and programs) or mirrors a twin file, put a block of shim macros at the top that gives each facility one neutral spelling, and write the body against those names.

- **Rationale:** `#ifdef FRONTEND` stays out of the function bodies, the differences between builds are listed in one place, and a mirrored body stays textually close to its twin so a fix can be carried across and diffs show only real differences.
- **Evidence:**
  - `src/common/cryptohash_openssl.c:41-47`, `src/common/hmac_openssl.c:41-48`: `ALLOC`/`FREE` mapped to `MemoryContextAlloc`/`pfree` or `malloc`/`free`.
  - `src/common/saslprep.c:38-46`: `STRDUP`/`ALLOC`/`FREE` per build.
  - `src/interfaces/libpq/fe-secure-gssapi.c:63-77`: "To allow the functions in this file to look mostly like those in be-secure-gssapi.c, set up these macros", e.g. `#define PqGSSSendBuffer (conn->gss_SendBuffer)`.
  - `src/common/jsonapi.c:31-86`: `STRDUP`/`ALLOC`/`ALLOC0`/`REALLOC`/`FREE` and `jsonapi_*StringInfo` map to malloc and PQExpBuffer in libpq, to palloc and StringInfo elsewhere.
  - `src/common/rmtree.c:25-36`: `pg_log_warning`, `LOG_LEVEL`, `OPENDIR`, `CLOSEDIR` defined per build.
  - `src/common/exec.c:53-71`: `log_error(errcodefn, ...)`, "Hacky solution to allow expressing both frontend and backend error reports in one macro call".
  - Exception: `src/common/controldata_utils.c:90-134` repeats `#ifndef FRONTEND` pairs at each call site instead.
  - Local: areas C and F only; the pattern belongs to the dual-build `src/common` files and the one mirrored libpq file.
- **Check:** in a dual-build or mirrored file, `#ifdef FRONTEND` (or the build switch) appears mainly in the top shim block and around whole functions, and the body calls the neutral names. A violation is a direct `palloc`/`malloc` in a shared body, or the same `#ifdef` pair repeated at every call site.
- **Applies when:** one source file must compile against two runtime APIs, or two near-identical files are kept in step.
- **Don't apply when:** the difference is a single call, or the variants differ in logic rather than spelling.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-MAC-002: Write every multi-statement macro as `do { ... } while (0)` with parenthesised arguments, keep real logic in an out-of-line helper the macro calls, and define helper macros beside their only user (inside the function, `#undef`'d at its end, when only that function uses them).

- **Rationale:** the wrapper makes the macro behave as one statement in `if`/`else` chains; logic in macros is hard to debug, so the helper keeps the decision visible while the macro only does what a function cannot (a `goto`, a `return`, a static list); local definitions keep file-specific constants and shorthands out of shared headers.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:3201-3215` `ENCRYPTION_NEGOTIATION_FAILED(msg)` switches on `encryption_negotiation_failed(conn)`, `:3222-3231` `CONNECTION_FAILED()` wraps `connection_failed(conn)`; `:4761-4762` "Out-of-line portion of the ENCRYPTION_NEGOTIATION_FAILED() macro"; `:4820-4827` `SELECT_NEXT_METHOD` defined inside its function and `#undef`'d at `:4882`; `:4068` `MAX_ERRLEN` defined in place and `#undef`'d at `:4106`.
  - `src/interfaces/libpq/fe-protocol3.c:2475-2485`: `ADD_STARTUP_OPTION` defined inside the function that uses it; `:38-46` `VALID_LONG_MESSAGE_TYPE` with `(id)` parenthesised; `:1204-1205` `DISPLAY_SIZE` in the function body; `src/interfaces/libpq/fe-print.c:613` `DEFAULT_FIELD_SEP` likewise.
  - `src/interfaces/libpq/fe-secure.c:66-88`: `DISABLE_SIGPIPE`, `REMEMBER_EPIPE`, `RESTORE_SIGPIPE`, wrapped, with `(spinfo)` parenthesised and the work done by `pq_block_sigpipe`/`pq_reset_sigpipe`.
  - `src/bin/psql/input.c:277-292`: `BEGIN_ITERATE_HISTORY`/`END_ITERATE_HISTORY`, a deliberate pair that opens and closes one `do { ... } while(0)`.
  - `src/bin/psql/tab-complete.in.c:260-266`, `:268-272`, `:371-375`: `COMPLETE_WITH_*` macros wrapped, building `static const char *const list[] = { __VA_ARGS__, NULL }` inside; the single-expression `COMPLETE_WITH_GENERATOR` (`:464-465`) is not wrapped.
  - `src/common/jsonapi.c:69-73`: backend `FREE` wrapped, evaluating its argument once "to avoid future hair-pulling".
  - Search: every multi-line statement macro in the area A-F files (36 definitions) opens with `do {`; none is a bare statement list. Argument parenthesisation is the norm but not universal: `SELECT_NEXT_METHOD` uses `method` bare and is only called with constants.
  - Areas reached: A (fe-connect.c), B (fe-protocol3.c, fe-print.c), C (fe-secure.c), D (input.c), E (tab-complete.in.c), F (jsonapi.c).
- **Check:** every macro that expands to more than one statement has the `do/while (0)` wrapper and parenthesised parameters; a macro holding more than a call plus `goto`/`return` dispatch is a smell; a function-specific macro sits in that function and is `#undef`'d after it.
- **Applies when:** C code uses function-like macros.
- **Don't apply when:** an inline function would do; prefer it where types are known and no control transfer is needed.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-MAC-003: Hide the implicit arguments of a long rule list behind function-local variadic macros that pass the local state and an argument count from `VA_ARGS_NARGS`.

- **Rationale:** hundreds of completion rules would otherwise repeat `previous_words_count, previous_words, N,`; the macros make each rule read like the SQL it matches and cannot get the count wrong.
- **Evidence:**
  - `src/bin/psql/tab-complete.in.c:1883-1891`: `prev_wd` .. `prev9_wd` defined inside `psql_completion`, after a caution about checking the word count (`:1878-1881`).
  - `src/bin/psql/tab-complete.in.c:1894-1921`: `TailMatches`, `Matches`, `HeadMatches` and their `CS` variants pass `VA_ARGS_NARGS(__VA_ARGS__)`.
  - `src/bin/psql/tab-complete.in.c:1596-1597`: `cimatch` defined inside `word_matches`; `:1689`, `:1739`, `:1826` `Assert(narg <= lengthof(argarray))` guards the variadic copy.
  - `src/bin/psql/tab-complete.in.c:2202-2206`: rules written with them.
  - Local: area E only.
- **Check:** shorthand macros for local state are defined in the function that owns the state, and counts come from `VA_ARGS_NARGS`, not literal numbers.
- **Applies when:** a long, table-like sequence of calls shares the same context arguments.
- **Don't apply when:** the macro would be used outside the scope that defines its hidden variables.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### PGCLIENT-MAC-004: Embed catalog code constants into client SQL with `CppAsString2(CONSTANT)` rather than writing the literal value.

- **Rationale:** the SQL then follows the C definition of `RELKIND_RELATION`, `PROKIND_AGGREGATE` and the like, and a grep for the constant finds every query that depends on it.
- **Evidence:**
  - `src/bin/psql/describe.c:105` `"WHERE p.prokind = " CppAsString2(PROKIND_AGGREGATE)`; `:172-173` `AMTYPE_INDEX`/`AMTYPE_TABLE`; `:4169-4177` the `RELKIND_*` values in a `CASE`; 95 uses in the file.
  - `src/bin/psql/tab-complete.in.c:146-150`: the `SchemaQuery` comment prescribes it; `:700-701` an instance; 45 uses in the file.
  - Exceptions: `describe.c:4275` `"'s'," /* was RELKIND_SPECIAL */` for a constant that no longer exists; `tab-complete.in.c:523` `p.prokind = 'a'` and `:663` `p.prokind = 'p'` are literals.
  - Local: area E only (one other use in `src/bin/psql/startup.c`).
- **Check:** a query that compares a catalog code column to a literal `'r'`, `'a'` and so on, when a C constant exists, violates it.
- **Applies when:** client SQL refers to enumerated codes defined in shared headers.
- **Don't apply when:** the constant no longer exists in the headers (old-server compatibility).
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-MAC-005: In C test drivers, reach failure-reporting helpers through macros that pass `__LINE__`, and compile progress tracing only under a `DEBUG_OUTPUT` switch that expands to nothing otherwise.

- **Rationale:** a helper such as "expect the next result to have status X" is called hundreds of times, so the failure must name the call site, not the helper. Progress chatter helps when debugging a hang in a nonblocking loop but would make normal test output noisy and unstable.
- **Evidence:**
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:65-73`: "wrapped in macros to make the reported line number in an error match the line number of the invocation"; `#define pg_fatal(...) pg_fatal_impl(__LINE__, __VA_ARGS__)`; `:81` prints `progname:line:`.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:94`, `:116`, `:129`, `:145`, `:216-217`: the same for `confirm_result_status`, `consume_result_status`, `consume_null_result`, `consume_query_cancel`, `send_cancellable_query`, each `_impl` taking `int line` first.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:38-42`: `#ifdef DEBUG_OUTPUT` defines `pg_debug(...)` as `do { fprintf(stderr, __VA_ARGS__); } while (0)`, else empty; used at `:364`, `:1031`, `:1151`.
  - Local: area G only.
- **Check:** assertion-like helpers in C tests are called through a macro adding `__LINE__`; debug-only prints sit behind one compile-time switch.
- **Applies when:** C test code factors repeated checks into helpers, or has loops whose progress matters only when debugging.
- **Don't apply when:** the test framework already records call sites, or the output is needed to diagnose CI failures.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

## PRT: Portability and configuration

### PGCLIENT-PRT-001: Gate optional library features on configure-probed `HAVE_*`/`USE_*` symbols or on the library's own constant being defined, never on version-number comparisons, and give each guarded feature a working fallback or a clear "not supported" message.

- **Rationale:** feature probes work with forks (LibreSSL, libedit) and backports, where version numbers mislead; each guarded block says exactly what it needs; and the fallback keeps the program usable without the feature.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure-openssl.c:392` `#if HAVE_X509_GET_SIGNATURE_INFO`, `:466` `HAVE_SSL_CTX_SET_CERT_CB`, `:720` `HAVE_SSL_CTX_SET_KEYLOG_CALLBACK`; `:1452` `#ifdef SSL_R_VERSION_TOO_HIGH`, `:1614` `SSL_AD_NO_APPLICATION_PROTOCOL`, `:1630` `ERR_SYSTEM_ERROR`, `:1997-2010` `TLS1_1_VERSION` .. `TLS1_3_VERSION`.
  - `src/interfaces/libpq/fe-secure-openssl.c:1086-1094`: without the keylog callback, a warning is printed; the only version symbol, `LIBRESSL_VERSION_NUMBER` (`:1089`), just picks its wording. Search: no `OPENSSL_VERSION_NUMBER` test in libpq, psql, fe_utils or src/common (0 hits).
  - `src/interfaces/libpq/fe-secure-common.c:207` `#ifdef HAVE_INET_PTON`; `src/interfaces/libpq/fe-auth.c:34` `#ifdef HAVE_SYS_UCRED_H`.
  - `src/bin/psql/input.c:70-106`: with `USE_READLINE` input comes from `readline()`, otherwise `fputs(prompt)` and `gets_fromFile(stdin)`; `:82` and `:357-360` the narrower `HAVE_RL_RESET_SCREEN_SIZE` and `HAVE_RL_VARIABLE_BIND`; `:440-470` `HAVE_HISTORY_TRUNCATE_FILE && HAVE_APPEND_HISTORY` with a `write_history` fallback "don't have append support"; `:532-533` without readline, `\s` reports "history is not supported by this installation".
  - `src/bin/psql/prompt.c:358-367`: `%[ %]` markers only `#if defined(USE_READLINE) && defined(RL_PROMPT_START_IGNORE)`; `src/bin/psql/help.c:608-616` `TIOCGWINSZ`, falling back to width 80.
  - `src/bin/psql/tab-complete.in.c:47-48`: the whole file under `USE_READLINE`; `:68-74` maps `rl_filename_completion_function`/`rl_completion_matches` to the old libedit names once at file top when `HAVE_RL_*` is missing; `:81-83` derives `USE_FILENAME_QUOTING_FUNCTIONS`; `:2127-2129` `HAVE_RL_COMPLETION_SUPPRESS_QUOTE`.
  - `src/fe_utils/print.c:36-39` derives `NEED_COUNT_TABLE_LINES` from `TIOCGWINSZ`; `:822-830` and `:3117-3144` fall back when it is absent ("without TIOCGWINSZ, pager == 1 acts the same as pager > 1").
  - Areas reached: C (fe-secure-openssl.c, fe-secure-common.c, fe-auth.c), D (input.c, prompt.c, help.c), E (tab-complete.in.c, print.c).
- **Check:** grep for version comparisons (`OPENSSL_VERSION_NUMBER >=`, readline version macros) that gate behaviour; each is a violation unless no probe is possible. Every `#ifdef` on an optional dependency has an `#else` that keeps the entry point working or reporting clearly; a command that silently does nothing without the feature is a violation. Name aliases for old library spellings are defined once at file top.
- **Applies when:** the code builds against several versions or forks of an optional dependency.
- **Don't apply when:** the dependency is mandatory and pinned to one version.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-PRT-002: Keep a compiled-out feature's option names and keywords recognised in every build, and reject only the values that need the missing feature, with a message saying this build does not support it.

- **Rationale:** connection strings and command lines stay portable across builds; `sslmode=prefer` works without SSL, while `sslmode=require` fails with an accurate message about the build instead of a misleading "unknown option".
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:277-282`: "ssl options are allowed even without client SSL support because the client can still handle SSL modes "disable" and "allow""; `:353-356` "all GSS options are exposed even in builds that don't have support".
  - `src/interfaces/libpq/fe-connect.c:1796-1810`: without `USE_SSL`, `require`/`verify-*` fail with "%s value \"%s\" invalid when SSL support is not compiled in"; `:1761-1775` the same for `sslrootcert=system`.
  - `src/fe_utils/option_utils.c:94-103`: "syncfs" is recognised; without `HAVE_SYNCFS` it errors "this build does not support sync method"; `src/common/file_utils.c:132-135` and `:242-245` the same at the point of use.
  - `src/common/compression.c:171-196`: LZ4, ZSTD and gzip without their libraries set `parse_error` "this build does not support compression with %s".
  - `src/bin/psql/input.c:532-533`: `\s` stays a command without readline and reports "history is not supported by this installation".
  - Areas reached: A (fe-connect.c), D (input.c), F (option_utils.c, file_utils.c, compression.c).
- **Check:** option tables and keyword parsers carry no feature `#ifdef`; the `#ifdef HAVE_X`/`USE_X` sits at validation or use, and its `#else` produces an error naming the option and value or the feature. A violation is the option string itself inside the `#ifdef`.
- **Applies when:** optional build-time features are selectable by users.
- **Don't apply when:** internal implementation choices invisible to users.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-PRT-003: Hide platform differences behind project macros and helpers defined in one place (socket error access, socket-option spellings, byte order), test for features rather than operating systems in the main code path, and keep the platform include block at the top of the file.

- **Rationale:** the connection and protocol code reads the same on every platform; one block of `#if`s decides what each macro means, and `pg_hton32`/`pg_ntoh32` hide endianness so wire handling is identical everywhere.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:970-982`: `SOCK_ERRNO`, `SOCK_STRERROR`, `SOCK_ERRNO_SET` "to let error-handling code be portable" (the Windows branch is the hook); used in `src/interfaces/libpq/fe-secure.c:199`, `:205`, `:241`.
  - `src/interfaces/libpq/fe-connect.c:97-114`: `PG_TCP_KEEPALIVE_IDLE` chosen from `TCP_KEEPIDLE`/`TCP_KEEPALIVE_THRESHOLD`/`TCP_KEEPALIVE`; `:3318`, `:3328` `#ifdef SOCK_CLOEXEC`/`SOCK_NONBLOCK`, with fallbacks at `:3382` and `:3392`.
  - `src/interfaces/libpq/fe-misc.c:709-713`: `#ifdef EAGAIN` / `#if defined(EWOULDBLOCK) && (!defined(EAGAIN) || (EWOULDBLOCK != EAGAIN))`, repeated at `:804-808` and `:1032-1036`; `:1288` `#ifdef HAVE_POLL` chooses poll over select.
  - `src/interfaces/libpq/fe-exec.c:21`, `fe-protocol3.c:21`, `fe-trace.c:22`, `fe-lobj.c:27`, `fe-print.c:21`: the same `#ifdef WIN32 / #else <unistd.h> ... #endif` include block at the top of each file.
  - Byte order: `src/interfaces/libpq/fe-misc.c:230-268` (`pqGetInt`/`pqPutInt`), `fe-protocol3.c:2467`, `fe-trace.c:133`, `:151`, `fe-lobj.c:1033-1038`; `src/interfaces/libpq/fe-secure-gssapi.c:227`, `:350`; `src/common/scram-common.c:44` `pg_hton32(1)`. Search: no `htonl`/`ntohl`/`htons`/`ntohs` call anywhere in `src/interfaces/libpq/` (0 hits).
  - Areas reached: A (libpq-int.h, fe-connect.c, fe-misc.c), B (fe-exec.c, fe-protocol3.c, fe-trace.c, fe-lobj.c), C (fe-secure.c, fe-secure-gssapi.c, scram-common.c).
- **Check:** socket error code reads `SOCK_ERRNO`, not `errno`; `#ifdef` tests in function bodies name the feature constant, not an OS; wire integers go through `pg_hton*`/`pg_ntoh*`, never `htonl` or manual shifting; platform `#ifdef`s outside the include block are rare and small.
- **Applies when:** C code built on several platforms, or speaking a binary protocol.
- **Don't apply when:** single-platform code.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-PRT-004: Gate behaviour on the server's version by comparing the integer version (`PQserverVersion()`, `pset.sversion`, `conn->sversion`) with six-digit `PG_VERSION_NUM` constants; order multi-way ladders newest first, name a threshold that is reused, and mark temporary compatibility code with the version at which it can go.

- **Rationale:** client code talks to many server releases; integer comparisons are exact and greppable, a newest-first ladder puts the current server's query on top, and the removal note keeps compatibility code from living forever.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:4469`: `conn->sversion < 90000` decides how to learn hot-standby state; `src/interfaces/libpq/fe-exec.c:4607` `conn->sversion >= 90000` picks the bytea escape format.
  - `src/bin/psql/command.c:4490-4491`: warns when the server is newer or `pset.sversion < 90200`; `:6295` `pset.sversion >= 90400` chooses the view-definition query.
  - `src/bin/psql/describe.c:1648`, `:1666`, `:1683`, `:1700`, `:1717`: `>= 120000`, `100000`, `90500`, `90400`, else, newest first, each branch a complete query; `:100` and `:350` two-way splits on `110000` that branch a query fragment instead (102 `pset.sversion` tests in the file).
  - `src/bin/psql/tab-complete.in.c:94-105`: versioned query lists "must be stored in descending server version order", ending with `min_server_version = 0`; `:131-136` likewise for `SchemaQuery`; `:519-535` an instance; `:5847` the walker skips entries until `pset.sversion >= min_server_version`.
  - `src/include/fe_utils/recovery_gen.h:17-21` `#define MINIMUM_VERSION_FOR_RECOVERY_GUC 120000`, used at `src/fe_utils/recovery_gen.c:46`, `:134`; `src/common/file_utils.c:43-46` `MINIMUM_VERSION_FOR_PG_WAL 100000`, used at `:110`.
  - `src/fe_utils/string_utils.c:450-454`: "XXX This is a kluge ... It can go away once pre-v19 servers are out of support" with `PQserverVersion(conn) < 190000`; `:1231` `>= 120000`.
  - Areas reached: A (fe-connect.c, fe-exec.c), D (command.c), E (describe.c, tab-complete.in.c), F (recovery_gen.c, file_utils.c, string_utils.c).
- **Check:** version tests compare integers in `PG_VERSION_NUM` form, never version strings; ladders run newest first; a threshold used more than once has a named macro; workarounds for old servers say when they can be removed. A violation is `strcmp(PQparameterStatus(conn, "server_version"), "12") >= 0` or an ascending ladder.
- **Applies when:** a client must work across several server releases.
- **Don't apply when:** client and server ship and upgrade together.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-PRT-005: Mark each user-facing message for translation exactly once: wrap literals in `_()` or `libpq_gettext()` at the print site, pass them bare to functions declared as gettext triggers in `nls.mk`, and mark SQL text with `gettext_noop` so it is translated only when printed.

- **Rationale:** the message catalogue is extracted mechanically, so whatever reaches the user must be visible to xgettext once and only once. SQL sent to the server must not be translated at the call site, because the client's encoding may differ and the query must stay valid; translation is deferred to the printer and guarded.
- **Evidence:**
  - `src/interfaces/libpq/nls.mk:19-26`: `libpq_append_conn_error:2`, `libpq_append_error:2`, `libpq_gettext`, `pqInternalNotice:2` declared triggers; `src/interfaces/libpq/fe-connect.c:1749` passes "invalid %s value: \"%s\"" bare; `:2430` `libpq_gettext("connection to server on socket ...")` at a direct use.
  - `src/interfaces/libpq/fe-secure-openssl.c:1090`: `fprintf(stderr, libpq_gettext("WARNING: sslkeylogfile support requires OpenSSL\n"))`.
  - `src/bin/psql/nls.mk:27-31`: `GETTEXT_TRIGGERS = $(FRONTEND_COMMON_GETTEXT_TRIGGERS) HELP0 HELPN N_ addQueryComment:2 simple_prompt ...`; `src/nls-global.mk:78-81` puts `pg_log_error` and the other `pg_log_*` functions in the common trigger list.
  - `src/bin/psql/help.c:37-39`: `#define HELP0(str) appendPQExpBufferStr(&buf, _(str))`; `src/bin/psql/mainloop.c:192`, `:214-215`: `printf(_("Use \"\\q\" to leave %s.\n"), ...)`, `puts(_("The input is a PostgreSQL custom-format dump..."))`.
  - `src/bin/psql/common.c:1410-1414`: `\gdesc` column titles as `gettext_noop("Column")`; `:2632-2659` `addQueryComment` translates only when server and client encodings match and the result verifies.
  - `src/bin/psql/describe.c:85-90` labels passed as `gettext_noop(...)` arguments to `%s` (405 uses in the file); `:136` `myopt.translate_header = true` (44 uses); `:154`, `:210-211` `static const bool translate_columns[]` with `lengthof()` for the count; `:312-315` a second array for servers before 9.6 whose column set differs; `src/include/fe_utils/print.h:191-194` the options; `src/fe_utils/print.c:3810` applies them per cell.
  - `src/common/compression.c:175-176`: `psprintf(_("this build does not support compression with %s"), ...)`.
  - Search: no `pg_log_*(_(` and no `libpq_append_*error(..., _(` or `libpq_gettext(` double marking in the A-F files (0 hits).
  - Areas reached: A (nls.mk triggers, fe-connect.c), C (fe-secure-openssl.c), D (nls.mk, help.c, mainloop.c, common.c), E (describe.c, print.c), F (compression.c).
- **Check:** look for `printf`/`puts`/`fprintf` of English literals not wrapped in `_()`/`libpq_gettext()` (other than protocol or SQL text), and for double marking such as `pg_log_error(_("..."))`. A new text-taking helper must be added to `GETTEXT_TRIGGERS`. Describe-style SQL never contains a bare English column alias, and the `translate_columns` array length equals the column count for that server version.
- **Applies when:** the program is localised with gettext.
- **Don't apply when:** the program is not localised, or the output is machine-read and must be stable.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-PRT-006: Obtain encoding IDs from the linked libpq at run time instead of compiling them in, when code outside libpq may run against a different libpq than it was built with.

- **Rationale:** encoding numbers are defined by the libpq the program runs with; a compile-time constant from `pg_wchar.h` could disagree after a libpq upgrade.
- **Evidence:**
  - `src/fe_utils/mbprint.c:18-27`: "To avoid version-skew problems, this file must not use declarations from pg_wchar.h: the encoding IDs ... are determined by the libpq.so we are linked with".
  - `src/fe_utils/mbprint.c:29`: its own `pg_wchar` typedef; `:31-41` `pg_get_utf8_id()` caches `pg_char_to_encoding("utf8")`, and `:43` defines `PG_UTF8` as that call; `:352`, `:394` used in comparisons.
  - `src/fe_utils/mbprint.c:186`, `:190`: character length and width via libpq's `PQmblen`/`PQdsplen`.
  - Local: area E only.
- **Check:** code outside libpq that compares encodings uses libpq calls for the IDs, not `PG_UTF8` from the server headers.
- **Applies when:** a utility layer is shared by programs that link a separately versioned client library.
- **Don't apply when:** the library and caller are always built together.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-PRT-007: Avoid behaviour the C standard leaves to the implementation, such as `malloc(0)` and `realloc(NULL, ...)`, and comment the workaround.

- **Rationale:** old or unusual C libraries behave differently for zero-size allocations and a NULL `realloc`; explicit handling gives the same result everywhere.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:4656-4657`: "Avoid unportable malloc(0)", `malloc(buflen > 0 ? buflen : 1)`; `:4685-4688` "add one to avoid unportable malloc(0)"; `:4733-4734` "+1 avoids unportable behavior when buflen==0".
  - `src/interfaces/libpq/fe-exec.c:1004-1012`: "some old C libraries (like SunOS 4.1.x) coredump" on `realloc(NULL)`, so `:1044-1049` calls `malloc` on first use.
  - `src/common/fe_memutils.c:33-35`: "Avoid unportable behavior of malloc(0)", bumping size 0 to 1; `:75-77` the same for `realloc(NULL, 0)`.
  - Local: areas B and F only.
- **Check:** allocation sizes that can be zero are bumped to 1 or special-cased, and first allocations do not rely on `realloc(NULL)`, with a comment.
- **Applies when:** portable C targeting old or unusual libcs.
- **Don't apply when:** the target libc is fixed and documented.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-PRT-008: Gate tests on build features exported by the build as environment variables, probe every other prerequisite before use, and skip with a reason naming what is missing.

- **Rationale:** a test must not fail because a build was configured without SSL, GSSAPI, readline or injection points, or because a machine lacks `IO::Pty`, a well-behaved `wc`, an installed test extension or prepared hosts entries. Build features are read from the build's own record; everything else is probed.
- **Evidence:**
  - `src/interfaces/libpq/meson.build:165-169`: `'env': { 'with_ssl': ..., 'with_gssapi': ... }`; `src/test/authentication/meson.build:8-10`: `enable_injection_points`.
  - `src/interfaces/libpq/t/002_api.pl:11`: branches on `$ENV{with_ssl}`; `src/interfaces/libpq/t/005_negotiate_encryption.pl:88-91` reads `with_gssapi`/`with_ssl`, `:287-289` a `SKIP:` block "SSL not supported by this build".
  - `src/bin/psql/t/010_tab_completion.pl:13-16`: `plan skip_all => 'readline is not supported by this build'`; `:29-33` `eval { require IO::Pty; }`.
  - `src/test/authentication/t/007_pre_auth.pl:14-17`: "Injection points not supported by this build"; `:36` and `src/interfaces/libpq/t/005_negotiate_encryption.pl:155` `check_extension('injection_points')`.
  - `src/test/ssl/t/003_sslinfo.pl:19`: `plan skip_all => 'OpenSSL not supported by this build'`.
  - `src/bin/psql/t/030_pager.pl:20-33`: runs `wc -l` on known input and skips unless the output is exactly 2.
  - `src/interfaces/libpq/t/004_load_balance_dns.pl:56-64`: counts the prepared hosts-file lines and skips if they are missing.
  - Local: area G only.
- **Check:** every feature-dependent script reads a build-provided variable, and every optional dependency is probed, before use; each skip goes through `plan skip_all`/`skip` with a message naming the missing item. A violation is a test that fails on a build or machine lacking it.
- **Applies when:** the product has optional build-time features or tests rely on anything the build does not guarantee.
- **Don't apply when:** the feature or dependency is mandatory.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## INV: Invariants and assertions

### PGCLIENT-INV-001: Use `Assert` only for conditions the code or its caller guarantees (caller pre-validation, internal consistency, counters that must balance, coincidences of protocol constants), with a comment naming the guarantee where it is not obvious; check anything from the server, the user, a file or a public argument at run time.

- **Rationale:** Assertions vanish in release builds, so they document and test internal contracts without replacing checks on input. Anything a peer could violate, or that would be unsafe in production, is enforced in release builds too.
- **Evidence:**
  - B: `src/interfaces/libpq/fe-protocol3.c:2190-2191` "already validated by PQfn"; `:2442` two passes agree on size; `src/interfaces/libpq/fe-exec.c:1408-1409` "recyclable entries should not have a follow-on command"; `src/interfaces/libpq/fe-trace.c:684-685`, `:715-717`, `:791-792` shared message-type bytes. Search: these files hold 15 `Assert(` calls (5 in fe-exec.c, 2 in fe-protocol3.c, 8 in fe-trace.c, none in fe-lobj.c, libpq-events.c, fe-print.c); none checks caller or server input.
  - C: `src/interfaces/libpq/fe-secure-openssl.c:587` `Assert(host && host[0]); /* should be guaranteed by caller */`; `src/interfaces/libpq/fe-secure-gssapi.c:238-240` "our counters should all match up", `:315-321` with the reasoning above it; `src/interfaces/libpq/fe-auth.c:650-656` the asynchronous-authentication hook's postcondition, "In non-assertion builds, this postcondition is enforced at time of use in PQconnectPoll()"; `src/common/scram-common.c:225-227`, `:326`; `src/common/base64.c:100`, `:207`; `src/common/saslprep.c:1215` output-length assertions after encode loops.
  - E: `src/bin/psql/crosstabview.c:189` after a loop that must find the data column, `:368`, `:382` after `bsearch` over arrays built from the same result; `src/fe_utils/print.c:388`, `:3774-3776` "Assert caller supplied enough translate_columns[] entries"; user-facing checks in the same file use `pg_log_error` instead (`src/bin/psql/crosstabview.c:127-135`).
  - G: `src/test/modules/libpq_pipeline/libpq_pipeline.c:85`, `:174`, `:1037`, `:1409` assert the driver's own preconditions, while library results are checked with always-on `pg_fatal_impl` (`:100-108`).
  - Areas: B, C, E, G.
- **Check:** Each `Assert` is preceded by code or a stated contract that makes it true. A violation is an `Assert` on a value from the network, the user, a file or a public argument with no release-build check, or a test driver that checks library behaviour only with `Assert`.
- **Applies when:** The build has a debug mode with assertions enabled.
- **Don't apply when:** Assertions stay enabled in production (then they can double as checks), or the value comes from untrusted input.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-INV-002: State a function's caller obligations as `Assert`s at its entry (non-NULL arguments, positive counts, legal combinations, required call order), mark assertion-only variables `PG_USED_FOR_ASSERTS_ONLY`, and check size coupling between declarations with `StaticAssertDecl`.

- **Rationale:** The contract is checked in assertion builds and documented in the code itself, failing at the misuse rather than at a later corrupted read, at no cost in production builds. Static assertions catch an array that no longer matches the enum or table it shadows at compile time.
- **Evidence:**
  - A: `src/interfaces/libpq/fe-connect.c:1294-1295` `Assert(!more); Assert(i == conn->nconnhost);`; `:4778`, `:4803`; `:1210-1211` `StaticAssertDecl(lengthof(conn->allowed_sasl_mechs) == SASL_MECHANISM_COUNT, ...)`; `src/interfaces/libpq/fe-misc.c:1525` the error helpers assert their format.
  - C: `src/interfaces/libpq/fe-secure-openssl.c:587`; `src/interfaces/libpq/fe-auth.c:910` `StaticAssertDecl` that `allowed_auth_methods` has a bit for every request code.
  - D: `src/fe_utils/psqlscan.l:1170-1172` "Mustn't be scanning already", `:1235-1236` "Must be scanning already"; `src/bin/psql/psqlscanslash.l:484-485`, `:561-562`, `:702-703`; `src/fe_utils/conditional.c:155`, `:181`; `src/bin/psql/command.c:240-241`; `src/bin/psql/startup.c:1005` `Assert(newval != NULL); /* else substitute hook messed up */` (7 such asserts in startup.c's assign hooks); `src/bin/psql/psqlscanslash.l:557` `PG_USED_FOR_ASSERTS_ONLY`, `:739-740` `StaticAssertDecl` on the `init_idents` arrays; `src/bin/psql/common.c:1503`.
  - F: `src/fe_utils/string_utils.c:1346-1351` including "callers should never expect \"dbname.relname\" format"; `src/fe_utils/connect_utils.c:39-40` "Callers must supply at least dbname", `:160`; `src/fe_utils/parallel_slot.c:432-434`; `src/fe_utils/recovery_gen.c:36`; `src/common/controldata_utils.c:80`; `src/common/file_utils.c:619`; `src/common/encnames.c:448` `StaticAssertDecl`.
  - Areas: A, C, D, F.
- **Check:** Exported functions with pointer, count or ordering preconditions open with matching `Assert`s; parallel arrays sized from an enum or another array carry a `StaticAssertDecl`. A violation is a precondition only mentioned in a comment or checked deep in the body, an assertion with side effects, or an `Assert` standing in for validation of external input.
- **Applies when:** Internal APIs whose callers are trusted code, especially with call-order contracts.
- **Don't apply when:** The condition depends on external input; that needs a run-time check (LIM rules).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-INV-003: Where a broken assumption should be caught in development but must not crash a production build, `Assert` it and then continue on a safe fallback: an "internal error" failure, a default value, or a harmless no-op.

- **Rationale:** Developers find the missing call or corrupted state in assertion builds; users of release builds get a sensible error or default instead of a crash or undefined behaviour, which matters most in a library inside someone else's process.
- **Evidence:**
  - A: `src/interfaces/libpq/fe-connect.c:1657-1663` "Should not happen; the pointer list is corrupted." `Assert(false)`, then `CONNECTION_BAD` with "internal error: no space in allowed_sasl_mechs".
  - C: `src/interfaces/libpq/fe-secure-openssl.c:249-252` "shouldn't be possible" `Assert(false)`, then an error and `return -1`; `src/common/cryptohash_openssl.c:375-376` and `src/common/hmac_openssl.c:358-359` `Assert(false); /* cannot be reached */` then a defined return.
  - E: `src/bin/psql/describe.c:4333-4335`, `:4353-4354` `/* should not get here */` with the untranslated `pg_log_error_internal`, `:4367` `"List of ???"; /* should not get here */`; `src/fe_utils/print.c:3549-3551` `case PRINT_NOTHING: /* Shouldn't get here... */ break;`.
  - F: `src/fe_utils/string_utils.c:83-91` "In assertion builds it seems best to fail hard if the encoding was not set ... in production builds ... we instead just default to UTF-8"; `src/common/wchar.c:2015-2023` asserts a valid encoding, then still checks and falls back to `PG_SQL_ASCII`; `src/common/jsonapi.c:545-553` "Switching this flag after parsing has already started is a programming error" `Assert(false); return;`.
  - Areas: A, C, E, F.
- **Check:** An `Assert` of an internal assumption is followed by code that handles the asserted-impossible case gracefully; user-visible text for impossible states is untranslated. A violation is undefined behaviour in release builds after a failed precondition, or a translated message for a state users should never see.
- **Applies when:** Programming errors whose consequences can be contained.
- **Don't apply when:** Continuing would corrupt data or write past an array; fail hard instead (ERR-017's table-builder exits).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-INV-004: Mark branches believed unreachable with `Assert(false)` and a "should not happen" comment, or `pg_unreachable()`; in the flex scanners, which have no error framework, write a "can't get here" `fprintf(stderr, ...)` followed by `exit(1)`.

- **Rationale:** An explicit marker documents the belief and catches it in debug builds. In the lexers a corrupt `YY_START` would otherwise hand garbage to every caller, so they stop the process even in release builds.
- **Evidence:**
  - A: `src/interfaces/libpq/fe-connect.c:1657-1658` "Should not happen; the pointer list is corrupted." `Assert(false);`.
  - C: `src/common/cryptohash_openssl.c:375`, `src/common/hmac_openssl.c:358` `Assert(false); /* cannot be reached */` after a switch covering every error state; `src/interfaces/libpq/fe-secure-openssl.c:249-250`.
  - D: `src/bin/psql/startup.c:426-430` `/* should never come here */ Assert(false);`; `src/bin/psql/command.c:4450-4451` `case PGRES_POLLING_ACTIVE: pg_unreachable();`; `src/fe_utils/psqlscan.l:1322-1325`, `:1336-1339` and `src/bin/psql/psqlscanslash.l:676-679` `/* can't get here */ fprintf(stderr, "invalid YY_START\n"); exit(1);`.
  - Areas: A, C, D.
- **Check:** Default or else branches of switches over internal state are either omitted, so the compiler checks coverage, or carry one of these markers. A violation is a silent `default: break;` in a switch over internal state.
- **Applies when:** Switches and if-chains over internal state machines and enums.
- **Don't apply when:** The "impossible" value can come from outside; report it as an error instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-INV-005: Fail closed on security decisions: treat any unrecognised, unexpected or unverifiable input as a refusal, and say so in a comment where a lenient reading would have been possible.

- **Rationale:** An attacker can control the server's replies and the certificate contents before the server is authenticated. Defaults that let unknown cases through enable downgrade and bypass attacks.
- **Evidence:**
  - A: `src/interfaces/libpq/fe-connect.c:3822-3827` a server refusing SSL when SSL is required ends the attempt; `:3829-3845` an error response during the SSL exchange is not even read, because "we should not trust it as the server has not been authenticated yet", and any other reply is "invalid response to SSL negotiation".
  - C: `src/interfaces/libpq/fe-secure-common.c:222-230` an unknown IP length is an error, because "leniency seems wrong given the subject matter"; `src/interfaces/libpq/fe-auth.c:996-1006` unknown AuthRequest codes fail the `require_auth` check and are kept out of the bitmask path so they cannot shift past it; `src/interfaces/libpq/fe-secure-gssapi.c:206-211`, `:400-406` a GSS message without confidentiality is refused in both directions; `src/interfaces/libpq/fe-secure-openssl.c:1493-1503` the selected ALPN protocol is checked even though "doesn't hurt to check"; `:1266-1305` a private key file that is not a regular file, or has group or world access, is refused.
  - G: `src/test/ssl/t/001_ssltests.pl:868` asserts the key-permission refusal; `:128-131` asserts "server does not support SSL" under `sslmode=require`.
  - Areas: A, C, G.
- **Check:** In each security-relevant `switch` or `if`, the default or else branch refuses. A violation is a `default: break;` that continues the handshake, an unparseable certificate field that is skipped, or a pre-authentication server message that is trusted.
- **Applies when:** Code makes authentication, authorisation or encryption decisions from data an attacker may control.
- **Don't apply when:** Never for security decisions; for non-security parsing, tolerance may be better.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-INV-006: Pass every authentication request from the server through one policy function that checks it against the user's requirements before any method handler runs or any secret is sent.

- **Rationale:** `require_auth` and `channel_binding=require` cannot be enforced reliably if each method handler checks them. A single gate run first guarantees that no password or proof leaves the client for a disallowed method, and it catches servers that send OK without finishing an exchange.
- **Evidence:**
  - `src/interfaces/libpq/fe-auth.c:899-903`: "This is especially important when the client wishes to authenticate the server before any sensitive information is exchanged".
  - `src/interfaces/libpq/fe-auth.c:1074-1075`: `check_expected_areq` runs before the dispatch `switch` at `:1077`.
  - `src/interfaces/libpq/fe-auth.c:1020-1047`: the channel-binding policy, including the check on `AUTH_REQ_OK` that binding actually happened.
  - Tests: `src/test/authentication/t/001_password.pl:266-272` (`require_auth` failure with its exact message); `src/test/ssl/t/002_scram.pl:99-100`, `:106-109` (`channel_binding=require` accepted for SCRAM, refused for MD5).
  - Strength local: one code area (C) plus its tests (G).
- **Check:** Find where each server request is handled and confirm a single policy check comes before any handler that reads a password. A violation is a method handler that checks policy itself, or a path that reaches a handler first.
- **Applies when:** A client sends credentials in response to requests chosen by the peer.
- **Don't apply when:** The client chooses the method itself and never responds to server requests.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## CTL: Function shape and control flow

### PGCLIENT-CTL-001: Route a function's cleanup and error exits through forward `goto` to labels in one block at the end, named for their purpose (`cleanup`, `error`, `fail`, `sendquery_cleanup`), with a separate `oom_error` label where an out-of-memory message is added.

- **Rationale:** Every exit frees the same resources, resets the same one-shot state and sets the same status without duplicating cleanup in each branch, so an early failure cannot skip a step. A dedicated OOM label keeps the out-of-memory message consistent, and names say what the jump is for.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:7068-7072`: `cleanup:` frees both buffers and the copy on every path of the URI parser; `:2184-2187` and `:2346-2349` `oom_error:` in `pqConnectOptions2` and `PQsetdbLogin`; `:6183-6186` `exit: fclose(f);`.
  - `src/interfaces/libpq/fe-cancel.c:459-461`: `fail: free(cancel); return NULL;`; `:703` `cancel_errReturn:`.
  - `src/interfaces/libpq/fe-misc.c:832-842`: `definitelyEOF:` sets the message and falls through into `definitelyFailed:`.
  - `src/interfaces/libpq/fe-exec.c:1638-1641`: `sendFailed:` (34 `goto sendFailed` in the file, search); `:4410-4414` `overflow:`.
  - `src/interfaces/libpq/fe-protocol3.c:646`: `advance_and_error:`; `:1020-1023` `fail:` clears the result and buffer.
  - `src/interfaces/libpq/fe-auth.c:688-697`: `error:` and `oom_error:` in `pg_SASL_init`, both freeing `mechanism_buf` and `initialresponse`; `src/interfaces/libpq/fe-auth-scram.c:445-448`, `:597-600` `oom_error:`.
  - `src/common/saslprep.c:1224-1238`: `prohibited:` and `oom:`; `:1205-1207` notes there are no error exits after `result` is allocated. `src/common/base64.c:103-105`, `:210-212` `error:` zeroes the output.
  - `src/interfaces/libpq/fe-secure-gssapi.c:247-251`, `:420-424`: `cleanup:` releases the GSS buffer if still held.
  - `src/bin/psql/common.c:1142`, `:1157`, `:1191`, `:1283` jump to `:1309` `sendquery_cleanup`, which resets `\g`, `\gset`, `\gexec`, `\gdesc` and crosstab state; `:893`, `:910` jump to `:916` `loop_exit`.
  - `src/bin/psql/copy.c:109-217` jump to `:251` `error:`; `:540` jumps to `:700` `copyin_cleanup`. `src/bin/psql/startup.c:377`, `:450` jump to `:457` `error:`.
  - Areas: A, B, C, D.
- **Check:** In a function with two or more resources to release or state to reset and several failure points, look for one cleanup section reached by forward `goto`. A violation is the same frees copied into several early returns, where they can drift apart, or a backward `goto` used for cleanup.
- **Applies when:** C functions with several resources and several failure points.
- **Don't apply when:** The language has RAII, `defer` or `finally`, or the function has one resource.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### PGCLIENT-CTL-002: Never let an unexpected `switch` value pass silently: over an internal enum, list every value with no `default` (so the compiler warns about a missing case) and put a safe fallback after the switch; over codes from outside (wire bytes, library return codes, server statuses), end with a `default` that reports the unknown value or maps it to an "unknown" state.

- **Rationale:** For closed enums the compiler's missing-case warning is the check, and a `default` would hide a newly added member; production builds still return something defined for corrupt input. For open sets only a `default` can catch values that a new library version or a broken or hostile peer sends.
- **Evidence:**
  - `src/bin/psql/common.c:271`: "No default: we want a compiler warning for missing cases"; `src/common/compression.c:125-128` "no default, to provoke compiler warnings if values are added", then `Assert(false); return "???";`; `src/common/jsonapi.c:2417-2444` and `:2563-2566` "We don't use a default: case, so that the compiler will warn about unhandled enum values".
  - `src/common/cryptohash_openssl.c:365-376` and `src/common/hmac_openssl.c:348-359`: switches over the error enum with no default, then `Assert(false)` and a return.
  - `src/interfaces/libpq/fe-auth.c:872-889`: lists every `AuthRequest` and falls back after the switch to "unknown authentication type".
  - `src/interfaces/libpq/fe-exec.c:1731-1746`, `:3115-3136`: switches over `PGAsyncStatusType` list all values with no default.
  - `src/bin/psql/common.c:2861-2883`: `clean_extended_state` lists every `PSQL_SEND_*` value, including ones needing no action; `:1605-1727` the send-mode dispatch; `src/bin/psql/command.c:2160-2218`, `:2236-2287`, `:2301-2327` handle all six `ifState` values; `src/bin/psql/prompt.c:81-99` has no default and an initial value covers the gap.
  - `src/fe_utils/print.c:3510-3552`: `count_table_lines` lists every `printFormat` value, including `PRINT_NOTHING`.
  - External codes with a default: `src/interfaces/libpq/fe-protocol3.c:446-454` ("unexpected response from server"), `:1793-1795` (unknown transaction status byte maps to `PQTRANS_UNKNOWN`); `src/interfaces/libpq/fe-trace.c:820-822` ("Unknown message"); `src/interfaces/libpq/fe-secure-openssl.c:220-225`, `:1471-1474` ("unrecognized SSL error code: %d"); `src/interfaces/libpq/fe-auth.c:1268-1270` ("authentication method %u not supported"); `src/bin/psql/common.c:448-451`, `:1102-1105` ("unexpected PQresultStatus: %d"); `src/interfaces/libpq/fe-misc.c:239-243` (unsupported integer width).
  - Exceptions: the main dispatch over a stored state field keeps a `default` that reports the value as probable memory corruption and fails cleanly (`src/interfaces/libpq/fe-connect.c:2976-2978`, `:4685-4689` in `PQconnectPoll`; `src/interfaces/libpq/fe-exec.c:2221-2226` in `PQgetResult`; `src/interfaces/libpq/fe-auth-scram.c:290-293` "invalid SCRAM exchange state"). `printTable` ends its format dispatch with a fatal "invalid output format (internal error)" default (`src/fe_utils/print.c:3736-3739`). `src/common/logging.c:288-310` handles only two log levels and uses `default: break` for the rest.
  - Areas: A, B, C, D, E, F.
- **Check:** A switch over a project enum with `default: break;` that absorbs missing members is a violation, unless it is a state-machine dispatch whose default reports an invalid state. A switch over wire bytes, library codes or server statuses without a `default` is also a violation.
- **Applies when:** C or C++ compiled with `-Wswitch`-style warnings.
- **Don't apply when:** The language enforces exhaustive matching itself.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-CTL-003: Write a non-blocking handshake as one poll function that switches on the stored state, where each case either returns the I/O it is waiting for or sets the next state and jumps back to the top.

- **Rationale:** All progress is driven by the caller's event loop; the function never blocks, and a case can hand straight on to the next when no I/O is needed.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:2933-2979`: the first switch; reading states load data or return `PGRES_POLLING_READING`.
  - `src/interfaces/libpq/fe-connect.c:2982`: `keep_going: /* We will come back to here until there is nothing left to do. */`.
  - `src/interfaces/libpq/fe-connect.c:3510-3511`: `conn->status = CONNECTION_STARTED; return PGRES_POLLING_WRITING;`; `:3522-3523` connected at once, so set the state and `goto keep_going`.
  - `src/interfaces/libpq/fe-cancel.c:237-250`: `PQcancelPoll` follows the same contract, returning `PGRES_POLLING_READING` until the server closes the connection.
  - Areas: A only.
- **Check:** Every `case` ends in `return PGRES_POLLING_*`, `goto keep_going` or `goto error_return`; none calls a blocking wait.
- **Applies when:** Multi-step network handshakes driven by an external event loop.
- **Don't apply when:** The language has coroutines or async/await.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-CTL-004: Parse incoming protocol messages tentatively through a cursor reset to the committed start, and commit only after the whole message has been processed; on a short read return "need more data" with no side effects and restart from the message start next time.

- **Rationale:** Partial messages are normal on a non-blocking socket; a parser that can be re-entered from the top never has to save half-parsed state.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:579-581`: `inStart` (first unconsumed), `inCursor` (next byte to tentatively consume), `inEnd`.
  - `src/interfaces/libpq/fe-misc.c:74-76`: "for the Get routines, EOF only means there is not enough data in the buffer"; `:440-453` `pqParseDone` advances `inStart` once a message is parsed.
  - `src/interfaces/libpq/fe-protocol3.c:86-90`: each loop resets `inCursor` to `inStart` and returns on short data; `:457-461` `pqParseDone` only when parsing agrees with the length; `:894-896` "returns EOF if not enough data"; `:1821-1825`, `:2246-2250` the same reset in the COPY paths.
  - `src/interfaces/libpq/fe-connect.c:4006-4018`: "if we find the message is incomplete, we will return without advancing inStart, and resume here next time".
  - `src/interfaces/libpq/fe-connect.c:4108-4130`: once the full length is buffered, a later EOF means a malformed message, not "read more".
  - Areas: A and B.
- **Check:** Message handlers read through a cursor copied from the committed position, return EOF without changing connection state when data is short, and attach results or advance `inStart` only after all fields are read.
- **Applies when:** Framed protocols read from non-blocking streams.
- **Don't apply when:** Input is always complete before parsing, or streaming parsers must keep state across chunks for very large messages.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-CTL-005: Compute a variable-sized output exactly before allocating it, by running the same logic twice (measure, then fill) or by a sizing pass, instead of growing a buffer.

- **Rationale:** One exact allocation, with overflow checked during the measuring pass; in the two-pass form, "To avoid duplicate logic, this routine is called twice", so measure and fill cannot disagree.
- **Evidence:**
  - `src/interfaces/libpq/fe-protocol3.c:2447-2455`: `build_startup_packet` with `packet == NULL` only counts; `:2432-2442` the caller measures, allocates, fills and asserts the lengths match.
  - `src/interfaces/libpq/fe-exec.c:4269-4335`: `PQescapeInternal` scans and counts quotes and backslashes, checks the size for overflow, then allocates.
  - `src/interfaces/libpq/fe-print.c:471-491`: the border size is computed with overflow checks, then allocated.
  - `src/common/saslprep.c:1192-1201`: the UTF-8 result size is summed before `ALLOC`; `src/interfaces/libpq/fe-auth-scram.c:369`, `:574`, `:653` size base64 buffers with `pg_b64_enc_len`/`pg_b64_dec_len` first.
  - `src/fe_utils/mbprint.c:200-208`, `:287-291`: `pg_wcssize` returns the bytes a formatted string needs and "MUST be kept in sync with pg_wcsformat"; `src/fe_utils/print.c:750-758` measures every cell before formatting.
  - Areas: B, C, E.
- **Check:** Output-building functions either take a NULL buffer for a dry run, have a distinct measuring function kept in sync, or have a sizing loop before the allocation. A violation is realloc-in-loop growth where the size is a pure function of the input.
- **Applies when:** Output size is a pure function of the input.
- **Don't apply when:** The input is a stream that cannot be read twice.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-CTL-006: Dispatch psql backslash commands from one `if/else if` chain of `strcmp` tests with each command's aliases in the same test; give every handler the same signature and `backslashResult` return, and do post-processing common to all commands once, after the chain.

- **Rationale:** One table-like chain shows every command and alias at a glance. A uniform handler shape (`scan_state`, `active_branch`, optional `cmd`, optional buffers) makes the inactive-branch contract easy to audit, and cross-cutting behaviour lives in one place.
- **Evidence:**
  - `src/bin/psql/command.c:340-483`: the dispatch chain, with aliases like `strcmp(cmd, "c") == 0 || strcmp(cmd, "connect") == 0` and a final `status = PSQL_CMD_UNKNOWN`.
  - `src/bin/psql/command.c:485-491`: "For convenience we implement that here, not in the individual command subroutines", applying `copy_previous_query` for every `PSQL_CMD_SEND`.
  - `src/bin/psql/command.c:262-268`: `PSQL_CMD_UNKNOWN` becomes the single "invalid command" message in `HandleSlashCmds`.
  - `src/bin/psql/command.c:62-160`: every handler returns `backslashResult` and takes `(PsqlScanState scan_state, bool active_branch, ...)`.
  - Areas: D only.
- **Check:** Each new command has exactly one dispatch entry and one handler with the standard signature, and does not repeat logic `exec_command` already applies. A violation is a handler that reports "invalid command" itself or calls `copy_previous_query` itself.
- **Applies when:** An interpreter with tens of commands and shared pre- and post-processing.
- **Don't apply when:** Commands number in the hundreds and need table-driven lookup for speed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-CTL-007: In an inactive `\if` branch, parse and consume exactly the same input as in the active branch, but perform no side effects: no command action, no variable substitution, no backtick execution, no query.

- **Rationale:** The lexer must stay in step with the input whichever branch is taken, or `\endif` would be found in the wrong place; side effects in a skipped branch (shell commands, connections) would break the meaning of `\if`. Each layer therefore checks `conditional_active` itself.
- **Evidence:**
  - `src/bin/psql/command.c:327-331`: "Each individual backslash command subroutine is responsible for doing nothing after discarding appropriate arguments, if !active_branch".
  - `src/bin/psql/command.c:3762-3766`, `:3779-3782`: `ignore_slash_filepipe`/`ignore_slash_whole_line` "*MUST* be used ... Otherwise we might consume a different amount of option text in active and inactive cases".
  - `src/bin/psql/command.c:272-287`: while discarding extra arguments, a temporary `IFSTATE_IGNORED` entry is pushed "to suppress evaluation of backticks".
  - `src/bin/psql/common.c:197-199`: variable substitution returns NULL in an inactive branch; `src/bin/psql/psqlscanslash.l:361-366` a backtick is not evaluated.
  - `src/bin/psql/mainloop.c:436-468`: queries are sent only `if (conditional_active(cond_stack))`.
  - Search: 54 uses of `ignore_slash_*` and 63 `active_branch` tests in `command.c`.
  - Areas: D only.
- **Check:** Every backslash handler's inactive path consumes its arguments with the `ignore_slash_*` variant matching the option type of its active path. A violation is a handler that returns early without consuming arguments, or that evaluates anything while inactive.
- **Applies when:** A scripting language with conditional blocks parsed by a streaming lexer.
- **Don't apply when:** The whole script is parsed into a tree before execution; skipping then happens at tree level.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-CTL-008: Write each list-style describe command in one fixed sequence: init buffer, `addQueryComment`, build the SELECT, `validateSQLNamePattern`, `ORDER BY`, `PSQLexec`, `termPQExpBuffer`, set title and translation, `printQuery`, `PQclear`.

- **Rationale:** Dozens of commands written to one template are easy to review side by side, and the template already encodes the cleanup order and the false-on-failure convention.
- **Evidence:**
  - `src/bin/psql/describe.c:78-142`: `describeAggregates` follows the sequence step for step; `describeAccessMethods` (`:149`) and `describeTablespaces` (`:224`) do the same.
  - Search in `describe.c`: 80 `addQueryComment`, 59 `validateSQLNamePattern`, 78 `PSQLexec`, 44 `printQuery(res, &myopt, pset.queryFout, false, pset.logfile)`.
  - `src/bin/psql/describe.c:1578-1584`: `describeOneTableDetails` states why it departs from the template ("cannot be done in a single query").
  - Areas: E only.
- **Check:** A new describe function that builds output another way (printing rows itself, skipping the pattern helper, not clearing the result) carries a stated reason, as `describeOneTableDetails` does.
- **Applies when:** A family of commands shares the query-then-print shape.
- **Don't apply when:** The output cannot come from one query (detail views assembled from several).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-CTL-009: Give a C test driver one function per named test, dispatch from `main` by name, and provide a `tests` mode that lists the names the TAP script runs.

- **Rationale:** One binary and one server serve many independent scenarios; the list mode makes the C file the single source of the test inventory.
- **Evidence:**
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:2162-2179`: `print_test_list`.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:2223-2227`, `:2271-2303`: the list mode and the `strcmp` dispatch, rejecting unknown names.
  - `src/test/modules/libpq_pipeline/t/001_libpq_pipeline.pl:30-32`: the TAP script runs `libpq_pipeline tests` and iterates the output.
  - `src/test/modules/libpq_pipeline/README:22-27`: a test missing from `print_test_list()` is not run by the TAP test.
  - Areas: G only (one driver).
- **Check:** Each test function is reachable by name and printed by the list mode.
- **Applies when:** Many scenarios need the same compiled harness.
- **Don't apply when:** There is one scenario.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## STA: State and reentrancy

### PGCLIENT-STA-001: Keep all libpq session state in the connection object (or objects it owns); allow file-scope mutable state only for application hooks, once-only objects created under a mutex, and legacy connection-less APIs whose comment says so.

- **Rationale:** libpq is used by many threads with many connections at once (`PQisthreadsafe` returns true). Per-connection state makes each connection independent with no locking; the few globals are either set by the application, created once under a lock, or serve old APIs that have no connection to hold the state.
- **Evidence:**
  - Search of the 17 in-scope libpq `.c` files for single-line file-scope variable definitions: the only mutable ones are the two legacy escape statics in `fe-exec.c`, the hooks `PQauthDataHook`, `PQsslKeyPassHook` and `pg_g_threadlock`, `ssl_config_mutex` and the `pgconn_bio_method_ptr` it protects, plus two constant byte arrays (`alpn_protos`, `ssl_nomem`) not declared `const`.
  - `src/interfaces/libpq/fe-connect.c:515-516`: `/* global variable because fe-auth.c needs to access it */ pgthreadlock_t pg_g_threadlock`; `:8320-8335` `default_threadlock` uses a static `pthread_mutex_t`.
  - `src/interfaces/libpq/fe-misc.c:1457-1487`: `libpq_binddomain` binds the message catalog once per process with a static mutex and a double-checked flag.
  - `src/interfaces/libpq/fe-secure-openssl.c:87`, `:1766-1767`, `:1869-1906`: `ssl_config_mutex` protects the one lazily built `BIO_METHOD`; `:796-803` a separate `SSL_CTX` per connection rather than a shared one.
  - `src/interfaces/libpq/fe-secure-gssapi.c:63-77`: "We need these state variables per-connection"; all buffers live in `conn->gss_*`. `src/interfaces/libpq/fe-auth-scram.c:52-81`: exchange state lives in an allocated struct reached through `conn->sasl_state`.
  - `src/interfaces/libpq/fe-exec.c:56-61`: static encoding and `std_strings` "needed by PQescapeString and PQescapeBytea"; `:1138-1156` kept in step "at least in single-connection-using programs"; `:3798-3802` `PQoidStatus` returns a static buffer.
  - `src/interfaces/libpq/fe-connect.c:2200-2202`: `PQconndefaults` returns a fresh array because the old static one was "not thread-safe"; `src/interfaces/libpq/libpq-fe.h:408-409` `PQrequestCancel` is "deprecated ... not thread-safe".
  - `src/interfaces/libpq/fe-exec.c:4027-4031`: `PQisthreadsafe` returns true.
  - Areas: A, B, C.
- **Check:** List the file-scope and function-static non-const variables. Each should be an application hook, a constant table, an object created under a lock, or legacy state with a comment naming the connection-less API it serves. A static that holds per-session data is a violation.
- **Applies when:** Library code that may serve several sessions and threads.
- **Don't apply when:** Single-threaded programs with one session (see PGCLIENT-STA-008 for psql).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-STA-002: Document process-global or static state where it is defined: say it is non-reentrant or not thread-safe, what goes wrong, and how to avoid it; where a callback API offers no context pointer, pass state through such documented file statics and reset them at the start of each top-level call.

- **Rationale:** Frontend utilities and old APIs use static buffers and globals for convenience, and readline completion callbacks take only `(text, state)`, so statics are the only channel. The comment warns later users of the hazard, and resetting per call stops stale state from one call leaking into the next.
- **Evidence:**
  - `src/fe_utils/string_utils.c:37-39`: "Non-reentrant and non-thread-safe but reduces memory leakage"; `:63-66` "This is not safe against multiple connections having different encodings"; `:97-98` the returned string "must be used before calling fmtIdEnc again".
  - `src/include/common/pg_prng.h:25-28`: the global state vector is for "Callers not needing local PRNG series"; others pass their own `pg_prng_state`.
  - `src/fe_utils/cancel.c:52-58`: `CancelRequested` "There is no provision in this module for resetting it".
  - `src/interfaces/libpq/fe-exec.c:1138-1143`: the static encoding copies make escaping behave "somewhat sanely (at least in single-connection-using programs)"; `src/interfaces/libpq/libpq-fe.h:408` marks `PQrequestCancel` "not thread-safe".
  - `src/bin/psql/tab-complete.in.c:88-93`: "we have to use this global variable ... Ick."; `:220-234` communication variables, "Ugly but there is no better way"; `:1972-1978` cleared on entry to `psql_completion`; `:2132-2139` freed and reset on exit; `:5778-5786` a generator keeps its cursor in function statics reset when `state == 0`.
  - Areas: B, E, F (with A's header note).
- **Check:** Every `static` buffer returned to callers and every mutable file-scope global has a comment about reentrancy or lifetime; statics used to smuggle arguments into a callback are reset before use and released after. A violation is a function returning a static buffer with no warning, or a callback static that persists across top-level calls without reset.
- **Applies when:** Code with global or static mutable state, or C callbacks without user-data pointers.
- **Don't apply when:** Pure functions and context-passing APIs, or code that must be thread-safe (use a context object instead).
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-STA-003: Drive libpq query processing as an explicit state machine on the connection, and have every entry point check the state and refuse with an error when the call is not valid in it.

- **Rationale:** Non-blocking and pipelined use means calls arrive in any order; explicit states make illegal sequences a reported error rather than corruption.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:213-227`: `PGAsyncStatusType` "defines the state of the query-execution state machine".
  - `src/interfaces/libpq/fe-exec.c:1703-1716`: "no connection to the server", "another command is already in progress".
  - `src/interfaces/libpq/fe-exec.c:1459-1464`, `:2376-2379`, `:3032-3036`: "not allowed in pipeline mode".
  - `src/interfaces/libpq/fe-exec.c:2716-2721`, `src/interfaces/libpq/fe-protocol3.c:2089-2095`: "no COPY in progress".
  - `src/interfaces/libpq/fe-protocol3.c:137-167`: which messages are processed in which state.
  - Areas: B only.
- **Check:** Every public function that changes connection state begins with a state test that appends an error and returns failure.
- **Applies when:** An object supports asynchronous or multi-step protocols.
- **Don't apply when:** Operations are strictly synchronous and self-contained.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-STA-004: Let signal-handler code touch only `volatile sig_atomic_t` flags, a `volatile` pointer that the main code clears before freeing its target, strings translated in advance and `write()`, and mark every function meant to be callable from a handler with a CAUTION comment.

- **Rationale:** Applications cancel queries from SIGINT handlers, where `malloc`, `stdio`, `gettext` and `strerror` can deadlock or corrupt the heap. Preparing everything ahead and clearing the pointer first means the handler never allocates and never sees freed memory; the CAUTION comment protects the function from later edits.
- **Evidence:**
  - `src/interfaces/libpq/fe-cancel.c:539-545`: "CAUTION: we want this routine to be safely callable from a signal handler ... We avoid sprintf here for that reason"; `:712-716` errno is printed in decimal by hand because "We can't invoke strerror here, since it's not signal-safe"; `:511-512` `optional_setsockopt` "CAUTION: This needs to be signal safe, since it's used by PQcancel".
  - `src/interfaces/libpq/fe-cancel.c:358-366`, `:400-410`: `PQgetCancel` copies everything the cancel needs into a separate object ahead of time, outside the handler.
  - `src/fe_utils/cancel.c:43`: `static PGcancel *volatile cancelConn`; `:59` `volatile sig_atomic_t CancelRequested`; `:45-50` "Predetermined localized error strings --- needed to avoid trying to call gettext() from a signal handler", filled at `:186-187`.
  - `src/fe_utils/cancel.c:85-89`: "be sure handle_sigint doesn't use pointer while freeing"; `:26-37` `write_stderr` uses `write()` and "must be safe in a signal handler"; `:153-174` the handler does only these things and calls `PQcancel`.
  - `src/bin/psql/common.c:311-325`: psql's callback, run from that handler, sets `cancel_pressed` or, only when input-blocking code enabled it, `siglongjmp`s (see PGCLIENT-STA-005).
  - Areas: A, D, F.
- **Check:** Signal handlers and functions documented as signal-safe, and everything they call, contain no allocation, locking, `printf`-family calls, `_()` or `strerror`; pointers the handler reads are `volatile` and cleared before being freed. A violation is `fprintf` or `_()` in a handler.
- **Applies when:** Any POSIX signal handler, or library code an application may call from one.
- **Don't apply when:** Handlers that only set a flag, or normal code paths.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-STA-005: Handle SIGINT in psql in tiers: bracket server waits with `SetCancelConn`/`ResetCancelConn`; poll `cancel_pressed` in long client-side loops (per printed row, per described object); and `siglongjmp` only while blocked on input, with `sigint_interrupt_enabled` set immediately before the blocking read and cleared immediately after.

- **Rationale:** A signal handler can safely do very little. Sending a cancel is async-safe in libpq and setting a flag is always safe; jumping out is safe only from `readline`/`fgets`, which tolerate interruption. Narrow brackets keep a longjmp from ever unwinding through libpq or allocator state, and a per-row check bounds the delay on large output at negligible cost.
- **Evidence:**
  - `src/bin/psql/common.c:291-306`: the design comment "Code to support query cancellation"; `:311-325` the callback longjmps only `if (sigint_interrupt_enabled)` and otherwise sets `cancel_pressed`.
  - `src/bin/psql/input.c:88-94`, `:201-208`: the enable/disable bracket around `readline` and `fgets`; `:64`, `:180` "Caller *must* have set up sigint_interrupt_jmp".
  - `src/bin/psql/copy.c:565-570`, `:607-612`: the same bracket around `fread`/`fgets` in COPY IN.
  - `src/bin/psql/common.c:689-693`, `src/bin/psql/large_obj.c:150-152`: `SetCancelConn`/`ResetCancelConn` around server calls.
  - `src/bin/psql/mainloop.c:37-52`, `:102-107`, `:644-651`: `volatile` locals, the `sigsetjmp` target re-armed "each time through the loop", and disabling on exit so the handler never uses a stale jmpbuf; `src/bin/psql/command.c:5921-5922` `do_watch` is split out to avoid plastering `volatile` onto `exec_command`'s variables.
  - `src/bin/psql/variables.c:268`, `src/bin/psql/command.c:4409-4410`: `cancel_pressed` polled in loops.
  - `src/fe_utils/print.c:41-48`: "print.c's general strategy for when to check cancel_pressed is to do so at completion of each row"; `:445-446`, `:3659-3660` printers return early; `:1007-1008` per row in `print_aligned_text` (31 `if (cancel_pressed)` tests in the file, search); `:3190-3191` `ClosePager` reports "Interrupted".
  - `src/bin/psql/describe.c:1567-1571`: `describeTableDetails` stops between tables.
  - Areas: D and E.
- **Check:** Any new blocking read of user input is bracketed exactly as above after a live `sigsetjmp`; any new long loop or printer polls `cancel_pressed` at least once per record; any new server round-trip sets the cancel connection. A violation is setting `sigint_interrupt_enabled` around code that allocates or calls libpq.
- **Applies when:** A single-threaded C program needs to abort blocking input and long output on Ctrl-C.
- **Don't apply when:** The runtime offers safe cancellation primitives (cancel tokens, async I/O), or the work is short or must complete atomically.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-STA-006: Reset all per-attempt connection state in one place before each new attempt, so nothing learned from one server leaks into the connection to the next.

- **Rationale:** With multiple hosts and encryption retries, stale server parameters or authentication flags from a failed attempt could change behaviour on the next server.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:644-650`: `pqDropServerData` "This is essential to do between connection attempts to different servers, else we may incorrectly hold over some data from the old server".
  - `src/interfaces/libpq/fe-connect.c:3157-3173`: "(Re) initialize our connection control variables for a set of connection attempts to a single server address".
  - `src/interfaces/libpq/fe-connect.c:3175-3194`: a new connection drops the socket, server data and any pending result, and resets the state machine.
  - `src/interfaces/libpq/fe-connect.c:707-721`: the one documented exception, cancel connections keep their cancel key across `PQcancelReset`.
  - Areas: A only.
- **Check:** Every field set from server responses is cleared in the drop-server-data function; a new field not cleared there is a violation.
- **Applies when:** Clients that retry across servers or reconnect.
- **Don't apply when:** One-shot connections.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-STA-007: Suppress SIGPIPE in libpq per call and per thread, using `MSG_NOSIGNAL` where available and otherwise blocking it with `pthread_sigmask` around the write and consuming any SIGPIPE it generated, never by changing the process's signal disposition.

- **Rationale:** A library must not change signal handling for the whole process, but a write to a closed socket must not kill the host either. The masking is kept to the write, and it preserves a SIGPIPE that was already pending.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure.c:48-89`: `DISABLE_SIGPIPE`/`REMEMBER_EPIPE`/`RESTORE_SIGPIPE` around the send.
  - `src/interfaces/libpq/fe-secure.c:360-387`: try `MSG_NOSIGNAL` first, and on `EINVAL` clear `sigpipe_flag` and retry without it.
  - `src/interfaces/libpq/fe-secure.c:523-556`: `pq_block_sigpipe` blocks SIGPIPE "for this thread" and notes whether one was already pending; `:578-603` `pq_reset_sigpipe` discards only a SIGPIPE it caused, with the queueing assumption stated at `:562-566` and errno preserved at `:580`, `:602`.
  - `src/interfaces/libpq/fe-secure-openssl.c:1757-1760`: the private BIO exists so OpenSSL writes also go through this path.
  - Search: no `signal(SIGPIPE`, `sigaction(SIGPIPE` or `pqsignal(SIGPIPE` anywhere in `src/interfaces/libpq/`.
  - Areas: C only.
- **Check:** Grep for `signal(SIGPIPE` or `sigaction(SIGPIPE` in library code; any hit is a violation. Socket writes go through the masked path.
- **Applies when:** A POSIX library writes to sockets inside an application it does not control.
- **Don't apply when:** In the main program, where setting SIGPIPE to ignored once is simpler.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### PGCLIENT-STA-008: Keep psql's session state in one global settings struct (`pset`); hold per-query modifiers there as "one-shot" fields cleared in a single cleanup block after every query attempt; and make the reentrant main loop save the global fields it changes on entry and restore them on exit.

- **Rationale:** psql is a single-threaded, single-session program, so one commented struct makes all session state findable as `pset.<field>` without threading a context argument everywhere. A modifier set by one command (`\g file`, `\gset`, `\gx`, `\bind`) is consumed by the next query across the main loop, so one reset point reached even on failure keeps it from leaking into later queries. `\i` runs `MainLoop` recursively over the same globals, so each level must give its caller back exactly what it found.
- **Evidence:**
  - `src/bin/psql/settings.h:101-189`: `typedef struct _psqlSettings { ... } PsqlSettings; extern PsqlSettings pset;`, with a comment on each field; `src/bin/psql/startup.c:30-33` "Global psql options", `PsqlSettings pset;`.
  - `src/bin/psql/settings.h:114-133`: fields commented "one-shot file output argument for \g", "one-shot prefix argument for \gset", "one-shot request to execute query result", "one-shot request to send query with normal or extended query protocol", "one-shot request to crosstab result".
  - `src/bin/psql/common.c:1307-1350`: "perform cleanup that should occur after any attempted query": `sendquery_cleanup` frees `gfname`, restores `gsavepopt`, calls `clean_extended_state`, frees `gset_prefix`, and clears `gdesc_flag`, `gexec_flag`, `crosstab_flag` and `ctv_args`.
  - `src/bin/psql/command.c:1781-1787`: `\gx` saves print settings once before forcing expanded mode; `:2016` `/* gset_prefix is freed later */`.
  - `src/bin/psql/mainloop.c:29-30`: "This loop is re-entrant. May be called by \i command"; `:57-67` and `:660-662` save and restore `cur_cmd_source`, `cur_cmd_interactive` and `lineno`.
  - `src/bin/psql/command.c:4979-4991`: `process_file` saves and restores `pset.inputfile` and the logging configuration around `MainLoop`.
  - `src/include/fe_utils/psqlscan_int.h:72-77`: lexer state is kept per instance "for nested include files. The lexer itself is not recursive, but it must be re-entrant".
  - Exceptions: the signal globals in `src/bin/psql/common.c:307-309` and `restricted`/`restrict_key` in `src/bin/psql/command.c:199-200` live outside `pset`.
  - Areas: D only.
- **Check:** Look for file-level mutable globals outside `pset`; each should be private scratch state with a comment. Each new per-query modifier has a field documented as one-shot and a reset line in the central cleanup. For any function that can recurse through user input, each global field it writes is restored on every exit path. Violations: a modifier reset only on the success path or inside the handler that sets it; a nested include leaving the wrong file name in later messages.
- **Applies when:** A single-instance interactive interpreter where a command changes how the next statement runs, or which supports includes over global state.
- **Don't apply when:** Library code, or anything that may host several sessions or threads; use a context object, as libpq's `PGconn` does.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-STA-009: Let a psql variable's internal C mirror be written only by that variable's assign hook, give every special variable a hook (a no-op if need be), and use a substitute hook to normalise values and the assign hook to validate.

- **Rationale:** `\set`, `-v`, `\unset` and `\gset` all go through `SetVariable`, so the hook is the only place where the string and the C value can drift apart. A hook also keeps the variable listed when unset, which tab completion and `\gset`'s protection rely on. Separating normalisation from validation lets one substitute hook serve every boolean.
- **Evidence:**
  - `src/bin/psql/settings.h:160-164`: "The remaining fields are set by assign hooks ... They should not be set directly except by those hook functions".
  - `src/bin/psql/startup.c:860-863`: "By policy, every special variable that controls any psql behavior should have one or both hooks, even if they're just no-ops"; `:928-936` the `histfile_hook` placeholder.
  - `src/bin/psql/variables.h:16-30`, `:33-54`: the assign hook "can prevent invalid values"; the substitute hook "generally should not complain about erroneous values; that's a job for the assign hook".
  - `src/bin/psql/variables.c:319-346`: `SetVariable` runs the substitute hook, then the assign hook, and keeps the old value if the assign hook refuses.
  - `src/bin/psql/common.c:833-838`: `\gset` refuses to write into "specially treated" (hooked) variables.
  - Areas: D only.
- **Check:** Grep for direct assignments to hook-owned `pset` fields outside their hooks; startup defaults set before the hooks are installed are the accepted exception. A violation is a new mode flag set directly from a command handler.
- **Applies when:** User-visible string settings mirror typed internal state.
- **Don't apply when:** Settings are only ever read as strings.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-STA-010: Isolate each TAP script: give it its own freshly initialised cluster and objects, never depend on another script having run, and shield it from the developer's environment and locale.

- **Rationale:** Scripts run in parallel and in any subset, so self-contained setup makes each reproducible alone. `~/.psqlrc`, `~/.postgresql/` certificates, a personal service file or a stray `PG*` variable would otherwise change outcomes from machine to machine, and translated messages, locale formats and parallel plans would break message regexes and traces.
- **Evidence:**
  - Search: 22 of the 28 TAP scripts in the area's test directories create their own cluster with `Cluster->new`; the six that do not are pure client tests (`src/interfaces/libpq/t/001_uri.pl`, `002_api.pl`, and the four `test_json_parser` scripts).
  - `src/bin/psql/t/001_basic.pl:65-73`: new cluster, own settings, start, initialised with `--locale=C --encoding=UTF8` (`:66`); `src/test/authentication/t/002_saslprep.pl:64` the same.
  - `src/interfaces/libpq/t/003_load_balance_host_list.pl:13-15`: three clusters of its own.
  - `src/test/authentication/t/001_password.pl:66-73`; `:95-97` a database made just for one group of checks "to avoid test fragility".
  - `src/test/ssl/t/001_ssltests.pl:54-58`: `sslkey=invalid sslcert=invalid sslrootcert=invalid sslcrl=invalid sslcrldir=invalid` in every connection string, "protected against any defaults the environment may have in ~/.postgresql/"; `src/test/ssl/t/SSL/Server.pm:50-56` states why.
  - `src/interfaces/libpq/t/006_service.pl:56-61`: `PGSYSCONFDIR` to a temp dir and `PGSERVICEFILE` to an empty file "so as this test never tries to look at a home directory"; `:16-21` an unstarted dummy node so environment-derived connection defaults cannot succeed by accident.
  - `src/bin/psql/t/001_basic.pl:224`, `src/bin/psql/t/020_cancel.pl:27`: `--no-psqlrc`; `src/interfaces/libpq/t/001_uri.pl:258` `local %ENV = %ENV;` around per-case overrides.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:2244-2251`: `SET lc_messages TO "C"`, `SET debug_parallel_query = off`; `src/interfaces/libpq/t/005_negotiate_encryption.pl:113` `lc_messages = 'C'`.
  - Areas: G only.
- **Check:** A script creates the roles, databases and tables it uses and reads no state left by another script; each client invocation disables user startup files or names every file it could read; environment changes are scoped with `local` or reset; tests that match server text set the message locale or initialise the cluster with a C locale.
- **Applies when:** A suite is made of separate scripts and the software under test reads per-user configuration.
- **Don't apply when:** Setup cost forces a shared fixture (then document the dependency), or user configuration or localisation is itself the test subject (then supply a test copy, as `006_service.pl` does).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## LIM: Limits and input validation

### PGCLIENT-LIM-001: Bound every length or count received from the peer by a fixed protocol maximum before allocating or reading by it, with tighter limits before the server is authenticated, and believe large lengths only for message types that can legitimately be large.

- **Rationale:** an unauthenticated, broken or hostile peer, or a man in the middle, must not make the client allocate unbounded memory or read past a message; a nonsense length also shows early that the peer is not a PostgreSQL server. Where the limit is shared with the server it is part of the protocol and cannot be raised on one side.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:4020-4033`: before authentication only an authentication request, NegotiateProtocolVersion or an error is accepted ("Anything else probably means it's not Postgres on the other end at all"); `:4042-4066` those messages must be 8..2000 bytes; `:4068-4089` errors are capped at `MAX_ERRLEN` 30000, "We may not have authenticated the server yet, so don't let the buffer grow forever".
  - `src/interfaces/libpq/pqexpbuffer.c:180-189`: `enlargePQExpBuffer` refuses "ridiculous "needed" values, which can occur if we're fed bogus data".
  - `src/interfaces/libpq/fe-protocol3.c:92-106`: length < 4, or > 30000 for types outside `VALID_LONG_MESSAGE_TYPE` (`:38-46`), is a loss of sync; `:2257-2266` the same in the function-call loop; `:1601-1620` cancel key length 4..256; `:796-800` field count must match the row description; `:1487-1491` negative parameter count; `:2313-2322` "server returned too much data".
  - `src/interfaces/libpq/fe-secure-gssapi.c:45-53`: `PQ_GSS_MAX_PACKET_SIZE` "is effectively part of the protocol spec and can't ever be changed", checked at `:352-359`; `:607-613` auth packets against `PQ_GSS_AUTH_BUFFER_SIZE`; `:213-220`, `:731-738` outgoing packets checked too.
  - `src/interfaces/libpq/fe-auth.c:1446-1451`: a server-supplied `password_encryption` longer than `MAX_ALGORITHM_NAME_LEN` is refused before `strcpy`.
  - Areas reached: A (fe-connect.c, pqexpbuffer.c), B (fe-protocol3.c), C (fe-secure-gssapi.c, fe-auth.c).
- **Check:** for each length or count read off the wire, find the comparison against a fixed maximum that comes before its use in `malloc`, `memcpy` or a read size. A violation is a peer length used directly, or one limit applied to every message type.
- **Applies when:** parsing length-prefixed data from a network peer.
- **Don't apply when:** lengths come from trusted local sources that are already bounded.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-002: Overflow-check every computed size (`pg_add_size_overflow`, or an explicit `SIZE_MAX`/`INT_MAX`/`MaxAllocSize` test before adding, multiplying or doubling), keep buffer sizes within `INT_MAX`, and reject a `size_t` that must travel as a 32-bit field rather than truncate it.

- **Rationale:** sizes derived from caller strings, result dimensions or server data can wrap `size_t` or `int` into a small allocation and a buffer overrun. libpq uses `int` sizes and offsets throughout the protocol code, and overflow-safe growth is the guarantee that makes that safe.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:570-575`: "We rely on a maximum inBufSize/outBufSize of INT_MAX ... Changing the type would require ... a careful audit".
  - `src/interfaces/libpq/fe-misc.c:303-308`: "tests for newsize > 0 are to catch integer overflow", repeated at `:397-402`; `src/interfaces/libpq/pqexpbuffer.c:185-189`, `:209-213` guard before adding, then clamp to `INT_MAX`; `:332-339` "Choke if the required space would exceed INT_MAX".
  - `src/interfaces/libpq/fe-exec.c:4322-4335`: escape result size through `pg_add_size_overflow`; `:609-611` arena request against `SIZE_MAX`; `:1022-1041` tuple array capped at `INT_MAX` and checked against `SIZE_MAX / sizeof(...)`; `src/interfaces/libpq/fe-print.c:472-490` border size; `src/interfaces/libpq/fe-protocol3.c:2479-2484`, `:2519` startup packet size, `:2433` rejected above `INT_MAX`.
  - `src/interfaces/libpq/fe-lobj.c:149-162`, `:254-264`, `:305-315`: a `size_t` length over `INT_MAX` is an error ("argument of lo_read exceeds integer range"), because the server function takes int32.
  - `src/common/saslprep.c:1072-1073`: `input_size >= MaxAllocSize / sizeof(char32_t)` checked before the multiplied allocation.
  - `src/fe_utils/print.c:3221-3229`: cell count computed in `uint64` and checked against `SIZE_MAX / sizeof(*content->cells)` before allocating.
  - Areas reached: A (libpq-int.h, fe-misc.c, pqexpbuffer.c), B (fe-exec.c, fe-print.c, fe-protocol3.c, fe-lobj.c), C (saslprep.c), E (print.c).
- **Check:** every `malloc(a + b)`, `malloc(n * size)` or doubling loop with a variable term is preceded or followed by an overflow test; narrowing conversions of public size arguments are preceded by a range test that errors.
- **Applies when:** sizes come from external input or grow without a fixed bound.
- **Don't apply when:** the language has checked or arbitrary-precision arithmetic.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-LIM-003: Parse numbers and peer text strictly: reject empty input, trailing garbage, out-of-range values, embedded NULs and length mismatches, through one strict helper per input kind whose error names the option; check enumerated values against an explicit list with a shared message.

- **Rationale:** `atoi` silently turns "10s" or "99999999999" into something; lax parsing of certificate names has caused real vulnerabilities (the code cites CVE-2009-4034). Strict parsing makes bad settings visible, means the code checks exactly the bytes the peer sent, and one message template serves every option and is translated once.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:8238-8276`: `pqParseIntParam` fails on `value == end || errno != 0 || numval != (int) numval` and on trailing non-space, "invalid integer value \"%s\" for connection option \"%s\""; used at `:2812-2813` (`connect_timeout`), `:3055-3062` (`port`, then a 1..65535 range check) and `src/interfaces/libpq/fe-cancel.c:416-419`. Search: the only other `strtol` calls in areas A and C check end pointer, errno and range themselves (`fe-connect.c:5600-5601` LDAP port, `fe-auth-scram.c:676-677` iteration count); no `atoi` (0 hits).
  - `src/interfaces/libpq/fe-connect.c:1742-1752` `channel_binding`, `:1781-1794` `sslmode`, `:2081-2094` `load_balance_hosts`, and `pqParseProtocolVersion` (`:8283-8307`) accept only listed values; the `"invalid %s value: \"%s\""` template appears 9 times in the file.
  - `src/interfaces/libpq/fe-secure-common.c:103-125`: copy the certificate name into a terminated buffer, then reject `namelen != strlen(name)` "to prevent attacks like CVE-2009-4034"; `src/interfaces/libpq/fe-auth.c:733-734` "ensure the buffer is NULL-terminated".
  - `src/interfaces/libpq/fe-auth-scram.c:220-236`: empty messages and `inputlen != strlen(input)` rejected; `:676-681` `strtol` with an `*endptr` check and `iterations < 1`.
  - `src/common/base64.c:131-133`: whitespace rejected; `:135-151` misplaced `=`; `:198-205` truncated input.
  - `src/bin/psql/variables.c:158-182`: `ParseVariableNum` requires `errno == 0 && *end == '\0' && end != value && numval == (int) numval`, else "invalid value \"%s\" for \"%s\": integer expected"; `ParseVariableBool` (`:109-145`) rejects anything else with "Boolean expected".
  - `src/fe_utils/option_utils.c:50-80`: `option_parse_int` rejects trailing garbage ("invalid value \"%s\" for option %s") and out-of-range values ("%s must be in range %d..%d").
  - Exception: trailing data after a SCRAM server message is reported but not rejected (`fe-auth-scram.c:683-684`, `:732-733` append "garbage at end" and continue).
  - Areas reached: A (fe-connect.c, fe-cancel.c), C (fe-secure-common.c, fe-auth.c, fe-auth-scram.c, base64.c), D (variables.c), F (option_utils.c).
- **Check:** no `atoi`, and no `strtol` without end-pointer, errno and range checks, on option or peer values; every enumerated option has an accept list and an error naming the option and value; parsers of peer data check terminators, length/strlen agreement and full consumption.
- **Applies when:** integer or enumerated settings from users or files, and any field from the network or a certificate.
- **Don't apply when:** the input is already validated by a trusted layer, and the code says so.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-004: Walk client-encoded text by character in its encoding, never assuming that non-first bytes of a multibyte character cannot look like ASCII; in escapers, verify each non-ASCII character and replace an invalid lead byte with a sequence the server is guaranteed to reject.

- **Rationale:** client encodings such as SJIS and BIG5 put ASCII-range bytes inside multibyte characters, so stepping one byte at a time can mistake half a character for a quote, a slash or a semicolon. An invalid multibyte sequence "could e.g. be used to 'skip' over quote characters"; emitting a known-invalid pair keeps the output safe even when the caller cannot or does not check the error.
- **Evidence:**
  - `src/bin/psql/common.c:2352-2361`: "we do NOT assume that the second and subsequent bytes of a multibyte character couldn't look like ASCII characters; so it is critical to advance by mblen, not 1"; `:2422-2423` `wordlen += PQmblenBounded(...)`.
  - `src/bin/psql/psqlscanslash.l:807`: `cp += PQmblenBounded(cp, encoding)`; `src/bin/psql/prompt.c:417-419` `PQmblen` with a bounds check.
  - `src/include/fe_utils/psqlscan_int.h:9-22` and `src/fe_utils/psqlscan.l:1613-1630`: in unsafe encodings non-first bytes are replaced by 0xFF before flex sees them, and `psqlscan_emit` restores them.
  - `src/interfaces/libpq/fe-exec.c:4141-4186`: `PQescapeStringInternal` verifies each character, reports "invalid multibyte character" if it can, and writes `pg_encoding_set_invalid`; `:4286-4313` `PQescapeInternal` verifies and returns NULL.
  - `src/fe_utils/string_utils.c:185-207` (`fmtIdEnc`) and `:389-411` (`appendStringLiteral`): the same verification and replacement.
  - `src/common/wchar.c:21-37`: the chosen invalid byte pair and why; `:1847-1856` `pg_encoding_set_invalid` fills two bytes so that `mblen == 2 && verifymbstr == 0`.
  - Tested by `src/test/modules/test_escape/test_escape.c:472-475` (quote smuggling after truncated characters) and `:772-796` (invalid input must be reported).
  - Areas reached: B (fe-exec.c), D (common.c, psqlscanslash.l, prompt.c, psqlscan.l), F (string_utils.c, wchar.c), G (test_escape.c).
- **Check:** byte loops over SQL text, identifiers or file names that test for ASCII delimiters advance by the encoding-aware length; escaping loops call a per-character verifier on high-bit bytes and never copy an unverified multibyte sequence into quoted output. A violation is `p++` in such a loop, or escaping that scans only for `'` and `\` byte by byte.
- **Applies when:** text may be in a non-ASCII-safe multibyte encoding, or quoted text goes to a consumer that interprets multibyte encodings.
- **Don't apply when:** the text is guaranteed UTF-8 or ASCII (UTF-8 continuation bytes are always >= 0x80), or values are sent out of band as bind parameters.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-005: Never splice user values into SQL, shell or connection-string text directly: use one quoting function per destination syntax, layer them when one syntax is nested in another, use connection-aware escapers, route name patterns through `processSQLNamePattern`, and refuse values that cannot be quoted safely.

- **Rationale:** each syntax has different metacharacters, and reusing one quoter for another context is the classic injection bug. libpq's escapers know the connection's encoding and `standard_conforming_strings`; a shell argument containing a newline cannot be quoted safely everywhere and is rejected.
- **Evidence:**
  - `src/include/fe_utils/psqlscan.h:55-61`: `PQUOTE_PLAIN`, `PQUOTE_SQL_LITERAL`, `PQUOTE_SQL_IDENT`, `PQUOTE_SHELL_ARG`; `src/fe_utils/psqlscan.l:766-771` and `src/bin/psql/psqlscanslash.l:396-399` map each `:'var'`/`:"var"` syntax to its kind; `src/fe_utils/psqlscan.l:738` "Recursive expansion --- don't go there".
  - `src/bin/psql/common.c:211-268`: `PQescapeLiteral`/`PQescapeIdentifier` require a connection ("cannot escape without active connection"); `appendShellStringNoError` failing gives "shell command argument contains a newline or carriage return"; `:1425-1433` `\gdesc` column names through `PQescapeLiteral`, failure aborts; `src/bin/psql/large_obj.c:206-209` the comment text through `PQescapeStringConn`.
  - `src/bin/psql/describe.c:6518-6562`: `validateSQLNamePattern` wraps `processSQLNamePattern` and rejects too many dotted parts (56 call sites; one direct call at `:4885`); `:1824-1826` `fmtId(schemaname)`, `fmtId(relationname)`; `src/bin/psql/tab-complete.in.c:6656-6664` `escape_string` via `PQescapeStringConn`, `:6679` `make_like_pattern`.
  - `src/include/fe_utils/string_utils.h:27-49`: `fmtId`, `appendStringLiteral`, `appendStringLiteralConn`, `appendStringLiteralDQ`, `appendByteaLiteral`, `appendShellString`, `appendConnStrVal`, `appendPsqlMetaConnect`.
  - `src/fe_utils/recovery_gen.c:72-73` connection-string escaping, then `:92-99` config-file escaping, "Note that this is different from the escaping of individual connection options above!"; `src/fe_utils/string_utils.c:782-793` a connection-string value quoted with `appendConnStrVal`, then wrapped for the psql parser.
  - `src/fe_utils/string_utils.c:571-575`, `:755-759`: LF/CR refused in shell arguments and database names ("scant practical use beyond designing security breaches").
  - Areas reached: D (psqlscan.l, psqlscanslash.l, common.c, large_obj.c), E (describe.c, tab-complete.in.c), F (string_utils.c, recovery_gen.c).
- **Check:** every value interpolated into generated SQL, shell or connection strings goes through the quoter for that exact syntax, and the quoter's failure is handled. A violation is `appendPQExpBuffer(buf, "'%s'", value)`, a context-free escaper, or a SQL quoter used for a shell command.
- **Applies when:** code builds text in another language from values not under the program's control.
- **Don't apply when:** a parameterised interface (bind parameters, argv arrays) removes the need to quote; prefer it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-006: Write client-generated catalog SQL to be safe under a hostile `search_path`: qualify every catalog table, function and operator with `pg_catalog.`, and start every utility connection by setting a secure search path.

- **Rationale:** client queries run under the user's `search_path`; an attacker who can create objects in a schema on the path could otherwise hijack an unqualified name or operator in a query run by a privileged user or tool.
- **Evidence:**
  - `src/fe_utils/string_utils.c:1207-1209`: "We may run under a hostile search_path, so qualify EVERY name"; `:1229` `"(%s OPERATOR(pg_catalog.~) "`; `:1232` `COLLATE pg_catalog.default`.
  - `src/fe_utils/connect_utils.c:119-120`: "Start strict; callers may override this." `executeQuery(conn, ALWAYS_SECURE_SEARCH_PATH_SQL, echo)`.
  - `src/bin/psql/describe.c:103-104`: `pg_catalog.pg_proc`, `pg_catalog.pg_namespace`; `src/bin/psql/tab-complete.in.c:1024-1042` simple queries; `src/bin/psql/command.c:6303-6304`; `src/bin/psql/common.c:1411` `pg_catalog.format_type`.
  - `src/interfaces/libpq/fe-lobj.c:879-895`: large-object function lookup against `pg_catalog.pg_proc` and `pg_catalog.pg_namespace`; `src/interfaces/libpq/fe-connect.c:4482` `SELECT pg_catalog.pg_is_in_recovery()`.
  - Search: no `FROM` or `JOIN` of an unqualified `pg_*` relation in `describe.c`, `tab-complete.in.c`, `command.c`, `common.c`, `large_obj.c`, `src/fe_utils/*.c` or `src/interfaces/libpq/fe-*.c` (0 hits).
  - psql does not set a secure search path at connection start: it runs queries for an interactive user, and relies on qualification alone.
  - Areas reached: A (fe-connect.c), B (fe-lobj.c), D (command.c, common.c), E (describe.c, tab-complete.in.c), F (string_utils.c, connect_utils.c).
- **Check:** grep generated SQL for catalog relations, functions, operators and types; an unqualified one is a violation. Utility connection helpers run the secure-search-path statement.
- **Applies when:** a client queries system catalogs on servers where users control `search_path` or can create objects.
- **Don't apply when:** querying the user's own objects, where search-path resolution is intended.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-007: Bound the resources that query results can drive (output columns, completion rows) with an explicit, documented limit, checked as data arrives.

- **Rationale:** a pathological result should fail early with a message, not exhaust memory or time.
- **Evidence:**
  - `src/bin/psql/crosstabview.h:14-25`: `CROSSTABVIEW_MAX_COLUMNS` 1600, with its reason ("to fail early instead of over-allocating or spending too much time").
  - `src/bin/psql/crosstabview.c:230-235`: checked as each distinct value is merged, with "maximum number of columns (%d) exceeded".
  - `src/bin/psql/tab-complete.in.c:214-218`: `completion_max_records` "implemented via SELECT ... LIMIT xx", set at `:1566`; `:6141-6143` every completion query gets `LIMIT completion_max_records`.
  - Local: area E only.
- **Check:** fan-out from result data (columns, rows fetched for display) has a named cap with a comment, checked before or while allocating.
- **Applies when:** sizes or counts come from query results or other external data.
- **Don't apply when:** sizes are fixed by the program.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-008: Size encode and decode buffers with the matching length function before the call, and pass the destination length to the encoder, which checks it on every write.

- **Rationale:** the encoder cannot overrun even if the length estimate is wrong, and the caller allocates once instead of growing a buffer.
- **Evidence:**
  - `src/common/base64.c:215-238`: `pg_b64_enc_len` and `pg_b64_dec_len` exist "to estimate how large a buffer allocation needs to be"; `:70-74` and `:175-191` a `dstlen` check before each write.
  - `src/include/common/base64.h:14-15`: `pg_nodiscard` on encode and decode, so a caller cannot ignore the -1 error.
  - `src/interfaces/libpq/fe-auth-scram.c:369-384`: compute the length, allocate, encode with the length, check for a negative result; `:654-668` the same for the salt.
  - `src/common/scram-common.c:254-262`: `maxlen` built from `pg_b64_enc_len` parts, with `Assert(p - result <= maxlen)` at `:326`.
  - Local: area C only.
- **Check:** every call to a function that writes a buffer receives a destination length computed from the matching length helper, and its result is checked. A violation is an encoder with no `dstlen` parameter, or an unchecked result.
- **Applies when:** writing into caller-provided buffers of computed size.
- **Don't apply when:** the output goes to a growable buffer abstraction that bounds itself.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-LIM-009: Compare secret-derived values (nonces, signatures, proofs) with `timingsafe_bcmp`, and keep `memcmp`/`strcmp` for public data.

- **Rationale:** an early-exit comparison leaks, through timing, how many leading bytes matched, which could let an attacker forge a server signature or nonce byte by byte.
- **Evidence:**
  - `src/interfaces/libpq/fe-auth-scram.c:633-634`: the server nonce prefix checked with `timingsafe_bcmp`.
  - `src/interfaces/libpq/fe-auth-scram.c:899-900`: the server signature checked with `timingsafe_bcmp`. Search: no `memcmp` in `fe-auth*.c` or `scram-common.c` (0 hits).
  - Contrast: `src/interfaces/libpq/fe-secure-common.c:198`, `:217` and `src/interfaces/libpq/fe-secure-openssl.c:1497-1498` use `memcmp` for IP addresses and the ALPN name, which are not secret.
  - Local: area C only.
- **Check:** grep for `memcmp`, `strcmp` and `==` on buffers that hold MACs, signatures, nonces or password hashes; each is a violation.
- **Applies when:** comparing any value an attacker is trying to guess.
- **Don't apply when:** the data is public.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-LIM-010: Check public API arguments with real run-time tests (NULL strings, counts against documented maxima, required companion arrays, index ranges), each reported with its own message.

- **Rationale:** application mistakes become a clear error on the connection instead of a crash or a malformed protocol message.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:1453-1457`: "command string is a null pointer"; `:1527-1532` `nParams` against `PQ_QUERY_PARAM_MAX_LIMIT`; `:1563-1577` statement name, query and count in `PQsendPrepare`.
  - `src/interfaces/libpq/fe-exec.c:1856-1865`: "length must be given for binary parameter".
  - `src/interfaces/libpq/fe-exec.c:3541-3552`: `check_field_number` reports an out-of-range column through the notice hook.
  - `src/interfaces/libpq/fe-exec.c:2871-2878`: `PQgetline` rejects a NULL buffer or a length too small for the terminator.
  - Local: area B only.
- **Check:** each public function rejects invalid pointers and out-of-range counts before doing work, with a message saying which argument is wrong.
- **Applies when:** exposing a C API to applications.
- **Don't apply when:** the type system already rules the invalid values out.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-LIM-011: Treat a server response that breaks the protocol (lost message framing, an impossible field, an unrequested COPY, a non-PostgreSQL reply at startup) as a broken or malicious server: report it and abandon the connection rather than guess or resynchronise.

- **Rationale:** a broken or malicious server must not be able to desynchronise the message stream or, in psql, make the client read the user's input as COPY data; quitting loudly makes the fault diagnosable.
- **Evidence:**
  - `src/interfaces/libpq/fe-protocol3.c:499-509`: `handleSyncLoss`, "There isn't really a lot we can do here except abandon the connection", calls `handleFatalError`; called from `:99`, `:104`, `:1828`, `:2259`, `:2264`.
  - `src/interfaces/libpq/fe-protocol3.c:1601-1620`: an out-of-range cancel key length is fatal; `:2313-2322` "server returned too much data ... Abandon ship".
  - `src/interfaces/libpq/fe-connect.c:4020-4033`: a startup reply other than authentication, negotiation or error gives "expected authentication request from server, but received %c" and fails the connection.
  - `src/bin/psql/common.c:2004-2014`: an unrequested `COPY_IN` means "The server is broken or possibly malicious. Report and quit", then `exit(EXIT_BADCONN)`.
  - Exception: a correctly framed message of an unexpected type is not fatal in libpq; it is skipped with a notice when idle (`fe-protocol3.c:190-195`) or turned into an error result (`:446-453`).
  - Areas reached: A (fe-connect.c), B (fe-protocol3.c), D (common.c).
- **Check:** in code consuming network responses, find the path taken when the peer sends something out of sequence or impossible; it reports and drops the connection. A violation is silently ignoring a framing error, or acting on an unrequested state change.
- **Applies when:** a client trusts a peer only as far as the protocol requires.
- **Don't apply when:** the peer is in-process and trusted.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-LIM-012: Test input handlers with systematically malformed input and with sentinel bytes past the declared length, and test secret-file permission checks with owner-only fixtures plus a deliberately over-permissive copy.

- **Rationale:** escaping, URI, normalisation and JSON routines sit between untrusted strings and SQL or authentication; the dangerous inputs are those that make encoding validation and quoting disagree, and a read past a declared length is a security bug that a NUL-terminated test input would hide. Files in a source tree cannot be relied on to keep their mode, so the tests set it, and also prove that the refusal of a world-readable key works.
- **Evidence:**
  - `src/test/modules/test_escape/test_escape.c:35` `NEVER_ACCESS_STR`, appended after each input at `:717-728` with `VALGRIND_MAKE_MEM_NOACCESS`; `:763-766` the result "all secrets revealed" if it appears in the output; `:531-535` cases deliberately not NUL-terminated at the given length; `:168-205` a 128 KiB input to catch a read past the end of an allocation.
  - `src/test/modules/test_json_parser/test_json_parser_incremental.c:183-188`: "1+23 trailing junk" appended after each chunk passed with an explicit length.
  - `src/test/modules/test_escape/test_escape.c:465-475`: truncated multibyte sequences followed by `'` or `"` ("try to smuggle in something in invalid characters"); `:575-614` each escaped result run through the psql lexer to prove it is still one statement.
  - `src/interfaces/libpq/t/001_uri.pl:176-193`: `%XX`, `%00`, `%zz`, `%1` cases with expected errors; `src/test/modules/test_saslprep/sql/test_saslprep.sql:5-6` incomplete UTF-8; `src/test/authentication/t/002_saslprep.pl:108-115` prohibited and bidirectional characters.
  - `src/test/ssl/t/SSL/Backend/OpenSSL.pm:88-100`: client keys copied to a tempdir and `chmod 0600`; `:110-113` `client_wrongperms.key` with `chmod 0644`; `:72` server keys `chmod(0600, ...)`; `src/interfaces/libpq/t/005_negotiate_encryption.pl:143-144` the same `or die`; `src/test/ssl/t/001_ssltests.pl:865-868` expects "has group or world access", the libpq check at `src/interfaces/libpq/fe-secure-openssl.c:1302`.
  - Local: area G only.
- **Check:** tests of `(ptr, len)` interfaces include bytes after `len` that would change the result if read; the case table for an escaping, URI or normalisation routine contains invalid encodings and embedded NULs with an expected outcome for each; every key a test uses has its mode set by the test, and at least one test uses a wrongly permissioned key and expects rejection.
- **Applies when:** code quotes, decodes or normalises untrusted text, takes explicit lengths, or enforces permissions on secret files.
- **Don't apply when:** input is already validated by a trusted layer and the routine documents it, or no permission check exists.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### PGCLIENT-PRF-001: Avoid small allocations and small system calls in the connection I/O path: grow buffers geometrically, send in pipe-sized (8 KB) chunks, enlarge once for a whole incoming message, recycle command-queue entries on a freelist, and in pipeline mode flush only past a threshold.

- **Rationale:** Doubling keeps appends amortised O(1) and avoids "thrashing the malloc pool"; 8 KB writes match the usual Unix pipe buffer and avoid partial packets and extra context switches; sizing once per message avoids "multiple cycles of realloc()"; a freelist and a flush threshold let pipelined commands share allocations and writes.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:298-308`: "first try to double it in size; if that doesn't work, enlarge in multiples of 8K. This avoids thrashing the malloc pool".
  - `src/interfaces/libpq/fe-misc.c:528-532` and `:559-585`: `pqPutMsgEnd` sends nothing until 8K has built up, and then only whole 8K chunks.
  - `src/interfaces/libpq/fe-misc.c:677-695`: the input buffer is enlarged before it fills "so as to avoid asking the kernel for a partial packet".
  - `src/interfaces/libpq/fe-connect.c:5016-5030`: initial 16K buffers sized from that reasoning.
  - `src/interfaces/libpq/pqexpbuffer.c:198-205`: "for efficiency, double the buffer size each time it overflows".
  - `src/interfaces/libpq/fe-protocol3.c:115-124`: enlarge the input buffer once for the whole message.
  - `src/interfaces/libpq/fe-exec.c:1311-1345` `pqAllocCmdQueueEntry` reuses a recycled entry; `:1402-1419` `pqRecycleCmdQueueEntry` pushes it on the freelist.
  - `src/interfaces/libpq/fe-exec.c:4043-4057` `pqPipelineFlush` flushes in pipeline mode only past `OUTBUFFER_THRESHOLD` (`src/interfaces/libpq/libpq-int.h:949-952`); `src/interfaces/libpq/fe-exec.c:2735-2748` flushes before growing the output buffer.
  - Areas reached: A, B (libpq's buffer and protocol layer).
- **Check:** Buffer growth multiplies rather than adding a small fixed amount; writes are batched to a threshold and flushed explicitly; a loop that grows a buffer piecemeal or allocates and frees one node per command is a finding.
- **Applies when:** Buffered I/O, growable strings, and hot paths that repeatedly allocate objects of one shape.
- **Don't apply when:** Latency-critical paths where every message must go out at once (there, flush explicitly), or volumes too small for the extra state to pay.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-PRF-002: In small, very frequently called helpers, mark the error or rare branch `unlikely()` (and the common one `likely()`), move the error body into a `pg_noinline pg_noreturn` helper, and test the level inside debug-logging macros before the arguments are evaluated.

- **Rationale:** Keeps the hot path short and straight-line, and makes disabled debug logging cost nothing.
- **Evidence:**
  - `src/common/fe_memutils.c:24-25` `pg_noreturn static pg_noinline void add_size_error(...)`, `mul_size_error`; `:200-202` `if (unlikely(pg_add_size_overflow(...) || ...)) add_size_error(s1, s2);` with the body at `:206-212`; the same shape for every `*_mul` allocator (`:219`, `:243`-`:359`).
  - `src/common/pg_prng.c:120` `if (unlikely(state->s0 == 0 && state->s1 == 0))`; `:148` and `:196` `if (likely(rmax > rmin))`.
  - `src/include/common/logging.h:135-148`: `pg_log_debug`, `pg_log_debug_detail` and `pg_log_debug_hint` test `unlikely(__pg_log_level <= PG_LOG_DEBUG)` before calling `pg_log_generic`.
  - `src/interfaces/libpq/pqexpbuffer.c:314` and `:335`: the vsnprintf failure and overflow branches are `unlikely`.
  - Search: `likely`/`unlikely`/`pg_noinline` appear in no other in-scope file; libpq's protocol code and psql do not use them.
  - Areas reached: A, F.
- **Check:** In allocation, PRNG and similar hot helpers, the overflow or error test is wrapped in `unlikely` and calls an out-of-line function; debug log macros guard on level. A violation is error-formatting code inlined into a hot function.
- **Applies when:** Small functions called very often.
- **Don't apply when:** Cold code; annotations there are noise.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-PRF-003: Do only the work the common case needs: put a commented fast path for plain input (ASCII, nothing to quote, already lower case) ahead of the general loop, and let a pre-scan that only feeds a yes/no decision stop as soon as the answer is known.

- **Rationale:** Escaping, encoding checks and name lookup run on hot paths and most input is plain, so skipping per-character work and copies pays; deciding whether to page needs only "more than a screen", not a full count of a large result.
- **Evidence:**
  - `src/interfaces/libpq/fe-exec.c:4126-4137` "Fast path for plain ASCII" before the multibyte slow path at `:4139`.
  - `src/interfaces/libpq/fe-exec.c:4360-4375` "Use fast path if possible": a single memcpy when there are no quotes or backslashes.
  - `src/interfaces/libpq/fe-exec.c:3641-3659` `PQfnumber` avoids the strdup when the name is already lower case.
  - `src/interfaces/libpq/fe-protocol3.c:1270-1271` "We can optimize a bit if it's a single-byte encoding".
  - `src/common/wchar.c:996-1002` "fast path for ASCII-subset characters" in the encoding verifiers (the same comment at `:1054`, `:1137` and six more).
  - `src/fe_utils/print.c:3476-3477` the point of the threshold parameter is to stop "after not many rows"; `:3592-3594` stop scanning the body, `:3599` skip decoration once over, `:3633-3635` stop scanning footers; `:3131-3135` the threshold is `Max(screen rows, pager_min_lines)`.
  - Areas reached: B, F (fast paths), E (early exit).
- **Check:** The fast path is a strict subset of the slow path's behaviour and is commented as a fast path; a pre-scan that only feeds a threshold decision has an early exit.
- **Applies when:** A function is called often on mostly simple input, or a pre-pass decides a threshold question over large data.
- **Don't apply when:** The fast path would duplicate security-relevant logic that could drift, or the exact count is needed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## DOC: Comments and documentation

### PGCLIENT-DOC-001: Open every source file with the standard banner: the file name or component, a one-line purpose, the copyright lines and the file's path from the tree root (often under `IDENTIFICATION`); libpq, fe_utils, src/common and the lexers use the dashed `/*-----` box, psql's own files a shorter plain `/*` block.

- **Rationale:** Any file seen out of context (printed, in a diff, in grep output) says what it is and where it lives, and the fixed form allows mechanical copyright-year updates.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:1-14`: dashed box, file name, purpose, copyright, `IDENTIFICATION src/interfaces/libpq/fe-connect.c`; the same at `src/interfaces/libpq/fe-exec.c:1-14` and `src/common/scram-common.c:1-14`.
  - `src/interfaces/libpq/pqexpbuffer.c:1-24`: path without the `IDENTIFICATION` label, after a longer description.
  - `src/bin/psql/startup.c:1-7`: the psql form, "psql - the PostgreSQL interactive terminal", copyright, path; `src/bin/psql/describe.c:1-12` the same form with a description.
  - `src/fe_utils/psqlscan.l:1-6`: the dashed box inside `%top{}`, so it also opens the generated C file.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:1-14`: test drivers carry the same banner; `src/interfaces/libpq/t/001_uri.pl:1` Perl tests open with `# Copyright (c) ...`.
  - Search: all 69 area files in A-F carry a copyright line in their first comment, and 68 name their own path; `src/fe_utils/recovery_gen.c:1-9` omits the path line. All 37 `.c`/`.pl`/`.pm` files in the G test directories carry a copyright line near the top.
  - Areas reached: A, B, C, D, E, F, G.
- **Check:** The first comment of each file names its purpose, the copyright holder and the file's own, current path. A violation is a missing banner or a path left over from a renamed file.
- **Applies when:** Any multi-file codebase.
- **Don't apply when:** Generated files (mark them as generated instead).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-DOC-002: Give every non-trivial function a header comment that states its return convention, where errors are reported, who owns any returned memory, and what the caller must have set up or must not assume; keep the full comment on the public wrapper and point to it from the implementation.

- **Rationale:** The code mixes several return conventions (0/EOF, 1/0, 1/0/-1, -1/-2, NULL plus `errstr`, static buffers, malloc'd results), so the header comment is the only reliable place to learn which one a function follows and what the caller must clean up. Signatures say none of it.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:596-613` `pqReadData`: return values 1/0/-1 and "callers must not assume that pointers or indexes into conn->inBuffer remain valid across this call!"; `:949-969` `pqSendSome`, including the write-failure contract.
  - `src/interfaces/libpq/pqexpbuffer.c:163-170`: "Returns 1 if OK, 0 if failed to enlarge buffer. (In the latter case the buffer is left in "broken" state.)"; `src/interfaces/libpq/libpq-int.h:795-799` one convention stated once for the whole Get/Put family.
  - `src/interfaces/libpq/fe-exec.c:1422-1427` `PQsendQuery` "Returns: 1 if successfully submitted / 0 if error (conn->errorMessage is set)"; `:2826-2830` `PQgetCopyData` malloc'd row and the 0/-1/-2 codes; `src/interfaces/libpq/fe-protocol3.c:894-896` Entry/Exit conditions for a parser subroutine; `:1976`, `:2027`, `:2082`, `:2175` "See fe-exec.c for documentation" on the version-3 implementations.
  - `src/interfaces/libpq/fe-secure-common.c:80-84`: return values and "The caller is responsible for freeing it"; `src/interfaces/libpq/fe-auth.c:1280-1282` "Returns a pointer to malloc'd space ... If there is an error, return NULL, and append ..."; `src/common/saslprep.c:1038-1044` return codes and frontend/backend ownership; `src/interfaces/libpq/fe-secure-openssl.c:1575` "The result must be freed after use, using SSLerrfree."
  - `src/bin/psql/input.c:62-64` "The result is a malloc'd string. Caller *must* have set up sigint_interrupt_jmp before calling"; `src/bin/psql/prompt.c:25` "Returns a statically allocated prompt"; `src/bin/psql/variables.c:68-70` "result is valid until variable is next assigned to"; `src/bin/psql/common.c:1576-1581` return codes plus "failure does not mean that nothing was committed".
  - `src/fe_utils/print.c:322-327`: result "in a new allocated block, caller must free", and a set-up prerequisite.
  - `src/fe_utils/string_utils.c:97-98` `fmtIdEnc`: "the returned string must be used before calling fmtIdEnc again, since we re-use the same return buffer"; `:820-824` output array ownership and return value.
  - Areas reached: A, B, C, D, E, F.
- **Check:** For each exported or cross-file function, the comment answers: what it returns on success and on failure, where the message goes, who frees the result, and what the caller must do first. A function returning allocated or static memory with no ownership note, or a status with undocumented values, is a violation.
- **Applies when:** C-style APIs with manual memory management and mixed error conventions.
- **Don't apply when:** The type system expresses ownership and errors; document only what it cannot.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-DOC-003: Where logic or data is duplicated deliberately (a server counterpart, a sister function, the SGML documentation), put a "keep in sync" comment at each copy that names the other place, preferably on both sides.

- **Rationale:** Some duplication is forced: the client and server implement two ends of one protocol and policy, the lexer copies the server lexer, connection set-up exists twice, help text mirrors the manual. Nothing but the comment reminds the next editor to change both.
- **Evidence:**
  - `src/interfaces/libpq/fe-connect.c:6284` and `:6307` "XXX this is duplicated in psql/common.c", matched by `src/bin/psql/common.c:2819` and `:2889` "This is a duplicate of the eponymous libpq function"; `src/interfaces/libpq/fe-connect.c:1340-1343` "If you change this, see also pg_regress".
  - `src/interfaces/libpq/fe-exec.c:32`: "keep this in same order as ExecStatusType in libpq-fe.h".
  - `src/interfaces/libpq/fe-secure-openssl.c:1988-1989` "rather similar to the backend routine in be-secure-openssl.c, so make sure to update both"; `:1287-1290` key-permission checks "may need to be made there as well"; `src/interfaces/libpq/fe-auth-sasl.h:9` "See src/include/libpq/sasl.h for the backend counterpart"; `src/interfaces/libpq/fe-secure-gssapi.c:64-66` macros exist so the file looks "mostly like those in be-secure-gssapi.c".
  - `src/fe_utils/psqlscan.l:20` "must be kept in sync with the backend lexer!!!" and `:87-89` "should exactly match src/backend/parser/scan.l"; `src/bin/psql/variables.c:19-21` "Keep this in sync with the definition of variable_char in psqlscan.l and psqlscanslash.l"; `src/bin/psql/psqlscanslash.l:64` "these options should match psqlscan.l".
  - `src/bin/psql/common.c:383-384`, `:398-399` "Keep ... in sync with do_connect()", matched by `src/bin/psql/command.c:4312-4313`, `:4334-4335` (CheckConnection()); `src/bin/psql/help.c:30-33` "also make the same changes in the DocBook documentation".
  - `src/fe_utils/mbprint.c:208` "This MUST be kept in sync with pg_wcsformat!" and `:291` the reverse; `src/bin/psql/describe.c:7131-7132` "see also the handling of attacl in permissionsList()"; `:4158` "(but see also command.c)".
  - `src/fe_utils/string_utils.c:110` "These checks need to match the identifier production in scan.l", `:1018` "should match array_out()'s choices", `:1070-1071` "should generally match the backend's flatten_reloptions()"; `src/common/file_utils.c:287` "See also walkdir in fd.c, which is a backend version of this logic".
  - Areas reached: A, B, C, D, E, F.
- **Check:** When two blocks implement the same rule, each carries a cross-reference naming the other, ideally mutually. A violation is a duplicated policy check with no pointer to its copy, a one-sided note, or a note naming a function that no longer exists.
- **Applies when:** Duplication cannot reasonably be factored out (separate build units, opposite ends of a protocol, generated code, documentation).
- **Don't apply when:** A shared function or table could remove the duplication; do that instead.
- **Strength:** core
- **Basis:** stated
- **Transfer:** any language

### PGCLIENT-DOC-004: Explain the reason behind non-obvious code in comments (the history, the failure it prevents, the compatibility it preserves), and mark known debts and doubts with `XXX`.

- **Rationale:** Much client code exists for an edge case (an old server, a kernel or library quirk, a deadlock, an old client's expectations); without the reason a later cleanup would reintroduce the bug, and `XXX` makes the known debts searchable.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:845-913`: an ASCII timeline explaining the deadlock `pqDrainPending` prevents.
  - `src/interfaces/libpq/fe-cancel.c:383-397`: why `PQgetCancel` returns a dummy object rather than NULL ("this is how PGgetCancel() has always behaved, and if we changed it, some clients would stop working").
  - `src/interfaces/libpq/fe-connect.c:4718-4720`: "XXX: we probably should not do this. sslmode=require works differently".
  - `src/interfaces/libpq/fe-exec.c:2853`: "XXX this routine is now deprecated, because it can't handle binary data."
  - `src/bin/psql/command.c:4153-4155`: "XXX: this behavior leads to spurious connection attempts recorded in the postmaster's log. But libpq offers no API that would let us ...".
  - `src/fe_utils/string_utils.c:451-452`: "XXX This is a kluge to silence escape_string_warning ... It can go away once pre-v19 servers are out of support."; `src/common/wchar.c:662-666` the Unicode reasoning behind the search order.
  - Search: `XXX` comments occur in areas A (4), B (4), D (9), E (1) and F (6).
  - Areas reached: A, B, D, F.
- **Check:** Workarounds, magic constants and compatibility behaviour carry a comment saying why; acknowledged shortcomings are marked `XXX` with what would remove them. A violation is special-case code with no stated reason.
- **Applies when:** Long-lived code with subtle compatibility constraints.
- **Don't apply when:** Self-explanatory code.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-DOC-005: Cite external sources by name where the code follows or works around them (RFC numbers and sections, CVE ids, library versions, upstream issue links, mailing-list threads, algorithm references), and say explicitly where and why the code departs from a spec.

- **Rationale:** Security and protocol code is checked against specs, and workarounds become dead code once the old versions are gone. Citations let a later maintainer re-check the decision, or delete the workaround with confidence.
- **Evidence:**
  - `src/interfaces/libpq/fe-secure-common.c:39-40`: "roughly in line with RFC2818, but contrary to what most browsers appear to be implementing (point 3 being the difference)"; `:117-118` "to prevent attacks like CVE-2009-4034".
  - `src/interfaces/libpq/fe-secure-openssl.c:589-603`: matches NSS behaviour, "a slight departure from the spec", and quotes the RFC 6125 rule it breaks; `:404-406` RFC 5929 section 4.1; `:1106-1108` RFC 6066.
  - `src/interfaces/libpq/fe-secure-openssl.c:1606-1612` and `:1844-1848` link OpenSSL GitHub issues; `:1623-1628` explains an OpenSSL 3.0 change; `src/interfaces/libpq/fe-secure.c:110-114` "Since OpenSSL 1.1.0 ... this is a no-op".
  - `src/common/scram-common.c:5-7` RFC 5802, `:57-60` PBKDF2 (RFC2898); `src/include/common/scram-common.h:39-50` RFC 7677 for the salt length and iteration count; `src/common/saslprep.c:5-12` RFC 3454 and RFC 4013; `src/common/cryptohash_openssl.c:213-217` the FIPS-build double error.
  - `src/interfaces/libpq/fe-cancel.c:259-264`: links the mailing-list threads behind a platform difference in EOF handling.
  - `src/common/pg_prng.c:10-11` and `:287`: the generator and the Box-Muller transform cited by URL; `src/common/wchar.c:662-664` the Unicode version the width logic was checked against.
  - Areas reached: A, C, F.
- **Check:** Protocol constants, deliberate deviations and library workarounds each carry a citation. A violation is unexplained special-case code for a library or protocol quirk.
- **Applies when:** Implementing standards or working around third-party behaviour.
- **Don't apply when:** The behaviour is the project's own invention; explain the design instead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-DOC-006: Comment the fields of structs shared between functions or modules, with a trailing comment per field or a block comment over a field or group, and always state value encodings (such as 0=off 1=on 2=always) and what NULL means; leave only self-evident fields bare.

- **Rationale:** These structs are the contracts between modules (connection state, printer options, psql settings, completion queries); the field comment is where encodings and NULL meanings are recorded.
- **Evidence:**
  - `src/interfaces/libpq/libpq-int.h:375-392`: `pg_conn` fields with trailing comments, e.g. `pghost` "... if NULL, use DEFAULT_PGSOCKET_DIR"; `:611` and `:620` block comments over groups ("Assorted state for SASL, SSL, GSS, etc", "SSL structures").
  - `src/include/fe_utils/print.h:113-140`: `printTableOpt` fields, with encodings at `:114-115` ("0=no, 1=yes, 2=auto"), `:120-123`, and NULL meaning at `:131`.
  - `src/bin/psql/settings.h:103-125`: `PsqlSettings` fields with trailing comments; `:160-164` one block comment covers the hook-maintained fields that follow.
  - `src/bin/psql/crosstabview.c:25-47`: a block comment per `pivot_field` field, including "A Null value is represented by a NULL pointer"; `:76-78` trailing comments.
  - `src/bin/psql/tab-complete.in.c:131-150` onward: a paragraph per `SchemaQuery` field, including "Write NULL (not an empty string) if not needed".
  - Search over four central structs: `pg_conn` 171 of 181 fields commented by one of the two forms (`libpq-int.h:373-689`); `printTableOpt` 22 of 24 (`print.h:141-143` the three `unicode_*` linestyle fields are bare); `printTableContent` 14 of 15; `pg_result` 15 of 22, where the bare ones are self-evident counts and pointers (`libpq-int.h:167-169`).
  - Areas reached: A, D, E.
- **Check:** In a shared struct, every field whose meaning is not obvious from its name and type carries a trailing comment or sits under a block comment; any field with an encoding or a NULL meaning states it. A violation is an uncommented flag or tri-state field in a shared struct.
- **Applies when:** Structs crossing function or module boundaries.
- **Don't apply when:** Trivial local structs whose field names say everything.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-DOC-007: Open block comments whose layout matters (lists, tables, ASCII diagrams, translator notes, callback contracts) with a dashed first line (`/*----`) so pgindent leaves their line breaks alone.

- **Rationale:** pgindent reflows ordinary block comments; a dashed opening marks a comment as preformatted, so lists and diagrams survive formatting runs.
- **Evidence:**
  - `src/tools/pgindent/README:114-116` and `doc/src/sgml/sources.sgml:45-47`: state the convention (add dashes to keep a comment's formatting).
  - `src/interfaces/libpq/fe-misc.c:845` `/*---` over the `pqDrainPending` timeline; `src/interfaces/libpq/fe-connect.c:1199-1206` `/*---` over a bulleted to-do list for adding a SASL mechanism.
  - `src/interfaces/libpq/fe-auth-sasl.h:45-60`: `/*-------` before each callback's contract, with indented parameter lists.
  - `src/bin/psql/prompt.c:22-30`: `/*-----` over the table of prompt escapes.
  - `src/bin/psql/describe.c:64-69` section banner; `:3821-3823` a `/*-------` translator note; `src/fe_utils/print.c:1860-1871` bulleted CSV quoting conditions; `:151-155`, `:158` `/*--` around Unicode code-point lists.
  - Search: dashed comments after the file banner occur in areas A (20), C (5), D (2) and E (17).
  - Areas reached: A, C, D, E.
- **Check:** Comments containing lists, tables or preformatted text start with `/*-`. Such a comment without the dash will be reflowed and is a violation.
- **Applies when:** The code is run through an automatic comment reflower.
- **Don't apply when:** No formatter touches comments.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### PGCLIENT-DOC-008: Open each test file with a comment saying what it tests and how to read any test table, explain every workaround, odd placement or probabilistic assertion in a comment, and give each separately run test suite or module a README covering how to run it, how to add a test, and safety caveats.

- **Rationale:** Test files are read by people diagnosing failures. The header says what a failing file covers; workaround comments stop a later cleaner from undoing them; and suites have conventions (trace files, `PG_TEST_EXTRA` keywords, fixture regeneration) that the code alone does not reveal.
- **Evidence:**
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:4-12` OVERVIEW and `:27` TEST TABLE FORMAT sections; `src/interfaces/libpq/t/001_uri.pl:10-13` the row layout of the case table; `src/test/authentication/t/001_password.pl:4-11` methods covered and the socket constraint; `src/test/modules/test_json_parser/test_json_parser_incremental.c:11-16` purpose and options; `src/interfaces/libpq/test/libpq_uri_regress.c:2-8`.
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:665-672`: an `XXX` comment quoting the intermittent "Broken pipe" failure that led to passing the command with `--command`; `src/bin/psql/t/001_basic.pl:156-158` why this check is not in the regular regression tests, `:213-216` why backend errors are not tested with multiple `-c`; `src/interfaces/libpq/t/003_load_balance_host_list.pl:43-45` the probability of a false failure; `src/interfaces/libpq/test/libpq_uri_regress.c:50-51` `XXX` on an ordering assumption.
  - `src/test/ssl/README:10-13` warns that any local user can log in to the test server, `:22-25` the run commands; `src/test/modules/libpq_pipeline/README:23-38` how to add a test and its reference trace; `src/test/modules/test_saslprep/README:16-24`; `src/test/authentication/README:6-8` why the SSL tests live elsewhere. `src/test/modules/test_json_parser/` also has a README; `src/test/modules/test_escape/` has none.
  - Areas reached: G only.
- **Check:** The first comment of each test file states its scope; table-driven files describe their columns; unusual constructs carry a comment giving the cause; each test directory with its own harness or fixtures has a README.
- **Applies when:** Test code meant to be maintained, particularly directories with conventions beyond the global harness.
- **Don't apply when:** Plain scripts using only the global harness need no README.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### PGCLIENT-TST-001: Build protocol tracing into the library at the message boundaries: trace each outgoing message where it is finished and each incoming message only after its handler has read it, and give the tracer a regression mode that redacts run-to-run values at the source so tests can compare traces byte for byte.

- **Rationale:** Every message is traced exactly once without trace calls scattered through the parsing code, and the trace reflects the whole message, including fields the handler read itself; a handler that fails halfway does not log a half-read message. Redacting OIDs, server source locations and the lengths that depend on them inside the tracer (`PQTRACE_REGRESS_MODE`) lets the tests keep exact golden files instead of filtering output in the harness, and the tracer checks its own decoding against the declared length.
- **Evidence:**
  - `src/interfaces/libpq/fe-misc.c:444-453`: `pqParseDone` traces each server message as it is marked consumed ("after a server-to-client message has successfully been parsed"); fe-protocol3.c calls it at 6 sites.
  - `src/interfaces/libpq/fe-misc.c:545-553`: `pqPutMsgEnd` traces each client message; `:519` `pqPutMsgBytes` says "no Pfdebug call here, caller should do it".
  - `src/interfaces/libpq/libpq-int.h:918-924`: the internal trace entry points `pqTraceOutputMessage`, `pqTraceOutputNoTypeByteMessage`, `pqTraceOutputCharResponse`.
  - `src/interfaces/libpq/libpq-fe.h:493-498`: public `PQTRACE_SUPPRESS_TIMESTAMPS` and `PQTRACE_REGRESS_MODE`, commented "redact portions of some messages, for testing frameworks".
  - `src/interfaces/libpq/fe-auth.c:100-102`, `:608-610`, `:729-731`, `:812-814`: authentication handlers (`pg_GSS_continue`, `pg_SASL_init`, `pg_SASL_continue`, `pg_password_sendauth`) each trace once with the comment "finished parsing, trace server-to-client message", after the last `pqGet*`; `src/interfaces/libpq/fe-connect.c:4214-4219` then marks the message consumed without `pqParseDone` "because we already traced this message inside pg_fe_sendauth".
  - `src/interfaces/libpq/fe-trace.c:139-155`, `:160-185`: suppressed integers print `NNNN`, suppressed strings `"SSSS"`.
  - `src/interfaces/libpq/fe-trace.c:649-657`: in regress mode the lengths of ErrorResponse and NoticeResponse print `NN`, with the reason (file, line and routine fields change with server edits); `:334`: the `L`, `F`, `R` fields are suppressed.
  - `src/interfaces/libpq/fe-trace.c:827-835`: "Verify the printing routine did it right", reporting a mismatched message length.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:2266-2268`: the test driver sets both flags; `src/test/modules/libpq_pipeline/traces/pipeline_abort.trace:8`, `:30`: the stored result shows `NNNN` for a parameter type OID and `NN` plus `"SSSS"` in an ErrorResponse.
  - Exception: the single-byte SSL and GSSAPI encryption responses, which carry no message frame, are traced in place with `pqTraceOutputCharResponse` (`src/interfaces/libpq/fe-connect.c:3808-3809`, `:3934-3935`).
  - Areas reached: A (fe-misc.c, fe-connect.c, libpq-fe.h, libpq-int.h), B (fe-trace.c, fe-protocol3.c), C (fe-auth.c), G (libpq_pipeline driver and traces).
- **Check:** Trace calls appear only in the message-finish and message-consumed helpers, or once per self-parsing handler after its last read; a trace before parsing, a handler that consumes a message without tracing it, or a trace call in the middle of parsing code is a violation. Golden traces contain placeholders produced by the library, not by `sed` in the harness.
- **Applies when:** A library implements a wire protocol and offers optional tracing that tests want to compare exactly.
- **Don't apply when:** The protocol is already human-readable and deterministic, or a central dispatcher reads and traces whole messages before dispatch.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-002: Treat client error-message text as tested behaviour: TAP tests drive each refused connection and match the expected message text on stderr, not just the failure.

- **Rationale:** Security refusals must explain themselves precisely (which name failed to match, which requirement failed). Matching the text keeps refactors from making messages vague or wrong.
- **Evidence:**
  - `src/test/ssl/t/001_ssltests.pl:369-374`: `connect_fails` with `expected_stderr` matching `server certificate for "common-name.pg-ssltest.test" does not match host name "wronghost.test"`, the message built at `src/interfaces/libpq/fe-secure-common.c:293-294`.
  - `src/test/ssl/t/001_ssltests.pl:421-425`: the plural `(and 2 other names)` form from `src/interfaces/libpq/fe-secure-common.c:285-289`.
  - `src/test/authentication/t/001_password.pl:266-271`: `authentication method requirement "gss" failed: server did not complete authentication`, the reason text from `src/interfaces/libpq/fe-auth.c:981`.
  - `src/test/ssl/t/001_ssltests.pl:864-868`: the key-file permission message.
  - Search: of 116 `connect_fails` calls in `src/test/ssl/t`, `src/test/authentication/t` and `src/interfaces/libpq/t`, 111 pass `expected_stderr`.
  - Local: the convention lives in the test files of area G; the messages it pins come from area C.
- **Check:** For each security-relevant refusal path, look for a test that triggers it and matches its text. A violation is a refusal path tested only for "the connection failed".
- **Applies when:** Error messages are a user-facing diagnostic contract.
- **Don't apply when:** Messages are expected to change often and callers rely on error codes.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-TST-003: Gate test suites that expose services to other local users, need host changes, or are expensive behind named `PG_TEST_EXTRA` keywords, skip them with a stated reason, and keep a cheap counterpart in the default run.

- **Rationale:** The SSL and encryption-negotiation servers listen on TCP where any local user can connect, the DNS load-balancing test needs a root-edited hosts file, and the SASLprep sweep over every code point is slow. None should run by default, but CI can enable them by keyword; a cheap counterpart still runs so the default suite is never blind to the area.
- **Evidence:**
  - `src/test/ssl/t/001_ssltests.pl:20-24`: `plan skip_all => 'Potentially unsafe test SSL not enabled in PG_TEST_EXTRA'`; the same gate in `src/test/ssl/t/002_scram.pl:23-26`, `003_sslinfo.pl:21-24`, `004_sni.pl:28-31`.
  - `src/interfaces/libpq/t/004_load_balance_dns.pl:9-13`, `src/interfaces/libpq/t/005_negotiate_encryption.pl:80-84`: the same wording for `load_balance` and `libpq_encryption`; `005_negotiate_encryption.pl:87-90` adds a `kerberos` keyword for the GSSAPI part.
  - `src/test/ssl/README:10-13`, `:22-25`: the stated reason (any local user can log in) and the keyword.
  - `src/test/modules/test_saslprep/t/001_saslprep_ranges.pl:5-6`, `:13-16`: "This test is expensive and enabled with PG_TEST_EXTRA"; `src/test/modules/test_saslprep/README:16-25`: the SQL suite runs either way.
  - `src/interfaces/libpq/t/003_load_balance_host_list.pl:9-10`: the ungated host-list load-balancing test beside the gated DNS one.
  - `src/test/modules/test_json_parser/t/004_test_parser_perf.pl:3-6`, `:33-35`: the performance driver runs one iteration in the suite; `src/test/modules/test_json_parser/Makefile:35-39`: `speed-check` runs 10000.
  - Search: every gate in area G (8 files) tests the keyword with a `\b...\b` match.
  - Local: area G only.
- **Check:** Scripts that bind TCP ports reachable by others, touch host configuration or sweep large spaces test `PG_TEST_EXTRA` with a word-boundary match before doing anything and `skip_all` with a reason. A violation is such a test running by default, or a gated area with no default counterpart.
- **Applies when:** Some tests have side effects beyond the test's sandbox or cost far more than the rest.
- **Don't apply when:** All tests are sandboxed and fast.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-004: Test parsers, negotiation and escaping through small C driver programs that use only the public API, fed by table-driven TAP scripts, with a dedicated escaping driver that runs invalid and boundary encodings through every escaping function.

- **Rationale:** Many option and server combinations are covered cheaply, the tables make missing combinations visible, and the drivers exercise only what applications can call. Escaping bugs are injection bugs, so adversarial inputs (invalid multibyte sequences, quote characters hidden behind them, very long inputs) are run against each function.
- **Evidence:**
  - `src/interfaces/libpq/test/libpq_uri_regress.c:1-8`: parses a conninfo with `PQconninfoParse` and prints the values that differ from `PQconndefaults`.
  - `src/interfaces/libpq/t/001_uri.pl:10-13`: "For each test the first element is the input string, the second the expected stdout and the third the expected stderr".
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:17-23`: "a lot of combinations, so we use a table-driven approach", each line including "a condensed trace of what steps were taken during the negotiation".
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:21-23`: the pipeline driver includes `libpq-fe.h` and no internal libpq header.
  - `src/test/modules/test_escape/test_escape.c:396-436`: the table of escaping functions: `PQescapeLiteral`, `PQescapeIdentifier`, `PQescapeStringConn`, `PQescapeString` and the frontend helpers `replace`, `appendStringLiteral`, `fmtId`.
  - `src/test/modules/test_escape/test_escape.c:472`: "try to smuggle in something in invalid characters"; `:180-199`: a 128 KiB GB18030 input ending in a lead byte.
  - `src/test/modules/test_escape/test_escape.c:775-794`: an invalidly encoded input that escapes successfully is a failure, with the embedded-NUL edge case stated.
  - Local: area G only.
- **Check:** Parsers and negotiation logic have row-per-case tests that compare full output, including error text; each public escaping function appears in the escaping table with invalid-encoding cases.
- **Applies when:** A library has input parsers, multi-option negotiation, or produces quoted code from untrusted strings.
- **Don't apply when:** The logic has few combinations, or no escaping API is offered.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-005: Make psql's own hidden queries inspectable: echo every internal query under `ECHO_HIDDEN` (with a print-only mode), label each with `addQueryComment` and lay its SQL out on indented lines, and keep the last error result for re-display at full verbosity.

- **Rationale:** Most backslash commands are catalogue queries. Seeing exactly what psql sends, or with `noexec` merely printing it, lets developers and users debug describe output and server-version differences without a debugger; the labels make those queries identifiable in the server log.
- **Evidence:**
  - `src/bin/psql/common.c:670-687`: `PSQLexec` prints `/**** INTERNAL QUERY ****/` (also to the log file) and returns without executing under `PSQL_ECHO_HIDDEN_NOEXEC`.
  - `src/bin/psql/common.c:2620-2632`: `addQueryComment` "The comment will show up in -E output and in the server log".
  - `src/bin/psql/describe.c:64-70`: "try to format the queries to look nice in -E output"; `:86-96`: a label followed by SQL lines each ending `\n` with leading indentation. `addQueryComment` appears on 80 lines of describe.c and at 4 call sites in command.c (for example `src/bin/psql/command.c:6218`).
  - `src/bin/psql/common.c:552-561`: `ClearOrSaveResult` keeps error results "for possible display by \errverbose", applied to "back door" queries too "for debugging's sake"; `src/bin/psql/command.c:1649-1654`: `\errverbose` re-renders it with `PQERRORS_VERBOSE`.
  - `src/bin/psql/common.c:1167-1174`: `-L` logs every user query to the log file.
  - Local: areas D and E only.
- **Check:** Each internal query goes through `PSQLexec` and is preceded by an `addQueryComment` label; an internal query sent by direct `PQexec`, bypassing the echo logic, or SQL built as one long unbroken line, is a violation.
- **Applies when:** A tool generates SQL or RPCs on the user's behalf.
- **Don't apply when:** The tool sends only what the user typed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-006: Exclude flex-generated scanner sections from coverage with `LCOV_EXCL_START`/`LCOV_EXCL_STOP`, keeping the hand-written C after the rules inside coverage.

- **Rationale:** Generated scanner tables and actions inflate the denominator with code nobody writes or tests line by line. Excluding exactly the generated span keeps coverage reports meaningful for the scanner's API functions.
- **Evidence:**
  - `src/fe_utils/psqlscan.l:45` and `:959`: `/* LCOV_EXCL_START */` in the definitions prologue, `/* LCOV_EXCL_STOP */` right after the closing `%%` at `:957`, before the hand-written helpers.
  - `src/bin/psql/psqlscanslash.l:60` and `:469`: the same bracketing around the rules ending at `:467`.
  - Search: both in-scope `.l` files carry the markers (as do all 11 `.l` files in the tree).
  - Local: area D only.
- **Check:** Generated regions in coverage-instrumented sources are bracketed, and the STOP marker comes before hand-written functions. A violation is an unbracketed generated region, or a STOP at end of file that hides the API functions.
- **Applies when:** Coverage is measured on files mixing generated and hand-written code.
- **Don't apply when:** Generated code is in separate files that can be excluded by path.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### PGCLIENT-TST-007: Test terminal-only features through a pty-driven TAP session, skipping the whole file with a stated reason when the build or platform lacks what the test needs.

- **Rationale:** Tab completion and pager choice happen only on a terminal, so driving a real pty is the only faithful test; skipping cleanly keeps the suite green on builds without readline or `IO::Pty`.
- **Evidence:**
  - `src/bin/psql/t/010_tab_completion.pl:15`, `:24`, `:32`: `plan skip_all` without readline, with `SKIP_READLINE_TESTS`, or without `IO::Pty`; `:82`: `interactive_psql` session with a history file in the test log directory; `:86-103`: `check_completion`, dumping the actual output on failure (49 calls).
  - `src/bin/psql/t/030_pager.pl:17`, `:32`: the `IO::Pty` skip plus a check that `wc -l` behaves; `:36`: `PSQL_PAGER="wc -l"` so the test can see whether the pager ran; `:75`: `interactive_psql`.
  - Local: area G only.
- **Check:** Terminal-only behaviour has a pty test; missing prerequisites lead to `skip_all` with a reason, not a failure.
- **Applies when:** Code behaves differently on a tty.
- **Don't apply when:** The feature can be tested through pipes.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-TST-008: Give rarely taken alternative paths a compile-time debugging switch that routes ordinary calls through them, so the whole existing test suite exercises them.

- **Rationale:** Rare paths (the non-recursive JSON parser, partial-write retries) would otherwise be reached only by targeted tests, if at all; forcing them on lets every regression test check them.
- **Evidence:**
  - `src/common/jsonapi.c:738-756`: "If FORCE_JSON_PSTACK is defined then the routine will call the non-recursive JSON parser. This is a useful way to validate that it's doing the right thing", naming the expected regression differences.
  - `src/include/pg_config_manual.h:225-237`: the switch documented, commented out, in the block of "symbols ... for enabling debugging code, not for controlling user-visible features".
  - `src/common/file_utils.c:679-681`: `#ifdef SIMULATE_SHORT_WRITE` caps each `pg_pwritev` at 4096 bytes so the short-write loop runs.
  - Local: area F only (2 switches in scope).
- **Check:** Code with a fallback or partial-completion path that normal inputs seldom trigger has a switch that forces it, with a comment on how to use it. A violation is a retry loop or fallback parser that no test configuration can reach.
- **Applies when:** Code has fallback or partial-completion paths that ordinary inputs seldom trigger.
- **Don't apply when:** The path can be reached simply through a test input.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-009: Begin every Perl test file with the copyright line, `use strict;` and `use warnings FATAL => 'all';`, and end every TAP script with `done_testing();`.

- **Rationale:** Fatal warnings turn Perl slips (undefined values, typos) into test failures instead of silent passes; `done_testing` guards against a script dying halfway and reporting success.
- **Evidence:**
  - `src/interfaces/libpq/t/001_uri.pl:1-3`, `:288`.
  - `src/bin/psql/t/001_basic.pl:2-5`, `:580`.
  - `src/test/ssl/t/SSL/Server.pm:2`, `:66-67` (a module: pragmas, no `done_testing`).
  - `src/test/modules/test_escape/t/001_test_escape.pl:1-3`, `:53`.
  - Search: all 30 `.pl`/`.pm` files under the area's test directories have the copyright line in the first three lines and both pragmas; all 28 `t/*.pl` scripts call `done_testing()`.
  - Local: area G only.
- **Check:** grep each Perl test file for the copyright line, the two pragmas and (for scripts) `done_testing`.
- **Applies when:** Writing Perl test code.
- **Don't apply when:** Never, for Perl.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-TST-010: In every Perl test helper that makes assertions, raise `$Test::Builder::Level` by one, so failures are reported at the caller's line.

- **Rationale:** Without it every failure points into the helper body, which is the same for all cases.
- **Evidence:**
  - `src/interfaces/libpq/t/001_uri.pl:257`; `src/interfaces/libpq/t/005_negotiate_encryption.pl:610`, `:647`.
  - `src/bin/psql/t/001_basic.pl:19`, `:35`; `src/bin/psql/t/010_tab_completion.pl:91`, `:109`, `:121`; `src/bin/psql/t/030_pager.pl:91`.
  - `src/test/authentication/t/001_password.pl:45`.
  - `src/test/modules/test_json_parser/t/002_inline.pl:20`.
  - Search: 14 of the 16 asserting helpers in the area's test files do it; the exceptions are `slurp_file_eval` (`src/test/modules/libpq_pipeline/t/001_libpq_pipeline.pl:88-99`, which calls `fail`) and `SSL::Server::switch_server_cert` (`src/test/ssl/t/SSL/Server.pm:318-326`, which calls `ok`). The shared `connect_fails`/`connect_ok` in `src/test/perl/PostgreSQL/Test/Cluster.pm` do the same.
  - Local: area G only.
- **Check:** Every `sub` that calls `ok`/`is`/`like`/`connect_ok` and the like starts with `local $Test::Builder::Level = $Test::Builder::Level + 1;`.
- **Applies when:** Using Test::More or a harness with a similar caller-level mechanism.
- **Don't apply when:** The helper makes no assertions.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-TST-011: Drive tests from tables of inputs and expected outputs with one assertion per row, and expand cross products mechanically so that a combination without an expectation fails.

- **Rationale:** Tables make coverage visible and new cases cheap; the negotiation test treats an unlisted combination as a failure, so adding an option value forces someone to decide its expected outcome.
- **Evidence:**
  - `src/interfaces/libpq/t/001_uri.pl:14-252`: rows of input, expected stdout, expected stderr and optional environment; `:278-280`: one `is_deeply` per row "so there's one test result for each test above".
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:608-641`: `test_matrix` over user x gssencmode x sslmode x sslnegotiation; `:628-632`: a missing key becomes the expectation `"<line missing from expected output table>"`.
  - `src/test/modules/test_escape/test_escape.c:870-875`: every test vector through every escaping function.
  - `src/bin/psql/t/010_tab_completion.pl:309-324`: one loop over the four `COMP_KEYWORD_CASE` values.
  - Local: area G only.
- **Check:** Repeated test logic with varying data is a table plus a loop; full matrices check that every cell has an expectation.
- **Applies when:** Behaviour depends on combinations of options.
- **Don't apply when:** Cases differ in procedure, not only in data.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-012: Assert a program run's exit status, stderr and stdout as separate checks: on success, status zero, empty stderr and the expected output; on failure, non-zero status and the expected stderr.

- **Rationale:** A command can print the right thing and still fail, or succeed while warning; separate assertions show which part went wrong.
- **Evidence:**
  - `src/bin/psql/t/001_basic.pl:25-27`: `psql_like` checks exit code 0, no stderr, stdout matches; `:45-46`: `psql_fails_like` checks a non-zero exit and the stderr text.
  - `src/test/modules/test_json_parser/t/001_test_json_parser_incremental.pl:35-36`: stdout matches `SUCCESS` and stderr is empty for each chunk size.
  - `src/test/modules/test_escape/t/001_test_escape.pl:25-26`: the driver's status and empty stderr, before its stdout is parsed.
  - `src/interfaces/libpq/t/001_uri.pl:267-280`: exit, stdout and stderr compared together but reported per field by `is_deeply`.
  - Local: area G only.
- **Check:** After each `run`/`psql` call, stderr is checked (usually for emptiness) as well as output and status.
- **Applies when:** Tests run command-line programs.
- **Don't apply when:** Stderr carries unrelated noise (then match it explicitly).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-TST-013: Synchronise with the server by polling observable state (pg_stat_activity, log offsets, query results), never by fixed sleeps, and size deliberately long waits from `PG_TEST_TIMEOUT_DEFAULT`.

- **Rationale:** Fixed sleeps are either too short on a slow buildfarm animal or waste time on a fast one; polling for the exact state the next step needs is both fast and robust, and a long-running query to be cancelled lasts as long as the configured test timeout.
- **Evidence:**
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:166-213`: `wait_for_connection_state` polls `pg_stat_activity` every 10 ms; `:216-243`: waits for idle before sending and for the `PgSleep` wait event before cancelling; `:231-233`: the `pg_sleep` length from `PG_TEST_TIMEOUT_DEFAULT`.
  - `src/bin/psql/t/020_cancel.pl:33-38`: `pg_sleep($timeout_default)` and `poll_query_until` on pg_stat_activity before sending SIGINT.
  - `src/test/authentication/t/007_pre_auth.pl:54-64`, `:73-81`: loops until the backend shows the wait event, then until it is idle.
  - `src/bin/psql/t/001_basic.pl:492`, `:502`: records `-s $node->logfile` and calls `wait_for_log` from that offset.
  - Search: all 3 sleep calls in the area's test files (`libpq_pipeline.c:210`, `007_pre_auth.pl:63`, `:81`) sit inside loops that re-check a condition.
  - Local: area G only.
- **Check:** `sleep`/`usleep` in tests occurs only inside loops that re-check a condition.
- **Applies when:** Tests coordinate with asynchronous processes.
- **Don't apply when:** Never.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-014: Verify client protocol behaviour from the server's log as well as the client's result, reading only log lines written since the step began.

- **Rationale:** Two clients can reach the same outcome by different paths (an extra reconnect, SSL and GSSAPI tried in the wrong order); the server log records the path. Reading from a saved offset keeps earlier steps from matching.
- **Evidence:**
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:109-112`: `log_connections` and `trace_connection_negotiation = on`, "Capturing the EVENTS that occur during tests requires these settings"; `:663`: saves `-s $node->logfile`; `:686-688`: reads from it and parses the events; `:795`: `parse_log_events` maps log lines to events.
  - `src/interfaces/libpq/t/003_load_balance_host_list.pl:41`: `log_like` proves which node was chosen; `:54-59`: counts of statements in each node's log.
  - `src/test/authentication/t/001_password.pl:102-111`: `log_like`/`log_unlike` on the connection-logging lines.
  - `src/test/ssl/t/001_ssltests.pl:757-763`: certificate authorization checked by the identity in the server log.
  - `src/test/perl/PostgreSQL/Test/Cluster.pm` `connect_fails`/`log_check`: the shared helpers record the log size before connecting and slurp from that offset.
  - Local: area G only.
- **Check:** Tests of connection logic assert on server-side records; log reads start at a recorded position.
- **Applies when:** The client's visible outcome under-determines its behaviour.
- **Don't apply when:** The server cannot log the relevant events.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-015: Compare deterministic output byte for byte against checked-in expected files, and keep the recipe that regenerates committed fixtures beside them.

- **Rationale:** Golden files catch any change in message order or content, including ones nobody thought to assert. Fixtures that are costly or nondeterministic to make (certificates, reference traces) are committed, with the generating recipe next to them.
- **Evidence:**
  - `src/test/modules/libpq_pipeline/t/001_libpq_pipeline.pl:39-41`, `:47-49`, `:61-71`: selected tests write a trace that `eq_or_diff` compares with `traces/<test>.trace`; `src/test/modules/libpq_pipeline/traces/simple_pipeline.trace:1-12`: a whole protocol exchange.
  - `src/test/modules/libpq_pipeline/README:29-38`: only for tests whose message order is deterministic; generate the reference with `-t`, then run "make check" "a few times to verify that the trace output actually is stable".
  - `src/test/modules/test_json_parser/t/003_test_semantic.pl:40-46`: `diff -u` against the expected `tiny.out`.
  - `src/test/modules/test_saslprep/expected/test_saslprep.out:4-8`: pg_regress expected output.
  - `src/test/ssl/sslfiles.mk:19-23`: how to add a certificate; `:87-91`: "Usually we just use the ones that are committed to the tree without rebuilding them."
  - `src/test/ssl/README:90-95`: `make sslfiles` and `make sslfiles-clean` regenerate the committed keys and certificates.
  - Local: area G only.
- **Check:** Expected files exist for each golden-compared case and contain no timestamps, OIDs or source locations; every committed generated fixture has a documented generator in the tree.
- **Applies when:** Output is deterministic and its exact form matters.
- **Don't apply when:** Output order depends on timing.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-016: On failure, identify the case and show the actual value: put the varying parameters in the test name, dump the actual output escaped or as a unified diff, and print status codes by name.

- **Rationale:** A failure report must be enough to diagnose a buildfarm run without reproducing it, and in a loop a fixed test name would make failures indistinguishable.
- **Evidence:**
  - `src/bin/psql/t/010_tab_completion.pl:97-101`; `src/bin/psql/t/030_pager.pl:97-101`: `Data::Dumper` with `Useqq` dumps the pty output when it does not match.
  - `src/test/modules/libpq_pipeline/t/001_libpq_pipeline.pl:10-21`: `Test::Differences` unified diff if available, else `is`.
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:651`: connection string and expected events in the test name; `:692-693`: `or diag("$stderr")`.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:73`: `pg_fatal` passes `__LINE__`; `:104-108`: `PQresStatus` names for actual and expected status.
  - `src/test/modules/test_escape/test_escape.c:555-560`: `TOSTR_CASE` prints scan results by name; `src/test/modules/test_saslprep/test_saslprep.c:26-48`: status to text.
  - `src/test/modules/test_escape/test_escape.c:99-116`: newlines, NULs and non-printable bytes shown as `\n`, `\0`, `\xNN` (its header comment admits the format is not fully unambiguous).
  - `src/interfaces/libpq/t/001_uri.pl:280`: the URI is the test name; `src/test/modules/test_json_parser/t/001_test_json_parser_incremental.pl:35`: `"chunk size $size: ..."`; `src/test/authentication/t/001_password.pl:51-52`: method and connection string; `src/bin/psql/t/001_basic.pl:25-27`: each sub-assertion prefixed with the case name.
  - Local: area G only.
- **Check:** No two assertions produced by one loop share a name; assertions on strings and statuses print the actual value, escaped if binary, and enum values by name.
- **Applies when:** Always.
- **Don't apply when:** Never.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### PGCLIENT-TST-017: When a C driver runs many sub-cases in one process, give its output a fixed machine-splittable grammar (TAP lines, or NUL-separated runs) and have the Perl wrapper parse it strictly, failing on anything it cannot map.

- **Rationale:** Hundreds of per-vector results become individual TAP results with their own names, and the strict parse stops stray output from being silently ignored.
- **Evidence:**
  - `src/test/modules/test_escape/test_escape.c:143-148`: prints `ok N - name: sub: result`; `:965-966`: failure count and plan line.
  - `src/test/modules/test_escape/t/001_test_escape.pl:28-50`: maps `ok`/`not ok`/`#` lines to TAP and calls `BAIL_OUT("no unmapped lines, got $line")` on anything else.
  - `src/test/modules/test_json_parser/test_json_parser_incremental.c:214-215`, `:224-232`: prints `SUCCESS!`, and in `-r` mode separates runs with NUL bytes; `src/test/modules/test_json_parser/t/002_inline.pl:35-46`: unpacks on them and checks the count.
  - Local: area G only.
- **Check:** Driver output has a fixed grammar and the wrapper fails on anything outside it.
- **Applies when:** A compiled driver runs many sub-cases in one process.
- **Don't apply when:** The driver runs one case and the exit status suffices.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-018: Run the same driver against every build flavour and protocol version the code supports.

- **Rationale:** Code paths differ between the static and shared-library builds of the JSON parser and between protocol 3.0 and 3.2; one run would test only one of them.
- **Evidence:**
  - `src/test/modules/test_json_parser/meson.build:21-31`: a second executable built against the shared-library flavour with `-DJSONAPI_SHLIB_ALLOC`.
  - `src/test/modules/test_json_parser/t/001_test_json_parser_incremental.pl:16-20`: the script loops over both executables, with and without `-o`; the same list in `002_inline.pl:70-74` and `003_test_semantic.pl:19-23`.
  - `src/test/modules/libpq_pipeline/t/001_libpq_pipeline.pl:53-57`, `:77-81`: all tests with `max_protocol_version=latest`, and cancel again with `3.0`.
  - `src/test/modules/libpq_pipeline/libpq_pipeline.c:1367-1480`: each `max_protocol_version` value, including the invalid `3.1`.
  - Local: area G only.
- **Check:** Every build or protocol variant has at least one test run.
- **Applies when:** The code ships in several flavours or speaks several protocol versions.
- **Don't apply when:** There is one flavour.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-019: Drive server-side failures that clients must survive through injection points, guarded by a check that the extension is installed.

- **Rationale:** A backend that dies during SSL startup or hangs before authentication cannot be produced reliably otherwise, and the client's retry and fallback logic needs exactly that.
- **Evidence:**
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:152-155`: `check_extension('injection_points')`; `:324-353`: errors injected at `backend-initialize` and `backend-ssl-startup`, with expected client events such as `connect, sslaccept, backenderror, reconnect, authok -> plain`.
  - `src/test/authentication/t/007_pre_auth.pl:36-39`: skip if the extension is absent; `:45`: attach `init-pre-auth`.
  - Local: area G only.
- **Check:** Fault injection is conditional on the extension; the test asserts the client's recovery path.
- **Applies when:** The server offers injection points and client recovery is under test.
- **Don't apply when:** The failure can be produced by configuration alone.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### PGCLIENT-TST-020: Use reserved test names and addresses for hosts, and connect by `hostaddr` to loopback while presenting the test name, so TLS name checks run without DNS.

- **Rationale:** Names under `.test` and `example.com` and addresses in 192.0.2.0/24 can never belong to a real host; separating the presented name from the routing address lets a test check certificate matching against any name.
- **Evidence:**
  - `src/test/ssl/t/001_ssltests.pl:42-46`: `$SERVERHOSTADDR = '127.0.0.1'`, with the comment that the certificate is for a test domain; `:62`: `hostaddr=$SERVERHOSTADDR host=common-name.pg-ssltest.test`; `:383`: `host=192.0.2.1`. The same `$SERVERHOSTADDR` in all four `src/test/ssl/t/*.pl` scripts.
  - `src/test/ssl/conf/server-cn-and-alt-names.config:16`, `:24-25`: certificate names under `pg-ssltest.test`.
  - `src/interfaces/libpq/t/005_negotiate_encryption.pl:99-100`, `:655`: `enc-test-localhost.postgresql.example.com` with `hostaddr=127.0.0.1`.
  - Local: area G only.
- **Check:** No real domain names or routable addresses appear in test configuration.
- **Applies when:** Tests involve host names, certificates or addresses.
- **Don't apply when:** Never.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language
