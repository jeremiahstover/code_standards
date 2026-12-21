# Lua standards

| | |
|---|---|
| Codebase | Lua, the reference interpreter ([source](https://github.com/lua/lua)) |
| Version | 5.5.1+ (tag `v5.5.1` plus later commits) |
| Commit | `febad3d25596` (2026-12-16) |
| Extracted | 2026-12-19 |
| Areas | VM and execution: `lvm`, `ldo`, `lstate`, `lfunc`, `ltm`, `lopcodes`, `lopnames.h`, `ljumptab.h`, `ldebug` · Memory, GC and objects: `lgc`, `lmem`, `lobject`, `lstring`, `ltable`, `lzio`, `llimits.h`, `lctype` · Compiler and binary chunks: `llex`, `lparser`, `lcode`, `lundump`, `ldump` · Public C API: `lapi`, `lauxlib`, `lua.h`, `luaconf.h`, `lualib.h`, `lprefix.h`, `linit.c`, `lua.c`, `onelua.c`, `makefile` · Standard libraries: `lbaselib`, `lstrlib`, `ltablib`, `liolib`, `loslib`, `lmathlib`, `lutf8lib`, `lcorolib`, `ldblib`, `loadlib` · Testing and checks: `ltests`, `testes/` |
| Rules | 144 (core: 65, local: 79) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the Lua source root at the commit above, and each was opened in the source and confirmed while the
set was merged.

## Character of the codebase

Lua is a small interpreter meant to be embedded in other programs, and nearly every rule here
follows from that.

- **The host owns everything.** No mutable global state: every function that needs state takes it
  as its first argument. Memory, locking, panics, warnings and dozens of hooks are injected by the
  embedder or overridden at build time, and each has a harmless default.
- **Errors are long jumps, so code is shaped to be interrupted at any point.** New objects are
  made safe and reachable by the garbage collector before the next step that can fail. Resources
  held across a possible error can always be reclaimed by the unwinder. The error path itself is
  prepared in advance so that reporting a failure, out-of-memory included, never needs what just
  failed.
- **Limits are explicit.** Every size or depth that input can push has a named cap. Overflow is
  checked before the arithmetic, never after. Each cap can be changed at build time.
- **Portable ISO C first.** The code builds as C89, C99 and C++. Compiler extensions and OS calls
  sit behind macros that fall back to plain ISO C, and knowing departures from strict ISO C are
  commented.
- **Checks cost nothing in release builds.** Internal invariants (`lua_assert`) and API misuse
  checks (`api_check`) compile away. A separate test build, made by injecting one header, turns
  them on, shrinks every limit, forces rare paths, and makes allocations fail on purpose.
- **A terse, uniform house style.** Module-letter prefixes, the same short parameter names
  everywhere, `/* */` comments with a contract block above each non-trivial function, and section
  and preprocessor markers that make files easy to scan.

## Using this set in an audit

- **Core** rules hold across the whole codebase and reflect Lua's general convictions. **Local**
  rules belong to one area (the VM, compiler, libraries and so on). They are just as deliberate,
  but apply only where the target code has a matching part.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many rules exist
  because Lua is an embeddable C library that uses `longjmp` for errors. A target without those
  properties may need the idea behind a rule rather than its mechanics.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas apply to PHP or
  Python code, `C-family` to systems languages, and `C-specific` only to C.
- Exceptions Lua itself makes are recorded inside each rule, under Check or Evidence. A target is
  not held to a stricter standard than Lua keeps.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| LUA-MOD-001 | Open every .c file with the same prologue: a `$Id: <file> $` banner, `#define <file>_c`, a role macro (`LUA_CORE` for the core, `LUA_LIB` for the auxiliary and standard libraries), `#include "lprefix.h"` before any other include, then system headers, then `lua.h`, then the remaining Lua headers. | core |
| LUA-MOD-002 | Mark every symbol by its visibility through a macro defined once: `LUAI_FUNC` on every cross-module internal function, `LUAI_DDEC`/`LUAI_DDEF` on internal shared data, and `LUA_API`/`LUALIB_API`/`LUAMOD_API` on public functions by layer; headers hold only these prototypes, macros and types. | core |
| LUA-MOD-003 | Layer the code strictly: only the core (`lapi.c` and below) touches internals; the auxiliary library uses only the public core API; the standard libraries and the host program use only the core and auxiliary APIs. The one sanctioned shortcut is `llimits.h` for utility macros. | core |
| LUA-MOD-004 | Give each standard library exactly one exported symbol, `LUAMOD_API int luaopen_<name>(lua_State *L)`; make every other function `static`, and list the library's whole surface in one `static const luaL_Reg` array ending in `{NULL, NULL}`, with non-function fields as `{name, NULL}` entries under a `/* placeholders */` comment, filled in right after the table is created. | local |
| LUA-MOD-005 | Define a struct in the one .c file that uses its fields; when other modules only pass pointers to it, forward-declare it in the header with a `/* defined in <file>.c */` comment. | core |
| LUA-MOD-006 | Keep the whole implementation compilable as one translation unit: an amalgamation file `#include`s every .c file and redefines the internal-linkage macros to `static`. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| LUA-NAM-001 | Name every extern internal function `lua<Letter>_name`, with one capital letter per module, and declare it `LUAI_FUNC` in that module's header; a function without such a prefix must be `static`. | core |
| LUA-NAM-002 | Prefix every name in the public headers by layer: `lua_`/`LUA_` for the core API, `luaL_`/`LUAL_` for the auxiliary library, `luaopen_` for library openers; use `LUAI_`/`luai_` for internal names that must still appear in public or configuration headers, and a short `l_` for private helpers and configuration hooks. | core |
| LUA-NAM-003 | Name variants of one operation with fixed suffixes that state the contract: a trailing `_` marks the raw function or field behind a macro (call only the macro); `x` is the extended form with an extra parameter, `k` the continuation form, `l` the form with an explicit length; `N` accepts or returns NULL, `raw` skips the type check, and `2s`/`2n`/`2t` name the destination of a store (stack, new object, table). The plain name goes to the macro that fills in defaults. | core |
| LUA-NAM-004 | Use one verb vocabulary across the API: `push*` (C to stack), `to*` (stack to C; returns NULL/0 on a type mismatch instead of raising), `is*` (test), `get*`/`set*` (honour metamethods), `raw*` (bypass metamethods), and in the auxiliary library `check*` (raises on mismatch) and `opt*` (default when absent). | local |
| LUA-NAM-005 | Give each context type the same short parameter name everywhere, and pass it first: `L` for `lua_State`, `g` for `global_State`, `ls` for `LexState`, `fs` for `FuncState`, `S` for `LoadState`, `D` for `DumpState`, `B` for `luaL_Buffer`, `z` for `ZIO`. A second state of the same type gets a descriptive name (`L1`, `co`, `from`, `to`). | core |
| LUA-NAM-006 | In a standard library, name the C function behind each Lua-visible function `<libprefix>_<luaname>` (with `f_` for methods on a userdata type), name a static worker shared by several entry points with `aux`, and name each library-owned registry key as an `"_UPPER"` string defined once as a constant or macro. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| LUA-API-001 | Exchange every value across the C boundary through a per-call virtual stack addressed by integer indices (positive = from the frame bottom, negative = from the top, reserved pseudo-indices beyond the valid range), and never hand C a pointer to an internal value cell. | core |
| LUA-API-002 | Expose the runtime only as an opaque handle (an incomplete struct type) passed as the first argument of every API function; keep no implicit "current state". | core |
| LUA-API-003 | Make every function that pushes a looked-up value return that value's type code, so callers test the result without a second call. | local |
| LUA-API-004 | Write one general function for an operation, taking a small flag, enum or default-able argument for the policy (raise or report, yieldable or not, rounding mode, raw or metamethod); provide the common shapes as one-line macros or thin wrappers over it, each macro argument evaluated once. | core |
| LUA-API-005 | Treat a NULL pointer argument as "not supplied": write optional out-parameters only when non-NULL, and replace a missing optional input with a documented default. | core |
| LUA-API-006 | Give every callback type a `void *ud` context argument, store the function pointer and its `ud` together (set and read as a pair), and run all protected work as a `void f(lua_State *L, void *ud)` callback whose arguments travel in a small file-local struct. | core |
| LUA-API-007 | Register batches of named items through static, sentinel-terminated arrays of `{name, value}` pairs walked by one helper, and map a string option to a C constant through parallel `static const` arrays (names ending in NULL) indexed by `luaL_checkoption`. | core |
| LUA-API-008 | When a function's return value carries more than plain success or failure (a sentinel, a count, NULL meaning "already done", a status to propagate), state every possible return value in the comment above the function. | core |
| LUA-API-009 | Pass `lua_State *L` only to functions that may allocate, free or raise; give helpers that only read or rearrange memory the bare object (`Table *`, `global_State *g`) instead. | local |
| LUA-API-010 | Represent a value whose code has not yet been emitted as a tagged descriptor, and move it through stronger states with small named "discharge" functions, each stating the state it guarantees. | local |
| LUA-API-011 | Write each optimisation attempt as a function that returns 1 when it applied, and otherwise returns 0 with its inputs unchanged, so the caller simply falls back to the general path. | local |
| LUA-API-012 | Write the serialiser and the deserialiser as mirror images: one function per section with paired names (`dumpX`/`loadX`), called in the same order, and one shared header for the format constants and both entry points. | local |
| LUA-API-013 | In a library function, once the arguments are checked, fix the stack height with `lua_settop(L, n)` so the rest of the function uses fixed absolute indices and pushes results above them. | local |
| LUA-API-014 | Have a library mutator that has nothing else to report return its target object on success, so calls can be chained. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| LUA-ERR-001 | Raise every error through a function declared never-returning, one raiser per module that adds the context it alone knows (source name, line, argument position); callers never test a result after it, and write `return raise(...)` or a commented dummy `return`/`break` only where the compiler needs one. | core |
| LUA-ERR-002 | Implement errors and coroutine yields as one jump to the innermost recovery point on a per-thread linked chain; each protected run pushes a node on entry and, on every exit, pops it and restores the C-call depth; no other code sets a jump buffer. | core |
| LUA-ERR-003 | Report the outcome of every protected operation as a small status code from one set defined once in the public header, `0` meaning success; higher layers add codes after the last core one, and an internal narrow status type is converted at the boundary. | core |
| LUA-ERR-004 | Before a protected call, save every thread field the callee may leave inconsistent (current call frame, hook permission, error handler, stack level as an offset); on failure restore each one before doing anything else. | local |
| LUA-ERR-005 | Make the error path independent of the resource whose exhaustion it reports: a preallocated, pinned out-of-memory message raised without allocating, reserved stack slots for overflow handling, and a margin above the call-depth limit; exceeding the reserve is its own "error in error handling". | core |
| LUA-ERR-006 | Make every resource held across a possible raise reclaimable when the error unwinds: allocate it in the caller outside the protected function and free it unconditionally afterwards, or run the risky part under `luaD_rawrunprotected`/`luaD_pcall` and release before re-raising, or tie it to a collectable box with `__gc`/`__close`. | core |
| LUA-ERR-007 | Do every fallible allocation before changing the structure being updated, and write caller-visible fields (pointer, size) only once nothing more can fail; where a step must come first, undo it on failure. | core |
| LUA-ERR-008 | Provide both a non-raising allocation (returns NULL) and a raising one, and use the non-raising one wherever the caller can recover or must release something before failing. | local |
| LUA-ERR-009 | Phrase error messages as lowercase sentence fragments with no final period, Lua names in single quotes, runtime faults as "attempt to <verb> ...", naming the offending variable whenever debug information allows. | core |
| LUA-ERR-010 | When a closing token is missing, name both the expected token and the token that opened the construct, and give the opener's line if it differs from the current line. | local |
| LUA-ERR-011 | Before any operation that can raise, write the interpreter's cached program counter and stack top back to the frame, so error messages, hooks and handlers see a consistent state. | local |
| LUA-ERR-012 | In library functions, raise for caller misuse through `luaL_argcheck`/`luaL_argerror` and friends, naming the argument position; return expected failures as `luaL_pushfail` plus a message (plus a numeric code for OS errors), built by a shared helper. | local |
| LUA-ERR-013 | Set `errno = 0` just before the C library call whose failure will be reported, and copy `errno` to a local before any other call can change it. | local |
| LUA-ERR-014 | Have internal helpers that can fail return a sentinel (`NULL`, `-1`, an error code) and leave the error message on the Lua stack, so the Lua-facing caller decides whether to raise or return fail. | local |
| LUA-ERR-015 | When output goes to a sink that can fail, latch the first non-zero status, make every later write a no-op, and report the status once at the end. | local |
| LUA-ERR-016 | In a host program, create the state and run all real work inside one protected call of a C function, with a message handler that adds a traceback; leave the panic handler as a last resort installed by the auxiliary library. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| LUA-MEM-001 | Route every allocation, reallocation and free through one injectable `frealloc(ud, ptr, osize, nsize)` function, supplied when the state is created, replaceable later, and with its contract written down; keep the default `malloc`-based one out of the core. | core |
| LUA-MEM-002 | Pass the exact old size to every free and realloc, recomputing it from the object's own fields (no hidden size header); keep each size-reporting function in step with its free function, and assert that byte totals balance after each free and at teardown. | core |
| LUA-MEM-003 | Before any step that can fail or run the collector, set every field of a new object, and every new slot of a grown array of references, to a safe empty value without allocating; destructors and GC traversals accept those empty values. | core |
| LUA-MEM-004 | Make each new collectable object reachable by the collector (a stack slot, an anchor table, or pinned) before the next allocation; where anchoring is skipped, say in a comment why that is safe. | core |
| LUA-MEM-005 | Never hold a raw pointer into movable or collectable memory across a call that may reallocate or collect: convert it to an offset (`savestack`/`restorestack`), re-fetch it, or keep its owner anchored; where code relies on not allocating, say so in a comment. | core |
| LUA-MEM-006 | After storing a collectable reference into a heap object, call the matching write barrier (forward `luaC_barrier`/`luaC_objbarrier` for objects with few references, backward `luaC_barrierback` for containers), in the next statement; functions that store without a barrier say so to their callers, and deliberate omissions carry a comment. | core |
| LUA-MEM-007 | On allocation failure, run one emergency full collection and retry once, only if the state is fully built and the collector is not already running; in emergency mode skip anything that could change interpreter state (finalizers, shrinking the stack or string table). | local |
| LUA-MEM-008 | Store memory handed in from outside together with its deallocator, and free it through that deallocator on every path, including failure of the handover itself. | local |
| LUA-MEM-009 | Represent "empty" by a shared static const sentinel (marked by a flag where needed) instead of an allocation, and skip the sentinel when freeing. | local |
| LUA-MEM-010 | Build variable-length results in library code only in a `luaL_Buffer`: reserve the worst case with `luaL_prepbuffsize`, write with a bounded C call, then commit the actual length with `luaL_addsize`. | local |
| LUA-MEM-011 | Create a resource handle in a "closed" state before acquiring the resource, let the finalizer skip closed or half-open handles, clear the close marker before calling the release, and attach the same function to both `__gc` and `__close`. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| LUA-TYP-001 | Document, beside each union member or each kind enumerator, which tag, kind or state makes that member valid and what it holds. | core |
| LUA-TYP-002 | Start every collectable struct with the `CommonHeader` macro, so any object can be handled as a `GCObject *`, and convert between object types only through the tag-checking `gco2*` / `obj2gco` macros. | local |
| LUA-TYP-003 | Pack related flags and small counters into one integer word, document each field's bit position in one place with a named offset or mask, and access the fields only through get/set macros. | core |
| LUA-TYP-004 | Lay out structures that are repeated in large arrays to avoid padding: keep one-byte tags apart from 8-byte values, and share field lists through a macro so the packed variants stay layout-compatible. | local |
| LUA-TYP-005 | Allocate a variable-size object as a header plus trailing data in one block, sizing it with `offsetof` up to the last field that variant uses, through one named size macro or function. | local |
| LUA-TYP-006 | Remove entries from a chained hash table by tombstoning them (empty value, dead key), never by unlinking, so chains and in-progress traversals stay valid. | local |
| LUA-TYP-007 | Keep each list of pending forward jumps as a linked list threaded through the jump instructions' own offset fields, ended by a sentinel that is invalid both as an address and as a link. | local |
| LUA-TYP-008 | Choose the numeric types once in the config header from a short menu of named options, use them only through typedefs, and give each choice its matching format string, limits and vararg promotion type. | core |
| LUA-TYP-009 | Write type casts through `cast(t, e)` or a named `cast_<type>` / conversion macro (`cast_st2S`, `ct_diff2sz`, `l_castS2U`, …), and pass `char` to `<ctype.h>` only through `cast_uchar`. | core |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| LUA-MAC-001 | Write function-like macros that may appear inside other expressions (accessors, checks, barriers, stack adjustments) as single expressions built with the comma operator and `?:`, using `cast_void(0)` / `(void)0` for an empty arm. | core |
| LUA-MAC-002 | Write statement macros that need temporaries as a bare `{ ... }` block that copies each argument into a local exactly once; do not use `do { } while (0)`. | local |
| LUA-MAC-003 | Write the function name in parentheses in every public prototype, and in definitions that a header may shadow, so a header can redefine the name as a macro without breaking the declaration. | local |
| LUA-MAC-004 | Mark the arms of multi-line conditional-compilation blocks with brace comments: `/* { */` on `#if`, `/* }{ */` on `#elif`/`#else`, `/* } */` on `#endif`. | core |
| LUA-MAC-005 | Give each recurring short idiom in a file a file-local function-like macro with a lower-case-led name, defined near the top of that file rather than in a shared header. | core |
| LUA-MAC-006 | Give every variant of a platform shim macro the same parameter list and make each expand to an expression of the same kind: `((void)0)` for a no-op, and `(void)x` in a comma expression for an argument the caller computes only for this call. | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| LUA-PRT-001 | Make every tunable limit, feature switch and instrumentation hook overridable with `#if !defined(X)` / `#define X default` / `#endif`, defined next to its use, with hooks defaulting to a side-effect-free no-op. | core |
| LUA-PRT-002 | Keep ABI-affecting and platform configuration in one documented config header, tag every knob there with `@@`, and say which knobs must not be set externally. | local |
| LUA-PRT-003 | Put every non-ISO mechanism (compiler extension, OS call) behind a macro with an ISO C fallback as the final `#else`, the whole choice overridable with `#if !defined`, so call sites never change. | core |
| LUA-PRT-004 | Select platforms through a few umbrella macros that expand to feature macros, test only feature macros in the code, and reject incompatible combinations with `#error`. | local |
| LUA-PRT-005 | Make the ISO C fallback for an unsupported OS feature compile cleanly and fail at run time with a message naming the missing capability, never fail the build. | local |
| LUA-PRT-006 | Keep the code compilable as C89, as C99 and as C++, with C99 features only behind a switch, and build with warnings that enforce it. | core |
| LUA-PRT-007 | Keep removed or renamed C API names only as one-line macros over their replacements, grouped in labelled compatibility sections and switchable per group. | local |
| LUA-PRT-008 | Define the version once as numbers, derive every string and combined form from them, and have separately built code check at run time that the core has the same version and number sizes. | local |
| LUA-PRT-009 | Avoid undefined behaviour even where it would be faster or simpler, and where the code does depend on a fine point of the C standard, or knowingly departs from strict ISO C, say so in a comment at that spot, with a configuration macro for the opt-in where one is possible. | core |
| LUA-PRT-010 | Start a binary format with a signature, version and format bytes, a canary byte string that catches text-mode corruption, and the size plus a known sample value of each native numeric type; route all multi-byte I/O through one primitive. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| LUA-INV-001 | State internal invariants with `lua_assert` (compiled out unless `LUAI_ASSERT`), embed tag checks in accessor macros with `check_exp`, use `lua_longassert` / `assert_code` for long conditions and debug-only statements, and never call bare `assert` in normal code. | core |
| LUA-INV-002 | Check caller misuse of the C API with `api_check(L, cond, msg)` and named contract macros built on it, kept separate from internal assertions and switched on by its own macro, `LUA_USE_APICHECK`. | local |
| LUA-INV-003 | Assert the preconditions of a function with a non-obvious contract at its entry, as its first statements. | core |
| LUA-INV-004 | Give a switch over a closed internal enumeration a `default:` (or a case for an impossible value) that does `lua_assert(0)`, plus a harmless result when the function must return one. | core |
| LUA-INV-005 | Mark every enum whose order other code depends on with a warning naming a greppable `ORDER <NAME>` tag, put the same tag on every dependent table, mapping and range test, and assert the relation where it can be computed. | core |
| LUA-INV-006 | Run a liveness check on every store of a collectable value: the object must carry the value's own tag and must not be dead. | local |
| LUA-INV-007 | Re-establish and assert balanced resource counters at fixed boundaries (end of each statement, block entry and exit, end of compilation), not only track them step by step. | local |
| LUA-INV-008 | Provide a debug-only whole-heap consistency checker that walks every object list and asserts the collector's invariants, call it from the test driver between test files, and write it with plain `assert` on purpose, saying so in a comment. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| LUA-CTL-001 | Write the bytecode interpreter as one function whose dispatch goes only through the `vmdispatch`/`vmcase`/`vmbreak` macros, give each opcode its own braced block with its own locals, and confine macros that read the function's locals to a delimited section that says so. | local |
| LUA-CTL-002 | Use `goto` only to replace recursion or a retry loop (a backward jump to a label named for its purpose), to share a common tail between branches (`switch` cases, or the arms of an `if` chain in a loop body), or to leave a loop early; never use it for error cleanup, which the error unwinder handles. | core |
| LUA-CTL-003 | Split long-running background work into bounded steps that each return a cost in abstract work units, and have the driver loop until its budget is spent. | local |
| LUA-CTL-004 | Implement the grammar as recursive descent, with one static function per non-terminal named after it and dispatching on the current token with a `switch`; forward-declare only the mutually recursive entry points. | local |
| LUA-CTL-005 | Consume tokens only through a small fixed set of helpers (test-and-skip, require, require-and-skip, require-matching-opener, require-name), and take a second token only through an explicit lookahead function that asserts none is already pending. | local |
| LUA-CTL-006 | Mark every intentional fall-through, whether between `switch` cases or past an `if` that would otherwise return, with a `/* FALLTHROUGH */` or "go through" comment. | core |
| LUA-CTL-007 | Implement sibling functions that differ only by a flag, offset, key or mode as one-line wrappers around one worker that takes that difference as a parameter. | core |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| LUA-STA-001 | Keep no mutable global or static state; hang everything off the state passed as the first parameter (`lua_State *L`, reaching shared state through `G(L)`, or a context struct), keep library-level data in the registry or in upvalues, and allow only `const` tables at file or function scope. | core |
| LUA-STA-002 | Bracket every entry into the core with `lua_lock(L)`/`lua_unlock(L)` hooks that default to no-ops, release the lock around every call out to user code, and comment every place where the lock is taken in one function and released in another. | core |
| LUA-STA-003 | Let an asynchronous signal handler do nothing but set a flag-like value (a hook, or a `volatile` field of the signal-atomic type `l_signalT`); have the interpreter poll it and do the real work at a safe point. | local |
| LUA-STA-004 | Before calling user code from inside an internal operation, save the flags it could disturb, set guards that stop re-entry, and restore them afterwards. | local |
| LUA-STA-005 | Allocate nested-scope state (function, block, assignment target) as local structs on the C stack, linked to the enclosing scope by a `prev`/`previous` pointer, and push and pop them in paired open/close (enter/leave) functions. | local |
| LUA-STA-006 | Keep one growable array shared by all nested scopes, give each scope a base index into it, and truncate back to that index on exit, rather than allocating an array per scope. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| LUA-LIM-001 | Give every chain or recursion that user input can make arbitrarily long a named hard cap that raises a specific error, and state next to each limit constant what it must fit in. | core |
| LUA-LIM-002 | Give every growable structure and every produced count a named maximum that respects both the type that holds it and its byte size, derive it in a comment or at preprocessing time, and enforce it through the module's one growth or limit helper with a message naming what overflowed. | core |
| LUA-LIM-003 | Test for overflow before doing the arithmetic, writing the guard so it cannot overflow itself (compare against limit minus what is already used, or against a constant divided by the element size); never test a result that may already have wrapped. | core |
| LUA-LIM-004 | Do integer arithmetic that may wrap in unsigned types and cast back, and write two-sided range checks as one unsigned comparison (`(unsigned)n - 1u < count` for `1 <= n <= count`, `(unsigned)n + 1u <= 1u` for `n` in {-1, 0}). | core |
| LUA-LIM-005 | Guarantee each callee a fixed minimum of stack slots, require any code that pushes more (especially caller-controlled counts) to reserve them explicitly with a message naming the operation, and use the small internal slack beyond the limit only for pushes marked `/* assume EXTRA_STACK */`. | core |
| LUA-LIM-006 | Read untrusted binary input only through primitives that fail on truncation, decode every integer against the limit of its destination before shifting, and check tags and back-references against what has already been loaded. | local |
| LUA-LIM-007 | Defend hash structures against crafted input: seed the string hash per state, and randomise any probe sequence an attacker could predict. | local |
| LUA-LIM-008 | Check user-supplied format and mode strings against an explicit whitelist before passing them to a C library function (`strftime`, `printf`-family, `fopen`, `popen`), and reject anything else, quoting the offending specifier. | local |
| LUA-LIM-009 | Treat values from user-replaceable sources (callbacks, `package.*` fields, reader functions, comparison functions) as untrusted: check their type or consistency at the point of use and raise a message that names the broken contract. | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| LUA-PRF-001 | Split each hot operation into an inline fast path for the dominant case (a macro, or an early test at the top of the function) and an out-of-line function or "finish" step for the rest; name the slow part after the fast one (trailing `_`, `finish...`). | core |
| LUA-PRF-002 | Mark error, overflow and debug-hook branches with `l_unlikely` and the dominant branch with `l_likely`, through a configurable macro that falls back to the plain expression. | core |
| LUA-PRF-003 | In the interpreter loop, keep hot frame fields (pc, base, constants, trap flag) in local variables, write them back through named Protect macros only before calls that may raise or inspect them, and reload them only when a shared flag (`trap`) says something moved. | local |
| LUA-PRF-004 | Cache derived facts (absent metamethods, a length hint, a free-slot pointer) in spare bits or space of the owning structure, at no cost to objects that never use the cache, and invalidate the cache explicitly wherever the structure changes. | local |
| LUA-PRF-005 | Intern short strings and all identifiers so that equality is a pointer compare; leave long runtime strings uninterned with a lazily computed hash. | local |
| LUA-PRF-006 | Do peephole optimisation at emission time against the previous instruction, guarded by the position of the last jump target so that no merge crosses a basic-block boundary, and finish with one bounded linear pass over the code. | local |
| LUA-PRF-007 | Fold constants at compile time only when the result is guaranteed identical to what run time would produce: skip operations that could raise an error, and results that are NaN or zero. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| LUA-DOC-001 | Open every source and header file with the same banner, `$Id: <file> $`, one line saying what the file is, and "See Copyright Notice in lua.h", and keep the licence text in exactly one file. | core |
| LUA-DOC-002 | Write only `/* */` comments, and put a `/* ** ... */` block above each non-trivial function that states its contract (inputs, outputs and return values, stack layout before and after, hidden constraints), naming identifiers in 'single quotes' and other functions by name. | core |
| LUA-DOC-003 | Group related functions and macros into sections opened by a `{======` comment with a title and closed by a matching `}======` comment. | core |
| LUA-DOC-004 | Give a condition whose meaning is not obvious a trailing comment phrased as the question it asks (`/* no tag method? */`), and give the matching `else` the answer. | core |
| LUA-DOC-005 | Mark every statement that exists only to silence a compiler warning with a comment saying so (`/* to avoid warnings */`). | core |
| LUA-DOC-006 | State each data structure's central invariant in a block comment where the structure is defined, and give struct fields trailing comments saying what they hold, naming the array an index refers to. | core |
| LUA-DOC-007 | In the comment above non-obvious code, name the simpler approach that was rejected and say why. | local |
| LUA-DOC-008 | Open each grammar function in a hand-written parser with a comment giving the production it implements, in EBNF-like notation. | local |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| LUA-TST-001 | Build the test variant from the unchanged sources by injecting one user header through a hook in the public header (`-DLUA_USER_H='"ltests.h"'`), never by keeping test-only edits in the core. | core |
| LUA-TST-002 | In the test build, shrink buffers, caches and limits to tiny values "to give some bugs a chance", and make every such constant overridable with `#if !defined`. | core |
| LUA-TST-003 | In the test build, turn off optional optimisations and platform shortcuts so that the portable fallback paths are the ones tested. | local |
| LUA-TST-004 | Provide compile-time stress modes, as macros that are no-ops by default, that force the rare event at every opportunity: reallocate the stack at every stack check, run a full collection at every GC check, fail the first try of every allocation. | core |
| LUA-TST-005 | Plug a checking allocator in through the library's own allocator hook: guard bytes after each block, poison fill on allocation and free, a size check on every free, and an exit check that every block was freed. | local |
| LUA-TST-006 | Make the test allocator fail on demand in several modes (next allocation, after N allocations, above a byte limit, by a scripted per-allocation history), and test out-of-memory handling by raising the budget step by step from zero until the operation succeeds, requiring every failed attempt to end in a clean memory error. | local |
| LUA-TST-007 | Assert exact allocation counts for operations, including zero for operations that are meant not to allocate. | local |
| LUA-TST-008 | Test cleanup paths that must not fail (collection, finalizer dispatch, closing a state) with an allocation budget of zero, and assert that they skip optional work instead of failing. | local |
| LUA-TST-009 | Expose internals to test scripts through a debug-only library (`T`) registered automatically in the test build, and make every white-box test check for it, skip itself when it is absent and report the skip. | local |
| LUA-TST-010 | Drive the C API from test scripts through a small interpreted command language (`T.testC`) whose commands map one-to-one onto API calls. | local |
| LUA-TST-011 | Provide a test hook that steps an internal state machine to a named state, so tests can open narrow timing windows deterministically and then assert on internal state. | local |
| LUA-TST-012 | In test mode, send every unexpected condition (unprotected error, invalid control message, buffer overflow, unexpected warning) to one `badexit` function that prints and exits with failure. | local |
| LUA-TST-013 | Make expected diagnostics self-identifying: prefix expected warnings with `#` and expected error text with `@`, and switch the test warning handler between modes with in-band `@` control messages. | local |
| LUA-TST-014 | Test panic and unprotected-error paths in a fresh, throw-away state whose panic handler long-jumps back to the test, optionally running a script inside the handler first. | local |
| LUA-TST-015 | Check the compiler's output directly: have tests read a disassembly of a function and assert its opcode sequence and constant list, not only the program's result. | local |
| LUA-TST-016 | Write test files as plain self-checking scripts: `assert` for every check, a local `checkerr(msg, f, ...)` helper that asserts both failure and the error text, and `print 'OK'` at the end. | local |
| LUA-TST-017 | Run the whole suite from one driver that loads each file through the bytecode dump/undump path, checks the heap between files, asserts the sentinel some files return, and asserts that each file leaves the shared state as it found it. | local |
| LUA-TST-018 | Control slow or non-portable tests with skip flags whose unset default runs everything (`_soft`, `_port`, `_nomsg`), so a missing flag never skips a test. | local |
| LUA-TST-019 | Name the release a regression test comes from in a comment next to it (`-- bug in 5.4.6`). | local |
| LUA-TST-020 | Record the suite's run time and warn when it differs from the previous run by more than 5%. | local |
| LUA-TST-021 | In test builds, redefine the lock and unlock hooks as a counter that asserts strict pairing, so every API entry and exit is checked for balanced locking even in a single-threaded build. | core |

## MOD: Module structure

### LUA-MOD-001: Open every .c file with the same prologue: a `$Id: <file> $` banner, `#define <file>_c`, a role macro (`LUA_CORE` for the core, `LUA_LIB` for the auxiliary and standard libraries), `#include "lprefix.h"` before any other include, then system headers, then `lua.h`, then the remaining Lua headers.

- **Rationale:** `lprefix.h` sets feature-test macros (`_XOPEN_SOURCE`, large-file macros, `_CRT_SECURE_NO_WARNINGS`) that only work if they come before the first system header; including it first in every file makes the order impossible to get wrong. The `<file>_c` define lets shared headers tell which module includes them, and the role macro tells `luaconf.h` which side of the export boundary the file is on. A fixed opening makes every file look the same, and alphabetical internal includes make a missing or duplicated header easy to spot.
- **Evidence:**
  - `lprefix.h:3`: states the purpose, "Definitions for Lua code that must come before any other header file".
  - `lprefix.h:14-28`, `lprefix.h:36-42`: `_XOPEN_SOURCE 600`, `_LARGEFILE_SOURCE`/`_FILE_OFFSET_BITS`, and `_CRT_SECURE_NO_WARNINGS` on Windows.
  - `lvm.c:1-10` (VM): banner `$Id: lvm.c $` with one-line purpose; `#define lvm_c`, `#define LUA_CORE`, `#include "lprefix.h"`; `lvm.c:21-32` internal headers `lapi.h` … `lvm.h` in alphabetical order.
  - `ldo.c:7-34`: same layout, internal headers `lapi.h` … `lzio.h` alphabetical.
  - `llex.c:1-10`, `lparser.c:7-10`, `lcode.c:7-10` (compiler): same prologue.
  - `lapi.c:7-10` (C API): `lapi_c`, `LUA_CORE`, `lprefix.h`.
  - `lbaselib.c:7-10`, `lbaselib.c:18-22` (libraries): `lbaselib_c`, `LUA_LIB`, `lprefix.h`; then `lua.h`, `lauxlib.h`, `lualib.h`, `llimits.h`. Same in `liolib.c:7-25`, `lstrlib.c:7-27`, `ltablib.c:7-21`.
  - `loadlib.c:11-14`: same prologue, pushed down only by a header comment on the file's platform variants.
  - `lua.c:7-9`: the stand-alone interpreter defines `lua_c` and includes `lprefix.h` first, but defines no role macro, so it gets the import side of `LUA_API` as a client.
  - `onelua.c:51`, `onelua.c:70-71`: the amalgamation also includes `lprefix.h` first and defines both `LUA_CORE` and `LUA_LIB`.
  - All 34 `l*.c` files at this commit carry the `$Id` line, the `<file>_c` define and `lprefix.h` as first include (checked by script); every core file's internal includes are alphabetical. Library files use the fixed order `lauxlib.h`, `lualib.h`, `llimits.h` (`linit.c:19-21` swaps the first two).
  - `lvm.h:7-8`, `llex.h:7-8`: headers are guarded by `<name>_h`; every header except `ljumptab.h` (included once inside `lvm.c`) follows this.
- **Check:** Read the first ~35 lines of each source file. A violation is a system header before the prefix header, a missing `<file>_c` or role define, a feature-test macro defined in an individual .c file, core internal headers out of alphabetical order, or a file with no `$Id` banner. Headers should be guarded by `<name>_h`.
- **Applies when:** A C library is built from many files that share a configuration header, which has to be seen before any system header.
- **Don't apply when:** The build system injects the configuration header (`-include`) or a tool such as include-what-you-use enforces a different include grouping, or the program is a single file.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### LUA-MOD-002: Mark every symbol by its visibility through a macro defined once: `LUAI_FUNC` on every cross-module internal function, `LUAI_DDEC`/`LUAI_DDEF` on internal shared data, and `LUA_API`/`LUALIB_API`/`LUAMOD_API` on public functions by layer; headers hold only these prototypes, macros and types.

- **Rationale:** Internal functions get hidden visibility in shared builds (`LUAI_FUNC` expands to `visibility("internal")` on gcc/ELF/Mach-O), so the exported ABI is exactly the public set and internal calls are cheaper. The public macros let one edit point turn the same sources into a static library, a Windows DLL (dllexport when `LUA_CORE`/`LUA_LIB` is defined, dllimport otherwise) or a C++-linkable module. The declaration/definition pair for data lets one table be declared in a header, defined in one .c file, and both redefined for an amalgamated build.
- **Evidence:**
  - `llimits.h:320-345`: stated: "LUAI_FUNC is a mark for all extern functions that are not to be exported to outside modules", defined as `__attribute__((visibility("internal"))) extern` where supported; `LUAI_DDEC`/`LUAI_DDEF` defined alongside.
  - `luaconf.h:296-317`: `@@ LUA_API is a mark for all core API functions` (also `LUALIB_API`, `LUAMOD_API`); dllexport/dllimport chosen by `LUA_CORE || LUA_LIB` under `LUA_BUILD_AS_DLL`, else `extern`.
  - `luaconf.h:323-330`: `LUALIB_API` aliases `LUA_API`; `LUAMOD_API` is `extern "C"` under C++.
  - `lvm.h:115-134`, `ldo.h:70-95`, `lstate.h:438-447` (VM); `lmem.h:80-93`, `lgc.h:255-266`, `lstring.h:57-71`, `ltable.h:149-180` (memory/GC); `lcode.h:62-102`, `llex.h:83-90` (compiler): headers end in blocks of `LUAI_FUNC` prototypes. Every internal header's function prototypes carry the macro (grep finds no unmarked prototype outside the public headers and `ltests.h`).
  - `ltm.h:72` / `ltm.c:30`, `lopcodes.h:425` / `lopcodes.c:22`, `lctype.h:77` / `lctype.c:28`: `LUAI_DDEC` in the header, `LUAI_DDEF` on the one definition.
  - `lua.h:163`, `lauxlib.h:46`, `lualib.h:18`: declarations use `LUA_API`, `LUALIB_API`, `LUAMOD_API` by layer; `lapi.c:109`, `lauxlib.c:127`, `linit.c:46`: definitions repeat the macro.
  - Known slips: `lapi.c:1343` (`lua_setwarnf`), `lapi.c:1351` (`lua_warning`) and `lauxlib.c:1086` (`luaL_alloc`) are defined without the macro (their header prototypes carry it). `ltests.h:69-81` declares test-only functions with plain `extern`.
- **Check:** Grep internal headers for function prototypes without `LUAI_FUNC`, and .c files for non-static functions with no marked prototype in a header. Every public prototype and definition carries its layer's macro. A violation is a bare `extern`, an unmarked prototype, or a public function with no export marker.
- **Applies when:** The code ships as a library, especially a shared one or a DLL, and has an internal/public split.
- **Don't apply when:** The code is an application binary with no exported symbols, or the platform offers no visibility control and no DLL boundary.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-MOD-003: Layer the code strictly: only the core (`lapi.c` and below) touches internals; the auxiliary library uses only the public core API; the standard libraries and the host program use only the core and auxiliary APIs. The one sanctioned shortcut is `llimits.h` for utility macros.

- **Rationale:** The auxiliary library is deliberately an application of the core API, so it shows embedders how to use it, can be replaced or left out, and cannot reach past the stable interface. Libraries built the same way can be rebuilt or swapped without touching the core.
- **Evidence:**
  - `lauxlib.c:20-22`: stated: "This file uses only the official API of Lua. Any function declared here could be written as an application function."
  - `lauxlib.c:25-28`: auxlib includes only `lua.h`, `lauxlib.h` and `llimits.h`; compare `lapi.c:17-31`, which includes `lapi.h`, `ldebug.h`, `ldo.h`, `lstate.h`, `lobject.h` and the other internals.
  - `linit.c:17-21`, `lua.c:18-22`: the library-opening layer and the stand-alone host include only `lua.h`, `lauxlib.h`, `lualib.h`, `llimits.h`.
  - Every `l*lib.c` and `loadlib.c` includes only `lprefix.h`, `lua.h`, `lauxlib.h`, `lualib.h`, `llimits.h` (checked by grep), e.g. `lbaselib.c:18-22`, `liolib.c:21-25`.
  - `makefile:96-103`: separate object groups `CORE_O`, `AUX_O`, `LIB_O`, mirroring the layers.
  - `manual/manual.of:5466-5472`: auxlib functions "are built on top of the basic API, and so they provide nothing that cannot be done with that API".
  - Known exception: `lauxlib.c:28`, `linit.c:21`, `lua.c:22` and every library include the internal `llimits.h` for macros such as `l_unlikely`, `cast` and `UNUSED`. Treat it as a known shortcut, not as the model.
- **Check:** List each module's includes. Auxiliary, library and host modules must include only the public headers of the layers below (plus the one shared utility header). A violation is a helper or library module that includes an internal header (`lobject.h`, `lstate.h`, `lgc.h` …) to reach struct fields or private functions.
- **Applies when:** A library has a small privileged core and convenience, extension or host code around it.
- **Don't apply when:** The outer code really needs internals for performance or introspection (for example a debugger built into the core); then make that dependency explicit and documented rather than pretending the module is a client.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-MOD-004: Give each standard library exactly one exported symbol, `LUAMOD_API int luaopen_<name>(lua_State *L)`; make every other function `static`, and list the library's whole surface in one `static const luaL_Reg` array ending in `{NULL, NULL}`, with non-function fields as `{name, NULL}` entries under a `/* placeholders */` comment, filled in right after the table is created.

- **Rationale:** A single entry point with a predictable name lets both the static opener (`linit.c`) and the dynamic loader (`require`, which builds `"luaopen_" .. name`) find any library the same way. The registration array is the library's complete key set in one place; because `luaL_newlib` sizes the table from the array length, the placeholders also presize it for the fields set later.
- **Evidence:**
  - Every library file has exactly one non-static function, its `luaopen_` (checked by grep): `lbaselib.c:540`, `lcorolib.c:221`, `ldblib.c:520`, `liolib.c:857`, `lmathlib.c:752`, `loadlib.c:725`, `loslib.c:437`, `lstrlib.c:1887`, `ltablib.c:425`, `lutf8lib.c:288`.
  - `ltablib.c:412-428`: `tab_funcs[]` ending `{NULL, NULL}`; `luaopen_table` calls `luaL_newlib` and returns 1. Same shape in `lcorolib.c:207-223`, `loslib.c:418-439`, `ldblib.c:499-522`.
  - `loadlib.c:44`, `loadlib.c:564`, `loadlib.c:569`: `#define LUA_POF "luaopen_"`, used to build the entry-point name the loader looks up.
  - `lmathlib.c:738-745` placeholders `random`, `randomseed`, `pi`, `huge`, `maxinteger`, `mininteger`; set at `lmathlib.c:754-762`.
  - `lbaselib.c:533-535` placeholders `_G` (`LUA_GNAME`), `_VERSION`; set at `lbaselib.c:544-549`.
  - `lutf8lib.c:282-283` placeholder `charpattern`, set at `lutf8lib.c:290-291`; `loadlib.c:687-693` placeholders, set at `loadlib.c:729-742`; `liolib.c:814` `{"__index", NULL}, /* placeholder */`, set at `liolib.c:827`.
  - `lauxlib.c:1004-1006`: `luaL_setfuncs` treats a NULL `func` as a placeholder (stores `false`); `lauxlib.h:132-136`: `luaL_newlibtable` sizes from `sizeof(l)/sizeof((l)[0]) - 1`.
- **Check:** In each library, list the non-`static` functions: there should be exactly one, named `luaopen_<module>`, marked `LUAMOD_API`, returning the module table. Every field the open function sets after creating the table should also appear as a NULL entry in the array. Violations: extra exported helpers, functions registered one at a time with scattered `lua_setfield` calls, or fields the array never mentions.
- **Applies when:** Building plug-in modules for an embeddable runtime, or any module system that finds modules by naming convention.
- **Don't apply when:** The module is a C library that other C code links against directly, or the registration mechanism does not presize or rejects NULL entries.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language (one entry point per module plus a declarative export table); the placeholder detail is C-family

### LUA-MOD-005: Define a struct in the one .c file that uses its fields; when other modules only pass pointers to it, forward-declare it in the header with a `/* defined in <file>.c */` comment.

- **Rationale:** Private fields mean no other module can come to depend on the layout, and the header shows only what other modules actually use. `FuncState` sits in `lparser.h` because `lcode.c` reads its fields; `BlockCnt` and `lua_longjmp` do not, because only their home files touch their fields.
- **Evidence:**
  - `lparser.h:162` (compiler): `struct BlockCnt;  /* defined in lparser.c */`, defined privately at `lparser.c:49-57`; compare `lparser.h:166-186`, `FuncState` public because `lcode.c` uses it.
  - `lstate.h:122` (VM): `struct lua_longjmp;  /* defined in ldo.c */`, defined at `ldo.c:61`; `lstate.h:298` holds only a pointer to it.
  - Working-state structs private to their .c file across areas: `lparser.c:915-922` `ConsControl`, `lundump.c:34-42` `LoadState`, `ldump.c:26-35` `DumpState` (compiler); `ldo.c:1024` `CloseP`, `ldo.c:1089` `SParser` (VM); `lstring.c:303` `NewExt`, `lobject.c:515` `BuffFS` (memory/objects); `lapi.c:1065` `CallS` (C API); `lauxlib.c:773` `LoadF`, `lstrlib.c:360` `MatchState` (libraries).
- **Check:** For each struct defined in a header, grep for field accesses (`->field`, `.field`) outside its home .c file; if there are none, the definition belongs in the .c file. Pointers to an incomplete type in a header should carry a "defined in" comment.
- **Applies when:** Code is split into modules with internal headers and some structs are working state for one module only.
- **Don't apply when:** Callers must allocate the struct by value (on their own stack or embedded in another struct), which needs the full definition; the parser's `LexState` and `FuncState` are such cases.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-MOD-006: Keep the whole implementation compilable as one translation unit: an amalgamation file `#include`s every .c file and redefines the internal-linkage macros to `static`.

- **Rationale:** One file gives the simplest possible build (`gcc onelua.c -lm`), lets the compiler inline across modules, and gives internal functions internal linkage so the embedder sees no non-API symbols. The same sources still build file by file. This only works because file-local names never clash across modules.
- **Evidence:**
  - `onelua.c:1-16`: "Lua core, libraries, and interpreter in a single file", with command lines for C99, C89 and Linux.
  - `onelua.c:75-81`: under "do not export internal symbols", `#undef LUAI_FUNC` … `#define LUAI_FUNC static`, `LUAI_DDEC(def)` empty, `LUAI_DDEF static`.
  - `onelua.c:83-131`: includes every core file, then `lauxlib.c`, then the libraries and `linit.c`, grouped by layer; `MAKE_LIB`/`MAKE_LUAC`/`MAKE_LUA` choose the product (`onelua.c:18-25`).
  - `onelua.c:123-126`: the test library `ltests.c` is included only under `LUA_DEBUG`.
- **Check:** Including all sources into one unit must compile without clashes. A violation is two files that define the same `static` name or file-local macro, or a non-API function declared plain `extern` instead of through the internal-linkage macro.
- **Applies when:** A library meant to be embedded by vendoring its sources.
- **Don't apply when:** The codebase is so large that one unit is too slow to compile, or modules rely on file-scope names they cannot rename.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## NAM: Naming

### LUA-NAM-001: Name every extern internal function `lua<Letter>_name`, with one capital letter per module, and declare it `LUAI_FUNC` in that module's header; a function without such a prefix must be `static`.

- **Rationale:** From a call site you can tell which file owns a function and that it is internal rather than public (`lua_`, `luaL_`). Static helpers stay short because they are visible only in their own file.
- **Evidence:**
  - Every `LUAI_FUNC` function in the internal headers carries its module's letter (counted by script): `lvm.h` 17 `luaV_`, `ldo.h` 19 `luaD_`, `lstate.h` 10 `luaE_`, `lfunc.h` 12 `luaF_`, `ltm.h` 15 `luaT_`, `ldebug.h` 15 `luaG_`, `lopcodes.h:441` `luaP_isIT` (VM); `lmem.h` 7 `luaM_`, `lgc.h` 11 `luaC_`, `lstring.h` 13 `luaS_`, `ltable.h` 20 `luaH_`, `lobject.h` 13 `luaO_`, `lzio.h` 4 `luaZ_` (memory/objects); `llex.h` 7 `luaX_`, `lparser.h` 3 `luaY_`, `lcode.h` 36 `luaK_`, `lundump.h` 2 `luaU_` (compiler).
  - `lvm.h:115-134`, `lmem.h:80-93`, `lcode.h:62-102`: representative header blocks.
  - `lstate.c:347`, `ldo.c:950`: public functions keep the plain `lua_` prefix (`lua_newstate`, `lua_resume`).
  - `lvm.c:181` `forlimit`, `ldo.c:505` `tryfuncTM`, `lcode.c:155` `getjump`, `lparser.c:95` `testnext`: unprefixed helpers are static. No non-static unprefixed function exists in the core .c files (checked by grep).
  - Exception in the other direction: a few statics keep a module prefix: `lcode.c:461` `luaK_codek`, `lcode.c:1055` `luaK_exp2K`, `lcode.c:1205` `luaK_goiffalse`, `ltable.c:904` `luaH_newkey`, `lstring.c:53` `luaS_hash`. The rule is one-way: an extern needs the prefix; a prefix does not prove the function is extern.
- **Check:** List the external symbols of each object file. A violation is an internal extern symbol without its module's prefix, one carrying another module's letter, or one with no `LUAI_FUNC` prototype in its module header.
- **Applies when:** C code without namespaces, with many modules linked into one library.
- **Don't apply when:** The language has namespaces or modules that already qualify names.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### LUA-NAM-002: Prefix every name in the public headers by layer: `lua_`/`LUA_` for the core API, `luaL_`/`LUAL_` for the auxiliary library, `luaopen_` for library openers; use `LUAI_`/`luai_` for internal names that must still appear in public or configuration headers, and a short `l_` for private helpers and configuration hooks.

- **Rationale:** The prefix alone tells a reader which header declares a name, whether it is promised to users, and which layer may call it, all without namespaces.
- **Evidence:**
  - `lua.h:163-484`: every core function is `lua_*`; `lua.h:48-53`, `lua.h:62-74`: constants `LUA_OK` … `LUA_ERRERR`, `LUA_TNONE` … `LUA_NUMTYPES`.
  - `lauxlib.h:46-216`: every auxlib function is `luaL_*`; `lauxlib.h:44` `LUAL_NUMSIZES`, `luaconf.h:724` `LUAL_BUFFERSIZE`.
  - `lualib.h:18`: `luaopen_base` …; every opener in `lualib.h` is `luaopen_*`.
  - A grep of `lua.h`, `lauxlib.h`, `lualib.h` finds no `#define` or function name outside these prefixes except the header guards.
  - `luaconf.h:100` `LUAI_IS32INT`, `luaconf.h:657` `luai_likely`, `lua.h:512` `LUAI_TOSTRAUX`, `lua.c:717` `luai_openlibs`, `lauxlib.c:1174` `luai_makeseed`: internal but visible names.
  - `luaconf.h:570` `l_sprintf`, `luaconf.h:405` `l_floor`, `lauxlib.c:269` `l_inspectstat`, `lauxlib.c:478` `l_alloc`, `lua.c:117` `l_message`, `lua.c:383` `l_getenv`: private helpers and hooks.
  - `manual/manual.of:5466-5468`: auxlib functions and types "have a prefix luaL_".
- **Check:** Grep the public headers for identifiers that lack their layer's prefix, and grep for public-prefix names defined in the wrong layer (a `lua_` function in the auxiliary library). A violation is an unprefixed exported name, or an internal knob named like a public one.
- **Applies when:** Any C library, or any language without real namespaces.
- **Don't apply when:** The language has modules or namespaces; keep only the layering idea there.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-NAM-003: Name variants of one operation with fixed suffixes that state the contract: a trailing `_` marks the raw function or field behind a macro (call only the macro); `x` is the extended form with an extra parameter, `k` the continuation form, `l` the form with an explicit length; `N` accepts or returns NULL, `raw` skips the type check, and `2s`/`2n`/`2t` name the destination of a store (stack, new object, table). The plain name goes to the macro that fills in defaults.

- **Rationale:** Variants of one operation differ in a single precondition or extra parameter. Putting it in the name lets callers learn one base name and a small suffix grammar, and lets a reviewer spot the wrong variant without looking up the definition. The underscore says "not to be called directly": the macro adds the inline fast test, size computation or type check, and bypassing it loses that.
- **Evidence:**
  - `lmem.h:82-93` (memory): stated "not to be called directly" above `luaM_realloc_`, `luaM_free_`, `luaM_growaux_`, `luaM_malloc_` and the rest. A grep finds every `lua?_..._` function called only from its wrapping macro, apart from one in-module use (`lmem.c:193`).
  - `lgc.h:242-253`, `lgc.h:263-264` (GC): `luaC_barrier`/`luaC_objbarrier` macros wrap `luaC_barrier_`/`luaC_barrierback_`; `lgc.c:184-186`: `linkgclist` macro over `linkgclist_`.
  - `lvm.h:50-52` / `lvm.h:118` (VM): macro `tonumber` with slow path `luaV_tonumber_`; `ltm.h:65-68` / `ltm.h:77`: `gfasttm`/`fasttm` over `luaT_gettm_`.
  - `lobject.h:65`, `lobject.h:72`, `lobject.h:114`: fields `value_`/`tt_` reached through `val_` and `settt_`.
  - `lauxlib.h:46-48` (auxlib): function `luaL_checkversion_`, macro `luaL_checkversion` supplying the build's constants.
  - `lua.h:200-201` / `lua.h:393-394` (C API): `lua_tonumberx`, `lua_tointegerx`, with `lua_tonumber`/`lua_tointeger` macros passing NULL; `lauxlib.h:95-98`, `lauxlib.h:100` / `lauxlib.h:159`: `luaL_loadfilex`→`luaL_loadfile`, `luaL_loadbufferx`→`luaL_loadbuffer`.
  - `lua.h:293-299`, `lua.h:310-317`: `lua_callk`, `lua_pcallk`, `lua_yieldk` with plain macros passing `0, NULL`.
  - `lua.h:203` / `lua.h:418`, `lua.h:246`, `lauxlib.h:55` / `lauxlib.h:144`: `lua_tolstring`/`lua_tostring`, `lua_pushlstring`, `luaL_checklstring`/`luaL_checkstring`; internally `lstring.h:65` `luaS_newlstr`.
  - `lgc.c:71` `gcvalueN`, `lgc.c:88-92` `markobjectN` ("an object that can be NULL"), `lobject.h:806` `gckeyN`.
  - `lobject.h:349-350`, `lobject.h:381`, `lobject.h:470`: `fltvalueraw`, `ivalueraw`, `tsvalueraw`, `pvalueraw` read a bare `Value` without the tag check that `ivalue` (`lobject.h:347`, `check_exp`) does.
  - `lobject.h:128-137`, `lobject.h:391-394`: `setobjs2s`, `setobj2s`, `setobjt2t`, `setobj2n`, `setobj2t`, `setsvalue2s`, `setsvalue2n`; used as named, e.g. `ltable.c:883` `setobj2t` for a table store, `lobject.c:555` `setsvalue2s` for a stack store, and 16 `setobj2s`/`setobjs2s` uses in `lvm.c`.
- **Check:** Grep for calls to `name_(` outside the macro that wraps it; each is a violation unless it is inside the wrapper's own module. Where a function has short and long forms, the long form carries the suffix and the short form is a macro over it. A NULL-tolerant accessor ends in `N`; a union read without a tag assertion ends in `raw`; a store into a stack slot uses a `2s` form. Violations: an unrelated variant name (`lua_tonumber2`, `lua_tonumber_ex`), an unsuffixed accessor that silently accepts NULL, or two exported functions duplicating each other's logic.
- **Applies when:** An API or internal accessor family has several closely related entry points that differ by an optional parameter, a precondition, or a cheap inline part.
- **Don't apply when:** The language has default or named parameters, overloading, or inline functions and generics that remove the need for wrapper macros; or the family has only one variant.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-NAM-004: Use one verb vocabulary across the API: `push*` (C to stack), `to*` (stack to C; returns NULL/0 on a type mismatch instead of raising), `is*` (test), `get*`/`set*` (honour metamethods), `raw*` (bypass metamethods), and in the auxiliary library `check*` (raises on mismatch) and `opt*` (default when absent).

- **Rationale:** The verb tells the C caller the direction of data flow, whether user code can run (metamethods), and whether a type mismatch raises: the three things a caller of an interpreter must know.
- **Evidence:**
  - `lua.h:189`, `lua.h:241`, `lua.h:260`, `lua.h:277`: the API is sectioned by these verbs with stated directions: "access functions (stack -> C)", "push functions (C -> stack)", "get functions (Lua -> stack)", "set functions (stack -> Lua)".
  - `lua.h:192-208`: `lua_is*`, `lua_to*`; `lua.h:243-256`: `lua_push*`; `lua.h:262-268` and `lua.h:279-285`: `lua_gettable`/`lua_rawget`, `lua_settable`/`lua_rawset` and their `field`/`i`/`p` forms.
  - `lapi.c:709-720`: `lua_gettable` takes the fast path, then `luaV_finishget` (metamethods); `lapi.c:762-771`: `lua_rawget` goes straight to `luaH_get` and requires a table.
  - `lapi.c:457-463`, `lapi.c:481-484`: `lua_tocfunction`, `lua_tothread` return NULL on a wrong type; `lauxlib.c:408-412`, `lauxlib.c:426-432`: `luaL_checklstring`, `luaL_checknumber` raise through `tag_error`.
  - `lauxlib.h:55-64`: paired `luaL_check*`/`luaL_opt*`; `manual/manual.of:5490-5491`: functions called `luaL_check*` "always raise an error if the check is not satisfied".
  - Note: `to*` can still raise a memory error (`lua_tolstring` converts numbers, `lapi.c:427-428`); the promise is only that a type mismatch does not raise.
- **Check:** For each API function, confirm that its verb matches its behaviour. A violation is a `to*`/`get*` that raises on a type mismatch, a `raw*` that can call user hooks, or a `check*` that returns an error code.
- **Applies when:** APIs that marshal values across a language or ownership boundary.
- **Don't apply when:** Small APIs without separate fast/checked or raw/hooked forms.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-NAM-005: Give each context type the same short parameter name everywhere, and pass it first: `L` for `lua_State`, `g` for `global_State`, `ls` for `LexState`, `fs` for `FuncState`, `S` for `LoadState`, `D` for `DumpState`, `B` for `luaL_Buffer`, `z` for `ZIO`. A second state of the same type gets a descriptive name (`L1`, `co`, `from`, `to`).

- **Rationale:** Almost every function takes one of these contexts. A fixed name and position makes signatures read the same way across files and makes code that reaches into the wrong context easy to spot.
- **Evidence:**
  - `lua_State *L` is the name in 600+ parameter declarations across every area (counted by grep): `lvm.c`, `ldo.c` (VM), `lgc.c`, `lmem.c` (memory/GC), `lparser.c`, `llex.c` (compiler), `lapi.c`, `lua.h` (C API), `lauxlib.c` and every library. Other names appear only for a second state: `lstate.c:163` `stack_init (lua_State *L1, lua_State *L)`, `lstate.c:329` `from`, `lcorolib.c:33` `co`, `lua.h:185` `lua_xmove (… *from, … *to …)`.
  - `global_State *g` everywhere it is a parameter: `lgc.c:339` `reallymarkobject (global_State *g, …)`, `lstring.c:120` `luaS_clearcache`, `lmem.c:68` `firsttry`, `lstate.c:61` `luaE_setdebt`.
  - `llex.c:62` `save (LexState *ls, int c)`; `lparser.c:74` `errorlimit (FuncState *fs, …)`; `lcode.c:384` `luaK_code (FuncState *fs, …)`; `lundump.c:57` `loadBlock (LoadState *S, …)`; `ldump.c:52` `dumpBlock (DumpState *D, …)` (compiler). Grep finds no other name for `LexState`, `FuncState`, `LoadState` or `DumpState` parameters.
  - `lauxlib.c:617`, `lauxlib.c:622`: `luaL_Buffer *B` in the auxiliary library; `lzio.c:24` `luaZ_fill (ZIO *z)`.
  - Known drift: the standard libraries name the buffer `b` (`lstrlib.c:1124`, `ltablib.c:160`); `lundump.c` names its `ZIO*` field `Z`. Descriptor and prototype parameters are not uniform (`expdesc` is `e`, `v` or `var`; `Proto` is `f` or `p`), so they are outside this rule.
- **Check:** List the parameter names used for each context type. A violation is a second name for the same type in a single-context function (`lexer`, `state`, `p`), or the context passed anywhere other than first (functions whose own context is a different type, such as `luaZ_init (lua_State *L, ZIO *z, …)`, put `L` first).
- **Applies when:** One or two context structs travel through most functions in an area.
- **Don't apply when:** Functions take several peers of the same type, where descriptive names (`e1`, `e2`, `from`, `to`) matter more.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-NAM-006: In a standard library, name the C function behind each Lua-visible function `<libprefix>_<luaname>` (with `f_` for methods on a userdata type), name a static worker shared by several entry points with `aux`, and name each library-owned registry key as an `"_UPPER"` string defined once as a constant or macro.

- **Rationale:** A reader can go from a Lua call (`os.rename`) to its implementation (`os_rename`) without looking anything up, and in `liolib` the prefix separates module functions (`io_close`) from methods (`f_close`). The `aux` marker says "not callable from Lua, called by sibling entry points" and separates the real logic from thin wrappers. The registry is a namespace shared by all C code; the leading underscore plus capitals keeps library keys away from user keys, and a single definition stops a typo from creating a second, silent key.
- **Evidence:**
  - `lbaselib.c:25` `luaB_print`, `lmathlib.c:42` `math_sin`, `loslib.c:164` `os_rename`, `ldblib.c:423` `db_sethook`, `lstrlib.c:85` `str_sub`, `loadlib.c:405` `ll_loadlib`; `liolib.c:239` `f_close` against `liolib.c:245` `io_close`.
  - `lcorolib.c:33` `auxresume`, used by `lcorolib.c:60` and `lcorolib.c:76`; `ldblib.c:298` `auxupvalue`, used by `db_getupvalue`/`db_setupvalue` (`ldblib.c:310-318`); `lstrlib.c:782` `str_find_aux`, used by `str_find`/`str_match` (`lstrlib.c:828-835`); also `lutf8lib.c:231` `iter_aux` (`lutf8lib.c:253`, `lutf8lib.c:257`), `liolib.c:231` `aux_close`, `liolib.c:384` `aux_lines`, `loslib.c:348` `os_time_aux`, `lbaselib.c:325` `load_aux`.
  - `ldblib.c:28` `static const char *const HOOKKEY = "_HOOKKEY";`, used at `ldblib.c:366`, `ldblib.c:410`, `ldblib.c:459`; `loadlib.c:54` `CLIBS = "_CLIBS"`, used at `loadlib.c:324`, `loadlib.c:360`, `loadlib.c:726`; `liolib.c:149-152` `IO_PREFIX "_IO_"` with `IO_INPUT`/`IO_OUTPUT`, used at `liolib.c:247`, `liolib.c:411`, `liolib.c:861-862`; `lauxlib.h:31`, `lauxlib.h:35` `LUA_LOADED_TABLE "_LOADED"`, `LUA_PRELOAD_TABLE "_PRELOAD"`.
  - Known departures: `ltablib` (`tinsert`, `tconcat`) and `lutf8lib` (`utflen`, `codepoint`) do not use a `<lib>_` prefix, so the naming half is a strong habit, not an absolute.
- **Check:** Compare each registration array with the function names: entry `{"x", fn}` should have `fn` = prefix + `x` or a clear abbreviation. A helper called by two or more Lua-facing functions should carry `aux`. Every `LUA_REGISTRYINDEX` key should be a named constant in `_UPPER` form, not a literal repeated at each use.
- **Applies when:** A C implementation sits behind a scripting or RPC surface with its own names, and components share one global key/value store.
- **Don't apply when:** External names collide with C keywords or reserved identifiers (use a documented abbreviation); a helper has a meaningful name of its own (`checktab`, `getopenfile`); or the store already gives each component its own namespace.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## API: Interface design

### LUA-API-001: Exchange every value across the C boundary through a per-call virtual stack addressed by integer indices (positive = from the frame bottom, negative = from the top, reserved pseudo-indices beyond the valid range), and never hand C a pointer to an internal value cell.

- **Rationale:** The garbage collector can move or free objects at any time, so C must hold no raw pointers to managed values; the stack anchors everything C is using. Integer indices let one small set of functions work on locals, the registry and upvalues alike. Pseudo-indices sit far from any real index, with a gap, so overflow shows up instead of aliasing.
- **Evidence:**
  - `lua.h:38-44` (C API): `LUA_REGISTRYINDEX (-(INT_MAX/2 + 1000))` and `lua_upvalueindex`, "we keep some free empty space after that to help overflow detection".
  - `lua.h:106`: `lua_CFunction` takes only `lua_State*` and returns the number of results it left on the stack.
  - `ldo.c:624-642` (VM): `precallC` gives each C call its own frame with `LUA_MINSTACK` slots, calls `(*f)(L)`, and takes the `n` results from the top through `luaD_poscall`.
  - `lapi.c:54-86`: `index2value` decodes all four index kinds (positive, negative, registry, upvalue) in one place.
  - `lapi.c:167-171`: `lua_absindex`; `lauxlib.c:732`, `lauxlib.c:938`, `lauxlib.c:960`, `lauxlib.c:1028` (auxiliary library): helpers normalise a caller's relative index before pushing more values.
  - `lua.c:732-734` (host): even `main`'s argc/argv reach `pmain` as stack values (`lua_tointeger(L, 1)`, `lua_touserdata(L, 2)`).
- **Check:** Public functions that read or write managed values take an index, not a value pointer. Helpers that push before using a caller-supplied relative index first convert it to absolute. A violation is an exported function that returns a pointer to an internal value cell, or a helper that pushes and then uses a stale negative index.
- **Applies when:** Embedding a garbage-collected or relocating runtime in C, or any boundary where the callee owns object lifetimes.
- **Don't apply when:** The data is plain C memory owned by the caller (structs, buffers), where direct pointers are simpler and safe.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-API-002: Expose the runtime only as an opaque handle (an incomplete struct type) passed as the first argument of every API function; keep no implicit "current state".

- **Rationale:** Embedders cannot depend on the layout, so internals change freely between versions. Every call names the state it works on, so several independent interpreters coexist in one process.
- **Evidence:**
  - `lua.h:56` (C API): `typedef struct lua_State lua_State;`; the struct is defined only in the internal `lstate.h:285`.
  - `lua.h:163-484`: every function takes `lua_State *L` first, except `lua_newstate` (`lua.h:163`), which creates it, and `lua_xmove` (`lua.h:185`), whose first argument is the source state.
  - `lauxlib.h:46-216` (auxiliary library): the same; the buffer functions take `luaL_Buffer *B`, which itself stores `L` (`lauxlib.h:189`).
  - `lua.h:505-506`: where a struct must be public (`lua_Debug`), its trailing field is marked `/* private part */`.
  - `lapi.c:131`: `api_check(from, G(from) == G(to), "moving among independent states")`: states are independent and the API checks it.
- **Check:** Public headers never define the context struct, and every public function takes the context explicitly. A violation is a public definition of the main context struct, a function that finds its context through a global, or a "current state" setter.
- **Applies when:** Any library that keeps state.
- **Don't apply when:** The library is truly stateless.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-API-003: Make every function that pushes a looked-up value return that value's type code, so callers test the result without a second call.

- **Rationale:** A lookup is almost always followed by a type test; returning the type saves a call and makes "found or not" a single expression.
- **Evidence:**
  - `lua.h:262-273`: `lua_getglobal`, `lua_gettable`, `lua_getfield`, `lua_geti`, `lua_rawget*`, `lua_getiuservalue` all return `int`.
  - `lapi.c:684`, `lapi.c:719`, `lapi.c:751`: `auxgetstr`, `lua_gettable`, `lua_geti` return `novariant(tag)` of the pushed value.
  - `lauxlib.c:921-933`: `luaL_getmetafield` returns the field's type ("return metafield type").
  - `lauxlib.c:318`, `lauxlib.c:533`, `lua.c:253`, `lua.c:556`: callers branch directly on the returned type.
  - Exception: `lua_getmetatable` (`lapi.c:808-831`) returns 0/1, not a type.
- **Check:** For each getter that pushes or outputs a value, see whether it returns its type tag. A violation is a lookup returning `void` where callers always follow with a type query.
- **Applies when:** Dynamically typed values cross the API.
- **Don't apply when:** Results are statically typed.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-API-004: Write one general function for an operation, taking a small flag, enum or default-able argument for the policy (raise or report, yieldable or not, rounding mode, raw or metamethod); provide the common shapes as one-line macros or thin wrappers over it, each macro argument evaluated once.

- **Rationale:** The logic exists once and the binary interface stays small, while call sites stay readable. The single-evaluation promise means users need not know which names are macros.
- **Evidence:**
  - `ldo.c:305-310`, `ldo.c:337-341` (VM): `luaD_reallocstack(…, int raiseerror)` and `luaD_growstack(…, int raiseerror)` raise or return 0 according to the flag; `lstate.c:71-77`: `luaE_extendCI(L, int err)`: "raise the error" or "else only report it".
  - `ldo.c:733-769`: one `ccall(…, inc)` with wrappers `luaD_call` and `luaD_callnoyield`; `lfunc.c:102-104`, `lfunc.c:118-121`: flag `yy` chooses between them.
  - `lvm.h:42-47`: enum `F2Imod` (rounding mode) passed to the conversion functions; `lvm.h:75`: `luaV_rawequalobj` is `luaV_equalobj(NULL,…)`, and `lvm.c:587` states "L == NULL means raw equality".
  - `lcode.h:48`, `lcode.h:58`, `lcode.h:60` (compiler): `luaK_codeABC` = `luaK_codeABCk(…, 0)`, `luaK_setmultret` = `luaK_setreturns(…, LUA_MULTRET)`, `luaK_jumpto` = patch list of a new jump; `lundump.c:85` `loadVar`, `ldump.c:44` `dumpLiteral`, `ldump.c:77` `dumpVar`, `lparser.c:215-217` `new_localvarliteral`.
  - `lua.h:396`, `lua.h:398`, `lua.h:421-425` (C API): `lua_pop` → `lua_settop`, `lua_newtable` → `lua_createtable`, `lua_insert`/`lua_remove`/`lua_replace` → `lua_rotate`/`lua_copy`; `lua.h:295`, `lua.h:299`, `lua.h:317`: `lua_call`, `lua_pcall`, `lua_yield` over their `k` forms.
  - `lauxlib.h:144-159` (auxiliary library): `luaL_checkstring`, `luaL_dofile`, `luaL_loadbuffer` and others as macros; `lualib.h:62`: `luaL_openlibs(L)` is `luaL_openselectedlibs(L, ~0, 0)`.
  - `manual/manual.of:2556-2560`: "any facility in the API may be provided as a macro … all such macros use each of their arguments exactly once (except for the first argument, which is always a Lua state)".
- **Check:** Look for pairs of functions whose bodies are near copies differing in one branch, and for small functions whose whole body calls another with a constant argument (in this style those are macros). Each convenience macro expands to one call of the general form and uses every argument except the context once. A violation is a duplicated body, an undocumented boolean parameter, or a macro that evaluates an argument twice.
- **Applies when:** Variants share most of their logic and the policy is chosen by the caller, usually as a constant; C APIs with a stable ABI to protect.
- **Don't apply when:** The variants differ in most of their body, the flag would grow into a bundle of unrelated modes, the wrapper must be addressable as a function pointer, or the language has default arguments or zero-cost inline functions.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family (the single-implementation-with-policy idea carries to any language)

### LUA-API-005: Treat a NULL pointer argument as "not supplied": write optional out-parameters only when non-NULL, and replace a missing optional input with a documented default.

- **Rationale:** One function serves callers who need the extra output and callers who do not, without a second entry point; defaults for missing names keep error messages and chunk names meaningful. Internally the same device selects a policy (a NULL state means "raw").
- **Evidence:**
  - `lapi.c:395-396`, `lapi.c:405-406` (C API): `if (pisnum) *pisnum = isnum;`; `lapi.c:423`, `lapi.c:432-435`: `len` may be NULL in `lua_tolstring`.
  - `lapi.c:1128`: `if (!chunkname) chunkname = "?";`; `lapi.c:574-575`: `lua_pushstring(L, NULL)` pushes nil; `lapi.c:1329`: `if (ud) *ud = G(L)->ud;`.
  - `lauxlib.c:134`, `lauxlib.c:259`, `lauxlib.c:388`, `lauxlib.c:418` (auxiliary library): optional `msg`, `fname`, `msg`, `len`; `lua.c:118` (host): `if (pname) …` in `l_message`.
  - `lvm.c:587` (VM): "L == NULL means raw equality"; `lfunc.c:115`: `if (err != NULL)` adds the error object only when given.
- **Check:** For each pointer parameter documented as optional, confirm every dereference is guarded. A violation is an unconditional `*out = …` on an optional parameter, or a crash on a NULL name.
- **Applies when:** C APIs with optional results or optional descriptive inputs.
- **Don't apply when:** The language has optional or nullable types; use those instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-API-006: Give every callback type a `void *ud` context argument, store the function pointer and its `ud` together (set and read as a pair), and run all protected work as a `void f(lua_State *L, void *ud)` callback whose arguments travel in a small file-local struct.

- **Rationale:** Callbacks carry their own context without globals, which makes custom allocators, readers, writers and warning sinks reentrant and usable for several states at once. For protected execution, one primitive (`luaD_rawrunprotected`) serves every use, and arguments and results cross the setjmp boundary in caller-owned memory rather than in locals a longjmp could clobber.
- **Evidence:**
  - `lua.h:117-131` (C API): `lua_Reader (L, void *ud, …)`, `lua_Writer (…, void *ud)`, `lua_Alloc (void *ud, …)`, `lua_WarnFunction (void *ud, …)`; `lua.h:100`, `lua.h:111`: continuations get a `lua_KContext` for the same purpose.
  - `lua.h:378-379`, `lapi.c:1327-1340`: `lua_getallocf(L, &ud)` / `lua_setallocf(L, f, ud)` read and store both fields; `lapi.c:1343-1347`: `lua_setwarnf` stores `ud_warn` with `warnf`.
  - `lauxlib.c:1131`, `lauxlib.c:1225` (auxiliary library): passes `L` as the warning function's `ud`; `lauxlib.c:478-483`, `lauxlib.c:664`: `l_alloc` gets the main thread as its `ud`.
  - `ldo.h:67-68` (VM): `typedef void (*Pfunc) (lua_State *L, void *ud);` "type of protected functions"; `ldo.c:1024-1035`: `struct CloseP` unpacked by `closepaux`; `ldo.c:1089-1095`, `ldo.c:1111-1113`: `struct SParser` passed to `f_parser`; `ldo.c:901`: `resume` reads its argument count through `ud`.
  - `lapi.c:1065-1073`, `lapi.c:1099`: `struct CallS` and `f_call` for `lua_pcallk`.
  - `lstring.c:303-308`, `lstring.c:327` (memory/strings): `struct NewExt` run under `luaD_rawrunprotected`; `lobject.c:565`: `pushbuff`; `lgc.c:984` (GC): `dothecall` under `luaD_pcall`; `lstate.c:212-214`, `lstate.c:393`: `f_luaopen(L, ud)` with `UNUSED(ud)`.
  - The only direct `setjmp` outside `ldo.c`/`luaconf.h` is in the test library (`ltests.c:1470`).
- **Check:** Every function-pointer type in the public interface has an opaque context parameter, and every registration call takes one. Every setjmp/try site goes through the single protected-call routine. A violation is a callback type with no context argument, a direct `setjmp` outside the error module, or protected work that takes arguments through globals.
- **Applies when:** Any C API that accepts callbacks; any C code whose errors are non-local jumps with several subsystems needing protected execution.
- **Don't apply when:** The language has closures, or errors are ordinary return values.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-API-007: Register batches of named items through static, sentinel-terminated arrays of `{name, value}` pairs walked by one helper, and map a string option to a C constant through parallel `static const` arrays (names ending in NULL) indexed by `luaL_checkoption`.

- **Rationale:** A module's whole interface is visible as data in one place, registration code is shared, and ordering is explicit. For options, the user-facing names and C values stay side by side, an unknown option gets a uniform error naming the bad value, and a default is just an argument; there are no strcmp chains.
- **Evidence:**
  - `lauxlib.h:38-41` (auxiliary library): `luaL_Reg { const char *name; lua_CFunction func; }`; `lauxlib.c:1002-1015`: `luaL_setfuncs` loops until `l->name` is NULL; `lauxlib.c:521-525`: `boxmt[]` ends `{NULL, NULL}`.
  - `lauxlib.c:366-375`: `luaL_checkoption` walks a NULL-terminated `const char *const lst[]` and raises "invalid option '%s'".
  - `linit.c:28-40` (libraries): `stdlibs[]` ends with `{NULL, NULL}`; every library's `luaL_Reg` array does the same (see LUA-MOD-004).
  - `lbaselib.c:202-208`: `opts[]`/`optsnum[]` for `collectgarbage`, default `"collect"`; `loslib.c:394-399`: `cat[]`/`catnames[]` for `setlocale`; `liolib.c:728-731`: `mode[]`/`modenames[]` for `seek`; `liolib.c:748-751`: the same for `setvbuf`, no default.
  - `ltests.c:2217-2272` (tests): `tests_funcs[]` registration array ending `{NULL, NULL}`; `ltests.c:1056`: `states[luaL_checkoption(L, 1, "", statenames)]`.
  - Exception: combinable flag strings are parsed character by character instead (`debug.sethook` mask, `ldblib.c:382-389`).
- **Check:** Look for long runs of near-identical registration calls and for `strcmp` ladders over an argument; each is a violation. A table must end in a sentinel rather than rely on a separate count, and an option's value array must have the same order and count as its name array (minus the NULL).
- **Applies when:** Modules export many named functions, options or handlers, or a function takes an enumerated string option.
- **Don't apply when:** There are only a handful of items, registration needs per-item logic, or options combine as flags.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-API-008: When a function's return value carries more than plain success or failure (a sentinel, a count, NULL meaning "already done", a status to propagate), state every possible return value in the comment above the function.

- **Rationale:** These return conventions are not uniform (-1 for a Lua function, NULL for a C call already finished, true to skip a loop). The comment at the definition is the only place a caller can find which one applies.
- **Evidence:**
  - `ldo.c:645-650` (VM): `luaD_pretailcall` returns "the number of results, if it was a C function, or -1 for a Lua function"; `ldo.c:691-698`: `luaD_precall` "Returns the CallInfo … if it was a Lua function. Otherwise … returns NULL"; `ldo.c:1039-1042`: `luaD_closeprotected`: "Return the original status or, in case of errors, the new status".
  - `lvm.c:165-168`: `forlimit`: "Return true if the loop must not run; otherwise, '*p' gets the integer limit"; `lvm.c:269-271`: `floatforloop`, "returning true iff the loop must continue".
  - `lgc.c:530-532` (GC): `traverseephemeron` "Returns true iff any object was marked"; `lgc.c:724-725`: `propagatemark` "Return an estimate of the number of slots traversed"; `lgc.c:889-890`: `sweeplist` "Return where to continue the traversal or NULL if list is finished".
  - `lcode.c:1051-1054` (compiler): `luaK_exp2K` "Return true iff succeeded"; `lcode.c:1415-1417`: `constfolding` "return 1 iff successful"; `lcode.c:1083`: `exp2RK` "Returns 1 iff expression is K".
  - `lauxlib.c:43-45` (auxiliary library): `findfield` "Return 1 + string at top if it found a good name".
  - Exception: `callbinTM` (`ltm.c:138-147`) returns -1 for "tag method not found" with only an inline comment and no leading contract comment.
- **Check:** For every function that returns a sentinel or an overloaded value, read its leading comment. A violation is a return value whose meaning has to be worked out from the callers.
- **Applies when:** Internal functions use compact return encodings for speed or brevity.
- **Don't apply when:** The language offers result types or multiple returns that make the encoding explicit in the signature.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-API-009: Pass `lua_State *L` only to functions that may allocate, free or raise; give helpers that only read or rearrange memory the bare object (`Table *`, `global_State *g`) instead.

- **Rationale:** The parameter list then tells the caller whether a call can trigger a collection, change memory accounting, or longjmp out: the three things that break invariants held across a call.
- **Evidence:**
  - `ltable.h:149-160`: `luaH_get*` and `luaH_pset*` take no `L` (they cannot allocate or fail), against `ltable.h:162-174`: `luaH_setint`, `luaH_set`, `luaH_new`, `luaH_resize`, `luaH_free` take `L`.
  - `lgc.c:339`: `reallymarkobject` takes `global_State *g` (marking never allocates), against `lgc.c:836` `freeobj` and `lgc.c:892` `sweeplist`, which free and take `L`.
  - `lstring.h:60`: `luaS_clearcache` takes `g`, against `lstring.h:65` `luaS_newlstr`, which takes `L`.
  - Exception: `luaS_remove` (`lstring.h:62`, `lstring.c`) takes `L` only to reach `G(L)->strt`; it neither allocates nor raises.
- **Check:** For each function, see whether its body can reach the allocator or an error throw. If it can, `L` must be a parameter; if it cannot, prefer the bare object. A violation is a function that raises or allocates through a global or a stashed pointer without taking `L`.
- **Applies when:** Allocation can trigger side effects (GC, longjmp) that callers must plan for.
- **Don't apply when:** Every function may fail anyway, or errors are reported by return value only.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### LUA-API-010: Represent a value whose code has not yet been emitted as a tagged descriptor, and move it through stronger states with small named "discharge" functions, each stating the state it guarantees.

- **Rationale:** Delaying the moment a value is put in a register lets a one-pass compiler pick the cheapest encoding (a constant operand, an immediate, a local's existing register) at the point of use. Each `exp2*` function promises one thing, so callers ask for exactly the guarantee they need.
- **Evidence:**
  - `lparser.h:15-22`: stated: an `expdesc` "describes a potentially-delayed variable/expression".
  - `lcode.c:815-818`: `luaK_dischargevars`: "Ensure that expression 'e' is not a variable".
  - `lcode.c:877-882`: `discharge2reg`: "Ensure expression value is in register 'reg'".
  - `lcode.c:996-999`: `luaK_exp2nextreg`: "in next available register"; `lcode.c:1007-1011`: `luaK_exp2anyreg`: "in some (any) register"; `lcode.c:1039-1043`: `luaK_exp2val`: "either in a register or it is a constant"; `lcode.c:1079-1085`: `exp2RK`: "in a valid R/K index".
- **Check:** In an emitter, look for values forced into a register or temporary as soon as they are parsed. A violation is code that emits a load and then pattern-matches to undo it. Each conversion function should have a comment stating the state it guarantees.
- **Applies when:** Writing a single-pass compiler, a code generator or a query builder, where the best form of an operand depends on how it is used later.
- **Don't apply when:** There is a separate IR with its own optimiser; deferral then belongs in the IR.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-API-011: Write each optimisation attempt as a function that returns 1 when it applied, and otherwise returns 0 with its inputs unchanged, so the caller simply falls back to the general path.

- **Rationale:** A failed attempt never leaves a descriptor half-converted, and the caller reads as "try the fast form, else the general form", with no repair step.
- **Evidence:**
  - `lcode.c:1051-1076`: `luaK_exp2K`: "Return true iff succeeded"; changes `e` only on success, ending "else, expression doesn't fit; leave it unchanged".
  - `lcode.c:1415-1437`: `constfolding`: "return 1 iff successful"; every `return 0` comes before `e1` is written.
  - `lcode.c:1548-1557`: `finishbinexpneg` returns 0 before touching anything.
  - `lcode.c:1591-1594`: caller: `if (tonumeral(e2, NULL) && luaK_exp2K(fs, e2)) codebinK(…) else codebinNoK(…)`; `lcode.c:1795-1796`: `if (foldbinop(opr) && constfolding(…)) return;`.
- **Check:** For each "try" or "can" helper, check that every failure return comes before any change to its arguments. A violation is a helper that changes an argument and then reports failure.
- **Applies when:** An operation has fast special cases layered over a general path.
- **Don't apply when:** Checking whether the fast path applies costs as much as doing it; then split it into a predicate and an action.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-API-012: Write the serialiser and the deserialiser as mirror images: one function per section with paired names (`dumpX`/`loadX`), called in the same order, and one shared header for the format constants and both entry points.

- **Rationale:** Reading the two side by side shows any format difference at once; a field added to one side and not the other stands out in review.
- **Evidence:**
  - `ldump.c:254-266`: `dumpFunction` order: lines, params, flag, stack size, code, constants, upvalues, protos, source, debug; `lundump.c:323-338`: `loadFunction`, same order.
  - `ldump.c:273-282`: `dumpHeader` against `lundump.c:374-386`: `checkHeader`, field for field (signature, version, format, data, then `int`, `Instruction`, `lua_Integer`, `lua_Number`).
  - `ldump.c:95` `dumpVarint` against `lundump.c:97` `loadVarint`.
  - `lundump.h:17-37`: shared `LUAC_*` constants and both prototypes, commented "from lundump.c" and "from ldump.c".
- **Check:** Put the writer's and reader's top-level functions side by side. A violation is any field read or written out of order, or a section function with no counterpart.
- **Applies when:** A program both writes and reads its own binary or text format.
- **Don't apply when:** The format is defined externally and handled by a schema-driven or generated codec.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-API-013: In a library function, once the arguments are checked, fix the stack height with `lua_settop(L, n)` so the rest of the function uses fixed absolute indices and pushes results above them.

- **Rationale:** Lua functions take any number of arguments. Padding missing ones with nil, or dropping extras, removes "how many were passed" as a variable from the remaining logic and puts pushed values at known positions.
- **Evidence:**
  - `ltablib.c:403`: `lua_settop(L, 2);  /* make sure there are two arguments */` in `sort`.
  - `loslib.c:366`: `lua_settop(L, 1);  /* make sure table is at the top */` in `os_time`.
  - `lbaselib.c:270`: `lua_settop(L, 2);  /* create a 2nd argument if there isn't one */` in `next`.
  - `loadlib.c:652`: `lua_settop(L, 1);  /* LOADED table will be at index 2 */`.
  - `lbaselib.c:145`, `lbaselib.c:180`, `ldblib.c:73`: `setmetatable`, `rawset`, `debug.setmetatable` settle the top before operating on it.
  - `lstrlib.c:869`: `lua_settop(L, 2)` before building the `gmatch` closure (here the stated reason is to keep the strings alive in the closure).
- **Check:** A function that relies on absolute stack indices beyond its checked arguments, or on "the top is X", should first settle the top with `lua_settop`. A violation is index arithmetic that is correct only when the caller passed an exact number of arguments.
- **Applies when:** Writing functions against a stack-based or variadic calling convention.
- **Don't apply when:** The function forwards all its arguments unchanged (`luaB_assert`, `lua_yield`).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific (the idea of normalising variadic arguments first carries over)

### LUA-API-014: Have a library mutator that has nothing else to report return its target object on success, so calls can be chained.

- **Rationale:** Gives one consistent success value for operations with no natural result and allows `f:write(a):write(b)` style chaining.
- **Evidence:**
  - `liolib.c:722`: `lua_pushvalue(L, 1);  /* push file at the stack top (to be returned) */`; `liolib.c:711`: `return 1;  /* no errors; file handle already on stack top */`.
  - `ltablib.c:155`: `lua_pushvalue(L, tt);  /* return destination table */` in `table.move`.
  - `lbaselib.c:145-147`: `setmetatable` returns argument 1; `lbaselib.c:180-182`: `rawset` returns the table.
  - `ldblib.c:73-75`: `debug.setmetatable`, `return 1;  /* return 1st argument */`; `ldblib.c:91-98`: `debug.setuservalue` returns the userdata, or fail.
  - Boundary: mutators backed by an OS call that can fail return the `luaL_fileresult` convention (true, or fail + message) instead, e.g. `f_setvbuf` (`liolib.c:747-757`).
- **Check:** Setter-style functions with no natural result should return the object they changed, not nothing and not `true`. A violation is a sibling setter that returns nothing while others return their target.
- **Applies when:** Designing fluent or chainable APIs for mutating operations.
- **Don't apply when:** The operation has a meaningful result (the old value, a count) or reports OS failures through a status convention.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## ERR: Error handling

### LUA-ERR-001: Raise every error through a function declared never-returning, one raiser per module that adds the context it alone knows (source name, line, argument position); callers never test a result after it, and write `return raise(...)` or a commented dummy `return`/`break` only where the compiler needs one.

- **Rationale:** With a non-local exit the error path costs one call at the point of failure and no
  return-code plumbing in any caller: the recursive-descent parser, the VM and the libraries can all
  assume their callee succeeded. Message format and status code are fixed in one place per module,
  so every message gets the same `source:line:` prefix. Public raisers return `int` so a C function
  can write `return luaL_error(...)`, which tells the compiler and the reader that control ends there.
- **Evidence:**
  - `ldebug.h:42-57`: every `luaG_*error` and `luaG_runerror` is declared `l_noret`.
  - `ldo.h:70` and `ldo.h:94`: `luaD_errerr` and `luaD_throw` are `l_noret`.
  - `ldebug.c:857-864`: `luaG_runerror` adds source and current line via `luaG_addinfo` before raising.
  - `lvm.c:186-188`: after `luaG_forerror` the code carries on ("else 'flim' is a float...") with no check.
  - `lvm.c:322-323` and `ltm.c:205-206`: a raise followed by `return 0;  /* to avoid warnings */`.
  - `llex.c:116-121`: `lexerror` adds source and line with `luaG_addinfo`, then throws `LUA_ERRSYNTAX`; `llex.c:124-126` `luaX_syntaxerror` wraps it.
  - `lcode.c:43-50`: `luaK_semerror` drops the "near <token>" suffix, rewinds to `lastline`, delegates to `luaX_syntaxerror`.
  - `lundump.c:45-48`: the loader's single raiser, "%s: bad binary format (%s)", then throw.
  - `lparser.c:74-84`: `errorlimit` builds its message, then calls `luaX_syntaxerror`.
  - `llex.h:89`, `lcode.h:102`: the compiler raisers are declared `l_noret`.
  - `llex.c:308-309` (`break;  /* to avoid warnings */`) and `lparser.c:1168-1169` (`return;  /* to avoid warnings */`) after a raise.
  - `lua.h:367`, `lauxlib.h:53-54`, `lauxlib.h:76`: public raisers `lua_error`, `luaL_argerror`, `luaL_typeerror`, `luaL_error` return `int`.
  - `lapi.c:1270-1271`: "code unreachable" then `return 0;  /* to avoid warnings */`.
  - `lauxlib.c:238-246`: `luaL_error` prefixes `luaL_where(L, 1)` and ends in `return lua_error(L)`.
  - `lauxlib.c:184`, `lauxlib.c:192`, `lauxlib.c:374`, `ltablib.c:96`: `return luaL_error(...)` / `return luaL_argerror(...)` at call sites.
  - `manual/manual.of:5869-5870`: "it is an idiom to use it in C functions as `return luaL_error(args)`".
- **Check:** Grep for the raise functions and read the statement after each call. Violations: a
  raiser without the noreturn attribute (internal) or not returning `int` (public); a caller that tests
  a return value or runs cleanup after a raise; a parser or loader function that returns a status its
  caller must test; an error message assembled by hand without going through the module's raiser.
- **Applies when:** The code uses non-local error exits (longjmp or exceptions) and resources are
  anchored so unwinding leaks nothing (see LUA-ERR-006, LUA-MEM-004).
- **Don't apply when:** Errors are returned as values, resources on the C stack would leak if
  unwound, or the code must keep going to collect several errors.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-ERR-002: Implement errors and coroutine yields as one jump to the innermost recovery point on a per-thread linked chain; each protected run pushes a node on entry and, on every exit, pops it and restores the C-call depth; no other code sets a jump buffer.

- **Rationale:** A chained handler list gives nested protected regions with no global state, and one
  throw primitive keeps every raiser (VM, compiler, allocator) identical. Reusing the throw for
  `LUA_YIELD` makes a yield unwind the C stack the same way an error does. The jump mechanism itself
  is one configurable macro pair (C++ exceptions, `_longjmp`, or ISO `longjmp`).
- **Evidence:**
  - `ldo.c:61-65`: `struct lua_longjmp { previous; jmp_buf b; volatile TStatus status; }`, "chained list of long jump buffers".
  - `ldo.c:68-97`: `LUAI_THROW`/`LUAI_TRY` chosen in one place: C++ exceptions, POSIX `_longjmp`, ISO `longjmp`.
  - `ldo.c:140-150`: `luaD_rawrunprotected` chains `lj.previous = L->errorJmp`, then restores it and `nCcalls`.
  - `ldo.c:115-118`: `luaD_throw` sets the status and jumps to `L->errorJmp`.
  - `lstate.h:298`: `errorJmp  /* current error recover point */` is per thread.
  - `ldo.c:38`: `errorstatus(s)` is `(s) > LUA_YIELD`, telling real errors from yields.
  - `ldo.c:1013`, `ldebug.c:975`: `luaD_throw(L, LUA_YIELD)` for API and hook yields; `lstate.c:340` the same throw for a coroutine closing itself.
  - `llex.c:120`, `lundump.c:47`: the compiler and loader raise only through `luaD_throw`.
  - `lmem.h:17`, `lobject.c:543`: memory errors raise through `luaD_throw(L, LUA_ERRMEM)`.
  - A grep of the core for `setjmp`/`longjmp`/`LUAI_TRY` finds them only in `ldo.c` (`ltests.c` keeps a private jump buffer for its panic tests).
- **Check:** Every protected entry should save the previous handler and restore it on all exits. A
  violation is a global jump buffer, a `setjmp` outside the one throw/try module, a handler not
  restored, or a yield that unwinds by some other mechanism.
- **Applies when:** C code needs exception-like unwinding and may nest protected regions.
- **Don't apply when:** The code is C++ with RAII destructors that must run (longjmp skips them), or
  simple enough for return codes.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### LUA-ERR-003: Report the outcome of every protected operation as a small status code from one set defined once in the public header, `0` meaning success; higher layers add codes after the last core one, and an internal narrow status type is converted at the boundary.

- **Rationale:** One compact vocabulary covers load, call and resume, and embedders can switch on it.
  Extending past the last core value keeps library codes from colliding with core ones. Internally the
  status is a byte (`TStatus`), converted to `int` only where it leaves the API.
- **Evidence:**
  - `lua.h:47-53`: "thread status": `LUA_OK 0`, `LUA_YIELD`, `LUA_ERRRUN`, `LUA_ERRSYNTAX`, `LUA_ERRMEM`, `LUA_ERRERR`.
  - `lauxlib.h:26-27`: `LUA_ERRFILE (LUA_ERRERR+1)`, the auxiliary library's extra code.
  - `llimits.h:46-50`: internal `typedef lu_byte TStatus` and `APIstatus(st)` "The C API still uses 'int' for status/error codes".
  - `lapi.c:1118`, `lapi.c:1143`, `lapi.c:1166`: `return APIstatus(status)` at the boundary.
  - `ldo.c:1065-1081`: `luaD_pcall` returns a `TStatus`, tests `status != LUA_OK`.
  - `llex.c:120`, `lmem.h:17`: compiler and allocator throw `LUA_ERRSYNTAX` / `LUA_ERRMEM` from the same set.
  - `lua.c:127-136`, `lua.c:575-576`: the host compares against `LUA_OK` / `LUA_ERRSYNTAX`.
- **Check:** Status codes come from the one enumerated set, success is zero, extension codes are
  defined relative to the last base code. A violation is a function returning ad hoc negative numbers
  or a fresh code set, or a library code that reuses a core value.
- **Applies when:** C APIs whose operations can fail in a few distinct ways.
- **Don't apply when:** The language has exceptions or result types.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-ERR-004: Before a protected call, save every thread field the callee may leave inconsistent (current call frame, hook permission, error handler, stack level as an offset); on failure restore each one before doing anything else.

- **Rationale:** A longjmp leaves fields in whatever state they had at the throw. Restoring an explicit
  snapshot is the only way back to a consistent state.
- **Evidence:**
  - `ldo.c:1065-1081`: `luaD_pcall` saves `old_ci`, `old_allowhooks`, `old_errfunc`; on error restores them and resets the stack to `old_top`, saved as an offset.
  - `ldo.c:1043-1056`: `luaD_closeprotected` restores `L->ci` and `allowhook` after each failed retry.
  - `ldo.c:788-801`: `finishpcallk` restores `allowhook` and `errfunc` from the CallInfo after a yield-interrupted pcall.
  - `ldo.c:141` and `ldo.c:148`: `nCcalls` saved and restored around every protected run.
- **Check:** For each protected call, list the mutable fields the callee touches and confirm each is
  saved before and restored on the error path. A violation is a field restored only on success, or not
  at all.
- **Applies when:** Non-local exits are used with mutable per-context state.
- **Don't apply when:** The state is immutable or rebuilt from scratch after every failure.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### LUA-ERR-005: Make the error path independent of the resource whose exhaustion it reports: a preallocated, pinned out-of-memory message raised without allocating, reserved stack slots for overflow handling, and a margin above the call-depth limit; exceeding the reserve is its own "error in error handling".

- **Rationale:** Building a message needs memory and stack, which is exactly what may be missing. If
  the report itself failed, the original error would be lost or the handler would recurse.
- **Evidence:**
  - `lstring.h:15-19`: "Memory-allocation error message must be preallocated (it cannot be created after memory is exhausted)".
  - `lstring.c:140-142`: the message is created at init and pinned with `luaC_fix` ("should never be collected").
  - `lstate.h:365`: `memerrmsg  /* message for memory-allocation errors */`.
  - `lmem.h:17`: `luaM_error` throws `LUA_ERRMEM` with no message.
  - `ldo.c:103-104`: a memory error reuses `G(L)->memerrmsg`, "reuse preregistered msg.".
  - `lstring.c:203-204`: "cannot even create a message...", so `luaM_error`.
  - `lobject.h:842`: formatted push raises `LUA_ERRMEM` directly when the result is NULL.
  - `ldo.c:161-162`, `ldo.c:190-191`: `STACKERRSPACE 200` and `ERRORSTACKSIZE` reserved for error handling.
  - `ldo.c:362-366`: on overflow the stack grows into the reserve, then raises "stack overflow".
  - `ldo.c:194-200`: `luaD_errerr` for an overflow inside the message handler (`LUA_ERRERR`), pushing within `EXTRA_STACK`.
  - `lstate.c:129-141`: the C-call limit raises at exactly the limit, and `luaD_errerr` only beyond 110% of it.
  - `lapi.c:1265-1267`: `lua_error` recognises the preallocated `memerrmsg` and raises a memory error.
  - `lauxlib.c:504-506`: the auxiliary buffer pushes the literal "not enough memory" (interned, equal to `memerrmsg`) and calls `lua_error`.
  - `lauxlib.c:216-219`, `lauxlib.c:233-237`: `luaL_where`/`luaL_error` "do not need reserved stack space".
  - `lauxlib.c:1097-1104`: the panic function tests `lua_type` before `lua_tostring` "to avoid possible memory errors".
  - `lauxlib.c:379-384`: `luaL_checkstack` degrades to a plain "stack overflow" when there is no room for its message.
- **Check:** For each resource-exhaustion error, trace the reporting path and confirm it uses none of
  that resource, or only a reserved amount. A violation is an OOM handler that formats a string, or a
  stack-overflow report that pushes many values.
- **Applies when:** The program must survive and report resource exhaustion (embedded interpreters,
  servers).
- **Don't apply when:** The process simply aborts on exhaustion.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-006: Make every resource held across a possible raise reclaimable when the error unwinds: allocate it in the caller outside the protected function and free it unconditionally afterwards, or run the risky part under `luaD_rawrunprotected`/`luaD_pcall` and release before re-raising, or tie it to a collectable box with `__gc`/`__close`.

- **Rationale:** A longjmp skips any cleanup written after the failing call. The three shapes each put
  the release where it always runs: after the protection boundary, in the one place between catch and
  re-raise, or in the collector itself.
- **Evidence:**
  - `ldo.c:1155-1171`: `luaD_protectedparser` NULLs the parser arrays and inits the buffer, calls `luaD_pcall`, then frees the buffer and all three arrays whatever the status.
  - `ldo.c:1089-1095`: those buffers live in the caller-owned `struct SParser`.
  - `lstate.c:393-397`: if `f_luaopen` fails under `luaD_rawrunprotected`, `close_state` frees the partial state.
  - `lstring.c:327-330`: external-string wrapper built protected; on failure the block is freed through its own allocator, then the memory error re-raised.
  - `lobject.c:534-538` ("may raise errors... so it must run protected") and `lobject.c:565-572`: the dynamic format buffer is freed after the protected push either way.
  - `lgc.c:978-991`: a finalizer runs under `luaD_pcall`; the saved `allowhook` and `gcstp` are restored and an error becomes a warning.
  - `lauxlib.c:486-548`: `UBox` with `boxgc` registered as both `__gc` and `__close`.
  - `lauxlib.c:600-606`: on first spill the buffer creates the box and marks it to-be-closed with `lua_toclose`.
  - `lauxlib.c:650-668`: `luaL_pushresult` clears the box ("Lua will take control of the buffer"), hands the block to `lua_pushexternalstring`, and closes the box.
- **Check:** Find memory or state not owned by the collector (a malloc'd buffer, a borrowed external
  block, a saved flag) held across a call that can raise. It must follow one of the three shapes. A
  violation is cleanup that runs only when the protected function completes normally, or a raw block
  in a C local across raising calls.
- **Applies when:** Errors propagate by longjmp or exceptions and not every resource is owned by a
  managed heap.
- **Don't apply when:** The language has RAII, `finally` or `defer` covering the resource.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-ERR-007: Do every fallible allocation before changing the structure being updated, and write caller-visible fields (pointer, size) only once nothing more can fail; where a step must come first, undo it on failure.

- **Rationale:** An error raised in the middle would otherwise leave a table, vector or stack
  half-resized and inconsistent while still reachable, and the collector or a later handler would trip
  over it.
- **Evidence:**
  - `ltable.c:684-698`: resize comment: "first allocates both parts, before changing anything in the table".
  - `ltable.c:720`: "both new parts allocated; no errors after this point".
  - `lmem.c:114-116`: `*psize = size;  /* update only when everything else is OK */` after the realloc.
  - `lstring.c:99-106`: shrinking the string table undoes its rehash if the reallocation fails.
  - `ldo.c:319-330`: `luaD_reallocstack` restores the pointers and leaves `L->stack` untouched on failure; `stack` and `stack_last` are set only after success.
  - `lauxlib.c:503-509`: `resizebox` sets `box->box` and `box->bsize` only after the allocation check.
- **Check:** In each function that grows or restructures an object, find the last call that can fail.
  No write to the object's fields may precede it unless explicit undo code follows the failure. A
  violation is a size field updated before the reallocation that backs it.
- **Applies when:** Failures unwind non-locally and the object stays reachable after the error.
- **Don't apply when:** The object is private and simply dropped on failure.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-008: Provide both a non-raising allocation (returns NULL) and a raising one, and use the non-raising one wherever the caller can recover or must release something before failing.

- **Rationale:** Raising unwinds straight past the caller. Where failure is survivable (a table that
  can keep its old size) or a half-built resource must be freed first, the caller needs NULL back.
- **Evidence:**
  - `lmem.c:175-188`: `luaM_realloc_` returns NULL on failure; `lmem.c:191-197` `luaM_saferealloc_` raises.
  - `lstring.c:90-106`: "If allocation fails, keep the current size" for the string table.
  - `lobject.c:590-598`: the format buffer sets `err = 1` instead of raising.
  - `ltable.c:606-618` and `ltable.c:715-718`: `allochash` returns 0 so the new array part can be freed before raising.
  - `ldo.c:305-327`: `luaD_reallocstack` takes `raiseerror` and returns 0 instead of raising when asked.
- **Check:** At each allocation, ask whether failure leaves something to undo or is survivable; if so a
  raising allocator there is a violation. Each call to the non-raising one must test for NULL.
- **Applies when:** Errors unwind non-locally and some allocations are optional or happen mid-build.
- **Don't apply when:** Every allocation failure is fatal anyway.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-009: Phrase error messages as lowercase sentence fragments with no final period, Lua names in single quotes, runtime faults as "attempt to <verb> ...", naming the offending variable whenever debug information allows.

- **Rationale:** Messages are concatenated with `source:line:` prefixes and "bad argument" wrappers, so
  they must read as fragments. One recognisable form, and the variable named in the source rather than
  an internal value, tells the user what went wrong and where.
- **Evidence:**
  - `ldebug.c:746-749`: `"attempt to %s a %s value%s"`, with the suffix from `varinfo`.
  - `ldebug.c:715-720` and `ldebug.c:727-739`: `varinfo`/`formatvarinfo` build " (local 'x')"-style descriptions.
  - `ldebug.c:811-813`: "attempt to compare two %s values" / "attempt to compare %s with %s".
  - `lvm.c:776`: "attempt to divide by zero"; `lvm.c:796` "attempt to perform 'n%%0'".
  - `ldo.c:999`: "attempt to yield across a C-call boundary".
  - `lparser.c:320`: "attempt to assign to const variable '%s'"; `lparser.c:528` "variable '%s' not declared".
  - `ltablib.c:96`: "wrong number of arguments to 'insert'".
  - `loslib.c:262`: "field '%s' missing in date table".
  - `liolib.c:194`: "attempt to use a closed file"; `liolib.c:283` "cannot open file '%s' (%s)".
  - `loadlib.c:523`: "'package.%s' must be a string".
  - `lstrlib.c:409`: "malformed pattern (ends with '%%')".
  - Exception: `lbaselib.c:434` "assertion failed!" is a user-visible default message, not a diagnostic.
- **Check:** Grep error-message literals passed to `luaG_runerror`, `luaK_semerror`, `luaL_error`,
  `luaL_arg*`. Flag ones that start with a capital, end with `.` or `!`, name an identifier without
  quotes, or leave out an available variable name.
- **Applies when:** Error text is composed with location or context prefixes, or reported to users of
  a language or configuration format.
- **Don't apply when:** Messages are shown to end users as standalone sentences, or are internal
  diagnostics only.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-ERR-010: When a closing token is missing, name both the expected token and the token that opened the construct, and give the opener's line if it differs from the current line.

- **Rationale:** An unclosed `do`, `function` or `{` is usually reported far from where it starts.
  Pointing at the opener's line saves a search; on a single line the simpler message is enough.
- **Evidence:**
  - `lparser.c:125-140`: `check_match`: "%s expected (to close %s at line %d)", simple form when on the same line.
  - `lparser.c:1053`, `lparser.c:1121`, `lparser.c:1599`, `lparser.c:1779`: `}`/`{`, `end`/`function`, `end`/`while`, `end`/`if` (also `(`, `repeat`, `for`, `do` at 1155, 1615, 1750, 2071).
  - `llex.c:306-307`: "unfinished long %s (starting at line %d)".
- **Check:** Feed the parser an unclosed block opened several lines earlier. A violation is a message
  naming only the expected token, or only the current line; in code, a closing token checked with a
  plain `check` instead of `check_match`.
- **Applies when:** Writing a parser for nested, multi-line syntax.
- **Don't apply when:** The input is line-oriented with no constructs spanning lines.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-011: Before any operation that can raise, write the interpreter's cached program counter and stack top back to the frame, so error messages, hooks and handlers see a consistent state.

- **Rationale:** Error messages take line numbers from the saved pc, and the collector and handlers
  trust `L->top`. A stale value gives a wrong line or a corrupted stack scan.
- **Evidence:**
  - `lvm.c:1154-1158`: "Whenever code can raise errors, the global 'pc' and the global 'top' must be correct", defining `savestate`.
  - `lvm.c:1161-1168`: `Protect`/`ProtectNT` wrap raising expressions with the write-back.
  - `lvm.c:1464`, `lvm.c:1477`, `lvm.c:1526`: `savestate(L, ci);  /* in case of division by 0 */`.
  - `lvm.c:1735`: `savepc(ci);  /* in case of errors */` before a call.
  - `ldebug.c:956-957`: the top is corrected before a hook runs.
- **Check:** At each call in the interpreter loop to something that may raise, confirm the cached
  state has been written back (directly or through `Protect`). A violation is a raising call reached
  while the frame still holds a stale pc or top.
- **Applies when:** Hot code caches shared state in locals, and errors report or inspect that state.
- **Don't apply when:** No state is cached outside its owning structure.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### LUA-ERR-012: In library functions, raise for caller misuse through `luaL_argcheck`/`luaL_argerror` and friends, naming the argument position; return expected failures as `luaL_pushfail` plus a message (plus a numeric code for OS errors), built by a shared helper.

- **Rationale:** Misuse is a bug in the calling program and should stop it with "bad argument #n to
  'f' (...)". An expected failure (file missing, no match, not convertible) is a normal outcome the
  script tests with `if not x`, and still gets a reason. Going through `luaL_pushfail` keeps the fail
  value configurable in one place, and the shared helpers give every OS function the same shape.
- **Evidence:**
  - `lbaselib.c:105`, `ltablib.c:87-88`, `lutf8lib.c:97-100`, `lmathlib.c:609`: `luaL_argcheck` with the argument index.
  - `lauxlib.c:192-193`: `luaL_argerror`'s fixed shape "bad %s #%d to '%s' (%s)"; `lauxlib.c:206` "%s expected, got %s".
  - `lbaselib.c:144`: `return luaL_error(L, "cannot change a protected metatable")` for misuse not tied to one argument.
  - `lauxlib.h:170-175`: `luaL_pushfail` is nil, or false under `LUA_FAILISFALSE`.
  - `lbaselib.c:334-337`, `loadlib.c:508-511`: fail pushed and `lua_insert`ed under the message already on the stack.
  - `loadlib.c:411-415`: fail, message, then `"open"`/`"init"` as a third result.
  - `lutf8lib.c:103-106`, `lbaselib.c:111`, `lmathlib.c:87`, `ldblib.c:201`, `lstrlib.c:823`: fail for invalid sequence, not a number, level out of range, not found.
  - `lauxlib.c:249-266`: `luaL_fileresult` pushes fail, message, errno, returns 3; `lauxlib.c:291-304` `luaL_execresult` "true/fail,what,code".
  - `manual/manual.of:6487-6492` (the `fail` notation) and `manual/manual.of:8648-8652` (I/O functions return fail, message, error code).
  - Exceptions: `lua_pushnil` stays where nil is a real value (`lbaselib.c:130-132`, "no metatable"); some functions documented to raise on operational failure do so (`loslib.c:177` tmpname, `liolib.c:282-283` `opencheck` for `io.lines`/`io.input`).
- **Check:** Every precondition on an argument is a `luaL_arg*` call naming its index; a bare
  `luaL_error` for an argument problem loses the number. Grep for `lua_pushnil` used as a failure
  result: it should be `luaL_pushfail`, fail first and message second. A mix of shapes for the same
  kind of failure is a violation.
- **Applies when:** An API has a clear line between programmer errors and runtime conditions.
- **Don't apply when:** The input comes from data rather than code; there every problem is an
  expected failure.
- **Strength:** local (holds across every standard library and the auxiliary library, but that is only
  the library side of the codebase)
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-013: Set `errno = 0` just before the C library call whose failure will be reported, and copy `errno` to a local before any other call can change it.

- **Rationale:** `errno` means something only straight after a failing call, and some C libraries leave
  stale values; clearing first makes the reported reason belong to this call. Copying it first keeps
  the OS error from being overwritten by an API call that allocates or formats.
- **Evidence:**
  - `loslib.c:159-160`: `errno = 0; return luaL_fileresult(L, remove(filename) == 0, filename);`; `loslib.c:146-149` the same around `l_system`.
  - `liolib.c:266-267` (`fclose`), `liolib.c:293-295` (`io.open`), `liolib.c:736-739` (`seek`), `liolib.c:761-762` (`flush`): `errno = 0` before the call.
  - `lauxlib.c:250`: `luaL_fileresult` saves `en = errno` first, "calls to Lua API may change this value".
  - `lauxlib.c:798-799`: `errfile` saves `errno` before anything else.
  - `lauxlib.c:857`, `lauxlib.c:867`: `errno = 0` before `fopen`/`freopen`; `lauxlib.c:877` "no useful error number until here".
  - Every `luaL_fileresult`/`luaL_execresult` call site in `liolib.c` and `loslib.c` has a preceding `errno = 0`; in `g_read`/`g_write` (`liolib.c:592`, `liolib.c:687`) it is set once before the read/write loop.
- **Check:** Every `luaL_fileresult`/`luaL_execresult` follows an `errno = 0` placed before the system
  call it reports on, with nothing in between that could set `errno`; every reader of `errno` copies it
  before calling anything else. A violation reports an `errno` left over from an earlier call.
- **Applies when:** Wrapping libc/POSIX calls that report through `errno`.
- **Don't apply when:** The platform API returns its error code directly (`GetLastError`, error-number
  return values).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### LUA-ERR-014: Have internal helpers that can fail return a sentinel (`NULL`, `-1`, an error code) and leave the error message on the Lua stack, so the Lua-facing caller decides whether to raise or return fail.

- **Rationale:** One helper can then serve a function that raises (`coroutine.wrap`) and one that
  returns fail (`coroutine.resume`, `package.loadlib`) without knowing which policy applies.
- **Evidence:**
  - `lcorolib.c:29-53`: `auxresume` "Returns ... -1 for errors", pushing the message first; `luaB_coresume` returns it as false + message (`lcorolib.c:61-64`), `luaB_auxwrap` raises it (`lcorolib.c:77-90`).
  - `loadlib.c:75-88`: "in case of error, returns NULL plus an error string in the stack"; `loadlib.c:109-113` the implementation.
  - `loadlib.c:381-383`: `lookforfunc` returns an error code with the message on the stack; `loadlib.c:496-498` `searchpath` returns NULL after pushing it.
  - `lauxlib.c:798-806`: `errfile` pushes the message and returns `LUA_ERRFILE`.
  - `lbaselib.c:325-337`: `load_aux` takes a status whose message is on the stack top.
- **Check:** A helper that can fail neither raises nor drops the reason: it pushes a message and returns
  a sentinel documented in its header comment. A violation is a helper that calls `luaL_error`
  itself, forcing every caller to raise.
- **Applies when:** One low-level operation backs both raising and non-raising public functions.
- **Don't apply when:** Every caller would raise anyway; raise at the failure for a precise location.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-015: When output goes to a sink that can fail, latch the first non-zero status, make every later write a no-op, and report the status once at the end.

- **Rationale:** The traversal needs no check after each write and stays a plain mirror of its reader.
  Nothing is written after a failure, and the caller sees the first error.
- **Evidence:**
  - `ldump.c:32`: `int status;` in `DumpState`; `ldump.c:299` set to 0.
  - `ldump.c:52-58`: `dumpBlock`: "do not write anything after an error".
  - `ldump.c:305`: `return D.status;`.
  - `lobject.c:511-520`: `BuffFS.err` records a memory error or overflow; `lobject.c:579-580` "do nothing else after an error"; the error is acted on once in `pushbuff` (`lobject.c:541-543`).
- **Check:** In serialisers and builders that call a fallible sink, look for status tests after every
  write (noise) or writes that continue after a failure (a bug). Compliant shape: one latched status
  field, one guard in the lowest-level write, one report.
- **Applies when:** The sink can fail but carrying on to the end of the traversal does no harm.
- **Don't apply when:** Writes have side effects that must stop at once, or later writes depend on
  earlier results.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-ERR-016: In a host program, create the state and run all real work inside one protected call of a C function, with a message handler that adds a traceback; leave the panic handler as a last resort installed by the auxiliary library.

- **Rationale:** An error outside any protected call reaches the panic function and aborts. Running
  everything (argument parsing, library opening, scripts) under `lua_pcall` turns every failure into
  a status and a printable message. The core installs no panic or warning behaviour; `luaL_newstate`
  supplies defaults.
- **Evidence:**
  - `lua.c:778-794`: `main` only creates the state, pushes `pmain` and its arguments, and calls `lua_pcall(L, 2, 1, 0)` ("to call 'pmain' in protected mode", `lua.c:786`).
  - `lua.c:142-154`: `msghandler` copes with non-string error objects, then `luaL_traceback`.
  - `lua.c:161-171`: `docall` inserts the handler below the function and removes it afterwards.
  - `lua.c:127-136`: `report` prints and pops the message, tolerating a non-string.
  - `lauxlib.c:1101-1108`, `lauxlib.c:1221-1227`: default `panic` and `warnfon` installed by `luaL_newstate`.
  - `manual/manual.of:2846`: the panic function "is a mechanism of last resort".
- **Check:** In embedding code, look for API calls that can raise made outside any protected call. A
  violation is a host calling `lua_call` or `luaL_dostring` straight from `main`, or relying on the
  panic handler for normal error reporting.
- **Applies when:** Any program that embeds a runtime with non-local error exits.
- **Don't apply when:** none.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## MEM: Memory and ownership

### LUA-MEM-001: Route every allocation, reallocation and free through one injectable `frealloc(ud, ptr, osize, nsize)` function, supplied when the state is created, replaceable later, and with its contract written down; keep the default `malloc`-based one out of the core.

- **Rationale:** The embedder controls all memory: pools, arenas, limits and accounting plug in without
  the core knowing, and the core runs where `malloc` does not exist. Passing `osize` spares custom
  allocators a block header. One entry point is the one place for emergency collection and accounting.
- **Evidence:**
  - `lmem.c:26-41`: the realloc contract written out (free, create, resize cases).
  - `lmem.c:47`: `callfrealloc`, the only call-site macro; `lmem.c:152` and `lmem.c:166` free and retry go through it.
  - `lua.h:125`: `typedef void * (*lua_Alloc) (void *ud, void *ptr, size_t osize, size_t nsize);`.
  - `lua.h:163`: `lua_newstate (lua_Alloc f, void *ud, unsigned seed)`; `lua.h:378-379` get/set; `lapi.c:1327-1340` their implementation.
  - `lauxlib.c:1086-1094`: the default `luaL_alloc` (`free`/`realloc`) lives in the auxiliary library; `lauxlib.c:1222` passes it to `lua_newstate`.
  - `lauxlib.c:478-483`: the auxiliary library's own buffers allocate through `lua_getallocf`.
  - `lgc.c:874-875`, `lstring.c:328`: external strings freed through their own `falloc` of the same signature.
  - A grep for `malloc|calloc|realloc|free(` over the `.c` files (excluding `ltests.c`) finds only `luaL_alloc` and `lua.c:472`/`lua.c:506`, where the standalone interpreter frees the line returned by readline.
- **Check:** `rg '\b(malloc|calloc|realloc|free)\s*\('` in library code finds nothing outside the
  default allocator (and foreign buffers that a third-party API allocated). Every allocation site goes
  through the injected function and passes the old size. A violation is a direct libc allocation, or
  an allocator hook that covers only some allocations.
- **Applies when:** The code is a library embedded in hosts that may want to control memory, or runs in
  constrained or instrumented environments.
- **Don't apply when:** A standalone application that will always use the system allocator.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-MEM-002: Pass the exact old size to every free and realloc, recomputing it from the object's own fields (no hidden size header); keep each size-reporting function in step with its free function, and assert that byte totals balance after each free and at teardown.

- **Rationale:** The allocator need not track sizes, which saves a header per block and allows simple
  pool allocators. Each type must be able to state its own size, and that same size feeds GC
  accounting; the balance assertions catch any leak or size mismatch.
- **Evidence:**
  - `lmem.c:149-153`: `luaM_free_` takes `osize`, asserting it is 0 exactly when the block is NULL.
  - `lmem.h:55-57`: `luaM_free`/`luaM_freearray` derive the size with `sizeof(*(b))`.
  - `lgc.c:836-881`: `freeobj` recomputes each type's size (`sizeLclosure`, `sizeudata`, `sizestrshr`, `luaS_sizelngstr`) and asserts total bytes drop by exactly `objsize(o)` (`lgc.c:837`, `lgc.c:881`).
  - `lfunc.c:272-284` and `lfunc.c:287-297`: `luaF_protosize` and `luaF_freeproto` walk the same fields under the same `PF_FIXED` condition.
  - `lstate.c:251-256`: `luaE_threadsize` mirrors what `freestack` releases (`lstate.c:184`, `stacksize(L) + EXTRA_STACK`).
  - `ltable.c:393-397`, `ltable.c:565-567`: hash and array parts freed with their computed sizes.
  - `ldo.c:1167-1169`: each parser array freed with its size.
  - `lobject.c:571-572`: format buffer freed with its recorded `buffsize`.
  - `lauxlib.c:503`: the auxiliary box resizes through the allocator with its recorded `bsize`.
  - `lstate.c:273-274`: `lua_assert(gettotalbytes(g) == sizeof(global_State))`, then the main block is freed with its size; `lstate.c:182` `lua_assert(L->nci == 0)`.
- **Check:** Every free call carries a size computed from the same fields used at allocation; every
  object kind with a free function has a size function covering the same fields. A violation is a free
  without a size, or a size that can drift from the allocation (a field updated before the resize).
- **Applies when:** You control the allocator interface and want sized deallocation or exact accounting.
- **Don't apply when:** You must interoperate with plain `free()`, or the object cannot know its size.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### LUA-MEM-003: Before any step that can fail or run the collector, set every field of a new object, and every new slot of a grown array of references, to a safe empty value without allocating; destructors and GC traversals accept those empty values.

- **Rationale:** A failure or a collection can strike between two allocations. The collector may walk a
  half-built object (during an emergency collection, or while an error message is being built), and
  cleanup must tell what was built; uninitialised slots would be read as pointers.
- **Evidence:**
  - `lstate.c:226-248`: `preinit_thread`: "preinitialize a thread with consistent values without allocating any memory (to avoid errors)".
  - `lstate.c:177-179`: `freestack` returns early: "stack not completely built yet"; `lgc.c:700-701` the traversal does the same.
  - `lstate.c:385`, `lstate.h:378-382`, `lstate.c:260-263`: a non-nil `g->nilvalue` marks a partial state, and `close_state` handles that case.
  - `lgc.c:297-305`: the one constructor `luaC_newobjdt` sets `marked` and `tt` and links the object before returning.
  - `lfunc.c:35-41`: `luaF_newLclosure` NULLs `p` and every upvalue slot; `lfunc.c:245-268` `luaF_newproto` zeroes every pointer and size.
  - `ltable.c:789-797`: `luaH_new` sets metatable, array and the dummy node; `lstring.c:292-298` userdata metatable NULL, user values nil.
  - `lgc.c:88-92`: `markobjectN` for fields "inside an uncompleted structure"; `lgc.c:641-645`, `lgc.c:668-671` protos and closures may hold NULLs while being built.
  - `lundump.c:259-264`: "The names must be filled first, because the filling of the other fields can raise read errors ... all prototypes must be consistent for the GC"; fill loops at `lundump.c:207-208`, `lundump.c:249-250`, `lundump.c:270-271`, `lundump.c:308-309`.
  - `lparser.c:181-182`, `lparser.c:376-377`, `lparser.c:776-777`: slots added by `luaM_growvector` set to NULL; `lcode.c:550-551` new constant slots set to nil.
  - `ldo.c:331-332`: the new stack segment is set to nil; `ldo.c:1161-1163` parser arrays set to NULL/0 before the protected call.
  - `lauxlib.c:543-547`: `newbox` sets `box` NULL and `bsize` 0 before setting the metatable, which can raise.
- **Check:** In each constructor or growth site, find the first operation that can allocate or raise
  and confirm every field or slot a destructor or traversal reads is set before it. A violation is a
  constructor that allocates a sub-array before NULLing the field that points to it, or an array filled
  one element at a time by calls that can raise.
- **Applies when:** Construction takes several steps and can fail partway, or a tracing collector can
  run during allocation.
- **Don't apply when:** Construction is a single allocation, or the language zero-initialises and
  destructors are automatic.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-MEM-004: Make each new collectable object reachable by the collector (a stack slot, an anchor table, or pinned) before the next allocation; where anchoring is skipped, say in a comment why that is safe.

- **Rationale:** Any allocation can start a collection, and an object referenced only from a C local is
  invisible to it. Anchoring also means an error thrown partway through compiling or loading needs no
  cleanup code: everything is either reachable, and collected later, or not yet created.
- **Evidence:**
  - `lvm.c:846-848`: `setclLvalue2s(L, ra, ncl);  /* anchor new closure in stack */` before the upvalues are created.
  - `lvm.c:327-346`: `/* anchor 't' */` before `luaH_finishset`, with the reason stated in the header comment.
  - `lstate.c:285-289`: a new thread is anchored on the L stack straight away.
  - `ldo.c:1119-1120`: "anchor the anchor table"; `ldo.c:1141-1151` `luaD_anchorobj` anchors in the stack, then in the table.
  - `llex.c:129-149`: `anchorstr` anchors strings in the scanner table "so that it will not be collected until the end of the compilation".
  - `lparser.c:823-824`: each function's constant cache anchored in `ls->h`; `lparser.c:2177-2178` and `lundump.c:408-409` the main closure anchored right after creation.
  - `ldump.c:291-293`: the dumper's string table pushed on the stack, "anchor it".
  - `ltable.c:1164-1167`: a normalised string pushed, "anchor 'ts' (EXTRA_STACK)", popped after use.
  - `lobject.c:554-556`: a new string pushed onto the stack at once.
  - `lstring.c:141-142`: the memory-error string pinned with `luaC_fix` on the next line.
  - `ltm.c:240-241`: the skip case: "No need to anchor the key: Due to the resize, the next operation cannot trigger a garbage collection".
- **Check:** Between creating a collectable object and storing it somewhere reachable there must be no
  call that can allocate, unless a comment justifies it. A violation is an object held only in a C
  local across an allocating call.
- **Applies when:** A precise tracing collector does not scan C locals.
- **Don't apply when:** The collector scans the native stack conservatively, uses reference counts, or
  memory is managed manually.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-MEM-005: Never hold a raw pointer into movable or collectable memory across a call that may reallocate or collect: convert it to an offset (`savestack`/`restorestack`), re-fetch it, or keep its owner anchored; where code relies on not allocating, say so in a comment.

- **Rationale:** Any call that pushes values, runs a metamethod or triggers the collector may move the
  stack or free an object (or run a finalizer that closes a file), and using a freed address is
  undefined behaviour in ISO C. The reallocator itself turns every stack pointer into an offset before
  moving the stack and back afterwards.
- **Evidence:**
  - `ldo.h:45-46`: the `savestack`/`restorestack` macros; `ldo.h:49-53` `checkstackp` preserves a pointer across growth.
  - `ldo.c:222-231`: stated: pointer use after deallocation is undefined, so all pointers become offsets during reallocation.
  - `ldo.c:240-271`: `relstack`/`correctstack` convert every stack pointer around the reallocation.
  - `lstate.h:188-189`, `lstate.h:289-295`: `StkIdRel` fields hold either a pointer or an offset.
  - `ltm.c:121` and `ltm.c:132`: `res` saved before a metamethod call and restored after.
  - `lfunc.c:233` and `lfunc.c:239`: `level` saved, then restored after each close method.
  - `ldo.c:567-569`: "hook can move stack".
  - `lapi.c:429`: `o = index2value(L, idx);  /* previous call may reallocate the stack */`.
  - `lapi.c:553`, `lapi.c:580`, `lapi.c:432-435`: the API returns pointers into collector-owned strings, valid while the value stays on the stack; `lua.c:550-562` "Leave the string ... on the stack, to keep it anchored", popped only after use at `lua.c:594`; `lauxlib.c:1081-1082` `luaL_gsub` returns the string it leaves pushed.
  - `liolib.c:187-191`: string creation "can trigger the GC, and a finalizer can close the file being read", so read functions recheck; `liolib.c:545`, `liolib.c:566` `getopenfile` re-fetched in each buffer-growing iteration.
  - `liolib.c:488-493` ("This function allocates nothing ... can use a FILE* without rechecking it") and `liolib.c:698-700`: comments where code relies on not allocating.
  - `lstrlib.c:869`: `lua_settop(L, 2);  /* keep strings on closure to avoid being collected */`.
- **Check:** For each local raw pointer into the stack or into a collectable object (`StkId`, `FILE *`,
  `const char *` from `lua_tolstring`), find any call between its assignment and its last use that can
  allocate, grow the stack or call user code. It needs a restore from an offset, a re-fetch, an anchor,
  or a comment explaining why no allocation can happen. A violation is
  `s = lua_tostring(L,-1); lua_pop(L,1); use(s);`.
- **Applies when:** Data is reallocated in place, or collected, while code holds references into it.
- **Don't apply when:** The buffer never moves (fixed arena, linked chunks) and memory is managed
  manually with no finalizers.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-MEM-006: After storing a collectable reference into a heap object, call the matching write barrier (forward `luaC_barrier`/`luaC_objbarrier` for objects with few references, backward `luaC_barrierback` for containers), in the next statement; functions that store without a barrier say so to their callers, and deliberate omissions carry a comment.

- **Rationale:** A black (scanned) object pointing to a white (unscanned) one lets the incremental
  collector free live data. Barriers restore the invariant. Putting the barrier straight after the store
  makes a missing one visible, and "Beware" comments push the duty to the one caller that knows the
  context.
- **Evidence:**
  - `lgc.h:17-29`: the tri-colour invariant stated: "a black object can never point to a white one".
  - `lgc.h:242-253`: the four barrier macros; `lgc.c:233-246` and `lgc.c:264-268` forward and backward barriers explained.
  - `ltable.c:912`: a new key followed by `luaC_barrierback`.
  - `ltable.c:1138-1143`, `ltable.c:1182-1185`: "Beware: ... the caller probably need to check a GC barrier".
  - `ltable.c:645-646`: why reinsertion needs no barrier; `ltable.c:1097-1098` the fast path bails out when a barrier would be needed.
  - `lvm.c:349`, `lvm.c:1304`: barriers after table stores and `OP_SETUPVAL` in the VM.
  - `lapi.c:934-936`, `lapi.c:959-960`, `lapi.c:980-982`: API stores followed by `luaC_barrierback`/`luaC_objbarrier`.
  - `lparser.c:183-185`, `lparser.c:397-398`, `lparser.c:779-780`, `lcode.c:552-554`, `lundump.c:163-164`, `lundump.c:252-253`: compiler and loader stores followed by a barrier.
  - `ldump.c:165` ("integer value does not need barrier") and `lcode.c:577` ("numerical value does not need GC barrier"): commented omissions.
- **Check:** Every write of a collectable value into a heap object is followed by a barrier, or the
  function carries a comment handing the barrier to the caller, or a comment explains why none is
  needed. A violation is a silent store.
- **Applies when:** An incremental or generational tracing collector implemented by hand.
- **Don't apply when:** Stop-the-world collection without barriers, or memory not garbage-collected.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-MEM-007: On allocation failure, run one emergency full collection and retry once, only if the state is fully built and the collector is not already running; in emergency mode skip anything that could change interpreter state (finalizers, shrinking the stack or string table).

- **Rationale:** Garbage often covers the request. The guards stop the collector running on a
  half-initialised state or recursively inside itself, and an emergency collection runs inside an
  arbitrary allocation call whose caller does not expect objects to move or user code to run.
- **Evidence:**
  - `lmem.c:50-57`: stated `cantryagain` conditions (state complete, `gcstopem` false).
  - `lmem.c:157-169`: `tryagain`: one `luaC_fullgc(L, 1)`, one retry; `lmem.c:180-184` the caller.
  - `lgc.c:1621-1622`: `gcstopem` set during a step: "no emergency collections while collecting".
  - `ldo.c:318-321`: emergency collection stopped while the stack is reallocated.
  - `lgc.c:1782-1786`: stated purpose of `isemergency`.
  - `lgc.c:708-710`: "do not change stack in emergency cycle"; `lgc.c:935-939` no string-table shrink.
  - `lgc.c:1296`, `lgc.c:1671`: no finalizers in an emergency.
  - `lstring.c:201-204`: string-count overflow runs an emergency collection before raising.
- **Check:** The central allocator's failure path retries exactly once after a collection guarded
  against re-entry; every state-changing side effect of a collection is gated on the emergency flag
  being false. A violation is an unguarded retry loop, a collection reachable from inside the
  collector, or a finalizer or resize reachable from the emergency path.
- **Applies when:** A garbage-collected heap where allocation failure is survivable and collection can
  run from inside allocation.
- **Don't apply when:** No collector, OOM is fatal, or collection runs only at explicit safe points.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-MEM-008: Store memory handed in from outside together with its deallocator, and free it through that deallocator on every path, including failure of the handover itself.

- **Rationale:** Ownership moves at the call. If creating the wrapper fails, the callee still owns the
  block and must free it, or it leaks.
- **Evidence:**
  - `lobject.h:415-417`: `TString` keeps `contents`, `falloc` and `ud` for external strings.
  - `lobject.h:397-400`: `LSTRFIX` (not owned) against `LSTRMEM` (owned, "with deallocation").
  - `lstring.c:326-332`: wrapper creation failed, so the block is freed through `falloc` and the error re-raised; on success `falloc`/`ud` are stored.
  - `lgc.c:874-875`: freed through `falloc` on collection when the kind is `LSTRMEM`.
  - `lapi.c:557-563`: `lua_pushexternalstring` takes the block with its deallocator; `lauxlib.c:664` hands the buffer over with `l_alloc`.
- **Check:** For each API that takes ownership of a buffer, check that every exit path, including
  errors before the wrapper exists, frees it exactly once through the stored deallocator. A violation is
  an early error return that leaks the handed-in buffer.
- **Applies when:** An API accepts caller-allocated memory and takes responsibility for it.
- **Don't apply when:** Ownership never moves.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-MEM-009: Represent "empty" by a shared static const sentinel (marked by a flag where needed) instead of an allocation, and skip the sentinel when freeing.

- **Rationale:** Every table always has a hash part, so lookup needs no "is there one?" test, and empty
  tables cost no allocation. Misses return one constant instead of building a value.
- **Evidence:**
  - `ltable.c:124-133`: `dummynode_`, stated: "allows all tables to have a hash part, avoiding an extra check".
  - `ltable.h:26-36`: `BITDUMMY` flag and its macros; `ltable.c:796` `luaH_new` starts on the dummy node.
  - `ltable.c:393-394`: `freehash` skips the dummy.
  - `ltable.c:136`: `static const TValue absentkey`, returned for misses (`ltable.c:299`, `ltable.c:931`).
  - `lstring.c:116-126` and `lstring.c:143-145`: the API string cache is filled with the fixed `memerrmsg` "Entries cannot be empty".
- **Check:** Look for allocation of zero-element structures or NULL checks on hot lookup paths. A
  sentinel must be const and every free path must test the flag. A violation is freeing or writing to
  the sentinel.
- **Applies when:** Empty containers are common and the lookup path is hot.
- **Don't apply when:** The NULL check is cheap compared with the flag logic.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-MEM-010: Build variable-length results in library code only in a `luaL_Buffer`: reserve the worst case with `luaL_prepbuffsize`, write with a bounded C call, then commit the actual length with `luaL_addsize`.

- **Rationale:** Buffer memory belongs to the Lua state, so an error raised halfway through cannot leak
  it (see LUA-ERR-006). Reserve-then-commit lets C formatting and I/O functions write straight into the
  buffer without a temporary copy.
- **Evidence:**
  - `loslib.c:334-339`: `luaL_prepbuffsize(&b, SIZETIMEFMT)`, `strftime(buff, SIZETIMEFMT, ...)`, `luaL_addsize(&b, reslen)`.
  - `lstrlib.c:1292`, `lstrlib.c:1332`, `lstrlib.c:1374-1375`: prepare `MAX_ITEM`, `l_sprintf(buff, maxitem, ...)`, assert and commit.
  - `liolib.c:579-582`: prepare `n` bytes, `fread`, `luaL_addsize(&b, nr)`.
  - `lstrlib.c:101-104`: known size: `luaL_buffinitsize` + `luaL_pushresultsize`.
  - `loadlib.c:466-471`, `lutf8lib.c:165-171`, `ltablib.c:170-183`: buffers for composed strings.
  - Exceptions: results with a small fixed bound use a stack array (`loslib.c:325` `char cc[4]`, `ldblib.c:449` `char buff[5]`).
- **Check:** Grep library code for `malloc`, `realloc` and fixed `char buf[N]` used to build results of
  unbounded size. Every write into prepared space is bounded by the prepared size and followed by
  `luaL_addsize` with the count actually written.
- **Applies when:** C code builds strings for a garbage-collected or exception-unwinding runtime.
- **Don't apply when:** The result has a small fixed bound.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### LUA-MEM-011: Create a resource handle in a "closed" state before acquiring the resource, let the finalizer skip closed or half-open handles, clear the close marker before calling the release, and attach the same function to both `__gc` and `__close`.

- **Rationale:** If allocating the wrapper or setting its metatable raises, nothing has been acquired
  yet, so nothing leaks; if acquisition fails, the finalizer sees a half-open handle and skips it.
  Clearing the marker first makes closing idempotent, so explicit close, scope exit and collection can
  happen in any order.
- **Evidence:**
  - `liolib.c:213-222`: "always creates a 'closed' file handle before opening the actual file"; `newprefile` sets `closef = NULL` before `luaL_setmetatable`.
  - `liolib.c:280-281`: `newfile` first, then `fopen`.
  - `liolib.c:231-235`: `aux_close` saves `closef`, sets it to NULL, then calls it.
  - `liolib.c:252-255`: `f_gc` "ignore closed and incompletely open files".
  - `liolib.c:815-816`: `{"__gc", f_gc}, {"__close", f_gc}`.
  - `lauxlib.c:542-547`: `newbox` empties the box before setting its metatable; `lauxlib.c:493-496` `__gc` may resize an already-closed box to 0 harmlessly; `lauxlib.c:521-523` the same `boxgc` for `__gc` and `__close`.
- **Check:** For each userdata wrapping an external resource: is it allocated and marked closed before
  the resource is acquired? Does the finalizer tolerate the empty or half-built state? Is the closed
  marker set before the release call? A violation is `fopen` first, then a wrapper allocation that can
  raise.
- **Applies when:** A GC'd or exception-unwinding runtime wraps OS handles, sockets, locks or buffers.
- **Don't apply when:** The resource can only be obtained at wrapper creation; then guard the
  acquisition instead.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## TYP: Types and data layout

### LUA-TYP-001: Document, beside each union member or each kind enumerator, which tag, kind or state makes that member valid and what it holds.

- **Rationale:** The same storage means different things under different tags (an instruction pc, a
  register, a constant index; a Lua frame or a C frame). The comment is the only place that records
  which member to read, and a documented tag bit layout lets type and subtype tests be single
  mask-and-compare operations.
- **Evidence:**
  - `lobject.h:34-41`: the value tag's bit layout stated (bits 0-3 type, 4-5 variant, bit 6 collectable), with `makevariant` beside it.
  - `lobject.h:49-58`: `union Value` with each member commented by the kind of value it holds.
  - `lobject.h:311-317`: `BIT_ISCOLLECTABLE` and `ctb` build on the stated bit 6.
  - `lobject.h:183-192`, `lobject.h:337-338`, `lobject.h:374-375`: every variant tag built with `makevariant` and commented.
  - `lparser.h:31-70`: each `expkind` enumerator names the `expdesc` union member it uses ("info = index of constant in 'k'", "ind.t = table register", "info = instruction pc").
  - `lparser.h:80-95`: the union members themselves say "for VKINT", "for VKFLT", "for indexed variables".
  - `lstate.h:174-207`: `CallInfo` comment lists which member of unions `u` and `u2` is valid in which state ("used only for Lua functions", "used only while closing tbc variables").
  - `lobject.h:686-692`: `UpVal.u` members commented "(when open)" / "(when closed)".
- **Check:** For every union inside a tagged struct, each member (or each enumerator of the kind
  field) carries a comment naming when it is valid. A violation is a union member or kind with no
  such comment, or a tag whose bit fields are used by masks but not documented next to them.
- **Applies when:** A struct reuses storage under several kinds and readers must know which member
  to read.
- **Don't apply when:** The language checks variants itself (sum types, sealed classes).
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-TYP-002: Start every collectable struct with the `CommonHeader` macro, so any object can be handled as a `GCObject *`, and convert between object types only through the tag-checking `gco2*` / `obj2gco` macros.

- **Rationale:** The collector walks one list type and switches on `tt`. The header macro keeps the
  prefix identical across all types, and the conversion macros assert the tag in debug builds.
- **Evidence:**
  - `lobject.h:298-308`: `CommonHeader` (next, tt, marked) and `GCObject`.
  - `lobject.h:407`, `lobject.h:493`, `lobject.h:604`, `lobject.h:681`, `lobject.h:778`, `lstate.h:286`: TString, Udata, Proto, UpVal, Table and lua_State each begin with it.
  - `lobject.h:697-698`: `ClosureHeader` extends it for both closure kinds.
  - `lstate.h:394-403`: `union GCUnion` of all collectable types, header first.
  - `lstate.h:414-420`, `lstate.h:430-431`: `gco2*` and `obj2gco` wrap the cast in `check_exp` on the tag.
  - `lgc.c:163-176`: `getgclist` switches on `o->tt` and converts with `gco2*`.
  - `lstring.c:171-172`: `luaC_newobj` then `gco2ts`.
- **Check:** Every heap type the collector manages has the header as its first member. Conversions
  between `GCObject *` and a concrete type use the checking macros, never a raw cast. A violation is
  a collectable struct with fields before the header, or a bare `(Table *)o`.
- **Applies when:** Many object types share one collector or one intrusive list.
- **Don't apply when:** The language has inheritance or tagged enums that do this safely.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-specific`

### LUA-TYP-003: Pack related flags and small counters into one integer word, document each field's bit position in one place with a named offset or mask, and access the fields only through get/set macros.

- **Rationale:** Several fields can be saved, compared or reset in one machine operation, the layout
  lives in one place, and where a value could overflow its field the setter asserts that it fits.
- **Evidence:**
  - `lstate.h:219-251`: `callstatus` bit layout, each field commented ("bits 0-7 …", "bits 8-11 …", `CIST_C`, `CIST_FRESH`, …).
  - `lstate.h:262-266`: `getcistrecst` / `setcistrecst`; the setter's `check_exp` says "status must fit in three bits".
  - `lstate.h:94-117`: `nCcalls` packs the C-call count (low 16 bits) and the non-yieldable count (high 16) "so that we can change and save both with one instruction", read only through `yieldable`, `getCcalls`, `incnny`, `decnny`.
  - `lgc.h:74-84`, `lgc.h:109-122`: the `marked` byte: age in bits 0-2, colour bits named `WHITE0BIT` … `TESTBIT`, with `getage`/`setage` and `AGEBITS`.
  - `lopcodes.h:39-66`, `lopcodes.h:127-150`: instruction fields given as `SIZE_*`/`POS_*` macros and read and written only through `getarg`/`setarg` and `GETARG_*`/`SETARG_*`.
  - `lopcodes.h:415-430` with `lopcodes.c:16-17`: the `luaP_opmodes` byte documented bit by bit; `opmode()` builds it and `getOpMode`/`testTMode` read it.
- **Check:** Look for shifts and masks on such words outside their accessor macros. A violation is a
  raw shift or literal mask at a use site, or a field whose position is not documented with the
  others.
- **Applies when:** Per-object metadata is hot or memory-critical and has a fixed set of small fields.
- **Don't apply when:** The fields are large, their layout changes often, or clarity matters more than
  size.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-TYP-004: Lay out structures that are repeated in large arrays to avoid padding: keep one-byte tags apart from 8-byte values, and share field lists through a macro so the packed variants stay layout-compatible.

- **Rationale:** A tag byte next to an 8-byte value wastes 7 bytes per slot. Separate tag arrays, or
  putting the key tag into the node's padding, save a large share of table memory.
- **Evidence:**
  - `ltable.h:95-116`: the array part is an inverted array of values followed by an array of tags, "to avoid wasting space with padding", reached only through `getArrTag`/`getArrVal`.
  - `ltable.c:544-549`: `concretesize` is `size * (sizeof(Value) + 1)` plus one `unsigned`.
  - `lobject.h:745-760`: `Node` splits `key_tt` and `key_val` so it is smaller "both in 4-byte and 8-byte alignments".
  - `lobject.h:65` with `lobject.h:148-154`: `TValuefields` reused inside `StackValue` so it overlays `TValue`.
- **Check:** Find structs instantiated in large arrays and work out their padding. A small field
  placed next to a wide one in an array element, where the code could split them, is a finding.
- **Applies when:** A struct is instantiated millions of times, as in tables, stacks or arrays.
- **Don't apply when:** Instances are few; the indirection costs readability.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-TYP-005: Allocate a variable-size object as a header plus trailing data in one block, sizing it with `offsetof` up to the last field that variant uses, through one named size macro or function.

- **Rationale:** One allocation per object, no separate data pointer, and variants without some
  fields (no user values, no external deallocator) do not pay for them.
- **Evidence:**
  - `lobject.h:502-529`: `Udata0` has no `gclist`; `udatamemoffset` picks the smaller header when there are no user values, and `sizeudata` is the one size macro.
  - `lstring.c:149-161`: long strings sized to `offsetof(TString, falloc)` when `falloc`/`ud` are unused.
  - `lstring.h:33-38`: short strings sized as `offsetof(TString, contents)` plus the characters, which overlay the `contents` pointer (`lobject.h:429` takes its address).
  - `lobject.h:700-711` with `lfunc.h:14-18`: closures end in `[1]` arrays and are sized by `sizeCclosure`/`sizeLclosure` with `offsetof`.
- **Check:** Every size computation for such an object goes through one named macro or function, and
  the code never touches a field past the allocated end. A violation is `sizeof(whole struct)` used
  for a truncated variant, or a read of a field beyond the truncation (`lobject.h:505-506` states the
  "never accesses 'gclist'" duty this creates).
- **Applies when:** Objects have a fixed header and variable payload, and per-object overhead matters.
- **Don't apply when:** Objects are few or large; truncated structs are subtle to maintain.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-specific`

### LUA-TYP-006: Remove entries from a chained hash table by tombstoning them (empty value, dead key), never by unlinking, so chains and in-progress traversals stay valid.

- **Rationale:** Unlinking would break collision chains and `next()` iteration. The empty value alone
  marks the slot as logically empty, and the dead key lets the referenced object be collected.
- **Evidence:**
  - `lobject.h:809-816`: dead keys keep their gcvalue so `next` can still find keys removed during a traversal.
  - `lgc.c:201-213`: `clearkey`: removal "could break a chain and could break a table traversal".
  - `ltable.c:252-261`: `equalkey` matches dead keys only when `deadok`.
  - `ltable.c:521-529` with `ltable.c:775-779`: rehash counts deleted entries and grows the hash part to avoid repeated resizing.
- **Check:** In chained or open-addressed tables, deletion writes a tombstone and rehash clears them.
  A violation is a delete that moves nodes or re-points chains while an iterator may be live.
- **Applies when:** A hash table supports iteration during modification, or chains inside one array.
- **Don't apply when:** The table never iterates during mutation and uses separately owned chain nodes.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-TYP-007: Keep each list of pending forward jumps as a linked list threaded through the jump instructions' own offset fields, ended by a sentinel that is invalid both as an address and as a link.

- **Rationale:** Backpatching then needs no side allocation. An expression carries only two ints (its
  true and false lists), and concatenating or patching lists works directly on the code array.
- **Evidence:**
  - `lcode.h:16-20`: `NO_JUMP (-1)`, "an invalid value both as an absolute address, and as a list link".
  - `lcode.c:155-161`: `getjump` turns the stored offset into the next list element.
  - `lcode.c:182-193`: `luaK_concat` walks to the tail and links it with `fixjump`.
  - `lparser.h:96-97`: `expdesc` fields `t` and `f` are patch lists.
  - `lparser.c:1773`: `int escapelist = NO_JUMP;`.
- **Check:** In a one-pass code generator, unresolved jumps are tracked in the instructions, not in
  side vectors or heap nodes. Where lists are threaded, the sentinel must be a value no real target
  or link can take.
- **Applies when:** Writing a single-pass compiler that emits forward jumps before their targets are
  known.
- **Don't apply when:** Jump fields are too narrow to hold a link, or a separate IR resolves labels
  symbolically.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-TYP-008: Choose the numeric types once in the config header from a short menu of named options, use them only through typedefs, and give each choice its matching format string, limits and vararg promotion type.

- **Rationale:** The same sources build 64-bit, 32-bit or C89 variants. Code that prints numbers or
  passes them through `...` stays correct for every choice, and an unknown choice stops the build
  instead of silently picking a default.
- **Evidence:**
  - `luaconf.h:124-137`: option constants `LUA_INT_INT/LONG/LONGLONG`, `LUA_FLOAT_FLOAT/DOUBLE/LONGDOUBLE` and the defaults.
  - `luaconf.h:410-463`, `luaconf.h:498-554`: each branch defines the type, `*_FMT`/`*_FRMLEN`, limits and `LUAI_UACNUMBER`; `luaconf.h:461` and `luaconf.h:552` `#error` on an unknown choice; `luaconf.h:489-493` explains the promotion pitfall behind `LUA_UNSIGNED`.
  - `lua.h:89-100`: `lua_Number`, `lua_Integer`, `lua_Unsigned`, `lua_KContext` typedefs.
  - `lobject.c:454-455`: the core formats floats with `LUA_NUMBER_FMT` and `(LUAI_UACNUMBER)`.
  - `lstrlib.c:1194-1195`: `string.format` uses `LUA_INTEGER_FMT` with `(LUAI_UACINT)n`.
  - `lauxlib.c:1236-1237`: version numbers passed to `%f` as `(LUAI_UACNUMBER)`.
  - `lauxlib.h:166-167`: `luaL_intop` does wrap-around integer arithmetic through `lua_Unsigned`.
- **Check:** Grep for direct `double`, `long long`, `"%lld"` or `"%g"` used for values the config makes
  configurable. A violation is a hard-coded type or format that breaks when the configuration changes,
  or a number passed through `...` without its promotion cast.
- **Applies when:** Libraries that must run on several word sizes or C dialects.
- **Don't apply when:** Fixed-platform code with fixed types.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-TYP-009: Write type casts through `cast(t, e)` or a named `cast_<type>` / conversion macro (`cast_st2S`, `ct_diff2sz`, `l_castS2U`, …), and pass `char` to `<ctype.h>` only through `cast_uchar`.

- **Rationale:** Casts are where type safety is given up. Making them textually distinct lets reviewers
  find and audit them, and a named conversion says which crossing is meant (size_t to lua_Integer,
  pointer difference to size_t). `cast_uchar` avoids undefined behaviour for negative `char` values.
- **Evidence:**
  - `llimits.h:126-141`: "type casts (a macro highlights casts in the code)" and the `cast_*` family.
  - `llimits.h:144-170`: `l_castS2U`, `l_castU2S`, `cast_st2S`, `ct_diff2sz`, `ct_diff2S`, each with a comment on when it is valid.
  - `lmem.c:186`: `cast(l_mem, nsize)` in the GC debt update.
  - `lcode.c:480`, `lcode.c:490`: `cast_byte` when the compiler stores register counts.
  - `lapi.c:170`, `lapi.c:175`: `cast_int` on stack pointer differences.
  - `lvm.c:892`: `cast_int(top - 1 - (base + a))`.
  - `lbaselib.c:67-70`: `isalnum(cast_uchar(*s))`, `cast_uint(isdigit(cast_uchar(*s)) …`.
  - `lstrlib.c:796-797`: `ct_diff2S(s2 - s)`, `cast_st2S(ct_diff2sz(s2 - s) + lp)`.
  - `ltablib.c:213`: `l_castS2U(e) - l_castS2U(i)`.
- **Check:** `rg '\((int|unsigned|size_t|char ?\*|lua_Integer|void ?\*)\)\s*[A-Za-z(]'` in .c files
  finds raw casts; outside macro definitions each is a violation. Known exceptions in this codebase:
  the core modules are nearly clean (`lzio.c:72` `(char *)b`; `ltable.c:943`, `ltable.c:1049`,
  `ltable.c:1061`, `ltable.c:1091` `((lua_State*)NULL)`), but the standard libraries apply the rule
  only partly: `lstrlib.c` has about two dozen raw casts (e.g. `lstrlib.c:43`, `lstrlib.c:176`),
  `lauxlib.c` about eight (e.g. `lauxlib.c:734`), and `ldblib.c:246`, `lmathlib.c:228` use
  `(int)luaL_checkinteger`. Judge library code per file.
- **Applies when:** C code with many deliberate conversions that reviewers need to audit.
- **Don't apply when:** C++ (use the named `*_cast` operators), or a language with checked
  conversions.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `C-specific`

## MAC: Macros and preprocessor

### LUA-MAC-001: Write function-like macros that may appear inside other expressions (accessors, checks, barriers, stack adjustments) as single expressions built with the comma operator and `?:`, using `cast_void(0)` / `(void)0` for an empty arm.

- **Rationale:** Expression macros compose: they can appear inside `if`, `return` and other macros,
  and can carry debug assertions (`check_exp`) at no cost in release builds.
- **Evidence:**
  - `lvm.c:1158`, `lvm.c:1165`: `savestate` and `Protect` built from comma expressions.
  - `lvm.h:51-52`: `tonumber` uses `?:` and comma to set `*n` and yield 0/1.
  - `ldo.h:45-46`: `savestack` / `restorestack` are pure expressions.
  - `lstate.h:263-266`: `setcistrecst` is `check_exp(cond, assignment)`.
  - `lgc.h:242-253`: the write barriers are `?:` expressions with `cast_void(0)` as the empty arm.
  - `lapi.h:25-26`: `api_incr_top` is `(L->top.p++, api_check(...))`.
  - `lauxlib.h:135-139`: `luaL_newlib` (comma) and `luaL_argcheck` (`(void)(cond || luaL_argerror(...))`).
- **Check:** A macro that could be used as an expression is one. A violation is a `do{}while(0)` or
  braced macro that declares no locals and splices no statement arguments yet could not be used in
  expression position. Braced statement macros are accepted when they declare locals (LUA-MAC-002) or
  take statement fragments such as `pre`/`pos` (`lgc.h:233-236`, `ldo.h:31-32`). Known exceptions
  that are braced without needing to be: the marking macros `lgc.c:81-92` (`markkey`, `markobject`,
  `markobjectN` are `{ if (...) ... }`), `loslib.c:125` `lua_tmpnam`; and `ldo.h:35-38`
  `luaD_checkstackaux` is an unbraced `if`/`else`.
- **Applies when:** C code that relies on macros for inlining.
- **Don't apply when:** `static inline` functions do the job equally well; prefer them.
- **Strength:** core
- **Basis:** `practised`
- **Transfer:** `C-specific`

### LUA-MAC-002: Write statement macros that need temporaries as a bare `{ ... }` block that copies each argument into a local exactly once; do not use `do { } while (0)`.

- **Rationale:** Copying into a local evaluates each argument once. Lua uses plain braces, and its call
  sites never put these macros in an unbraced `if`/`else`, so the `do`/`while` wrapper is not needed.
- **Evidence:**
  - `lobject.h:118-121`: `setobj` copies both arguments into `io1`/`io2`.
  - `lobject.h:282-285`: `setthvalue` with `io` and `x_`.
  - `lobject.h:764-766`: `setnodekey` with `n_`/`io_`.
  - `ltable.h:49-54`: `luaH_fastgeti` copies `t` into `h` and computes `u` once.
  - `lvm.c:951-963`: `op_arithI` declares its operands as locals.
  - `ldump.c:269-270`, `lundump.c:368-371`: `dumpNumInfo` / `checknum` declare `tvar i` in a bare block.
  - No `do { … } while (0)` macro exists anywhere in the tree (`rg 'while *\( *0 *\)'` finds none).
- **Check:** A statement macro that uses an argument more than once first copies it into a local, and
  is written as bare braces. A violation is a macro that evaluates an argument with possible side
  effects twice, or a `do { } while (0)` wrapper. Local names vary (`io`, `x_`, `n_`, but also `h`,
  `u`, `i`), so no naming convention is enforced.
- **Applies when:** Writing C statement macros that take expressions.
- **Don't apply when:** An inline function can do the job; prefer it. If call sites may sit in an
  unbraced `if`/`else`, the `do`/`while (0)` wrapper is the safer choice.
- **Strength:** local
- **Basis:** `practised`
- **Transfer:** `C-specific`

### LUA-MAC-003: Write the function name in parentheses in every public prototype, and in definitions that a header may shadow, so a header can redefine the name as a macro without breaking the declaration.

- **Rationale:** `LUA_API int (lua_gettop) (lua_State *L);` is not expanded by a function-like macro
  `lua_gettop(L)`, so a test build or an embedder can turn any API function into a macro while the
  real symbol is still declared and defined.
- **Evidence:**
  - `lua.h:163-165`, `lua.h:178`, `lua.h:381-382`: core prototypes such as `LUA_API int   (lua_gettop) (lua_State *L);`; no `LUA_API` prototype in `lua.h` lacks the parentheses.
  - `lauxlib.h:46`, `lauxlib.h:50`, `lauxlib.h:122`: auxlib prototypes, all parenthesised.
  - `lualib.h:18`, `lualib.h:22`, `lualib.h:55`, `lualib.h:59`: library openers.
  - `lauxlib.c:1217-1221`: "Use the name with parentheses so that headers can redefine it as a macro." on `(luaL_newstate)`.
- **Check:** Every prototype in a public header has its name parenthesised. A violation is
  `int lua_foo(...)` in a public header, which breaks once someone defines a `lua_foo` macro.
- **Applies when:** C libraries whose functions might be wrapped by macros (instrumentation, test
  builds, compatibility).
- **Don't apply when:** C++ or languages without a preprocessor.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-specific`

### LUA-MAC-004: Mark the arms of multi-line conditional-compilation blocks with brace comments: `/* { */` on `#if`, `/* }{ */` on `#elif`/`#else`, `/* } */` on `#endif`.

- **Rationale:** Editors with brace matching (vi `%`) can jump between the arms of nested `#if` blocks,
  and a reader sees where a long block closes.
- **Evidence:**
  - `luaconf.h:158`, `luaconf.h:169`, `luaconf.h:176`, `luaconf.h:182`: `/* { */`, `/* }{ */`, `/* }{ */`, `/* } */`; nested again at `luaconf.h:410-463`.
  - `ldo.c:74-99`: the nested `LUAI_THROW` choice (C++ / POSIX / ISO) fully marked.
  - `llimits.h:29-35`, `lctype.h:32`, `lctype.h:80`, `lctype.h:98`: core and lexer support headers.
  - `lprefix.h:14`, `lprefix.h:30`, `lprefix.h:36`, `lprefix.h:42`.
  - `liolib.c:55`, `liolib.c:57`, `liolib.c:62`, `liolib.c:82`, `liolib.c:84`; `loadlib.c:93`, `loadlib.c:128`, `loadlib.c:202`, `loadlib.c:235`; `lmathlib.c:330`, `lmathlib.c:395`, `lmathlib.c:548`.
  - `lua.c:47`, `lua.c:60`, `lua.c:64`; `lua.c:427-448`; `lauxlib.c:269`, `lauxlib.c:288`.
- **Check:** Every `#if` spanning more than a few lines, and every nested platform choice, carries
  balanced markers on all its arms. A violation is a long or nested chain with no markers, or
  unbalanced markers. Known gaps: several long core blocks are unmarked (`lobject.c:220-305`
  `lua_strx2number`, `ltable.c:167-181`, `lmem.c:62-76`, `lparser.c:2117-2131`), and
  `ltablib.c:257` has a stray `/* } */` with no opening marker. The habit is strongest in the config
  header, platform shims and library code.
- **Applies when:** C code with non-trivial conditional compilation.
- **Don't apply when:** One-line guards.
- **Strength:** core
- **Basis:** `practised`
- **Transfer:** `C-family`

### LUA-MAC-005: Give each recurring short idiom in a file a file-local function-like macro with a lower-case-led name, defined near the top of that file rather than in a shared header.

- **Rationale:** The name says what the expression means. "Strings are interned, so compare pointers"
  is written down once at `eqstr`, and any later change is made in one place.
- **Evidence:**
  - `llex.c:32`, `llex.c:41`, `llex.c:56`: `next(ls)`, `currIsNewline(ls)`, `save_and_next(ls)`.
  - `lparser.c:38`, `lparser.c:41-43`, `lparser.c:570-573`: `hasmultret`, `eqstr` with its justification, `enterlevel`/`leavelevel`.
  - `lcode.c:34-35`: `hasjumps(e)`.
  - `lgc.c:51-52`, `lgc.c:63-71`: `makewhite`, `valiswhite`, `keyiswhite`, `gcvalueN`.
  - `lapi.c:44-51`: `isvalid`, `ispseudo`, `isupvalue`.
  - `ltablib.c:34`, `ltablib.c:245-246`: `aux_getn`, `geti`, `seti`.
- **Check:** A non-trivial expression repeated three or more times in one file gets a named macro in
  that file. A violation is the repeated inline expression, or a single-file macro placed in a
  shared header.
- **Applies when:** An expression with domain meaning recurs often in one file.
- **Don't apply when:** An argument has side effects and the macro evaluates it more than once; write
  a static inline function instead.
- **Strength:** core
- **Basis:** `practised`
- **Transfer:** `C-specific`

### LUA-MAC-006: Give every variant of a platform shim macro the same parameter list and make each expand to an expression of the same kind: `((void)0)` for a no-op, and `(void)x` in a comma expression for an argument the caller computes only for this call.

- **Rationale:** Callers are written once against the macro and must compile on every branch, inside
  expressions, and without unused-variable warnings.
- **Evidence:**
  - `loslib.c:80-81` vs `loslib.c:86-87`: ISO `l_gmtime(t,r)` is `((void)(r)->tm_sec, gmtime(t))`, so the caller's `r` is still used.
  - `liolib.c:59-60`, `liolib.c:64-65`, `liolib.c:76-80`: all three `l_popen`/`l_pclose` variants take `(L,c,m)`/`(L,file)`; the ISO one is `((void)c, (void)m, luaL_error(...), (FILE*)0)`.
  - `liolib.c:98-104`: `l_lockfile(f)` becomes `((void)0)` when POSIX locking is absent.
  - `lua.c:468-470`: readline shims `((void)L, …)`, `((void)buff, readline(prompt))`.
  - `loadlib.c:216-232`: the fallback functions `lsys_*` keep the full signatures and cast unused parameters to void.
- **Check:** For each shim with several `#if` branches, the parameter lists match and every expansion
  is an expression (never empty). A parameter that exists only to feed the shim appears in every
  variant. Variants may ignore a parameter the caller uses elsewhere (`liolib.c:59` ignores `L`,
  `liolib.c:103` ignores `f`). A violation is a mismatched parameter list, an empty no-op definition
  that breaks expression use, or a fallback that leaves a caller's variable unused.
- **Applies when:** One call site has to work against several platform implementations chosen by the
  preprocessor.
- **Don't apply when:** The shims are real functions in separate files; the compiler then checks the
  signatures.
- **Strength:** local
- **Basis:** `practised`
- **Transfer:** `C-specific`

## PRT: Portability and configuration

### LUA-PRT-001: Make every tunable limit, feature switch and instrumentation hook overridable with `#if !defined(X)` / `#define X default` / `#endif`, defined next to its use, with hooks defaulting to a side-effect-free no-op.

- **Rationale:** An embedder or the test build changes limits, number primitives and hooks from the
  compiler command line or one injected header without editing the source, and release builds pay
  nothing for hooks.
- **Evidence:**
  - `ldo.c:170-176`: `LUAI_MAXSTACK`; `ldo.h:62-64`: `LUAI_MAXCCALLS`; `ldebug.h:34-36`: `MAXIWTHABS`.
  - `lvm.c:39-45`: `LUA_USE_JUMPTABLE`; `lvm.h:16-37`: `LUA_NOCVTN2S`, `LUA_NOCVTS2N`, `LUA_FLOORN2I`.
  - `ldo.c:45-51`, `lstate.c:39-53`: the `luai_userstate*` hooks default to `((void)L)`.
  - `lgc.c:1732-1734`: `luai_tracegc` defaults to `((void)0)`, called at `lgc.c:1749` and `lgc.c:1759` "for internal debugging".
  - `lstring.h:28-30`: `LUAI_MAXSHORTLEN`; `lstring.c:36-38`: `MINSTRTABSIZE`; `llimits.h:240-284`: the `luai_num*` primitives.
  - `llex.h:23-25`: `LUA_ENV`; `llex.c:36-38`: `LUA_MINBUFFER`; `lundump.c:29-31`: `luai_verifycode` defaults to empty and runs on the loaded prototype at `lundump.c:415`.
  - `lapi.h:33-36`: `lua_lock`/`lua_unlock` default to `((void) 0)`.
  - `lstrlib.c:35-37`: `LUA_MAXCAPTURES` "must fit in an unsigned char"; `lstrlib.c:1392-1395`: `LUAL_PACKPADBYTE`; `liolib.c:34-37`: `L_MODEEXT`; `loadlib.c:248-254`: `LUA_PATH_VAR`; `ltablib.c:249-257`: `l_randomizePivot`, with a note on what to use if randomness is unwanted.
  - `lua.c:25`, `lua.c:413`, `lua.c:418`, `lua.c:717`: the standalone program's defaults (`LUA_PROGNAME`, `LUA_PROMPT`, `LUA_MAXINPUT`, `luai_openlibs`).
  - `ltests.h:68`, `ltests.h:109-118`: the test header supplies real definitions of those same hooks.
- **Check:** Each size limit, numeric primitive, policy constant or hook an embedder might change is
  guarded with not-defined and has a comment on what it controls. A violation is a tunable defined
  unconditionally, or instrumentation written as `#ifdef DEBUG` code at the call site. Constants fixed
  by a format are deliberately plain (`lstrlib.c:1398` `MAXINTSIZE`). Names do not follow one prefix
  scheme (`LUAI_MAXSTACK`, `MAXIWTHABS`, `LUA_MINBUFFER`, `LUA_MAXCAPTURES`).
- **Applies when:** A library is embedded in many hosts with different constraints, or has a separate
  instrumented test build.
- **Don't apply when:** An application with one build configuration, a value fixed by a format or
  protocol, or a hook that must be switchable at run time (use a function pointer).
- **Strength:** core
- **Basis:** `practised`
- **Transfer:** `C-family`

### LUA-PRT-002: Keep ABI-affecting and platform configuration in one documented config header, tag every knob there with `@@`, and say which knobs must not be set externally.

- **Rationale:** One place to look, a greppable list of knobs, and a clear split between settings that
  everything linked to the library must share (types, sizes, API marks) and settings one build may
  change freely.
- **Evidence:**
  - `luaconf.h:15-28`: the header comment explaining the two kinds of knob and "Search for "@@" to find all configurable definitions."
  - `luaconf.h:40`, `luaconf.h:115-116`, `luaconf.h:297-299`, `luaconf.h:705`: `@@` tags (43 in the file).
  - `luaconf.h:106-112`: number types "should not be set externally"; `luaconf.h:696-702`: macros that "must be stable".
  - `luaconf.h:227`, `luaconf.h:268`, `luaconf.h:344`, `luaconf.h:643`, `luaconf.h:654`: the externally settable ones are `#if !defined` guarded.
  - `luaconf.h:748-751`: a reserved "Local configuration" area at the end.
- **Check:** ABI-affecting definitions (number types, `LUA_EXTRASPACE`, API marks) appear only in the
  config header, and every documented knob is tagged. A violation is an ABI-affecting knob defined in
  a `.c` file or settable per translation unit. Internal tunables are not required to live here; they
  sit beside their use (LUA-PRT-001).
- **Applies when:** Portable libraries with build-time options and separately compiled clients.
- **Don't apply when:** Single-platform applications with no build variants.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-PRT-003: Put every non-ISO mechanism (compiler extension, OS call) behind a macro with an ISO C fallback as the final `#else`, the whole choice overridable with `#if !defined`, so call sites never change.

- **Rationale:** The faster or richer mechanism is used where it exists, while the code still builds
  with any ISO C compiler. Library code calls `l_fseek` or `LUAI_THROW` and never needs its own
  `#ifdef`.
- **Evidence:**
  - `ldo.c:68-99`: `LUAI_THROW`/`LUAI_TRY` as C++ exceptions, POSIX `_longjmp`, or ISO `longjmp`.
  - `lvm.c:35-45` with `lvm.c:1200-1202`, `lvm.c:1211-1213`, `ljumptab.h:8-16`: computed goto only on `__GNUC__`; otherwise `vmdispatch`/`vmcase`/`vmbreak` stay a `switch`.
  - `llimits.h:194-202`: `l_noret` via `__attribute__`, `__declspec` or plain `void`.
  - `luaconf.h:654-664`: `luai_likely` uses `__builtin_expect` only on GCC.
  - `liolib.c:116-143`: `l_fseek`/`l_ftell`: `fseeko`, `_fseeki64`, then `fseek`.
  - `loslib.c:72-91`, `loslib.c:103-129`: `gmtime_r` / `mkstemp` under POSIX, ISO otherwise.
  - `loadlib.c:73-88` with `loadlib.c:93-235`: `lsys_*` declared once, defined for dlopen, Windows DLL, and a fallback.
  - `lua.c:427-448`: `isatty` / `_isatty` / ISO default.
- **Check:** Grep for GCC builtins, `__attribute__`, `&&label` and non-ISO calls (`popen`, `fseeko`,
  `dlopen`, `gmtime_r`) outside a shim definition. A violation is an extension used directly with no
  fallback, or a shim with no ISO branch. Branch order is platform branches first (POSIX before
  Windows where both exist; C++ first in `ldo.c`), ISO last.
- **Applies when:** Portability across compilers and platforms is a requirement.
- **Don't apply when:** Only one toolchain and platform are ever supported.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-PRT-004: Select platforms through a few umbrella macros that expand to feature macros, test only feature macros in the code, and reject incompatible combinations with `#error`.

- **Rationale:** Code depends on capabilities, not operating-system names, so a new platform needs only
  a new umbrella. The default build (no macro) is plain ISO C, and contradictory settings fail at
  compile time.
- **Evidence:**
  - `luaconf.h:50-89`: Windows, Linux, macOS and iOS umbrellas expand to `LUA_USE_POSIX`, `LUA_USE_DLOPEN`, `LUA_DL_DLL`, `LUA_USE_C89`.
  - `luaconf.h:92-94`: `#error "POSIX is not compatible with C89"`.
  - `lauxlib.c:269-288`: `l_inspectstat` uses `WIFEXITED` under `LUA_USE_POSIX`, otherwise a no-op.
  - `lua.c:47-64`: `sigaction` under `LUA_USE_POSIX`, otherwise `#define setsignal signal`.
  - `lua.c:459-540`: `readline` linked, loaded through `dlopen`, or emulated with `fgets`, with a warning if loading fails (`lua.c:532-534`; described at `luaconf.h:61-69`).
  - OS-name tests (`_WIN32`) occur only in `luaconf.h:50`, `luaconf.h:218`, `luaconf.h:270` and `lprefix.h:36`.
- **Check:** Grep for `_WIN32`, `__linux__`, `__APPLE__` outside the config and prefix headers; code
  should test `LUA_USE_*` feature macros. A violation is an OS-name test in the middle of logic.
  Compiler-version tests (`__GNUC__`, `_MSC_VER`) are a separate matter and appear in shims
  (`llimits.h:196-198`, `liolib.c:127`).
- **Applies when:** Code meant to build on several OSes or on bare ISO C.
- **Don't apply when:** Code that only makes sense on one platform.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-PRT-005: Make the ISO C fallback for an unsupported OS feature compile cleanly and fail at run time with a message naming the missing capability, never fail the build.

- **Rationale:** A minimal port still gets a working interpreter. Only scripts that use the missing
  feature fail, and they get a clear reason instead of a link error.
- **Evidence:**
  - `liolib.c:76-80`: ISO `l_popen` raises "'popen' not supported".
  - `loadlib.c:213` with `loadlib.c:221-232`: the fallback `lsys_load`/`lsys_sym` push "dynamic libraries not enabled; check your Lua installation".
  - `loadlib.c:209-210`: the fallback also sets `LIB_FAIL` to "absent" so callers can tell the reason apart.
  - `loslib.c:134-136`: on iOS `l_system` returns "no shell" (0 for a NULL command, -1 otherwise).
- **Check:** Build with no platform macros defined. It must compile, and calling a gated feature must
  produce a runtime error or fail value that names the missing capability.
- **Applies when:** A project supports constrained or unusual targets.
- **Don't apply when:** The feature is essential, so silently degrading would hide a misconfiguration.
- **Strength:** local
- **Basis:** `practised`
- **Transfer:** `any language`

### LUA-PRT-006: Keep the code compilable as C89, as C99 and as C++, with C99 features only behind a switch, and build with warnings that enforce it.

- **Rationale:** An embeddable library has to fit the embedder's compiler, from old embedded toolchains
  to C++ projects. Warning-enforced compatibility stops it from eroding.
- **Evidence:**
  - `luaconf.h:39-44`: `LUA_USE_C89` "controls the use of non-ISO-C89 features"; `luaconf.h:520-521`: `LLONG_MAX` used "as proxy for C99 compliance".
  - `luaconf.h:628-635`: `intptr_t` only under `__STDC_VERSION__ >= 199901L`, `ptrdiff_t` otherwise; `llimits.h:78-84` does the same for `uintptr_t`.
  - `luaconf.h:325-330`: `extern "C"` for openers under `__cplusplus`; `ldo.c:76-82`: C++ exceptions for errors when compiled as C++.
  - `lmathlib.c:184-188`: `log2` only without `LUA_USE_C89`; `loslib.c:34-42`: `strftime` options per dialect.
  - `ltests.h:33-37`: the test build's `l_sprintf` keeps both dialect variants.
  - `onelua.c:6-10`, `makefile:75`: documented builds with `-std=c99` and `-std=c89 -DLUA_USE_C89`.
  - `makefile:33-39`: `-Wdeclaration-after-statement`, `-Wc++-compat`, `-Wold-style-definition`, `-Wstrict-prototypes`.
- **Check:** Compile with `-std=c89 -DLUA_USE_C89` and as C++. Grep for unguarded `//` comments,
  mixed declarations and code, unguarded `stdint.h`, implicit `void *` conversions. A violation is a
  build failure in a supported dialect. `-pedantic` is off by default because it "warns if we use
  jump tables" (`makefile:22`); the computed-goto extension is gated (LUA-PRT-003).
- **Applies when:** Libraries meant for wide embedding.
- **Don't apply when:** Projects that target a known modern compiler.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `C-specific`

### LUA-PRT-007: Keep removed or renamed C API names only as one-line macros over their replacements, grouped in labelled compatibility sections and switchable per group.

- **Rationale:** Old code keeps compiling while the real interface stays clean. Each macro shows how to
  migrate, and switching a group off finds the remaining uses.
- **Evidence:**
  - `lua.h:430-442`: "compatibility macros": `lua_newuserdata` → `lua_newuserdatauv(L,s,1)` and others.
  - `luaconf.h:335-372`: "Compatibility with previous versions"; `luaconf.h:358-361`: "The macros themselves document how to change your code to avoid using them."
  - `lauxlib.h:247-265`: the `LUA_COMPAT_APIINTCASTS` group of deprecated `luaL_checkint` and similar.
- **Check:** A deprecated API name has no body of its own; it is a macro to the new call inside a
  marked compatibility block. A violation is a deprecated API function with its own implementation, or
  shims scattered among current declarations. Script-level compatibility is handled differently:
  `LUA_COMPAT_MATHLIB` keeps real deprecated functions (`lmathlib.c:672`), and `LUA_COMPAT_GLOBAL`
  (`luaconf.h:344-346`, `llex.c:191`) changes language behaviour.
- **Applies when:** A public API that has evolved and has external users.
- **Don't apply when:** Internal APIs where all callers can be changed at once.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-PRT-008: Define the version once as numbers, derive every string and combined form from them, and have separately built code check at run time that the core has the same version and number sizes.

- **Rationale:** One source of truth for the version, plus a cheap ABI fingerprint
  (`sizeof(lua_Integer)*16 + sizeof(lua_Number)`), catches a library built against a different core or
  number configuration before it corrupts data.
- **Evidence:**
  - `lua.h:20-25`: `LUA_VERSION_MAJOR_N`/`MINOR_N`/`RELEASE_N` and the computed `LUA_VERSION_NUM`, `LUA_VERSION_RELEASE_NUM`.
  - `lua.h:512-520`: `LUAI_TOSTR` builds `LUA_VERSION` and `LUA_RELEASE`; `luaconf.h:217` and `lualib.h:15` reuse the parts; `lundump.h:27` packs the version into one byte for binary chunks.
  - `lauxlib.h:44-48`: `LUAL_NUMSIZES` and the `luaL_checkversion` macro.
  - `lauxlib.c:1231-1238`: compares sizes and `lua_version(L)`, raising "core and library have incompatible numeric types" or "version mismatch".
  - `lauxlib.h:135-136`: `luaL_newlib` runs the check on every library open; `lua.c:738`: the interpreter checks too.
- **Check:** Exactly one numeric definition of the version; everything else derives from it.
  Separately built components verify compatibility on load. A violation is a hand-written version
  literal, or modules loaded with no version or ABI check.
- **Applies when:** A library with separately compiled plugins or modules.
- **Don't apply when:** Everything is always built together from one tree.
- **Strength:** local
- **Basis:** `practised`
- **Transfer:** `any language`

### LUA-PRT-009: Avoid undefined behaviour even where it would be faster or simpler, and where the code does depend on a fine point of the C standard, or knowingly departs from strict ISO C, say so in a comment at that spot, with a configuration macro for the opt-in where one is possible.

- **Rationale:** An optimising compiler may break code that relies on undefined behaviour. Citing the
  clause shows the subtle constructs were checked, and naming each departure keeps the list of
  portability risks findable.
- **Evidence:**
  - `ldebug.c:679-693`: `instack` scans linearly because comparing with the region boundaries would be "undefined behavior in ISO C".
  - `ldo.c:222-234`: pointers become offsets around reallocation; `LUAI_STRICT_ADDRESS` chooses "how strict is the code".
  - `lvm.h:73` with `lvm.c:774-777`: signed integer arithmetic goes through unsigned (`intop`), and `//` by -1 is special-cased to "avoid overflow".
  - `lstate.h:385-393`: quotes "ISO C99, 6.5.2.3 p.5" for the GC union; `lstate.h:406-413`: quotes "ISO C99, 6.3.2.2 p.7" for the object pointer casts.
  - `lstring.c:220`: asserts a non-NULL pointer, "otherwise 'memcmp'/'memcpy' are undefined".
  - `lauxlib.h:162-167`: `luaL_intop` gives libraries the same wrap-around arithmetic; `ltablib.c:213` computes a range in unsigned.
  - Departures stated at their spot: `llimits.h:72-76` (pointer to integer "may cause undefined behavior, but no actual machine seems to bother"), `llimits.h:149-152` (`l_castU2S` "not strict ISO C"), `llimits.h:178-181` (`cast_func` "undefined according to ISO C, but POSIX assumes that it works").
- **Check:** Look for pointer comparisons across objects, use of stale pointers, signed overflow,
  and type punning. A violation is such a construct with no comment, or a known departure from strict
  ISO C that is not marked where it occurs.
- **Applies when:** The code must be portable and survive aggressive compilers.
- **Don't apply when:** The code targets one compiler whose documented extensions guarantee the
  behaviour, and that dependency is written down.
- **Strength:** core
- **Basis:** `stated`
- **Transfer:** `C-family`

### LUA-PRT-010: Start a binary format with a signature, version and format bytes, a canary byte string that catches text-mode corruption, and the size plus a known sample value of each native numeric type; route all multi-byte I/O through one primitive.

- **Rationale:** Precompiled chunks contain native ints, floats and instructions. The header rejects a
  chunk built for another architecture, or mangled by text-mode transfer (`\r\n`, `\x1a`), before
  anything is decoded. The single `loadVector`/`dumpVector` funnel is the stated place to handle
  byte order.
- **Evidence:**
  - `lundump.h:17-29`: `LUAC_DATA "\x19\x93\r\n\x1a\n"` "data to catch conversion errors", sample values `LUAC_INT`, `LUAC_INST`, `LUAC_NUM`, version nibbles, `LUAC_FORMAT`.
  - `ldump.c:269-282`: writes the size byte and sample value for int, Instruction, lua_Integer and lua_Number.
  - `lundump.c:368-386`: `checknum` compares size and value, with a specific message per mismatch.
  - `lundump.c:51-55`, `ldump.c:38-42`: "All high-level loads/dumps go through loadVector/dumpVector … endianness".
- **Check:** A violation is a native-width number written raw with no recorded size or sample value,
  no version byte, or multi-byte reads scattered through the code instead of one primitive.
- **Applies when:** A binary format stores native-width values and may move between machines or builds.
- **Don't apply when:** The format fixes widths and byte order explicitly throughout.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

## INV: Invariants and assertions

### LUA-INV-001: State internal invariants with `lua_assert` (compiled out unless `LUAI_ASSERT`), embed tag checks in accessor macros with `check_exp`, use `lua_longassert` / `assert_code` for long conditions and debug-only statements, and never call bare `assert` in normal code.

- **Rationale:** Release builds pay nothing and do not depend on `<assert.h>`. The test build turns
  every assertion on with one macro and undefines `NDEBUG`, so a stray `-DNDEBUG` cannot silence them.
  `check_exp` means callers need not remember to check a tag before reading a variant; `assert_code`
  lets a debug build compute a "before" value without an unused-variable warning in release.
- **Evidence:**
  - `llimits.h:99-117`: the definitions ("Internal assertions for in-house debugging"), with `#undef NDEBUG` and `lua_longassert` "to avoid problems with conditions too long".
  - `ltests.h:23-24`: the test header turns them on with `#define LUAI_ASSERT`.
  - `lvm.c:92`, `lvm.c:501`, `ldo.c:107-108`, `ldebug.c:44`: VM invariants.
  - `lgc.c:187`, `lfunc.c:90`; `lgc.c:837` with `lgc.c:881`: `assert_code` computes the expected total, then asserts it.
  - `lcode.c:174`, `llex.c:600`: compiler invariants.
  - `lobject.h:347`, `lstate.h:414`, `lopcodes.h:141-142`, `lfunc.h:35`, `lgc.h:103-104`, `lstring.h:54`, `lctype.h:71-73`: accessors and conversions with `check_exp`.
  - `lobject.h:106-108`: `checkliveness` built on `lua_longassert`.
  - `lapi.c:198`, `lapi.c:627`: internal invariants inside API functions use `lua_assert`, not `api_check`.
  - `lauxlib.c:562-564`, `lauxlib.c:736`, `linit.c:60`, `lua.c:361`, `lua.c:674`: helper-layer and program code assert facts established earlier ("already checked", "must be nil or false").
  - `lutf8lib.c:69`, `ltablib.c:336`, `liolib.c:661`, `lmathlib.c:384`, `lstrlib.c:1374`, `lcorolib.c:81`: library code asserts what its own logic guarantees.
- **Check:** Outside `llimits.h`, the `LUA_USE_APICHECK` branch of `lapi.h` and the heap checker in
  `ltests.c` (LUA-INV-008), every assertion uses the project macros. Each `lua_assert` must follow
  from earlier code, never from unchecked caller or user input (those go through `luaL_arg*` or
  `api_check`). A violation is a bare `assert(`, a `#ifndef NDEBUG` block, an assertion on an
  unchecked argument, or an assertion with a side effect the program depends on.
- **Applies when:** C code with numerous invariant checks, embedded in builds whose `NDEBUG` you do not
  control.
- **Don't apply when:** The condition can be violated by input; that needs a release-mode check.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-INV-002: Check caller misuse of the C API with `api_check(L, cond, msg)` and named contract macros built on it, kept separate from internal assertions and switched on by its own macro, `LUA_USE_APICHECK`.

- **Rationale:** A bug in the embedder's code is a different failure class from a broken internal
  invariant. The API stays fast by default, an embedder debugging a binding can turn on boundary
  checks without every internal assert, and the message travels with the condition (`(e) && msg`).
  Named contracts (`api_checknelems`, `api_checkpop`, `api_incr_top`) make each function's push/pop
  discipline uniform.
- **Evidence:**
  - `lapi.h:15-20`: `assert(e)` under `LUA_USE_APICHECK`, otherwise `((void)(l), lua_assert((e) && msg))` "for testing".
  - `luaconf.h:687-691`: `@@ LUA_USE_APICHECK` "Define it as a help when debugging C code."
  - `lapi.h:24-26`, `lapi.h:50-63`: `api_incr_top`, `api_checknelems`, `api_checkpop`.
  - `lapi.c:62`, `lapi.c:67`, `lapi.c:75`, `lapi.c:114`, `lapi.c:561-562`: argument checks with messages (61 `api_check` uses in `lapi.c`).
  - `lapi.c:519`, `lapi.c:1045`: pushes use `api_incr_top`; pops are preceded by `api_checkpop`.
  - `lapi.c:1031-1036`: `checkresults`, a compound check for call results.
  - `ldo.c:639`, `ldo.c:1007-1008`: API checks in coroutine and call code ("hooks cannot yield values"); `ldebug.c:250`, `ldebug.c:404` in the debug API.
  - `manual/manual.of:2564-2567`: the manual states that API functions do not check their arguments unless built with `LUA_USE_APICHECK`.
- **Check:** Every public entry point validates caller-supplied indexes, counts and state through the
  API-check macros, and stack-changing functions use the named contract macros. A violation is a
  public function with unchecked index or count arguments, a caller check written as `lua_assert`, or
  an internal invariant written as `api_check`.
- **Applies when:** Performance-sensitive C APIs whose callers are other programmers.
- **Don't apply when:** APIs exposed to untrusted input, or where misuse can cheaply be reported as a
  normal error; those need checks that are always on.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-INV-003: Assert the preconditions of a function with a non-obvious contract at its entry, as its first statements.

- **Rationale:** Internal functions trust their callers. Entry assertions document the contract and
  catch the first caller that breaks it.
- **Evidence:**
  - `lgc.c:246-248`: `luaC_barrier_` opens with "o black, v white, neither dead"; `lgc.c:270-272` the same for the back barrier; `lgc.c:284`: `luaC_fix` "object must be 1st in 'allgc' list!".
  - `lmem.c:149-151`, `lmem.c:178`: `osize == 0` iff the block is NULL; `lmem.c:185` asserts the matching postcondition.
  - `ltable.c:1144-1146`: `luaH_finishset` asserts `hres != HOK`.
  - `lvm.c:91-92`: `l_strton` asserts `obj != result`; `ldebug.c:43-44`: `currentpc` asserts `isLua(ci)`; `lfunc.c:87-90`.
  - `lcode.c:75-76`: `const2val` asserts `e->k == VCONST`; `lcode.c:399-402`: `luaK_codeABCk` checks the opcode mode and every operand against its bit width.
  - `llex.c:165-167`: `inclinenumber` asserts it is at a newline; `lparser.c:1172`; `lundump.c:69`; `ldump.c:111`.
- **Check:** A function whose comment or name implies a precondition (a kind, a colour, a non-NULL
  pairing, an operand range) opens with an assertion of it. A violation is a stated precondition the
  code never asserts.
- **Applies when:** Internal APIs have non-obvious preconditions.
- **Don't apply when:** Inputs are untrusted; validate and report instead.
- **Strength:** core
- **Basis:** `practised`
- **Transfer:** `any language`

### LUA-INV-004: Give a switch over a closed internal enumeration a `default:` (or a case for an impossible value) that does `lua_assert(0)`, plus a harmless result when the function must return one.

- **Rationale:** A value that should never occur stops a debug build immediately, while release builds
  keep a defined result.
- **Evidence:**
  - `lgc.c:157`: `default: res = 0; lua_assert(0);`; `lgc.c:175`: `default: lua_assert(0); return 0;` (six such sites in `lgc.c`).
  - `lcode.c:748`, `lcode.c:1137`, `lcode.c:1253`: `default: lua_assert(0);  /* cannot happen */` (six in `lcode.c`); `lparser.c:316` asserts the one remaining legal kind instead.
  - `lvm.c:1971-1972`: `OP_EXTRAARG` is never executed directly.
  - `lcorolib.c:200-202`: `default: lua_assert(0); return 0;`.
  - `ltests.c:377-378`: `default: lua_assert(0);` in the test library.
- **Check:** Each switch over an internal tag whose cases are meant to cover every legal value has an
  asserting default; if the function returns, the default also returns something harmless. A
  violation is a missing default or a silent `default: break;` on a closed set.
- **Applies when:** Switching over a closed internal enumeration.
- **Don't apply when:** The value comes from outside (input bytes, user options); raise a real error.
- **Strength:** core
- **Basis:** `practised`
- **Transfer:** `any language`

### LUA-INV-005: Mark every enum whose order other code depends on with a warning naming a greppable `ORDER <NAME>` tag, put the same tag on every dependent table, mapping and range test, and assert the relation where it can be computed.

- **Rationale:** Parallel arrays, range macros and enum-to-enum arithmetic break silently when an enum
  is reordered. The tag lists every site that has to change with it, standing in for compile-time
  checks C does not have.
- **Evidence:**
  - `ltm.h:14-17`: "WARNING: if you change the order of this enumeration, grep "ORDER TM" and "ORDER OP""; `ltm.c:39`: event-name table `/* ORDER TM */`.
  - `lopcodes.h:226-227`: "Grep "ORDER OP" if you change this enum"; `lopcodes.c:20`, `lopnames.h:13`: `/* ORDER OP */` tables; `ljumptab.h:21-26` gives the command that regenerates the jump table from `lopcodes.h`.
  - `llex.h:28-31` with `llex.c:44`: `ORDER RESERVED` on the enum and the token-name table.
  - `lcode.h:23-24`, `lparser.c:1357`: `ORDER OPR` on the operator enums and the priority table; `lcode.c:1440-1466`: enum-to-enum mappings tagged "ORDER OPR - ORDER OP/TM", two of them asserting the input range (`lcode.c:1444-1446`, `lcode.c:1464`).
  - `lparser.h:74-75`, `lcode.h:45`: range macros (`vkisvar`, `vkisindexed`, `foldbinop`) that rely on the order.
  - `lua.h:215`: `LUA_OPADD 0 /* ORDER TM, ORDER OP */` in the public API.
  - `linit.c:24-26`: libraries "Must be listed in the same ORDER of their respective constants"; `linit.c:50` shifts the mask per entry and `linit.c:60` asserts it ended at `LUA_UTF8LIBK`; `lualib.h:17-21` defines each constant as the previous shifted by one.
- **Check:** Find arrays indexed by an enum, range comparisons on enum values, and arithmetic between
  enums. A violation is any of these without the shared tag, or an enum with dependents and no
  warning. The range macros `vkisvar`/`vkisindexed`/`foldbinop` rely on the tagged enum's comment
  rather than carrying the tag themselves.
- **Applies when:** Enum order is used deliberately for speed (range tests, table lookup, offset
  mapping).
- **Don't apply when:** Designated initialisers, static assertions or generated tables make the order
  irrelevant or enforced.
- **Strength:** core
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-INV-006: Run a liveness check on every store of a collectable value: the object must carry the value's own tag and must not be dead.

- **Rationale:** A store of a dangling or mis-tagged pointer is the root of most GC bugs. Checking at
  every copy in debug builds pins the fault to the line that introduced it.
- **Evidence:**
  - `lobject.h:97-108`: `righttt` and `checkliveness`, with the invariant stated.
  - `lobject.h:118-121`: `setobj` calls `checkliveness`.
  - `lobject.h:282-285`, `lobject.h:385-388`, `lobject.h:661-664`: the typed setters for collectables do the same (nine `checkliveness` uses in `lobject.h`).
  - `lobject.h:770-773`: `getnodekey` checks the key it copies out.
  - `lgc.c:81-82`: `markvalue` checks liveness before marking.
- **Check:** Every macro that writes a collectable reference into a value slot invokes the liveness
  assertion. A violation is a setter that skips it. Known exceptions: `setgcovalue`
  (`lobject.h:323-325`) and `setnodekey` (`lobject.h:764-766`) store without the check.
- **Applies when:** A precise collector with debug assertions.
- **Don't apply when:** There is no collector.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `C-family`

### LUA-INV-007: Re-establish and assert balanced resource counters at fixed boundaries (end of each statement, block entry and exit, end of compilation), not only track them step by step.

- **Rationale:** Register and scope counters change in many places. Checking them at each boundary
  confines any drift to one statement, and resetting `freereg` there stops a leak in one statement
  from spreading.
- **Evidence:**
  - `lparser.c:2138-2140`: after each statement asserts `maxstacksize >= freereg >= nvarstack`, then resets `freereg`.
  - `lparser.c:730`: block entry asserts `freereg == luaY_nvarstack(fs)`.
  - `lparser.c:753`: block exit asserts `nactvar` is "back to level on entry".
  - `lparser.c:836`: after closing a function, `fs->bl == NULL`.
  - `lparser.c:2188-2190`: at the end of compilation "all scopes should be correctly finished".
- **Check:** Find counters that rise and fall across a recursive process (registers, scope depth,
  pending lists). A violation is having no assertion and no reset at the natural boundary where the
  counter must be back at a known value.
- **Applies when:** A long recursive process keeps balanced counters.
- **Don't apply when:** The counter is managed by RAII or scoped handles that restore it
  automatically.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

### LUA-INV-008: Provide a debug-only whole-heap consistency checker that walks every object list and asserts the collector's invariants, call it from the test driver between test files, and write it with plain `assert` on purpose, saying so in a comment.

- **Rationale:** A broken GC invariant (a black object pointing to a white one, a wrong gray-list
  membership) usually crashes much later and elsewhere; a full walk catches it close to the cause.
  The checker's only output is its assertions, so routing them through the switchable wrapper could
  produce a checker that silently checks nothing.
- **Evidence:**
  - `ltests.c:292-301`: "this code does not make sense with asserts off. For this reason, it uses 'assert' directly, instead of 'lua_assert'", followed by `#include <assert.h>`.
  - `ltests.c:303-311`: the GC invariants stated (incremental black→white forbidden; generational age rules).
  - `ltests.c:560-562`: the per-object checks listed.
  - `ltests.c:686-724`: `lua_checkmemory` walks `fixedgc`, `allgc`, `finobj` and `tobefnz`, then asserts the gray-list count equals the expected count (`ltests.c:722`).
  - `ltests.c:599-600`, `ltests.c:650-653`: `TESTBIT` marks gray-list membership so it can be cross-checked.
  - `ltests.c:396-397`: `assert(testobjref(g, f, t));`.
  - `testes/all.lua:119-120` with `testes/all.lua:145-146`: the redefined `dofile` calls `showmem`, which runs `T.checkmemory()` before every test file; also called directly at `testes/api.lua:741` and `testes/gc.lua:613`.
- **Check:** For each structure with non-local invariants, look for a debug-only checker that walks the
  whole structure and asserts them, and confirm the tests call it and that it cannot compile into a
  no-op. A violation is invariants stated only in comments, or a checker built from assertions that
  vanish in the configuration it runs in.
- **Applies when:** A structure has non-local invariants that cannot be checked cheaply at each
  mutation.
- **Don't apply when:** Local assertions at each mutation already cover the invariants.
- **Strength:** local
- **Basis:** `both`
- **Transfer:** `any language`

## CTL: Function shape and control flow

### LUA-CTL-001: Write the bytecode interpreter as one function whose dispatch goes only through the `vmdispatch`/`vmcase`/`vmbreak` macros, give each opcode its own braced block with its own locals, and confine macros that read the function's locals to a delimited section that says so.

- **Rationale:** The dispatch method (a `switch`, or computed goto through a jump table) can be swapped without touching any opcode body. Block-local variables keep opcodes independent. Macros that use `L`, `pc`, `base`, `k` and `ci` implicitly are only safe inside that one function, so their scope is written down.
- **Evidence:**
  - `lvm.c:1200-1202`: the default definitions `vmdispatch(o) switch(o)`, `vmcase(l) case l:`, `vmbreak break`.
  - `ljumptab.h:8-16`: `#undef`s and redefines the three macros for computed goto (`goto *disptab[x]`), with no change to the loop.
  - `lvm.c:1239-1244`: `vmdispatch (GET_OPCODE(i)) { vmcase(OP_MOVE) { StkId ra = RA(i); ... vmbreak; }`, the per-opcode block with its own local.
  - `lvm.c:924-931`: section banner: these macros "are to be used exclusively inside the main interpreter loop ... and may access directly the local variables of that function".
  - `lvm.c:1104-1117`: `RA`, `RB`, `KB`, `RKC` and the rest read `base` and `k` implicitly.
- **Check:** Inside the interpreter loop, every handler opens with `vmcase` and leaves with `vmbreak` (or a `goto` to a named label); no raw `case`/`break`. No local-capturing macro is used outside `luaV_execute`. A violation is a raw `case` in the loop, or a capture macro used in another function.
- **Applies when:** Writing a bytecode interpreter or another hot dispatch loop where the dispatch technique may vary by compiler.
- **Don't apply when:** Ordinary application logic; one giant function is the wrong shape there.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### LUA-CTL-002: Use `goto` only to replace recursion or a retry loop (a backward jump to a label named for its purpose), to share a common tail between branches (`switch` cases, or the arms of an `if` chain in a loop body), or to leave a loop early; never use it for error cleanup, which the error unwinder handles.

- **Rationale:** Each `goto` either keeps the C stack flat (Lua-to-Lua calls and pattern-matching tail calls run in the same C frame), restarts work after the input was rewritten, or avoids duplicating a case tail. Cleanup-on-failure `goto`s, common in other C code, never appear because errors are raised by a long jump and resources are made reclaimable by the unwinder instead (see LUA-ERR-006).
- **Evidence:**
  - `ldo.c:654` / `ldo.c:685`: `retry:` and `goto retry;  /* try again */` after a `__call` metamethod is inserted (VM).
  - `ldo.c:702` / `ldo.c:727`: the same in `luaD_precall`.
  - `lvm.c:1214-1216`, `lvm.c:1738-1740`: labels `startfunc:`/`returning:`; "Lua call: run function in this same C frame" then `goto startfunc`.
  - `lvm.c:1830-1835`: `ret:` either returns or does `goto returning;  /* continue running caller in this frame */`.
  - `lvm.c:1880-1883`, `lvm.c:1899-1902`: fused opcode pairs jump straight into the next handler (`goto l_tforcall`, `goto l_tforloop`).
  - `lstrlib.c:575`: `init: /* using goto to optimize tail recursion */`, with `goto init;  /* return match(ms, s, p + 4); */` style uses through the function (library).
  - `llex.c:448-455`: escape-sequence cases jump forward to shared tails `read_save:`, `only_save:`, `no_save:` (compiler).
  - `lstrlib.c:1303-1311`: `goto intcase;` shares the integer-format tail between `%d`, `%u` and `%x`.
  - `lparser.c:1552-1557`: `goto ok;` leaves the search for an enclosing loop; falling out of the loop raises "break outside loop".
  - `lgc.c:1231-1250`: the arms of an `if` chain end in `goto remove` or `goto remain`, two shared loop tails `remove: *p = *next; continue;` and `remain: p = next; continue;` (memory/GC).
  - `llex.c:314`: `goto endloop;` leaves the long-string reading loop from inside a `switch` (compiler).
  - Whole-source check (`rg '\bgoto\b'`, excluding test code): every `goto` is one of the uses above; none releases resources on an error path.
- **Check:** List every `goto` and its label. Each must be a recursion/retry replacement, a shared branch tail, or a loop exit, and the label name must say which. A violation is a `goto` whose target frees memory, closes handles or restores state on failure.
- **Applies when:** Recursion depth must stay bounded, a retry after normalising input reads more clearly than a loop, or several cases share a tail.
- **Don't apply when:** The language has exceptions or `defer`-style cleanup and no tail-call concern; or structured loops express the flow just as clearly.
- **Strength:** core
- **Basis:** practised (stated for the tail-recursion case at `lstrlib.c:575`)
- **Transfer:** C-family

### LUA-CTL-003: Split long-running background work into bounded steps that each return a cost in abstract work units, and have the driver loop until its budget is spent.

- **Rationale:** Pause times stay bounded and predictable. Work is measured in units (slots traversed, objects swept, finalizers run), so pacing does not depend on clock time.
- **Evidence:**
  - `lgc.c:29-40`: `GCSWEEPMAX` (elements swept per step, with its reasoning) and `CWUFIN` ("Cost (in work units) of running one finalizer").
  - `lgc.c:886-896`: `sweeplist` sweeps "at most 'countin' elements" and returns where to continue.
  - `lgc.c:723-726`: `propagatemark` returns "an estimate of the number of slots traversed".
  - `lgc.c:1600-1611`: `singlestep` states what one step does in each phase.
  - `lgc.c:1711-1729`: `incstep` loops `do { stres = singlestep(L, fast); ... work2do -= stres; } while (fast || work2do > 0);`.
- **Check:** Every incremental work function either takes a bound or returns its cost, and has a hard per-call limit. A violation is an unbounded loop inside a step, or a step that reports no cost.
- **Applies when:** Background maintenance (collection, compaction, rehashing) must interleave with latency-sensitive work.
- **Don't apply when:** Batch processing where throughput matters more than pause time.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-CTL-004: Implement the grammar as recursive descent, with one static function per non-terminal named after it and dispatching on the current token with a `switch`; forward-declare only the mutually recursive entry points.

- **Rationale:** The code reads like the grammar, so each production has one obvious home and name. Only `statement` and `expr` recurse back up the call graph, so they are the only forward declarations.
- **Evidence:**
  - `lparser.c:61-65`: "prototypes for recursive non-terminal functions": `statement`, `expr` only.
  - `lparser.c:2052-2058`: `statement` switches on `ls->t.token`; its cases call `ifstat`, `whilestat`, `forstat` and so on.
  - `lparser.c:1257-1262`: `simpleexp` opens with its production in a comment, then switches on the token.
  - `lparser.c:1586`, `lparser.c:1737`, `lparser.c:2020`: `whilestat`, `forstat`, `retstat`, each named for its production.
- **Check:** Map each grammar rule to a function. A violation is one function that parses several unrelated productions, or a production whose function name does not match it.
- **Applies when:** Writing a hand-written parser for an LL(1)-like grammar.
- **Don't apply when:** A parser generator owns the grammar, or the grammar needs heavy backtracking.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-CTL-005: Consume tokens only through a small fixed set of helpers (test-and-skip, require, require-and-skip, require-matching-opener, require-name), and take a second token only through an explicit lookahead function that asserts none is already pending.

- **Rationale:** Every place that consumes a token uses the same vocabulary and produces the same error wording. Lookahead stays exceptional and visible, so the grammar keeps to one token of lookahead.
- **Evidence:**
  - `lparser.c:92-119`: `testnext`, `check`, `checknext`.
  - `lparser.c:130`: `check_match` (closer that names its opener).
  - `lparser.c:143-149`: `str_checkname` (require a name and return it).
  - `llex.c:208-228`: the lexer's character-level equivalents `check_next1`/`check_next2`.
  - `llex.c:599-603`: `luaX_lookahead` asserts `ls->lookahead.token == TK_EOS` before filling the slot.
  - `lparser.c:996`, `lparser.c:2122`: the only two lookahead calls in the source.
- **Check:** In parser code, a direct token comparison followed by a manual advance, or a hand-built "expected X" message, is a violation. Each lookahead call must be justified by a real grammar ambiguity.
- **Applies when:** Writing a hand-written recursive-descent parser.
- **Don't apply when:** A parser generator owns token consumption.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-CTL-006: Mark every intentional fall-through, whether between `switch` cases or past an `if` that would otherwise return, with a `/* FALLTHROUGH */` or "go through" comment.

- **Rationale:** Fall-through is used often to share the tail of a case (an expression kind converted into another and then handled by the next case). The comment separates deliberate sharing from a forgotten `break`, and quiets compiler warnings.
- **Evidence:**
  - `lparser.c:309`, `lcode.c:827`: `VVARGIND`/`VVARGVAR` are converted, then `}  /* FALLTHROUGH */` into the general case (compiler).
  - `lcode.c:145`, `lcode.c:1167`: `/* else go through */` past an `if` that returns on success.
  - `lgc.c:364`: userdata with user values falls into the general gray-object case, marked (memory/GC).
  - `lfunc.c:154`: `case LUA_OK:` sets top, then `/* FALLTHROUGH */` into `CLOSEKTOP` (VM).
  - `lapi.c:1458`: C closure with an out-of-range index falls into the light-C-function case, marked (C API).
  - `lstrlib.c:1327`: `%f` enlarges the buffer, then falls into the other float formats (library).
  - `ltm.c:161`: "calls never return, but to avoid warnings: */ /* FALLTHROUGH */".
  - `llex.c:450`, `llex.c:454`: `/* go through */` between the shared escape tails.
- **Check:** Find every `switch` case that does not end in `break`, `return`, `goto` or a non-returning call. Each must carry the comment. A violation is an unmarked fall-through.
- **Applies when:** Writing C, C++ or any language with implicit fall-through.
- **Don't apply when:** The language has no implicit fall-through, or a `[[fallthrough]]`-style attribute is available (prefer the attribute).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### LUA-CTL-007: Implement sibling functions that differ only by a flag, offset, key or mode as one-line wrappers around one worker that takes that difference as a parameter.

- **Rationale:** The logic lives in one place, and the difference between variants (find against match, strict against lax, yieldable against not) is visible in the one argument each wrapper passes.
- **Evidence:**
  - `lstrlib.c:828-835`: `str_find` and `str_match` are `return str_find_aux(L, 1)` / `(L, 0)` (library).
  - `lstrlib.c:299-329`: eight `arith_*` metamethods each `return arith(L, LUA_OPxxx, "__xxx")`.
  - `ldblib.c:310-318`: `db_getupvalue`/`db_setupvalue` over `auxupvalue(L, 1/0)`.
  - `lutf8lib.c:252-258`: `iter_auxstrict`/`iter_auxlax` over `iter_aux(L, 1/0)`.
  - `liolib.c:356-363`, `liolib.c:639-646`: `io_input`/`io_output` over `g_iofile`; `io_read`/`f_read` over `g_read`.
  - `lapi.c:701-706`, `lapi.c:723-726`: `lua_getglobal` and `lua_getfield` both reduce to `auxgetstr` (C API); `lapi.c:942-951`: `lua_rawset`/`lua_rawsetp` over `aux_rawset`.
  - `ldo.c:759-769`: `luaD_call` and `luaD_callnoyield` are `ccall(L, func, nResults, 1)` / `(..., nyci)` (VM).
  - `lparser.c:211-213`: `new_localvar` is `return new_varkind(ls, name, VDKREG)` (compiler).
  - `lgc.c:312-314`: `luaC_newobj` is `return luaC_newobjdt(L, tt, sz, 0)` (memory).
- **Check:** Look for pairs of functions with near-identical bodies. Each should be a worker plus thin wrappers. A violation is duplicated logic differing by a constant.
- **Applies when:** Several entry points share most of their behaviour.
- **Don't apply when:** The flag would turn the worker into a tangle of `if (flag)` branches; separate functions are clearer then.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## STA: State and reentrancy

### LUA-STA-001: Keep no mutable global or static state; hang everything off the state passed as the first parameter (`lua_State *L`, reaching shared state through `G(L)`, or a context struct), keep library-level data in the registry or in upvalues, and allow only `const` tables at file or function scope.

- **Rationale:** Many independent interpreters can coexist in one process, possibly on different threads, and every dependency on state is visible in the signature. An error thrown midway leaves no global to repair. Library data held in the registry or upvalues is also owned by the collector.
- **Evidence:**
  - `manual/manual.of:2569-2570`: "The Lua library is fully reentrant: it has no global variables."
  - `lstate.h:285`, `lstate.h:327-372`: the per-thread `struct lua_State` and the shared `global_State`; `lstate.h:375`: `#define G(L) (L->l_G)`.
  - `ldo.c:121`, `ltm.c:50`, `lfunc.c:76-77`: core code reaches shared state only through `G(L)` (VM).
  - `lapi.c:145-146`, `lapi.c:1337-1338`, `lapi.c:1345-1346`: panic, allocator and warning settings are stored in `G(L)`, not in statics (C API).
  - `llex.h:64-80`, `lparser.h:166-186`, `lundump.c:34-42`, `ldump.c:26-35`: compiler and loader state travels in `LexState`, `FuncState`, `LoadState` and `DumpState` (compiler).
  - `lgc.c:1175`, `lobject.c:39`, `ltable.c:130`, `ltable.c:136`, `llex.c:45`, `lparser.c:1354-1357`: every file- or function-scope static table is `const` (memory, compiler).
  - `lua.h:82-86`, `lauxlib.h:30-35`, `lauxlib.c:317-327`: library-level data in the registry under reserved integer slots and `"_UPPER"` keys.
  - `lmathlib.c:657-661` with `lmathlib.c:585`: PRNG state is a userdata upvalue; `ldblib.c:409-418`: hook table in the registry; `loadlib.c:717-718`: `package` passed as an upvalue; `lstrlib.c:870-875`: `gmatch` state as a userdata upvalue (libraries).
  - Known exceptions, found by grepping for non-`const` statics: `ldump.c:69` `static lua_Integer paddingContent = 0;` is never written; `lua.c:42` `globalL` (with `lua.c:166`) and `lua.c:479`/`lua.c:483` belong to the standalone program, not the library; `ltests.c` statics are test-only.
- **Check:** Grep for file-scope and function-local `static` declarations without `const`, and for non-`static` globals. Every hit outside the host program and test code is a violation, unless it is provably never written.
- **Applies when:** A library may be instantiated more than once or used from several threads.
- **Don't apply when:** Inherently single-instance program code (like `lua.c`); even a true singleton rarely loses by following it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-STA-002: Bracket every entry into the core with `lua_lock(L)`/`lua_unlock(L)` hooks that default to no-ops, release the lock around every call out to user code, and comment every place where the lock is taken in one function and released in another.

- **Rationale:** The core is single-threaded per state. The hooks let an embedder that shares a state across OS threads supply a real lock without changing the sources, at zero cost to everyone else, and releasing around callbacks lets user code re-enter the API without deadlock.
- **Evidence:**
  - `lapi.h:29-36`: "macros that are executed whenever program enters the Lua core ('lua_lock') and leaves the core ('lua_unlock')", defaulting to `((void) 0)` under `#if !defined(lua_lock)`.
  - `lapi.c:112`/`lapi.c:121`, `lapi.c:517`/`lapi.c:520`: paired lock and unlock in API functions (C API).
  - `lstate.c:282`/`lstate.c:300` (`lua_newthread`), `ldebug.c:166`/`ldebug.c:174` (`lua_getstack`): the same in API functions defined in core modules.
  - `ldo.c:636-638`, `ldo.c:441-443`, `ldo.c:836-838`, `ldo.c:919-921`: unlock, call the C function / hook / continuation, lock (VM).
  - `ldo.c:131`: unlock before calling the panic function.
  - `lzio.c:28-30`, `ldump.c:54-56`: unlock around the user reader and writer (loader and dumper).
  - `lapi.c:876`, `lapi.c:882`, `lapi.c:905`: "lock done by caller" / "unlock done in 'auxsetstr'"; `lapi.c:1270`: "will unlock when control actually leaves the kernel".
  - `ltests.h:117-118`: the test build defines the hooks as asserting counters, so unbalanced pairs fail (see LUA-TST-021).
- **Check:** Every public function takes the hook on entry and releases it on every exit path; no user callback runs with it held; an unpaired lock or unlock carries a comment naming its partner. A violation is an early `return` between lock and unlock, or a callback invoked while locked.
- **Applies when:** A single-threaded core may be embedded in a multithreaded host, or calls back into user code that may re-enter.
- **Don't apply when:** The code is designed for fine-grained concurrency from the start, or is single-threaded by contract with no re-entrant callbacks.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-STA-003: Let an asynchronous signal handler do nothing but set a flag-like value (a hook, or a `volatile` field of the signal-atomic type `l_signalT`); have the interpreter poll it and do the real work at a safe point.

- **Rationale:** A signal can arrive in the middle of any state change, so changing the state from the handler would corrupt it. Setting a hook defers the interruption to the next instruction boundary, and a signal-atomic flag that the loop rereads at jumps lets even a tight infinite loop be stopped.
- **Evidence:**
  - `lua.c:77-87`: "Because a C signal cannot just change a Lua state (as there is no proper synchronization), this function only sets a hook"; `laction` resets the signal and calls `lua_sethook`.
  - `lua.c:70-74`: `lstop` runs inside the interpreter, clears the hook and raises "interrupted!".
  - `lua.c:166-169`: the handler is installed only for the duration of the protected call.
  - `lstate.h:125-132`: `l_signalT` defaults to `sig_atomic_t` "to better ensure that 'lua_sethook' is thread safe".
  - `lstate.h:194`, `lstate.h:300`, `lstate.h:307`: `volatile l_signalT trap`, `volatile lua_Hook hook`, `volatile l_signalT hookmask`.
  - `ldebug.c:105-125`: `settraps` "can be called during a signal, under 'reasonable' assumptions", listing them.
  - `ldo.c:416-424`: `hook` and `hookmask` "can be changed asynchronously by signals", so `luaD_hook` copies and rechecks the hook before calling it.
  - `lvm.c:1130-1134`, `lvm.c:1853`: "The 'updatetrap' allows signals to stop tight loops"; `updatetrap(ci);  /* allows a signal to break the loop */`.
- **Check:** Signal handlers contain only async-signal-safe operations (set a flag or hook, reset the handler). Fields written from async context are `volatile` and of a signal-atomic type, and some loop rereads them. A violation is a handler that calls into the runtime, allocates or does I/O, or a flag that the loop never rereads.
- **Applies when:** An interpreter, event loop or long-running computation must be interruptible asynchronously.
- **Don't apply when:** No signal handler or other asynchronous writer exists.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### LUA-STA-004: Before calling user code from inside an internal operation, save the flags it could disturb, set guards that stop re-entry, and restore them afterwards.

- **Rationale:** A user callback (a finalizer, a reader) can allocate, start a collection or trigger hooks. Guards keep the interrupted operation's invariants intact, and saving and restoring keeps the caller's flags exactly as they were.
- **Evidence:**
  - `lgc.c:975-990`: `GCTM` saves `allowhook` and `gcstp`, stops GC steps and debug hooks, runs the finalizer under `luaD_pcall`, then restores both.
  - `lgc.c:1618-1622` with `lgc.c:1685`: `singlestep` asserts "collector is not reentrant" and sets `gcstopem` for the step's duration.
  - `lgc.c:1670-1673`: the guard is lifted deliberately, and commented, only around a finalizer call.
  - `lmem.c:55-57`: the allocator's emergency collection is allowed only when `!g->gcstopem`.
- **Check:** Every call from internal code to a user-supplied function is bracketed by save, guard and restore of the relevant flags. A violation is a callback invoked with collector or hook state left open, or flags not restored on return.
- **Applies when:** A library calls back into user code from inside its own non-reentrant operations.
- **Don't apply when:** Callbacks run only at quiescent points.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-STA-005: Allocate nested-scope state (function, block, assignment target) as local structs on the C stack, linked to the enclosing scope by a `prev`/`previous` pointer, and push and pop them in paired open/close (enter/leave) functions.

- **Rationale:** Scope nesting follows the parser's recursion, so the C stack is the natural allocator: no heap traffic and nothing to free when an error unwinds. The chain lets inner scopes search outer ones (upvalue resolution, `break` target lookup).
- **Evidence:**
  - `lparser.h:168`: `struct FuncState *prev;  /* enclosing function */`.
  - `lparser.c:49-50`: `BlockCnt` with `struct BlockCnt *previous;  /* chain */`.
  - `lparser.c:1436-1439`: `struct LHS_assign` with a `prev` chain.
  - `lparser.c:1105-1111`: `body` declares `FuncState new_fs; BlockCnt bl;` as locals and calls `open_func`.
  - `lparser.c:1422-1429`: `block` uses a local `BlockCnt` with `enterblock`/`leaveblock`.
  - `lparser.c:720-731` with `lparser.c:745-762`: `enterblock` links `bl->previous = fs->bl`; `leaveblock` unlinks `fs->bl = bl->previous`.
  - `lparser.c:799-804` with `lparser.c:829-849`: `open_func` links `fs->prev = ls->fs`; `close_func` restores `ls->fs = fs->prev`.
- **Check:** In a recursive processor, per-scope records are stack locals, and each push has a matching pop on every normal path. A violation is a heap-allocated per-scope record, or a push without a pop.
- **Applies when:** Scope lifetimes nest exactly within the recursion of the code that handles them.
- **Don't apply when:** Scope records must outlive the call that creates them (captured for later, processed asynchronously).
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### LUA-STA-006: Keep one growable array shared by all nested scopes, give each scope a base index into it, and truncate back to that index on exit, rather than allocating an array per scope.

- **Rationale:** Active variables, labels and pending gotos for every nested function and block live in three shared vectors: one allocation for the whole compile, space reused as scopes close, and an index stays valid until its scope is left.
- **Evidence:**
  - `lparser.h:149-158`: `Dyndata` holds the shared `actvar`, `gt` and `label` arrays.
  - `lparser.h:178-179`: `firstlocal`, `firstlabel` base indices in `FuncState`.
  - `lparser.c:817-818`: the bases are set from the current array lengths in `open_func`.
  - `lparser.c:226-228`: `getlocalvardesc` indexes with `fs->firstlocal + vidx`.
  - `lparser.c:716`: `ls->dyd->label.n = bl->firstlabel;  /* remove local labels */`.
  - `lparser.c:347`: `actvar.n` is reduced when variables leave scope.
- **Check:** In a recursive processor, look for a fresh vector per scope that only grows at the end. A violation is per-scope allocation where a shared stack with base indices would do.
- **Applies when:** Per-scope collections are strictly LIFO.
- **Don't apply when:** Inner scopes must keep their entries after exit, or scopes are processed out of order.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## LIM: Limits and input validation

### LUA-LIM-001: Give every chain or recursion that user input can make arbitrarily long a named hard cap that raises a specific error, and state next to each limit constant what it must fit in.

- **Rationale:** Malicious or buggy input (metatable loops, `__call` chains, deeply nested source, complex patterns) cannot hang the host or overflow the C stack, a crash no `pcall` could catch. The "must fit" note keeps each limit consistent with the field that stores it.
- **Evidence:**
  - `lvm.c:49-50`: `MAXTAGLOOP 2000` "to avoid infinite loops"; `lvm.c:322`, `lvm.c:378`: "'__index' chain too long; possible loop" and the `__newindex` equivalent (VM).
  - `ldo.c:515-516`: "'__call' chain too long" when the counter field is full.
  - `ldo.h:56-64`: `LUAI_MAXCCALLS 200`, a single cap for "nested C calls, syntactical nested non-terminals, and other features implemented through recursion in C" that "must fit in a 16-bit unsigned integer"; `lstate.c:144-148`: `luaE_incCstack` checks it and raises "C stack overflow" (`lstate.c:137-138`).
  - `ldo.c:165-167`, `lfunc.h:25-29`, `lstate.h:212-216`: `LUAI_MAXSTACK` "must fit into INT_MAX/2"; `MAXUPVAL` "must fit in a VM register"; `MAXRESULTS` "must fit in CIST_NRESULTS".
  - `lparser.c:570-573`: the parser's `enterlevel`/`leavelevel` use the same C-stack counter; used in `subexpr` (`lparser.c:1380`, `lparser.c:1402`), `statement` (`lparser.c:2054`, `lparser.c:2141`), and list rules implemented by recursion: `lparser.c:1511-1513` ("control recursion depth" in `restassign`), `lparser.c:1909-1911` (compiler).
  - `lstrlib.c:365`, `lstrlib.c:573-574`, `lstrlib.c:777`: pattern matching keeps `matchdepth` "to avoid C stack overflow", reset to `MAXCCALLS`, raising "pattern too complex" (library).
  - `lstrlib.c:540`: "too many captures" at `LUA_MAXCAPTURES`; `lstrlib.c:1115-1121`, `lstrlib.c:1253-1254`: `MAX_FORMAT` derived from the parts of a specifier, "invalid format (too long)".
  - `liolib.c:369-373`, `liolib.c:386`: `MAXARGLINE 250` tied to the upvalue limit, checked with "too many arguments".
- **Check:** Find loops that follow user-controlled links and recursion driven by input. Each must have a depth or length counter against a named constant raising a specific message; each limit constant must state its storage constraint. A violation is such a loop or recursion with no cap, or an enter with no matching leave.
- **Applies when:** The code processes untrusted programs, data structures or mini-languages.
- **Don't apply when:** All inputs are trusted and bounded by construction, or the algorithm is iterative over an explicit heap stack that is bounded separately.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-LIM-002: Give every growable structure and every produced count a named maximum that respects both the type that holds it and its byte size, derive it in a comment or at preprocessing time, and enforce it through the module's one growth or limit helper with a message naming what overflowed.

- **Rationale:** Indices and counts are stored in `int`, `unsigned` or fixed-width bytecode fields narrower than the address space. Without explicit caps growth could overflow the index type, or produce wrong bytecode, before memory runs out. One helper per kind of structure gives one message format the user can act on.
- **Evidence:**
  - `lmem.c:96-106`: `luaM_growaux_` takes a `limit` and a noun and raises "too many %s (limit is %d)" (memory).
  - `ltable.c:66-99`: `MAXABITS`, `MAXASIZEB`, `MAXASIZE`, `MAXHBITS`, `MAXHSIZE`, each with its derivation from `int`/`unsigned` width and `size_t`; `ltable.c:708-709`: "table overflow".
  - `lstring.c:25-28`: `MAXSTRTB` is `luaM_limitN(INT_MAX, TString*)`; `llimits.h:55-60`: `MAX_SIZE` "representable as a lua_Integer and as a size_t".
  - `lparser.c:33-35`: `MAXVARS` "must be smaller than 250, due to the bytecode format"; `lparser.c:925-935`: `MAX_CNST` re-derived with `#if` from operand widths (compiler).
  - `lparser.c:74-89`: `errorlimit`/`luaY_checklimit` produce "too many %s (limit is %d) in %s"; used at `lparser.c:337` (locals), `lparser.c:373` (upvalues), `lcode.c:215` (returns), `lcode.c:479` (registers), `lcode.c:759` (multiple results).
  - `lparser.c:179-180`, `lparser.c:199-200`, `lparser.c:643-644`, `lcode.c:549`: arrays grow only through `luaM_growvector` with a limit and a noun.
  - `lcode.c:172-173`, `lparser.c:1653-1654`: jump offsets checked against the field range, "control structure too long".
  - `ldo.c:179-187`, `ldo.c:341-361`: the Lua stack's `MAXSTACK` is the minimum of `LUAI_MAXSTACK` and what `size_t` can index, enforced in `luaD_growstack` (VM).
- **Check:** For each container that grows and each value written into a fixed-width field, trace back to a check against a named maximum whose definition accounts for the holding type and the element size. A violation is a doubling loop with no cap, a store with no prior bound check, or a limit given as an unexplained literal.
- **Applies when:** Sizes or counts live in fixed-width integers or packed output fields narrower than the address space.
- **Don't apply when:** Sizes are arbitrary precision and the format is variable-length by design (still cap against resource exhaustion).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-LIM-003: Test for overflow before doing the arithmetic, writing the guard so it cannot overflow itself (compare against limit minus what is already used, or against a constant divided by the element size); never test a result that may already have wrapped.

- **Rationale:** Signed overflow is undefined behaviour in C, so a check after the fact may be optimised away, and an overflowed size gives a small allocation followed by large writes. Writing `l >= MAX - used` instead of `used + l > MAX` keeps the guard itself in range, and dividing a constant by `sizeof` costs nothing at run time.
- **Evidence:**
  - `lvm.c:710-714`: `if (l_unlikely(l >= MAX_SIZE - sizeof(TString) - tl))` before `tl += l`, "string length overflow" (VM).
  - `ltm.c:329-334`: vararg `n` rejected above `INT_MAX/2` before use.
  - `lmem.h:20-46`: `luaM_testsize`/`luaM_checksize` and `luaM_limitN` compare against `MAX_SIZET/(e)`, reasoning stated (memory).
  - `lstring.c:252-256`, `lstring.c:288-292`: long-string and userdata sizes checked against `MAX_SIZE` minus the header before allocating, routed to `luaM_toobig`.
  - `llex.c:64-68`: buffer growth checked against `MAX_SIZE/3*2` before multiplying by 1.5 (compiler); `llex.c:171-172`: line counter against `INT_MAX`; `llex.c:373`: UTF-8 accumulator checked before `<< 4`.
  - `lundump.c:97-109`: `loadVarint` rejects overflow before the shift.
  - `lcode.c:674-681`: `fitsC` checks "without risk of overflows in the hidden addition"; `ldump.c:138-142`: "adding 1 to it cannot overflow a size_t".
  - `lapi.c:1210-1215`: GC debt computed with an explicit `/* no overflow? */` test (C API).
  - `lauxlib.c:571-581`: `newbuffsize` checks `sz >= MAX_SIZE - B->n` and grows 1.5x only if `newsize <= MAX_SIZE/3 * 2` (auxiliary library).
  - `lstrlib.c:53-61`: "The inverted comparison avoids a possible overflow computing '-pos'"; `lstrlib.c:145-148`: `string.rep` checks `len > MAX_SIZE - lsep` and divides before multiplying (library).
  - `ltablib.c:137-141`: `table.move` uses `e < LUA_MAXINTEGER + f` and `t <= LUA_MAXINTEGER - n + 1`; `lstrlib.c:1622`: `size + ntoalign <= MAX_SIZE - totalsize`; `loslib.c:266`: `res - delta <= INT_MAX : INT_MIN + delta <= res`.
  - `lvm.c:61-69`: even a preprocessor test shifts "in parts, to avoid shifting by more than the size of an integer".
- **Check:** At each `+`, `*` or `<<` on a size, count or input-derived integer, look for a preceding bound test that cannot itself overflow. A violation is `if (a + b > max)` on unchecked operands, `if (a + b < a)` on signed types, `malloc(n * size)` with `n` unbounded, or a check placed after the operation.
- **Applies when:** C or C++ arithmetic on sizes or untrusted integers.
- **Don't apply when:** The language traps on overflow or uses arbitrary-precision integers (still bound values before using them as sizes).
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-LIM-004: Do integer arithmetic that may wrap in unsigned types and cast back, and write two-sided range checks as one unsigned comparison (`(unsigned)n - 1u < count` for `1 <= n <= count`, `(unsigned)n + 1u <= 1u` for `n` in {-1, 0}).

- **Rationale:** Unsigned wraparound is defined in C where signed overflow is not, which gives Lua integers their two's-complement wrapping semantics without undefined behaviour. The unsigned comparison rejects both ends of a range (including negatives) in one branch.
- **Evidence:**
  - `lvm.h:73`: `#define intop(op,v1,v2) l_castU2S(l_castS2U(v1) op l_castS2U(v2))` (VM).
  - `lvm.c:228-238`: the for-loop count is computed in `lua_Unsigned`; "'step+1' avoids negating 'mininteger'".
  - `lvm.c:774`, `lvm.c:794`: `l_castS2U(n) + 1u <= 1u` with "special cases: -1 or 0" in `luaV_idiv` and `luaV_mod`.
  - `ltm.c:301`: `l_castS2U(n) - 1 < cast_uint(nextra)` checks `1 <= n <= nextra`.
  - `lcode.c:1283`: `isCint` compares `l_castS2U(e->u.ival) <= l_castS2U(MAXARG_C)`, rejecting negatives in the same test (compiler).
  - `lapi.c:1013-1014`, `lapi.c:1378-1379`, `lapi.c:1388-1389`: `cast_uint(n) - 1u < cast_uint(...)` with comments "'n' not in [1, ...]" (C API).
  - `ltablib.c:86-88`, `ltablib.c:108-110`: `(lua_Unsigned)pos - 1u < (lua_Unsigned)e` "check whether 'pos' is in [1, e]" (library).
  - `lmathlib.c:126-130`: `(lua_Unsigned)d + 1u <= 1u` for "special cases: -1 or 0", "avoid overflow with 0x80000... / -1".
- **Check:** Grep for `+`, `-`, `*` on signed values from user data, and for paired `n >= 1 && n <= count` checks on hot paths. A violation is signed arithmetic that can overflow, or a two-sided check written so that it misses negatives or can overflow.
- **Applies when:** C code needs defined wrapping, or does range checks on hot paths.
- **Don't apply when:** The language defines signed overflow or traps on it by design; there the trick only obscures the code.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### LUA-LIM-005: Guarantee each callee a fixed minimum of stack slots, require any code that pushes more (especially caller-controlled counts) to reserve them explicitly with a message naming the operation, and use the small internal slack beyond the limit only for pushes marked `/* assume EXTRA_STACK */`.

- **Rationale:** Growing the stack is not checked on every push because that would cost time. A small guaranteed budget (`LUA_MINSTACK`) covers most functions; anything beyond it is reserved once up front, with an `INT_MAX` guard before converting a count to `int`. Inside the core, a few slots of slack (`EXTRA_STACK`) remove the check from short push-call-pop sequences, and the marker shows every place that relies on it.
- **Evidence:**
  - `lua.h:78-79`: `LUA_MINSTACK 20`, "minimum Lua stack available to a C function" (C API).
  - `lapi.c:109-123`: `lua_checkstack` grows the stack and raises the frame's limit.
  - `lauxlib.c:379-393`: `luaL_checkstack` raises "stack overflow (%s)" with the caller's message.
  - `manual/manual.of:5478-5482`: auxiliary functions that use "less than five slots" do not check.
  - `lauxlib.c:78`, `lauxlib.c:1003`: reserve before recursive `findfield` and before pushing `nup` upvalues.
  - `ltablib.c:213-216`: `n >= (unsigned int)INT_MAX || !lua_checkstack(L, (int)(++n))` gives "too many results to unpack" (library).
  - `lstrlib.c:174-177`, `lutf8lib.c:131-134`: an `INT_MAX` guard, then `luaL_checkstack(L, n, "string slice too long")`.
  - `liolib.c:599`, `lstrlib.c:741`, `lcorolib.c:35`, `lcorolib.c:42`: reservations before pushing format results, captures, and values moved between coroutines.
  - `lua.c:256`, `lua.c:685`: the host program reserves before pushing script arguments and print results.
  - `lstate.h:135-142`: `EXTRA_STACK 5`, "used only to avoid stack checks, either because the element will be promptly popped or because there will be a stack check soon after the push" (VM).
  - `lvm.c:345`, `ldo.c:198`, `ldebug.c:846`: `L->top.p++;  /* assume EXTRA_STACK */`; `ltm.c:106`: "push function (assume EXTRA_STACK)"; `lfunc.c:105`: "(This function assumes EXTRA_STACK.)".
- **Check:** Every loop or variable-count push is preceded by a reservation, and any count converted to `int` is guarded against `INT_MAX` first. Inside the core, any push without a preceding stack check carries the `EXTRA_STACK` marker and stays within the slack. A violation is a loop pushing `n` caller-controlled values with no reservation, or an unmarked unchecked push.
- **Applies when:** Code pushes onto a fixed or explicitly grown stack or buffer on a hot path.
- **Don't apply when:** Containers grow automatically and cheaply, or the count has a small compile-time bound covered by the guaranteed minimum.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-LIM-006: Read untrusted binary input only through primitives that fail on truncation, decode every integer against the limit of its destination before shifting, and check tags and back-references against what has already been loaded.

- **Rationale:** A truncated or corrupt chunk must produce an error, never an out-of-bounds read or a wrapped size handed to the allocator. Each count is bounded at decode time by what its destination can hold, and a string back-reference must point at a string that was really loaded.
- **Evidence:**
  - `lundump.c:57-61`: `loadBlock` raises "truncated chunk" on a short read.
  - `lundump.c:76-82`: `getaddr_` raises "truncated fixed buffer".
  - `lundump.c:88-94`: `loadByte` checks for `EOZ`.
  - `lundump.c:97-109`: `loadVarint` takes a limit and rejects overflow before the shift; `lundump.c:112-114`: `loadInt` is limited to `INT_MAX`.
  - `lundump.c:146`: string sizes limited to `MAX_SIZE - sizeof(TString) + 1`.
  - `lundump.c:154-155`: "invalid string index" unless the back-reference holds a string; `lundump.c:238`: "invalid constant" for an unknown tag.
  - `lundump.c:413-414`: the closure's upvalue count is cross-checked, "corrupted chunk".
  - Known limit: semantics are not verified. `lundump.c:29-31`: the `luai_verifycode` hook is empty by default, and `manual/manual.of:1409-1410` warns that "maliciously crafted binary chunks can crash the interpreter".
- **Check:** In any loader, find every raw read and every decoded length, count or index. A violation is a read whose short return is ignored, a decoded length used in allocation or arithmetic before a bound check, or an index into earlier data with no type or range check.
- **Applies when:** Any binary input could be truncated or corrupt.
- **Don't apply when:** Never skip these checks; but do not treat them as enough against malicious input. A loader that must resist attackers needs a semantic verifier as well, which Lua does not provide.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-LIM-007: Defend hash structures against crafted input: seed the string hash per state, and randomise any probe sequence an attacker could predict.

- **Rationale:** Predictable hashing or probing lets an attacker force worst-case collisions, or make a small table report a huge length, from small inputs.
- **Evidence:**
  - `lstate.c:347`, `lstate.c:365`: `lua_newstate` takes a `seed` and stores it in `g->seed`; `lauxlib.c:1222`: the standard state is created with `luaL_makeseed`.
  - `lstring.c:216-219`: short strings are hashed with `g->seed`; `lstring.c:181`: long strings are seeded too.
  - `ltable.c:1223-1237`: the border search uses the seed as randomness: "If we used a fixed algorithm, a bad actor could fill a table with only the keys that would be probed".
- **Check:** Hash functions over untrusted keys take a per-instance seed, and search heuristics that depend on key layout are not fully deterministic. A violation is an unseeded hash of external strings.
- **Applies when:** Hash tables hold attacker-controlled keys.
- **Don't apply when:** All keys are trusted, or reproducible ordering across runs is required.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-LIM-008: Check user-supplied format and mode strings against an explicit whitelist before passing them to a C library function (`strftime`, `printf`-family, `fopen`, `popen`), and reject anything else, quoting the offending specifier.

- **Rationale:** An unsupported specifier in a format passed to `printf` or `strftime` is undefined behaviour and a classic memory-safety hole; invalid `fopen` modes are undefined on some C libraries. Each whitelist matches the C standard in force (C89, C99, Windows).
- **Evidence:**
  - `loslib.c:26-44`: `LUA_STRFTIMEOPTIONS` per platform and standard.
  - `loslib.c:275-291`: `checkoption` copies only a listed option, else "invalid conversion specifier '%%%s'".
  - `lstrlib.c:1094-1112`: allowed flags per conversion class.
  - `lstrlib.c:1227-1240`: `checkformat` enforces flags, two-digit width and precision, else "invalid conversion specification: '%s'".
  - `liolib.c:39-44`, `liolib.c:292`: `l_checkmode` matches `[rwa]%+?[L_MODEEXT]*`, enforced in `io.open`.
  - `liolib.c:87-89`, `liolib.c:313`: `l_checkmodep` allows only `"r"` or `"w"` for `popen` by default.
- **Check:** Trace every user string that reaches a variadic formatter or a mode parameter. A validation step that allows only known-good forms must come first. A violation is `luaL_checkstring(L, n)` passed straight to `strftime`/`snprintf` as the format.
- **Applies when:** Exposing libc formatting or file APIs to untrusted scripts.
- **Don't apply when:** The format string is a compile-time constant.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family (in any language, never pass user-controlled format strings to a formatter)

### LUA-LIM-009: Treat values from user-replaceable sources (callbacks, `package.*` fields, reader functions, comparison functions) as untrusted: check their type or consistency at the point of use and raise a message that names the broken contract.

- **Rationale:** Lua code can replace `package.path`, pass an inconsistent `sort` comparator, or return a non-string from a `load` reader. Checking keeps the C code from walking off arrays or dereferencing NULL, and tells the user which piece of their code is at fault.
- **Evidence:**
  - `ltablib.c:302-313`: "invalid order function for sorting", raised when partition indices would run out of bounds.
  - `lbaselib.c:384-385`: "reader function must return a string".
  - `loadlib.c:522-523`: "'package.%s' must be a string"; `loadlib.c:622-624`: "'package.searchers' must be a table".
  - `lstrlib.c:941-943`: "invalid replacement value (a %s)" for a `gsub` callback result.
  - `ltablib.c:162-164`: "invalid value (%s) at index %I in table for 'concat'".
- **Check:** Wherever C code calls back into user code or reads a user-writable field, the result is type- or consistency-checked before use. A violation is dereferencing or indexing a callback result on the assumption that it obeys its contract.
- **Applies when:** Native code depends on user callbacks or mutable configuration.
- **Don't apply when:** The source cannot be replaced by user code.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## PRF: Performance idioms

### LUA-PRF-001: Split each hot operation into an inline fast path for the dominant case (a macro, or an early test at the top of the function) and an out-of-line function or "finish" step for the rest; name the slow part after the fast one (trailing `_`, `finish...`).

- **Rationale:** The common case costs a compare and no call, the rare and complex case stays out of the instruction cache, and the naming pairs each fast path with its slow path. Where the slow path needs the state, the fast "pre" step runs without it and hands back enough to avoid a second lookup.
- **Evidence:**
  - `lvm.h:50-52` with `lvm.h:118`: `tonumber` inlines the float case and calls `luaV_tonumber_` otherwise (VM).
  - `lvm.h:61-70`: `tointeger`/`tointegerns` inline the integer case, then call `luaV_tointeger*`.
  - `lvm.h:78-99` with `lvm.c:292`, `lvm.c:335`: `luaV_fastget`/`luaV_fastset` paired with `luaV_finishget`/`luaV_finishset`; used as at `lvm.c:1313-1315`.
  - `ltm.h:63-68` with `ltm.h:77`: `fasttm` tests a cache bit before calling `luaT_gettm_`.
  - `lgc.h:233-253`: `luaC_condGC` calls `luaC_step` only when debt is non-positive; barrier macros call `luaC_barrier_` only for a black-to-white store (memory).
  - `lzio.h:20`: `zgetc` calls `luaZ_fill` only when the buffer is empty.
  - `ltable.h:49-64`: `luaH_fastgeti`/`luaH_fastseti` handle the array part inline and fall back to `luaH_getint`/`luaH_psetint`.
  - `ltable.h:67-92`: stated "pre-set" protocol: `luaH_pset*` return `HOK` or an encoding of the slot so `luaH_finishset` (`ltable.c:1144-1150`) need not search again; `ltable.c:1088-1092`: the "all too common" existing-key case first.
  - `ldo.c:536-556`: `moveresults` handles "most typical cases" (zero, one result) separately; `lvm.c:269-272`: "The integer case is written inline with opcode OP_FORLOOP, for performance"; `lvm.c:1323`: `/* fast track for integers? */`.
  - `lstrlib.c:791-800`: plain `lmemfind` when the pattern has no special characters (library); `lutf8lib.c:161-162`: "optimize common case of single char"; `lmathlib.c:103-104`, `lmathlib.c:114-115`: integers returned unchanged by `floor`/`ceil`; `lbaselib.c:85-87`: `tonumber` returns an existing number at once.
- **Check:** On hot paths, look for calls whose common case is settled by a cheap type, flag or range test. A violation is the full general function called unconditionally where such a test exists, a slow path that repeats the fast path's lookup, or a fast path whose result differs from the general path's.
- **Applies when:** The code is profile-critical and the common case is a cheap test.
- **Don't apply when:** The code is cold, there is no measured skew, or the compiler already inlines the function.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family (the early-exit form carries to any language)

### LUA-PRF-002: Mark error, overflow and debug-hook branches with `l_unlikely` and the dominant branch with `l_likely`, through a configurable macro that falls back to the plain expression.

- **Rationale:** The hint keeps the hot path straight-line, and it also tells the reader which branch is the exceptional one. The configuration macro keeps the code portable and lets the hint be switched off.
- **Evidence:**
  - `luaconf.h:648-664`: "macros to improve jump prediction, used mostly for error handling and debug facilities"; `__builtin_expect` on GCC, identity otherwise, `LUA_NOBUILTIN` switch.
  - `llimits.h:348-350`: `l_likely`/`l_unlikely` as the internal names.
  - `lvm.c:247`, `lvm.c:300`: `l_unlikely(!tonumber(...))`, `l_unlikely(notm(tm))`; `ldo.c:322`, `ldo.c:744`: reallocation failure and C-stack overflow (VM).
  - `lstate.c:74`, `lmem.c:103`, `lmem.c:180`, `ltable.c:352`: allocation failure, growth limit, invalid key (memory).
  - `lparser.c:88`: `if (l_unlikely(v > l)) errorlimit(...)` (compiler).
  - `lauxlib.h:138-142`: `luaL_argcheck`/`luaL_argexpected` expand to `luai_likely(cond) || luaL_argerror(...)` (auxiliary library); `lauxlib.c:1223`: `l_likely(L)`.
  - `liolib.c:193`, `lcorolib.c:41`, `lbaselib.c:326`: unlikely on a closed file, likely on a successful status (libraries).
- **Check:** Error-raising branches in hot functions carry the unlikely hint, and no raw `__builtin_expect` appears outside the configuration header. A violation is a hint on a branch that is actually common (which inverts the intent), or raw compiler builtins in portable code; a missing hint on a cold branch is only a style gap.
- **Applies when:** Performance-sensitive C built with compilers that support branch hints.
- **Don't apply when:** The code is cold, or the branch probability is genuinely data-dependent.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-PRF-003: In the interpreter loop, keep hot frame fields (pc, base, constants, trap flag) in local variables, write them back through named Protect macros only before calls that may raise or inspect them, and reload them only when a shared flag (`trap`) says something moved.

- **Rationale:** Locals live in registers. Code that moves memory (stack reallocation) or turns on hooks sets the frame's `trap`, so the loop pays for a reload only when it is needed, and each Protect variant documents what it guards.
- **Evidence:**
  - `lvm.c:1205-1222`: `cl`, `k`, `base`, `pc` and `trap` are locals loaded from the frame.
  - `lvm.c:1148-1174`: `savepc`, `savestate` ("Whenever code can raise errors, the global 'pc' and the global 'top' must be correct"), `Protect`, `ProtectNT` and `halfProtect`, each with what it covers.
  - `lvm.c:1121-1127`: `updatetrap`; `updatestack` reloads `base` only `if (l_unlikely(trap))`.
  - `lvm.c:1192-1198`: `vmfetch` checks `trap` once per instruction and corrects `base`.
  - `ldo.c:265-270`: stack reallocation sets `ci->u.l.trap = 1`, "signal to update 'trap' in 'luaV_execute'".
  - `ldebug.c:116-120`: `settraps` raises `trap` in all Lua frames when hooks are turned on.
- **Check:** Inside the loop, every call that can move memory or raise is wrapped in the right Protect variant. A violation is a raw call followed by use of a cached `base`, or an error raised with `pc` not saved.
- **Applies when:** An interpreter or tight loop works on a structure that can occasionally be reallocated or observed from outside.
- **Don't apply when:** The data never moves and nothing outside the loop inspects it.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### LUA-PRF-004: Cache derived facts (absent metamethods, a length hint, a free-slot pointer) in spare bits or space of the owning structure, at no cost to objects that never use the cache, and invalidate the cache explicitly wherever the structure changes.

- **Rationale:** Most tables have no `__index`, `__eq` and so on, so a one-bit test avoids a hash lookup on every access; `#t` and free-slot search reuse earlier work. Storing the cache in otherwise wasted space keeps the struct small.
- **Evidence:**
  - `ltm.c:56-68`: `luaT_gettm_` is "optimized for absence of tag methods" and sets `events->flags |= 1u<<event` to "cache this fact".
  - `ltm.h:48-54`: `maskflags` covers only the fast-access events up to `TM_EQ`; `ltm.h:63`: `checknoTM` tests the bit first.
  - `ltable.h:18-23`: `invalidateTMcache` clears the bits; "First access that fails after the clearing will set the bit again"; `lvm.c:348`: called after a raw set.
  - `ltable.h:119-124`: the length hint lives in the word between the two arrays "to avoid wasting space"; set by `newhint` (`ltable.c:1273-1278`) and read first in `luaH_getn` (`ltable.c:1292-1296`).
  - `ltable.c:43-63`: `lastfree` stored just before the node array only for hash parts of at least 8 nodes.
- **Check:** Each cache has a documented invalidation point and costs nothing for objects that do not benefit. A violation is a write path that skips the invalidation, or a cache field added to every instance.
- **Applies when:** Lookups on long-lived objects mostly miss, or repeat derived work, and the object changes far less often than it is read.
- **Don't apply when:** Mutations are frequent, the query is already cheap, or the invalidation points are hard to enumerate.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-PRF-005: Intern short strings and all identifiers so that equality is a pointer compare; leave long runtime strings uninterned with a lazily computed hash.

- **Rationale:** Identifiers and table keys are short and compared constantly; interning makes lookups and constant deduplication constant-time. Long strings are rarely compared and would make interning costly. The compiler additionally unifies long literals, so every later phase can compare names by pointer.
- **Evidence:**
  - `lstring.h:22-30`: `LUAI_MAXSHORTLEN`, with why it cannot be smaller than reserved words and metamethod names.
  - `lstring.h:51-54`: `eqshrstr` is `(a) == (b)` for short strings, "which are always internalized".
  - `lstring.c:211-219`: `internshrstr` reuses or creates the unique copy.
  - `lstring.c:61-69`: `luaS_hashlongstr` computes a long string's hash on first use.
  - `ltable.c:969`: table lookup by short-string key compares with `eqshrstr`.
  - `llex.c:129-134`: the lexer's `anchorstr` "also internalizes long strings, ensuring there is only one copy of each unique string".
  - `lparser.c:41-43`: "because all strings are unified by the scanner, the parser can use pointer equality"; used at `lparser.c:364`, `lparser.c:424`, `lparser.c:630`.
  - `lcode.c:589-593`: the string itself is the constant-cache key.
- **Check:** Equality on interned values uses identity. A violation is `strcmp`/`memcmp` on values known to be interned (a comparison against a fixed literal is not an identifier lookup), or interning unbounded-length runtime data.
- **Applies when:** Many repeated comparisons of small immutable keys.
- **Don't apply when:** Strings are mostly unique or mutable, or interning would hold memory longer than acceptable.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-PRF-006: Do peephole optimisation at emission time against the previous instruction, guarded by the position of the last jump target so that no merge crosses a basic-block boundary, and finish with one bounded linear pass over the code.

- **Rationale:** A one-pass compiler gets most of the gain (merged `LOADNIL`s, chained `CONCAT`s, jumps threaded to their final target) without an IR. The `lasttarget` guard keeps the rewrites correct, because an instruction that is a jump target must never merge with the one before it.
- **Evidence:**
  - `lcode.c:111-123`: `previousinstruction` returns an invalid instruction "if there may be a jump target between the current instruction and the previous one".
  - `lcode.c:132-148`: `luaK_nil` merges with a previous compatible `LOADNIL`.
  - `lcode.c:229-237`: `luaK_getlabel` marks a jump target "to avoid wrong optimizations"; `lcode.c:945-948`: `code_loadbool` marks one too.
  - `lcode.c:1772-1786`: consecutive `CONCAT`s merged through `previousinstruction`.
  - `lcode.c:1916-1932`: `finaltarget` follows jump chains with a 100-step cap "to avoid infinite loops"; the final pass follows.
- **Check:** Any optimisation that rewrites or merges with an earlier instruction consults the last-jump-target marker. A violation is a merge that can absorb an instruction some jump lands on.
- **Applies when:** Writing a single-pass code generator with no separate optimisation IR.
- **Don't apply when:** An IR with real basic blocks exists; optimise there.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-PRF-007: Fold constants at compile time only when the result is guaranteed identical to what run time would produce: skip operations that could raise an error, and results that are NaN or zero.

- **Rationale:** Folding must not change behaviour. An error that would happen at run time, possibly inside `pcall`, must not become a compile error or vanish, and NaN and `-0.0` would not survive the constant table and its deduplication unchanged.
- **Evidence:**
  - `lcode.c:1395-1412`: `validop`: "Return false if folding can raise an error" (bitwise operands not convertible to integers, division by zero).
  - `lcode.c:1429-1432`: "folds neither NaN nor 0.0 (to avoid problems with -0.0)".
  - `lcode.c:1543-1557`: avoids rewriting `exp - 0` as `exp + -0`, "because (-0.0 - 0) is -0.0, while (-0.0 + 0) is +0.0".
- **Check:** In a constant folder, list each folded operation and ask whether it can trap, depend on run-time state, or produce a value the constant pool cannot represent exactly. A violation is folding that changes when or whether an error occurs, or what value results.
- **Applies when:** Writing compilers, query planners or expression simplifiers.
- **Don't apply when:** The language deliberately defines different compile-time evaluation semantics (for example `constexpr` errors).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## DOC: Comments and documentation

### LUA-DOC-001: Open every source and header file with the same banner, `$Id: <file> $`, one line saying what the file is, and "See Copyright Notice in lua.h", and keep the licence text in exactly one file.

- **Rationale:** Each file names itself and its role in two lines. The licence lives in one place and is
  not copied into every file, so it cannot drift.
- **Evidence:**
  - `lvm.c:1-5`: `$Id: lvm.c $` / "Lua virtual machine" / "See Copyright Notice in lua.h" (VM).
  - `lgc.c:1-5`: the same shape, "Garbage Collector" (memory/GC).
  - `lparser.c:1-5`: "Lua Parser" (compiler).
  - `lapi.c:1-5`, `lauxlib.c:1-5`, `lapi.h:1-5`, `luaconf.h:1-5`, `lprefix.h:1-5`: the same shape (C API, configuration).
  - `lbaselib.c:1-5` "Basic library", `ltablib.c:1-5`, `lmathlib.c:1-5`, `liolib.c:1-5`, `lutf8lib.c:1-5` (libraries).
  - `loadlib.c:1-9`: the same block, with an extra paragraph after it on the platform variants; the template allows a longer description below the three fixed lines.
  - `ltests.c:1-5`, `ltests.h:1-5`: the test module follows it too; the Lua test scripts use the Lua-comment form (`testes/api.lua:1-2`, `-- $Id: testes/api.lua $` / "See Copyright Notice in file lua.h").
  - `lua.h:1-6` and `lua.h:523-544`: the one exception by design. `lua.h` says "See Copyright Notice at the end of this file" and holds the only copy of the licence text.
- **Check:** The first comment of each file matches the template. All 63 `.c`/`.h` files at this commit
  do, apart from `lua.h` (holds the licence) and `onelua.c` (an amalgamation wrapper with no `$Id`). A
  violation is a missing or reworded banner, a missing purpose line, or a licence body copied into a
  second file.
- **Applies when:** Any multi-file project that keeps its licence in one place.
- **Don't apply when:** A licence or company policy requires a full notice in each file (an SPDX line
  can then replace the pointer line).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-DOC-002: Write only `/* */` comments, and put a `/* ** ... */` block above each non-trivial function that states its contract (inputs, outputs and return values, stack layout before and after, hidden constraints), naming identifiers in 'single quotes' and other functions by name.

- **Rationale:** The contract sits beside the code, not in separate documentation. Stack diagrams and
  spelled-out return values let a reader check a function without tracing its callers; the quotes mark
  which words are identifiers. Block comments also record what the code cannot show: GC hazards,
  compiler bugs, overflow reasoning. `/* */` keeps C89 compatibility.
- **Evidence:**
  - `lvm.c:203-214`: `forprep` gives the stack layout "Before execution" and "after preparation", and what the return value means (VM).
  - `ltm.c:249-258`: an ASCII diagram of the stack before and after, plus the stack-overflow caveat (VM).
  - `ldo.c:691-698`: `luaD_precall` says where `func` and the arguments are and what it returns in each case (VM).
  - `ldo.c:772-787`: `finishpcallk` names its collaborators ('lua_pcallk', 'finishCcall', 'luaF_close', 'precover') and why repeated runs are safe (VM).
  - `lvm.c:84-90`: "do not modify 'result' and return 0" (VM).
  - `llex.c:276-281`: `skip_sep` spells out all three return values (compiler).
  - `lparser.c:589-596`: `closegoto` names parameters 'g', 'label', 'bup' (compiler).
  - `lcode.c:53-56`: "fills 'v' with its value and returns 1. Otherwise, returns 0." (compiler).
  - `lcode.c:1890-1896`: `luaK_setlist`, each parameter described (compiler).
  - `lundump.c:135-141`: `loadString`, the GC ordering constraint (compiler/loader).
  - `ldump.c:134-142`: `dumpString`, the encoding and why `size+1` cannot overflow.
  - `ltable.c:684-698`: `luaH_resize`, the allocation order and failure behaviour (memory).
  - `lapi.c:41-44`, `lapi.c:54-58`: contracts for `isvalid` and `index2value`, quoting 'nilvalue' (C API).
  - `lauxlib.c:43-47`: `findfield`, "'objidx' must be an absolute index", return value stated (C API).
  - `lua.c:77-83`: why `laction` only sets a hook (stand-alone interpreter).
  - `liolib.c:226-230`: "The 'volatile' avoids a bug in some versions of the Clang compiler" (libraries).
  - `lmathlib.c:141-145`: why `modf` is not used (libraries).
  - `ldblib.c:107-115`: why `getthread` stops the collector (libraries).
  - `ltablib.c:290-300`: `partition` gives precondition, postcondition and loop invariant (libraries).
  - Trailing comments say why or what a slot holds, not what the line does: `lapi.c:136` "stack already checked by previous 'api_check'", `lapi.c:201`, `lapi.c:429` "previous call may reallocate the stack", `lua.c:166` "to be available to 'laction'", `lbaselib.c:288-291` (one comment per pushed slot), `loadlib.c:660-665` (`/* stack: ... */` diagrams).
  - No line in any `.c`/`.h` file starts a `//` comment (searched the whole tree).
- **Check:** Functions longer than a few lines, or with stack, ownership or return-value subtleties, have
  a leading `/* ** */` block; identifiers in comments are quoted. Runs of push/pop calls carry per-line
  slot comments. A violation is a `//` comment, a complex or exported function with no contract, a
  comment that only restates the name, or an unexplained workaround (`volatile`, an odd cast). Lua leaves
  trivial wrappers uncommented (`lmathlib.c:42-45`, `math_sin`); that is not a violation.
- **Applies when:** Code is read far more often than written and internals have no separate
  documentation; essential where functions have implicit stack or state effects.
- **Don't apply when:** The language or toolchain has a doc-comment convention (docstrings, Javadoc);
  keep the content, use that form. Trivial accessors whose name is their contract.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language (the `/* */`-only half is C-specific)

### LUA-DOC-003: Group related functions and macros into sections opened by a `{======` comment with a title and closed by a matching `}======` comment.

- **Rationale:** Long files get a navigable outline that a text search finds, and the matching braces
  let an editor's brace matching jump from a section's start to its end.
- **Evidence:**
  - `ldo.c:54-58` / `ldo.c:152`: "Error-recovery functions"; `ldo.c:155-159` / `ldo.c:413`: "Stack reallocation" (VM).
  - `lvm.c:924-932` / `lvm.c:1095`: the arithmetic macros, with a note on where they may be used; `lvm.c:1098-1102` / `lvm.c:1979`: "Function 'luaV_execute': main interpreter loop" (VM).
  - `ldebug.c:426-430` / `ldebug.c:675`: "Symbolic Execution".
  - `lgc.c:1096-1098` "Generational Collector" (the previous section closes at `lgc.c:1092`); `lgc.c` has seven balanced sections (memory/GC).
  - `lparser.c:854-858`: "GRAMMAR RULES", with nested sections inside it (opens at 855, 910, 1192, 1416; closes at 1058, 1411, 2144, 2146) (compiler).
  - `lua.h:385-389` / `lua.h:427`: "some useful macros"; `lauxlib.h:179-183` / `lauxlib.h:220`: "Generic Buffer manipulation"; `lauxlib.c:31-35` / `lauxlib.c:162`: "Traceback" (C API).
  - `luaconf.h:32-37` / `luaconf.h:102`: "System Configuration".
  - `lbaselib.c:361-365` / `lbaselib.c:409`; `ltablib.c:228-234` / `ltablib.c:409` "Quicksort"; `lstrlib.c:349-353` / `lstrlib.c:995` "PATTERN MATCHING"; `lua.c:407-411` / `lua.c:715` "REPL" (libraries, interpreter).
  - `ltests.c:162-166` / `ltests.c:288`: "Controlled version for realloc" (tests).
  - Counting openers and closers per file, every file balances except `loslib.c`, which has one stray closer at `loslib.c:433` after the "Time/Date operations" section already closed at `loslib.c:390`.
- **Check:** In files of a few hundred lines or more with several concerns, sections are marked; every
  `{======` has one matching `}======`, and nesting is allowed. A violation is an unbalanced marker
  (worse than none, as brace matching then lies) or a long multi-concern file with no grouping.
- **Applies when:** Source files are long and hold several sub-areas.
- **Don't apply when:** Files are already small and single-purpose, or the team uses editor folding
  regions instead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-DOC-004: Give a condition whose meaning is not obvious a trailing comment phrased as the question it asks (`/* no tag method? */`), and give the matching `else` the answer.

- **Rationale:** Tag tests, bit tests and sentinel comparisons are terse. The question states in plain
  words what the test is meant to ask, so a reader can check the code against it.
- **Evidence:**
  - `lvm.c:93`: `if (!cvt2num(obj))  /* is object not a string? */`; `lvm.c:128`: `/* not an integral value? */` (VM).
  - `ldo.c:116` and `ldo.c:120`: `/* thread has an error handler? */` ... `else {  /* thread has no error handler */`, the question-and-answer pair (VM).
  - `ltm.c:63`: `if (notm(tm)) {  /* no tag method? */` (VM).
  - `lstate.c:262`: `/* closing a partially built state? */`; `lfunc.c:75`: `/* thread not in list of threads with upvalues? */`.
  - `lgc.c:249`: `if (keepinvariant(g)) {  /* must keep invariant? */`; 42 such `if` lines in `lgc.c` (memory/GC).
  - `lparser.c:132`: `/* all in the same line? */`; 55 such lines in `lparser.c`, 28 in `lcode.c` (compiler).
  - `lapi.c:115`: `/* stack large enough? */` (C API).
  - `lauxlib.c:53`: `/* found object? */`; `lstrlib.c:174`: `/* arithmetic overflow? */` (libraries).
- **Check:** Look at conditions on encoded representations (tags, bits, sentinels, state flags). Each
  carries a `/* ...? */` comment unless it reads plainly from its names. A violation is a terse
  non-obvious test with no comment, or a comment that restates the expression instead of its meaning.
- **Applies when:** Conditions test encoded representations whose names do not say what is being asked.
- **Don't apply when:** The condition is already self-describing (`if (count == 0)`).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-DOC-005: Mark every statement that exists only to silence a compiler warning with a comment saying so (`/* to avoid warnings */`).

- **Rationale:** A reader can tell code kept on purpose (a `return` after a no-return call, a dummy
  initialiser, a `break` that cannot be reached) from logic that matters, so no one deletes it as dead
  code or mistakes it for a real path.
- **Evidence:**
  - `lvm.c:323`: `return 0;  /* to avoid warnings */`; `ltm.c:206`: the same (VM).
  - `ltm.c:161`: `/* calls never return, but to avoid warnings: *//* FALLTHROUGH */` (VM).
  - `ldebug.c:617`: `TMS tm = (TMS)0;  /* (initial value avoids warnings) */`; `ldebug.c:729`, `ldebug.c:769`: `const char *name = NULL;  /* to avoid warnings */`.
  - `llex.c:309`, `llex.c:410`: `break;  /* to avoid warnings */`; `lparser.c:1169`: `return;  /* to avoid warnings */` (compiler).
  - `lapi.c:1271`: `return 0;  /* to avoid warnings */`; `lapi.c:1402`: `TValue *val = NULL;  /* to avoid warnings */` (C API).
  - `ltable.c:899`: `cast(void, done);  /* to avoid warnings */`; `lmem.h:24-29` explains that `luaM_testsize` is written oddly to avoid a warning (memory).
  - `lbaselib.c:101`, `lstrlib.c:1557`: dummy initialisers with the same comment (libraries).
  - `ltests.c:1450-1451`: `return 1;  /* to avoid warnings */` after `longjmp` (tests).
- **Check:** Look for unreachable returns or breaks after no-return calls, dummy initialisers and
  `(void)` casts. Each has a comment saying it is there for the compiler. A violation is such a statement
  with no comment.
- **Applies when:** Code is built with strict warnings on many compilers.
- **Don't apply when:** never; the comment costs nothing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### LUA-DOC-006: State each data structure's central invariant in a block comment where the structure is defined, and give struct fields trailing comments saying what they hold, naming the array an index refers to.

- **Rationale:** The invariant is what every function touching the structure must keep; written once at
  the definition, it is the yardstick for every change. Field comments are the only record of which of
  several integer fields indexes which array.
- **Evidence:**
  - `lgc.h:17-29`: the tri-colour rule, "The main invariant of the garbage collector ... is that a black object can never point to a white one" (memory/GC).
  - `lgc.h:125-160`: the generational age rules and which ages may point to which (memory/GC).
  - `ltable.c:13-24`: "A main invariant of these tables is that, if an element is not in its main position ..., then the colliding element is in its own main position" (memory/tables).
  - `ltable.h:95-110`: the array-part layout as an ASCII diagram, with "All accesses to 't->array' should be through the macros" (memory/tables).
  - `lobject.h:745-751`: why `Node` splits the key fields (layout reason at the definition).
  - `lstate.h:327-345`: `global_State` fields commented ("function to reallocate memory", "bytes counted but not yet allocated"); `lstate.h:285-300`: `lua_State` fields ("first free slot in the stack", "current error recover point") (VM/state).
  - `llex.h:64-80`: each `LexState` field; `lparser.h:166-186`: each `FuncState` field, e.g. "index of first local var (in Dyndata array)", "number of elements in 'k'"; `lparser.c:49-57`: `BlockCnt` (compiler).
  - `lundump.c:36-42`, `ldump.c:28-35`: loader and dumper state fields.
  - `lauxlib.h:185-193`: `luaL_Buffer` fields (C API).
- **Check:** Each core structure has a comment stating what must always hold, and struct fields whose
  meaning is not plain from type and name have a trailing comment; an integer index names its target
  array. Lua leaves self-evident fields bare (`lua_State *L` at `llex.h:71`, `ZIO *Z` at `lundump.c:36`,
  `int strip` at `ldump.c:31`), so "every field" means every field that needs it. A violation is a
  complex structure whose invariant is only implied by the code, or an uncommented index field.
- **Applies when:** Non-trivial data structures, and structs with several integer indices or counts into
  different arrays.
- **Don't apply when:** Plain records, or the type system already distinguishes the index spaces
  (newtype wrappers).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-DOC-007: In the comment above non-obvious code, name the simpler approach that was rejected and say why.

- **Rationale:** A maintainer who sees only the clever version may "simplify" it back to the obvious
  one. Naming the alternative and the reason stops that.
- **Evidence:**
  - `ltable.c:684-698`: "(We could reallocate the array part, but we still would need to move the elements ...)".
  - `ltable.c:1081-1087`: "This function could be just this: ... However, it optimizes the common case created by constructors".
  - `lgc.c:459-469`: "(It could put all old objects in the list and leave all the work to 'correctgraylist', but it is more efficient to avoid adding elements that will be removed.)".
  - `lmem.h:20-30`: why `luaM_testsize` uses the `+1` trick, which compiler warning it avoids and which optimisation it gives up.
- **Check:** Implementations that are more complex than the obvious version carry a comment naming the
  obvious version and why it was not used. A violation is a clever construct with no justification.
- **Applies when:** Performance-motivated or subtle code.
- **Don't apply when:** Straightforward code.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-DOC-008: Open each grammar function in a hand-written parser with a comment giving the production it implements, in EBNF-like notation.

- **Rationale:** The parser documents its own grammar, and a reader can check each function against the
  production it claims to implement.
- **Evidence:**
  - `lparser.c:878`: `/* statlist -> { stat [';'] } */`.
  - `lparser.c:890`: `/* fieldsel -> ['.' | ':'] NAME */`.
  - `lparser.c:1031-1032`: `constructor`, with the helper production `sep -> ',' | ';'`.
  - `lparser.c:1068`: `parlist`; `lparser.c:1199`: `primaryexp`; `lparser.c:1221-1222`: `suffixedexp`.
  - `lparser.c:1587`: `whilestat`; `lparser.c:1771`: `ifstat`; `lparser.c:1822`: `localstat`.
  - 32 such production comments in `lparser.c`.
- **Check:** Every function that parses a non-terminal has its production as the first comment of its
  body. A violation is a missing production, or one that no longer matches the code.
- **Applies when:** Writing a hand-written recursive-descent parser.
- **Don't apply when:** The parser is generated from a grammar file, which is then the source of truth.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### LUA-TST-001: Build the test variant from the unchanged sources by injecting one user header through a hook in the public header (`-DLUA_USER_H='"ltests.h"'`), never by keeping test-only edits in the core.

- **Rationale:** The tested code is the shipped code. One compiler flag turns on assertions, the
  checking allocator, smaller limits, lock checks and the `T` library; test machinery stays in its own
  files and compiles only on request.
- **Evidence:**
  - `lua.h:146-151`: "generic extra include file", `#if defined(LUA_USER_H)` / `#include LUA_USER_H`.
  - `makefile:66-69`: "Test mode: Add test library, turn on asserts, redefine several constants ("to give some bugs a chance"), track memory use", with `TESTS= -DLUA_USER_H='"ltests.h"' -Og -g` (commented out by default).
  - `ltests.h:20` `#define LUA_DEBUG`; `ltests.h:24` `#define LUAI_ASSERT`.
  - `ltests.c:42`: the whole test module is inside `#if defined(LUA_DEBUG)`, so `ltests.o` can sit in `CORE_O` (`makefile:100`) and is empty in a normal build; `makefile:145`: every object depends on `ltests.h`.
  - `onelua.c:123-126`: the amalgamation includes `ltests.c` only under `LUA_DEBUG`.
  - The one header reaches every area: `lapi.h:18` (`api_check` falls back to `lua_assert` "for testing", C API), `ltests.h:128-129` (installs `debug_realloc` as the allocator, memory), `ltests.h:40` / `lvm.c:39` (VM dispatch), `ltests.h:44` / `lmathlib.c:303` (libraries), `ltests.h:117-118` (lock hooks used across lapi.c, ldo.c, ldump.c).
- **Check:** Find how the instrumented variant is built. It should be one compile-time switch over
  unchanged sources, with override points (`#if !defined(X)`, empty default macros) in the core. A
  violation is a forked test copy of source files, a test build that needs source edits, or `#ifdef TEST`
  blocks with inline test logic scattered through the core.
- **Applies when:** A library needs a heavily instrumented build alongside its release build.
- **Don't apply when:** The instrumentation must be loaded at run time, for example into a running
  service; or tests only exercise the public interface.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### LUA-TST-002: In the test build, shrink buffers, caches and limits to tiny values "to give some bugs a chance", and make every such constant overridable with `#if !defined`.

- **Rationale:** At tiny sizes, growth, overflow, rehash and boundary paths run constantly in ordinary
  tests; at production sizes they would almost never run.
- **Evidence:**
  - `ltests.h:138-148`: "change some sizes to give some bugs a chance", then `LUAL_BUFFERSIZE 23`, `MINSTRTABSIZE 2`, `MAXIWTHABS 3`, `STRCACHE_N 23`, `STRCACHE_M 5`, `MAXINDEXRK 1`.
  - `ltests.h:151-155`: `LUAI_MAXSTACK 68000`, "to make stack-overflow tests run faster"; `ltests.h:159-160`: `LUAI_MAXCCALLS 180` (default 200 at `ldo.h:63`).
  - Override points across areas: `lstring.c:36` `#if !defined(MINSTRTABSIZE)` (default 128) and `lstate.h:150` `#if !defined(STRCACHE_N)` (memory/strings); `ldebug.h:34` `#if !defined(MAXIWTHABS)` and `lopcodes.h:201` `#if !defined(MAXINDEXRK)  /* (for debugging only) */` (compiler); `ldo.c:170` `#if !defined(LUAI_MAXSTACK)` and `ldo.h:62` `#if !defined(LUAI_MAXCCALLS)` (VM); `LUAL_BUFFERSIZE` is the auxiliary buffer size from `luaconf.h:724`, `#undef`'d and replaced at `ltests.h:140-141` (C API/libraries).
- **Check:** List the capacity constants (initial buffer sizes, table minimums, cache sizes, depth
  limits). Each is overridable at build time, and the test configuration sets it near its minimum. A
  violation is a hard-coded size whose growth path ordinary tests never reach.
- **Applies when:** The code has growth or overflow paths controlled by tuning constants.
- **Don't apply when:** The constant is part of a file format or ABI, so changing it breaks
  compatibility instead of exercising a path.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-TST-003: In the test build, turn off optional optimisations and platform shortcuts so that the portable fallback paths are the ones tested.

- **Rationale:** The release build takes the fast or native path on the developer's machine, so the
  fallback would otherwise never be compiled or run.
- **Evidence:**
  - `ltests.h:39-40`: "get a chance to test code without jump tables", `LUA_USE_JUMPTABLE 0`; the switch is `lvm.c:39-43`, used at `lvm.c:1211`.
  - `ltests.h:47-48`: "test stack reallocation without strict address use", `LUAI_STRICT_ADDRESS 0`; the switch is `ldo.c:232-236`.
  - `ltests.h:163-165`: "force Lua to use its own implementations", `#undef lua_strx2number` / `lua_number2strx`; the fallbacks are `lobject.c:220` and `lstrlib.c:1005`.
  - `ltests.h:43-44`: `LUA_RAND32`; `lmathlib.c:300-303` says it forces the 32-bit generator "(mainly for testing)".
- **Check:** For every compile-time choice between a fast or native path and a portable one, some test
  configuration selects the portable one. A violation is a fallback implementation that no test build
  ever compiles.
- **Applies when:** The code has alternative implementations chosen by platform or configuration macro.
- **Don't apply when:** The alternative cannot run on the test platform at all.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-004: Provide compile-time stress modes, as macros that are no-ops by default, that force the rare event at every opportunity: reallocate the stack at every stack check, run a full collection at every GC check, fail the first try of every allocation.

- **Rationale:** Bugs where a pointer is held across a reallocation or collection show up only when that
  event happens at exactly that point. Forcing it everywhere turns rare bugs into deterministic ones,
  and the code is written to survive it (re-fetching pointers after any call that may move them).
- **Evidence:**
  - `makefile:44-53`: documents `-DLUAI_ASSERT`, `-DHARDSTACKTESTS`, `-DHARDMEMTESTS`, `-DEMERGENCYGCTESTS`, `-DEXTERNMEMCHECK`, `-DMAXINDEXRK=k`.
  - `ldo.h:17-33`: `condmovestack` "is used in heavy tests to force a stack reallocation at every check"; `((void)0)` unless `HARDSTACKTESTS`; wired into every `luaD_checkstackaux` at `ldo.h:35-38`, and into stack shrinking at `ldo.c:409` "(change only for debugging)" (VM).
  - `lgc.h:219-236`: `condchangemem` forces "a full GC cycle on every opportunity" under `HARDMEMTESTS`, hooked into `luaC_condGC`; `luaC_checkGC` (`lgc.h:239`) runs it from the C API (`lapi.c:428`), the lexer (`llex.c:146`) and the VM (`lvm.c:1185`) (memory/GC, C API, compiler, VM).
  - `ltable.c:913-914`: "for debugging only: any new key may force an emergency collection", `condchangemem(..., 1)` (memory/tables).
  - `lmem.c:62-76`: under `EMERGENCYGCTESTS`, `firsttry` fails every first allocation so each one runs the emergency-GC retry (memory).
  - `lvm.c:1237-1238`: "for tests, invalidate top for instructions not expecting it", done inside a `lua_assert` so it exists only in assertion builds (VM).
  - `lapi.c:428-429`: `luaC_checkGC(L);` then `o = index2value(L, idx);  /* previous call may reallocate the stack */`, the habit these modes enforce.
  - Test-only code that stays in the core says so: `ltm.c:34` "these last cases are used for tests only", `lopcodes.h:433-437` `luaP_isOT` "Used only for tests", `lopcodes.h:201` "(for debugging only)".
- **Check:** For each place that can move or free memory behind the caller's back (reallocation, GC,
  cache eviction), look for a debug switch that triggers it every time the check point is reached, and
  for a label on any test-only code left in the core. A violation is a "may relocate" path that tests
  reach only by chance, or unlabelled test-only code.
- **Applies when:** The code holds raw pointers into storage that can move or be collected.
- **Don't apply when:** No storage moves, or the runtime already handles relocation safely.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### LUA-TST-005: Plug a checking allocator in through the library's own allocator hook: guard bytes after each block, poison fill on allocation and free, a size check on every free, and an exit check that every block was freed.

- **Rationale:** Overruns, wrong-size frees and use of uninitialised or freed memory are caught at the
  next free, and any leak across the whole suite fails the run, with no external tool. Using the public
  `lua_Alloc` interface means the core needs no change.
- **Evidence:**
  - `ltests.c:168-191`: `MARK 0x55`, a `memHeader` holding size and type, `MARKSIZE 16` guard bytes and `fillmem` poisoning.
  - `ltests.c:199-211`: `freeblock` checks every guard byte, then poisons the block before `free`.
  - `ltests.c:229`: `lua_assert(oldsize == block->d.size)`, the caller must pass the right old size.
  - `ltests.c:271-272`: the new part of a block is initialised "with something weird".
  - `ltests.h:128-129`: the test `luaL_newstate` installs `debug_realloc`; `ltests.c:2291` asserts it is in use.
  - `ltests.c:179-191`: `EXTERNMEMCHECK` turns guards and poisoning off when valgrind does the job.
  - `ltests.c:2276-2279`: `checkfinalmem` asserts `numblocks == 0` and `total == 0`; `ltests.c:2290`: registered with `atexit` when the test library opens.
  - `ltests.c:72-73`: `badexit` zeroes the counters "to avoid assertion failures when exiting", so a run that already failed does not add a misleading leak report.
- **Check:** Look for a debug allocator, plugged in through the same interface embedders use, that
  records sizes, guards block ends, poisons memory, checks on free and asserts a zero balance at exit. A
  violation is reliance on external sanitizers alone, or hard-coded `malloc`/`free` that leaves no place
  to insert a checking allocator.
- **Applies when:** The code does its own memory management through an allocator abstraction.
- **Don't apply when:** A managed language; or ASan or the platform allocator's debug mode always runs
  in CI; or the process deliberately leaks at exit for speed and documents it.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### LUA-TST-006: Make the test allocator fail on demand in several modes (next allocation, after N allocations, above a byte limit, by a scripted per-allocation history), and test out-of-memory handling by raising the budget step by step from zero until the operation succeeds, requiring every failed attempt to end in a clean memory error.

- **Rationale:** Out-of-memory handling is the least exercised code in a C library. The sweep fails each
  allocation of an operation once, in turn, so every OOM site is covered without listing them; any error
  other than a memory error, or a crash, is a bug.
- **Evidence:**
  - `ltests.c:235-238`: `failnext` fakes a single failure; `ltests.c:239-250`: `failhist` reads one character per allocation (`'f'` fails, `'g'` forces a GC step).
  - `ltests.c:251-255`: `countlimit` fails after N allocations; `ltests.c:256-257`: `memlimit` fails above a byte total; `ltests.c:218-221`: initial limit from the `MEMLIMIT` environment variable.
  - `ltests.c:2260-2263`: exposed as `T.totalmem`, `T.alloccount`, `T.allocfailnext`, `T.allocfailhist`.
  - `testes/memerr.lua:67-91`: `testbytes` raises a byte limit in steps of 7 "so that we get memory errors in all allocations of a given task".
  - `testes/memerr.lua:93-116`: `testalloc` raises the allocation count one by one.
  - `testes/memerr.lua:84-86`: a non-memory error is re-raised (`if b ~= "OK" and b ~= MEMERRMSG then error(a, 0)`).
  - `testes/memerr.lua:126-317`: the sweep is applied to about twenty operations (calls, state creation, tables, strings, coroutines, `load`, closures, finalizers).
  - `testes/memerr.lua:323-339`: the same idea with `failhist`, one more allocation allowed each round (`hist = "." .. hist`).
  - `testes/memerr.lua:374`: `T.allocfailhist("gf.")` forces a GC and then an emergency collection exactly while an error message is built.
- **Check:** For each operation that allocates, look for a test that injects failure at every allocation
  index in turn and checks both the error class and that the state stays usable. A violation is an
  OOM path tested only with "allocate something huge", or at one arbitrary point, or not at all.
- **Applies when:** The code must survive allocation failure and its operations are deterministic.
- **Don't apply when:** The platform aborts on OOM and the project explicitly does not handle it, or the
  number of allocations varies between runs (threads, timing).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-007: Assert exact allocation counts for operations, including zero for operations that are meant not to allocate.

- **Rationale:** When an allocation-avoiding optimisation stops working, behaviour stays the same and no
  ordinary test notices. Exact counts make the optimisation itself a tested property.
- **Evidence:**
  - `testes/memerr.lua:127`: `assert(b.res == 10 and b.aloc == 0)`, a function call allocates nothing.
  - `testes/memerr.lua:152`: `assert(b.aloc == 3)   -- new table uses three memory blocks`.
  - `testes/memerr.lua:157`: "no memory needed for this case" (optimised vararg table).
  - `testes/gc.lua:641-649`: per-type counts before and after, `T.totalmem("table") == t + 4`.
  - `ltests.c:282`: the checking allocator counts objects per type; `ltests.c:950-956`: `T.totalmem(typename)` returns that count.
- **Check:** Where the design claims "no allocation" or "N blocks", look for a test that asserts the
  number. A violation is an allocation claim with no test.
- **Applies when:** Allocation behaviour is part of the design contract.
- **Don't apply when:** Counts depend on the platform allocator or on GC timing the test cannot pin down.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-008: Test cleanup paths that must not fail (collection, finalizer dispatch, closing a state) with an allocation budget of zero, and assert that they skip optional work instead of failing.

- **Rationale:** Cleanup often runs because memory is short; if it needs memory itself the failure
  cascades. Lua's tests assert that these paths just skip shrinking or postpone finalizers.
- **Evidence:**
  - `testes/gc.lua:726-736`: `T.resetCI()`, `T.alloccount(0)`, then `collectgarbage()` "will not call finalizer", and the next collection does.
  - `testes/gc.lua:738-748`: the same with `T.reallocstack(0)` (no spare stack slots).
  - `testes/api.lua:1313-1318`: "closing state with no extra memory".
  - `testes/api.lua:1320-1348`: "garbage collection with no extra memory": stack and string table "could not be reallocated, so they kept their sizes (without errors)".
  - `testes/api.lua:1302-1304`: `lua_checkstack` returns false instead of raising when the stack cannot grow.
- **Check:** List the operations documented as never failing. Each has a test that runs it under a zero
  allocation budget, asserts success, and then checks the deferred work happens later. A violation is
  cleanup code that allocates without handling failure.
- **Applies when:** Cleanup or shutdown code may need memory.
- **Don't apply when:** Cleanup cannot allocate by construction, and that is checked elsewhere.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-009: Expose internals to test scripts through a debug-only library (`T`) registered automatically in the test build, and make every white-box test check for it, skip itself when it is absent and report the skip.

- **Rationale:** White-box tests (GC colour and age, table layout, string table, stack depth, bytecode)
  are written in the same scripting language as black-box tests, with no separate C test binary. The
  same suite still runs on a stock interpreter, and skipped coverage is reported rather than hidden.
- **Evidence:**
  - `ltests.h:130-133`: `luai_openlibs` also calls `luaL_requiref(L, "T", luaB_opentests, 1)`.
  - `ltests.c:2217-2273`: the `tests_funcs` table (`checkmemory`, `gccolor`, `gcage`, `gcstate`, `querytab`, `querystr`, `stacklevel`, `listcode`, `totalmem`, ...).
  - `ltests.c:2282-2295`: `luaB_opentests` also installs the test panic and warning handlers.
  - Uses: `testes/nextvar.lua:17` `T.querytab(t)`; `testes/cstack.lua:158` `T.stacklevel()`.
  - Guards: `testes/api.lua:4-6` `if T==nil then (Message or print)('\n >>> testC not active: skipping API tests <<<\n') return end`; the same at `testes/memerr.lua:10`, `testes/coroutine.lua:602`, `testes/coroutine.lua:1065`, `testes/errors.lua:92`, `testes/gc.lua:400`, `testes/code.lua:6-8`.
  - `testes/gengc.lua:20`: inline form for one assertion, `assert(not T or T.gcage(U) == "old")`.
  - `testes/all.lua:76-83`: `Message` collects skipped items; `testes/all.lua:203-206` emits them as one `#tests not performed` warning.
  - `testes/all.lua:44-45`: user test runs (`_U`) set `T = nil` to force the portable subset.
- **Check:** Look for a test-only module, compiled only in the test build, that gives the test language
  read access and narrow control over internals; every test using it is guarded and reports why it
  skipped through a shared channel. A violation is internals made public in the release API for tests,
  or a white-box test that crashes or silently passes on a release build.
- **Applies when:** The system embeds a scripting language or has a natural test DSL, and the suite runs
  against more than one build flavour.
- **Don't apply when:** There is no in-process scripting layer (ordinary unit-test access to internals
  does the job), or the suite only ever runs in the instrumented build.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-010: Drive the C API from test scripts through a small interpreted command language (`T.testC`) whose commands map one-to-one onto API calls.

- **Rationale:** Hundreds of precise C API call sequences (stack shapes, error status, yields with
  continuations) can be written inline in Lua tests without compiling a C function for each case.
- **Evidence:**
  - `ltests.c:1515-1520`: "function to test the API with C. It interprets a kind of assembler language with calls to the API, so the test can be driven by Lua code".
  - `ltests.c:1644-2047`: `runC`, with 99 `EQ("name")` branches, one per API operation.
  - `ltests.c:2074`: `Cfunck` runs a continuation script, so yields across C are testable; `ltests.c:2102`: `Chook` runs a script as a C hook.
  - `testes/api.lua:61`: `pack(T.testC("settop 5; return *", 2, 3))`; `testes/coroutine.lua:739-742`: thread reuse written as a script with `#` comments.
  - `testes/errors.lua:108-109`: a regression for traceback stack space written as a `testC` script.
- **Check:** For an API with many call-sequence-dependent behaviours, look for a scripted or
  table-driven way to express call sequences in tests. A violation is a stateful C API covered only by a
  few hand-written C harnesses.
- **Applies when:** A stateful, low-level API is best tested by call sequences.
- **Don't apply when:** The API is small or stateless enough for direct unit tests.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-011: Provide a test hook that steps an internal state machine to a named state, so tests can open narrow timing windows deterministically and then assert on internal state.

- **Rationale:** GC barrier bugs appear only in particular phases. Stepping the collector straight to
  "enteratomic" or "sweepallgc" makes those windows reproducible.
- **Evidence:**
  - `ltests.c:1048-1074`: `statenames`, and `gc_state` runs the collector until it reaches the named state, asserting it got there (`ltests.c:1070`).
  - `testes/gc.lua:297-304`: `T.gcstate("propagate")`, `"enteratomic"`, `"pause"`, reproducing "bug since 5.3: all-weak tables are not being revisited".
  - `testes/gc.lua:592-598`: steps to `sweepallgc`, checks colours, triggers the barrier, checks the colour is now `gray`.
  - `testes/api.lua:814-815`: the uservalue barrier tested at `enteratomic` with `T.gccolor(b) == "black"`.
- **Check:** Where behaviour depends on the phase of an incremental or background process, look for a
  hook to force each phase and an accessor to observe it. A violation is phase-dependent bugs "tested" by
  looping until they happen.
- **Applies when:** The code has incremental, multi-phase or background state machines.
- **Don't apply when:** The process is atomic from the caller's point of view.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-012: In test mode, send every unexpected condition (unprotected error, invalid control message, buffer overflow, unexpected warning) to one `badexit` function that prints and exits with failure.

- **Rationale:** A test run must never "succeed" past an unprotected error or an unplanned warning. One
  exit path also lets the leak check be switched off once a failure is already being reported.
- **Evidence:**
  - `ltests.c:68-75`: `badexit` prints, zeroes the memory counters and calls `exit(EXIT_FAILURE)`.
  - `ltests.c:78-85`: `tpanic` sends unprotected errors to `badexit`.
  - `ltests.c:118`: an invalid control warning; `ltests.c:124`: warning-buffer overflow; `ltests.c:133`: an unhandled stored warning; `ltests.c:140`: an unexpected warning in normal mode.
  - `ltests.c:2285`: the test panic handler is installed whenever the test library opens.
- **Check:** In the test harness, find how unexpected but non-fatal events (warnings, panics, logged
  errors) are treated; they must fail the run through one path. A violation is a harness that lets
  warnings or uncaught errors scroll by.
- **Applies when:** The library can report problems out of band (warnings, logs, panics).
- **Don't apply when:** The warnings are known to be noisy and have not been triaged yet; fix that first.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-013: Make expected diagnostics self-identifying: prefix expected warnings with `#` and expected error text with `@`, and switch the test warning handler between modes with in-band `@` control messages.

- **Rationale:** The harness tells planned diagnostics from real ones by their text alone, and tests can
  capture a warning in `_WARN` and assert on it instead of a reader eyeballing output.
- **Evidence:**
  - `ltests.c:88-97`: the comment documents the modes and the rule: messages starting with `#` are shown, any other message aborts the tests.
  - `ltests.c:104-121`: `@on`, `@off`, `@normal`, `@allow` and `@store` are parsed.
  - `testes/gc.lua:378-381`: `warn("@on"); warn("@store")`, then `string.find(_WARN, "error in __gc")` and `string.match(_WARN, "@(.-)@") == "expected"`.
  - `testes/api.lua:1105`: `error("@expected error in gc")`, between `warn("@off")` at `testes/api.lua:1097` and `warn("@on")` at `testes/api.lua:1115`.
  - `testes/all.lua:208-215`: "(there should be two warnings now)", then two `#`-prefixed warnings and two that `@off` must suppress.
- **Check:** Look for a convention that marks diagnostics as expected, enforced by the harness. A
  violation is tests that print warnings a reader has to recognise as harmless.
- **Applies when:** The code emits warnings or log lines that tests trigger on purpose.
- **Don't apply when:** Diagnostics are already captured through a structured API.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-014: Test panic and unprotected-error paths in a fresh, throw-away state whose panic handler long-jumps back to the test, optionally running a script inside the handler first.

- **Rationale:** A panic normally ends the process. Isolating it in a separate state, with `setjmp` as
  the escape, lets the suite assert what the panic saw, such as the message and thread status.
- **Evidence:**
  - `ltests.c:1438`: `struct Aux { jmp_buf jb; const char *paniccode; lua_State *L; }`; `ltests.c:1443-1452`: `panicback` runs the optional panic script, then `longjmp(b->jb, 1)`.
  - `ltests.c:1454-1480`: `checkpanic` creates a new state, sets the panic handler, runs the code unprotected, moves the message back and closes the state.
  - `testes/api.lua:417-419`: thread status inside panic, a regression for a 5.4.4 bug.
  - `testes/api.lua:433-446`: a memory error plus thread status inside panic; `testes/memerr.lua:26-29`: a memory error in the panic function.
- **Check:** Look for tests of the fatal path that keep the test process alive and assert on what
  happened. A violation is fatal-error handling left untested because "it just aborts".
- **Applies when:** The library has a last-resort handler (panic, abort hook, uncaught-exception hook)
  with logic in it.
- **Don't apply when:** The last-resort path is just `abort()`.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### LUA-TST-015: Check the compiler's output directly: have tests read a disassembly of a function and assert its opcode sequence and constant list, not only the program's result.

- **Rationale:** Code-generation optimisations (constant folding, choosing a K operand, constant reuse)
  leave results unchanged; only checking the emitted code catches a regression in them.
- **Evidence:**
  - `ltests.c:737`: `buildop` formats each instruction by its operand mode; `ltests.c:795-811`: `listcode` returns them as a table; `ltests.c:830-842`: `listk` returns the constant list.
  - `testes/code.lua:91-100`: `check(f, ...)` asserts that `f`'s opcodes match the expected names exactly, with nothing extra.
  - `testes/code.lua:104-108`: `checkR` asserts the result and the opcodes together.
  - `testes/code.lua:39-45`: `checkKlist` asserts the constant table via `T.listk`.
- **Check:** For a compiler or code generator, look for tests that assert on the emitted instructions
  for representative inputs. A violation is optimisations covered only by end-to-end result tests.
- **Applies when:** The project has a compiler, query planner or code generator.
- **Don't apply when:** The output is unstable by design, for example a JIT driven by run-time feedback.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-016: Write test files as plain self-checking scripts: `assert` for every check, a local `checkerr(msg, f, ...)` helper that asserts both failure and the error text, and `print 'OK'` at the end.

- **Rationale:** No framework dependency, so the suite runs on the interpreter it tests; a failing
  `assert` stops at the exact line; checking the message proves the right error happened.
- **Evidence:**
  - `testes/api.lua:20-23`: `local function checkerr (msg, f, ...) local stat, err = pcall(f, ...) assert(not stat and string.find(err, msg)) end`.
  - The helper is redefined per file: `testes/errors.lua:13`, `testes/memerr.lua:5`, `testes/files.lua:23`; as `checkerror` at `testes/strings.lua:14`, `testes/math.lua:64`, `testes/nextvar.lua:8`.
  - `testes/errors.lua:27-30`: `checkmessage` asserts on error-message content.
  - `testes/api.lua:1415`, `testes/coroutine.lua:1274`, `testes/errors.lua:780`, `testes/gc.lua:752`: `print'OK'` at the end.
- **Check:** Each test asserts its expected values and expected error text itself. A violation is a test
  that prints values for manual comparison, or checks only that some error happened.
- **Applies when:** A language or runtime tests itself, or any suite where minimal dependencies matter.
- **Don't apply when:** The project already standardises on a test framework with better reporting.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-017: Run the whole suite from one driver that loads each file through the bytecode dump/undump path, checks the heap between files, asserts the sentinel some files return, and asserts that each file leaves the shared state as it found it.

- **Rationale:** Every test also exercises serialisation of the chunk under test. Heap checks at file
  boundaries pin corruption to one file; return sentinels prove a file ran to its end. All files share
  one interpreter, so a leaked global or unbalanced C stack would make later files pass or fail for
  unrelated reasons.
- **Evidence:**
  - `testes/all.lua:141-157`: "redefine dofile to run files through dump/undump", `string.dump(f, strip)` / `load(b)`. Exceptions: `gc.lua` runs via `loadfile` directly (`testes/all.lua:164-166`) and `strings.lua`, `literals.lua` via the original `dofile` (`testes/all.lua:171-172`).
  - `testes/all.lua:147`: `showmem()` before each file, which calls `T.checkmemory()` (`testes/all.lua:120`).
  - `testes/all.lua:174`: `assert(dofile('attrib.lua') == 27)`; also `testes/all.lua:176`, `testes/all.lua:191`, `testes/all.lua:200`; the files end with the sentinel, e.g. `testes/events.lua:521` `return 12`, `testes/locals.lua:1255` `return 5,f`.
  - `testes/all.lua:231-232`: `assert(Cstack == Cstacklevel(), "should be at the same C-stack level it was when started the tests")`.
  - `testes/all.lua:40-41`: "tests should require debug when needed", `debug = nil`; checked at `testes/all.lua:217-218`.
  - `testes/all.lua:256-270`: erases almost all globals, collects six times, shows memory.
  - Files clean up after themselves: `testes/api.lua:193` `_G.AA, _G.BB = nil`; `testes/errors.lua:476`; `testes/coroutine.lua:1261`; `testes/gc.lua:43-46` "restore original parameters"; `testes/memerr.lua:379-381` restores GC settings.
- **Check:** Look for one driver that runs everything, applies a cross-cutting transform (here,
  serialisation round-trips), runs global checks between units, detects early exit from a unit, and
  verifies shared state after the run; each unit undoes its global changes. A violation is a test file
  that can silently stop half-way, or tests that depend on run order or change global configuration
  without restoring it.
- **Applies when:** The suite is a set of scripts run in one process or interpreter state.
- **Don't apply when:** A framework already isolates tests in fresh processes and reports how many
  completed.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-018: Control slow or non-portable tests with skip flags whose unset default runs everything (`_soft`, `_port`, `_nomsg`), so a missing flag never skips a test.

- **Rationale:** The safe default is full coverage; restricted environments opt out explicitly.
- **Evidence:**
  - `testes/all.lua:21-29`: "true means no test (so an undefined variable does not skip a test) defaults are for Linux; test everything.", each flag `rawget(_G, ...) or false`.
  - `testes/main.lua:6`: `if _port then return end` (shell-dependent tests).
  - `testes/gc.lua:69`, `testes/gc.lua:204`: `if not _port then`.
  - `testes/api.lua:449`, `testes/errors.lua:540`: `if not _soft then`; `testes/api.lua:492`: `local lim = _soft and 500 or 12000` reduces size instead of skipping.
- **Check:** Find the flags that skip or shrink tests; their unset state runs everything. A violation is
  an opt-in flag such as `RUN_SLOW_TESTS=1`, whose absence quietly drops coverage.
- **Applies when:** Some tests are slow, memory-hungry or platform-specific.
- **Don't apply when:** The full suite is cheap and portable everywhere.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-019: Name the release a regression test comes from in a comment next to it (`-- bug in 5.4.6`).

- **Rationale:** Each historical bug stays pinned by a test with a pointer to when it existed, so the test
  is not deleted as redundant.
- **Evidence:**
  - `testes/errors.lua:108`: "stack space for luaL_traceback (bug in 5.4.6)"; `testes/errors.lua:165`: "bug in 5.4.6".
  - `testes/api.lua:417`: "thread status inside panic (bug in 5.4.4)".
  - `testes/coroutine.lua:533`: "bug in 5.4.1"; `testes/coroutine.lua:130`: `"bug" in 5.4.2`.
  - `testes/memerr.lua:345`: "Bug in 5.5.0: __name can be erased and then collected ...".
  - `testes/gc.lua:297`: "bug since 5.3: all-weak tables are not being revisited".
  - 23 test files contain `bug in`, `bug since` or `old bug`.
- **Check:** Regression tests name the bug or release they guard against. A violation is a test for a
  past crash with no comment on why it exists.
- **Applies when:** Fixed bugs get regression tests.
- **Don't apply when:** never; with an issue tracker, cite the issue ID instead of the version.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### LUA-TST-020: Record the suite's run time and warn when it differs from the previous run by more than 5%.

- **Rationale:** Cheap performance-regression detection on every full run, with no benchmark
  infrastructure.
- **Evidence:**
  - `testes/all.lua:241-242`: a separate time file per build flavour, `T and "time-debug.txt" or "time.txt"`.
  - `testes/all.lua:279-285`: "check whether current test time differs more than 5% from last time", `tolerance = 0.05`, a `#`-prefixed (expected) warning.
  - `testes/all.lua:286`: writes the new time.
  - `testes/all.lua:149`: per-file elapsed time printed as the suite runs.
- **Check:** Look for an automatic timing comparison in the normal test run. A violation is no
  performance signal at all outside separate benchmarking.
- **Applies when:** The suite is deterministic enough that its run time means something.
- **Don't apply when:** Tests run on shared CI machines with noisy timing; the warning would be noise.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### LUA-TST-021: In test builds, redefine the lock and unlock hooks as a counter that asserts strict pairing, so every API entry and exit is checked for balanced locking even in a single-threaded build.

- **Rationale:** A missing `lua_unlock` on some error or yield path is invisible without threads. A
  counter that must go 0 to 1 to 0 exposes it on every test run.
- **Evidence:**
  - `ltests.h:117-118`: `#define lua_lock(l) lua_assert((*getlock(l)->plock)++ == 0)` and `lua_unlock` asserts the count returns to 0.
  - `ltests.h:105-116`: the counter lives in `LUA_EXTRASPACE`; `luai_userstateclose` asserts the lock is held exactly once at close, and the thread hooks assert all threads share one lock pointer.
  - `lapi.h:33-34`: the default `lua_lock` is `((void) 0)` unless overridden.
  - The bracketing spans areas: `lapi.c:112` at API entry (59 `lua_lock` sites in `lapi.c`) (C API); `ldo.c:441-443` unlocks around a user hook call (VM); `ldump.c:54-56` and `lzio.c:28-30` unlock around user writer and reader callbacks (compiler/loader); `lstate.c:282`, `ldebug.c:166-174`.
  - `ltests.c:127` and `ltests.c:136`: the test library's own warning handler unlocks and relocks around re-entering the API.
- **Check:** Look for a debug implementation of the locking hooks that asserts pairing and no re-entry.
  A violation is lock hooks that are never exercised in tests because they default to no-ops.
- **Applies when:** The code has lock/unlock or enter/leave bracketing that can be compiled out.
- **Don't apply when:** Real locks are always on and covered by a thread sanitizer.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family
