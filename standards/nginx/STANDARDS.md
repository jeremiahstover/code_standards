# nginx standards

| | |
|---|---|
| Codebase | nginx ([source](https://github.com/nginx/nginx)) |
| Version | 1.31.12 (development) |
| Commit | `b4cf1d277` (2026-12-17) |
| Extracted | 2026-12-19 |
| Scope | nginx's core, not its extensions, on Linux: the core runtime and data structures, the event framework with the epoll method, the Unix/Linux layer, the HTTP framework and request path (the files directly in `src/http/`), and the build system. Left out: the extension modules in `src/http/modules/`, HTTP/2 and HTTP/3, QUIC, stream, mail, SSL/OpenSSL code, Windows, the other operating systems and the other event methods. Rules describe how the core is normally written, not its edge cases. |
| Areas | A core runtime: `nginx.c`, `ngx_cycle.c`, `ngx_conf_file.c`, `ngx_module.c`, `ngx_log.c`, `ngx_times.c`, `ngx_connection.c`, `ngx_shmtx.c`, `ngx_slab.c`, `ngx_thread_pool.c`, `ngx_file.c` and their headers · B data structures and memory: `ngx_palloc.c`, `ngx_array.c`, `ngx_list.c`, `ngx_queue.c`, `ngx_rbtree.c`, `ngx_radix_tree.c`, `ngx_hash.c`, `ngx_buf.c`, `ngx_output_chain.c`, `ngx_string.c`, `ngx_parse.c`, `ngx_inet.c`, `ngx_regex.c`, `ngx_proxy_protocol.c`, `os/unix/ngx_alloc.c` · C events: `src/event/` (accept, connect, timers, posted events, pipe, UDP), `ngx_epoll_module.c`, `ngx_resolver.c` · D Unix/Linux layer: `src/os/unix/` (processes, signals, files, sockets, I/O chains, shared memory, time, threads) · E HTTP framework: `ngx_http.c`, `ngx_http_config.h`, `ngx_http_core_module.c`, `ngx_http_variables.c`, `ngx_http_script.c` · F HTTP request path: `ngx_http_request.c`, `ngx_http_parse.c`, `ngx_http_request_body.c`, the core header, write, copy and postpone filters, `ngx_http_special_response.c`, `ngx_http_upstream.c`, `ngx_http_upstream_round_robin.c` · G build and checks: `auto/`, `.github/`, `misc/`, `conf/`, `CONTRIBUTING.md`. Source files are under `src/core/` unless named otherwise. |
| Sampled | `ngx_resolver.c` read for its public entry points, response parsing, timers and cleanup; `ngx_http_upstream.c` read for request start, connect, send, header processing, finalize and cleanup; `ngx_http_file_cache.c` and `ngx_open_file_cache.c` read in part; `auto/modules` read with its repeated per-module stanzas filtered out. Every claim about "all" or "every" rests on a search across the in-scope tree. |
| Tests | nginx keeps its test suite in a separate repository, which was not read. Testing rules come from the debug and checking support built into the code and the build. |
| Rules | 126 (core: 98, local: 28) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the nginx source root, and each was opened in the source and confirmed while the set was merged.
A rule is core when its checked evidence spans at least three of the seven areas above.

## Character of the codebase

nginx is a long-running, event-driven server that hosts modules, and it is written to look as if
one person wrote every line. Most of its rules serve one of three aims: never stop serving, keep
memory and time costs predictable, and keep the code uniform enough to read anywhere at a glance.

- **Everything is a module, configured once.** Each subsystem is an `ngx_module_t` with a static
  directive table and a typed context. Directives bind to struct fields through `offsetof`, unset
  fields carry typed sentinels, and defaults are applied in merge hooks. Configuration is an
  immutable cycle rebuilt on every reload, validated completely before any request sees it, and
  precompiled into indices and flat handler arrays.
- **Pools, not frees.** Memory comes from a pool owned by the cycle, connection or request and is
  released by destroying the pool. Non-memory resources ride on pool cleanup handlers. Small
  objects are recycled through free lists, and output is sized in a first pass and written in a
  second.
- **Never crash on a broken invariant.** There is no `assert` anywhere. An impossible state is
  logged at ALERT with the offending values, passed to a configurable debug hook, and then
  recovered from or failed. Every allocation is NULL-tested on the next line, and every failure is
  logged once, where it happens, at a level chosen by who is at fault.
- **One event loop, no blocking.** Handlers consume until `NGX_AGAIN`, then re-arm an event and a
  timer. Readiness is tracked on the event so the kernel is not asked needlessly, time comes from
  a clock cached once per loop, and slow work goes to a thread pool through a call that is made
  twice.
- **A uniform house style.** Every file opens the same way, every static function has a prototype
  at the top, locals are declared first in one aligned column, every body is braced, lines stay
  within 80 columns, comments are `/* */` only, and recurring objects have the same one- or
  two-letter names everywhere. The style is kept by review and imitation, not by a checker.
- **Portability through the build.** A shell-script configure probes each capability by compiling
  test programs. Code tests the resulting `NGX_HAVE_*` macros, never OS names, in the parenthesised
  form `#if (NGX_X)`. A missing feature becomes a same-named stub, and its directive still parses
  and reports that it is unsupported.
- **Debug builds see everything, release builds pay nothing.** Debug logging takes an argument
  count in its name and a subsystem mask, and compiles away without `--with-debug`. Debug-only
  code adds visibility and never changes behaviour.

## Using this set in an audit

- **Core** rules hold across nginx's core and reflect its general convictions. **Local** rules
  belong to one area (the HTTP request path, the OS layer, the build). They are just as
  deliberate, but apply only where the target has a matching part.
- The set covers the core on Linux. Silence on extension modules, HTTP/2 and HTTP/3, SSL or other
  platforms means those parts were not read, not that nginx has no rules for them.
- Read **Applies when** and **Don't apply when** before recommending a rule. Several practices only
  work together: bare statement macros without `do { } while (0)` are safe only because every body
  is braced, and pool allocation without frees only pays off where object lifetimes nest.
  Recommend them together, or recommend the idea behind them.
- Most rules are practised rather than stated: nginx's development guide lives outside the
  repository and was not read, so the code is the evidence.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (73 rules)
  apply to PHP or Python code, `C-family` (47) to systems languages, and `C-specific` (6) only to C.
- Exceptions nginx itself makes are recorded inside each rule, under Check or Evidence. A target is
  not held to a stricter standard than nginx keeps.
- nginx is released under a BSD-style licence, and every source file opens with a copyright block.
  Don't recommend copying that header or any licence grant into code that has a different owner or
  licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| NGINX-MOD-001 | Start every `.c` file with `#include <ngx_config.h>` then `#include <ngx_core.h>` (then the subsystem's umbrella header), take shared declarations through the umbrella headers, include system headers only from the per-OS config header, and guard every header with `_NGX_<NAME>_H_INCLUDED_` and an `#endif` that repeats the name in a comment. | core |
| NGINX-MOD-002 | Declare every file-static function in one prototype block at the top of the file, after the includes and any file-local types, before the data and the first definition. | core |
| NGINX-MOD-003 | Make every subsystem and component an `ngx_module_t` built the same way: a static directive table ending in `ngx_null_command` (when it has directives), a static context struct of the module type's hook struct, and a module record opened by `NGX_MODULE_V1` and closed by `NGX_MODULE_V1_PADDING`; export only the module record. | core |
| NGINX-MOD-004 | Let a module attach to HTTP request processing only from its postconfiguration hook, by pushing a handler onto a phase array or by splicing itself onto the head of a filter chain while saving the old head in a file-static `next` pointer that it calls to pass work on. | local |
| NGINX-MOD-005 | Put a replaceable backend (event method, OS I/O primitives, balancing method, protocol variant) behind a struct of function pointers held in one global or context field, filled with defaults and overwritten once at init, and call it through that struct (often via function-like macros), never through a switch on a type. | core |
| NGINX-MOD-006 | Put operating-system differences behind one declared interface, with one config header and one implementation file per OS, both chosen at build time, so portable code never tests which OS it runs on. | core |
| NGINX-MOD-007 | Put only short hot-path helpers (under about 40 lines) in headers, as `static ngx_inline` functions, and keep every other function in a `.c` file. | core |
| NGINX-MOD-008 | In the build, name every source and header file explicitly (no globbing or scanning), describe every module with one fixed set of variables passed to one registration script, and state module and filter order explicitly, with a comment where order matters. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| NGINX-NAM-001 | Prefix every global identifier with `ngx_` (macros and constants `NGX_`) plus the subsystem stem where there is one (`ngx_http_`, `ngx_event_`), mark the kind with a suffix (`_t` typedef, `_s` struct tag with the same stem, `_pt` function-pointer type, `_e` enum type), and re-export system constants under the prefix. | core |
| NGINX-NAM-002 | Pair every wrapper over a system or library call with a `<wrapper>_n` string macro naming the call it really makes, and build that wrapper's failure messages from the macro (`ngx_open_file_n " \"%s\" failed"`). | core |
| NGINX-NAM-003 | Give each recurring object type the same short local name everywhere: `c` connection, `r` request, `u` upstream, `rev`/`wev` read and write events, `b` buffer, `cl` chain link, `cf` configuration context, `rc` status, `rv` directive result, and `clcf`/`cscf`/`cmcf` (module letters plus `lcf`/`scf`/`mcf`) for configuration structs. | core |
| NGINX-NAM-004 | Name configure results by capability (`NGX_HAVE_<CAPABILITY>` for detected features, `NGX_HAVE_<PATH>_H` for headers, `NGX_<SUBSYSTEM>[_<FEATURE>]` for build choices), and in the configure scripts keep state that crosses scripts in upper-case variables and each helper's inputs and outputs in lower-case `ngx_` variables. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| NGINX-API-001 | Return an `ngx_int_t` from the fixed status set (`NGX_OK`, `NGX_ERROR`, `NGX_AGAIN`, `NGX_BUSY`, `NGX_DONE`, `NGX_DECLINED`, `NGX_ABORT`), give each code one meaning, and test it by equality with the named constant; return NULL from pointer functions, `NGX_CHAIN_ERROR` from chain senders, and a byte count or `NGX_ERROR`/`NGX_AGAIN` from I/O calls. | core |
| NGINX-API-002 | Return `NGX_DECLINED` for "absent, invalid input or not applicable" and keep `NGX_ERROR` for failures of the server itself (allocation, system call); let HTTP statuses (>= 100) travel in the same `ngx_int_t` channel, and have variable getters report absence as success with `not_found = 1`. | core |
| NGINX-API-003 | Write directive handlers as `char *handler(ngx_conf_t *cf, ngx_command_t *cmd, void *conf)` returning `NGX_CONF_OK`, `NGX_CONF_ERROR` after logging, or a short static predicate such as `"is duplicate"`, and open the body with a typed alias of `conf` followed by a blank line. | core |
| NGINX-API-004 | Bind directives, variables and known headers to struct fields declaratively, with static tables that pair a generic handler with an `offsetof()` value, so that one handler serves many fields. | core |
| NGINX-API-005 | Hold and pass strings as `ngx_str_t` (length plus `u_char *data`, not NUL-terminated) or as pointer plus length, build literals with `ngx_string()`/`ngx_str_set()`, take literal lengths from `sizeof("lit") - 1`, print them with `%V`, and make a NUL-terminated copy only where a libc or OS call needs one. | core |
| NGINX-API-006 | Write output helpers to take the destination start (plus a `last` bound or size when the space is not known in advance) and return the pointer just past what they wrote. | core |
| NGINX-API-007 | Build variable-length output in two passes: compute the exact length from the same conditions the writer will use (or by calling the encoder with a NULL destination), allocate once, then fill. | core |
| NGINX-API-008 | Give each container a `_create` that allocates the header from a pool and calls an inline `_init` for storage the caller embeds, both taking the pool, the initial count and the element size, and embed containers in their owning struct with `_init` rather than allocating them separately. | core |
| NGINX-API-009 | Make linked structures intrusive: embed `ngx_queue_t` or `ngx_rbtree_node_t` in the element struct, recover the element with `ngx_queue_data`/`ngx_rbtree_data` (an `offsetof` macro) or by placing the node first, and supply tree ordering through an insert-function pointer. | core |
| NGINX-API-010 | Pair every callback with a `void *data` context: objects that fire callbacks carry `handler` and `data` fields, and the handler recovers its context from the object it receives. | core |
| NGINX-API-011 | Write event handlers to consume until the call returns `NGX_AGAIN` or the event's `ready` flag drops, then re-arm with `ngx_handle_read_event`/`ngx_handle_write_event` (and a timer); have I/O primitives consult and clear the readiness kept on the event before calling the kernel. | core |
| NGINX-API-012 | Give asynchronous operations one of two fixed shapes: offloaded I/O on an object is one re-entrant function whose first call posts the task and returns `NGX_AGAIN` (or `NGX_DONE`) and whose call after completion returns the result, with the task allocated once and kept on the object; a shared cancellable lookup is `start` / submit / `done`, with `done` called exactly once whatever state the request is in. | core |
| NGINX-API-013 | Give every helper that can fail the log explicitly, as an argument (usually the last) or as the `log` field of the object it operates on. | core |
| NGINX-API-014 | Pass calls with many options a parameter struct that the caller zeroes with `ngx_memzero` and fills by field name, rather than a long argument list. | core |
| NGINX-API-015 | Keep the version in one header as both an integer and a string, and have tooling and the module loader read it from there. | local |
| NGINX-API-016 | Give every configure option one of the fixed forms `--with-X`, `--without-X`, `--with-X=dynamic`, `--with-X=PATH` or `--X-path=PATH`, list it in `--help`, and reject unknown options. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| NGINX-ERR-001 | Test every allocation on the next statement with `if (p == NULL)` and return the caller's failure value without logging; allocation failure is logged once, inside the lowest-level allocator. | core |
| NGINX-ERR-002 | Log a failure once, where it happens, as `ngx_log_error(level, log, err, "<call>() failed ...")` with errno saved into a local `err` first, the wrapper's `_n` name for wrapped calls, and the object quoted; callers pass the status up without logging again. | core |
| NGINX-ERR-003 | Choose the log level by who is at fault: EMERG for configuration and fatal startup, ALERT for broken invariants and unexpected system failures, CRIT for resource exhaustion and file I/O failures, ERR for request, limit and upstream failures, INFO for peer-caused network and protocol errors, debug for EAGAIN/EINTR. | core |
| NGINX-ERR-004 | In a function that holds resources or saved state, leave failure paths through `goto` to a named label at the end (`failed:`, `done:`) that releases everything in one place. | core |
| NGINX-ERR-005 | Classify the result of a non-blocking socket call the same way everywhere: EAGAIN means "not ready" (debug log, clear `ready`, return `NGX_AGAIN` or go back to the event loop), EINTR is retried, and anything else is an error. | core |
| NGINX-ERR-006 | Log failures that do not change the outcome and carry on: cleanup failures (close, munmap, attribute destroy) are logged without altering the result, failed optional settings carry a `", ignored"` suffix, and deliberately ignored return values carry a `(void)` cast. | core |
| NGINX-ERR-007 | When a forked worker cannot initialise, log the failure, mark the spot with `/* fatal */` and `exit(2)`; the master treats exit code 2 as "do not respawn". | local |
| NGINX-ERR-008 | Library-level parsers and compilers return the error text through a field of their request struct and leave logging to the caller. | local |
| NGINX-ERR-009 | Report configuration errors with `ngx_conf_log_error(NGX_LOG_EMERG, cf, 0, ...)`, quoting user input as `\"%V\"`, then return `NGX_CONF_ERROR`; report tolerated problems at `NGX_LOG_WARN` and carry on. | core |
| NGINX-ERR-010 | Give every log message its context through `log->action` (a gerund phrase set at each phase change) and a log handler that appends the object's identity, so call sites need not format it. | core |
| NGINX-ERR-011 | End request handling only through the teardown entry points: `ngx_http_finalize_request(r, rc)` for every normal or error outcome, `ngx_http_close_request(r, rc)` for hard failures, `ngx_http_close_connection(c)` before a request exists. | local |
| NGINX-ERR-012 | Configure stops with `exit 1` and a message naming the missing prerequisite and the ways to resolve it, and keeps accepting deprecated options with warnings printed after the summary. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| NGINX-MEM-001 | Allocate from a pool owned by the object whose lifetime the memory shares (cycle, connection, request, `cf->temp_pool` for parse-time scratch), passed explicitly; never free pool memory piece by piece, release it by destroying the pool. | core |
| NGINX-MEM-002 | Tie non-memory resources to a pool or request with a cleanup entry (`ngx_pool_cleanup_add`, `ngx_http_cleanup_add`) reserved before the resource is acquired, set `handler` and `data` once the resource exists, and disarm the entry by clearing its handler when the owner releases the resource normally. | core |
| NGINX-MEM-003 | Choose the pool allocator by what is stored: `ngx_pnalloc` (unaligned) for string data, `ngx_palloc` for structs and I/O buffers, `ngx_pcalloc` where zeroed memory is relied on. | core |
| NGINX-MEM-004 | After a zeroing allocation assign only the fields whose initial value is not zero (`-1` or `NGX_CONF_UNSET` for "unknown"), and where the zero defaults matter list them in a `set by ngx_pcalloc():` comment. | core |
| NGINX-MEM-005 | Recycle small fixed-size objects through free lists instead of freeing them: chain links through `pool->chain`, buffers through `free`/`busy` chains keyed by an owner `tag`, preallocated connections and events through `free_connections`, tree nodes through a per-tree list. | core |
| NGINX-MEM-006 | Use the heap (`ngx_alloc`/`ngx_free`) only for scratch memory freed on every exit of the same function or for memory that outlives every pool, route a long-lived subsystem's heap objects through its own wrapper family, and call raw `malloc` only before nginx's facilities exist. | core |
| NGINX-MEM-007 | Size allocations and zeroing with `sizeof(<type name>)`, not `sizeof(*ptr)`. | core |
| NGINX-MEM-008 | On hot I/O paths use fixed stack or static arrays (iovecs of `NGX_IOVS_PREALLOCATE`, receive and discard buffers, event batches); when an array fills, stop, process what is there and loop. | core |
| NGINX-MEM-009 | Keep a reference count on the main request (`count`, plus `blocked` for in-flight file I/O): every pending asynchronous operation raises it, every completion path lowers it through `ngx_http_close_request`, and the request is freed only when both are zero. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| NGINX-TYP-001 | Choose integer types by meaning from nginx's own typedefs (`ngx_int_t` for status and signed values, `ngx_uint_t` for counts, indices and boolean parameters, `ngx_msec_t` for timers, `ngx_flag_t` for on/off directives, `u_char` for bytes, `size_t` for in-memory sizes, `off_t` for file and body lengths), use plain `int` only where a system interface defines it, and give every OS-supplied type an `ngx_` typedef. | core |
| NGINX-TYP-002 | Store boolean and small-range state as `unsigned name:N;` bit-fields grouped together, naming the enum in a comment on an enum-valued field; a flag that must be a full word is declared `ngx_uint_t` with the intended bit-field written in a trailing comment. | core |
| NGINX-TYP-003 | Express "unset" or "none" with a typed sentinel of the field's own type (`NGX_CONF_UNSET*`, `(ngx_socket_t) -1`, `(ngx_uint_t) -1`, `(void *) -1`, `NGX_TIMER_INFINITE`) instead of a separate validity flag. | core |
| NGINX-TYP-004 | End static tables and pointer lists with a null sentinel entry (`ngx_null_command`, `ngx_null_string`, `ngx_http_null_variable`, a trailing `NULL` or zero entry) and walk them until the sentinel, not to a count. | core |
| NGINX-TYP-005 | Keep structs shared with dynamic modules at one layout across builds: guard build-dependent fields with `\|\| NGX_COMPAT`, reserve spare slots (`NGX_COMPAT_BEGIN(n)`, `spare_hook0-7`, `NGX_MODULE_V1_PADDING`), and refuse at load a module whose build signature differs. | core |
| NGINX-TYP-006 | When one struct must be usable where another type is expected, give it the same leading layout (an embedded node as the first member, or a mirrored prefix), and where the dependency is more than an embedded first-member node, state it in a comment at the field. | core |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| NGINX-MAC-001 | Test build features by value with the macro in parentheses, `#if (NGX_X)`, `#if !(NGX_X)`, `#if (NGX_A \|\| NGX_B)`; use `#ifdef`/`#ifndef` on an `NGX_` macro only to supply a default or to test a string-valued build setting, and `#ifdef`/`defined` for macros from system headers. | core |
| NGINX-MAC-002 | Write statement macros as bare statement sequences without `do { } while (0)` (safe only because every control body is braced), parenthesise an argument wherever it is dereferenced or combined in an expression, and align continuation backslashes in one column at the right margin. | core |
| NGINX-MAC-003 | When a feature is unavailable, keep its wrapper or hook under the same name as a no-op, a constant, or a fallback implementation, so call sites need no `#if`. | core |
| NGINX-MAC-004 | Put an initialisation that only silences a "may be used uninitialized" warning inside `#if (NGX_SUPPRESS_WARN)`. | core |
| NGINX-MAC-005 | Keep disabled or alternative code in place under `#if 0` / `#if 1`, and mark known gaps with `/* STUB */` and `TODO` comments, rather than deleting it or commenting it out. | core |
| NGINX-MAC-006 | Emit every generated configuration macro inside `#ifndef ... #endif`, and supply header defaults for build-derived macros (feature flags, platform values) the same way, so a definition from the command line or a platform header wins. | core |
| NGINX-MAC-007 | Reach per-module configuration and context slots only through accessor macros that index the slot array by the module's index (`ngx_get_conf`, `ngx_event_get_conf`, `ngx_http_get_module_loc_conf`, `ngx_http_conf_get_module_main_conf`, `ngx_http_get_module_ctx`). | core |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| NGINX-PRT-001 | Reach libc and system calls through `ngx_` wrappers, and use the aliased types and constants from the OS layer (`ngx_memcpy`, `ngx_strlen`, `ngx_open_file`, `ngx_socket`/`ngx_socket_n`, `ngx_errno`, `ngx_socket_errno`, `NGX_EAGAIN`). | core |
| NGINX-PRT-002 | Test capabilities (`NGX_HAVE_<FEATURE>`) rather than operating-system names; keep OS-name tests in the OS layer, or for an OS behaviour quirk that no probe can detect. | core |
| NGINX-PRT-003 | Try a compiled-in feature the running kernel may lack, and on `ENOSYS`/`EOPNOTSUPP` record that it is unsupported so later calls take the portable path; stop the build with `#error` when a configuration combination cannot work. | core |
| NGINX-PRT-004 | Keep the configuration syntax the same in every build: a directive or parameter whose feature is compiled out stays registered and reports that it is unsupported, or names the missing dependency, instead of failing as unknown. | core |
| NGINX-PRT-005 | Detect each capability at configure time by compiling, and where presence is not enough running, a minimal program through one generic probe script; measure type sizes and limits into macros that code uses for buffer sizes and overflow guards; log every failed probe with its program and command. | core |
| NGINX-PRT-006 | Give build options that can be switched on automatically a value for "explicitly refused" distinct from "not requested", so automatic enabling never overrides the user. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| NGINX-INV-001 | Do not use `assert`; check impossible states in every build, log them at ALERT with the offending state, call `ngx_debug_point()`, then recover or fail the one operation. | core |
| NGINX-INV-002 | Guard each state change by testing the flag it depends on (`if (ev->timer_set) ngx_del_timer(ev)`), and make send, finalize and close idempotent behind a guard checked first, logging ALERT when the guard shows a call that should not happen twice. | core |
| NGINX-INV-003 | Clear the links of a node removed from a queue or tree so that later use of the stale node fails at once; in the hot queue macro, do this only in `NGX_DEBUG` builds. | local |
| NGINX-INV-004 | Detect stale event notifications for a reused connection slot with an `instance` bit that flips on reuse and travels in the low bit of the kernel's user pointer. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| NGINX-CTL-001 | Declare all locals at the top of the function in one block with the names aligned in one column (`*` attached to the name, hanging left of the column), give them no initialisers except a first group of typed aliases of `void *` arguments set apart by a blank line, and order types roughly shortest first. | core |
| NGINX-CTL-002 | Lay code out with 4-space indentation and no tabs, lines within 80 columns, the return type of a definition on its own line and the name at column 0, and two blank lines between top-level definitions. | core |
| NGINX-CTL-003 | Brace every `if`, `else` and loop body, and when a condition wraps, start each continuation line with the operator and put the opening `{` on its own line. | core |
| NGINX-CTL-004 | Use the fixed statement forms: `for ( ;; )` for infinite loops, `/* void */` to mark empty loop clauses and bodies, `case` labels at the same indent as their `switch`, and a blank line before `} else` that follows a block. | core |
| NGINX-CTL-005 | Use `goto` only to jump forward to a label that names the outcome (`failed`, `done`, `invalid`, `found`, `next`, ...), and backward only to an explicit retry label (`again`, `eintr`); continue an outer loop from an inner search loop with `goto next;` to a `next:` label placed just before the outer loop's `continue;`. | core |
| NGINX-CTL-006 | Write byte parsers as one loop with a `switch` on a function-local `enum` state (`sw_*`), rejecting bad bytes in the state that sees them; when input can arrive in pieces, load the state from the object, save it back with the position, and return `NGX_AGAIN` when the buffer runs out. | core |
| NGINX-CTL-007 | Walk an `ngx_list_t` with the documented part-iteration idiom: one flat `for (i = 0; /* void */ ; i++)` loop that, when `i >= part->nelts`, breaks if `part->next` is NULL or else moves to the next part and resets `i = 0`. | core |
| NGINX-CTL-008 | Shape HTTP connection event handlers for an active request the same way: handle `timedout` (or `c->close`) first, do the work, and end every path with `ngx_http_run_posted_requests(c)`; reading handlers do the work in a `for ( ;; )` loop that `break`s on every outcome. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| NGINX-STA-001 | Treat configuration as an immutable cycle object rebuilt on every reload, committed only after every step succeeds and kept running on the old cycle on failure; reach the current one through the process-wide `volatile ngx_cycle_t *ngx_cycle` only in code that has no context passed in. | core |
| NGINX-STA-002 | Keep process-wide state in `ngx_`-prefixed globals defined in exactly one `.c` file and declared `extern` in that subsystem's header, and keep file-private state `static`. | core |
| NGINX-STA-003 | Share data between worker processes through named shared-memory zones registered at configuration time with `ngx_shared_memory_add(cf, name, size, tag)`, each with an `init(zone, old_data)` callback that handles both a fresh and an inherited zone. | local |
| NGINX-STA-004 | Read time from the cached clock (`ngx_time()`, `ngx_current_msec`, the `ngx_cached_*_time` strings) refreshed once per event-loop iteration, never from a time system call in ordinary code. | core |
| NGINX-STA-005 | Keep per-request module state in the request's context slot (`ngx_http_get_module_ctx`/`ngx_http_set_ctx`), created lazily on first use, never in file-scope variables, and let the framework clear the slots on internal redirects. | local |
| NGINX-STA-006 | In create hooks set every directive field to its type's `NGX_CONF_UNSET*` sentinel, and apply defaults only in the init or merge hook through `ngx_conf_init_*_value` / `ngx_conf_merge_*_value(conf, prev, default)`. | core |
| NGINX-STA-007 | Before invoking a callback that may free or re-enter its object, detach the object from its container and save the next element; after the callback, re-check state instead of trusting earlier pointers. | core |
| NGINX-STA-008 | Represent where a request or connection is in its life by the handler installed in its event pointers (`rev->handler`, `r->read_event_handler`, `r->write_event_handler`, `u->read_event_handler`), advance by assigning the next handler, then call it at once if data may already be buffered. | local |
| NGINX-STA-009 | Let signal handlers only set `sig_atomic_t` flags (plus the signal-safe time update, reaping and logging the process code provides); the main loop tests and clears the flags and does the real work. | core |
| NGINX-STA-010 | Mark where locks would go in currently single-threaded code with `/* lock <name> mutex */` and `/* unlock <name> mutex */` comments, and name helpers that expect the lock held `*_locked`. | local |
| NGINX-STA-011 | Hold the state a third-party callback needs (such as the pool for a library's allocator hook) in file-static variables set immediately before the library call and cleared immediately after it. | local |
| NGINX-STA-012 | Keep code that runs outside the event loop's control on private or static data: thread-pool handlers read and write only their context struct (inputs, then outputs and `err`) and leave error logging to the event-loop side; before the pool is destroyed at exit, copy whatever a signal handler may still use into static storage. | local |
| NGINX-STA-013 | Save the whole parser state by struct assignment (`pcf = *cf;`) before parsing a nested configuration block, change only what the block needs (`ctx`, `cmd_type`, `module_type`), and restore it with `*cf = pcf;` on every path. | core |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| NGINX-LIM-001 | Check every accumulation on input-derived numbers before it happens: digit loops against a precomputed `cutoff = MAX / 10` and `cutlim = MAX % 10`, scaling against `MAX / scale`, sums against `MAX - addend`. | local |
| NGINX-LIM-002 | Parse numbers only with the project's checked parsers (`ngx_atoi`, `ngx_atoof`, `ngx_parse_size`, `ngx_parse_offset`, `ngx_parse_time`), and always test the result for `NGX_ERROR`, plus zero where zero makes no sense. | core |
| NGINX-LIM-003 | Parse untrusted bytes against an explicit end pointer or remaining length, checking that enough bytes remain before each read or fixed-size cast, and never rely on NUL termination. | core |
| NGINX-LIM-004 | Bound every formatted write into a fixed or precomputed buffer: use `ngx_slprintf`/`ngx_snprintf` with an end pointer or size, or size the buffer from worst-case `*_LEN`/`*_STRLEN` constants and `sizeof("literal") - 1`, and where a value pass follows a separate length pass, check remaining space before each write anyway. | core |
| NGINX-LIM-005 | Clamp lengths reported by the kernel or a peer to the buffer actually supplied or to the OS maximum for the call, and bound every copy by its destination. | core |
| NGINX-LIM-006 | Give every client- or remote-controlled resource a configurable or named limit (header count and buffers, body size, chunk overhead, subrequest output, subrequest and redirect depth, DNS pointer and CNAME chains), and cap every loop or recursion whose length input or configuration can drive with a counter that fails cleanly. | core |
| NGINX-LIM-007 | Check a fixed-capacity table before inserting, refusing with an alert that names the limit, and validate every message from another process (length, ancillary data level and type, slot and pid match) before acting on it. | core |
| NGINX-LIM-008 | Reject client requests whose framing or identity is ambiguous instead of picking one interpretation: duplicate singleton headers, duplicate `Host`, `Content-Length` with chunked `Transfer-Encoding`, `Transfer-Encoding` on HTTP/1.0, unknown transfer codings, and `CONNECT` with a body. | local |
| NGINX-LIM-009 | Validate directive values at configuration time (range, non-zero, alignment, cross-field consistency), through the directive handler, a post handler or the merge step, so that runtime code can use the configuration without re-checking it. | core |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| NGINX-PRF-001 | When matching a name against a table of counted strings, compare the lengths first and the bytes only when they are equal. | core |
| NGINX-PRF-002 | Make disabled logging nearly free: test the log level inside the logging macro before the logger is called, compile debug logging out without `NGX_DEBUG`, and guard any costly preparation of log arguments with the same level test. | core |
| NGINX-PRF-003 | Do ASCII case folding and case-insensitive comparison in-house (`ngx_tolower`, `ngx_strcasecmp`, `ngx_strncasecmp`), not with libc's locale-aware functions, and only for 7-bit protocol text. | core |
| NGINX-PRF-004 | Test for the common case first and serve it from a short inline path, entering the general path only when that fails, and say so in a comment when the reason isn't obvious. | core |
| NGINX-PRF-005 | Compute derived values (hash, lowercase name) in the same pass that scans or parses the bytes and carry them with the item so later lookups do not rescan it, and size and align hash buckets and small hot tables to the cache line. | core |
| NGINX-PRF-006 | Resolve names to integer indices at configuration time and use only those indices at request time, and turn configuration into its fastest runtime form (flattened handler arrays, cache-friendly trees, hashes) before serving, dropping the build-time structures. | core |
| NGINX-PRF-007 | Keep system calls on I/O paths to a minimum: merge a buffer into the previous iovec entry when it starts where that entry ended, hold back small writes until enough output has gathered, and prefer the variant that does the job in one call, saying why in a comment where the choice is not obvious. | core |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| NGINX-DOC-001 | Start every source file with one empty line and then the copyright block (`/*`, ` * Copyright (C) <author>`, ` * Copyright (C) Nginx, Inc.`, ` */`), and every configure script with one empty line and the same lines as `#` comments. | core |
| NGINX-DOC-002 | Write comments only as `/* */`: a short phrase on its own line (or as a trailing label), or a block with `/*` and ` */` on their own lines and ` * ` on each line between, set off by blank lines; never use `//`, and write no per-function API doc comments. | core |
| NGINX-DOC-003 | Use comments to say why the code has its shape: a platform workaround names the OS, kernel, libc or compiler (and version) and what it does wrong; an interoperability workaround names the client or server; a configure probe or fallback names the version that introduced the feature or the platform it serves; a non-obvious precondition or invariant is stated where the code depends on it. | core |
| NGINX-DOC-004 | Document a non-obvious encoding, table or usage protocol in a block comment at its definition: format specifiers, bit layouts, tag bits, return-value ranges, iteration recipes, the systems a flag applies to, and algorithm sources. | core |
| NGINX-DOC-005 | Give every slot of a module record and of a multi-slot hook context (HTTP and event module contexts, event action tables) a trailing comment naming the slot, `NULL` slots included. | core |
| NGINX-DOC-006 | After a chain of early returns or branches on a status, mark the remaining implied case with a comment naming it, such as `/* rc == NGX_AGAIN */`, before the code that handles it. | core |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| NGINX-TST-001 | Write debug tracing as `ngx_log_debugN(NGX_LOG_DEBUG_<SUBSYS>, log, err, fmt, ...)` with N equal to the number of format arguments, so it compiles to nothing without `NGX_DEBUG` and is filtered by a subsystem mask at run time; put any other debug-only code, struct member or prototype under `#if (NGX_DEBUG)`, where it adds visibility without changing behaviour; and have handlers and engines log each step they take. | core |
| NGINX-TST-002 | Report a detected internal bug by logging an alert and calling `ngx_debug_point()`, which by the `debug_points` setting ignores it, raises `SIGSTOP` or aborts, and treat sockets left open at graceful worker exit as such a bug. | core |
| NGINX-TST-003 | Provide a configuration test mode (`-t`, `-T`) that runs the real initialisation path and differs from a normal start only in explicit `ngx_test_config` branches that avoid lasting side effects. | local |
| NGINX-TST-004 | Provide compile-time switches, passed only through `--with-cc-opt` and never offered as configure options, that expose the custom allocators and copy wrappers to external memory tools: `NGX_DEBUG_PALLOC` sends every pool allocation to the system allocator, `NGX_DEBUG_MALLOC` junk-fills freed slab memory, and `NGX_MEMCPY_LIMIT` alerts on oversized copies. | local |
| NGINX-TST-005 | Scope debug output to selected clients by raising the debug mask on the per-connection log object, and keep that mask when later code swaps the connection's log destination. | core |
| NGINX-TST-006 | Provide `--test-build-*` switches that compile platform-specific code on hosts without the platform, using stub declarations in the source file, and a stub module that checks the public headers compile as C++. | core |
| NGINX-TST-007 | Provide a single-process mode (`master_process off`) that runs the same module `init_process`/`exit_process` hooks and event loop as a worker, without forking. | core |
| NGINX-TST-008 | Treat compiler warnings as errors in the default build, with only the unused-parameter warning switched off, and apply these flags only when the user has not supplied `CFLAGS`. | local |
| NGINX-TST-009 | Record the configure arguments and the compiler in the binary, and print them with `nginx -V`. | local |
| NGINX-TST-010 | Enforce commit-message form and whitespace with repository checks run on every pull request: a subject of at most 72 characters with a capitalised `Prefix:` and a lower-case first word after it, a blank line, body lines of at most 72 characters, trailers in a final block, and no whitespace errors. | local |
| NGINX-TST-011 | Keep the functional test suite in a separate repository and test the built server as a black box, not with in-tree unit tests. | local |


## MOD: Module structure

### NGINX-MOD-001: Start every `.c` file with `#include <ngx_config.h>` then `#include <ngx_core.h>` (then the subsystem's umbrella header), take shared declarations through the umbrella headers, include system headers only from the per-OS config header, and guard every header with `_NGX_<NAME>_H_INCLUDED_` and an `#endif` that repeats the name in a comment.

- **Rationale:** `ngx_config.h` pulls in the generated `ngx_auto_headers.h` and then the one per-OS
  config header. That header sets feature macros such as `_GNU_SOURCE` and `_FILE_OFFSET_BITS 64`
  before any system header is seen, so the ABI (for example a 64-bit `off_t`) is fixed the same way in
  every unit. `ngx_core.h` forward-declares the core struct typedefs and then includes every core
  header in dependency order. Subsystem umbrella headers (`ngx_event.h`, `ngx_http.h`) do the same for
  their parts. This breaks the circular references between cycle, connection, log and event, and no
  file has to work out its own include order.
- **Evidence:**
  - Search: all 99 in-scope `.c` files have `#include <ngx_config.h>` as their first `#include` and
    `#include <ngx_core.h>` as their second. All 18 `src/http/*.c` files have `<ngx_http.h>` third,
    and all 8 in-scope event `.c` files have `<ngx_event.h>` third. Beyond the umbrella headers,
    `.c` files add only optional headers that the umbrella leaves out (`ngx_thread_pool.h` in 4 files,
    `ngx_channel.h` in 3, `ngx_event_connect.h`, `ngx_event_pipe.h`, `ngx_md5.h` and a few others).
  - `src/core/ngx_config.h:12`: the first thing it includes is the generated `ngx_auto_headers.h`;
    `:21-44` then picks the per-OS config header.
  - `src/os/unix/ngx_linux_config.h:12-16`: `_GNU_SOURCE` and `_FILE_OFFSET_BITS 64` set before
    `:18-57`, which includes the system headers, then `:60` `ngx_auto_config.h`.
  - `src/core/ngx_core.h:15-33`: forward typedefs such as `typedef struct ngx_cycle_s ngx_cycle_t;`;
    `:48-107` the ordered include list.
  - `src/http/ngx_http.h:16-24`: forward typedefs of the HTTP structs, then `:32-38` includes the
    sub-headers in fixed order.
  - `src/core/nginx.c:8-10`, `src/event/ngx_event.c:8-10`, `src/http/ngx_http.c:8-10`,
    `src/os/unix/ngx_process.c:8-11`: config, core, then the subsystem headers.
  - Search: outside `src/os/unix`, the only non-nginx `#include <...>` lines in scope are the library
    headers `src/core/ngx_regex.h:19` (`pcre2.h`), `:27` (`pcre.h`) and the Linux-only
    `src/core/ngx_bpf.h:14` (`linux/bpf.h`). Inside the OS layer a few files include their own extra
    system headers (`src/os/unix/ngx_shmem.c:83-84`, `src/os/unix/ngx_control.c:9`).
  - Guards: `src/core/ngx_log.h:8-13` (guard, then the header includes config and core itself);
    `src/core/ngx_palloc.h:92` and `src/event/ngx_event.h:493` (`#endif /* _NGX_..._H_INCLUDED_ */`).
  - Search over the 83 in-scope headers: 78 use the guard named from the file name with the commented
    `#endif`. The exceptions are the 4 `src/os/unix/ngx_gcc_atomic_*.h` fragments, which have no
    guard and are included only from inside `src/os/unix/ngx_atomic.h` (`:160`, `:201`, `:236`,
    `:262`), and `src/http/ngx_http_core_module.h`, whose guard is the shortened
    `_NGX_HTTP_CORE_H_INCLUDED_`. `src/core/ngx_queue.h:8-13` puts its two includes before the guard,
    the one ordering exception.
- **Check:** The first two `#include` lines of each `.c` file are the config header and the core
  umbrella. Portable code includes only project headers. Each header has an include guard named from
  its file, closed by a commented `#endif`. Violations: a `.c` file that includes a system or
  subsystem header first, a `<sys/...>` include outside the OS layer, `#pragma once`, or a bare
  `#endif` closing a guard.
- **Applies when:** a C codebase has a generated or platform configuration header that must be seen
  before any system header, and many interdependent subsystems.
- **Don't apply when:** a library ships public headers that must compile on their own with
  fine-grained includes and without the project's configuration header.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MOD-002: Declare every file-static function in one prototype block at the top of the file, after the includes and any file-local types, before the data and the first definition.

- **Rationale:** Definitions can then come in reading order (entry points first, helpers after) and
  never depend on definition order. The block also works as a table of contents for the file's
  private surface.
- **Evidence:**
  - Search (script over the 99 in-scope `.c` files): 596 of 612 static function definitions have an
    earlier prototype. The 16 without one are defined above their only use, mostly small helpers or
    handlers referenced only by address (for example `src/event/ngx_event.c:619`
    `ngx_timer_signal_handler`, and the raw `io_setup()` syscall wrappers at
    `src/event/modules/ngx_epoll_module.c:227-247`).
  - `src/core/ngx_cycle.c:13-18`: a prototype block.
  - `src/core/ngx_palloc.c:12-15`: a prototype block, including a `static ngx_inline` helper.
  - `src/event/ngx_event.c:23-35`: prototypes grouped by role with blank lines.
  - `src/os/unix/ngx_process.c:23-26`: the block comes after the file-local `ngx_signal_t` typedef
    (`:14-19`) and before the globals.
  - `src/http/ngx_http_request.c:13-20`: the start of a long block.
- **Check:** For each `static` function definition, look for a matching prototype above the first
  function body. A violation is a static function defined without a prototype that relies on
  definition order.
- **Applies when:** files hold several private helpers and you want the entry points first.
- **Don't apply when:** files are tiny, or the language resolves names without declarations.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### NGINX-MOD-003: Make every subsystem and component an `ngx_module_t` built the same way: a static directive table ending in `ngx_null_command` (when it has directives), a static context struct of the module type's hook struct, and a module record opened by `NGX_MODULE_V1` and closed by `NGX_MODULE_V1_PADDING`; export only the module record.

- **Rationale:** Even core facilities (core settings, error log, `include`, thread pools, the event
  loop, the HTTP block) plug in the same way extension modules do. The framework can then create,
  initialise and dispatch to them generically: per-type `create_conf`/`init_conf`, directive lookup
  by name, and process hooks. Keeping the table and context `static` stops modules reaching into
  each other. The version and padding fields keep the record binary-compatible for dynamic loading.
- **Evidence:**
  - Search: the 15 in-scope module records (in 14 files) are all non-static `ngx_module_t`, and every
    one opens with `NGX_MODULE_V1,` and closes with `NGX_MODULE_V1_PADDING`. All 14 context structs
    are `static`, and all 12 directive tables are `static ngx_command_t ...[]` ending in
    `ngx_null_command`. The 3 modules with no table pass `NULL` (for example
    `src/http/ngx_http_header_filter_module.c:37`).
  - `src/core/nginx.c:42` static commands, `:160` static `ngx_core_module_t` context, `:167-180`
    the module record.
  - `src/core/ngx_log.c:34` and `:54`: the `errlog` module; `src/core/ngx_conf_file.c:19` and `:32`:
    the `include` directive packaged as `ngx_conf_module`.
  - `src/event/ngx_event.c:82`, `:95`, `:102`: the `events` block module; `:169-191` the event core
    module with its `ngx_event_module_t` context.
  - `src/http/ngx_http.c:86`, `:99`, `:106`; `src/http/ngx_http_core_module.c:183`, `:813`, `:828`:
    the same three tables in the HTTP framework.
  - `src/http/ngx_http_core_module.h:558`: the header exports only
    `extern ngx_module_t ngx_http_core_module` for the module.
  - `src/core/ngx_module.h:216-220`: the `NGX_MODULE_V1` and `NGX_MODULE_V1_PADDING` macros;
    `:223` the struct.
  - `src/core/ngx_cycle.c:233-247`: generic `create_conf` dispatch over `cycle->modules`.
- **Check:** A subsystem with configuration or lifecycle needs exposes one module record in this
  shape. Directives are table entries, not ad-hoc parsing. Violations: a subsystem the cycle
  initialises through hard-wired calls, a command table with no terminator or sized by a count, a
  non-static context or command table, or a module record without the version macros.
- **Applies when:** a host program loads many features that share configuration and lifecycle phases.
- **Don't apply when:** the program is small and its feature set is fixed, so direct calls are
  clearer than a registration table.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-MOD-004: Let a module attach to HTTP request processing only from its postconfiguration hook, by pushing a handler onto a phase array or by splicing itself onto the head of a filter chain while saving the old head in a file-static `next` pointer that it calls to pass work on.

- **Rationale:** The framework never knows the module list at compile time. Phase handlers and
  filters register themselves, so adding or removing a module changes no other file, and filter order
  follows module order alone. Each filter knows only its successor, and the terminal filter (the
  write filter) saves no `next`.
- **Evidence:**
  - `src/http/ngx_http.c:303-315`: the framework calls every `postconfiguration` hook after the
    configuration is merged; `:353-402` it initialises the phase handler arrays that modules push
    onto.
  - `src/http/ngx_http.h:197-200`: the chain heads are the only exported filter globals.
  - `src/http/ngx_http_copy_filter_module.c:79` the static `ngx_http_next_body_filter`, `:428-429`
    save, then install, inside `ngx_http_copy_filter_init`.
  - `src/http/ngx_http_postpone_filter_module.c:51`, `:259-260`: the same two-line splice; `:91` and
    `:128` it forwards through the saved pointer.
  - `src/http/ngx_http_write_filter_module.c:369` and `src/http/ngx_http_header_filter_module.c:737-738`:
    the terminal filters set the head and save no `next`.
  - `src/http/ngx_http_core_module.c:1921` and `:1967`: the framework enters a chain only through
    `ngx_http_top_header_filter` and `ngx_http_top_body_filter`.
  - Phase pushes happen only in extension modules, which host this pattern but sit outside the set's
    scope, for example `src/http/modules/ngx_http_index_module.c:461`
    (`ngx_array_push(&cmcf->phases[NGX_HTTP_CONTENT_PHASE].handlers)`) in the hook named at `:57`. No
    core file pushes onto a phase array: the core's own phase checkers are built into the engine.
- **Check:** Find where each module registers. Compliant code registers in one init hook and passes
  work on only through the saved `next` pointer. Violations: a module calling another module's handler
  or filter by name, a framework file that lists modules by name, or chain pointers changed at request
  time.
- **Applies when:** processing passes through a variable set of stages or transforms contributed by
  plug-ins, ordered at build or configuration time.
- **Don't apply when:** the order between stages must be stated explicitly and cannot follow load
  order, or must change per request.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-MOD-005: Put a replaceable backend (event method, OS I/O primitives, balancing method, protocol variant) behind a struct of function pointers held in one global or context field, filled with defaults and overwritten once at init, and call it through that struct (often via function-like macros), never through a switch on a type.

- **Rationale:** Callers write `ngx_add_event(...)` or `ngx_send_chain(...)` as if they were plain
  functions, while the event method or I/O implementation (sendfile or writev) is chosen at run time.
  Upstream mechanics stay protocol-neutral and each balancer supplies only its hooks. Adding a backend
  touches only the backend's file, and there is no `if` chain at call sites.
- **Evidence:**
  - `src/event/ngx_event.h:149-166` `ngx_event_actions_t`; `:371-379` `#define ngx_add_event
    ngx_event_actions.add` and the others; `:387-393` `ngx_recv`, `ngx_send_chain` alias members of
    `ngx_io`.
  - `src/event/modules/ngx_epoll_module.c:184-199`: epoll's action table; `:367` `ngx_io = ngx_os_io;`
    and `:369` `ngx_event_actions = ngx_epoll_module_ctx.actions;` at init.
  - `src/os/unix/ngx_os.h:26-35` `ngx_os_io_t`; `src/os/unix/ngx_posix_init.c:22-30` the portable
    default table (`ngx_writev_chain`); `src/os/unix/ngx_linux_init.c:16-28` the Linux table (with
    `ngx_linux_sendfile_chain` when available) and `:49` `ngx_os_io = ngx_linux_io;`.
  - `src/http/ngx_http_upstream.h:375-391`: `input_filter`, `create_request`, `reinit_request`,
    `process_header`, `abort_request`, `finalize_request` and others as pointer members;
    `:94-98` `ngx_http_upstream_peer_t { init_upstream, init, data }`.
  - `src/http/ngx_http_upstream_round_robin.c:51` and `:588-589`: round robin installs `init`, `get`
    and `free`.
  - `src/http/ngx_http_upstream.c:675`, `:854`, `:2585`, `:4823`: the generic code calls
    `u->create_request`, `uscf->peer.init`, `u->process_header`, `u->finalize_request`.
- **Check:** A pluggable subsystem is reached through one table and wrappers named like functions;
  generic code never calls a backend by name. Violations: `switch (method)` or `if (proto == ...)` in
  generic code, or per-call `#if` choosing the implementation.
- **Applies when:** several interchangeable implementations of one interface exist, chosen once per
  process (global table) or per object (table pointer in the object).
- **Don't apply when:** only one implementation exists; the indirection then costs readability for
  nothing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-MOD-006: Put operating-system differences behind one declared interface, with one config header and one implementation file per OS, both chosen at build time, so portable code never tests which OS it runs on.

- **Rationale:** The rest of nginx calls `ngx_os_init()`, `ngx_os_io` or `ngx_read_file()` without
  knowing the platform. Adding a platform means adding files and a configure branch, not editing
  callers.
- **Evidence:**
  - `src/core/ngx_config.h:21-44`: one `#if (NGX_FREEBSD) ... #elif (NGX_LINUX) ...` chain picks the
    per-OS config header, with `ngx_posix_config.h` as the fallback.
  - `src/os/unix/ngx_os.h:38-41`: `ngx_os_init`, `ngx_os_status`, `ngx_os_specific_init` and
    `ngx_os_specific_status` declared once for all platforms; `:85-98` the per-OS header chosen in
    one place.
  - `src/os/unix/ngx_posix_init.c:43-47`: the shared POSIX init calls the per-OS hook only when the
    config header sets `NGX_HAVE_OS_SPECIFIC_INIT`.
  - `src/os/unix/ngx_linux_init.c:34`: the Linux `ngx_os_specific_init`. The same function is defined
    in `src/os/unix/ngx_freebsd_init.c:102`, `ngx_darwin_init.c:97` and `ngx_solaris_init.c:35`
    (cited only to show the pattern; other OSes are outside the set's scope).
  - `auto/os/conf:8-28`: configure sources one `auto/os/<platform>` script per OS;
    `auto/os/linux:6` `have=NGX_LINUX`, and `:8-10` adds `LINUX_DEPS`/`LINUX_SRCS`.
  - `auto/sources:208-210`: `LINUX_DEPS`, `LINUX_SRCS` and `LINUX_SENDFILE_SRCS` name the Linux
    files.
- **Check:** Look for one header that declares the platform interface, and per-platform config
  headers and source files that each provide the same names. Violations: platform `#if` branches
  scattered through portable callers, or a platform file adding public functions that callers must
  test for.
- **Applies when:** the code must run on more than one OS or runtime, or wraps an unstable external
  API.
- **Don't apply when:** there is exactly one target platform and no plan for another; the layer is
  then pure indirection.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-MOD-007: Put only short hot-path helpers (under about 40 lines) in headers, as `static ngx_inline` functions, and keep every other function in a `.c` file.

- **Rationale:** Initialisers, timer updates and tiny loops can be inlined into callers in every unit
  without the hazards of macros, while larger code is compiled once.
- **Evidence:**
  - Search over the 83 in-scope headers: every function defined in a header is `static ngx_inline`;
    no header defines a non-static function. Outside the atomic fragments the longest is 38 lines
    (`src/event/ngx_event_timer.h:50`) and most are 5-20.
  - `src/core/ngx_array.h:31` (`ngx_array_init`), `src/core/ngx_list.h:36` (`ngx_list_init`),
    `src/core/ngx_rbtree.h:76` (`ngx_rbtree_min`), `src/core/ngx_string.h:67` (`ngx_strlchr`),
    `src/core/ngx_crc32.h:21-50` (CRC loops).
  - `src/event/ngx_event_timer.h:31` `ngx_event_del_timer`, `:50` `ngx_event_add_timer`.
  - `src/os/unix/ngx_files.h:144` `ngx_write_fd`, with the comment at `:138-142` explaining why it is
    an inline function rather than a macro.
  - `src/core/ngx_log.h:253`, `:260`: `ngx_write_stderr` and `ngx_write_stdout`.
  - `src/http/ngx_http_upstream_round_robin.h:171`, `:200`, `:210`: peer-lock helpers.
- **Check:** Functions in headers are `static ngx_inline` and short. Violations: a non-static
  function defined in a header, or a long function inlined into a header.
- **Applies when:** C code has small, often-called helpers.
- **Don't apply when:** binary size matters more than speed, or the helper needs file-private state.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MOD-008: In the build, name every source and header file explicitly (no globbing or scanning), describe every module with one fixed set of variables passed to one registration script, and state module and filter order explicitly, with a comment where order matters.

- **Rationale:** The hand-kept lists are the single record of what is compiled, and they double as
  each object's dependency set. One registration path means built-in modules, `--add-module` addons
  and `=dynamic` shared objects are wired the same way; only `ngx_module_link` decides how. The module
  table the core walks at startup is generated from the same data, so the build and the runtime
  cannot disagree. Filters run in reverse registration order, so order is behaviour and is written
  down.
- **Evidence:**
  - `auto/sources:10-49` `CORE_DEPS` and `:52-91` `CORE_SRCS` list every `src/core` file by name;
    `:139` and `:168` start `UNIX_DEPS` and `UNIX_SRCS`.
  - `auto/modules:82-113`: the always-on HTTP core stanza lists its headers and sources and uses
    `if :; then`, so it has the same shape as optional stanzas such as `:201-210` (write filter).
  - `auto/make:57-59` and `:270`: every core object depends on `$(CORE_DEPS)`; `:311` HTTP objects
    on `$(CORE_DEPS) $(HTTP_DEPS)`.
  - Search: every one of the 182 in-scope files appears by path somewhere in `auto/`. The only
    wildcards under `auto/` are in the bundled Windows PCRE makefiles (`auto/lib/pcre/makefile.*`).
  - `auto/module:12`, `:94`, `:128`: the one script branches on `ngx_module_link` = DYNAMIC, YES or
    ADDON; `auto/modules:1360-1361` third-party `config` files supply the same variables.
  - `auto/modules:1587-1607`: `ngx_modules.c` is generated with `extern ngx_module_t` declarations
    and the `ngx_modules[]` array; `auto/make:512-527` does the same per dynamic module.
  - `auto/modules:133-166`: the comments "the module order is important" and "the filter order is
    important" list the chain; `:171-199` `ngx_module_order` gives it as data; `auto/module:23-30`
    places a dynamic filter with no stated order before `ngx_http_copy_filter_module`.
  - `auto/modules:1490-1501`: the final list is joined group by group, with the comment at `:1493`
    "thread pool module should be initialized after events".
- **Check:** Every source and header appears by path in a build list, every module uses the same
  variable set and the same include, the compiled module table is generated, and order-sensitive
  lists are spelled out and commented. Violations: a wildcard or `find` adding files, a header missing
  from its subsystem's DEPS list, a module wired in by ad-hoc Makefile edits, a hand-written module
  table, or order left to option-processing order.
- **Applies when:** a project controls its own build scripts and assembles a program from many
  optional plug-in units.
- **Don't apply when:** the build system's model is directory-based discovery (Cargo, Go modules) or
  generated per-file dependencies; a hand list then only drifts.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## NAM: Naming

### NGINX-NAM-001: Prefix every global identifier with `ngx_` (macros and constants `NGX_`) plus the subsystem stem where there is one (`ngx_http_`, `ngx_event_`), mark the kind with a suffix (`_t` typedef, `_s` struct tag with the same stem, `_pt` function-pointer type, `_e` enum type), and re-export system constants under the prefix.

- **Rationale:** C has one global namespace, so the prefix prevents clashes with libc, OS headers and
  third-party libraries, and the subsystem stem shows where a symbol belongs. The suffix tells a
  reader at a glance whether a name is a type, a tag for forward declaration or a callback type. The
  `NGX_E*` errno aliases let each platform map the same names to its own codes.
- **Evidence:**
  - Search: all 51 function-pointer typedefs in scope end in `_pt`. All 66 `typedef struct X Y;` lines
    pair `ngx_<stem>_s` with `ngx_<stem>_t`, except 4 that wrap system structs (`stat`, `tm`, `aiocb`,
    `iocb`). Every struct tag nginx defines is `ngx_*_s`; the only others are the kernel structs
    `epoll_event` and `io_event` that `src/event/modules/ngx_epoll_module.c` declares for test builds.
    The only non-`ngx_` global function is `main` (`src/core/nginx.c:200`); the only unprefixed
    globals are `rlmt` (`src/os/unix/ngx_posix_init.c:19`) and `signals`
    (`src/os/unix/ngx_process.c:39`). 8 of 9 enum typedefs end in `_e`; the exception is
    `ngx_http_phases` (`src/http/ngx_http_core_module.h:129`).
  - `src/core/ngx_core.h:15-36`: `ngx_*_s`/`ngx_*_t` pairs, `ngx_event_handler_pt`.
  - `src/core/ngx_palloc.h:30-38`: `ngx_pool_cleanup_pt`, `ngx_pool_cleanup_s`/`_t`.
  - `src/core/ngx_connection.h:96-103`: `ngx_connection_log_error_e`.
  - `src/event/ngx_event_connect.h:22-32`: `ngx_peer_connection_t`, `ngx_event_get_peer_pt`,
    `ngx_event_free_peer_pt`.
  - `src/os/unix/ngx_errno.h:18-67`: errno codes re-exported as `NGX_E*`; `:71-74` `ngx_errno` and
    `ngx_set_errno` as lowercase function-like macros, with uppercase constants such as
    `NGX_FILE_RDONLY` (`src/os/unix/ngx_files.h:72`).
  - `src/http/ngx_http.h:16-28`: `ngx_http_request_s`/`_t`, `ngx_http_header_handler_pt`.
  - `src/http/ngx_http_variables.h:21-26`: `ngx_http_set_variable_pt`, `ngx_http_get_variable_pt`.
  - `src/http/ngx_http_request.h:345-353`: `ngx_http_cleanup_pt`, `_t`, `_s`.
- **Check:** Grep definitions, `typedef`s and macros for the prefix and suffix scheme. Violations: an
  unprefixed global, a `_t` whose tag stem differs, a callback typedef without `_pt` (`_fn`, `_cb`),
  or a function-like macro written in upper case.
- **Applies when:** C or another language without namespaces, especially code linked with other
  libraries or loading plugins.
- **Don't apply when:** the language has namespaces or modules that already prevent clashes.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-NAM-002: Pair every wrapper over a system or library call with a `<wrapper>_n` string macro naming the call it really makes, and build that wrapper's failure messages from the macro (`ngx_open_file_n " \"%s\" failed"`).

- **Rationale:** The same wrapper maps to different calls per platform, feature or library version
  (`pread()` or `read()`, `ioctl(FIONBIO)` or `fcntl(O_NONBLOCK)`, `pcre2_match()` or
  `pcre_exec()`). The log must name the call that actually failed, without `#if` blocks at every log
  site and without callers knowing which call it was.
- **Evidence:**
  - Search: 56 `#define ngx_*_n "..."` definitions in scope, used in 149 message lines of the form
    `ngx_..._n " ..."`. Code that calls a system function directly (not through a wrapper) logs the
    literal name instead, for example `"uname() failed"` at `src/os/unix/ngx_linux_init.c:39` and the
    `pthread_*` calls in `src/core/ngx_thread_pool.c:136-160`.
  - `src/os/unix/ngx_files.h:70` `#define ngx_open_file_n "open()"`; `:122-127` `ngx_read_file_n` is
    `"pread()"` or `"read()"` depending on `NGX_HAVE_PREAD`.
  - `src/os/unix/ngx_socket.h:30-39`: `ngx_nonblocking_n` follows the chosen implementation.
  - `src/core/ngx_regex.h:69-73`: `ngx_regex_exec_n`; `src/core/ngx_regex.c:484` uses it.
  - Uses: `src/core/ngx_cycle.c:396`, `src/core/ngx_conf_file.c:187`, `src/core/nginx.c:1679`
    (`ngx_dlopen_n`), `src/core/ngx_palloc.c:373`, `src/event/ngx_event_accept.c:186`,
    `src/os/unix/ngx_process.c:131`, `src/os/unix/ngx_files.c:630`,
    `src/http/ngx_http_file_cache.c:373`.
- **Check:** Each wrapper over a system or library call has an `_n` companion, and failure logs for
  that wrapper use it. Violation: a hand-typed `"close() failed"` next to a call through
  `ngx_close_file`.
- **Applies when:** portability wrappers hide which underlying call is used, and failures are logged
  by name.
- **Don't apply when:** the code calls one function directly on every platform, so the literal name
  is already right.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-NAM-003: Give each recurring object type the same short local name everywhere: `c` connection, `r` request, `u` upstream, `rev`/`wev` read and write events, `b` buffer, `cl` chain link, `cf` configuration context, `rc` status, `rv` directive result, and `clcf`/`cscf`/`cmcf` (module letters plus `lcf`/`scf`/`mcf`) for configuration structs.

- **Rationale:** The same short name always means the same kind of object, so long functions stay
  readable and a reader can skip declarations. The `xlcf`/`xscf`/`xmcf` pattern encodes both the
  module and the configuration level in four letters.
- **Evidence:**
  - Search over parameters and locals in scope: `ngx_connection_t *` is named `c` 202 times out of
    213 (the rest are role names such as `downstream`); `ngx_http_request_t *` is `r` 616 of 628 (the
    rest are `sr`/`pr`/`psr` for sub- and parent requests); `ngx_http_upstream_t *` is `u` 91 of 92;
    `ngx_conf_t *` is `cf` 281 of 283; `ngx_http_core_loc_conf_t *` is `clcf` 86 times (plus `pclcf`
    for the parent); `cscf` 39, `cmcf` 34 of 34; `rev` and `wev` are always `ngx_event_t *` (35 and
    17); `cl` is `ngx_chain_t *` in all 33 declarations; `rc` is `ngx_int_t` in 100 of about 106.
  - The mapping is from type to name: a file whose main object is something else reuses the letter
    (`r` for `ngx_resolver_t` throughout `src/core/ngx_resolver.c`, `c` for `ngx_http_cache_t` in
    `src/http/ngx_http_file_cache.c`, `u` for `ngx_url_t`). Chain buffers are often `in`/`out` for
    the incoming and outgoing chains.
  - `src/core/ngx_conf_file.c:362` `ngx_conf_handler(ngx_conf_t *cf, ...)`.
  - `src/core/ngx_output_chain.c:673-675`: `cl, *ln, *chain`, `c`.
  - `src/event/ngx_event_accept.c:28-31`: `rev, *wev`, `c, *lc`; `src/event/ngx_event_pipe.c:108-111`:
    `rc`, `b`, `cl`.
  - `src/os/unix/ngx_recv.c:14-18`: `c`, `rev`.
  - `src/http/ngx_http.c:125-132`: `rv`, `clcf`, `cscfp`, `cmcf`.
  - `src/http/ngx_http_request.c:3347-3353`: `b`, `cl, ln`, `rev, wev`, `c`, `hc`, `clcf`.
  - `src/http/ngx_http_upstream.c:599-602`: `u`, `clcf`, `uscf`, `umcf`.
- **Check:** For the main object types, list the local names used. A second name for the same role
  (`req`, `conn`, `core_loc_conf`), or `rev`, `wev`, `cl` or `cf` used for another type, is a
  violation.
- **Applies when:** a handful of object kinds appear in almost every function.
- **Don't apply when:** many unrelated object kinds coexist and are used rarely, so short names lose
  their meaning.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-NAM-004: Name configure results by capability (`NGX_HAVE_<CAPABILITY>` for detected features, `NGX_HAVE_<PATH>_H` for headers, `NGX_<SUBSYSTEM>[_<FEATURE>]` for build choices), and in the configure scripts keep state that crosses scripts in upper-case variables and each helper's inputs and outputs in lower-case `ngx_` variables.

- **Rationale:** Code tests what it needs ("can I bind to a non-local address?"), not which API
  supplies it, so several probes for different OS mechanisms can set the same macro and code picks the
  mechanism separately with `defined SYMBOL`. The `HAVE` marker tells a reader whether a macro was
  detected or chosen by the user. The configure scripts are sourced into one shell, so the case split
  shows which variables carry decisions and which are scratch.
- **Evidence:**
  - `auto/unix:328`, `:340`, `:353`: the SO_BINDANY, IP_TRANSPARENT and IP_BINDANY probes all set
    `NGX_HAVE_TRANSPARENT_PROXY`; `:316` and `:480` two probes set `NGX_HAVE_DEFERRED_ACCEPT`;
    `:549` and `:566` two set `NGX_HAVE_FILE_AIO`.
  - `auto/include:40-43`: a found header becomes `NGX_HAVE_<PATH>_H`, with `/` and `.` mapped to `_`.
  - `auto/modules:117` `NGX_HTTP_CACHE`, `auto/threads:16` `NGX_THREADS`: user choices without
    `HAVE`.
  - `src/http/ngx_http_core_module.c:4268` `#if (NGX_HAVE_DEFERRED_ACCEPT && defined TCP_DEFER_ACCEPT)`
    and `src/core/ngx_module.h:73` (`defined SO_ACCEPTFILTER`): code selects the mechanism separately.
  - `auto/options:8-14`, `auto/init:6-13`: configuration and path state is upper case.
  - `auto/feature:15` `ngx_found`, `:18` `ngx_have_feature`; `auto/types/sizeof:15`, `:43`
    `ngx_size`: helper results are lower case.
  - `auto/module:6-7`: the registration helper reads lower-case `ngx_module_*` parameters and writes
    upper-case lists such as `HTTP_SRCS`.
- **Check:** Detected-feature macros carry `HAVE` and name a capability; build options do not carry
  it. Violations: a macro named after one OS's API when several APIs provide the capability, a user
  option spelled `HAVE_`, an upper-case scratch variable, or a lower-case variable read by later
  scripts as configuration state.
- **Applies when:** a portable program has a configure step, written as sourced shell fragments,
  producing feature macros.
- **Don't apply when:** the program targets one platform with no configure step, or the build
  language has real scoping.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## API: Interface design

### NGINX-API-001: Return an `ngx_int_t` from the fixed status set (`NGX_OK`, `NGX_ERROR`, `NGX_AGAIN`, `NGX_BUSY`, `NGX_DONE`, `NGX_DECLINED`, `NGX_ABORT`), give each code one meaning, and test it by equality with the named constant; return NULL from pointer functions, `NGX_CHAIN_ERROR` from chain senders, and a byte count or `NGX_ERROR`/`NGX_AGAIN` from I/O calls.

- **Rationale:** non-blocking code needs several non-failure outcomes (would block, already exists,
  finished elsewhere, not mine, stop the walk) in the same return channel as failure. One small
  vocabulary shared by every layer lets results pass upward without translation, and lookups and
  inserts need no extra out-parameter to say "not found" or "duplicate". Comparing by name keeps the
  meaning visible at each call site.
- **Evidence:**
  - `src/core/ngx_core.h:39-45`: the seven codes, 0 to -6.
  - `src/core/ngx_palloc.c:289`, `:293`: `ngx_pfree` returns `NGX_OK` when it freed a large block,
    `NGX_DECLINED` when the pointer was not one (B).
  - `src/core/ngx_radix_tree.c:138`, `:148`: `NGX_BUSY` on a duplicate key, `NGX_ERROR` on
    allocation failure (B).
  - `src/core/ngx_hash.c:763`, `:824`: `NGX_DECLINED` for an invalid wildcard, `NGX_BUSY` for a
    conflicting key (B).
  - `src/core/ngx_buf.h:122`: `NGX_CHAIN_ERROR` is `(ngx_chain_t *) NGX_ERROR` (B).
  - `src/core/ngx_file.c:1066`, `:1080-1088`: the tree walker stops on `NGX_ABORT` and skips a
    directory on `NGX_DECLINED` (A).
  - `src/core/ngx_cycle.c:71`, `src/core/ngx_connection.c:1220`, `:1232`: `ngx_init_cycle` and
    `ngx_get_connection` return NULL on failure (A).
  - `src/event/ngx_event_connect.c:34-37`, `:260`, `:269`, `:276`: `ngx_event_connect_peer`
    passes the peer getter's code up, returns `NGX_DECLINED` (try the next peer), `NGX_AGAIN`
    (connect in progress) or `NGX_OK` (C).
  - `src/event/ngx_event_pipe.c:35-41`: the pipe reacts to `NGX_ABORT` and `NGX_BUSY` from the
    downstream writer (C).
  - `src/os/unix/ngx_send.c:39-71`: `ngx_unix_send` returns the byte count, `NGX_AGAIN` or
    `NGX_ERROR` (D).
  - `src/os/unix/ngx_writev_chain.c:26`, `:58-59`, `:101`: the chain sender returns the unsent
    chain or `NGX_CHAIN_ERROR` (D).
  - `src/os/unix/ngx_channel.c:83-91`: `NGX_AGAIN` on `EAGAIN`, `NGX_ERROR` otherwise, `NGX_OK` on
    success (D).
  - Search (in scope): 839 comparisons of the form `== NGX_<code>` / `!= NGX_<code>` in 52 files.
    The sign tests of `rc` found (`ngx_string.c:2059`, `ngx_resolver.c:3501`,
    `ngx_http_file_cache.c:1072`, `ngx_regex.c:430`) test `memcmp`/regex results, not statuses;
    `rc > 0` in `ngx_http_request.c:2938` tests for an HTTP status (see NGINX-API-002).
  - Exception: the fd-lock helpers return a raw `ngx_err_t` (`src/os/unix/ngx_files.c:762-776`),
    and numeric parsers such as `ngx_atoi` return `NGX_ERROR` in-band because valid results are
    non-negative.
- **Check:** a function that can fail returns `ngx_int_t` using only these constants (or a count,
  pointer or chain with the sentinels above), and callers compare with `==`/`!=` against the named
  code. Violations: bare `-1`/`0/1` results, a bool, a module-private error enum, a new constant for
  an outcome that already has a code, `NGX_ERROR` used for "not found", or `if (rc < 0)` /
  `if (!rc)` on a status.
- **Applies when:** many layers must chain results and "would block" or "not mine" are routine
  outcomes.
- **Don't apply when:** the language has exceptions or result types that carry these states.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-API-002: Return `NGX_DECLINED` for "absent, invalid input or not applicable" and keep `NGX_ERROR` for failures of the server itself (allocation, system call); let HTTP statuses (>= 100) travel in the same `ngx_int_t` channel, and have variable getters report absence as success with `not_found = 1`.

- **Rationale:** callers must treat "client sent a bad host" (400) differently from "could not
  allocate" (500, close), and "no such peer/header/argument" differently from a broken server. Two
  distinct codes make the split mechanical. Core codes are zero or negative and HTTP codes positive,
  so one integer can also say "finish with this 4xx/5xx" without an out-parameter; callers recognise
  it with `rc >= NGX_HTTP_SPECIAL_RESPONSE`. A missing variable is normal input, so getters return
  `NGX_OK` with `not_found` set, and set `valid`, `no_cacheable` and `not_found` together on every
  value path because those flags drive caching.
- **Evidence:**
  - `src/core/ngx_file.c:105-110`: `ngx_test_full_name` returns `NGX_DECLINED` for "not an
    absolute path" (A).
  - `src/core/ngx_palloc.c:293`: `NGX_DECLINED` for "not a large block", not an error (B).
  - `src/core/ngx_inet.c:557`: `ngx_cidr_match` returns `NGX_DECLINED` when no CIDR matched (B).
  - `src/event/ngx_event_connect.c:45-48`, `:248-260`: a local `socket()` failure returns
    `NGX_ERROR`; a failed `connect()` to the peer returns `NGX_DECLINED` so the caller tries the
    next peer (C).
  - `src/http/ngx_http_request.c:2333`, `:2358`, `:2445`, `:2450-2451`: `ngx_http_validate_host`
    returns `NGX_DECLINED` for bad syntax and `NGX_ERROR` only when `ngx_pnalloc` fails; `:1178-1188`
    the caller answers 400 for DECLINED and closes with 500 for ERROR (F).
  - `src/http/ngx_http_request.c:2459-2461`: the optional `portp` out-parameter is written only when
    non-NULL (F).
  - `src/http/ngx_http_request.h:86`: `NGX_HTTP_SPECIAL_RESPONSE 300`;
    `src/http/ngx_http_request.c:2256-2261`, `src/http/ngx_http_request_body.c:223`,
    `src/http/ngx_http_upstream.c:2196-2198`: callers finalize with `rc` when it is an HTTP status.
    Search: 10 uses of `NGX_HTTP_SPECIAL_RESPONSE` in those three files (F).
  - `src/http/ngx_http_variables.c:766-779`: `ngx_http_variable_request` sets all three flags for a
    value and only `not_found` for absence, returning `NGX_OK` both times (E).
  - `src/http/ngx_http_variables.c:1448-1455`, `:1836-1843`: `NGX_ERROR` is passed up, `NGX_DECLINED`
    from the helper becomes `not_found` and `NGX_OK` (E).
  - Search: `v->valid = 1;` and `v->no_cacheable = 0;` each occur 65 times in
    `ngx_http_variables.c`.
- **Check:** for each function that returns both codes, `NGX_ERROR` is reached only from resource
  or system failures and callers branch on the two separately. On the request path, a value is
  treated as an HTTP status only after a `>= NGX_HTTP_SPECIAL_RESPONSE` (or `> 0`) test. Violations:
  a parser returning `NGX_ERROR` for malformed client input, "not found" signalled with
  `NGX_ERROR`, a separate out-parameter for "HTTP status to send", a positive code that is not an
  HTTP status, a variable getter that returns an error for a missing value or fills a value without
  setting all three flags.
- **Applies when:** callers must tell input problems and absence from system failures.
- **Don't apply when:** the caller's response is the same for both cases, or the language has sum
  types that name each outcome.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language (the HTTP-status channel is C-family)

### NGINX-API-003: Write directive handlers as `char *handler(ngx_conf_t *cf, ngx_command_t *cmd, void *conf)` returning `NGX_CONF_OK`, `NGX_CONF_ERROR` after logging, or a short static predicate such as `"is duplicate"`, and open the body with a typed alias of `conf` followed by a blank line.

- **Rationale:** the parser completes a returned fragment as `"<name>" directive <fragment>` with
  the file and line, so simple validation failures need no logging code. Handlers that need a richer
  message log it with `ngx_conf_log_error` and return `NGX_CONF_ERROR`. The alias line documents
  which configuration struct the opaque pointer is.
- **Evidence:**
  - `src/core/ngx_conf_file.h:63-64`: `NGX_CONF_OK` is NULL, `NGX_CONF_ERROR` is `(void *) -1` (A).
  - `src/core/ngx_conf_file.c:469-482`: the three-way handling and the `"\"%s\" directive %s"`
    message (A).
  - `src/core/nginx.c:1354`, `:1456`, `:1641`: `"is duplicate"`, `"invalid number"`,
    `"invalid value"`; `src/core/ngx_file.c:378`, `:404` (A).
  - `src/core/ngx_log.c:497-501`: the handler logs its own message, then returns `NGX_CONF_ERROR` (A).
  - `src/event/ngx_event.c:28-32`: handler prototypes; `:1037-1042` `ngx_event_conf_t  *ecf = conf;`,
    blank line, duplicate check returning `"is duplicate"`; `:1116-1119` `NGX_CONF_ERROR` after
    `ngx_conf_log_error` (C).
  - `src/http/ngx_http.c:134`, `src/http/ngx_http_script.c:262`, `:347`,
    `src/http/ngx_http_core_module.c:4973`: the same predicates (E).
  - `src/http/ngx_http_config.h:29-35`: init and merge hooks are `char *(*)(...)` too (E).
  - Search (in scope): 50 definitions with the exact handler signature, 41 of which open with a
    `... = conf;` alias; all 55 `= conf;` alias lines are followed by a blank line;
    `return "is duplicate";` occurs 32 times in 8 files.
- **Check:** handler signature and returns as above; a returned string is a predicate with no
  directive name of its own. Violations: a handler that logs and then also returns a string (a
  double message), returns a full sentence, returns `int`, or stores a single-value directive
  without a duplicate check.
- **Applies when:** a declarative configuration language is parsed by a central parser with many
  small per-directive validators.
- **Don't apply when:** errors must carry structured data for programmatic use, or configuration is
  loaded by a generic schema library.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-API-004: Bind directives, variables and known headers to struct fields declaratively, with static tables that pair a generic handler with an `offsetof()` value, so that one handler serves many fields.

- **Rationale:** most directives parse one typed value into one field, and most headers or
  variables are read or stored the same way. A table row of (name, flags, generic handler, offset,
  post) keeps them free of custom code; the generic setters do duplicate detection uniformly, and
  `cmd->post` carries bounds, enum tables or a post hook. Adding a field means adding a row.
- **Evidence:**
  - `src/core/ngx_conf_file.h:77-84`: `ngx_command_s` has `set`, `conf`, `offset` and `post` (A).
  - `src/core/nginx.c:44-56`: core directives use `ngx_conf_set_flag_slot` with
    `offsetof(ngx_core_conf_t, ...)` (A).
  - `src/core/ngx_conf_file.c:1041`, `:1063-1065`: the flag slot stores through `p + cmd->offset`
    and calls the `cmd->post` hook; `:1357-1392` the enum slot reads its table from `cmd->post`;
    `:1466` the bounds post handler (A).
  - `src/event/ngx_event.c:141`, `:148`, `src/event/modules/ngx_epoll_module.c:165`: event
    directives bound with `offsetof(ngx_event_conf_t, ...)` / `offsetof(ngx_epoll_conf_t, ...)` (C).
  - `src/http/ngx_http_core_module.c:186-190`: `ngx_conf_set_num_slot` with
    `offsetof(ngx_http_core_main_conf_t, ...)`; `src/http/ngx_http.c:2086` and
    `src/http/ngx_http_script.c:259`: custom handlers still locate their field via `p + cmd->offset` (E).
  - `src/http/ngx_http_variables.c:172-173`: variable table passes
    `offsetof(ngx_http_request_t, headers_in.host)` as data; `:766` the getter reads
    `(char *) r + data` (E).
  - `src/http/ngx_http_request.c:81-207`: `ngx_http_headers_in[]` rows of
    `{ name, offsetof(...), handler }` ending `{ ngx_null_string, 0, NULL }`; `:1534-1537` hash
    lookup then `hh->handler(r, h, hh->offset)`; `:1823`, `:1840` handlers store through
    `(char *) &r->headers_in + offset` (F).
  - `src/http/ngx_http_header_filter_module.c:139-145`, `src/http/ngx_http_upstream.c:208-213`,
    `:4966`: the output and upstream header tables use the same offset arithmetic (F).
  - Search (in scope): `offsetof(ngx_*_conf_t, ...)` appears in 7 files, including
    `src/core/ngx_regex.c` (B).
- **Check:** a directive that stores one scalar uses a generic slot setter and an offset; known
  headers are table rows ending in a null sentinel. Violations: a hand-written handler that only
  parses one number or flag into one field, handlers that differ only in which field they touch, or
  an `if (strcmp(name, ...))` chain over known header names.
- **Applies when:** many fields share one value kind and treatment.
- **Don't apply when:** settings are few or have interdependent parsing, or type safety matters more
  than table size, or the language has reflection or closures that do this safely.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-API-005: Hold and pass strings as `ngx_str_t` (length plus `u_char *data`, not NUL-terminated) or as pointer plus length, build literals with `ngx_string()`/`ngx_str_set()`, take literal lengths from `sizeof("lit") - 1`, print them with `%V`, and make a NUL-terminated copy only where a libc or OS call needs one.

- **Rationale:** strings can point straight into request and file buffers without copying, length
  checks are O(1), embedded NULs cannot truncate data, and comparisons can test lengths before
  contents. Literal lengths computed by the compiler cannot go stale when the literal changes, and
  worst-case buffers are sized from an example of the widest value.
- **Evidence:**
  - `src/core/ngx_string.h:16-19`: `ngx_str_t`; `:40-43` `ngx_string()` and `ngx_str_set()` use
    `sizeof(str) - 1` (B).
  - `src/core/ngx_hash.c:13`, `src/core/ngx_inet.c:20`: lookups and parsers take
    `(u_char *, size_t)` (B).
  - `src/core/ngx_inet.c:1127-1132`: `ngx_inet_resolve_host` makes a NUL-terminated heap copy with
    `ngx_cpystrn` only to call `getaddrinfo` (B).
  - `src/core/ngx_inet.h:16-18`: `NGX_INET_ADDRSTRLEN` is `sizeof("255.255.255.255") - 1` (B).
  - `src/event/ngx_event.c:1090-1091`: compare lengths, then contents; `:1117`
    `"invalid event type \"%V\""` (C).
  - `src/event/ngx_event_accept.c:55-56`: `%V` with `&ls->addr_text` (C).
  - `src/http/ngx_http_core_module.c:2007`, `:2054`: `ngx_http_map_uri_to_path` reserves `+ 1` and
    writes `'\0'` because the result is a file path for `open()`;
    `src/http/ngx_http_variables.c:1779-1781` says so and drops the NUL from the variable's length (E).
  - `src/http/ngx_http_header_filter_module.c:208-210`: header buffer length summed from
    `sizeof("HTTP/1.x ") - 1` and `sizeof(CRLF) - 1` (F).
  - `src/http/ngx_http_request_body.c:964-966`: `"100-continue"` compared by length, then with
    `sizeof("100-continue") - 1` (F).
  - Search (in scope): `%V` 406 times in 34 files; `sizeof("...") - 1` 134 times in 21 files.
- **Check:** string fields and new parameters are `ngx_str_t *` or `(u_char *, size_t)`; formatting
  goes through `ngx_sprintf`/`ngx_log_*` with `%V`; NUL terminators appear only next to calls into
  libc or the OS. Violations: a `char *` field assumed NUL-terminated, `strlen` on request data, a
  buffer terminated only so `strcmp` can be used, `snprintf`, or a hand-counted literal length such
  as `ngx_cpymem(p, "PROXY TCP4 ", 11)`.
- **Applies when:** strings are mostly slices of network or file buffers.
- **Don't apply when:** the language's string type already carries its length, or most strings go
  straight to NUL-expecting APIs.
- **Strength:** core
- **Basis:** both (comment at `src/http/ngx_http_variables.c:1779`)
- **Transfer:** C-family

### NGINX-API-006: Write output helpers to take the destination start (plus a `last` bound or size when the space is not known in advance) and return the pointer just past what they wrote.

- **Rationale:** writes chain naturally (`p = f(p, ...); p = g(p, last, ...)`), the length written is
  `p - start` with no separate counter, and a bounded writer can be handed the remaining space as
  `last - p`.
- **Evidence:**
  - `src/core/ngx_string.h:107`: `ngx_cpymem` returns `dst + n` (B).
  - `src/core/ngx_string.c:123`, `:137`, `:151`: `ngx_sprintf(buf, ...)`, `ngx_snprintf(buf, max, ...)`,
    `ngx_slprintf(buf, last, ...)` return `u_char *` (the end); `:1173` `ngx_hex_dump` (B).
  - `src/core/ngx_proxy_protocol.c:340`: `ngx_proxy_protocol_write(c, buf, last)` chains writers and
    returns the end (B).
  - `src/core/ngx_log.c:288`: `ngx_log_errno(buf, last, err)` returns the end; `:145-149` the
    logger chains it with the log handler as `p = ...(p, last - p)` (A).
  - `src/core/ngx_log.h:45`: the log handler type is
    `u_char *(*)(ngx_log_t *log, u_char *buf, size_t len)` (A).
  - `src/core/ngx_times.c:275`, `:293`: `ngx_http_time`, `ngx_http_cookie_time` return the end (A).
  - `src/core/ngx_resolver.c:4498-4516`: `ngx_resolver_log_error` follows the handler shape (C).
  - `src/os/unix/ngx_errno.c:25-42`: `ngx_strerror(err, errstr, size)` returns
    `ngx_cpymem(errstr, msg, size)` (D).
  - `src/http/ngx_http_request.c:4126`: `ngx_http_log_error` has the same shape (F).
- **Check:** serialisers return `u_char *` (the end) and callers compute lengths by subtraction.
  Violations: a writer that returns a byte count so callers must re-derive the position, or an
  unbounded writer used where the caller does not know the size.
- **Applies when:** output is built piecewise into caller-owned buffers.
- **Don't apply when:** output goes to a growable stream or builder object.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-API-007: Build variable-length output in two passes: compute the exact length from the same conditions the writer will use (or by calling the encoder with a NULL destination), allocate once, then fill.

- **Rationale:** one allocation of exactly the right size per result, with no reallocation or
  re-checks while writing, suits pools that cannot free. When the encoder itself has a sizing mode
  the size calculation cannot drift from the encoding.
- **Evidence:**
  - `src/core/ngx_string.c:1668-1683`: `ngx_escape_uri` with `dst == NULL` counts the characters to
    escape and returns the count; `ngx_escape_html` (`:1833`) and `ngx_escape_json` (`:1905`) have
    the same mode (B).
  - `src/http/ngx_http.c:946-960`: `2 * ngx_escape_uri(NULL, ...)` sizes the buffer, one
    `ngx_pnalloc`, then the real escape (E).
  - `src/http/ngx_http_script.c:79-95`: length codes summed, one `ngx_pnalloc`, then value codes;
    `src/http/ngx_http_script.h:90-91` separate `code` and `len_code` function types (E).
  - `src/http/ngx_http_variables.c:846-883`: multi-value header: length loop, allocate, copy loop (E).
  - `src/http/ngx_http_header_filter_module.c:208-440`: length pass over every response header;
    `:442` one `ngx_create_temp_buf(r->pool, len)`, then the fill pass in the same order; `:683` the
    same for early hints (F).
  - `src/http/ngx_http_special_response.c:808`: refresh page sized with `ngx_escape_uri(NULL, ...)` (F).
- **Check:** string-building code allocates once with a precomputed size, and the length pass tests
  the same conditions in the same order as the fill pass. Violations: a growing or reallocating
  buffer, a hand-computed worst case kept apart from the encoder, or a length pass that skips a
  branch the fill pass takes.
- **Applies when:** allocation is costly or cannot be undone (arena or pool) and the size is
  computable.
- **Don't apply when:** the output is streamed, or the size cannot be known without doing expensive
  work twice.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-API-008: Give each container a `_create` that allocates the header from a pool and calls an inline `_init` for storage the caller embeds, both taking the pool, the initial count and the element size, and embed containers in their owning struct with `_init` rather than allocating them separately.

- **Rationale:** containers can live inside larger pool-allocated structs with no extra allocation or
  indirection, and the separately allocated form reuses the same initialisation code.
- **Evidence:**
  - `src/core/ngx_array.c:12-27` with `src/core/ngx_array.h:31-50`: `ngx_array_create` allocates the
    header and calls the inline `ngx_array_init(array, pool, n, size)` (B).
  - `src/core/ngx_list.c:12-27` with `src/core/ngx_list.h`: `ngx_list_create` / `ngx_list_init`, the
    same shape (B).
  - `src/core/ngx_cycle.c:129`, `:139`, `:159`: `cycle->paths`, `cycle->config_dump` and
    `cycle->open_files` embedded and initialised in place (A).
  - `src/event/ngx_event.c:1246`: `ecf->debug_connection` initialised in place (C).
  - `src/os/unix/ngx_control.c:994`: a stack `ngx_array_t` initialised in place (D).
  - `src/http/ngx_http.c:353-402`: each phase's `handlers` array initialised in place (E).
  - `src/http/ngx_http_request.c:609`, `:617`, `:1212`: `headers_out.headers`, `trailers` and
    `headers_in.headers` lists initialised in place (F).
  - Search (in scope): 57 `ngx_array_init`/`ngx_list_init` calls outside the container files in 15
    files, against 25 `_create` calls. Only the array and list containers take this shape; queues and
    rbtrees are intrusive (NGINX-API-009) and take no pool.
- **Check:** a new pool-backed container offers both forms and `_create` calls `_init`; a container
  that is a member of a struct is initialised with `_init`. Violations: a container that can only be
  allocated alone, duplicated initialisation code, or a struct holding a pointer to a separately
  created container it alone owns.
- **Applies when:** containers are often embedded in other objects and memory comes from pools.
- **Don't apply when:** containers are always standalone or owned through a handle.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-API-009: Make linked structures intrusive: embed `ngx_queue_t` or `ngx_rbtree_node_t` in the element struct, recover the element with `ngx_queue_data`/`ngx_rbtree_data` (an `offsetof` macro) or by placing the node first, and supply tree ordering through an insert-function pointer.

- **Rationale:** there is no separate allocation per node, so inserting into a timer tree or posted
  queue cannot fail and costs nothing; one object can sit in several structures; the generic tree
  code never needs to know the key type.
- **Evidence:**
  - `src/core/ngx_queue.h:18-21`, `:106-107`: the two-pointer link and `ngx_queue_data` via
    `offsetof` (B).
  - `src/core/ngx_rbtree.h:34-41`: the tree holds an `insert` function pointer; `:50-51`
    `ngx_rbtree_data`; `src/core/ngx_rbtree.c:44` `tree->insert(*root, node, sentinel)` (B).
  - `src/event/ngx_event.h:97-100`: `timer` and `queue` members embedded in `ngx_event_s`;
    `src/event/ngx_event_timer.c:76` `ngx_rbtree_data(node, ngx_event_t, timer)`;
    `src/event/ngx_event_posted.c:27` `ngx_queue_data(q, ngx_event_t, queue)` (C).
  - `src/core/ngx_connection.c:1435`, `src/core/ngx_open_file_cache.c:107`: `ngx_queue_data` on
    reusable connections and cached files (A).
  - `src/http/ngx_http_cache.h:40-41`: the cache node puts `ngx_rbtree_node_t node` first, then a
    `queue`; `src/http/ngx_http_file_cache.c:1810` `ngx_queue_data(q, ngx_http_file_cache_node_t, queue)` (F).
  - `src/http/ngx_http_core_module.h:468`: locations queued through an embedded `ngx_queue_t` (E).
  - Search (in scope): `ngx_queue_data`/`ngx_rbtree_data` used in 8 files across src/core,
    src/event and src/http.
- **Check:** list and tree membership is a member of the element struct. Violations: a wrapper cell
  holding `void *`, or a generic list that allocates a node per element.
- **Applies when:** objects live in lists or trees in performance-sensitive C code, often in several
  at once.
- **Don't apply when:** the language gives safe generic containers, or objects are shared across
  owners whose lifetimes differ.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-API-010: Pair every callback with a `void *data` context: objects that fire callbacks carry `handler` and `data` fields, and the handler recovers its context from the object it receives.

- **Rationale:** one generic shape (event, pool cleanup, log, resolver context, peer getter, thread
  task, subrequest) lets the core call user code without knowing its types and without allocating
  closures.
- **Evidence:**
  - `src/core/ngx_palloc.h:34-37`: `ngx_pool_cleanup_s` has `handler` and `data` (B).
  - `src/core/ngx_thread_pool.h:17-23`: `ngx_thread_task_s` has `ctx` and a `handler(void *data, ...)` (A).
  - `src/event/ngx_event.h:20`, `:91`: `data` and `handler` in `ngx_event_s` (C).
  - `src/event/ngx_event_connect.h:46-49`: peer `get`, `free`, `notify` with one `data` (C).
  - `src/core/ngx_resolver.h:219-220`: resolver context `handler` and `data`;
    `src/core/ngx_resolver.c:4157` `ctx = ev->data;` (C).
  - `src/http/ngx_http_request.h:359-362`: `ngx_http_post_subrequest_t` is `handler` plus `data` (F).
- **Check:** callback-firing structs expose `handler` plus `data` (or `ctx`); handlers cast `data`
  back. Violations: callbacks with ad hoc argument lists, or a global lookup to find the context.
- **Applies when:** C code calls user-supplied functions.
- **Don't apply when:** the language has closures.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-API-011: Write event handlers to consume until the call returns `NGX_AGAIN` or the event's `ready` flag drops, then re-arm with `ngx_handle_read_event`/`ngx_handle_write_event` (and a timer); have I/O primitives consult and clear the readiness kept on the event before calling the kernel.

- **Rationale:** with edge-triggered epoll (`EPOLLET`) a handler that stops early is never woken
  again; the re-arm helpers hide level/edge differences between event methods. Keeping readiness on
  the event (`ready`, `available`) and clearing `ready` after a short read or write saves the
  syscalls that would only return `EAGAIN`.
- **Evidence:**
  - `src/event/ngx_event.h:205-208`: comment "The event filter requires to do i/o operation until
    EAGAIN: epoll" on `NGX_USE_GREEDY_EVENT` (C).
  - `src/core/ngx_resolver.c:1605-1622`: UDP read loop `do { ... } while (rev->ready)` breaking on
    `NGX_AGAIN`, then `ngx_handle_read_event` (C).
  - `src/event/ngx_event_accept.c:58-78`: accept loop returns on `NGX_EAGAIN` (C).
  - `src/os/unix/ngx_writev_chain.c:25-27`, `src/os/unix/ngx_linux_sendfile_chain.c:65-67`:
    `if (!wev->ready) return in;` before any syscall (D).
  - `src/os/unix/ngx_recv.c:62-65` (EPOLLRDHUP path): returns `NGX_AGAIN` without `recv()` when
    nothing is available; `:173-177` clears `ready` on a short read unless the method is greedy (D).
  - `src/os/unix/ngx_send.c:40-42`: clears `ready` on a short write (D).
  - `src/http/ngx_http_request.c:3817-3848`: lingering-close handler reads until `NGX_AGAIN` or
    `!rev->ready`, re-arms with `ngx_handle_read_event`, then `ngx_add_timer` (F).
- **Check:** each read/write handler loops while ready and ends with the handle-event helper; I/O
  primitives test and update the readiness flags. Violations: a single read per notification,
  direct `epoll_ctl` from protocol code, or a syscall made unconditionally relying on `EAGAIN`.
- **Applies when:** event-driven non-blocking I/O, especially edge-triggered.
- **Don't apply when:** blocking I/O, or level-triggered designs where one read per wakeup is fine.
- **Strength:** core
- **Basis:** both (comment at `src/event/ngx_event.h:205-208`)
- **Transfer:** any language

### NGINX-API-012: Give asynchronous operations one of two fixed shapes: offloaded I/O on an object is one re-entrant function whose first call posts the task and returns `NGX_AGAIN` (or `NGX_DONE`) and whose call after completion returns the result, with the task allocated once and kept on the object; a shared cancellable lookup is `start` / submit / `done`, with `done` called exactly once whatever state the request is in.

- **Rationale:** with the re-entrant shape the caller's path is the same for synchronous and
  offloaded I/O: it is simply called again when the completion event fires, and no task is
  allocated per call. With start/done the handler may run synchronously (literal or cached answer)
  or later; one mandatory `done` lets the library cancel waiters, free timers and defer freeing
  until a late reply arrives, so callers never need to know which case they hit.
- **Evidence:**
  - `src/os/unix/ngx_files.c:105-151`: `ngx_thread_read` allocates `file->thread_task` once,
    returns `ctx->nbytes` when `task->event.complete`, else posts and returns `NGX_AGAIN`; `:479`
    `ngx_thread_write_chain_to_file` has the same shape (D).
  - `src/os/unix/ngx_linux_sendfile_chain.c:380-393`: returns the completed result, else posts the
    sendfile task and returns `NGX_DONE` (D).
  - `src/os/unix/ngx_linux_aio_read.c:43`, `:50`: native AIO keeps `file->aio` on the file (D).
  - `src/core/ngx_output_chain.c:578-598`: the caller returns `NGX_AGAIN` up and is re-run after
    completion (B).
  - `src/http/ngx_http_file_cache.c:702-719`, `:730-738`: the cache reader does the same with AIO and
    thread reads, keeping the task on the cache object (F).
  - `src/core/ngx_resolver.h:233-238`: the public `ngx_resolve_start` / `ngx_resolve_name` /
    `ngx_resolve_name_done` set (C).
  - `src/core/ngx_resolver.c:400-416`: a literal IP is answered in `ngx_resolve_start` with
    `quick = 1`; `:419-421` `NGX_NO_RESOLVER`; `:450-453` a quick context calls the handler at once;
    `:578` `done` on an in-flight context swaps its handler for `ngx_resolver_free_handler` so the
    late reply frees it (C).
  - `src/http/ngx_http_upstream.c:806`, `:1302`: the upstream starts a resolve and calls
    `ngx_resolve_name_done` from its handler (F).
- **Check:** offloaded-I/O helpers keep their state on the owning object and expose one entry point
  that callers simply call again; every successful resolver `start` is matched by one `done` on all
  paths. Violations: separate start/finish calls for offloaded file or socket I/O, a fresh task
  allocation per call, or a lookup API that requires the caller to know whether the callback already
  fired before cleaning up.
- **Applies when:** a synchronous API sometimes completes asynchronously in an event loop, or
  cancellable lookups are shared by many callers.
- **Don't apply when:** the language has coroutines or async/await that give the same effect more
  plainly, or the operation always completes synchronously.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-API-013: Give every helper that can fail the log explicitly, as an argument (usually the last) or as the `log` field of the object it operates on.

- **Rationale:** errors land in the log of the connection, file, pool or cycle concerned, with its
  context (connection number, client, action), and no helper depends on a global logger.
- **Evidence:**
  - `src/os/unix/ngx_thread.h:22-34`: every mutex and condition function ends in `ngx_log_t *log`;
    `src/os/unix/ngx_channel.h:25-31` and `src/os/unix/ngx_os.h:38-42` the same (D).
  - `src/os/unix/ngx_shmem.h:19` and `src/os/unix/ngx_files.h:26`: objects carry `log`; used at
    `src/os/unix/ngx_shmem.c:22` (`shm->log`) and `src/os/unix/ngx_files.c:43` (`file->log`) (D).
  - `src/os/unix/ngx_alloc.h:16`, `src/core/ngx_palloc.h:75`: `ngx_alloc(size, log)`,
    `ngx_create_pool(size, log)`; the pool keeps it (`ngx_palloc.h:64`) (B).
  - `src/core/ngx_connection.h:141`, `:234`: connections carry `log`; `ngx_get_connection(s, log)`;
    `src/core/ngx_file.h:24` files carry `log` (A).
  - `src/event/ngx_event.h:95`, `src/event/ngx_event_connect.h:62`, `src/core/ngx_resolver.h:152`:
    events, peer connections and the resolver carry `log` (C).
  - Exception: the signal handler, which has no context, uses the global `ngx_cycle->log`
    (`src/os/unix/ngx_process.c:445`).
- **Check:** any function that logs gets its log from a parameter or from the object passed in.
  Violation: a helper reaching for `ngx_cycle->log` while a contextual log exists.
- **Applies when:** many concurrent contexts (connections, requests) share one process.
- **Don't apply when:** a single-context tool where one global logger is the only log.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-API-014: Pass calls with many options a parameter struct that the caller zeroes with `ngx_memzero` and fills by field name, rather than a long argument list.

- **Rationale:** new options default to zero for every existing caller, and each call site names the
  options it sets.
- **Evidence:**
  - `src/core/ngx_inet.h:106`: `ngx_url_t`, the options struct for `ngx_parse_url` (B).
  - `src/core/ngx_syslog.c:124-127`: `ngx_memzero(&u, sizeof(ngx_url_t)); u.url.data = ...;` (A).
  - `src/core/ngx_resolver.c:266-269`, `src/event/ngx_event.c:1174-1175`: the same (C).
  - `src/os/unix/ngx_control.c:158-161`: the same (D).
  - `src/http/ngx_http_core_module.c:5058-5062`: `ngx_memzero(&ccv, ...); ccv.cf = cf; ccv.value = &uri;
    ccv.complex_value = &cv;`; `src/http/ngx_http_script.c:221-233` the script compile struct zeroed
    then filled (E).
  - Search (in scope): 21 `ngx_memzero(&x, sizeof(<options type>))` calls for `ngx_url_t`,
    `ngx_regex_compile_t`, `ngx_http_script_compile_t`, `ngx_http_compile_complex_value_t` and
    `ngx_hash_keys_arrays_t` in 9 files.
- **Check:** every caller of an options-struct function zeroes the struct before setting fields.
  Violations: a stack struct passed partly initialised, or a function grown past about six
  parameters instead.
- **Applies when:** a function has many optional knobs.
- **Don't apply when:** all parameters are required; a plain argument list is clearer.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-API-015: Keep the version in one header as both an integer and a string, and have tooling and the module loader read it from there.

- **Rationale:** one source of truth: the release makefile derives tarball names from it, and the
  dynamic-module loader compares a module's compiled-in version with the binary's, so a module built
  against another release is refused.
- **Evidence:**
  - `src/core/nginx.h:12-13`: `nginx_version 1031012` and `NGINX_VERSION "1.31.12"` (A).
  - `src/core/ngx_module.c:170-174`: a module whose `version` differs from `nginx_version` is
    rejected (A).
  - `misc/GNUmakefile:2-3`: `VER` is grepped from `src/core/nginx.h` (G); `auto/lib/perl/make:27`
    does the same (G).
  - `.github/workflows/check-version-bump.yaml:21-26`: CI requires the first commit after the last
    release tag to be a "Version bump" (G).
- **Check:** the version number is written once; build tooling, packaging and run-time compatibility
  checks read it from that place. A second hard-coded copy is a violation.
- **Applies when:** a program is released in versions and loads separately compiled plug-ins.
- **Don't apply when:** never quite; at minimum keep one source of the version.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-API-016: Give every configure option one of the fixed forms `--with-X`, `--without-X`, `--with-X=dynamic`, `--with-X=PATH` or `--X-path=PATH`, list it in `--help`, and reject unknown options.

- **Rationale:** a small grammar makes options guessable and lets one `case` statement parse them
  all. Default-on features get only a `--without-` form and default-off ones only a `--with-` form,
  so the spelling tells the user the default. Failing on an unknown option stops a typo from silently
  building something else.
- **Evidence:**
  - `auto/options:245-252`: default-off modules have only `--with-http_*_module`; `:251` the
    `=dynamic` variant.
  - `auto/options:271-275`: default-on modules have only `--without-http_*_module`.
  - `auto/options:203-207`: `--sbin-path=*`, `--conf-path=*` and similar.
  - `auto/options:388`, `:394`, `:423`: `--with-pcre=*`, `--with-openssl=*`, `--with-zlib=*` take a
    library source path.
  - `auto/options:435-438`: any other option prints "invalid option" and exits 1.
  - `auto/options:450`, `:481`, `:508`: the `--help` text lists each option.
  - Exceptions: `--with-pcre`/`--without-pcre` toggle a detected library both ways
    (`auto/options:386-387`), and `--test-build-*` options (`:430-433`) exist only for CI builds.
- **Check:** each option follows one of the forms; the `with`/`without` prefix matches the default;
  every option appears in help; an unrecognised option is fatal. Violations: a module option that
  toggles both ways, or one silently ignored when misspelt.
- **Applies when:** a build or tool exposes many feature switches.
- **Don't apply when:** the build is driven by a configuration file or a standard system (CMake
  options, Cargo features) that already defines the grammar.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## ERR: Error handling

### NGINX-ERR-001: Test every allocation on the next statement with `if (p == NULL)` and return the caller's failure value without logging; allocation failure is logged once, inside the lowest-level allocator.

- **Rationale:** `ngx_alloc` and `ngx_memalign` already log the failed size against the pool's log,
  so an out-of-memory condition produces one log line, and each of the hundreds of call sites stays
  a three-line check that is easy to audit. nginx keeps running under memory pressure, so an
  unchecked allocation would be a crash.
- **Evidence:**
  - `src/os/unix/ngx_alloc.c:22-26`: `malloc` failure logged at EMERG with the size; `:57-63` the
    same for `posix_memalign`.
  - `src/core/ngx_palloc.c:23-26`, `:186-189`: the pool code above it only returns `NULL`.
  - `src/core/ngx_array.c:17-20`, `src/core/ngx_buf.c:17-25`: container and buffer helpers test and
    return `NULL`.
  - `src/core/ngx_cycle.c:75-79`, `src/core/nginx.c:1142-1145`, `src/core/ngx_conf_file.c:767-775`:
    runtime and configuration code (area A).
  - `src/event/ngx_event.c:750-754`, `src/core/ngx_resolver.c:143-146` (area C).
  - `src/os/unix/ngx_user.c:30-33` (area D).
  - `src/http/ngx_http.c:140-143` returns `NGX_CONF_ERROR`; `src/http/ngx_http_core_module.c:3524-3527`
    returns `NULL`; `src/http/ngx_http_variables.c:808-811` returns `NGX_ERROR` (area E).
  - `src/http/ngx_http_request.c:589-592` (area F).
  - Search (my script over scope, excluding the allocator files): 463 assignments from
    `ngx_palloc/pcalloc/pnalloc/alloc/calloc/array_push(_n)/list_push/array_create/list_create/
    create_temp_buf/calloc_buf/alloc_chain_link/create_pool/pool_cleanup_add`; 454 are followed
    directly by `if (x == NULL)`, 7 more after one blank line (e.g. `src/core/ngx_open_file_cache.c:366-370`),
    one behind an `#if` and one folded into `if (vv && ...)` (`src/http/ngx_http_variables.c:716-718`).
    Only one failure branch logs: `src/core/ngx_cycle.c:793-797`, the fatal startup case.
- **Check:** after each allocation call the next statement is a `NULL` test whose branch returns
  `NULL`, `NGX_ERROR`, `NGX_CONF_ERROR` (or, on the request path, finalizes the request with 500).
  Violations: an allocation used before it is tested, several allocations tested together later,
  or a caller logging "out of memory" again. Exception: a subsystem that turns off its allocator's
  own message to log with more context (the slab pool's `log_nomem`, used by
  `src/http/ngx_http_file_cache.c:951-955`).
- **Applies when:** allocation can fail, the program must survive it, and all allocation goes
  through a small set of wrappers that can log.
- **Don't apply when:** the allocator aborts on failure by design, or the failure needs caller
  context (such as a user-supplied size) that the allocator cannot know.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-ERR-002: Log a failure once, where it happens, as `ngx_log_error(level, log, err, "<call>() failed ...")` with errno saved into a local `err` first, the wrapper's `_n` name for wrapped calls, and the object quoted; callers pass the status up without logging again.

- **Rationale:** the site that saw errno knows the call, the file name or address and the right
  level. The logger appends the errno text uniformly (`ngx_log_errno`), so messages are greppable
  and never format `strerror` by hand; saving errno first stops a later call from overwriting it.
  Logging again higher up would duplicate the line and lose that detail; the context the callee
  cannot know is added by the log handler instead (NGINX-ERR-010).
- **Evidence:**
  - `src/core/ngx_log.c:144-146`: the `err` argument is appended by `ngx_log_errno`.
  - `src/core/ngx_cycle.c:394-398`: `ngx_open_file_n " \"%s\" failed"` with `ngx_errno` and the
    file name; the callers at `:351-363` only `goto failed`.
  - `src/core/ngx_conf_file.c:325-329`: `ngx_conf_handler` has already logged, the caller only jumps.
  - `src/core/ngx_file.c:291-297`: errno saved in `err`, tested, then logged with `ngx_create_dir_n`.
  - `src/event/ngx_event_connect.c:46-49` `ngx_socket_n " failed"`;
    `src/event/modules/ngx_epoll_module.c:627-630` `"epoll_ctl(%d, %d) failed"`;
    `:800-806` errno saved before `ngx_time_update()` can clobber it.
  - `src/os/unix/ngx_files.c:42-45` `"pread() \"%s\" failed"`; `src/os/unix/ngx_process.c:119-120`;
    `src/os/unix/ngx_shmem.c:21-23`.
  - `src/os/unix/ngx_process.c:328` and `:466`: the signal handler saves errno at entry and restores
    it with `ngx_set_errno(err)` at exit.
  - `src/os/unix/ngx_thread_mutex.c:83-85`: pthread calls return the error, which is stored and
    passed as `err` in the same way.
  - `src/http/ngx_http_upstream.c:1606-1613`: `ngx_event_connect_peer` failure is not logged again
    by the HTTP caller, which only finalizes.
  - Searches over scope: 108 `"...() ... failed"` messages in 36 files; 59 `_n " ... failed"` in 20
    files; 67 `err = ngx_errno;` / `err = ngx_socket_errno;` in 29 files across all six source
    areas; no `strerror(` outside `src/os/unix/ngx_errno.c` (resolver codes use their own
    `ngx_resolver_strerror`). Of 758 literal log messages, the only ones starting with a capital
    begin with an acronym (`PCRE`, `JIT`, `DNS`, `OS`, `URI`).
- **Check:** each failed system or library call is followed by one log call that names the call
  with `()` (or its `_n` macro), quotes the object, and passes errno as the third argument; if
  anything runs between the call and the log, errno is first copied to `err`. On the error branch
  after a call to an nginx function there is only propagation. Violations: `strerror` text in a
  message, errno read after another call, a silent failure return from a system call, or a
  "foo() failed" log wrapped around a callee that already logged.
- **Applies when:** layered code writes to a central operator log.
- **Don't apply when:** a library must not log and returns rich errors to its caller instead (see
  NGINX-ERR-008), or logs are structured records where fields replace message conventions.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-003: Choose the log level by who is at fault: EMERG for configuration and fatal startup, ALERT for broken invariants and unexpected system failures, CRIT for resource exhaustion and file I/O failures, ERR for request, limit and upstream failures, INFO for peer-caused network and protocol errors, debug for EAGAIN/EINTR.

- **Rationale:** operators can filter routine client noise from real faults and tell from the
  level alone whether nginx, the system, the configuration or the peer is at fault; ALERT means
  "investigate, possibly a bug", and routine non-blocking conditions never reach the error log.
- **Evidence:**
  - Level computed from errno: `src/event/ngx_event_accept.c:80-87` (default ALERT,
    `ECONNABORTED` ERR, `EMFILE`/`ENFILE` CRIT); `src/event/ngx_event_connect.c:234-252`
    (refused/unreachable ERR, others CRIT); `src/event/modules/ngx_epoll_module.c:808-822`
    (`EINTR` INFO, else ALERT); `src/core/ngx_connection.c:1640-1660` `ngx_connection_error`: peer
    errnos at INFO or ERR, anything else ALERT.
  - EMERG: `src/core/nginx.c:1237-1241` bad `working_directory`; `src/os/unix/ngx_daemon.c:19`
    `fork()`; `src/os/unix/ngx_process_cycle.c:834-836` `setgid()`.
  - ALERT: `src/os/unix/ngx_process.c:119` `socketpair()`; `src/http/ngx_http_core_module.c:1910-1912`
    "header already sent"; `src/http/ngx_http_variables.c:628-630` unknown variable index;
    `src/http/ngx_http_request.c:3951-3952` "http request count is zero".
  - CRIT: `src/os/unix/ngx_files.c:43` `pread()` on a file; `src/http/ngx_http_variables.c:1737-1739`
    `ngx_realpath_n`; `src/http/ngx_http_upstream.c:2216-2218` `ngx_tcp_push_n`, `:4882-4884`
    `ngx_delete_file_n`.
  - ERR: `src/http/ngx_http_core_module.c:1020-1022` and `src/http/ngx_http_request.c:2245-2248`
    body over `client_max_body_size`; `src/http/ngx_http_core_module.c:1100-1102` rewrite cycle;
    `src/http/ngx_http_upstream.c:2552-2554` "upstream prematurely closed connection".
  - INFO: `src/http/ngx_http_request.c:1178-1180`, `:1232-1233`, `:1498-1499` client protocol errors.
  - NOTICE for process lifecycle: `src/os/unix/ngx_process.c:206` "start %s %P".
  - debug: `src/os/unix/ngx_recv.c:184-186` "recv() not ready".
  - Search: of the 30 `"client sent ...` messages in scope, 24 are logged at INFO directly, 4 are
    entries of the `ngx_http_client_errors` table logged at INFO (`ngx_http_request.c:68-77`,
    `:1232`), and 2 ("invalid chunked body", `ngx_http_request_body.c:917`, `:1260`) at ERR; none at
    ALERT or CRIT.
- **Check:** classify each `ngx_log_error` by cause; where several errnos are possible, the code
  computes `level` from the errno before logging. Violations: client-triggered conditions at
  ALERT/CRIT/EMERG, an internal "cannot happen" at ERR or INFO, or EAGAIN logged above debug. The
  ALERT/CRIT boundary for unexpected system-call failures is not sharp in the code (connect
  failures use CRIT, socket setup uses ALERT), so audit only the coarse classes.
- **Applies when:** a long-running network server whose log mixes client-caused and server-caused
  failures and is read by operators.
- **Don't apply when:** a tool where every failure is fatal and reported once, or logs go to a
  structured system with its own classification.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-004: In a function that holds resources or saved state, leave failure paths through `goto` to a named label at the end (`failed:`, `done:`) that releases everything in one place.

- **Rationale:** cleanup written once cannot drift between branches, needs no flag variables or
  nested `if`s, and runs the same way on every exit; the label name says what kind of exit it is.
- **Evidence:**
  - `src/core/ngx_conf_file.c:332-357`: `failed:` sets `rc = NGX_ERROR` and falls into `done:`,
    which frees the buffer, closes the fd and restores `cf->conf_file`.
  - `src/core/ngx_file.c:812-814` presets `rc = NGX_ERROR`; `:908-928` `failed:` closes both fds and
    frees the buffer on success and failure alike.
  - `src/core/ngx_syslog.c:360-367`: `failed:` closes the socket.
  - `src/core/ngx_regex.c:249-261` (`failed:` and `nomem:` build the error text);
    `src/core/ngx_inet.c:1193-1196` (`failed:` frees the `addrinfo`).
  - `src/event/ngx_event_connect.c:313-318` closes the half-set-up connection;
    `src/core/ngx_resolver.c:1365-1370`; `src/event/ngx_event_accept.c:480-502` the helper form
    (`ngx_close_accepted_connection` called from every error branch, e.g. `:159-173`).
  - `src/os/unix/ngx_files.c:649-656`; `src/os/unix/ngx_errno.c:177`, `:192`, `:202-207` (two
    malloc failures, one report).
  - `src/http/ngx_http.c:342-346` restores `*cf = pcf`; `:617-621` restores `*ctx = saved`;
    `:1741-1745` destroys `ha.temp_pool`.
  - `src/http/ngx_http_file_cache.c:951-955`, `:993-997`: `failed:` releases the shared-memory lock.
  - Search: 40 `failed:` labels in 17 files and 27 `done:` labels in 13 files, spread over all six
    source areas; labels sit at column 0. Backward jumps exist only to retry labels (`again:`,
    `eintr:`, 10 in scope).
- **Check:** a function that acquires two or more resources (or saves state it must restore) has
  one cleanup label or one close helper, and every error branch reaches it. Violations: cleanup
  duplicated before several `return`s, an early return that skips the release, or a backward
  `goto` that is not a retry.
- **Applies when:** C or similar code without destructors, `defer` or `finally`.
- **Don't apply when:** the language has scoped cleanup (RAII, `defer`, `finally`, context
  managers).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### NGINX-ERR-005: Classify the result of a non-blocking socket call the same way everywhere: EAGAIN means "not ready" (debug log, clear `ready`, return `NGX_AGAIN` or go back to the event loop), EINTR is retried, and anything else is an error.

- **Rationale:** the three outcomes need different handling by callers; making the split in the
  same order everywhere keeps recv, send, writev, sendfile, sendmsg, accept and recvmsg
  behaving alike, and keeps routine EAGAIN out of the error log.
- **Evidence:**
  - Full shape in the OS primitives (area D): `src/os/unix/ngx_writev_chain.c:206-231` (`eintr:`
    label, `switch (err)`: `NGX_EAGAIN` returns `NGX_AGAIN`, `NGX_EINTR` does `goto eintr`, default
    sets `c->write->error = 1` and calls `ngx_connection_error`); identical in
    `src/os/unix/ngx_linux_sendfile_chain.c:256-281` and `src/os/unix/ngx_udp_sendmsg_chain.c:416-438`;
    the `do { } while (err == NGX_EINTR)` form in `src/os/unix/ngx_recv.c:182-200` and
    `src/os/unix/ngx_udp_recv.c:51-69`, which also clear `rev->ready` and set `rev->error`;
    file writes retry EINTR the same way, `src/os/unix/ngx_files.c:404-415`.
  - Event layer (area C): `src/event/ngx_event_accept.c:71-77` and `src/event/ngx_event_udp.c:89-100`:
    EAGAIN logged at debug ("not ready") and the handler returns; anything else is logged as a
    failure.
  - HTTP (area F): `src/http/ngx_http_request.c:707-715`: a direct `recv(MSG_PEEK)` that gets
    EAGAIN clears `rev->ready`, arms the timer and re-registers the read event.
- **Check:** every direct non-blocking socket call has the three branches. Violations: EAGAIN
  treated as an error or logged above debug, EINTR not retried in a primitive, or an error that
  does not set the event's `error` flag in the `src/os/unix` primitives. Only the OS primitives
  carry the full three-way form with the `error` flag and `ngx_connection_error`; the other layers
  show the EAGAIN half.
- **Applies when:** non-blocking sockets in an event loop.
- **Don't apply when:** blocking I/O, or a runtime that hides EINTR/EAGAIN.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-ERR-006: Log failures that do not change the outcome and carry on: cleanup failures (close, munmap, attribute destroy) are logged without altering the result, failed optional settings carry a `", ignored"` suffix, and deliberately ignored return values carry a `(void)` cast.

- **Rationale:** a resource that fails to close should not turn a success into an error, but must
  not vanish silently; the suffix tells the operator nginx continued on purpose, and the cast tells
  the reader (and lint) that dropping a result was a decision.
- **Evidence:**
  - `src/core/ngx_cycle.c:1070-1073` and `src/core/ngx_syslog.c:362-365`: close failure at ALERT,
    not propagated.
  - `src/os/unix/ngx_files.c:663-671`: munmap failure (CRIT) and close failure (ALERT) logged in a
    `void` function; `src/os/unix/ngx_shmem.c:63-66`; `src/os/unix/ngx_thread_mutex.c:105-109`.
  - `src/core/ngx_connection.c:237-241` `"getsockopt(SO_RCVBUF) %V failed, ignored"`;
    `src/event/ngx_event_connect.c:71-73`; `src/event/ngx_event.c:515-517`;
    `src/os/unix/ngx_process_cycle.c:851-853` `"initgroups(%s, %d) failed, ignored"`.
  - `(void)`: `src/event/ngx_event.c:248` `(void) ngx_process_events(...)`, `:1277` `(void) close(fd)`;
    `src/core/ngx_resolver.c:892`, `:1566` `(void) ngx_resolver_send_query(...)`;
    `src/os/unix/ngx_files.c:287` `(void) unlink(...)`; `src/http/ngx_http_core_module.c:1026`
    `(void) ngx_http_discard_request_body(r)`; `src/http/ngx_http_file_cache.c:945`.
  - Searches over scope: 38 `"failed, ignored"` messages in 6 files (areas A, C, D); 95 statements
    beginning `(void) <call>(` in 30 files across all six source areas.
- **Check:** every cleanup call's return is tested and logged without overriding the main result;
  non-fatal setting failures say "ignored"; a status-returning call whose result is dropped has
  `(void)`. Violations: an unchecked `close()`, a cleanup failure that turns success into error,
  or a bare call to a status-returning function. Known exception in scope:
  `src/os/unix/ngx_control.c` calls `ngx_close_socket(fd)` bare on its error paths (e.g. `:206`).
- **Applies when:** long-running processes where leaked or half-closed resources matter.
- **Don't apply when:** a short-lived tool where cleanup failures at exit are irrelevant.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-007: When a forked worker cannot initialise, log the failure, mark the spot with `/* fatal */` and `exit(2)`; the master treats exit code 2 as "do not respawn".

- **Rationale:** a worker that fails during setup will fail again; respawning it in a loop would
  flood the log and burn CPU.
- **Evidence:**
  - `src/os/unix/ngx_process_cycle.c:834-838` (EMERG `setgid()` then `/* fatal */ exit(2)`),
    `:917-920` (ALERT `chdir()`), `:976-977`.
  - `src/os/unix/ngx_process.c:551-556`: "exited with fatal code %d and cannot be respawned"
    clears `respawn`.
  - `src/event/ngx_event.c:686-688`: worker event init uses the same idiom. The master's own fatal
    path uses `/* fatal */ exit(1)` (`src/core/ngx_cycle.c:649-651`).
  - Search: 13 `exit(2)` in scope (12 in `ngx_process_cycle.c`, 1 in `ngx_event.c`), each preceded
    by `/* fatal */`; the log calls before them in `ngx_process_cycle.c` are EMERG (5) or ALERT (1).
- **Check:** in child-process init paths every unrecoverable failure exits with the agreed fatal
  code. Violations: returning normally, `abort()`, or an exit code that triggers respawn.
- **Applies when:** a supervisor process restarts crashed workers.
- **Don't apply when:** there is no supervisor, or an external one (systemd etc.) owns the restart
  policy.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### NGINX-ERR-008: Library-level parsers and compilers return the error text through a field of their request struct and leave logging to the caller.

- **Rationale:** the same parser serves configuration time, where the caller reports with file and
  line, and run time, where it logs with connection context, so it must not choose the log itself.
- **Evidence:**
  - `src/core/ngx_inet.h:105` `char *err` in `ngx_url_t`; `src/core/ngx_inet.c:735-737`, `:743-745`,
    `:845-847`, `:1141-1143`: static messages assigned before `return NGX_ERROR`. `ngx_inet.c`
    contains no `ngx_log_error` call at all.
  - `src/core/ngx_regex.h:53` `ngx_str_t err` (caller-supplied buffer); `src/core/ngx_regex.c:166-171`,
    `:249-261`: message formatted into it with `ngx_snprintf`.
  - `src/http/ngx_http_core_module.c:4128-4132`: the caller reports `u.err` through
    `ngx_conf_log_error`.
- **Check:** parse and compile helpers set the error field and return `NGX_ERROR`, with no log call
  inside. Violations: a helper that logs directly, or one that fails with no reason.
- **Applies when:** a helper is used from both configuration and request contexts.
- **Don't apply when:** the helper always runs in one context with a log at hand.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-009: Report configuration errors with `ngx_conf_log_error(NGX_LOG_EMERG, cf, 0, ...)`, quoting user input as `\"%V\"`, then return `NGX_CONF_ERROR`; report tolerated problems at `NGX_LOG_WARN` and carry on.

- **Rationale:** `ngx_conf_log_error` appends `in file:line` (or `in command line`), so a bad
  directive stops startup pointing at the exact place, and quoting shows the offending token;
  warnings keep a usable configuration running.
- **Evidence:**
  - `src/core/ngx_conf_file.c:997-1028`: the function adds `in %s:%ui` or `in command line`;
    `:268`, `:278-279` parser errors at EMERG; `:1418-1419` `"duplicate value \"%s\""` at WARN.
  - `src/event/ngx_event.c:1048-1051` `"invalid number \"%V\""` then `NGX_CONF_ERROR`.
  - `src/http/ngx_http_core_module.c:3240-3242` `"invalid location modifier \"%V\""`, `:4471-4473`;
    `src/http/ngx_http.c:2129-2131` WARN `"duplicate MIME type \"%V\""` and `goto next`;
    `src/http/ngx_http_variables.c:458-460`; `src/http/ngx_http_script.c:550-553`.
  - `src/http/ngx_http_upstream.c:6515-6517` `"no servers are inside upstream"`.
  - Search: 196 `ngx_conf_log_error(` calls in 18 in-scope files across areas A, B, C, E, F; with a
    literal level, 174 are EMERG and 20 WARN. 89 of the 103 messages that print a `%V` quote it as
    `\"%V\"`; the unquoted ones print addresses or pre-formatted text (e.g. `ngx_http.c:1354-1356`
    "duplicate listen options for %V").
- **Check:** configuration-time failures go through `ngx_conf_log_error` at EMERG with the user's
  token quoted, then return the configuration error value; non-fatal ones use WARN and do not
  return an error. Violations: `ngx_log_error` for a configuration problem (loses file:line), or a
  tolerated problem that stops startup.
- **Applies when:** a configuration file is parsed at startup or reload.
- **Don't apply when:** configuration arrives through an API that returns structured errors.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-010: Give every log message its context through `log->action` (a gerund phrase set at each phase change) and a log handler that appends the object's identity, so call sites need not format it.

- **Rationale:** messages stay short at the call site, yet each line says what was being done and
  for whom ("... while reading response header from upstream, client: ..., request: ...").
- **Evidence:**
  - `src/core/ngx_log.c:148-149`: for any level above debug the core logger calls `log->handler`;
    `src/core/ngx_log.h:58-70` the `handler`, `data` and `action` fields.
  - `src/core/ngx_syslog.c:294-297`: the syslog peer's log copy gets its own handler and
    `action = "logging to syslog"`.
  - `src/core/ngx_resolver.c:1302-1306` (`action = "resolving"`) and `:4498-4513` (handler prints
    `" while %s"` and the resolver address); `src/event/ngx_event_pipe.c:31`, `:47` ("sending to
    client", "reading upstream").
  - `src/http/ngx_http_request.c:322-324`, `:523`, `:1220`, `:3362`, `:3523`: "waiting for request",
    "reading client request line", "reading client request headers", "closing request",
    "keepalive"; `:4132-4135` `" while %s"`; `:4166-4170` onward appends server, request,
    upstream and host.
  - `src/http/ngx_http_upstream.c:1585`, `:2187`, `:2475`, `:4918`: "connecting to upstream",
    "sending request to upstream", "reading response header from upstream", "sending to client".
  - Search: 33 `log->action = "..."` assignments in scope (18 in `ngx_http_request.c`, 13 in
    `ngx_http_upstream.c`, 2 in `ngx_event_pipe.c`, plus the resolver and syslog `log.action`).
- **Check:** wherever a handler moves to a new I/O phase, the action string is updated; a component
  with its own log copy installs a handler and data. Violations: a phase change that leaves a stale
  action, or a call site hand-formatting the client address or URI into its message.
- **Applies when:** servers whose errors must be traced to a connection, request or peer.
- **Don't apply when:** structured logging already carries the context as fields.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-011: End request handling only through the teardown entry points: `ngx_http_finalize_request(r, rc)` for every normal or error outcome, `ngx_http_close_request(r, rc)` for hard failures, `ngx_http_close_connection(c)` before a request exists.

- **Rationale:** finalization depends on subrequests, reference counts, keepalive, lingering close
  and post-actions; centralising it means no handler frees request memory or closes sockets itself.
- **Evidence:**
  - `src/http/ngx_http_request.c:2736` onward: the finalizer dispatches on `rc`.
  - `src/http/ngx_http_request.c:3941-3958`: `ngx_http_close_request` decrements the count and frees
    only at zero.
  - `src/http/ngx_http_request.c:226-229`, `:412-416`: before a request exists, failures call
    `ngx_http_close_connection`.
  - `src/http/ngx_http_request.c:1181` protocol error to `finalize_request(r, 400)`; `:1216`
    list-init failure to `close_request(r, 500)`.
  - `src/http/ngx_http_upstream.c:4787` onward: every upstream failure funnels into
    `ngx_http_upstream_finalize_request`, which ends in `ngx_http_finalize_request` (`:4956`).
  - Search: 39 `ngx_http_finalize_request(` in `ngx_http_request.c`, 16 in `ngx_http_upstream.c`,
    7 in `ngx_http_request_body.c`. `ngx_destroy_pool` on a request pool appears only in
    `ngx_http_alloc_request` setup failures (`:591`-`:636`, before the request is handed out) and in
    the free functions (`:4064`, `:4121`).
- **Check:** on the request path, look for direct `ngx_destroy_pool(r->pool)`,
  `ngx_close_connection` or `close(fd)` outside the teardown functions; every error branch in a
  handler ends in one of the entry points or returns a code that a caller passes to one.
- **Applies when:** long-lived asynchronous requests with shared ownership and several ways to end.
- **Don't apply when:** synchronous code with a single owner, where scoped cleanup suffices.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-ERR-012: Configure stops with `exit 1` and a message naming the missing prerequisite and the ways to resolve it, and keeps accepting deprecated options with warnings printed after the summary.

- **Rationale:** a build that quietly omits a requested feature fails later in production; failing
  at configure time with the exact options turns it into one obvious fix. Removing an option would
  break packagers' scripts, so retired options are accepted with a warning, collected so it does
  not scroll away among probe output.
- **Evidence:**
  - `auto/lib/conf:10-19`: rewrite module without PCRE names `--without-http_rewrite_module` and
    PCRE, then `exit 1`; `auto/lib/pcre/conf:223-232` the same, also naming `--with-pcre=<path>`.
  - `auto/unix:606-613`: `--with-file-aio` with no supported AIO names the supported platforms and
    exits; `auto/cc/conf:159-162`: an `--with-ld-opt` value that does not link is fatal.
  - `auto/options:230-233` `--with-ipv6` only appends a warning to `NGX_POST_CONF_MSG`;
    `:307-311` an old name still works and the warning names its replacement; `:326-336`;
    `:397-421` obsolete MD5/SHA1 options accepted with a warning (11 `NGX_POST_CONF_MSG` appends in
    `auto/options`).
  - `auto/summary:82`: `NGX_POST_CONF_MSG` is printed as the last configure output.
  - Search: 27 `exit 1` in 21 `auto/` files; 23 `error:` messages in 19.
- **Check:** when a requested feature cannot be built, configure exits non-zero naming the option
  and the alternatives; a retired option is still recognised, does the nearest equivalent or
  nothing, and warns at the end. Violations: silently building without a requested feature,
  removing an option outright, or warning in the middle of probe output.
- **Applies when:** a build with optional features and external prerequisites, consumed by scripts
  and packagers.
- **Don't apply when:** a feature is "use if available" and the user did not request it, or the
  build interface carries no compatibility promise.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## MEM: Memory and ownership

### NGINX-MEM-001: Allocate from a pool owned by the object whose lifetime the memory shares (cycle, connection, request, `cf->temp_pool` for parse-time scratch), passed explicitly; never free pool memory piece by piece, release it by destroying the pool.

- **Rationale:** lifetimes follow the request, connection or configuration, so there are no frees to
  forget on error paths, freeing is one walk over a few blocks, and parse-time scratch goes away in
  one call after configuration.
- **Evidence:**
  - `src/core/ngx_palloc.c:46-59`: `ngx_destroy_pool` runs cleanups, then frees every block and large
    allocation; `:277-293`: `ngx_pfree` only searches the large list.
  - Containers record their pool: `src/core/ngx_array.h:21`, `src/core/ngx_list.h:30`,
    `src/core/ngx_radix_tree.h:30`.
  - `src/core/ngx_cycle.c:69-75` cycle pool; `:262` and `:781` the configuration `temp_pool`
    created and destroyed around parsing.
  - `src/event/ngx_event_accept.c:159-177`: connection pool and allocations from it; `:495-497`
    destroyed on close.
  - `src/os/unix/ngx_linux_aio_read.c:32`, `src/os/unix/ngx_user.c:30`: OS helpers allocate from the
    pool they are passed.
  - `src/http/ngx_http.c:895`, `:904`, `:1249` location queues and port list in `cf->temp_pool`;
    `:757` the final array in `cf->pool`; `src/http/ngx_http_variables.c:2781` keys in the temp
    pool, `:808` value in `r->pool`.
  - `src/http/ngx_http_request.c:584-595`: the request is allocated inside its own pool;
    `:609-614` setup failure is cleaned up by destroying it; `src/http/ngx_http_upstream.c:1671-1681`
    and `:4858-4860` the upstream connection's own pool.
  - The request goes further: `src/http/ngx_http_request.c:4056-4064` clears `r->pool` before
    destroying it (the comment says this is to catch a double close), and `:3987-3990` tests for it.
    This clearing is specific to the request; connection close does not do it (`:4117-4121`).
  - Search over scope: 276 `ngx_palloc/pcalloc/pnalloc` calls against 37 `ngx_alloc/ngx_calloc`;
    `ngx_pfree` has 6 call sites, all freeing large buffer starts (`src/http/ngx_http_request.c:457`,
    `:3465`, `:3486`, `:3500`, `:3670`; `src/event/ngx_event_pipe.c:470`).
- **Check:** allocating functions take an `ngx_pool_t *` or an object that owns one; data that
  outlives parsing does not come from the temp pool; per-request data does not come from the
  configuration pool. Violations: `ngx_alloc`/`malloc` for request or connection data, `ngx_pfree`
  on small objects, or hand-written teardown that duplicates what the pool would do.
- **Applies when:** work comes in well-defined units (request, connection, configuration
  generation) with bounded lifetimes.
- **Don't apply when:** objects outlive any single unit unpredictably, or memory must be returned
  while the unit is still running; the pool then grows without bound.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-MEM-002: Tie non-memory resources to a pool or request with a cleanup entry (`ngx_pool_cleanup_add`, `ngx_http_cleanup_add`) reserved before the resource is acquired, set `handler` and `data` once the resource exists, and disarm the entry by clearing its handler when the owner releases the resource normally.

- **Rationale:** if the cleanup slot were added after the acquisition and the add failed, the
  resource would leak with nothing to free it; reserving the slot first means that once the resource
  exists its release is guaranteed, however the owner ends (client abort, timeout, error elsewhere).
  Clearing the handler on a normal release prevents a second release.
- **Evidence:**
  - `src/core/ngx_palloc.h:34-38` and `src/http/ngx_http_request.h:349-353`: the `{ handler, data,
    next }` node; `src/core/ngx_palloc.c:311-338` and `src/http/ngx_http_core_module.c:2753-2775`:
    the add functions start with `handler = NULL`.
  - `src/core/nginx.c:1671-1685`: cleanup added, then `ngx_dlopen`, then `cln->handler =
    ngx_unload_module`.
  - `src/core/ngx_file.c:192-221`: cleanup added before the open loop; `handler` set only when an
    fd is obtained. Same in `src/core/ngx_open_file_cache.c:181-195`.
  - `src/core/ngx_regex.c:731-742`: cleanup reserved before the studies list is created.
  - `src/core/ngx_resolver.c:153-159`, `src/event/ngx_event_udp.c:477-483`: for an object that already
    exists, the entry is added and armed at once (area C).
  - `src/http/ngx_http_upstream.c:732-740`: upstream registers its cleanup and keeps
    `u->cleanup = &cln->handler`; `:4795-4802` finalize disarms it with `*u->cleanup = NULL`.
  - `src/core/ngx_palloc.c:343-359`: `ngx_pool_run_cleanup_file` runs one cleanup early and sets its
    handler to `NULL`.
  - `src/core/ngx_palloc.c:53-59`, `src/http/ngx_http_request.c:2942-2951` and `:3992-4001`: teardown
    runs each non-NULL handler.
  - Search: 15 cleanup-add call sites in scope outside the allocator, in areas A, B, C and F.
- **Check:** find each cleanup add; where the resource is created afterwards, the add comes first
  and the handler is set only after success; a resource released early by its owner has its handler
  cleared. Violations: open/alloc first and add the cleanup afterwards, a resource released only on
  the success path, or a cleanup that can run after a normal release.
- **Applies when:** pools or request objects own the lifetime of external resources whose end can
  be triggered from several places.
- **Don't apply when:** RAII or scope guards bind acquisition and release atomically, or the
  resource's lifetime is a single function scope.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-MEM-003: Choose the pool allocator by what is stored: `ngx_pnalloc` (unaligned) for string data, `ngx_palloc` for structs and I/O buffers, `ngx_pcalloc` where zeroed memory is relied on.

- **Rationale:** text needs no alignment padding, so strings pack tightly in pool blocks, while
  structs and buffers keep `NGX_ALIGNMENT` and are safe to access field by field.
- **Evidence:**
  - `src/core/ngx_palloc.c:123-145`: `ngx_palloc` passes `align = 1`, `ngx_pnalloc` `align = 0`.
  - `src/core/ngx_string.c:79` (`ngx_pstrdup`); `src/core/ngx_hash.c:898`, `:914`;
    `src/core/ngx_inet.c:1307`; `src/core/ngx_proxy_protocol.c:294` (area B).
  - `src/core/ngx_cycle.c:100`, `:109`, `:218`: copied paths and host name (area A).
  - `src/event/ngx_event_accept.c:268`: `c->addr_text.data` (area C).
  - `src/os/unix/ngx_user.c:30`: the crypt result (area D).
  - `src/http/ngx_http_variables.c:470` `ngx_palloc` for a struct, `:476` `ngx_pnalloc` for its name;
    `src/http/ngx_http.c:952`; `src/http/ngx_http_core_module.c:1767` ETag text (area E).
  - `src/core/ngx_buf.c:22`, `:76`: buffer storage from `ngx_palloc`; sockaddrs sized by length also
    use `ngx_palloc` (`src/event/ngx_event_accept.c:169`).
  - Search: 99 `ngx_pnalloc` calls in 27 in-scope files; none is sized by `sizeof(ngx_..._t)`, and no
    `->data = ngx_palloc(` allocates string data (the one hit, `ngx_http_core_module.c:2765`, is a
    cleanup's struct data).
- **Check:** `ngx_pnalloc` results are used only as `u_char` text; structs, sockaddrs and buffers come
  from `ngx_palloc`/`ngx_pcalloc`. Violation: a struct from `ngx_pnalloc`, which risks misaligned
  access.
- **Applies when:** an arena allocator can skip alignment for byte data.
- **Don't apply when:** the allocator always aligns, or byte buffers are later reinterpreted as
  structs.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MEM-004: After a zeroing allocation assign only the fields whose initial value is not zero (`-1` or `NGX_CONF_UNSET` for "unknown"), and where the zero defaults matter list them in a `set by ngx_pcalloc():` comment.

- **Rationale:** zeroing makes every pointer NULL and every flag clear by construction; the `-1`
  sentinel separates "unknown" from "zero"; the comment shows that the missing assignments are
  intended defaults, and lets a reviewer check new fields against the list.
- **Evidence:**
  - `src/core/nginx.c:1147-1156`: `set by ngx_pcalloc()` lists six fields, then `:1158-1160` assign
    `NGX_CONF_UNSET` (defined as `-1`, `src/core/ngx_conf_file.h:56`) (area A).
  - `src/core/ngx_buf.c:27-36`, `:91`: `set by ngx_calloc_buf():` (area B).
  - `src/http/ngx_http_core_module.c:3583-3587`, `:3701-3720` then `:3722` `NGX_CONF_UNSET` (area E).
  - `src/http/ngx_http_request_body.c:56-77`: `ngx_pcalloc`, the comment listing ten fields, then
    `rb->rest = -1` (area F).
  - `src/http/ngx_http_request.c:656-659`, `src/http/ngx_http_upstream.c:541-542`: content lengths and
    times set to `-1` after a zeroed allocation; `src/http/ngx_http_upstream.c:2094-2096` a reset with
    `ngx_memzero` restores the same `-1`s; `src/http/ngx_http_special_response.c:590-591` likewise;
    `src/http/ngx_http_upstream.c:1602-1604` timings `(ngx_msec_t) -1` until measured.
  - Search: 6 `set by ngx_...` comments in scope (`nginx.c`, `ngx_buf.c` x2, `ngx_http_core_module.c`
    x2, `ngx_http_request_body.c`); 99 `ngx_pcalloc` against 78 `ngx_palloc` calls, so zeroing is
    chosen per struct, not everywhere.
- **Check:** after a zeroing allocation there are no assignments of `0`/`NULL`; numeric fields whose
  zero is meaningful use `-1` for unset, and every reset path restores the same sentinels; a struct
  with many zero-default fields carries the comment. Violations: a field compared against `-1` that
  some allocation path leaves at 0, or a struct initialised partly by assignment and partly by
  silent zeroing with no comment.
- **Applies when:** C structs with many optional fields.
- **Don't apply when:** designated initialisers, constructors or option types make defaults
  explicit.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### NGINX-MEM-005: Recycle small fixed-size objects through free lists instead of freeing them: chain links through `pool->chain`, buffers through `free`/`busy` chains keyed by an owner `tag`, preallocated connections and events through `free_connections`, tree nodes through a per-tree list.

- **Rationale:** pool memory cannot be returned piece by piece, so reuse is the only way to stop
  long-lived connections and streaming requests from growing their pool without bound; preallocated
  connection arrays make the hot path allocation-free and cap memory by configuration.
- **Evidence:**
  - `src/core/ngx_buf.c:47-57` `ngx_alloc_chain_link` pops `pool->chain`; `src/core/ngx_buf.h:148-150`
    `ngx_free_chain` pushes; `src/core/ngx_buf.c:184` onward `ngx_chain_update_chains` moves emptied
    buffers with this owner's tag from busy to free.
  - `src/core/ngx_radix_tree.c:214-215`, `:468-471`: radix nodes freed to and taken from `tree->free`.
  - `src/event/ngx_event.c:770-796`: connections and events allocated once per worker, free list
    threaded through `c[i].data`; `src/event/ngx_event_accept.c:142` takes one with
    `ngx_get_connection` (`src/core/ngx_connection.c`).
  - `src/event/ngx_event_pipe.c:224-231` reuses `free_raw_bufs` and allocates only while
    `allocated < bufs.num`; `:687` and `src/core/ngx_output_chain.c:242` call
    `ngx_chain_update_chains`; `src/event/ngx_event_pipe.c:879` `ngx_chain_get_free_buf`.
  - `src/http/ngx_http_request_body.c:1083-1084`; `src/http/ngx_http_request.c:1685-1689`,
    `:3394-3395` large header buffers taken from and returned to `hc->free`;
    `src/http/ngx_http_write_filter_module.c:339-343` sent links returned with `ngx_free_chain`.
- **Check:** code that allocates links or buffers per read, per write or per event takes them from a
  free list first and returns them when done. Violation: fresh `ngx_alloc_chain_link` or
  `ngx_create_temp_buf` on every iteration of a keepalive or streaming loop with no recycling.
- **Applies when:** objects come from arenas that are not reset during the owner's life, or are
  created at a high rate with a known maximum.
- **Don't apply when:** a general-purpose allocator with cheap free is in use, or objects are rare
  or unbounded.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-MEM-006: Use the heap (`ngx_alloc`/`ngx_free`) only for scratch memory freed on every exit of the same function or for memory that outlives every pool, route a long-lived subsystem's heap objects through its own wrapper family, and call raw `malloc` only before nginx's facilities exist.

- **Rationale:** scratch buffers of unknown size would bloat a pool permanently, so they are freed at
  once; objects that live across requests do not fit any pool. A subsystem's own
  `*_alloc/*_free` wrappers are one place to add locking or accounting and make every free visible.
- **Evidence:**
  - Scratch: `src/core/ngx_hash.c:291` allocated, freed at `:365` and `:450` (and the other early
    returns); `src/core/ngx_inet.c:1127-1147` freed on both failure and success paths;
    `src/core/ngx_string.c:2084-2105` `ngx_sort` temporary; `src/core/ngx_conf_file.c:203` the read
    buffer, freed at `:340`; `src/http/ngx_http_file_cache.c:1786` a path name freed at `:1861`.
  - Outlives every pool: `src/event/ngx_event.c:750-774` connection and event arrays;
    `src/core/ngx_open_file_cache.c:366-378`, `:970-980` cache entries;
    `src/os/unix/ngx_setproctitle.c:47` the environ copy.
  - Wrapper family: `src/core/ngx_resolver.c:111-115` prototypes, `:4217-4262`
    `ngx_resolver_alloc/calloc/free/free_locked` over `ngx_alloc` with lock placeholders; the only
    `ngx_alloc` call in the resolver is inside the wrapper (`:4224`).
  - Raw `malloc`: `src/os/unix/ngx_errno.c:168-175` (comment: `ngx_strerror()` is not ready, so
    `malloc()` is used) and `src/core/ngx_log.c:359` in `ngx_log_init`, before any log exists; these
    are the only `malloc(` calls in scope outside `ngx_alloc.c`.
- **Check:** each `ngx_alloc` is either matched by `ngx_free` on every return path after it or
  stored in a structure that outlives pools; inside a subsystem with wrappers there are no direct
  `ngx_alloc`/`ngx_free` calls; raw `malloc` appears only in pre-initialisation code. Violations: an
  early `return` between allocation and free, mixing pool and heap allocation for one object kind,
  or `malloc` in ordinary code.
- **Applies when:** most memory is arena-managed and the heap is the exception.
- **Don't apply when:** scratch memory can come from a short-lived temporary pool, or the program
  has no arena allocator.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### NGINX-MEM-007: Size allocations and zeroing with `sizeof(<type name>)`, not `sizeof(*ptr)`.

- **Rationale:** the size can be read straight from the call without looking up the variable's
  declaration and matches the type named in the surrounding code; nginx accepts the cost of
  updating it when a type changes.
- **Evidence:**
  - `src/core/ngx_cycle.c:75` `ngx_pcalloc(pool, sizeof(ngx_cycle_t))`; `src/core/nginx.c:518`
    `ngx_memzero(ls, sizeof(ngx_listening_t))`; `src/core/ngx_connection.c:1245` (area A).
  - `src/core/ngx_array.c:17` (area B).
  - `src/event/ngx_event.c:751` `sizeof(ngx_connection_t) * cycle->connection_n` (area C).
  - `src/os/unix/ngx_linux_aio_read.c:32` (area D).
  - `src/http/ngx_http.c:140`, `src/http/ngx_http_variables.c:470` (area E);
    `src/http/ngx_http_request.c:589` (area F).
  - Search over scope: 276 allocation, array/list-init and memzero calls size by a type name; 2 use
    `sizeof(*ctx)` (`src/core/ngx_md5.c:110`, `src/core/ngx_sha1.c:116`). `sizeof(variable)` appears
    only for zeroing local arrays and unions on the stack (`src/os/unix/ngx_channel.c:37`,
    `src/event/ngx_event_udp.c:83`, `src/core/ngx_crypt.c:88`).
- **Check:** in allocation and memset/memzero calls on heap or pool objects, the `sizeof` operand is a
  type name. Flag `sizeof(*p)`; `sizeof(local_array)` for a stack object is accepted.
- **Applies when:** you want a uniform, greppable house style for sizes.
- **Don't apply when:** the team prefers `sizeof(*p)`, which stays correct when types change; that
  is a legitimate opposite choice.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MEM-008: On hot I/O paths use fixed stack or static arrays (iovecs of `NGX_IOVS_PREALLOCATE`, receive and discard buffers, event batches); when an array fills, stop, process what is there and loop.

- **Rationale:** no allocation on the send and receive paths, and never more iovecs than the kernel
  accepts in one call; a single-threaded worker can share one static datagram buffer and copy only
  when a new session needs the data.
- **Evidence:**
  - `src/os/unix/ngx_os.h:57-61`: `NGX_IOVS_PREALLOCATE` is 64 or `IOV_MAX`, whichever is smaller.
  - `src/os/unix/ngx_writev_chain.c:21`, `:48-49`, `:179-180`: stack array, `nalloc`, break when
    full; same in `src/os/unix/ngx_linux_sendfile_chain.c:61`, `:79-80`, `src/os/unix/ngx_files.c:300`,
    `:372-373`, `src/os/unix/ngx_readv_chain.c:21`, `:78-81`, `:103-104`. Search: 6 such
    `iovs[NGX_IOVS_PREALLOCATE]` stack arrays in scope.
  - `src/event/ngx_event_udp.c:40` `static u_char buffer[65535]`, copied into an owned buffer only for
    a new connection (`:261-267`); `src/core/ngx_resolver.c:1600` stack `buf[NGX_RESOLVER_UDP_SIZE]`;
    `src/event/modules/ngx_epoll_module.c:950` `struct io_event event[64]`.
  - `src/http/ngx_http_request_body.c:791` and `src/http/ngx_http_request.c:3799`: stack buffers for
    discarded and lingering reads; `src/http/ngx_http_request.c:3874`,
    `src/http/ngx_http_header_filter_module.c:168`: one-shot `ngx_chain_t out` on the stack.
- **Check:** per-call I/O code does not call an allocator for iovec arrays or scratch read buffers.
  Violations: an iovec array sized by the chain length with `malloc`, or an allocation per datagram.
- **Applies when:** single-threaded hot I/O loops with a natural per-call cap.
- **Don't apply when:** handlers are multithreaded (a static buffer would be shared), or the batch
  must be processed in one call.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MEM-009: Keep a reference count on the main request (`count`, plus `blocked` for in-flight file I/O): every pending asynchronous operation raises it, every completion path lowers it through `ngx_http_close_request`, and the request is freed only when both are zero.

- **Rationale:** body reading, subrequests, upstream cleanup and AIO can each still be running when
  another path wants to finish; the count lets the last one out free the request, and an alert flags
  underflow.
- **Evidence:**
  - `src/http/ngx_http_request.h:471-473`: `count:16`, `subrequests:8`, `blocked:8`.
  - `src/http/ngx_http_request.c:647`: a request starts with `count = 1`.
  - `src/http/ngx_http_request_body.c:43` increment on entering body read, `:223-224` decrement when
    it fails with an HTTP status; `:705` discarding a body takes a reference.
  - `src/http/ngx_http_upstream.c:522-524`: a reference is taken before running the old upstream's
    cleanup.
  - `src/http/ngx_http_copy_filter_module.c:211` `blocked++` when AIO starts, `:244` `blocked--` on
    completion.
  - `src/http/ngx_http_request.c:3951-3958`: ALERT if the count is zero, decrement, return while
    `count || blocked`.
- **Check:** for each operation that returns to the event loop with work pending, find the increment
  and the decrement on every completion and error path. Violations: a path that leaves without
  decrementing, or that frees the request directly.
- **Applies when:** an object is shared by several asynchronous continuations in one thread.
- **Don't apply when:** strict single ownership, or a garbage-collected runtime.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## TYP: Types and data layout

### NGINX-TYP-001: Choose integer types by meaning from nginx's own typedefs (`ngx_int_t` for status and signed values, `ngx_uint_t` for counts, indices and boolean parameters, `ngx_msec_t` for timers, `ngx_flag_t` for on/off directives, `u_char` for bytes, `size_t` for in-memory sizes, `off_t` for file and body lengths), use plain `int` only where a system interface defines it, and give every OS-supplied type an `ngx_` typedef.

- **Rationale:** Pointer-width `ngx_int_t`/`ngx_uint_t` avoid truncation when sizes, counts and
  indices mix on 64-bit systems, and all status codes share one type. Purpose-named types record
  units: HTTP bodies can exceed memory sizes, so lengths are `off_t`, and unsigned `u_char` bytes
  avoid sign extension in parsers. `ngx_` names for OS types (`ngx_fd_t`, `ngx_socket_t`,
  `ngx_tm_t`) let the same portable code compile against different system definitions.
- **Evidence:**
  - `src/core/ngx_config.h:78-80`: `ngx_int_t`/`ngx_uint_t`/`ngx_flag_t` are `intptr_t`/`uintptr_t`.
  - `src/core/ngx_cycle.h:89-102`: `ngx_flag_t daemon`, `ngx_msec_t timer_resolution`,
    `ngx_int_t worker_processes`, `off_t rlimit_core`, and `int priority` (it feeds `setpriority`).
  - `src/core/ngx_connection.h:26-31`: `int type, protocol, backlog, rcvbuf, sndbuf`, all passed
    straight to socket calls; `src/core/ngx_connection.c:744` `int value` for `setsockopt`.
  - `src/core/ngx_string.h:16-19`: `ngx_str_t` is `size_t len` + `u_char *data`;
    `src/core/ngx_buf.h:21-24`: `u_char *pos`, `off_t file_pos`.
  - `src/core/ngx_radix_tree.h:40-41` (`uint32_t` keys), `src/core/ngx_crc32.h:21` (`uint32_t`
    checksum), `src/core/ngx_proxy_protocol.c:1244` (`uint16_t len`): fixed widths only where the
    width is the point.
  - `src/event/modules/ngx_epoll_module.c:581-582` and `:786-789`: `int op`/`int events` for
    `epoll_ctl`/`epoll_wait` beside `ngx_int_t`/`ngx_uint_t` locals;
    `src/event/ngx_event_connect.c:23` `int rc, type, value` for `socket`/`setsockopt`.
  - `src/os/unix/ngx_time.h:16-17` (`ngx_msec_t`), `:19-22` (`ngx_tm_t` plus field-name macros);
    `src/os/unix/ngx_files.h:16-18` (`ngx_fd_t`, `ngx_file_info_t`, `ngx_file_uniq_t`);
    `src/os/unix/ngx_socket.h:19`; `src/os/unix/ngx_process.h:16`; `src/os/unix/ngx_errno.h:16`;
    `src/os/unix/ngx_thread.h:20`, `:28`, `:39-40` (`ngx_tid_t` with `NGX_TID_T_FMT`).
  - `src/http/ngx_http_request.h:246-247` (`off_t content_length_n`, `time_t keep_alive_n`),
    `:451-457` (`size_t limit_rate`, `off_t request_length`);
    `src/http/ngx_http_request_body.c:370-372`: `if ((off_t) size > rest) size = (size_t) rest;`,
    an explicit cast where `size_t` meets `off_t`.
  - Search (in-scope `.c` files, OpenSSL and other-OS files excluded): local declarations at
    function level are 409 `ngx_uint_t`, 198 `ngx_int_t`, 65 `int`. No `bool`/`stdbool` anywhere in
    scope; the only mention, `src/os/unix/ngx_atomic.h:83-85`, is a disabled `#undef bool` with a
    note that `bool` conflicts with a Perl header.
- **Check:** Counters, indices, status variables and boolean parameters are `ngx_(u)int_t`; byte
  buffers are `u_char *`; body and file lengths are `off_t`; timers are `ngx_msec_t`. Each `int`
  is traceable to a system call or ABI, and portable code never names a raw OS type for which an
  `ngx_` type exists. Violations: `int len` for a buffer, a `size_t` content length, a `bool`
  parameter, `struct stat` or `pid_t` outside `src/os`.
- **Applies when:** portable 32/64-bit C that handles sizes, counts and network bytes.
- **Don't apply when:** wire or disk formats need exact widths (use `uint32_t` and friends there,
  as nginx does); languages with checked or arbitrary-precision integers.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TYP-002: Store boolean and small-range state as `unsigned name:N;` bit-fields grouped together, naming the enum in a comment on an enum-valued field; a flag that must be a full word is declared `ngx_uint_t` with the intended bit-field written in a trailing comment.

- **Rationale:** Connections, events, buffers and requests are allocated in large numbers and carry
  dozens of flags; bit-fields keep them small and make each flag a named field. The comments
  record the intended range where a bit-field holds an enum, or where a field had to stay a whole
  word (addressable, shared, or set by a generic slot handler).
- **Evidence:**
  - `src/core/ngx_connection.h:175-201`: connection flags, with `log_error:3`,
    `tcp_nodelay:2`, `tcp_nopush:2` each annotated with its `ngx_connection_*_e` enum.
  - `src/core/ngx_cycle.h:35`: `ngx_uint_t noreuse;  /* unsigned  noreuse:1; */` (also `:46`, `:54`).
  - `src/core/ngx_buf.h:34-53`: buffer flags; `src/core/ngx_inet.h:92-97`.
  - `src/event/ngx_event.h:22-30`; `src/event/ngx_event_pipe.h:57-60`;
    `src/event/ngx_event_connect.h:74-75`: `/* ngx_connection_log_error_e */ unsigned log_error:2;`.
  - `src/os/unix/ngx_process.h:31-35`: `respawn:1` ... `exited:1`; `src/os/unix/ngx_files.h:35-36`
    `type:8`, `valid_info:1`; `src/os/unix/ngx_files.c:82` `ngx_uint_t write; /* unsigned write:1; */`.
  - `src/http/ngx_http_request.h:471-476`: `count:16`, `subrequests:8`, `blocked:8`, `aio:1`;
    `src/http/ngx_http_upstream.h:146`: `ngx_uint_t no_port;  /* unsigned no_port:1 */`.
  - `src/http/ngx_http_core_module.h:400-404` with `src/http/ngx_http_core_module.c:3730-3732`:
    directive flags stay full-width `ngx_flag_t` because they must hold `NGX_CONF_UNSET` (-1).
  - Search (in-scope tree): 370 `unsigned x:N;` members in 24 files (332 one-bit, the rest 2 to 30
    bits); the only other bit-field type is `signed cache:2` / `store:2` at
    `src/http/ngx_http_upstream.h:242-244`. 14 `/* unsigned x:1 */` comments on full-width fields.
- **Check:** Yes/no members of hot structs are 1-bit `unsigned` fields; enum-valued bit-fields
  name their enum in a comment; a full-width flag carries the `/* unsigned x:1; */` comment.
  Directive booleans are the exception: `ngx_flag_t` with an unset sentinel. A violation is a
  scatter of `int is_x;` members or an unmarked full-width flag.
- **Applies when:** structs allocated per connection or request in large numbers.
- **Don't apply when:** fields are written concurrently by different threads (bit-fields share
  words), need their address taken, or must match an external ABI.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TYP-003: Express "unset" or "none" with a typed sentinel of the field's own type (`NGX_CONF_UNSET*`, `(ngx_socket_t) -1`, `(ngx_uint_t) -1`, `(void *) -1`, `NGX_TIMER_INFINITE`) instead of a separate validity flag.

- **Rationale:** Zero is often a legal value. An all-ones value of the field's type is never a
  legal descriptor, count, pointer or timeout, so one field carries both value and state; for
  configuration it separates "explicitly set", "inherit" and "default" and catches repeated
  directives. The cast keeps unsigned comparisons warning-free.
- **Evidence:**
  - `src/core/ngx_conf_file.h:56-60`: `NGX_CONF_UNSET`, `_UINT`, `_PTR`, `_SIZE`, `_MSEC`, each cast
    to its type; `:184-190`: `ngx_conf_init_value` resolves the sentinel.
  - `src/core/nginx.c:1158-1170`: set in `create_conf`; `:1187-1193`: resolved in `init_conf`.
  - `src/core/ngx_conf_file.c:1042-1044` and `:1184-1186`: slot setters treat a non-sentinel as
    "is duplicate"; same in `src/http/ngx_http_core_module.c:4887-4889`.
  - `src/event/ngx_event.c:790`: `c[i].fd = (ngx_socket_t) -1;`; `src/event/ngx_event_timer.h:17`:
    `NGX_TIMER_INFINITE (ngx_msec_t) -1`.
  - `src/core/ngx_resolver.c:875` and `:659`: `(u_short) -1` in `naddrs` means "answer pending".
  - `src/http/ngx_http.c:464-465`: `server_rewrite_index = (ngx_uint_t) -1` means "not set";
    `:2088`, `:2118`: `*types == (void *) -1` means "all types".
- **Check:** Look for paired `has_x`/`x_set` booleans; nginx style uses a sentinel of the field's
  type, written in its cast form. Config structs are initialised to the matching `NGX_CONF_UNSET*`
  and resolved through init/merge before use. Violations: an uncast `-1` compared with an unsigned
  field, or a config field defaulting to 0 where 0 is also a legal explicit value.
- **Applies when:** the value domain has a spare value to reserve; hierarchical configuration with
  inheritance.
- **Don't apply when:** every bit pattern is meaningful, or the language has optional types.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TYP-004: End static tables and pointer lists with a null sentinel entry (`ngx_null_command`, `ngx_null_string`, `ngx_http_null_variable`, a trailing `NULL` or zero entry) and walk them until the sentinel, not to a count.

- **Rationale:** Tables gain and lose entries under `#if` blocks; a terminator means nobody has to
  keep a count in step.
- **Evidence:**
  - `src/core/nginx.c:156`: `ngx_null_command` ends the core command table, `:38`
    `{ ngx_null_string, 0 }` ends an enum table; `src/core/ngx_conf_file.c:381`
    `for ( ; cmd->name.len; cmd++)` walks command tables; `src/core/ngx_module.c:30`
    `for (i = 0; ngx_modules[i]; i++)`.
  - `src/event/ngx_event.c:91`, `:165`, `src/event/modules/ngx_epoll_module.c:175`: command
    tables end in `ngx_null_command`.
  - `src/os/unix/ngx_process.c:290`: `for (sig = signals; sig->signo != 0; sig++)` over the
    signal table declared at `:39`.
  - `src/http/ngx_http.c:78-84` (`ngx_null_string` ends the types list), `:774`
    (`*clcfp = NULL;` ends a built array), `:427` (loop to `header->name.len`);
    `src/http/ngx_http_core_module.c:1483` (`for (clcfp = ...; *clcfp; clcfp++)`).
  - `src/http/ngx_http_variables.h:46`: `ngx_http_null_variable` defined next to the type;
    `src/http/ngx_http_variables.c:413` ends the table, `:2803` walks it.
  - `src/http/ngx_http_upstream.c:5966`: `for (v = ngx_http_upstream_vars; v->name.len; v++)`.
  - Search: `ngx_null_command` ends all 15 command tables in the in-scope tree.
- **Check:** Static arrays of records have a terminating null entry and loops test for it. A
  violation is a parallel `nelts` constant or `sizeof(table)/sizeof(table[0])` loop over a table
  that has conditional entries.
- **Applies when:** static registration tables, especially with conditionally compiled entries.
- **Don't apply when:** the language carries array lengths, or the table is hot and indexed by
  position.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TYP-005: Keep structs shared with dynamic modules at one layout across builds: guard build-dependent fields with `|| NGX_COMPAT`, reserve spare slots (`NGX_COMPAT_BEGIN(n)`, `spare_hook0-7`, `NGX_MODULE_V1_PADDING`), and refuse at load a module whose build signature differs.

- **Rationale:** A separately compiled module must see the binary's exact layout. `--with-compat`
  fixes the layout whatever features the binary has; spare slots let fields and hooks be added
  without breaking the ABI; the signature string encodes the remaining layout-affecting choices,
  so an incompatible module is refused instead of corrupting memory.
- **Evidence:**
  - `src/core/ngx_config.h:132-142`: `NGX_COMPAT_BEGIN(slots)` is `uint64_t spare[slots];` only
    under `NGX_COMPAT`.
  - `src/core/ngx_module.h:21-24` and `:201-212`: the signature concatenates type sizes and
    feature bits; `:216-218` `NGX_MODULE_V1` embeds version and signature; `:220` padding;
    `:250-257` `spare_hook0`-`7` in `ngx_module_s`.
  - `src/core/ngx_module.c:170-182`: a module with a different version or signature is rejected
    ("is not binary compatible").
  - `src/core/ngx_log.h:74-75`: `NGX_COMPAT_BEGIN(5)` ends `ngx_log_t`;
    `src/core/ngx_connection.h:157-159`: `#if (NGX_SSL || NGX_COMPAT)`.
  - `src/event/ngx_event_connect.h:77-78`: spare slot in the peer connection.
  - `src/http/ngx_http_upstream.h:75-76`, `:266-267`: spare slots; `:119`
    `#if (NGX_HTTP_UPSTREAM_SID || NGX_COMPAT)`; `src/http/ngx_http_request.h:326`
    `#if (NGX_HTTP_SSL || NGX_COMPAT)`.
  - `auto/options:378` and `auto/modules:1575-1584`: `--with-compat` defines `NGX_COMPAT` and forces
    on the layout-changing feature macros.
- **Check:** In structs modules can see, every feature-guarded field has `|| NGX_COMPAT` in its
  guard; extensible public structs end with a spare-slot block; the loader checks a version and
  layout signature. A violation is a feature-only field in a public struct without the compat guard.
- **Applies when:** a program loads separately compiled plug-ins that share its structs.
- **Don't apply when:** everything is built together, or the plug-in ABI is opaque handles only.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TYP-006: When one struct must be usable where another type is expected, give it the same leading layout (an embedded node as the first member, or a mirrored prefix), and where the dependency is more than an embedded first-member node, state it in a comment at the field.

- **Rationale:** Generic code casts back from the common part: rbtree code returns
  `ngx_rbtree_node_t *` and the owner casts it to its own type; logging reads `fd` through a
  connection cast for any event's data. Matching the prefix keeps that valid, and the field comment
  stops a later edit from breaking it silently.
- **Evidence:**
  - `src/core/ngx_open_file_cache.h:57` node first, cast back at `src/core/ngx_open_file_cache.c:1164`.
  - `src/core/ngx_string.h:217-221` `ngx_str_node_t` node first, cast at `src/core/ngx_string.c:2002`.
  - `src/core/ngx_connection.h:126-130`: `data, read, write, fd`; `src/event/ngx_event.h:485`:
    `ngx_event_ident(p)` reads `fd` through a connection cast.
  - `src/core/ngx_resolver.h:154-155` and `:202-203`: "event ident must be after 3 pointers as in
    ngx_connection_t".
  - `src/event/ngx_event_udp.h:27` node first; cast back at `src/event/ngx_event_udp.c:414`, `:560`.
  - `src/http/ngx_http_variables.h:38`: `ngx_str_t name;   /* must be first to build the hash */`.
  - `src/http/ngx_http_upstream_round_robin.h:35`: `ngx_event_t event;  /* must be first */`.
- **Check:** Every cast from a generic part back to an owner relies on that part being the first
  member; every mirrored prefix or must-stay-first field carries a comment naming the contract.
  A violation is a cast between unrelated structs, or a reordering that moves such a member.
- **Applies when:** C code emulating base types or intrusive containers.
- **Don't apply when:** the language has inheritance or interfaces, or `container_of`-style offset
  arithmetic is used instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

## MAC: Macros and preprocessor

### NGINX-MAC-001: Test build features by value with the macro in parentheses, `#if (NGX_X)`, `#if !(NGX_X)`, `#if (NGX_A || NGX_B)`; use `#ifdef`/`#ifndef` on an `NGX_` macro only to supply a default or to test a string-valued build setting, and `#ifdef`/`defined` for macros from system headers.

- **Rationale:** configure defines every feature macro to a value, and may define it to `0`
  (`auto/nohave`), as do platform headers, so "defined" does not mean "available". Testing the value
  lets a feature be forced off, composes with `&&`/`||`, and the parenthesised form is uniform and
  greppable. Presence tests stay for string settings and system symbols.
- **Evidence:**
  - `auto/nohave:7-10`: configure can emit `#define X 0`; `src/os/unix/ngx_linux_config.h:118-121`
    a platform default of `0` for `NGX_HAVE_SO_SNDLOWAT`.
  - `src/core/ngx_cycle.c:554`: `#if (NGX_HAVE_DEFERRED_ACCEPT && defined SO_ACCEPTFILTER)`, a
    feature value combined with a system-macro presence test.
  - `src/core/nginx.c:435` `#ifdef NGX_PREFIX`, `:456` `#ifdef NGX_COMPILER`: string settings.
  - `src/core/ngx_cycle.h:16-18`: `#ifndef NGX_CYCLE_POOL_SIZE`, a default.
  - `src/event/ngx_event.h:315-316`: compound `#elif (... && !(NGX_TEST_BUILD_DEVPOLL)) || (...)`.
  - `src/core/ngx_inet.c:1137` `#ifdef AI_ADDRCONFIG`; `src/http/ngx_http_core_module.c:4321`
    `#ifdef IPPROTO_MPTCP`: system macros.
  - `src/http/ngx_http_core_module.h:79`: `#if (NGX_HAVE_INET6)`.
  - `src/http/ngx_http_request.c:221-224`, `src/http/ngx_http_copy_filter_module.c:90-96`:
    feature-only locals sit in their own `#if` block inside the declarations.
  - Search (in-scope tree): 1210 `#if (`/`#if !(`/`#elif (` lines in 130 files; no unparenthesised
    `#if NGX_` test. Every `#ifdef`/`#ifndef NGX_` (21, guards excluded) is a default
    (`NGX_CYCLE_POOL_SIZE`, `NGX_ALIGNMENT`, `NGX_CLEAR_EVENT`, `NGX_HAVE_*` in the OS config
    headers) or a string setting (`NGX_PREFIX`, `NGX_CONF_PREFIX`, `NGX_COMPILER`, `NGX_BUILD`,
    `NGX_ERROR_LOG_STDERR`).
  - Not a rule: commented `#endif`s such as `src/event/ngx_event.h:358` occur on only 21 of about
    1480 non-guard `#endif` lines, and feature-only locals are not always last (they keep their
    sorted place, e.g. `src/event/ngx_event_connect.c:24`), so neither is part of this rule.
- **Check:** grep for `#ifdef NGX_HAVE` and `#if NGX_` without parentheses; each is a violation.
  Every `#ifdef NGX_` should be a default supply or a string-valued setting.
- **Applies when:** a configure step defines feature macros to 0/1 and may need to force one off.
- **Don't apply when:** the feature macros come from a convention that only defines or leaves
  undefined (test those with `defined`).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MAC-002: Write statement macros as bare statement sequences without `do { } while (0)` (safe only because every control body is braced), parenthesise an argument wherever it is dereferenced or combined in an expression, and align continuation backslashes in one column at the right margin.

- **Rationale:** The macros stay short and read like the code they replace; nginx braces every
  `if`/loop body, so the hazard `do/while (0)` guards against cannot arise. Aligned backslashes make
  the macro read as one block and show a missing one at a glance.
- **Evidence:**
  - `src/core/ngx_queue.h:24-26` (`ngx_queue_init`), `:33-37` (`ngx_queue_insert_head`):
    `(x)->next = (h)->next;` with no wrapper.
  - `src/core/ngx_buf.h:148-150` (`ngx_free_chain`); `src/core/ngx_string.h:42-44`
    (`ngx_str_set`, `ngx_str_null`).
  - `src/core/ngx_conf_file.h:209-212`: `ngx_conf_merge_value` is a bare `if` block.
  - `src/event/ngx_event_posted.h:17-28` (`ngx_post_event`, an `if`/`else` body), `:31-37`.
  - `src/os/unix/ngx_files.h:188-191`: `(sb)->st_blocks` parenthesised throughout.
  - Search (in-scope tree): one `do { ... } while (0)` macro, `src/core/ngx_siphash.c:22-29`.
    Of 403 lines ending in `\`, 400 end at column 78 or 79 (2 at 80, 1 at 55).
  - Arguments used only as a plain value are sometimes bare: `src/core/ngx_queue.h:25`
    `(q)->prev = q`.
- **Check:** In code that adopts this rule, confirm no statement macro is invoked as an unbraced
  `if` body or in a comma expression; dereferenced arguments are parenthesised; backslashes share
  one right-hand column. A violation is `if (x) ngx_queue_remove(q);` without braces, which runs only
  the first statement conditionally.
- **Applies when:** a codebase enforces braces on every control body without exception.
- **Don't apply when:** braces are optional anywhere; use `do { } while (0)` there.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### NGINX-MAC-003: When a feature is unavailable, keep its wrapper or hook under the same name as a no-op, a constant, or a fallback implementation, so call sites need no `#if`.

- **Rationale:** Platform and feature differences stay in one definition; callers are straight-line
  code that costs nothing in builds without the feature.
- **Evidence:**
  - `src/core/ngx_log.h:216-229`: `ngx_log_debug0`..`8` defined empty when `!NGX_DEBUG`.
  - `src/os/unix/ngx_alloc.h:29-37`: `ngx_memalign` falls back to `ngx_alloc`.
  - `src/core/ngx_inet.c:1118` and `:1199`: two `ngx_inet_resolve_host` implementations, chosen by
    `NGX_HAVE_GETADDRINFO && NGX_HAVE_INET6`.
  - `src/os/unix/ngx_files.h:320-321`: `ngx_read_ahead(fd, n)` is `0` and `ngx_read_ahead_n` a
    placeholder name; `:346-347` the same for `ngx_directio_on`.
  - `src/os/unix/ngx_setproctitle.h:42-43`: `ngx_init_setproctitle(log)` is `NGX_OK`,
    `ngx_setproctitle(title)` empty; `src/os/unix/ngx_posix_config.h:145` empty `ngx_debug_init()`.
  - `src/http/ngx_http_upstream_round_robin.h:228-236`: empty lock macros and
    `ngx_http_upstream_rr_peer_unref(...) NGX_OK` without the zone; called unconditionally at
    `src/http/ngx_http_upstream_round_robin.c:559`.
- **Check:** For each feature-dependent helper used outside `#if`, an `#else` branch defines a form
  of the same arity. A violation is a call site wrapped in `#if` only because the helper has no
  stub.
- **Applies when:** optional features with a safe "do nothing" or fallback meaning on common paths.
- **Don't apply when:** the caller must behave differently when the feature is missing; a silent
  no-op would hide a real gap.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MAC-004: Put an initialisation that only silences a "may be used uninitialized" warning inside `#if (NGX_SUPPRESS_WARN)`.

- **Rationale:** The dummy assignment is marked as a warning workaround, not logic: a reader knows
  the value is never used, and the line can be compiled out to check that no path relies on it.
- **Evidence:**
  - `auto/stubs:6`: configure always defines `NGX_SUPPRESS_WARN`.
  - `src/core/ngx_conf_file.c:174-177`: `fd = NGX_INVALID_FILE; prev = NULL;`.
  - `src/core/ngx_parse_time.c:31-34`: `day = 32; year = 2038;`; `src/core/ngx_inet.c:488-489`.
  - `src/core/ngx_resolver.c:954-957`.
  - `src/os/unix/ngx_udp_sendmsg_chain.c:204-207`: `vec->size = 0; vec->count = 0;`.
  - `src/http/ngx_http_request.c:2475-2477`: `cscf = NULL;`; `src/http/ngx_http_parse.c:1297-1300`.
  - Search (in-scope tree): 13 uses in 10 files, all dummy initialisations.
- **Check:** Initialisations that exist only for the compiler sit inside the guard; real
  initialisations do not. A violation is a bare `x = 0; /* silence gcc */` or the macro guarding a
  value that is actually read.
- **Applies when:** C built with strict warnings (warnings as errors) where flow analysis is
  imperfect.
- **Don't apply when:** the variable can in fact be read uninitialised (fix the logic), or the
  codebase initialises every variable at declaration by policy.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MAC-005: Keep disabled or alternative code in place under `#if 0` / `#if 1`, and mark known gaps with `/* STUB */` and `TODO` comments, rather than deleting it or commenting it out.

- **Rationale:** The alternative (for example epoll oneshot), the disabled behaviour or the known
  gap stays next to the code it relates to; a `#if` block stays greppable and re-enables by changing
  one character, and comments inside it remain valid.
- **Evidence:**
  - `src/event/modules/ngx_epoll_module.c:634-636`: a disabled oneshot assignment;
    `src/event/ngx_event.h:102-104`: thread-context fields under `#if 0`.
  - `src/event/ngx_event.c:623-625`: a debug message kept under `#if 1`.
  - `src/os/unix/ngx_posix_init.c:120-124`: a whole function under `#if 0`;
    `src/os/unix/ngx_daemon.c:56-61`: the stderr redirect.
  - `src/http/ngx_http_core_module.c:3311-3313`: a disabled `prev_location` link.
  - `src/core/ngx_cycle.c:35` and `:255`: `/* STUB */` markers; `src/event/ngx_event_pipe.c:345`
    `/* STUB */`, `:577` `/* TODO: free unused bufs */`; `src/http/ngx_http_request.c:866`
    `/* STUB: epoll edge */`.
  - Search (in-scope tree): 49 `#if 0` blocks in 29 files and 2 `#if 1`; 10 `/* STUB` comments in
    6 files; 33 `TODO` in 14 files; no `//` comments at all.
- **Check:** Disabled code is wrapped in `#if 0`, never commented out line by line. In a codebase
  that adopts the opposite rule (delete dead code), every such block is a violation.
- **Applies when:** describing nginx, or a long-lived project whose maintainers want evaluated
  alternatives visible in place.
- **Don't apply when:** the team relies on version control for history and forbids dead code; most
  projects should not adopt this.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MAC-006: Emit every generated configuration macro inside `#ifndef ... #endif`, and supply header defaults for build-derived macros (feature flags, platform values) the same way, so a definition from the command line or a platform header wins.

- **Rationale:** A packager or developer can override a detected feature or platform value with
  `--with-cc-opt=-DNAME=value`, and a platform header can preset a value, without editing configure
  scripts or source.
- **Evidence:**
  - `auto/have:8-10`, `auto/nohave:8-10`, `auto/define:8-10`: all three writers wrap the `#define`
    in `#ifndef`.
  - `auto/feature:77-79` (value probes) and `auto/types/value:8-10` (measured type limits) do the
    same.
  - `src/core/ngx_config.h:47-49` (`NGX_HAVE_SO_SNDLOWAT`), `:96-98` (`NGX_ALIGNMENT`);
    `src/core/ngx_cycle.h:16-18` (`NGX_CYCLE_POOL_SIZE`).
  - `src/os/unix/ngx_linux_config.h:118-126`: `NGX_HAVE_SO_SNDLOWAT`, `NGX_HAVE_INHERITED_NONBLOCK`
    defaults.
  - `src/event/ngx_event.h:366-368`: `#ifndef NGX_CLEAR_EVENT` dummy default.
  - Scope: ordinary tunables are not guarded, e.g. `src/http/ngx_http_request.h:12-14`
    (`NGX_HTTP_MAX_URI_CHANGES` and others), so the rule covers generated and build-derived macros
    only.
- **Check:** Every `#define` written by configure is guarded; a header default for a macro configure
  or a platform header may also set is guarded. An unguarded `#define` in generated output is a
  violation.
- **Applies when:** configuration is generated and users may need to override individual values.
- **Don't apply when:** a value must never be overridden (an ABI constant); leave it unguarded on
  purpose.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-MAC-007: Reach per-module configuration and context slots only through accessor macros that index the slot array by the module's index (`ngx_get_conf`, `ngx_event_get_conf`, `ngx_http_get_module_loc_conf`, `ngx_http_conf_get_module_main_conf`, `ngx_http_get_module_ctx`).

- **Rationale:** Modules never see the slot arrays directly; the indexing rule lives in one header
  per subsystem and can change without touching callers.
- **Evidence:**
  - `src/core/ngx_conf_file.h:180`: `ngx_get_conf(conf_ctx, module)  conf_ctx[module.index]`;
    used at `src/os/unix/ngx_process_cycle.c:128`.
  - `src/event/ngx_event.h:462`: `ngx_event_get_conf`; used at `src/event/ngx_event.c:643` and
    `src/event/modules/ngx_epoll_module.c:327`.
  - `src/http/ngx_http_config.h:55-72`: the request-, conf- and cycle-level accessors;
    `src/http/ngx_http.h:82-83`: `ngx_http_get_module_ctx`, `ngx_http_set_ctx`.
  - `src/http/ngx_http_core_module.c:998`, `src/http/ngx_http_variables.c:445`,
    `src/http/ngx_http_request.c:552`: callers use only the macros.
  - Exception: a block handler that has just built a new context indexes it directly, e.g.
    `src/http/ngx_http.c:197-215` (creating the slots) and `src/http/ngx_http_core_module.c:3084`,
    `src/http/ngx_http_upstream.c:6455`.
- **Check:** Outside the code that creates a context, `->loc_conf[x.ctx_index]` or
  `conf_ctx[x.index]` written directly is a violation.
- **Applies when:** plug-ins get per-scope slots from a shared array.
- **Don't apply when:** each plug-in owns its storage directly.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

## PRT: Portability and configuration

### NGINX-PRT-001: Reach libc and system calls through `ngx_` wrappers, and use the aliased types and constants from the OS layer (`ngx_memcpy`, `ngx_strlen`, `ngx_open_file`, `ngx_socket`/`ngx_socket_n`, `ngx_errno`, `ngx_socket_errno`, `NGX_EAGAIN`).

- **Rationale:** Platform differences (sockets against handles, `EWOULDBLOCK` against `EAGAIN`,
  Winsock error retrieval) live in `src/os/<os>`, so portable code stays free of `#if`. The string
  wrappers add the `u_char` casts; one definition can switch to a debug version (`NGX_MEMCPY_LIMIT`);
  the `_n` name strings keep log messages correct when the wrapped call differs per platform.
- **Evidence:**
  - `src/core/ngx_string.h:53-65`: `ngx_strncmp`, `ngx_strcmp`, `ngx_strlen`, `ngx_strchr` add
    casts; `:88-89` `ngx_memzero`/`ngx_memset` with `(void)`; `:94-107` `ngx_memcpy` switchable by
    `NGX_MEMCPY_LIMIT`.
  - `src/os/unix/ngx_errno.h:20-30`, `:64-72`: `NGX_E*` aliases, `NGX_EAGAIN` as `EWOULDBLOCK` on
    HP-UX, `ngx_errno`/`ngx_socket_errno`.
  - `src/os/unix/ngx_socket.h:21-22`: `ngx_socket` and `ngx_socket_n "socket()"`.
  - `src/core/ngx_cycle.c:385-388`: `ngx_open_file(..., NGX_FILE_APPEND, ...)`;
    `src/core/ngx_connection.c:513-518`: `ngx_socket`, `ngx_socket_errno`, `ngx_socket_n` in the log;
    `src/core/ngx_log.c:185`: `ngx_errno == NGX_ENOSPC`.
  - `src/event/ngx_event_accept.c:72-87`: `ngx_socket_errno` against `NGX_EAGAIN`,
    `NGX_ECONNABORTED`, `NGX_EMFILE`; `src/event/ngx_event_connect.c:41-48`.
  - `src/os/unix/ngx_alloc.c:22`: the one `malloc` behind `ngx_alloc`.
  - Search (`src/core`, `src/event/*.c`, epoll, `src/http/*.c`) for raw `malloc|free|memcpy|memset|
    memmove|strlen|strcmp|strncmp|sprintf|snprintf|strchr|strcpy|calloc|realloc`: only the wrapper
    definitions in `src/core/ngx_string.h`, the wrapper body `src/core/ngx_string.c:2127`, and
    `src/core/ngx_log.c:359` (`malloc` while building the error-log path before any pool exists).
    Raw `errno` and `E*` constants appear there only inside comments.
- **Check:** Portable files contain no direct libc string or memory calls and no raw `errno`/`E*`
  comparisons. A violation is `errno == EAGAIN` or `memcpy(` outside `src/os` and the wrapper header.
- **Applies when:** one code base targets several operating systems, or wants a hook on primitive
  calls.
- **Don't apply when:** one platform only and the wrappers would add only indirection.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-PRT-002: Test capabilities (`NGX_HAVE_<FEATURE>`) rather than operating-system names; keep OS-name tests in the OS layer, or for an OS behaviour quirk that no probe can detect.

- **Rationale:** A capability test keeps working when another system gains the feature; an OS-name
  test silently excludes it. OS names are kept for behaviour (an errno quirk, a missing
  inheritance) that cannot be probed.
- **Evidence:**
  - `auto/unix:538` probes `NGX_HAVE_ACCEPT4`, used at `src/event/ngx_event_accept.c:33`.
  - `src/os/unix/ngx_files.c:38` `NGX_HAVE_PREAD`; `src/os/unix/ngx_shmem.c:12` `NGX_HAVE_MAP_ANON`.
  - `src/http/ngx_http_core_module.h:79` `NGX_HAVE_INET6`; `src/core/ngx_connection.c:792`
    `NGX_HAVE_KEEPALIVE_TUNABLE`.
  - OS-specific behaviour in the OS layer: `src/os/unix/ngx_socket.c:50` (`NGX_FREEBSD`,
    `TCP_NOPUSH` against `TCP_CORK`).
  - Quirks in shared code: `src/event/ngx_event_connect.c:235-240` and
    `src/core/ngx_resolver.c:4678-4682` ("Linux returns EAGAIN instead of ECONNREFUSED");
    `src/event/ngx_event_accept.c:192-194` ("Darwin doesn't inherit TCP_KEEPALIVE").
  - Search (shared code: `src/core`, `src/event`, `src/http/*.[ch]`): 415 `#if` lines test
    `NGX_HAVE_*`; about 15 test an OS name other than Win32 (outside the selector in
    `src/core/ngx_config.h:21-33`). Most carry a comment, but not all
    (`src/core/ngx_connection.c:1622`, `src/event/ngx_event_connect.c:147`), so a comment is not
    required by this rule.
- **Check:** grep shared code for OS-name macros and `__linux__`-style tests; each hit should be an
  OS-only behaviour with no capability to test. A violation is an OS-name test around a feature a
  probe could detect.
- **Applies when:** portable code with a configure step that probes features.
- **Don't apply when:** there is no probing build and only a fixed list of platforms.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-PRT-003: Try a compiled-in feature the running kernel may lack, and on `ENOSYS`/`EOPNOTSUPP` record that it is unsupported so later calls take the portable path; stop the build with `#error` when a configuration combination cannot work.

- **Rationale:** Binaries built on new systems still run on older kernels, and the fallback is
  decided once instead of failing every call; an impossible build combination fails loudly at
  compile time rather than misbehaving at run time.
- **Evidence:**
  - `src/event/ngx_event_accept.c:34`, `:93-97`: `use_accept4 = 0` on `NGX_ENOSYS`, then retry.
  - `src/event/ngx_event_connect.c:124-140`: `bind_address_no_port = 0` on `NGX_EOPNOTSUPP` or
    `NGX_ENOPROTOOPT`.
  - `src/event/ngx_event.c:1274-1282`: epoll is chosen unless `epoll_create` fails with `ENOSYS`.
  - `src/event/modules/ngx_epoll_module.c:338-340`: notify disabled when eventfd setup fails.
  - `src/os/unix/ngx_linux_aio_read.c:120-131`: `EAGAIN` falls back to `ngx_read_file`; `ENOSYS`
    sets `ngx_file_aio = 0` and falls back.
  - `src/core/ngx_connection.c:347-356`: `EOPNOTSUPP`/`ENOPROTOOPT` from `getsockopt(TCP_FASTOPEN)`
    is tolerated silently and recorded as `fastopen = -1`.
  - `#error`: `src/os/unix/ngx_files.c:187` ("pread() is required!" for threads),
    `src/os/unix/ngx_linux_sendfile_chain.c:19-21`, `src/core/ngx_spinlock.c:47`,
    `src/core/ngx_rwlock.c:113`; these four are every `#error` in the in-scope tree.
- **Check:** Optional syscalls have a recorded "unsupported" state that suppresses retries, and a
  working fallback; build combinations that compile but cannot work are `#error`. Violations: hard
  failure when an optional kernel feature is absent, or retrying a known-missing syscall on every
  request.
- **Applies when:** software shipped as binaries across kernel versions.
- **Don't apply when:** the feature is required for correctness; fail fast then.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-PRT-004: Keep the configuration syntax the same in every build: a directive or parameter whose feature is compiled out stays registered and reports that it is unsupported, or names the missing dependency, instead of failing as unknown.

- **Rationale:** The same `nginx.conf` parses on every build, and the user learns at startup, in
  words that name the missing build option or platform support, why a setting has no effect. Each
  case chooses between warn-and-ignore (harmless to skip) and a fatal error (meaning would change).
- **Evidence:**
  - `src/event/ngx_event.c:158-160` registers `debug_connection` in every build; `:1215-1219`
    without `NGX_DEBUG` it warns "you need to rebuild nginx using --with-debug option".
  - `src/core/ngx_log.c:638-641`: `error_log memory:` without debug: "nginx was built without debug
    support".
  - `src/core/ngx_regex.c:797-799`: PCRE JIT requested but not built: warning, value reset.
  - `src/http/ngx_http_core_module.c:4272-4275`: `listen ... deferred` unsupported "on this
    platform, ignored"; `:4299-4303`: `ipv6only` unsupported, fatal; `:5491-5497`: `send_lowat`
    unsupported, warn and set 0; `:4907-4911`: `aio on` unsupported, fatal.
  - `src/http/ngx_http_core_module.c:3401-3404` and `src/http/ngx_http_script.c:508-511`: regex and
    capture variables "require PCRE library".
  - Exception: `disable_symlinks` is registered only under `#if (NGX_HAVE_OPENAT)`
    (`src/http/ngx_http_core_module.c:798`), so without `openat` it is an unknown directive.
- **Check:** grep the `#else` branch of each feature guard inside directive handlers: it should log a
  message naming the missing support. A command-table entry wrapped in a feature `#if` (so the
  parser reports it unknown) is a violation, unless the whole module is optional.
- **Applies when:** a program reads a configuration file and has build-time optional features.
- **Don't apply when:** the feature belongs to an optional module that is wholly absent; its
  directives then legitimately do not exist.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-PRT-005: Detect each capability at configure time by compiling, and where presence is not enough running, a minimal program through one generic probe script; measure type sizes and limits into macros that code uses for buffer sizes and overflow guards; log every failed probe with its program and command.

- **Rationale:** A header or symbol can exist while the call fails (`ENOSYS`), so testing behaviour
  beats checking versions; one probe shape keeps every check uniform. Exported type maxima and
  printed lengths make buffer sizes and overflow checks exact for the build with no hard-coded
  64-bit assumptions. The probe log lets a failed detection be diagnosed without rerunning.
- **Evidence:**
  - `auto/feature:28-38`: the probe wraps `$ngx_feature_test` in a `main()`; `:52-60` and
    `:87-110`: run modes `yes` (must run), `bug` (success means not found), compile-only default.
  - `auto/os/linux:37-50`: epoll probed with `run=yes`, `epoll_create()` must succeed;
    `:135-147`: `sendfile()` is run and rejected on `ENOSYS`.
  - `auto/unix:237-258`: `dlopen()`, then the "in libdl" fallback changing only `ngx_feature_libs`.
  - `auto/os/linux:21-33`: the one kernel-version test in the Linux script disables a feature
    known broken before 2.5.60.
  - Search: `auto/feature` is invoked 148 times from 15 files under `auto/`.
  - `auto/types/sizeof:28-31`, `:46-57`: prints `sizeof` and maps 4/8 bytes to a max value and max
    printed length; `auto/unix:625-669`: exports `NGX_PTR_SIZE`, `NGX_MAX_SIZE_T_VALUE`,
    `NGX_OFF_T_LEN`, `NGX_MAX_OFF_T_VALUE`, `NGX_TIME_T_LEN` and others.
  - Consumers: `src/core/ngx_config.h:86-93` (`NGX_INT_T_LEN` from `NGX_PTR_SIZE`);
    `src/core/ngx_string.c:1087-1088` (`ngx_atoof` cutoff from `NGX_MAX_OFF_T_VALUE`);
    `src/http/ngx_http_core_module.c:1767` (ETag buffer `NGX_OFF_T_LEN + NGX_TIME_T_LEN + 3`);
    `src/http/ngx_http_parse.c:2260` (`ctx->size > NGX_MAX_OFF_T_VALUE / 16`).
  - `auto/feature:8-13`, `:116-120` and `auto/types/sizeof:63-67`: each probe header, and on failure
    the test source and command, go to `$NGX_AUTOCONF_ERR`.
- **Check:** Every feature macro comes from a probe that exercises the feature; version checks are
  rare and commented; printed-integer buffers use the type's `_LEN` macro and overflow checks its
  `_MAX_..._VALUE`. Violations: a feature assumed from the OS name, a literal `21` or `INT64_MAX`
  used for an `off_t`, a probe that discards compiler output.
- **Applies when:** C code built from source on several OSes or libc versions.
- **Don't apply when:** cross-compiling where test programs cannot run (nginx then only compiles),
  or a single fixed target with `<stdint.h>` limits.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-PRT-006: Give build options that can be switched on automatically a value for "explicitly refused" distinct from "not requested", so automatic enabling never overrides the user.

- **Rationale:** Some features are turned on automatically (select when no better event method is
  found, PCRE when rewrite is built). A separate `NONE`/`DISABLED` value records that the user said
  no, and the auto-enable logic checks it before acting.
- **Evidence:**
  - `auto/options:41-42`: defaults `EVENT_SELECT=NO`, `EVENT_POLL=NO`; `:217-220`:
    `--without-select_module` sets `NONE`, not `NO`.
  - `auto/modules:6-8`: select is auto-enabled only while still `NO` and no method was found.
  - `auto/options:387`: `--without-pcre` sets `USE_PCRE=DISABLED`; `auto/modules:734`: rewrite turns
    PCRE on only if it is not `DISABLED`; `auto/lib/conf:10`: the missing-PCRE error is raised when
    the user disabled it and rewrite is on.
  - `auto/lib/pcre/conf:75`: PCRE2 is tried unless the user set `DISABLED`.
- **Check:** Any option that can be enabled automatically has a distinct value for an explicit
  refusal, and the auto-enable code tests for it. An auto-enable rule that would undo a `--without-`
  flag is a violation.
- **Applies when:** a build both auto-detects features and lets users turn them off.
- **Don't apply when:** every feature is purely user-selected.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## INV: Invariants and assertions

### NGINX-INV-001: Do not use `assert`; check impossible states in every build, log them at ALERT with the offending state, call `ngx_debug_point()`, then recover or fail the one operation.

- **Rationale:** a worker serving thousands of connections must not abort over a bug that can be
  contained to one operation, and a check compiled out of release builds never fires where it
  matters. ALERT with the full state gives a diagnosis in production; `ngx_debug_point()` does
  nothing unless the `debug_points` directive is set, in which case it stops the process for a
  debugger or aborts for a core dump.
- **Evidence:**
  - `src/core/ngx_connection.c:1292-1295` "connection already closed"; `src/core/ngx_thread_pool.c:233-236`
    "task #%ui already active"; `src/core/ngx_slab.c:328-329` "page is busy" then
    `ngx_debug_point()`, `:470-472` free outside the pool (area A).
  - `src/core/ngx_output_chain.c:103-125`: zero-size buffer, alert with every buffer field, debug
    point, drop the link and continue; `:128-145` negative size, same, then `NGX_ERROR`;
    `src/core/ngx_string.c:2122-2124` oversized memcpy (area B).
  - `src/event/modules/ngx_epoll_module.c:831-833` "epoll_wait() returned no events without
    timeout"; `src/event/ngx_event_pipe.c:625-627` "recycled buffer in pipe out chain" (area C).
  - `src/os/unix/ngx_writev_chain.c:62-78` "file buf in writev" with all fields, debug point,
    `NGX_CHAIN_ERROR`; `src/os/unix/ngx_linux_aio_read.c:69-72` "second aio post";
    `src/os/unix/ngx_process_cycle.c:1012-1014` (area D).
  - `src/http/ngx_http_core_module.c:1910-1913` second header send; `src/http/ngx_http_script.c:833-838`
    script buffer overrun about to happen, request fails with 500 (area E).
  - `src/http/ngx_http_write_filter_module.c:83-98` "zero size buf in writer", `:250-255`;
    `src/http/ngx_http_request_body.c:166-170` negative rest (area F).
  - `src/os/unix/ngx_process.c:611-627`: `ngx_debug_point()` raises SIGSTOP or calls `ngx_abort()`
    per configuration, else returns; `src/core/nginx.c:35-38`, `:86-91` the `debug_points
    stop|abort` directive.
  - Searches over scope: no `assert`, `<assert.h>` or `NDEBUG`; 21 `ngx_debug_point();` call sites,
    20 preceded within 20 lines by an ALERT message (the exception is
    `src/os/unix/ngx_linux_sendfile_chain.c:171-173`, which calls it bare before returning an error).
- **Check:** grep for `assert`, `abort()` or a deliberate crash used to report a broken invariant:
  each is a violation. An invariant check is ordinary code present in release builds that logs at
  ALERT with the state needed to diagnose it, optionally calls `ngx_debug_point()`, then returns an
  error or skips the bad item. A silent return from an internal-consistency check is also a
  violation.
- **Applies when:** a long-running server where one bad request must not take down the process.
- **Don't apply when:** continuing after a broken invariant would corrupt persistent data; fail fast
  there.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-INV-002: Guard each state change by testing the flag it depends on (`if (ev->timer_set) ngx_del_timer(ev)`), and make send, finalize and close idempotent behind a guard checked first, logging ALERT when the guard shows a call that should not happen twice.

- **Rationale:** in an event-driven server several paths (timeout, client abort, normal completion)
  can reach the same transition or teardown; state flags make each transition a no-op when already
  done, and the alert turns an unexpected second call into a diagnosable line instead of a double
  free.
- **Evidence:**
  - `src/event/ngx_event.c:286-292`, `:300-307`: add an event only if `!active && !ready`;
    `src/event/ngx_event_posted.h:19-21` post only if `!posted`; `src/event/ngx_event_pipe.c:71-77`;
    `src/core/ngx_resolver.c:333-335` (area C).
  - `src/core/ngx_connection.c:1292-1295` close on an already-closed connection logs ALERT and
    returns; `src/core/ngx_thread_pool.c:233-236` posting an active task (area A).
  - `src/os/unix/ngx_linux_aio_read.c:69-72` "second aio post" (area D).
  - `src/http/ngx_http_header_filter_module.c:176-180` `if (r->header_sent) return NGX_OK;
    r->header_sent = 1;`; `src/http/ngx_http_upstream.c:4795-4802` "the request was already
    finalized" when `u->cleanup == NULL`; `src/http/ngx_http_request.c:3987-3990` "http request
    already closed"; `:2711-2716` an already-posted request is skipped; `:2823-2836` subrequest
    "logged again" alert; `:3951-3952` count already zero (area F).
  - Search over scope: 40 `if (... timer_set) {` guards in 10 files (areas A, C, F); of 36
    `ngx_del_timer(` calls, 34 directly follow a `timer_set` test, one sits inside
    `ngx_add_timer`'s own `if (ev->timer_set)` block (`src/event/ngx_event_timer.h:75`), and one is on
    a path where the timer is known to be set (`src/http/ngx_http_request.c:3713`).
- **Check:** timer deletion, event registration and queue posting are preceded by the matching flag
  test (or sit on a path where the flag is known); every teardown or one-shot function tests a state
  flag or pointer first and sets it before acting. Violations: an unconditional `ngx_del_timer`, or a
  close function that dereferences freed state when called twice.
- **Applies when:** callback-driven lifecycles with several termination triggers.
- **Don't apply when:** strictly linear lifecycles enforced by types (e.g. move-only handles), or
  code where a violated precondition should stop the program.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-INV-003: Clear the links of a node removed from a queue or tree so that later use of the stale node fails at once; in the hot queue macro, do this only in `NGX_DEBUG` builds.

- **Rationale:** a use after unlink turns into an immediate NULL dereference at the faulty line
  instead of silent list corruption.
- **Evidence:**
  - `src/core/ngx_queue.h:73-85`: under `NGX_DEBUG`, `ngx_queue_remove` also sets `prev` and `next` to
    `NULL`; the release version does not.
  - `src/core/ngx_rbtree.c:184-188`, `:240-244`: every delete clears `left`, `right`, `parent` and
    `key` under a `/* DEBUG stuff */` comment, unconditionally (not under `#if`).
  - `src/event/ngx_event_timer.h:40-44` and `src/event/ngx_event_timer.c:84-88`: the timer code clears
    `left/right/parent` again under `#if (NGX_DEBUG)` after `ngx_rbtree_delete`, which already did.
- **Check:** each "remove from list/tree" operation poisons the removed node's links, at least in
  debug builds. Violation: an unlink that leaves live-looking `next`/`prev` pointers in the node.
- **Applies when:** intrusive containers whose nodes outlive their membership.
- **Don't apply when:** containers own and free their nodes on removal, or nodes are deliberately
  left linked for lock-free readers.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### NGINX-INV-004: Detect stale event notifications for a reused connection slot with an `instance` bit that flips on reuse and travels in the low bit of the kernel's user pointer.

- **Rationale:** epoll may still report an event for a connection closed and reopened earlier in the
  same batch; comparing the bit drops it instead of firing the new connection's handler.
- **Evidence:**
  - `src/event/ngx_event.h:26-27`: the comment "used to detect the stale events in kqueue and epoll"
    and the field; `src/event/ngx_event.c:767` initial value.
  - `src/core/ngx_connection.c:1252-1258`: `ngx_get_connection` flips `instance` on both events at
    reuse.
  - `src/event/modules/ngx_epoll_module.c:621`, `:706`: pointer tagged with the bit; `:839-853`
    untag, compare, skip stale events; `:909-918` second check for the write event.
- **Check:** event registration stores a generation tag with the object pointer and delivery compares
  it. Violation: dispatching purely on a pointer or fd returned by the kernel.
- **Applies when:** event loops that reuse connection objects or descriptors within one batch.
- **Don't apply when:** every registration uses a freshly allocated, never-reused key.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## CTL: Function shape and control flow

### NGINX-CTL-001: Declare all locals at the top of the function in one block with the names aligned in one column (`*` attached to the name, hanging left of the column), give them no initialisers except a first group of typed aliases of `void *` arguments set apart by a blank line, and order types roughly shortest first.

- **Rationale:** a function's whole state reads as one aligned table, and assignments sit next to the
  logic that needs them instead of hiding in declarations. The alias group documents what an opaque
  `data`/`conf`/`parent`/`child` argument really is. The style is C89-compatible.
- **Evidence:**
  - `src/core/ngx_cycle.c:41-55`: types from `void` to `ngx_core_module_t`, names in one column, the
    array last (A).
  - `src/core/ngx_palloc.c:366`, `:381-383`: `ngx_pool_cleanup_file_t  *c = data;`, a blank line,
    then the ordinary block (B).
  - `src/event/ngx_event_accept.c:23-35`: aligned block; a feature-only declaration under `#if` at
    the end (C).
  - `src/event/ngx_event.c:509-513`: a bare `{ }` block opened under `#if` to declare variables only
    that code needs (C).
  - `src/os/unix/ngx_files.c:98-99` (D); `src/http/ngx_http.c:125-132` (E):
    `char` ... `ngx_http_core_main_conf_t`, shortest to longest.
  - `src/http/ngx_http_core_module.c:3616-3620`: two alias lines (`*prev = parent`,
    `*conf = child`), a blank line, then the block (E).
  - Search (in scope, my script over function bodies): names share one column in 614 of 619
    top-of-function declaration groups of two or more lines; types are non-decreasing in length in
    385 of 419 groups of three or more (92%), so the order is a tendency. All 101 initialised
    declarations are aliases of arguments (`= conf` 52, `= data` 33, `= parent`/`child`/`post` and
    casts of `data`) except three `static ... = 1;` locals (`src/event/ngx_event_accept.c:34`,
    `src/event/modules/ngx_epoll_module.c:767`, `src/core/ngx_open_file_cache.c:561`). No
    declaration follows a statement at function level other than in bare blocks and alternative
    `#else`/`#elif` bodies (e.g. `src/os/unix/ngx_time.c:40-43`).
- **Check:** no declaration after the first statement except in a bare block or an `#if`
  alternative; names line up within each block; no initialiser that computes a value. Flag only clear
  reversals of the type-length order. Violations: `ngx_uint_t i = 0;`, a declaration mixed into code,
  ragged alignment.
- **Applies when:** C code in the C89 tradition wants one mechanically checkable layout.
- **Don't apply when:** C99+/C++ code benefits from declaring at first use (narrow scope, `const`
  locals, RAII).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-CTL-002: Lay code out with 4-space indentation and no tabs, lines within 80 columns, the return type of a definition on its own line and the name at column 0, and two blank lines between top-level definitions.

- **Rationale:** layout uniform enough to check mechanically keeps diffs small and never becomes a
  review topic; `grep '^name('` finds any definition.
- **Evidence:**
  - `src/core/ngx_cycle.c:38-39`: `ngx_cycle_t *` then `ngx_init_cycle(...)`; `:953-957` two blank
    lines between functions (A).
  - `src/event/ngx_event_accept.c:20-21` (C); `src/http/ngx_http.c:122-123` (E).
  - Search (in scope, 89,428 lines): 0 lines over 80 columns (181 exactly 80), 0 tab characters,
    0 trailing spaces.
  - Script: 1,182 definitions with the name at column 0; the only 3 with the type on the same line are
    libc stubs in the `NGX_TEST_BUILD_EPOLL` block (`src/event/modules/ngx_epoll_module.c:53`, `:61`,
    `:69`). A closing `}` at column 0 is followed by two blank lines 1,021 times and by one 92 times,
    91 of those directly before a preprocessor line.
- **Check:** `awk 'length > 80'` and a tab grep return nothing; each definition has the type on the
  line above `^name(`; two blank lines separate definitions. Violations: a `static int foo(...)`
  header on one line, long lines, tabs, a single blank line between functions.
- **Applies when:** a C codebase wants a uniform, diff-friendly layout without a formatter.
- **Don't apply when:** an automatic formatter with a different house style is already enforced.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-CTL-003: Brace every `if`, `else` and loop body, and when a condition wraps, start each continuation line with the operator and put the opening `{` on its own line.

- **Rationale:** a body can be extended without adding braces, and a wrapped condition cannot be
  confused with the first line of the block because the brace stands alone between them.
- **Evidence:**
  - `src/core/ngx_cycle.c:337-339`: `|| ngx_strcmp(...)` on the continuation line, `{` alone (A).
  - `src/http/ngx_http_upstream_round_robin.c:295-297`: `&& !resolve` continuation inside `#if` (F).
  - Search (in scope): 472 continuation lines begin with `||`/`&&`; 0 lines end with one.
  - Script: of wrapped `if`/`while`/`for` conditions, 505 put `{` on its own line and 3 do not
    (`src/core/ngx_json_parse.c:758`, which closes with `) {` on its own line, and
    `src/http/ngx_http_upstream_round_robin.c:295`, `:997`, whose last line is an `#endif`). Every
    single-line control header is followed by `{` except 11 cases, all of them a `} else` or `if`
    that continues across an `#if`/`#endif` (`src/core/ngx_inet.c:653`,
    `src/core/ngx_output_chain.c:585`, `src/http/ngx_http_header_filter_module.c:363`) or macro bodies
    (`src/core/ngx_log.h:89`).
- **Check:** grep for control headers not followed by `{`, for lines ending in `||`/`&&`, and for a
  wrapped condition closed by `) {`. Violations: `if (x) return;`, an unbraced `else`, a trailing
  operator, a brace on the last condition line.
- **Applies when:** any C-family code without a formatter that enforces this.
- **Don't apply when:** a formatter with a different wrapping style is enforced.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-CTL-004: Use the fixed statement forms: `for ( ;; )` for infinite loops, `/* void */` to mark empty loop clauses and bodies, `case` labels at the same indent as their `switch`, and a blank line before `} else` that follows a block.

- **Rationale:** one spelling per construct makes intent searchable and deliberate emptiness visible;
  the blank line before `} else` separates the branches visually.
- **Evidence:**
  - `src/core/ngx_conf_file.c:248`: `for ( ;; ) {`; `:381` `for ( /* void */ ; cmd->name.len; cmd++)` (A).
  - `src/core/ngx_cycle.c:1134`: `while (...) { /* void */ }` (A).
  - `src/event/ngx_event_pipe.c:29`: `for ( ;; )`; `:363` `{ /* void */ }` (C).
  - `src/os/unix/ngx_process_cycle.c:468-470`: `switch (signo) {`, blank line, `case` at the switch's
    indent (D).
  - `src/http/ngx_http_request.c:1132`: `for ( ;; )` (F).
  - Search (in scope): `for ( ;; )` 87 times in 34 files; `for (;;)` and `while (1)` 0 times;
    `/* void */` 83 times in 32 files.
  - Script: in 175 `switch` statements, 874 labels sit at the switch's indent and 20 are indented one
    level (only two switches: `src/http/ngx_http_core_module.c:5106`,
    `src/http/ngx_http_special_response.c:437`).
  - Script: `} else` is preceded by a blank line 550 times and not 38 times (3 in macro bodies, 7 after
    a preprocessor line, 28 others, mostly one-statement branches in `ngx_vslprintf`,
    `src/core/ngx_string.c:296-358`). The blank line is the strong convention, not a law.
- **Check:** grep for `for (;;)`, `while (1)`, empty `;` bodies without `/* void */`, `case` indented
  under `switch`, and `}` immediately followed by `} else` on the next line. Treat the last as a
  preference.
- **Applies when:** a codebase wants a fixed, greppable spelling for each construct.
- **Don't apply when:** a formatter imposes a different form.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-CTL-005: Use `goto` only to jump forward to a label that names the outcome (`failed`, `done`, `invalid`, `found`, `next`, ...), and backward only to an explicit retry label (`again`, `eintr`); continue an outer loop from an inner search loop with `goto next;` to a `next:` label placed just before the outer loop's `continue;`.

- **Rationale:** C has no labelled `break`/`continue`. A jump to a label that names the outcome is
  clearer than a `found` flag tested after the loop, and shared exits run once without duplicated
  code. Restricting backward jumps to named retry labels keeps `goto` from becoming a loop.
- **Evidence:**
  - `src/core/ngx_cycle.c:487`, `:505`: `goto shm_zone_found;` to an indented `shm_zone_found:`
    before the outer loop continues (A).
  - `src/core/ngx_module.c:296`: `goto again;` restarts the index search (A).
  - `src/core/ngx_regex.c:249-261`: `failed:` and `nomem:` at column 0 at the end of the function (B).
  - `src/core/ngx_hash.c:41-42`, `src/core/ngx_inet.c:553-554`: `next:` then `continue;` (B).
  - `src/os/unix/ngx_writev_chain.c:205`, `:225`: `eintr:` retry label, the backward jump after
    `EINTR` (D).
  - `src/http/ngx_http.c:2131`, `:2144-2146`: `goto next;` to `next:`, blank line, `continue;` (E).
  - `src/http/ngx_http_parse.c:2257`, `:2469`: `goto invalid;` to `invalid:` at the end (F).
  - `src/http/ngx_http_upstream.c:2583`, `:2605`: `again:` re-runs header processing after early
    hints (F).
  - Script (in scope): 498 `goto` statements in 38 files; 11 jump backward, all to `again` (6) or
    `eintr` (5). The commonest labels are `failed` 41, `done` 27, `next` 15, `found` 10, `invalid` 9.
    Function-exit labels sit at column 0 (138); loop-local labels such as `next:` and
    `*_found:` are indented at the loop body's level (30). `goto next;` occurs 40 times.
  - Exception: some loops still use a flag (`found` in `src/core/ngx_conf_file.c:372`), so the rule
    is a preference for new code, not a ban on flags.
- **Check:** every label names an outcome and follows the jumps to it, except a retry label; labels
  are never numbered (`l1`, `out2`). Violations: a backward `goto` used as a loop, a flag set in an
  inner loop only so the outer loop can skip, or a jump into a block.
- **Applies when:** C functions with nested search loops or several exits sharing an epilogue.
- **Don't apply when:** the language has labelled `break`/`continue`, `defer`, RAII or `finally`, or
  the inner loop can simply be a function.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### NGINX-CTL-006: Write byte parsers as one loop with a `switch` on a function-local `enum` state (`sw_*`), rejecting bad bytes in the state that sees them; when input can arrive in pieces, load the state from the object, save it back with the position, and return `NGX_AGAIN` when the buffer runs out.

- **Rationale:** every byte is examined once with no backtracking, each state's accepted characters
  are explicit, and a parser whose state lives in the request or context can stop at any buffer
  boundary and resume without rescanning or buffering the whole message.
- **Evidence:**
  - `src/core/ngx_string.c:1706-1723`: `ngx_unescape_uri`: `enum { sw_usual = 0, sw_quoted, ... }
    state`, `while (size--)`, `switch (state)` (B).
  - `src/core/ngx_json_unescape.c:31-34`, `:88`: the same form (B).
  - `src/os/unix/ngx_control.c:1076-1079`, `:1104`, `:1109`, `:1466`: the control-socket request
    parser loads `state = r->state`, switches on it, and saves `r->state = state` (D).
  - `src/http/ngx_http_parse.c:111-139`, `:141`: the request-line enum, then `state = r->state`;
    `:846-849` `b->pos = p; r->state = state; return NGX_AGAIN;` (F).
  - `src/http/ngx_http_request.c:2277-2280`: `ngx_http_validate_host` uses the same enum and switch
    form for a one-shot check (F).
  - Search (in scope): 10 function-local state enums starting `sw_... = 0` in 5 files (6 in
    `ngx_http_parse.c`, one each in `ngx_string.c`, `ngx_json_unescape.c`, `ngx_control.c`,
    `ngx_http_request.c`); `ngx_parse_time` keeps the older `st_*` prefix (`src/core/ngx_parse.c:118-119`).
    `ngx_http_parse.c` has 8 loads or saves of `r->state`/`ctx->state`.
- **Check:** hand-written parsers keep state in a local enum and dispatch with `switch`; streaming
  parsers never assume a complete message, return `NGX_AGAIN` with state saved, and reject
  unexpected bytes by default. Violations: `sscanf`/`strtok`/`strchr` chains over network input, or a
  parser that restarts from the beginning on each read.
- **Applies when:** input is untrusted and may arrive in pieces.
- **Don't apply when:** the grammar is complex enough to justify a generated parser, or the input is
  always small and complete.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-CTL-007: Walk an `ngx_list_t` with the documented part-iteration idiom: one flat `for (i = 0; /* void */ ; i++)` loop that, when `i >= part->nelts`, breaks if `part->next` is NULL or else moves to the next part and resets `i = 0`.

- **Rationale:** the list is a chain of arrays; one flat loop with an index reset visits every element
  without nested loops, so `continue` and `goto` act on the element itself.
- **Evidence:**
  - `src/core/ngx_list.h:55-77`: the idiom is written out in a header comment (B).
  - `src/core/ngx_cycle.c:370-379`, `:420-429`: open files and shared memory zones (A).
  - `src/core/ngx_regex.c`: 2 uses (B).
  - `src/os/unix/ngx_process.c:587-596`: shared memory zones in the worker (D).
  - `src/http/ngx_http_variables.c:953-963`: request headers (E).
  - `src/http/ngx_http_header_filter_module.c`: 4 uses over response headers (F).
  - Search (in scope): `>= part->nelts` occurs 25 times in 9 files outside `ngx_list.h`.
- **Check:** code walking an `ngx_list_t` uses this shape. Violations: a hand-rolled nested loop, or
  walking only `part.elts`, which misses later parts.
- **Applies when:** chunked containers are iterated in many places.
- **Don't apply when:** the language has iterators or generators.
- **Strength:** core
- **Basis:** both (header comment at `src/core/ngx_list.h:55-77`)
- **Transfer:** C-specific

### NGINX-CTL-008: Shape HTTP connection event handlers for an active request the same way: handle `timedout` (or `c->close`) first, do the work, and end every path with `ngx_http_run_posted_requests(c)`; reading handlers do the work in a `for ( ;; )` loop that `break`s on every outcome.

- **Rationale:** subrequests woken during the handler are queued, not run recursively. Running them at
  a single exit point bounds stack depth and makes sure they always run.
- **Evidence:**
  - `src/http/ngx_http_request.c:1123-1128`, `:1132`, `:1268`: request line: timeout check and
    return, `for ( ;; )`, posted requests at the end (F).
  - `src/http/ngx_http_request.c:1413-1418`, `:1424`, `:1588`: request headers, the same shape (F).
  - `src/http/ngx_http_request.c:2650-2669`: `ngx_http_request_handler` runs posted requests on the
    `c->close` path and at the end (F).
  - `src/http/ngx_http_upstream.c:1341-1353`: `ngx_http_upstream_handler` ends with the call (F).
  - Search (in scope): `ngx_http_run_posted_requests(` is called 14 times in 4 .c files.
- **Check:** every function installed as `c->read->handler`/`c->write->handler` for an active request
  ends with `ngx_http_run_posted_requests(c)` and has no `return` after the timeout check that
  bypasses it. Violation: a return from inside the loop that skips the call.
- **Applies when:** event loops with internally posted continuations.
- **Don't apply when:** the scheduler drains its own queue after every callback.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## STA: State and reentrancy

### NGINX-STA-001: Treat configuration as an immutable cycle object rebuilt on every reload, committed only after every step succeeds and kept running on the old cycle on failure; reach the current one through the process-wide `volatile ngx_cycle_t *ngx_cycle` only in code that has no context passed in.

- **Rationale:** a bad reload must never leave the server half-configured, and keeping old and new
  cycles side by side lets existing connections finish on the old configuration. Most functions get
  their cycle, log or pool explicitly; low-level facilities and handlers that cannot thread a context
  through still need the current one. `volatile` reflects that the pointer changes on reload.
- **Evidence:**
  - `src/core/ngx_cycle.c:39`, `:67-72`: `ngx_init_cycle(old_cycle)` builds a new cycle with its own
    pool from the old one (A).
  - `src/core/ngx_cycle.c:641`: `/* commit the new cycle configuration */`; `:843`
    `/* rollback the new cycle configuration */` (A).
  - `src/core/ngx_cycle.c:1380-1432`: `ngx_clean_old_cycles` frees old cycles from a timer only once
    no connection fd is live (A).
  - `src/core/ngx_module.c:126-131`: a comment explains that module indices must stay valid for the
    previous cycle in case of rollback (A).
  - `src/core/ngx_cycle.c:21`, `src/core/ngx_cycle.h:141`: the global and its `extern` (A).
  - `src/core/ngx_shmtx.c:34`, `src/core/ngx_slab.c:816`: the lock and slab code log through
    `ngx_cycle->log` because they receive no log (A).
  - `src/core/ngx_connection.c:1391-1394`: "need cast as ngx_cycle is volatile" (A).
  - `src/os/unix/ngx_process_cycle.c:247-253`: the master calls `ngx_init_cycle(cycle)`; on NULL it
    keeps `cycle = (ngx_cycle_t *) ngx_cycle` and continues, else it publishes `ngx_cycle = cycle` (D).
  - `src/event/ngx_event_accept.c:45`, `:139-140`: the accept handler receives only the event, so it
    reads the event configuration and connection counts through `ngx_cycle` (C).
  - Search (in scope): `ngx_cycle->log` 117 times in 18 files, mostly in the control socket, the
    cache manager, locks, process management and slab code.
- **Check:** a reload path builds new state beside the old, has an explicit commit point and a
  rollback branch, and defers destroying old state until nothing references it. Functions that
  receive a log, cycle or connection use it rather than the global. Violations: in-place mutation of
  live configuration during parsing, or `ngx_cycle->log` in a function that has a contextual log.
- **Applies when:** a long-lived server reloads configuration without dropping traffic.
- **Don't apply when:** a one-shot process reads configuration once at start, or a library must let
  several independent instances share a process.
- **Strength:** core
- **Basis:** both (comments at `src/core/ngx_cycle.c:641`, `:843`, `src/core/ngx_module.c:126-131`)
- **Transfer:** any language

### NGINX-STA-002: Keep process-wide state in `ngx_`-prefixed globals defined in exactly one `.c` file and declared `extern` in that subsystem's header, and keep file-private state `static`.

- **Rationale:** each worker is a single-threaded process with its own copy of every global after
  `fork()`, so globals are the simple and fast home for per-process state; the header lists what
  other files may touch and which module owns it.
- **Evidence:**
  - `src/core/ngx_times.c:26-35`: `static` slot and lock, exported `volatile` cached times;
    `src/core/ngx_times.h:34-49` the externs (A).
  - `src/os/unix/ngx_alloc.c:12-14` with `src/os/unix/ngx_alloc.h:40-42`: `ngx_pagesize` and friends (B).
  - `src/event/ngx_event.c:38-58`: definitions, `static` for private ones; `src/event/ngx_event.h:427-436`
    the externs (C).
  - `src/event/ngx_event_posted.c:13-15`: the posted-event queues (C).
  - `src/os/unix/ngx_process.c:29-36` with `src/os/unix/ngx_process.h:78-87` (D).
  - Search (in scope): `extern` declarations of non-module variables inside .c files occur only at
    `src/os/unix/ngx_linux_aio_read.c:13-14` (the epoll module's `ngx_eventfd` and `ngx_aio_ctx`)
    and `src/os/unix/ngx_setproctitle.c:30` (libc's `environ`); `extern ngx_module_t` in .c files is
    the normal way to reference another module.
- **Check:** every non-static global is `ngx_`-prefixed and has an `extern` in the header of the file
  that defines it; private globals are `static`. Violations: an `extern` for another file's internals
  written inside a .c file, or an unprefixed global.
- **Applies when:** single-threaded-per-process designs.
- **Don't apply when:** multithreaded code sharing these globals, where they need locking or should be
  context objects.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-STA-003: Share data between worker processes through named shared-memory zones registered at configuration time with `ngx_shared_memory_add(cf, name, size, tag)`, each with an `init(zone, old_data)` callback that handles both a fresh and an inherited zone.

- **Rationale:** shared state survives reloads without copying (a zone with the same name, tag and
  size is reused and its init receives the previous data), ownership is explicit through the tag, and
  misuse (one name with two tags or sizes) is caught before workers start.
- **Evidence:**
  - `src/core/ngx_cycle.c:1306-1356`: lookup by name; "already declared for a different use" on a tag
    mismatch and "conflicts with already declared size" on a size mismatch (A).
  - `src/core/ngx_cycle.c:481`, `:493`, `:501`: a matching old zone is passed to `init` with its old
    data; otherwise the zone is allocated and `init` gets the previous cycle's data pointer (A).
  - `src/http/ngx_http_file_cache.c:2699-2712`: the cache registers its zone, rejects a duplicate and
    sets `init`; `:83-94` `ngx_http_file_cache_init` compares the new configuration with the old
    cache's (F).
  - Exception: the event core allocates its fixed accept-mutex and statistics block directly with
    `ngx_shm_alloc` (`src/event/ngx_event.c:560-570`); in scope only that core block bypasses zones.
- **Check:** cross-process data in feature code is allocated only from registered zones, and each
  zone's init handles inherited data. Violations: ad hoc `mmap`/`shmget` in feature code, or an init
  callback that ignores the old data.
- **Applies when:** a multi-process server needs shared counters or caches that survive reloads.
- **Don't apply when:** single-process or thread-only designs.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-STA-004: Read time from the cached clock (`ngx_time()`, `ngx_current_msec`, the `ngx_cached_*_time` strings) refreshed once per event-loop iteration, never from a time system call in ordinary code.

- **Rationale:** time is read constantly (timers, logs, headers); caching avoids a syscall per read and
  formats the strings once per second, and millisecond staleness is acceptable. Writers fill a ring of
  slots and publish with a memory barrier, so readers, including signal handlers, need no lock.
- **Evidence:**
  - `src/core/ngx_times.c:15-22`: comment stating the lock-free slot design; `:182-189` barrier, then
    publish the pointers (A).
  - `src/core/ngx_times.h:36`: `#define ngx_time() ngx_cached_time->sec` (A).
  - `src/core/ngx_log.c:117-118`: the log prefix copies `ngx_cached_err_log_time` (A).
  - `src/event/modules/ngx_epoll_module.c:800-806`: one `ngx_time_update()` after `epoll_wait` (C).
  - `src/event/ngx_event_timer.h:56`: timer keys from `ngx_current_msec` (C).
  - `src/http/ngx_http_request.c:3811`: lingering close computes its deadline from `ngx_time()` (F).
  - Search (in scope): `ngx_time()` 68 times in 16 files, `ngx_current_msec` 34 times in 13 files. The
    only direct `gettimeofday`/`clock_gettime`/`time()` calls are in `src/core/ngx_times.c:94`,
    `:201`, `:227` and the start-up timezone probe at `src/os/unix/ngx_time.c:46`.
- **Check:** outside the time module, no `time(`, `gettimeofday(`, `clock_gettime(` or `strftime(`.
  Violation: any such call in protocol or event code.
- **Applies when:** an event loop reads time far more often than seconds pass.
- **Don't apply when:** precise per-call timestamps are needed (profiling, rate measurement inside one
  iteration).
- **Strength:** core
- **Basis:** both (comment at `src/core/ngx_times.c:15-22`)
- **Transfer:** any language

### NGINX-STA-005: Keep per-request module state in the request's context slot (`ngx_http_get_module_ctx`/`ngx_http_set_ctx`), created lazily on first use, never in file-scope variables, and let the framework clear the slots on internal redirects.

- **Rationale:** one worker interleaves thousands of requests, so module state must travel with the
  request; the context array gives each module a private slot per request for one pointer, and
  clearing it on redirect restarts modules cleanly.
- **Evidence:**
  - `src/http/ngx_http.h:82-83`: the macros index `r->ctx` by `module.ctx_index` (E).
  - `src/http/ngx_http_request.c:625-629`: the array is sized `ngx_http_max_module` per request (F).
  - `src/http/ngx_http_copy_filter_module.c:103-111`: get the context; when NULL, `ngx_pcalloc` and
    set it (F).
  - `src/http/ngx_http_core_module.c:2653-2654`, `:2727-2728`: "clear the modules contexts" on
    internal and named-location redirects (E).
  - `src/http/ngx_http_special_response.c:550-555`: contexts cleared except the finalizing module's (F).
  - `src/http/ngx_http_request.h:528-534`: a stated exception: two modules use request bit fields
    instead of context data.
- **Check:** file-scope `static` variables in HTTP code hold only configuration-time data (tables,
  next-filter pointers); per-request data lives in a context struct. Violation: a static buffer or
  counter written while a request is processed.
- **Applies when:** a single-threaded event loop serves interleaved sessions.
- **Don't apply when:** one session per thread with thread-local state.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-STA-006: In create hooks set every directive field to its type's `NGX_CONF_UNSET*` sentinel, and apply defaults only in the init or merge hook through `ngx_conf_init_*_value` / `ngx_conf_merge_*_value(conf, prev, default)`.

- **Rationale:** the sentinel distinguishes "not written in this block" from "set to zero" or "set to
  the default", so defaults and inheritance from outer blocks are applied after parsing without
  ambiguity, and all defaults sit in one place.
- **Evidence:**
  - `src/core/nginx.c:1158-1160`: core create hook sets `NGX_CONF_UNSET`/`NGX_CONF_UNSET_MSEC`;
    `:1189-1190` `ngx_conf_init_msec_value` defaults (A).
  - `src/core/ngx_regex.c:729`, `:755`: `pcre_jit` unset, then `ngx_conf_init_value(..., 0)` (B).
  - `src/event/ngx_event.c:1237-1242`: one UNSET per field; `:1330-1340` `ngx_conf_init_*_value`
    defaults (C).
  - `src/event/modules/ngx_epoll_module.c:1035-1036`, `:1047-1048`: the same in the epoll module (C).
  - `src/http/ngx_http_core_module.c:3596-3604`: server create hook; `:3645-3648`
    `ngx_conf_merge_value(conf->..., prev->..., 1)` (E).
  - `src/http/ngx_http_core_module.c:3583-3587`: fields intentionally left at zero are listed in a
    "set by ngx_pcalloc()" comment (E).
  - Search (in scope): `= NGX_CONF_UNSET` 153 times in 13 files (including `src/os/unix/ngx_process_cycle.c`
    and `src/http/ngx_http_upstream.c`); `ngx_conf_init_*`/`ngx_conf_merge_*` calls 99 times in 10 files.
- **Check:** a create hook writes no real defaults; every field a directive can set is UNSET after
  create (or listed as zeroed in the comment) and later passes through an init or merge macro.
  Violations: a literal default in create, or a field never merged.
- **Applies when:** hierarchical or optional configuration where "absent" must be detectable.
- **Don't apply when:** flat configuration where zero is never a legal explicit value and nothing
  inherits.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-STA-007: Before invoking a callback that may free or re-enter its object, detach the object from its container and save the next element; after the callback, re-check state instead of trusting earlier pointers.

- **Rationale:** handlers routinely close connections, finalize requests or cancel lookups. Unlinking
  first and re-reading afterwards keeps the dispatcher from touching freed memory or a list the
  handler changed.
- **Evidence:**
  - `src/event/ngx_event_timer.c:82-94`: delete from the timer tree, clear `timer_set`, then
    `ev->handler(ev)` (C).
  - `src/event/ngx_event_posted.c:32-34`: `ngx_delete_posted_event(ev)`, then the handler (C).
  - `src/core/ngx_resolver.c:698-702`: `next = ctx->next;` saved before `ctx->handler(ctx)` (C).
  - `src/event/ngx_event_udp.c:184-188`: `if (c->udp)` re-checked after `rev->handler(rev)` (C).
  - `src/core/ngx_thread_pool.c:365-394` (`ngx_thread_pool_handler`): the done list is detached under the
    lock, then each task's next is saved before its handler runs (A).
  - `src/http/ngx_http_request.c:2674-2703` (`ngx_http_run_posted_requests`): each iteration re-checks
    `c->destroyed`, unlinks the posted request, then calls its handler (F).
- **Check:** in dispatch loops the object is unlinked and the iterator advanced before the call, and
  nothing read before the call is trusted after it. Violation: iterating a list while calling handlers
  that may remove the current node.
- **Applies when:** callback-driven code where callbacks may destroy their own objects.
- **Don't apply when:** callbacks provably cannot reach the container (rare).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-STA-008: Represent where a request or connection is in its life by the handler installed in its event pointers (`rev->handler`, `r->read_event_handler`, `r->write_event_handler`, `u->read_event_handler`), advance by assigning the next handler, then call it at once if data may already be buffered.

- **Rationale:** the current handler is the state, so there is no state variable to keep in sync, and
  calling the new handler directly avoids waiting for another readiness event when the data is already
  in the buffer.
- **Evidence:**
  - `src/http/ngx_http_request.c:533-534`: `rev->handler = ngx_http_process_request_line;` then the
    call; `:1222-1223` the same for headers; `:3715-3716` the same from keepalive (F).
  - `src/http/ngx_http_request.c:2202-2204`: the connection switches to the generic request handler
    and reading is blocked (F).
  - `src/http/ngx_http_request_body.c:142-145`: the body-read handler is installed, then the read
    starts at once (F).
  - `src/http/ngx_http_upstream.c:1658-1662`, `:2253`: upstream handlers; the write side becomes
    `dummy_handler` once the request is sent (F).
  - `src/http/ngx_http_core_module.c:888`, `:2736`: entering the phase engine installs
    `ngx_http_core_run_phases` as the write handler (E).
  - Outside HTTP the pattern is rare: `src/core/ngx_resolver.c:578` marks an abandoned lookup by
    swapping its handler for `ngx_resolver_free_handler`, but the resolver also keeps a `state` field.
- **Check:** phase transitions assign the handler before calling or returning; no handler branches on
  a separate phase variable to decide what to do. Violation: a central `switch (r->phase)`
  dispatcher in place of handler swapping.
- **Applies when:** callback-driven protocol state machines.
- **Don't apply when:** the language has coroutines or async/await that express the sequence
  directly.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-STA-009: Let signal handlers only set `sig_atomic_t` flags (plus the signal-safe time update, reaping and logging the process code provides); the main loop tests and clears the flags and does the real work.

- **Rationale:** almost nothing is safe inside a signal handler; deferring work to the loop avoids
  reentrancy bugs. nginx goes further and keeps the few things a handler does use signal-safe: a
  dedicated time updater and error strings that do not need `strerror()`.
- **Evidence:**
  - `src/os/unix/ngx_process_cycle.c:36-51`: every signal flag is `sig_atomic_t` (D).
  - `src/os/unix/ngx_process.c:319-467` (`ngx_signal_handler`): saves `errno`, sets `ngx_quit`,
    `ngx_reconfigure`, `ngx_reap` and similar, logs, reaps children with `waitpid` on `SIGCHLD`,
    restores `errno` (D).
  - `src/os/unix/ngx_process_cycle.c:170-175`: the master loop tests `ngx_reap`, clears it, then acts (D).
  - `src/os/unix/ngx_errno.c:55-68`: comment: `strerror()` is not async-signal-safe, so messages are
    copied; `:17-21` `strerrordesc_np()` is used directly because it is safe (D).
  - `src/event/ngx_event.c:39`, `:621`: `sig_atomic_t ngx_event_timer_alarm`, set by the timer signal
    handler; `src/event/modules/ngx_epoll_module.c:804`, `:811-812` the loop tests and clears it (C).
  - `src/core/ngx_times.c:15-17`, `:215`: the time cache is designed to be updated from a signal
    handler; `ngx_time_sigsafe_update` is what `src/os/unix/ngx_process.c:336` calls (A).
- **Check:** signal handlers contain only flag assignments, saved errno and the safe helpers above.
  Violations: allocation, locking or general library calls inside a handler, or a flag of a type other
  than `sig_atomic_t`.
- **Applies when:** any Unix process that handles signals.
- **Don't apply when:** signals are consumed through `signalfd` or a runtime that already defers them.
- **Strength:** core
- **Basis:** both (comments at `src/os/unix/ngx_errno.c:55-68`, `src/core/ngx_times.c:15-22`)
- **Transfer:** C-family

### NGINX-STA-010: Mark where locks would go in currently single-threaded code with `/* lock <name> mutex */` and `/* unlock <name> mutex */` comments, and name helpers that expect the lock held `*_locked`.

- **Rationale:** the critical sections are designed and documented now, so adding threads later means
  filling in known points rather than rediscovering them.
- **Evidence:**
  - `src/core/ngx_resolver.c:479`, `:486`, `:495`, `:536`: `/* lock name mutex */` and
    `/* unlock name mutex */` around the name-tree work (C).
  - `src/core/ngx_resolver.c:63`, `:612`: `ngx_resolve_name_locked`; `:114`, `:4259`
    `ngx_resolver_free_locked` (C).
  - Search (in scope): 54 such comments, all in `src/core/ngx_resolver.c`.
- **Check:** shared-state sections are bracketed by matching lock/unlock comments, and helpers called
  inside them carry `_locked`. Violation: unbalanced markers.
- **Applies when:** code is likely to gain concurrency later.
- **Don't apply when:** code will never be shared between threads.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### NGINX-STA-011: Hold the state a third-party callback needs (such as the pool for a library's allocator hook) in file-static variables set immediately before the library call and cleared immediately after it.

- **Rationale:** callback APIs without a user-data argument can still allocate from the right pool.
  Clearing afterwards makes a stray callback fail visibly (the allocator returns NULL) instead of
  using a dead pool. This is safe because each worker process is single-threaded.
- **Evidence:**
  - `src/core/ngx_regex.c:75-77`: `static ngx_pool_t *ngx_regex_pool` and friends (B).
  - `src/core/ngx_regex.c:96-109`: `ngx_regex_malloc_init` / `ngx_regex_malloc_done` (B).
  - `src/core/ngx_regex.c:174-180`: set around `pcre2_compile`, then "ensure that there is no current
    pool" (B).
  - `src/core/ngx_regex.c:501-512`, `:528-535` (`ngx_regex_malloc`, PCRE2 and PCRE1 versions): returns NULL when no pool is set (B).
  - Search: the init/done pair is called 18 times in `src/core/ngx_regex.c`; PCRE is the only
    in-scope library with such a hook.
- **Check:** every set of such a static has a matching clear on all paths. Violation: a static pool
  pointer left set after the call returns.
- **Applies when:** wrapping single-threaded C libraries with global allocator hooks.
- **Don't apply when:** the code runs multi-threaded, or the library takes a context pointer.
- **Strength:** local
- **Basis:** both (comment at `src/core/ngx_regex.c:179`)
- **Transfer:** C-family

### NGINX-STA-012: Keep code that runs outside the event loop's control on private or static data: thread-pool handlers read and write only their context struct (inputs, then outputs and `err`) and leave error logging to the event-loop side; before the pool is destroyed at exit, copy whatever a signal handler may still use into static storage.

- **Rationale:** a worker thread runs in parallel with the event loop and a signal can arrive at any
  time; isolating each in data nobody else frees or mutates keeps them free of races and
  use-after-free, and the event-loop side reports errors with full context.
- **Evidence:**
  - `src/os/unix/ngx_files.c:80-91`: `ngx_thread_file_ctx_t`: inputs, blank line, `nbytes`, `err` (D).
  - `src/os/unix/ngx_files.c:158-183`: the thread handler sets only `ctx->err`/`ctx->nbytes` (debug
    logging only); `:128-133` the caller logs the failure (D).
  - `src/os/unix/ngx_linux_sendfile_chain.c:306-313`: the same layout (`sent`, `err` last); its thread
    handler writes only `ctx->sent`/`ctx->err` (D).
  - `src/os/unix/ngx_process_cycle.c:68-70`: static `ngx_exit_cycle`, `ngx_exit_log`,
    `ngx_exit_log_file`; `:702-722` the master copies the log into them, with a comment explaining
    the signal-handler hazard, before `ngx_destroy_pool`; `:1024-1031` the worker does the same (D).
- **Check:** thread handlers read only their context and write results into it; shutdown paths leave
  nothing a signal handler can reach pointing into freed pools. Violations: a thread handler calling
  `ngx_log_error` for failures or touching connection or cycle fields; a signal handler that can log
  through a pool-allocated log after the pool is gone.
- **Applies when:** offloading blocking calls to threads from an event loop, or handling signals in a
  process that frees its pools at exit.
- **Don't apply when:** the work is fully thread-safe and shares nothing, or handlers are disabled
  before teardown.
- **Strength:** local
- **Basis:** both (comment at `src/os/unix/ngx_process_cycle.c:702-707`)
- **Transfer:** C-family

### NGINX-STA-013: Save the whole parser state by struct assignment (`pcf = *cf;`) before parsing a nested configuration block, change only what the block needs (`ctx`, `cmd_type`, `module_type`), and restore it with `*cf = pcf;` on every path.

- **Rationale:** a nested block cannot leak its context into the enclosing block, whatever it changed.
- **Evidence:**
  - `src/event/ngx_event.c:1001-1008`: `events {}`: save, set `ctx`, `module_type`, `cmd_type`, parse,
    restore (C).
  - `src/http/ngx_http.c:219-220`: save and set ctx; `:326` and `:344` restore on the success and the
    `failed:` path (E).
  - `src/http/ngx_http_core_module.c:3100-3106` `server {}`, `:3358-3364` `location {}`, `:3425-3431`
    `types {}`, `:4868-4874` `limit_except {}` (E).
  - `src/http/ngx_http_upstream.c:6502-6508`: `upstream {}` (F).
  - `src/core/ngx_conf_file.c:192`, `:350`: `ngx_conf_parse` itself saves and restores `cf->conf_file`
    around an included file (A).
  - Search (in scope): of 8 `ngx_conf_parse(cf, NULL)` block parses, 7 are wrapped in a whole-struct
    save and restore; the eighth (`src/core/ngx_conf_file.c:96`, `ngx_conf_param`) parses
    command-line parameters at top level and only sets and clears `cf->conf_file`.
- **Check:** every recursive `ngx_conf_parse` call for a block is surrounded by a whole-struct save and
  a restore on every path. Violation: fields of `cf` changed for a block and reset one by one, or not
  reset on an error path.
- **Applies when:** recursive-descent parsing with mutable parser state.
- **Don't apply when:** parser state is immutable or passed by value.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## LIM: Limits and input validation

### NGINX-LIM-001: Check every accumulation on input-derived numbers before it happens: digit loops against a precomputed `cutoff = MAX / 10` and `cutlim = MAX % 10`, scaling against `MAX / scale`, sums against `MAX - addend`.

- **Rationale:** Signed overflow is undefined, and a crafted number must not wrap into a small or
  negative size that passes later checks.
- **Evidence:**
  - `src/core/ngx_string.c:975-987`: `ngx_atoi` cutoff/cutlim; `:1087-1099`: `ngx_atoof` the same
    for `off_t`; `:1038-1040`: fixed-point scale-up checked against `cutoff`.
  - `src/core/ngx_parse.c:31` and `:48`: size suffix limited to `NGX_MAX_SIZE_T_VALUE / 1024` before
    `size *= scale`; `:134-148`: time digits with cutoff; `:247-257`: `value > max`, then
    `total > NGX_MAX_INT_T_VALUE - value` before adding.
  - `src/http/ngx_http_parse.c:2260-2262`: chunk size `> NGX_MAX_OFF_T_VALUE / 16`; `:2410-2412`:
    `> NGX_MAX_OFF_T_VALUE - 9` before adding framing; `:813-817`: HTTP minor version capped at 99
    before scaling.
  - `src/http/ngx_http_request.c:2425-2427`: port guard `port >= 6553 && (...)` before
    `port * 10 + digit`.
  - `src/http/ngx_http_upstream.c:5215-5230`: cutoff/cutlim when parsing a header number.
  - `src/http/ngx_http_request_body.c:1147-1149`: `client_max_body_size - content_length_n < size`,
    written as a subtraction; `src/http/ngx_http_upstream_round_robin.c:86-88`: weight sum checked
    against `NGX_MAX_SIZE_T_VALUE`.
  - Searched elsewhere: in `src/event`, `src/os/unix` and the HTTP framework files this pattern
    appears only as send-limit clamping (NGINX-LIM-005), so the evidence comes from two areas.
- **Check:** Any `v = v * k + d`, `v *= scale` or `total += n` on external data has a bound check
  against `MAX / k` or `MAX - n` first. A violation is an accumulation checked only after the fact,
  or an unchecked multiply on parsed input.
- **Applies when:** numbers from configuration or the network are held in fixed-width integers.
- **Don't apply when:** the language checks integer overflow or uses bignums.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-LIM-002: Parse numbers only with the project's checked parsers (`ngx_atoi`, `ngx_atoof`, `ngx_parse_size`, `ngx_parse_offset`, `ngx_parse_time`), and always test the result for `NGX_ERROR`, plus zero where zero makes no sense.

- **Rationale:** Configuration, the inherited `NGINX` environment variable and peer headers are
  untrusted text. One overflow-checked parser that rejects empty input and non-digits rules out
  silent wraparound and `atoi`'s permissiveness.
- **Evidence:**
  - `src/core/ngx_string.c:967-991`: `ngx_atoi` returns `NGX_ERROR` for empty input, non-digits and
    overflow.
  - `src/core/ngx_conf_file.c:1189-1191` (`invalid number`), `:1343-1351` (`bufs` rejects
    `NGX_ERROR` and 0); `src/core/nginx.c:1454-1456`; `src/core/nginx.c:502-508` (socket numbers
    from the environment); `src/core/ngx_thread_pool.c:482-488` (`threads=` rejects 0).
  - `src/event/ngx_event.c:1046-1050`: `worker_connections`.
  - `src/http/ngx_http_core_module.c:4204-4211`: `backlog` rejects `NGX_ERROR` and 0.
  - `src/http/ngx_http_upstream.c:5037-5043`: an upstream `Content-Length` that `ngx_atoof` rejects
    is an invalid header.
  - Search (in-scope `.c` files): no `atoi`, `atol`, `strtol`, `strtoul`, `strtoll` or `sscanf`;
    `ngx_atoi` 40 calls, `ngx_parse_time` 17, `ngx_parse_size` 11, `ngx_atoof` 6,
    `ngx_parse_offset` 6.
- **Check:** No libc numeric parsers; every parse result is tested against the error value before
  use. A violation is an untested `ngx_atoi` result or a call to `atoi`/`strtol`.
- **Applies when:** parsing untrusted or user-edited numeric text.
- **Don't apply when:** inputs are already typed (fixed-width binary fields).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-LIM-003: Parse untrusted bytes against an explicit end pointer or remaining length, checking that enough bytes remain before each read or fixed-size cast, and never rely on NUL termination.

- **Rationale:** Network buffers are not NUL-terminated and may be truncated or hostile; every read
  must be proven inside the buffer, and in binary formats a length field must be checked against
  what was actually received before it is trusted.
- **Evidence:**
  - `src/core/ngx_proxy_protocol.c:169-178`: length checked before both signature compares;
    `:273`: `if (p == last) return NULL`; `:414-417`: header length against the buffer; `:451`:
    remaining bytes against the address struct; `:648-662`: the TLV walk checks both the header and
    the value length.
  - `src/core/ngx_parse_time.c:53` (`end - p < 18`), `:168` (`end - p < 14`).
  - `src/core/ngx_resolver.c:1774-1776`: header length; `:1845-1858`: name walk bounded by `n`,
    shortfall to `short_response`; `:2244-2246`: `i + 4 > n`; `:4061-4077`: compression pointer
    targets checked against `last`.
  - `src/http/ngx_http_parse.c:143`, `:903`, `:1684`: the request parsers loop
    `for (p = b->pos; p < b->last; p++)`.
- **Check:** Every pointer advance over input has a comparison against `last`/`end` (or a remaining
  count) dominating it. Violations: casting input to a header struct without a size check, reading a
  field and checking afterwards, or a `while (*p)` loop over request data.
- **Applies when:** any parser of network or file input.
- **Don't apply when:** the input is a trusted C string literal.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-LIM-004: Bound every formatted write into a fixed or precomputed buffer: use `ngx_slprintf`/`ngx_snprintf` with an end pointer or size, or size the buffer from worst-case `*_LEN`/`*_STRLEN` constants and `sizeof("literal") - 1`, and where a value pass follows a separate length pass, check remaining space before each write anyway.

- **Rationale:** Log and status paths must not allocate or overflow; the formatters truncate at
  `last`. A visible worst-case literal makes each size self-evident and keeps it right when formats
  change. Where a length pass and a value pass are separate code, the check turns any disagreement
  into a logged 500 instead of a heap overflow.
- **Evidence:**
  - `src/core/ngx_string.c:178`: the formatter loop runs `while (*fmt && buf < last)`.
  - `src/core/ngx_log.c:113-115`: `errstr[NGX_MAX_ERROR_STR]` and `last`; `:120`-`:127`
    `ngx_slprintf(p, last, ...)`; `:152-156`: clamp before `ngx_linefeed`; `:290-298`: room kept for
    the errno text.
  - `src/core/ngx_config.h:83-84`: `NGX_INT32_LEN (sizeof("-2147483648") - 1)`;
    `src/core/ngx_cycle.c:1038` `pid[NGX_INT64_LEN + 2]`, written with `ngx_snprintf` at `:1063`;
    `src/core/ngx_syslog.c:12-15`; `src/core/ngx_times.c:49-58` arrays sized by sample date strings;
    `src/core/ngx_connection.c:180-193`.
  - `src/core/ngx_inet.c:1299-1312`: buffer sized from `NGX_INET6_ADDRSTRLEN + sizeof("[]:65536") - 1`
    and written with a length bound; `src/core/ngx_proxy_protocol.c:344-348`: "too small buffer"
    alert before writing.
  - `src/http/ngx_http_header_filter_module.c:320` with `:511`: `len += sizeof("Content-Length: ") - 1
    + NGX_OFF_T_LEN + 2`, then `ngx_sprintf` into the buffer so sized.
  - `src/http/ngx_http_script.c:826-842`: `ngx_http_script_check_length`, called before each copy
    (e.g. `:914`), even though a length pass sized the buffer.
- **Check:** Every formatted write into a fixed array passes an end pointer or size; every unbounded
  `ngx_sprintf` writes into a buffer whose size was computed from worst-case constants for exactly
  those fields. Violations: `ngx_sprintf` of variable-length data into a fixed array, magic numeric
  buffer sizes.
- **Applies when:** C formatting of bounded data (numbers, addresses, dates, log lines).
- **Don't apply when:** output size is unbounded; use growable buffers.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-LIM-005: Clamp lengths reported by the kernel or a peer to the buffer actually supplied or to the OS maximum for the call, and bound every copy by its destination.

- **Rationale:** `accept`/`recvmsg`/`getsockname` may report an address length larger than the
  buffer; kernels reject or silently truncate oversized counts (sendfile caps at 2G minus a page);
  a peer's declared length must not size a read beyond the buffer. Clamping first keeps the copy
  and the arithmetic exact.
- **Evidence:**
  - `src/core/ngx_connection.c:171-172`: `getsockname` length clamped to `sizeof(ngx_sockaddr_t)`.
  - `src/event/ngx_event_accept.c:165-167` and `src/event/ngx_event_udp.c:114-116`: the same after
    `accept` and `recvmsg`.
  - `src/core/ngx_resolver.c:1444-1447`: "buffer overflow" check before writing a TCP query;
    `:1731-1733`: frame length against data received.
  - `src/os/unix/ngx_writev_chain.c:40-44`: limit clamped to `NGX_MAX_SIZE_T_VALUE - ngx_pagesize`,
    0 meaning no limit; `src/os/unix/ngx_linux_sendfile_chain.c:29-46`, `:70-73`:
    `NGX_SENDFILE_MAXSIZE` with the kernel history in a comment.
  - `src/os/unix/ngx_linux_init.c:43-47`: `ngx_cpystrn(..., sizeof(dst))`;
    `src/os/unix/ngx_errno.c:40`, `:88`: `size = ngx_min(size, len)` before copying;
    `src/os/unix/ngx_setproctitle.c:92-95`: every copy bounded by `ngx_os_argv_last - p`.
  - `src/http/ngx_http_request_body.c:366-372`: read size is the buffer's free space, cut to the
    client's remaining declared body.
- **Check:** Lengths from syscalls or the wire are compared with buffer sizes before use in a copy;
  send primitives clamp to a named maximum. Violations: `memcpy(dst, src, reported_len)`, a copy
  whose length comes only from the source, or an unbounded `off_t` passed to a call with a kernel cap.
- **Applies when:** any code copying by externally reported length, or calling APIs with size caps.
- **Don't apply when:** memory-safe languages with bounds-checked buffers.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-LIM-006: Give every client- or remote-controlled resource a configurable or named limit (header count and buffers, body size, chunk overhead, subrequest output, subrequest and redirect depth, DNS pointer and CNAME chains), and cap every loop or recursion whose length input or configuration can drive with a counter that fails cleanly.

- **Rationale:** A server that allocates or loops in proportion to input can be exhausted by one
  client, and hostile or mistaken input (compression-pointer loops, rewrite cycles, recursive
  variables) can loop forever. A cap turns this into a logged error with a specific status.
- **Evidence:**
  - `src/http/ngx_http_request.c:1496-1502`: `max_headers`, finalising with 494
    (`NGX_HTTP_REQUEST_HEADER_TOO_LARGE`); `:2241-2253`: `client_max_body_size`, 413.
  - `src/http/ngx_http_request_body.c:1268-1276`: chunked framing overhead above
    `received / 8 > length + 1 MiB` gives 400.
  - `src/http/ngx_http_postpone_filter_module.c:198-204`: `subrequest_output_buffer_size`.
  - `src/http/ngx_http_request.h:12-14`: `NGX_HTTP_MAX_URI_CHANGES`, `MAX_SUBREQUESTS`,
    `MAX_BLOCKED`; `src/http/ngx_http_copy_filter_module.c:158-171`: AIO falls back to synchronous
    reads near `NGX_HTTP_MAX_BLOCKED`, with a comment on the overflow risk.
  - `src/http/ngx_http_core_module.c:1098-1107` and `:2627-2637`: `uri_changes` decremented, 500 at
    zero; `:2441-2455`: subrequest depth and reference-count ceiling.
  - `src/http/ngx_http_variables.c:423`: `ngx_http_variable_depth = 100`; `:640-662`: checked,
    decremented and restored on both paths.
  - `src/core/ngx_resolver.h:37`: `NGX_RESOLVER_MAX_RECURSION 50`; `src/core/ngx_resolver.c:732`;
    `:1807`: `times++ < 100`; `:4038-4043`: "128 pointers should be enough", `:4080` loop error.
- **Check:** For each place that allocates or loops in proportion to input or configuration, find
  the limit and the error path. Violations: growth bounded only by memory, or `while (ptr)`
  following input-supplied links without a counter.
- **Applies when:** any service accepting input from untrusted peers or user configuration that can
  form cycles.
- **Don't apply when:** trusted local batch input, or cycles impossible by construction.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-LIM-007: Check a fixed-capacity table before inserting, refusing with an alert that names the limit, and validate every message from another process (length, ancillary data level and type, slot and pid match) before acting on it.

- **Rationale:** Fixed arrays keep the design simple only if overflow is refused explicitly, and
  the message says which limit to raise. Inter-process data is input like any other.
- **Evidence:**
  - `src/core/ngx_module.c:164-167`: "too many modules loaded" against `ngx_max_module`.
  - `src/core/ngx_hash.c:260-265`: "could not build %s, you should increase %s_max_size".
  - `src/event/ngx_event.c:444-455`: `worker_connections` checked against the listening sockets at
    init.
  - `src/os/unix/ngx_process.c:104-108`: "no more than %d processes can be spawned";
    `src/os/unix/ngx_udp_sendmsg_chain.c:187-191`: "too many parts in a datagram".
  - `src/os/unix/ngx_channel.c:147-174`: zero-length, short message, and wrong ancillary data size,
    level or type are all rejected; `src/os/unix/ngx_process_cycle.c:1120-1124`: a close-channel
    command is ignored unless slot and pid match.
  - The IPC half rests on `src/os/unix` alone, because the channel is nginx's only inter-process
    message path; the capacity half spans four areas.
- **Check:** Every insert into a fixed array has a capacity test with an error naming the limit;
  every IPC read checks size and type before use.
- **Applies when:** fixed tables, or inter-process messages.
- **Don't apply when:** growable containers with a language-enforced bound.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-LIM-008: Reject client requests whose framing or identity is ambiguous instead of picking one interpretation: duplicate singleton headers, duplicate `Host`, `Content-Length` with chunked `Transfer-Encoding`, `Transfer-Encoding` on HTTP/1.0, unknown transfer codings, and `CONNECT` with a body.

- **Rationale:** Ambiguous framing is how request smuggling works: two parties pick different
  interpretations. Refusing removes the disagreement. Upstream responses, which are less
  adversarial, are logged and the duplicate dropped.
- **Evidence:**
  - `src/http/ngx_http_request.c:1834-1856`: a duplicate unique header gives 400, both values logged.
  - `src/http/ngx_http_request.c:1867-1875`: duplicate `Host` gives 400.
  - `src/http/ngx_http_request.c:2049-2055`: `Transfer-Encoding` on HTTP/1.0 gives 400.
  - `src/http/ngx_http_request.c:2061-2068`: `Content-Length` with chunked gives 400.
  - `src/http/ngx_http_request.c:2072-2078`: an unknown `Transfer-Encoding` gives 501.
  - `src/http/ngx_http_request.c:2099-2104`: `CONNECT` with a body gives 400.
  - `src/http/ngx_http_upstream.c:4968-4975`: an upstream duplicate is warned about and ignored
    (`h->hash = 0`).
- **Check:** For every header that determines message length, routing or authority, check the
  behaviour on duplicates and conflicts. A violation is "first wins" or "last wins" for such a
  header from a client.
- **Applies when:** HTTP servers and proxies, or any protocol where intermediaries must agree on
  message boundaries.
- **Don't apply when:** purely informational fields whose merging the protocol defines.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-LIM-009: Validate directive values at configuration time (range, non-zero, alignment, cross-field consistency), through the directive handler, a post handler or the merge step, so that runtime code can use the configuration without re-checking it.

- **Rationale:** Errors surface at startup or reload, where nginx can refuse the new configuration
  safely, instead of at request time.
- **Evidence:**
  - `src/core/ngx_conf_file.c:1466-1480`: `ngx_conf_check_num_bounds`, a reusable post handler;
    `:62` `ngx_conf_size_nonzero_post`.
  - `src/core/ngx_thread_pool.c:482-488`: `threads=` must be positive.
  - `src/event/ngx_event.c:444-455`: `worker_connections` must cover the listening sockets, checked
    in `init_conf`.
  - `src/http/ngx_http_core_module.c:5096-5101`: `error_page` status must be 300-599;
    `:5505-5525`: pool-size post handler (minimum and alignment), attached at `:225`, `:232`;
    `:246`: `&ngx_conf_size_nonzero_post`; `:3636-3641`: cross-field check in merge.
  - `src/http/ngx_http_upstream.c:6564-6567`: server `weight=` rejects 0.
- **Check:** Violations are runtime code re-validating configured values, or configuration that
  accepts values runtime then rejects.
- **Applies when:** configuration is loaded once and used many times.
- **Don't apply when:** configuration changes at runtime without a validation step.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## PRF: Performance idioms

### NGINX-PRF-001: When matching a name against a table of counted strings, compare the lengths first and the bytes only when they are equal.

- **Rationale:** With `ngx_str_t` the length test is one integer compare. It rejects most candidates
  before any byte comparison, and it makes a `strncmp` over the shared length exact.
- **Evidence:**
  - `src/core/ngx_conf_file.c:383-389`: directive lookup, `if (name->len != cmd->name.len) continue;`
    then `ngx_strcmp`.
  - `src/core/ngx_cycle.c:456-466` and `:1326-1334`: shared-zone lookups.
  - `src/core/ngx_hash.c:29-37`: `ngx_hash_find` skips a bucket element on a length mismatch before
    the byte loop.
  - `src/event/ngx_event.c:1090-1091`: the `use` directive matches event-module names;
    `src/core/ngx_resolver.c:3407-3408`.
  - `src/http/ngx_http_variables.c:449-450`, `:516-517`; `src/http/ngx_http_core_module.c:2712-2713`.
  - `src/http/ngx_http_upstream.c:6863-6864`: upstream block lookup.
- **Check:** Name lookups over `ngx_str_t` tables test `len` before calling a compare function.
  Violations: a bare `strcmp` on `.data`, or a prefix compare that ignores `len`.
- **Applies when:** you use counted strings and do linear table lookups.
- **Don't apply when:** the lookup is hashed or the language compares strings natively.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-PRF-002: Make disabled logging nearly free: test the log level inside the logging macro before the logger is called, compile debug logging out without `NGX_DEBUG`, and guard any costly preparation of log arguments with the same level test.

- **Rationale:** Verbose logging sits on hot paths. A filtered-out message then costs one compare
  and no formatting, argument evaluation or call.
- **Evidence:**
  - `src/core/ngx_log.h:88-89` and `:94-96`: `ngx_log_error` expands to
    `if ((log)->log_level >= level) ngx_log_error_core(...)`, and `ngx_log_debug` tests a bitmask;
    `:104-112` the same for GCC variadic macros.
  - `src/core/ngx_log.h:216-228`: `ngx_log_debugN` expand to nothing without `NGX_DEBUG`.
  - `src/core/ngx_log.c:221`: the non-variadic fallback makes the same test before formatting.
  - `src/event/ngx_event_accept.c:290-296`: formatting the peer address for a debug line is done only
    `if (log->log_level & NGX_LOG_DEBUG_EVENT)`; `src/event/ngx_event_udp.c:159`.
  - `src/http/ngx_http_script.c:1115`, `:1149`: rewrite tracing is guarded by
    `r->connection->log->log_level & NGX_LOG_DEBUG_HTTP`.
- **Check:** Logging entry points check the level before formatting; debug messages vanish from
  release builds; work done only to build a log argument sits under a level test. Violation: a
  logger function that formats first and filters afterwards, or address formatting done
  unconditionally for a debug line.
- **Applies when:** high-throughput code has detailed optional logging.
- **Don't apply when:** logging is rare, so a plain function call is simpler.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-PRF-003: Do ASCII case folding and case-insensitive comparison in-house (`ngx_tolower`, `ngx_strcasecmp`, `ngx_strncasecmp`), not with libc's locale-aware functions, and only for 7-bit protocol text.

- **Rationale:** Protocol tokens are ASCII. libc pays locale overhead and could fold bytes
  differently under a non-C locale.
- **Evidence:**
  - `src/core/ngx_string.c:628-633`: the comment "implement our own ngx_strcasecmp()/ngx_strncasecmp()
    to avoid libc locale overhead", for 7-bit ASCII only.
  - `src/core/ngx_string.h:47-48`: `ngx_tolower`/`ngx_toupper` as bit operations.
  - `src/core/ngx_hash.c:657`, `:672`: hashing with `ngx_tolower`.
  - Search: the only libc `tolower` calls in scope are `src/core/ngx_string.c:936-937`, under
    `NGX_HAVE_CASELESS_FILESYSTEM` (not Linux); there are no libc `strcasecmp`/`strncasecmp`/`toupper`
    calls.
  - Uses: `src/core/ngx_conf_file.c:1048` (`on`/`off`), `src/core/ngx_resolver.c:3200`,
    `src/http/ngx_http_request.c:2058`, `src/http/ngx_http_parse.c:2041`.
- **Check:** Grep for `strcasecmp`, `tolower` and `toupper`. Any call on protocol data is a violation.
- **Applies when:** comparing ASCII protocol tokens or headers.
- **Don't apply when:** handling human-language text that needs Unicode-aware folding.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-PRF-004: Test for the common case first and serve it from a short inline path, entering the general path only when that fails, and say so in a comment when the reason isn't obvious.

- **Rationale:** Most calls (small allocations, a single uncopied buffer, 32-bit numbers, a timer that
  barely moved, a variable already evaluated) skip the general machinery entirely.
- **Evidence:**
  - `src/core/ngx_palloc.c:124-131`, `:148-174`: small allocations are served inline from the current
    block.
  - `src/core/ngx_array.c:62-71`: grow in place when the array is the pool's last allocation.
  - `src/core/ngx_output_chain.c:48-72`: "the short path" when nothing is queued and the single
    incoming buffer needs no copy.
  - `src/core/ngx_string.c:502-523`: a 32-bit division path, with the reason stated.
  - `src/event/ngx_event_timer.h:58-73`: a timer whose new value is within `NGX_TIMER_LAZY_DELAY` of
    the old one is left alone, "to minimize the rbtree operations for fast connections".
  - `src/http/ngx_http_variables.c:633-635`: an indexed variable already evaluated for this request
    is returned at once.
- **Check:** In hot functions the cheap check comes first and returns early. Violation: the general
  loop always running when a trivial case could be handled before it.
- **Applies when:** profiling shows a dominant simple case.
- **Don't apply when:** the fast path duplicates enough logic to risk the two paths diverging.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-PRF-005: Compute derived values (hash, lowercase name) in the same pass that scans or parses the bytes and carry them with the item so later lookups do not rescan it, and size and align hash buckets and small hot tables to the cache line.

- **Rationale:** The bytes are already in cache during parsing, so the key is free by the time
  parsing ends, and a later lookup costs one probe that touches one cache line per bucket.
- **Evidence:**
  - `src/core/ngx_hash.h:114`: the incremental `ngx_hash(key, c)` macro;
    `src/core/ngx_hash.c:665-679` `ngx_hash_strlow` lowercases and hashes in one pass.
  - `src/core/ngx_hash.c:379`, `:403-409`: bucket sizes aligned to `ngx_cacheline_size` and the
    bucket block cache-aligned.
  - `src/core/ngx_crc32.c:16-23` (comment) and `:178-201`: the 16-entry CRC table is copied to a
    cache-aligned block.
  - `src/http/ngx_http_parse.c:924-929`, `:964-969`: the header-name hash and lowercase copy are
    built per byte while parsing.
  - `src/http/ngx_http_request.c:1511`, `:1527-1535`: the stored `h->hash` and the precomputed
    lowercase are reused for the header lookup; `:1955` the comment "check some widespread browsers
    while the header is in CPU cache".
  - `src/http/ngx_http_upstream.c:3129-3130`, `:3186-3193`: upstream reuses `h[i].hash` and
    `lowcase_key`.
  - `src/http/ngx_http_core_module.c:1651-1657`: the content type is lowercased and hashed in one
    loop and cached on `r->headers_out`; `:3555-3556`, `:3851-3852` hash bucket sizes aligned to the
    cache line; `src/http/ngx_http.c:441` the same for `headers_in_hash`.
- **Check:** Hash lookups pass a key computed during an earlier scan; hot lookup tables and buckets
  are cache-aligned. Violation: hashing or lowercasing again a name that the parser already walked.
- **Applies when:** the same bytes are parsed and then looked up.
- **Don't apply when:** the hash must be keyed or randomised against flooding attacks (nginx's hashes
  hold only configured keys), or the derived value is rarely needed.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-PRF-006: Resolve names to integer indices at configuration time and use only those indices at request time, and turn configuration into its fastest runtime form (flattened handler arrays, cache-friendly trees, hashes) before serving, dropping the build-time structures.

- **Rationale:** Configuration happens once; requests happen millions of times. A request never
  hashes or compares a module or variable name: it indexes an array.
- **Evidence:**
  - `src/core/ngx_module.c:31` and `:117`: each module gets its `index` and per-type `ctx_index` at
    startup; `src/core/ngx_conf_file.h:180` `ngx_get_conf(conf_ctx, module)` is
    `conf_ctx[module.index]`.
  - `src/event/ngx_event.c:1090-1092`: the `use` directive resolves an event method name to its
    `ctx_index` once; `src/event/ngx_event.h:462-463` `ngx_event_get_conf` indexes by `ctx_index`.
  - `src/http/ngx_http_config.h:58`: `ngx_http_get_module_loc_conf(r, module)` is
    `(r)->loc_conf[module.ctx_index]`.
  - `src/http/ngx_http_variables.c:561` `ngx_http_get_variable_index` returns an index at
    configuration time (`:614`); `:620-635` `ngx_http_get_indexed_variable` reads
    `r->variables[index]`; `:2834-2850` initialisation binds each indexed entry to its handler once.
  - `src/http/ngx_http_script.c:936`: compiled script code stores the index; `:986` the runtime looks
    up by it. `src/http/ngx_http_core_module.c:3288-3293` a location predicate stores `index + 1`;
    `:1516` looks it up by index.
  - `src/http/ngx_http.c:455-560`: the phases are flattened into one handler array with `next`
    jumps; `:1158-1161` the location tree is allocated "to keep cache locality for left leaf nodes".
  - `src/http/ngx_http_variables.c:2912-2919`: the variables hash is built, then
    `cmcf->variables_keys = NULL`.
- **Check:** Look for string lookups on the request path for names known at configuration time, or
  runtime code walking lists built for parsing; both are violations. Prefix variables, whose names are
  known only at request time, are nginx's one fallback.
- **Applies when:** a configuration language refers to named values or components used per request,
  and configuration is read-mostly.
- **Don't apply when:** names are only known at request time, or configuration changes often at
  runtime.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### NGINX-PRF-007: Keep system calls on I/O paths to a minimum: merge a buffer into the previous iovec entry when it starts where that entry ended, hold back small writes until enough output has gathered, and prefer the variant that does the job in one call, saying why in a comment where the choice is not obvious.

- **Rationale:** System calls dominate the cost of small I/O operations. Fewer iovec entries mean
  fewer calls and more data under `IOV_MAX`.
- **Evidence:**
  - `src/os/unix/ngx_files.c:368-369` `if (prev == cl->buf->pos) iov->iov_len += size;`;
    `src/os/unix/ngx_writev_chain.c:175-176`; `src/os/unix/ngx_readv_chain.c:99-100` (receive side,
    `prev == chain->buf->last`); `src/os/unix/ngx_udp_sendmsg_chain.c:183-184`.
  - `src/os/unix/ngx_files.c:302-308` and `:319-330`: "use pwrite() if there is the only buf" and
    "the only iovec buffer" instead of `pwritev()`; `:38-68` `pread` when available, and otherwise
    `lseek` only when the cached `sys_offset` differs.
  - `src/os/unix/ngx_socket.c:12-21`: the comment comparing one `ioctl(FIONBIO)` call with the
    `fcntl` get-and-set pair.
  - `src/event/ngx_event_accept.c:61-63`: `accept4(..., SOCK_NONBLOCK)` when available, so `:183-189`
    can skip the separate `ngx_nonblocking()` call (`src/os/unix/ngx_posix_init.c:88-89` sets
    `ngx_inherited_nonblocking` for accept4).
  - `src/http/ngx_http_write_filter_module.c:213-221`: output smaller than `postpone_output`, with no
    flush or last buffer, is held back rather than sent.
- **Check:** Iovec builders track the previous end pointer and extend the entry; writers batch small
  output; paired calls are replaced by a combined one where the target has it. Violations: one iovec
  entry per buffer regardless of contiguity, or `lseek`+`read` when `pread` is available.
- **Applies when:** hot I/O paths over buffer chains and non-blocking sockets.
- **Don't apply when:** the code is cold and clarity matters more, or buffers are never adjacent.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

## DOC: Comments and documentation

### NGINX-DOC-001: Start every source file with one empty line and then the copyright block (`/*`, ` * Copyright (C) <author>`, ` * Copyright (C) Nginx, Inc.`, ` */`), and every configure script with one empty line and the same lines as `#` comments.

- **Rationale:** Every file carries the same authorship and ownership record in the same place, so it
  is easy to recognise and to check.
- **Evidence:**
  - Search: all 182 in-scope files have an empty line 1 and `/*` on line 2; 181 have
    `Copyright (C)` on line 2-3, and 179 include ` * Copyright (C) Nginx, Inc.`. The one file with no
    copyright line is `src/core/ngx_md5.c`, which opens with an attribution comment for its public
    domain source; `src/core/ngx_crypt.c` and `src/core/ngx_murmurhash.c` carry only their original
    author.
  - Search: all 41 scripts under `auto/` (not counting `auto/lib/`) have `# Copyright` on line 2-3,
    for example `auto/os/linux:1-3`.
  - `src/core/nginx.c:1-5`, `src/os/unix/ngx_files.c:1-5`; `src/os/unix/ngx_dlopen.c:1-5` with a
    different first author.
- **Check:** Look at the first five lines of each file. A violation is a file with no copyright
  block, or a block that does not start on line 2.
- **Applies when:** a project records copyright per file.
- **Don't apply when:** the project keeps licensing only at the top level.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-DOC-002: Write comments only as `/* */`: a short phrase on its own line (or as a trailing label), or a block with `/*` and ` */` on their own lines and ` * ` on each line between, set off by blank lines; never use `//`, and write no per-function API doc comments.

- **Rationale:** One C89-safe comment form across the codebase, visually separated from the code it
  explains. The code and headers are the reference; there is no generated documentation layer, so a
  comment exists only for what the code cannot say (see NGINX-DOC-003 and NGINX-DOC-004).
- **Evidence:**
  - Search: no `//` comment in scope (the only `//` are inside URLs and strings). The only `/**`
    matches are the `/*********/` banner rules in `src/core/ngx_log.h` (for example `:82`), not doc
    comments.
  - Search (script over in-scope files, file headers excluded): 301 multi-line comments, none with
    text on the `/*` line, 300 in the ` * ` star form closed by ` */` on its own line; 295 follow a
    blank line or an opening brace, 250 are followed by a blank line.
  - Search: 856 one-line comments stand on their own line. Only 28 open with a capitalised word,
    mostly proper nouns such as "Solaris" or "Winsock"; the rest are lower-case phrases or start with
    an identifier or a `TODO`/`STUB` marker. Block comments are lower-case fragments in the older code
    and full sentences in newer code (`src/os/unix/ngx_errno.c:17-21`), so case is not enforced for
    blocks.
  - Search: 47 of about 1,200 function definitions in scope have a comment right before them, and
    those describe a non-obvious contract or algorithm (for example the return codes at
    `src/http/ngx_http_core_module.c:1437-1443`); none documents parameters one by one.
  - `src/core/ngx_cycle.c:330-333`, `src/core/ngx_palloc.c:63-66`, `src/event/ngx_event.c:445-448`,
    `src/http/ngx_http_request.c:240-244`: blocks in star form between blank lines;
    `src/http/ngx_http.c:138` `/* the main http context */`: a one-line phrase.
- **Check:** Grep for `//` comments and Doxygen markers (`/**`, `@param`); look for text on the `/*`
  line of a block, blocks without the star column, and blocks jammed against code. Each is a
  violation.
- **Applies when:** C code meant to be read as its own documentation, with one house comment style.
- **Don't apply when:** a public library ships generated API reference documentation, or the
  language's idiom is line comments.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-DOC-003: Use comments to say why the code has its shape: a platform workaround names the OS, kernel, libc or compiler (and version) and what it does wrong; an interoperability workaround names the client or server; a configure probe or fallback names the version that introduced the feature or the platform it serves; a non-obvious precondition or invariant is stated where the code depends on it.

- **Rationale:** Workarounds look arbitrary, and invariant-dependent code looks unsafe, without their
  cause. Naming the system and version lets a maintainer judge when the workaround can go, and keeps
  well-meant cleanups from breaking it.
- **Evidence:**
  - `src/core/ngx_cycle.c:213`: "on Linux gethostname() silently truncates name that does not fit".
  - `src/core/ngx_log.c:174-178`: FreeBSD softupdates on a full filesystem.
  - `src/core/ngx_connection.c:685-689`: an OpenVZ bug, with its tracker URL.
  - `src/core/nginx.c:274-276`: "ngx_crc32_table_init() requires ngx_cacheline_size set in
    ngx_os_init()"; `src/core/ngx_log.h:34-37`: "do not forget to update debug_levels[]".
  - `src/event/ngx_event_udp.c:120-123`: Linux `recvmsg()` returns zero `msg_namelen`;
    `src/event/ngx_event_connect.c:236-239`: Linux EAGAIN for a full unix-socket queue;
    `src/event/ngx_event_accept.c:436-442`: EPOLLEXCLUSIVE distribution;
    `src/event/modules/ngx_epoll_module.c:220-224`: why raw syscalls instead of libaio.
  - `src/os/unix/ngx_linux_sendfile_chain.c:29-44` sendfile limits by Linux version, `:211-219`
    Linux 4.3+ interruption; `src/os/unix/ngx_channel.c:43-51` gcc 4.4 strict-aliasing warning;
    `src/os/unix/ngx_files.h:138-142` glibc 2.3 and gcc 4.3; `src/os/unix/ngx_gcc_atomic_x86.h:70-77`
    icc 8.1 and 9.0 miscompilation.
  - `src/http/ngx_http_request.c:3648-3651`: "MSIE closes a keepalive connection with RST flag";
    `src/http/ngx_http_parse.c:992` and `:1823`: IIS quirks;
    `src/http/ngx_http_header_filter_module.c:392-398`: how each browser treats `Keep-Alive: timeout`.
  - `src/http/ngx_http_request.h:16` `/* must be 2^n */`, relied on by the mask at
    `src/http/ngx_http_parse.c:969`; `src/http/ngx_http_parse.c:1316-1320`: why `ch = *p++` past the
    URI end is safe.
  - `auto/os/linux:59` "EPOLLRDHUP appeared in Linux 2.6.17, glibc 2.8", `:75` EPOLLEXCLUSIVE,
    `:117` O_PATH; `auto/unix:721` pwritev(); `:801` "Linux before glibc 2.17, notably CentOS 6";
    `:892` and `:906` the platform each POSIX-semaphore fallback serves.
  - The same comments are rare elsewhere: a comment that restates the next line is not the habit.
- **Check:** Every platform- or peer-specific branch, every odd construct that exists for a compiler
  (an inline function instead of a macro, `memcpy` instead of assignment), every configure fallback
  and every mask or index relying on an assumed property has an adjacent comment giving the reason.
  Violations: an unexplained OS conditional, an unexplained peer-specific branch, or a comment that
  only restates the code.
- **Applies when:** portable systems code, or protocol code dealing with real-world peers.
- **Don't apply when:** none.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-DOC-004: Document a non-obvious encoding, table or usage protocol in a block comment at its definition: format specifiers, bit layouts, tag bits, return-value ranges, iteration recipes, the systems a flag applies to, and algorithm sources.

- **Rationale:** These are the places where the code alone does not say what the bits mean or how to
  drive the interface, and nginx has no separate API documentation to say it instead.
- **Evidence:**
  - `src/core/ngx_conf_file.h:16-20`: the bit layout of command flags (argument count, flags, type).
  - `src/core/ngx_string.c:90-119`: the `ngx_vslprintf` format list; `:1351-1357` the
    `ngx_utf8_decode` return ranges; `:1515-1518` and on: the per-bit character map of each escape
    table word.
  - `src/core/ngx_hash.c:90-99`: the meaning of the two low pointer bits.
  - `src/core/ngx_list.h:55-77`: how to iterate a list.
  - `src/core/ngx_rbtree.c:12-15`, `src/core/ngx_crc32.c:12-23`: algorithm sources.
  - `src/event/ngx_event.h:175-190` and on: each `NGX_USE_*_EVENT` flag lists the event methods it
    applies to.
  - `src/http/ngx_http_core_module.c:1437-1443`: the return codes of `ngx_http_core_find_location`.
- **Check:** Every magic table, packed field, tagged pointer or multi-valued return has an adjacent
  comment explaining it. Violation: an undocumented bitmap or tagged pointer.
- **Applies when:** code relies on packed encodings or calling conventions a reader cannot infer.
- **Don't apply when:** the code is self-describing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-DOC-005: Give every slot of a module record and of a multi-slot hook context (HTTP and event module contexts, event action tables) a trailing comment naming the slot, `NULL` slots included.

- **Rationale:** Positional initialisers of function-pointer tables are unreadable without labels.
  The comments make a missing or misplaced entry obvious and show which hooks a module leaves unused.
- **Evidence:**
  - Search: all 150 slot lines of the 15 in-scope `ngx_module_t` records carry a trailing comment;
    all 48 slot lines of the 6 `ngx_http_module_t` contexts do; 15 of 17 lines of the 2
    `ngx_event_module_t` contexts do (only the leading name pointer is unlabelled). The short
    three-slot `ngx_core_module_t` contexts (name, create, init) are not labelled (0 of 18 lines, for
    example `src/core/nginx.c:160-164`), so the habit covers the long tables only.
  - `src/core/nginx.c:168-179`: `/* module context */`, `/* init master */` and the rest.
  - `src/event/ngx_event.c:102-115`; `src/event/modules/ngx_epoll_module.c:184-199`
    (`/* add an event */` and the other actions), `:202-215`.
  - `src/http/ngx_http.c:107-118`; `src/http/ngx_http_core_module.c:814-824` (context), `:829-840`
    (record).
  - `src/http/ngx_http_header_filter_module.c:19-47`: a context with seven `NULL` slots, each
    labelled.
- **Check:** Every line of a module record, HTTP or event context, or action table initialiser has a
  trailing `/* slot name */`. Violation: a bare positional list of function pointers.
- **Applies when:** C89-style positional initialisation of hook tables.
- **Don't apply when:** designated initialisers (`.create_loc_conf = ...`) are available and used.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-DOC-006: After a chain of early returns or branches on a status, mark the remaining implied case with a comment naming it, such as `/* rc == NGX_AGAIN */`, before the code that handles it.

- **Rationale:** The fall-through code handles exactly one case, but no condition says which. The
  comment states what the reader would otherwise have to work out from the branches above.
- **Evidence:**
  - Search: about 30 such markers in scope, in the forms `/* rc == NGX_... */`, `/* NGX_... */` and
    `default: /* NGX_... */`.
  - `src/core/ngx_conf_file.c:296`: `/* rc == NGX_OK || rc == NGX_CONF_BLOCK_START */`.
  - `src/event/ngx_event_connect.c:267`, `:298`: `/* NGX_EINPROGRESS */`;
    `src/core/ngx_resolver.c:501`: `/* NGX_ERROR */` after the `NGX_OK` and `NGX_AGAIN` returns.
  - `src/http/ngx_http_core_module.c:1325`: `/* rc == NGX_DECLINED */`; `:944`, `:1183`.
  - `src/http/ngx_http_request.c:1577`, `:2234`; `src/http/ngx_http_request_body.c:215`, `:697`,
    `:761`: `/* rc == NGX_AGAIN */`.
  - `src/http/ngx_http_upstream.c:1650`: `/* rc == NGX_OK || rc == NGX_AGAIN || rc == NGX_DONE */`;
    `:2234`, `:2625`; `:939` `default: /* NGX_OK */`.
- **Check:** Where a function tests several return codes with early returns and then continues, a
  comment names the remaining case. Violation: a long tail of code after such tests with no statement
  of which case it serves.
- **Applies when:** functions dispatch on multi-valued status codes without an exhaustive `switch`.
- **Don't apply when:** an exhaustive `switch` or pattern match already makes the case explicit.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### NGINX-TST-001: Write debug tracing as `ngx_log_debugN(NGX_LOG_DEBUG_<SUBSYS>, log, err, fmt, ...)` with N equal to the number of format arguments, so it compiles to nothing without `NGX_DEBUG` and is filtered by a subsystem mask at run time; put any other debug-only code, struct member or prototype under `#if (NGX_DEBUG)`, where it adds visibility without changing behaviour; and have handlers and engines log each step they take.

- **Rationale:** There is no test suite in the tree, so the debug log is the code's own
  observability layer. It is fine-grained enough to follow one request through the phase engine,
  the script interpreter and the upstream code, and costs nothing in release builds because the
  macros expand to nothing. In debug builds the `log_level & mask` test runs before any argument
  is evaluated, so an operator can trace one subsystem (core, alloc, mutex, event, http) at a
  time. The argument count in the macro name lets the macros work on compilers without variadic
  macros. Keeping debug-only code to added visibility means a debug build behaves like the release
  build plus output, so problems reproduce in both.
- **Evidence:**
  - `src/core/ngx_log.h:26-32`: the subsystem bits `NGX_LOG_DEBUG_CORE` ... `NGX_LOG_DEBUG_STREAM`.
  - `src/core/ngx_log.h:94-96`: `ngx_log_debug` tests `(log)->log_level & level` before calling the logger.
  - `src/core/ngx_log.h:133-169` and `:171-212`: `ngx_log_debug0` ... `8` under `#if (NGX_DEBUG)`,
    in a variadic form and a fixed-arity fallback that does the mask test itself.
  - `src/core/ngx_log.h:216-229`: without `NGX_DEBUG` every `ngx_log_debugN` expands to nothing.
  - `auto/options:385` and `auto/configure:22-23`: `--with-debug` defines `NGX_DEBUG`.
  - Use across areas, each with its subsystem mask: `src/core/ngx_palloc.c:55-56` (ALLOC, area B),
    `src/os/unix/ngx_alloc.c:28` (ALLOC, B), `src/core/ngx_output_chain.c:723-725` (CORE, B),
    `src/event/ngx_event_timer.h:34-36` (EVENT, C), `src/os/unix/ngx_files.c:35-36` (CORE, D),
    `src/os/unix/ngx_recv.c:73-74` (EVENT, D), `src/os/unix/ngx_process_cycle.c:493-501`
    (`ngx_log_debug7` dumping process slot state, D), `src/core/nginx.c:782-789` (environment for a
    new binary logged inside an `#if (NGX_DEBUG)` block, A).
  - Engines log their steps (E): `src/http/ngx_http_core_module.c:925-926`, `:957-958`, `:1130-1131`,
    `:1315-1316` ("generic/rewrite/access/content phase: %ui"); `:1563-1565` ("test location");
    `:1005-1008` ("using configuration"); `src/http/ngx_http_script.c:925-926` ("http script copy"),
    `:1614-1615` ("http script if"), `:1907-1908` ("http script value").
  - Handlers log their entry and state (F): `src/http/ngx_http_request.c:392`, `:1120-1121`,
    `:1410-1411` ("http wait request handler", "http process request line", "... header line");
    `src/http/ngx_http_request.c:2744-2746` (`ngx_log_debug5` with finalize code, URI and count);
    `src/http/ngx_http_upstream.c:2175-2176`, `:2293-2294`, `:2472-2473` (upstream handler entries);
    `src/http/ngx_http_write_filter_module.c:74-81` and `src/http/ngx_http_request_body.c:1130-1137`
    (`ngx_log_debug7` buffer dumps).
  - Debug-only code under the guard (each a block that only logs or stores diagnostics):
    `src/event/ngx_event_pipe.c:376-379` (buffer-chain dumps, C); `src/http/ngx_http_script.c:1934-1946`
    and `src/http/ngx_http_variables.c:2752-2761` (braced block with its own locals to look up a
    variable name for the trace, E); `src/os/unix/ngx_udp_sendmsg_chain.c:411-414` and `:441-448`
    (a size total computed only for the trace, D); `src/event/ngx_event.h:411-413` and `:471-473`
    (the `debug_connection` member and the `ngx_debug_accepted_connection()` prototype exist only in
    debug builds, C); `src/core/ngx_log.c:17-21`, `:587-600` and `:710-715` (the in-memory
    `error_log memory:` writer, A); `src/core/ngx_conf_file.c:222-231` (`|| 1` keeps the configuration
    dump in memory in debug builds, A); `src/core/ngx_palloc.c:61-70` (large allocations logged before
    the pool is freed, B).
  - Search (in-scope tree: src/core, src/event/*.[ch] without openssl/quic, the epoll module,
    src/os/unix Linux/POSIX files, files directly in src/http): 482 `ngx_log_debugN(` call sites
    outside the macro definitions, and a parenthesis-aware script found every one has exactly N + 4
    arguments; every call's first argument is an `NGX_LOG_DEBUG_*` mask; no
    `ngx_log_error(NGX_LOG_DEBUG, ...)` call exists. 28 `#if (NGX_DEBUG)` blocks in 19 files, all of
    which log, store diagnostics, or (in `ngx_queue.h:73-79`, `ngx_event_timer.h:40-44`,
    `ngx_event_timer.c:84-88`) poison the links of a removed node; none changes a decision the
    release build makes.
- **Check:** debug-level messages go through the numbered macros with a matching N and a subsystem
  mask; work done only to feed a trace (lookups, totals, address formatting) sits in an
  `#if (NGX_DEBUG)` block, braced when it needs locals; handlers start with a debug line naming
  themselves and dispatch decisions log which branch was taken. Violations: `printf`/`fprintf`
  debugging, `ngx_log_error(NGX_LOG_DEBUG, ...)`, a mismatched N, trace-only computation outside
  the guard, or a debug block that alters control flow or results.
- **Applies when:** a performance-sensitive C program needs detailed tracing during development and
  on demand in the field, and ships release and debug builds of the same code.
- **Don't apply when:** the logging framework already gives zero-cost disabled levels and structured
  fields; or debug builds are meant to add aborting checks (a sanitiser build), which should be
  named as a separate mode.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TST-002: Report a detected internal bug by logging an alert and calling `ngx_debug_point()`, which by the `debug_points` setting ignores it, raises `SIGSTOP` or aborts, and treat sockets left open at graceful worker exit as such a bug.

- **Rationale:** the same binary runs quietly in production (the default ignores the hook and the
  caller recovers or returns an error) yet freezes under a debugger or dumps core in testing.
  Leaked connections at graceful exit are caught as bugs instead of passing silently.
- **Evidence:**
  - `src/os/unix/ngx_process.c:611-628`: `ngx_debug_point()` switches on `ccf->debug_points`:
    `raise(SIGSTOP)` or `ngx_abort()`, otherwise nothing (D).
  - `src/core/nginx.c:35-39`, `:86-91` and `:1193`: the `debug_points stop|abort` directive,
    default 0 (A); `src/core/ngx_cycle.h:21-22`: the two modes.
  - `src/os/unix/ngx_process_cycle.c:994-1015`: at graceful exit, every non-listening, non-channel,
    non-resolver connection still open is logged as "open socket #%d left" and sets `ngx_debug_quit`,
    which fires the debug point (D).
  - `src/os/unix/ngx_writev_chain.c:76`: a zero-size buf in a chain is logged with its fields, then
    the debug point, then `NGX_CHAIN_ERROR` (D).
  - `src/core/ngx_output_chain.c:118` (B), `src/core/ngx_slab.c:328-329` ("page is busy", A),
    `src/core/ngx_string.c:2122-2124` (oversized `ngx_memcpy`, B),
    `src/http/ngx_http_write_filter_module.c:97` (F): the same alert-then-debug-point pattern.
  - Search: 21 `ngx_debug_point()` calls in the in-scope tree (ngx_output_chain.c 6, write filter 5,
    ngx_writev_chain.c 3, ngx_udp_sendmsg_chain.c 3, ngx_linux_sendfile_chain.c 1, ngx_slab.c 1,
    ngx_string.c 1, ngx_process_cycle.c 1); no bare `abort()` at these checks.
- **Check:** each "this cannot happen" check logs at alert level and calls the one debug hook, then
  recovers or returns an error; shutdown checks for leaked resources. A violation is an ad hoc
  `abort()`, an `assert()`, or a detected inconsistency that is only logged with no hook.
- **Applies when:** a long-running server must keep running past an internal inconsistency in
  production but should stop at it under test.
- **Don't apply when:** a test framework with its own assertions covers the same ground, or failing
  fast is always the right answer.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-TST-003: Provide a configuration test mode (`-t`, `-T`) that runs the real initialisation path and differs from a normal start only in explicit `ngx_test_config` branches that avoid lasting side effects.

- **Rationale:** operators validate a configuration with the same code that will run it (parsing,
  every module's `init_conf`, shared memory, opening listening sockets), so "test passes" means the
  reload will pass.
- **Evidence:**
  - `src/core/nginx.c:861-868`: `-t` sets `ngx_test_config`, `-T` also sets `ngx_dump_config`.
  - `src/core/nginx.c:300-334`: the normal `ngx_init_cycle()` is called; in test mode the result is
    reported, the dump printed, and the process returns before starting workers.
  - `src/core/ngx_cycle.c:292-295`: "syntax is ok" after the real `ngx_conf_parse`.
  - `src/core/ngx_cycle.c:322-326` and `:1049`, `:1062-1068`: the pid file is created or opened but
    not truncated or written in test mode.
  - `src/core/ngx_cycle.c:636-638`: listening-socket options are not applied in test mode;
    `:933-936`: on failure in test mode the socket rollback is skipped.
  - `src/core/ngx_connection.c:522`, `:544-545`: no `SO_REUSEADDR` on UDP and no `SO_REUSEPORT` in
    test mode; `:631` and `:646`: `EADDRINUSE` tolerated; `:667-672`: a test unix socket is deleted.
  - `src/event/ngx_event.c:462`: listening sockets are not cloned for `reuseport` in test mode (C);
    `:501`: the event-method notice is suppressed.
  - Search: `ngx_test_config` is tested only in src/core (nginx.c, ngx_cycle.c, ngx_connection.c,
    ngx_conf_file.c via `ngx_dump_config`) and src/event/ngx_event.c; no HTTP or OS file tests it,
    so the HTTP modules run their normal configuration code.
- **Check:** the validation mode goes through the production initialisation functions and differs
  only in guarded branches that skip writes, socket options or process start. A violation is a
  separate validator that reimplements parsing, or a test run that leaves changed state (a written
  pid, a bound reuseport socket) behind.
- **Applies when:** services whose configuration is edited by operators and reloaded live.
- **Don't apply when:** configuration is compiled in or trivially simple.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-TST-004: Provide compile-time switches, passed only through `--with-cc-opt` and never offered as configure options, that expose the custom allocators and copy wrappers to external memory tools: `NGX_DEBUG_PALLOC` sends every pool allocation to the system allocator, `NGX_DEBUG_MALLOC` junk-fills freed slab memory, and `NGX_MEMCPY_LIMIT` alerts on oversized copies.

- **Rationale:** pool and slab sub-allocation hide overruns and use-after-free from Valgrind and
  AddressSanitizer. With the switch on, every pool object is its own heap block and freed slab
  memory reads as `0xA5`. Because none is a configure option, they never reach production by
  accident.
- **Evidence:**
  - `src/core/ngx_palloc.c:125-129` and `:138-142`: `#if !(NGX_DEBUG_PALLOC)` removes the small-pool
    fast path from `ngx_palloc` and `ngx_pnalloc`, so everything goes to `ngx_palloc_large` (B).
  - `src/core/ngx_slab.c:57-69`: `ngx_slab_junk` is `memset(p, 0xA5, size)` under `NGX_DEBUG_MALLOC`
    and empty otherwise; `:642` and `:655`: called on free (A).
  - `src/core/ngx_string.h:94-97` and `src/core/ngx_string.c:2117-2128`: with `NGX_MEMCPY_LIMIT` set,
    `ngx_memcpy`/`ngx_cpymem` go through a function that alerts and hits the debug point (B).
  - `auto/options:382`: `--with-cc-opt` is the route in.
  - Search: none of `NGX_DEBUG_PALLOC`, `NGX_DEBUG_MALLOC`, `NGX_MEMCPY_LIMIT` appears under `auto/`.
- **Check:** a custom allocator has a compile-time mode that hands each allocation to the system
  allocator or poisons freed memory, off by default and absent from the user-facing build options.
  A violation is an arena allocator with no way to disable sub-allocation.
- **Applies when:** a program uses arena, pool or slab allocators.
- **Don't apply when:** allocation already goes straight to the system allocator.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-TST-005: Scope debug output to selected clients by raising the debug mask on the per-connection log object, and keep that mask when later code swaps the connection's log destination.

- **Rationale:** full debug logging on a busy server is unreadable. Each connection carries its own
  `ngx_log_t`, so the `debug_connection` directive can give matching client addresses an
  all-subsystems debug mask while every other connection logs at its normal level.
- **Evidence:**
  - `src/core/ngx_log.h:41-42`: the `NGX_LOG_DEBUG_CONNECTION` and `NGX_LOG_DEBUG_ALL` bits (A).
  - `src/core/ngx_log.c:159-163`: the logger lets a connection-scoped debug level through even when
    the log's own level is lower (A).
  - `src/core/ngx_connection.h:209-217`: `ngx_set_connection_log` copies a new log destination but
    keeps `log_level` when `NGX_LOG_DEBUG_CONNECTION` is set (A).
  - `src/event/ngx_event.c:158-160` and `:1124-1220`: the `debug_connection` directive parses
    addresses and CIDRs, and warns that it is ignored in a non-debug build (C).
  - `src/event/ngx_event_accept.c:513-571`: on accept, a matching client's `c->log->log_level`
    becomes `NGX_LOG_DEBUG_CONNECTION|NGX_LOG_DEBUG_ALL`; also called for UDP at
    `src/event/ngx_event_udp.c:316` (C).
  - `src/http/ngx_http_request.c:554`, `:974`, `:2544` (F) and `src/http/ngx_http_core_module.c:1367`
    (E): the HTTP code switches a connection to the server's or location's `error_log` through
    `ngx_set_connection_log`, so the selected client stays traced.
- **Check:** verbosity is a property of the log object carried by each unit of work, a facility
  raises it for selected units, and code that changes the unit's log destination preserves the
  raised level. Debug output that can only be switched on globally is a violation.
- **Applies when:** a server handles many concurrent clients and needs to trace one of them in
  production.
- **Don't apply when:** the program handles one unit of work at a time.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-TST-006: Provide `--test-build-*` switches that compile platform-specific code on hosts without the platform, using stub declarations in the source file, and a stub module that checks the public headers compile as C++.

- **Rationale:** code for epoll, /dev/poll, event ports or Solaris `sendfilev` would otherwise be
  type-checked only on its own OS. The switch defines the feature macros, adds the module, and the
  file supplies stub constants, types and functions so it compiles anywhere, while run-time
  selection still avoids it. `--with-cpp_test_module` catches header constructs that third-party
  C++ modules could not include.
- **Evidence:**
  - `auto/options:31-34` and `:430-433`: the `--test-build-devpoll/eventport/epoll/solaris-sendfilev`
    options (G).
  - `auto/modules:43-51`: `--test-build-epoll` defines `NGX_HAVE_EPOLL`, `EPOLLRDHUP`,
    `EPOLLEXCLUSIVE`, `EVENTFD` and `NGX_TEST_BUILD_EPOLL`, and adds the epoll module (G).
  - `src/event/modules/ngx_epoll_module.c:13-95`: stub `EPOLL*` constants, structs and `epoll_ctl`/
    `epoll_wait` returning -1 under `NGX_TEST_BUILD_EPOLL` (C).
  - `src/event/ngx_event.h:325` and `:361-363`, `src/event/ngx_event.c:1263` and `:1272`: the real
    epoll event flags and the `epoll_create` probe are used only when not a test build (C).
  - `src/os/unix/ngx_posix_config.h:131`: the real `<sys/devpoll.h>` is included only when not a test
    build (D).
  - `auto/modules:1561-1570` and `src/misc/ngx_cpp_test_module.cpp:1-30`: the C++ header test module
    includes the core, event and http headers inside `extern "C"` (src/misc is cited, not counted).
- **Check:** each platform-only source file can be compiled on the main development platform through
  a test-build switch, and the switch never makes the code selectable at run time. Platform code that
  compiles only on its own OS is a violation.
- **Applies when:** a program carries several platform back ends but developers mostly build on one OS.
- **Don't apply when:** CI already builds on every target platform for every change.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### NGINX-TST-007: Provide a single-process mode (`master_process off`) that runs the same module `init_process`/`exit_process` hooks and event loop as a worker, without forking.

- **Rationale:** debuggers and Valgrind work best on one process, and the code under test is the
  worker's code path, not a special harness.
- **Evidence:**
  - `src/core/nginx.c:51-55` and `:399-403`: the `master_process` directive; with it off,
    `ngx_single_process_cycle()` runs instead of the master cycle (A).
  - `src/os/unix/ngx_process_cycle.c:300-354`: `ngx_single_process_cycle` calls every module's
    `init_process`, loops on `ngx_process_events_and_timers`, runs `exit_process` on quit and handles
    reconfigure and reopen itself (D).
  - `src/os/unix/ngx_process_cycle.c:309-316` and `:934-941`: the same `init_process` loop as the
    worker (D).
  - `src/os/unix/ngx_process.c:343`: signals in single mode are handled like the master's (D).
  - `src/core/ngx_thread_pool.c:589-593` and `:623-627`: thread pools start and stop in a worker or
    a single process alike (A).
  - `src/event/ngx_event.c:1095-1100`: changing the event method on reload is refused without a
    master process, since the single process cannot re-create it (C).
  - Related, one occurrence: `src/os/unix/ngx_process.c:303-310` under `NGX_VALGRIND`, a failed
    `sigaction` is logged and ignored instead of fatal.
- **Check:** multi-process software can run as one process with identical module hooks, and modules
  that act per worker also act in that mode. A debug mode that skips worker initialisation or runs a
  separate code path is a violation.
- **Applies when:** pre-forking servers.
- **Don't apply when:** single-process programs.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### NGINX-TST-008: Treat compiler warnings as errors in the default build, with only the unused-parameter warning switched off, and apply these flags only when the user has not supplied `CFLAGS`.

- **Rationale:** with no in-tree test suite, the compiler is the first line of checking, and
  `-Werror` stops warnings from accumulating. Unused-parameter warnings are disabled because
  handler callbacks share fixed signatures and many ignore some arguments. Yielding to user
  `CFLAGS` keeps packagers in control.
- **Evidence:**
  - `auto/cc/gcc:133` and `:135`: `-W -Wall -Wpointer-arith`.
  - `auto/cc/gcc:147-148`: "we have a lot of the unused function arguments", `-Wno-unused-parameter`
    (`-Wno-unused` at `:142-143` for gcc 2.x).
  - `auto/cc/gcc:160-161`: "stop on warning" `-Werror`; `:164` `-g`.
  - `auto/cc/clang:70-75` and `:82-83`: the same policy for clang, plus `-Wextra` and
    `-Wconditional-uninitialized`.
  - `auto/cc/icc:105-106`: `-Werror` for the Intel compiler.
  - `auto/cc/conf:39-41` and `:79-87`: compiler-specific flag files are sourced only when `CFLAGS`
    is empty.
  - Exception: on Darwin `-Wno-deprecated-declarations` is added for the system OpenSSL
    (`auto/cc/gcc:152-155`); outside this set's scope.
- **Check:** the default developer build fails on any warning, and each disabled warning carries a
  stated reason. A default build that tolerates warnings, or a blanket suppression without a reason,
  is a violation.
- **Applies when:** a project controls its default compile flags and supports a known set of compilers.
- **Don't apply when:** builds must succeed on unknown future compilers; keep `-Werror` for developer
  builds only, as nginx does by yielding to user `CFLAGS`.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### NGINX-TST-009: Record the configure arguments and the compiler in the binary, and print them with `nginx -V`.

- **Rationale:** anyone holding a binary can see exactly how it was built, which makes field bugs
  reproducible.
- **Evidence:**
  - `auto/options:443`: `NGX_CONFIGURE="$opt"` keeps the option string.
  - `auto/configure:18`: it is written into `ngx_auto_config.h` as `NGX_CONFIGURE`.
  - `auto/cc/name:63` and `:72`: `NGX_COMPILER` records the compiler name and version (gcc, clang).
  - `src/core/nginx.c:856-858`: `-V` sets `ngx_show_configure`.
  - `src/core/nginx.c:454-472`: under `ngx_show_configure`, prints "built by" `NGX_COMPILER` and "configure arguments:" (A).
- **Check:** the built artefact can report its build options and compiler. A binary that cannot
  report how it was configured is a violation.
- **Applies when:** a program is built from source on many differing systems.
- **Don't apply when:** builds are fully hermetic and reproducible from a lockfile; the record then
  lives there.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### NGINX-TST-010: Enforce commit-message form and whitespace with repository checks run on every pull request: a subject of at most 72 characters with a capitalised `Prefix:` and a lower-case first word after it, a blank line, body lines of at most 72 characters, trailers in a final block, and no whitespace errors.

- **Rationale:** a uniform history is searchable by area (the prefix) and reads cleanly in 80-column
  tools; checking it mechanically keeps the rule from depending on reviewers.
- **Evidence:**
  - `CONTRIBUTING.md:61-77`: the stated rules: single-line subject, blank line, 72-character limit,
    area prefixes such as "Core:", `Closes:` trailer at the end after a blank line.
  - `.github/scripts/commit-msg-check.pl:16-23`: the 72-character limit and its stated reason.
  - `.github/scripts/commit-msg-check.pl:39-51`: the prefix must be capitalised (one exemption,
    `gRPC:`); the first word after it lower case.
  - `.github/scripts/commit-msg-check.pl:53-57`: body separated from the subject by a blank line.
  - `.github/scripts/commit-msg-check.pl:59-73`: trailers separated from the body by a blank line.
  - `.github/scripts/commit-msg-check.pl:75-95`: body lines at most 72 characters, except indented
    output and URLs.
  - `.github/workflows/check-commit-message.yaml:21-36`: every commit in the pull request is run
    through the script.
  - `.github/workflows/check-whitespace.yaml:47`: `git log --check` over the pull request.
- **Check:** CI rejects commits whose messages break the format and changes with whitespace errors.
  A stated message format with no automatic check is a violation.
- **Applies when:** a project accepts outside contributions and relies on history for maintenance.
- **Don't apply when:** commits are squashed on merge and only the merge message is kept; check that
  instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### NGINX-TST-011: Keep the functional test suite in a separate repository and test the built server as a black box, not with in-tree unit tests.

- **Rationale:** nginx's behaviour is defined by its configuration language and protocol output, so
  tests run real configurations against the compiled binary. Keeping them outside the source tree
  keeps the release tarball free of test code and lets tests cover several versions.
- **Evidence:**
  - `CONTRIBUTING.md:87-93`: contributors are pointed to `nginx-tests`, cloned separately.
  - `.github/pull_request_template.md:14-15`: the testing checklist names manual testing and
    nginx-tests.
  - `.github/pull_request_template.md:24-25`: "I have added tests" / "All existing tests pass".
  - `misc/GNUmakefile:14-31`: the release tarball is built from `git archive` with no test step.
  - Search: no test directory or harness in the tree; the only file named `*test*` is
    `src/misc/ngx_cpp_test_module.cpp` (a compile check, NGINX-TST-006), and the only `main()` in
    src is in `src/core/nginx.c`.
- **Check:** describes nginx; an auditor adopting it checks that tests drive the shipped artefact
  through its public interface and live outside the product tree. Tests that link against internal
  functions, in a codebase adopting this rule, are a violation.
- **Applies when:** the product's contract is external behaviour (a server, a CLI) and internal APIs
  change freely.
- **Don't apply when:** the code is a library whose internal units have their own contracts; unit
  tests belong with it.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language
