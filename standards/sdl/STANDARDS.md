# SDL standards

| | |
|---|---|
| Codebase | SDL 3 ([source](https://github.com/libsdl-org/SDL)) |
| Version | 3.5.2 (development, after release 3.4.0) |
| Commit | `40c03e4a9` (2026-12-18) |
| Extracted | 2026-12-19 |
| Scope | SDL's core on Linux, as defined in [SCOPE.md](SCOPE.md): library start-up, errors, hints, properties, logging, assertions and the dynamic API; the public headers for those subsystems and the documentation rules; SDL's C library layer, atomics and CPU detection; threads, timers, time and shared-object loading (generic layer plus pthread); the event queue with keyboard and mouse state; I/O streams, the filesystem layer and the audio subsystem as the example of SDL's driver model (core, dummy and PipeWire backends); and the build, CI and automated tests for these. Left out: video, rendering, the GPU API, the joystick and other device subsystems, platform glue, the small optional subsystems, imported code (`src/libm/`, dlmalloc, qsort, hidapi), other platforms and other audio backends, and the example programs. Where core code calls into a left-out part, rules describe only the hook. Rules describe how the core is normally written, not its edge cases. |
| Areas | A foundation: `src/*.c`, `src/*.h`, `src/dynapi/` · B public API: the in-scope headers in `include/SDL3/`, `docs/README-documentation-rules.md`, `README-contributing.md`, `README-strings.md`, `README-dynapi.md` · C stdlib and primitives: `src/stdlib/` (not `SDL_malloc.c` or `SDL_qsort.c`), `src/atomic/`, `src/cpuinfo/` · D threads and time: `src/thread/` and `pthread/`, `src/timer/`, `src/time/`, `src/loadso/dlopen/`, `src/core/unix/SDL_poll.c` · E events: `src/events/` · F I/O and audio: `src/io/`, `src/filesystem/` with `posix/` and `unix/`, `src/audio/` core, `dummy/` and `pipewire/` · G build and tests: `CMakeLists.txt`, `cmake/`, `.github/`, `build-scripts/`, `.clang-format`, `.clang-tidy`, `src/test/`, `test/testautomation_*.c`. |
| Sampled | Read in part: `src/events/` beyond the queue, keyboard and mouse (touch, pen, the generated scancode tables), `src/audio/SDL_audiotypecvt.c` and the channel converters, `cmake/` and `build-scripts/`. Every claim about "all" or "every" rests on a search across the in-scope tree, with the count given in the rule. |
| Rules | 161 (core: 83, local: 78) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the SDL source root, and each was opened in the source and confirmed while the set was merged.
A rule is core when its checked evidence spans at least three of the seven areas above and the
pattern is the normal form across them; one rule (SDL-CTL-002, the braced critical section)
reaches three areas but is local because most lock sites do not follow it.

## Character of the codebase

SDL is a portability library: one stable C API, kept binary-compatible for years, over many
platforms and backends. Most of its rules serve three aims: never break an application built
against an older SDL, keep the portable core separate from the platform code under it, and make
the API predictable enough that its conventions can be guessed.

- **The ABI is the product.** Objects are opaque handles or integer IDs where 0 is never valid.
  Public structs that cross by value have fixed, asserted sizes. Extensible options go through
  property sets instead of new parameters. Every public call goes through a jump table, so a newer
  SDL can replace an older one inside a shipped program.
- **Portable front end, thin backends.** Each subsystem is a portable file that checks arguments
  and does the shared work, plus backends implementing a fixed `SDL_SYS_*` contract or a function
  table. Configure-time `HAVE_*` probes choose libc and OS facilities, `SDL_PLATFORM_*` macros
  choose platform code, and every choice ends in a working generic fallback or a hard `#error`.
- **SDL's own C library, everywhere.** Library code calls `SDL_malloc`, `SDL_strlcpy`,
  `SDL_getenv` and the rest, never libc directly, and a CI script checks it. Allocation goes
  through one replaceable table, so tests can track every byte.
- **One error convention.** Fallible functions return `false`, NULL, 0 or -1 and set a per-thread
  message in the same statement (`return SDL_SetError(...)`). The message is set once, where the
  failure happens, and callers pass failures on without adding to it. Public arguments are
  checked by a macro the build can turn into assertions. Release functions accept NULL silently.
- **Names you can guess.** `SDL_` plus PascalCase verb-noun, fixed verb pairs (Create/Destroy,
  Init/Quit, Open/Close), units in every time name, fixed suffixes for variants (`V`,
  `WithProperties`, `_IO`). Short forms are one-line wrappers over one full worker.
- **Start, stop, start again.** Subsystems initialise lazily on first use through a small
  thread-safe state machine, and every quit function returns each global to its initial value,
  so the subsystem can be started again in the same process.
- **The headers are the manual.** Every public declaration carries a doc comment with a fixed
  tag order, house wording for returns and thread safety, and a `\since` line; the wiki is
  generated from them and the compiler checks them. Internal headers state each contract at the
  prototype, and known gaps are marked `!!! FIXME:` in place.
- **Tested through the public API.** An in-tree harness runs one suite per subsystem with
  logged calls and checked results, seeded randomness, per-test watchdogs and leak tracking that
  fails the run. CI reruns the suite with SIMD masked off and treats warnings and clang-tidy
  findings as errors.

## Using this set in an audit

- **Core** rules hold across SDL's core and reflect its general convictions. **Local** rules
  belong to one area (the public headers, the driver model, the test harness). They are just as
  deliberate, but apply only where the target has a matching part. Many local rules come from
  area B, the public headers: they apply wherever the target ships a public API with a stable
  ABI.
- The set covers a deliberately small core on Linux. Silence on video, rendering, the GPU API or
  device input means those parts were not read, not that SDL has no rules for them.
- Read **Applies when** and **Don't apply when** before recommending a rule. Several rules assume
  SDL's shape: a library with a long-lived binary interface, many backends, and callers it does
  not control. Recommend the idea behind them where the target is shaped differently.
- Rules are often both stated and practised: SDL documents its API conventions in the headers and
  in `docs/`, and the code was checked to follow them. Where the code departs from a stated
  convention, the departure is recorded inside the rule, under Check or Evidence. A target is not
  held to a stricter standard than SDL keeps.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas (101 rules)
  apply to PHP or Python code, `C-family` (50) to systems languages, and `C-specific` (10) only
  to C.
- SDL is released under the zlib licence, and every source file opens with its copyright and
  licence block (SDL-MOD-001). Don't recommend copying that header or any licence grant into code
  that has a different owner or licence.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| SDL-MOD-001 | Start every source file with the zlib licence block, kept current by a script, and make `#include "SDL_internal.h"` its first include. | core |
| SDL-MOD-002 | Put each module's cross-file internal interface in a `*_c.h` header (hooks the rest of the library may call) or an `SDL_sys*.h` header (the front-end/backend contract), guarded with `SDL_<name>_h_` and declaring functions with `extern`. | core |
| SDL-MOD-003 | Split each portable service into a front end that checks arguments and does the shared work, and platform backends that implement the `SDL_SYS_*` functions declared in one `SDL_sys*.h` header; backends may assume their arguments are valid. | local |
| SDL-MOD-004 | Wrap the whole body of a configure-selected backend file in one `#ifdef` on its configuration macro, closed at end of file with a comment naming the macro. | local |
| SDL-MOD-005 | Keep library-owned objects opaque: the header declares only `typedef struct SDL_X SDL_X;`, and the owning file or module defines the body. | core |
| SDL-MOD-006 | Route every public function through a generated jump table (the dynamic API): internal code calls the `_REAL` names, entries are only ever appended, and the entry point checks the caller's API version and table size before filling it. | local |
| SDL-MOD-007 | Mark each generated file "do not edit" with the name of its generator, and keep imported and generated files on named exclusion lists for the formatting and lint tools. | core |
| SDL-MOD-008 | Build every public header from one skeleton: licence block, `# Category` overview, `SDL_<name>_h_` guard, `<SDL3/...>` includes only, `SDL_begin_code.h` and an `extern "C"` block, the declarations, then the closing `extern "C"`, `SDL_close_code.h` and `#endif /* SDL_<name>_h_ */`. | local |
| SDL-MOD-009 | Declare every exported function as `extern SDL_DECLSPEC <type> SDLCALL SDL_Name(...)`, so export visibility and calling convention come from macros. | local |
| SDL-MOD-010 | Call C library facilities only through their `SDL_` wrappers, even inside the library, and mark each deliberate raw call with the fixed comment a CI script checks for. | core |
| SDL-MOD-011 | Give objects that dispatch to an implementation a function table plus one opaque private pointer, register backends in a NULL-terminated `#ifdef`-guarded bootstrap table tried in order, and have the core NULL-check optional hooks or fill them with defaults. | local |
| SDL-MOD-012 | Keep a portable generic implementation always available, built from SDL's own lower primitives, have backends fall back to it at run time or include it, and implement the whole `SDL_SYS_` contract with harmless results for missing features. | local |
| SDL-MOD-013 | Ship the test framework as its own static library, and put each subsystem's automated tests in one `testautomation_<subsystem>.c` that exports exactly one suite object, declared in a shared header and listed once in the runner's NULL-terminated array. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| SDL-NAM-001 | Prefix every non-static function with `SDL_`: public and cross-file functions are `SDL_` plus PascalCase verb-noun, C-library replacements keep the exact lower-case libc name, backend hooks are `SDL_SYS_` and generic fallbacks `SDL_Generic_`; only `static` helpers may drop the prefix. | core |
| SDL-NAM-002 | Name opposite operations with fixed verb pairs: `Create`/`Destroy` for objects, `Init`/`Quit` for subsystem state, `Open`/`Close` for streams and devices, `Load`/`Unload`, `Lock`/`Unlock`, `Add`/`Remove`, `Get`/`Set`; never call an object's teardown `Free`. | core |
| SDL-NAM-003 | In public headers, name enum values `SDL_<TYPE>_<VALUE>` in upper case, and give every typedef'd struct, enum or union a tag identical to its typedef name on the `typedef` line. | local |
| SDL-NAM-004 | Name property keys `SDL_PROP_<OBJECT>_<NAME>_<TYPE>` with the dotted value `"SDL.<object>.<name>"`, defined straight after the function that uses them, and make each hint macro `SDL_HINT_<NAME>` expand to `"SDL_<NAME>"`, which is also its environment variable. | local |
| SDL-NAM-005 | Put the unit in the name of every time value: `MS`/`NS` suffixes on functions, parameters and constants, and `SDL_<A>_TO_<B>` macros for conversions. | core |
| SDL-NAM-006 | Mark variants of a public function with fixed suffixes: `_IO` for the twin that takes an `SDL_IOStream` instead of a path, `V` for the `va_list` twin, `WithProperties` for the extensible form, `_unsafe` for the twin that is not thread-safe, and `_r` for the twin that takes explicit caller state. | local |
| SDL-NAM-007 | Name hint-change callbacks `SDL_<Setting>Changed` (a backend's `<DRIVER>_<Setting>Changed`) as `static void SDLCALL` with the `(userdata, name, oldValue, hint)` signature and the owning state as userdata, and name every internal event generator `SDL_Send<What>`. | core |
| SDL-NAM-008 | Name backend entry points `<DRIVER>_<EntryPoint>` (upper-case driver tag, then the interface field name), the registration record `<DRIVER>_bootstrap`, runtime-loaded library symbols `<DRIVER>_<library_symbol>`, and the static functions of one interface variant `<variant>_<operation>` in lower case. | local |
| SDL-NAM-009 | Prefix test-library functions and types with `SDLTest_` and harness constants with `TEST_`/`ASSERT_`, and name each test case `<suite>_<case>` with that exact identifier as its name string. | local |
| SDL-NAM-010 | Name build options `SDL_<FEATURE>` with a `SDL_<FEATURE>_SHARED` runtime-loading variant, detection results `HAVE_<X>`, and compile-time driver switches `SDL_<SUBSYS>_DRIVER_<NAME>`. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| SDL-API-001 | Signal failure only through the return value, in fixed shapes (`bool` false for actions, `NULL` for pointers, 0 for IDs, -1 for sizes and offsets) with the reason left for `SDL_GetError()`; libc-named replacements keep the libc failure convention and do not set the SDL error. | core |
| SDL-API-002 | Write the short forms and variant families of an operation as one-line wrappers over one full worker (`...WithPriority`, `...WithCleanup`, `...Internal`, `...TimeoutNS`, the property-based creator), passing only defaults, flags or converted units. | core |
| SDL-API-003 | Give every printf- or scanf-style variadic family one `va_list` worker (`...V`) that does all the work, and make each `...` function only `va_start`, call it, and `va_end`. | core |
| SDL-API-004 | Declare every callback type `SDLCALL` with `void *userdata` as its first parameter, take (callback, userdata) as adjacent arguments when registering, and remove a registration by matching both. | core |
| SDL-API-005 | Make hash-table iteration callbacks return `bool`, true to continue and false to stop, and end each one with `return true;  // keep iterating.` | core |
| SDL-API-006 | Give typed lookups a `default_value` argument that is returned when the key is missing, invalid or of another type, so a lookup never fails. | local |
| SDL-API-007 | Make destroy, free, close, unlock and quit-style release functions accept `NULL` (or a zero ID) as a silent no-op, and call them unconditionally from cleanup paths. | core |
| SDL-API-008 | Let the application replace a global handler with `SDL_Set<X>`, read it back with `SDL_Get<X>` (which also returns the userdata), and get the built-in one with `SDL_GetDefault<X>` or `SDL_GetOriginal<X>`. | core |
| SDL-API-009 | Identify objects that come and go at runtime by an unsigned-integer ID typedef in which 0 is never a valid object, have ID generators skip 0 when they wrap, and return 0 as the failure value. | core |
| SDL-API-010 | Keep a simple fixed-argument constructor for the common case, put every extensible option in a `...WithProperties(SDL_PropertiesID)` form or property keys, and expose an object's runtime attributes through `SDL_Get<Object>Properties`. | core |
| SDL-API-011 | Make the handle a function operates on its first parameter, and put the object's name in the function name (`SDL_ReadIO(SDL_IOStream *context, ...)`, `SDL_LockMutex(SDL_Mutex *mutex)`). | local |
| SDL-API-012 | Treat every string at the API boundary (filenames, names, hint values, text input) as UTF-8 unless a function's documentation says otherwise, and process it with SDL's UTF-8 helpers. | core |
| SDL-API-013 | Version every interface struct that applications fill in: its first field is `Uint32 version`, set to `sizeof` the struct by `SDL_INIT_INTERFACE()`; the library rejects a smaller version, copies the struct into its own object, and the header pins the struct's size with a compile-time assert. | local |
| SDL-API-014 | Make bounded string writers take the destination capacity, always NUL-terminate when the capacity is non-zero, and return the length they would have written (a NULL or zero-size destination is a sizing call); annotate buffer and format-string parameters with SDL's capacity and format macros in both header and definition. | core |
| SDL-API-015 | Return a list as one heap block holding a 0- or NULL-terminated array (followed by any strings or structs the entries point to) that the caller frees with a single `SDL_free`, take an optional `int *count` that is set to 0 on failure, and say so in the header. | core |
| SDL-API-016 | Give each blocking wait one internal core function taking `Sint64 timeoutNS` (-1 waits forever, 0 tries once), and write the untimed, try and millisecond variants as wrappers that only convert the argument. | core |
| SDL-API-017 | Accept optional out-parameters as NULL and write them only when non-NULL (or point a NULL one at a local dummy), and set every output to a defined value (zero, NULL, empty) before validating inputs or on every failure path. | core |
| SDL-API-018 | A function that takes ownership of a resource (a `closeio` or `autoclose` flag, a value with a cleanup callback, a handle passed in) releases it on every path, argument and allocation failures included, and its documentation says so. | core |
| SDL-API-019 | Make filesystem operations succeed when the requested end state already holds: removing a missing path, creating an existing directory, or creating a directory whose parents are missing. | local |
| SDL-API-020 | Make a test case a function `int (*)(void *arg)` returning `TEST_COMPLETED`, `TEST_SKIPPED` or `TEST_ABORTED`, with per-suite set-up `void (*)(void **arg)` and tear-down `void (*)(void *arg)` passing fixture data through `arg`, and keep the runner's state opaque behind create, execute and destroy functions. | local |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| SDL-ERR-001 | Report failure by returning `false` (or NULL/0 for handles and IDs) with a message set through `SDL_SetError`, written as one statement, `return SDL_SetError(...)`, because the setter always returns `false`. | core |
| SDL-ERR-002 | Set the error once, where the failure is detected; a caller that gets `false`/NULL from an SDL function passes it on without setting another, and an allocation failure is never reported again because the allocator wrappers already record it. | core |
| SDL-ERR-003 | Decide failure only from return values; library code reads `SDL_GetError()` only to log it or to save and restore it, and wraps teardown that runs on a failure path in `SDL_PushError()`/`SDL_PopError()` so the original message survives. | core |
| SDL-ERR-004 | Check public parameters with `CHECK_PARAM(invalid) { ... }` blocks, one per argument, naming the argument in `SDL_InvalidParamError("name")`, so a build option can turn the checks into assertions or remove them. | core |
| SDL-ERR-005 | Never report a bad argument from a function that cannot signal failure: `void` destroy, free, unlock and remove functions treat NULL or an invalid handle as a no-op, getters that take a default return it silently, and SDL's own convenience functions give NULL or empty input a defined, harmless result. | core |
| SDL-ERR-006 | Undo a partly completed construction or init by calling the object's own destroy or quit function, written to skip members that were never created, rather than unwinding by hand. | core |
| SDL-ERR-007 | Put the result of `SDL_realloc` in a temporary and replace the original pointer only on success, so a failed grow leaves the old block either still valid or explicitly freed. | core |
| SDL-ERR-008 | Retry interrupted system calls on `EINTR` inside the wrapper, offering a flag where a caller needs the interruption; when an OS call really fails, the message names what failed and, in I/O and filesystem code, appends `strerror(errno)`. | local |
| SDL-ERR-009 | Treat side steps such as an event allocation, an extra worker thread or a shrinking `realloc` as best-effort: when one fails, drop it, carry on with the main operation, and say in a comment what is lost. | core |
| SDL-ERR-010 | When a device fails or disappears, do not tear it down from the thread that noticed: mark it with an atomic "zombie" state, swap in no-op implementations that keep consuming or producing silence at the real rate, and leave cleanup and notifications to the main thread. | local |
| SDL-ERR-011 | In automated tests, give each public function negative cases that assert the failure return and the error text after `SDL_ClearError()`, and when a precondition fails, free what the test holds and return `TEST_ABORTED`. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| SDL-MEM-001 | Allocate only through `SDL_malloc`, `SDL_calloc`, `SDL_realloc`, `SDL_strdup` and `SDL_free` (`SDL_aligned_alloc` for SIMD buffers), cast the result to the target type, size it from the pointer with `sizeof(*p)`, and create structs with `SDL_calloc(1, sizeof(*p))`. | core |
| SDL-MEM-002 | Keep the allocator as one replaceable table of four functions that can only be set as a whole, so an application or the test library can swap in its own (a tracking allocator in tests) without ever mixing allocators. | core |
| SDL-MEM-003 | Copy every string or structure a caller passes to a setter, and return library-owned strings as `const char *` the caller must not free, passing them through `SDL_GetPersistentString` whenever the source could change or be freed. | core |
| SDL-MEM-004 | State in the documentation who owns every returned pointer: caller-owned memory "should be freed with SDL_free()", and library-owned data says how long it stays valid. | local |
| SDL-MEM-005 | Start short-lived buffers on the stack, a fixed buffer for formatted text or `SDL_small_alloc` for run-time sizes, and move to the heap only when the data does not fit. | core |
| SDL-MEM-006 | Make every quit or teardown function free its globals and reset each one to its initial value (NULL, 0, or the "unknown" sentinel), so the subsystem can be started again in the same process. | core |
| SDL-MEM-007 | Give pointer payloads in events to the queue through per-thread temporary memory (`SDL_AllocateTemporaryMemory`/`SDL_CreateTemporaryString`), which the queue moves with the event and frees on the consuming thread's next pump unless claimed. | local |
| SDL-MEM-008 | Count references to objects shared between threads with atomic Ref/Unref functions, let the last Unref remove the object from its lookup table and destroy it, and comment each extra reference with where it is released. | local |
| SDL-MEM-009 | Allocate one extra byte and write a terminating NUL in every buffer filled from a file or stream, even binary ones, and leave that byte out of the reported size. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| SDL-TYP-001 | Use `bool` for flags and success, SDL's fixed-width typedefs (`Uint8` to `Sint64`) for every sized or exchanged quantity, and 64-bit integer nanoseconds for time. | core |
| SDL-TYP-002 | Express flag sets as `#define` bit constants with a shared prefix and named composite masks, never as an enum; in public headers give the set a `typedef Uint32 SDL_<Name>Flags` and `u`-suffixed constants. | core |
| SDL-TYP-003 | Fix the layout of public structs that cross the ABI by value or that callers fill in: reserve or pad space, assert the size at compile time, and give caller-filled interfaces a `version` field set to `sizeof` and checked on entry. | core |
| SDL-TYP-004 | Where an enum needs a "none" or "unset" state, make it the first member with value 0, named `..._INVALID`, `..._UNKNOWN` or `..._NONE`, and return it from queries that fail. | core |
| SDL-TYP-005 | Store values of several kinds as a tagged union (a type field plus a union), and read, convert and release them only inside a switch on the tag. | core |
| SDL-TYP-006 | Put linked-list fields (`next`, and `prev` for doubly linked lists, one pair per list) inside the struct itself instead of allocating separate list nodes. | core |
| SDL-TYP-007 | For small optional arrays, keep fixed inline storage in the struct and a pointer that is either NULL (meaning default) or points at that storage. | local |
| SDL-TYP-008 | Encode an object's fixed category in the low bits of its integer ID, and test those bits only through small named predicate functions. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| SDL-MAC-001 | Define small helper macros and X-macro item macros right where they are used, and `#undef` them straight after. | core |
| SDL-MAC-002 | Wrap statement-like macros in `do { ... } while (0)`, make no-op fallbacks statement-shaped too, and when two macros must bracket code, open the block in the first and close it in the second. | core |
| SDL-MAC-003 | Wrap each compiler attribute in one `SDL_` macro, defined inside `#ifndef` so includers can override it, with an empty fallback (or a deliberately invalid symbol where silence would be dangerous), and annotate every printf/scanf-style function with the format macros. | core |
| SDL-MAC-004 | Document a public macro or type that is defined differently per platform once, in a `#ifdef SDL_WIKI_DOCUMENTATION_SECTION` branch holding a generic definition and the doc comment, and keep the real conditionals in branches the doc tool never sees. | local |
| SDL-MAC-005 | Where a public header maps an `SDL_` function to a compiler builtin or libc function with a macro, the implementation file `#undef`s that macro and, under `SDL_DYNAMIC_API`, renames its definition to `<name>_REAL`. | local |
| SDL-MAC-006 | Mark every intentional `switch` fall-through with `SDL_FALLTHROUGH;`. | core |
| SDL-MAC-007 | Bracket hand-aligned tables and inline-assembly blocks with `/* *INDENT-OFF* */ // clang-format off` and the matching `ON` pair. | local |
| SDL-MAC-008 | Keep parked or debug-only code under `#if 0` with an adjacent comment saying why it is off or when to turn it on, rather than deleting it. | core |
| SDL-MAC-009 | Make a platform- or configuration-dependent choice once, as a macro near the top of the file (or the module's private header), and test or use only that macro below. | core |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| SDL-PRT-001 | Choose libc and OS facilities with configure-probed `HAVE_*` macros, never platform names, give each `#if` a fallback that still meets the contract, and include system headers in portable code only behind their `HAVE_<HEADER>_H`. | core |
| SDL-PRT-002 | Choose platform code with SDL's own `SDL_PLATFORM_<NAME>` macros, in chains ordered best-first that end in a generic fallback or a hard `#error`/`#warning`. | core |
| SDL-PRT-003 | Test whether a compiler builtin exists with `SDL_HAS_BUILTIN(x)`/`SDL_HAS_EXTENSION(x)`, which are 0 where unsupported, and keep a plain-C version beside each builtin fast path. | local |
| SDL-PRT-004 | When a subsystem can be compiled out (`SDL_<X>_DISABLED`), keep its entry points, which fail with "SDL not built with <x> support", give shared hooks empty stubs, and guard every call into it. | core |
| SDL-PRT-005 | Probe optional OS features at run time once, cache the result in file statics behind a "checked" flag, try sources in turn while the value is still unknown and end in a safe default, and define constants that old headers may lack under `#ifndef`. | core |
| SDL-PRT-006 | Measure intervals and timeouts on a monotonic clock: in the platform layer prefer `CLOCK_MONOTONIC_RAW`/`CLOCK_MONOTONIC`, and elsewhere use `SDL_GetTicksNS()`, which is built on it. | local |
| SDL-PRT-007 | Load optional system libraries at run time by default: an `SDL_<X>_SHARED` option makes CMake pass the library's SONAME as `..._DYNAMIC`, and the backend declares one function pointer per symbol, fills them through one macro that looks the symbol up or assigns it directly, and records the soft dependency with `SDL_ELF_NOTE_DLOPEN`. | local |
| SDL-PRT-008 | Write each CMake backend check as a gated `Check<Backend>` macro headed by a `# Requires:`/`# Optional:` comment that adds the backend's sources and sets its driver macro only on success, and declare build options through the `set_option`/`dep_option` wrappers that record them and switch dependents off. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| SDL-INV-001 | Use `SDL_assert` for invariants the code itself maintains (list linkage, counts, calling thread, "cannot fail" results, internal helpers' arguments) and never for caller input; write unreachable branches as `SDL_assert(!"message")`, usually with a comment saying why the condition must hold. | core |
| SDL-INV-002 | Pin every size, layout and table-to-enum assumption with a named `SDL_COMPILE_TIME_ASSERT(name, condition)` beside the code that relies on it. | core |
| SDL-INV-003 | Grade runtime assertions into levels (`SDL_assert_release`, `SDL_assert`, `SDL_assert_paranoid`) selected by one `SDL_ASSERT_LEVEL`, exposed as a validated build option, and keep a disabled assertion's condition compiled inside `sizeof`. | local |
| SDL-INV-004 | Register each raw-pointer handle of a validated type in the typed object registry on creation, check it with `SDL_ObjectValid(obj, TYPE)` before use, clear the registration before freeing or detaching, and log anything still registered at shutdown as leaked. | local |
| SDL-INV-005 | Annotate the lock API for Clang thread-safety analysis, mark lock implementations that the analysis cannot model with `SDL_NO_THREAD_SAFETY_ANALYSIS` and a comment saying why, and in files that use the annotations mark lock-guarded data `SDL_GUARDED_BY` and back helpers that need the lock with a lock-held assert. | core |
| SDL-INV-006 | Run automated tests with the assertion response forced to abort through the environment, so a failed assertion never waits on a prompt, and keep side effects out of assertion expressions, as the clang-tidy configuration checks for SDL's assert macros. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| SDL-CTL-001 | Open functions with guard clauses that return early on NULL, invalid or no-work input, so the main path stays unindented. | core |
| SDL-CTL-002 | Write a mutex's critical section as a braced block directly between the lock and unlock calls, and never leave it without unlocking: either set a result variable inside and return once after the unlock, or call the unlock immediately before an early return. | local |
| SDL-CTL-003 | Use `goto` only to jump forward to one cleanup or exit label (`done:`, `error:`, `cleanup:`, `quit_and_error:`) where handles initialised to NULL at the top are released, to retry a call interrupted by EINTR, or to leave a `switch` nested in a loop; short constructors unwind inline instead. | core |
| SDL-CTL-004 | Format SDL's own code with the repository `.clang-format`: 4-space indents and no tabs, function and struct braces on their own line, control-statement braces on the same line, braces on every `if` body, `} else {`, case labels not indented, `*` bound to the name, and no column limit. | core |
| SDL-CTL-005 | Start subsystems and process-wide services in dependency order and stop them in exactly the reverse order, and let a dependent subsystem start and stop its prerequisite itself. | local |
| SDL-CTL-006 | Check `SDL_EventEnabled(type)` before building an event, under the comment `// Post the event, if desired`. | local |
| SDL-CTL-007 | Write a worker thread's body as exported Setup, Iterate and Shutdown pieces, with the thread entry point a thin loop over them, so a backend that brings its own thread or callback can drive the same logic. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| SDL-STA-001 | Guard one-time start-up and shut-down of lazily initialised shared state with an `SDL_InitState` and the `SDL_ShouldInit` / `SDL_SetInitialized` / `SDL_ShouldQuit` protocol, never a bare static flag; give each subsystem an `SDL_Init<X>` that returns `bool` and an `SDL_Quit<X>` that returns `void` and is safe when not initialised. | core |
| SDL-STA-002 | Make entry points that may be called before `SDL_Init` (or from threads SDL did not create) set up what they need on first use, and create optional per-object resources only when first needed. | core |
| SDL-STA-003 | Publish lazily created shared singletons, and decide who frees an object two threads may each be last to touch, with an atomic compare-and-swap; the side that loses the race cleans up. | local |
| SDL-STA-004 | Make callback dispatch safe against re-entry: read `next` before calling an entry, detach or snapshot what you iterate, defer removals made during dispatch, and look objects up again after callbacks return. | core |
| SDL-STA-005 | Compute expensive or system-queried values once, on first request, into a static cache marked "not yet computed" by a sentinel, and return the cached value afterwards; where a first-use race is harmless, tolerate it and say so. | core |
| SDL-STA-006 | Implement each global-state convenience function as a thin wrapper that passes the global into an explicit-state version of itself. | local |
| SDL-STA-007 | Declare flags, counters and small state machines shared between threads as `SDL_AtomicInt` / `SDL_AtomicU32`, and touch them only through the atomic accessors (`SDL_GetAtomicInt`, `SDL_SetAtomicInt`, `SDL_CompareAndSwapAtomicInt`, `SDL_AtomicIncRef`). | core |
| SDL-STA-008 | Write the threading and locking contract at the declaration: which thread owns shared data, which lock guards it (`SDL_GUARDED_BY` or a comment), races knowingly accepted, the lock a function expects ("you MUST hold ..."), and each public function's `\threadsafety`; give variants that assume the lock is held an `AlreadyLocked` suffix. | core |
| SDL-STA-009 | Keep a subsystem's state in one file-static struct, and in the events and timer code reach it through a local pointer alias at the top of each function. | core |
| SDL-STA-010 | Track input state in the core and drop incoming reports that would not change it. | local |
| SDL-STA-011 | Pair every `SDL_AddHintCallback` made in a module's init with an `SDL_RemoveHintCallback` (same hint, callback and userdata) in its quit, including on init failure paths. | core |
| SDL-STA-012 | In signal handlers only set flags, and turn them into events on the next event pump. | local |
| SDL-STA-013 | Keep event pumping on the main thread (asserted in debug builds), and hand work from other threads to it with `SDL_RunOnMainThread` plus a wakeup. | local |
| SDL-STA-014 | On a real-time path, never block, call into the application or post events while holding an internal lock: block in a separate Wait step taken without the lock, queue events on a pending list the main thread's pump flushes, and do large copies or setup outside the lock, taking it only to link in the result. | local |
| SDL-STA-015 | Keep the test library's per-run state in file-static globals and have the harness reset all of it before each test case. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| SDL-LIM-001 | Check size arithmetic for overflow before doing it (`SDL_size_add_check_overflow`/`SDL_size_mul_check_overflow`, or a divide-the-limit test), and on overflow refuse, fall back, or clamp to the result type rather than wrap. | core |
| SDL-LIM-002 | Never fail a UTF-8/UTF-16 decode on malformed input: substitute U+FFFD, advance at least one unit, and reject overlong forms and surrogates. | local |
| SDL-LIM-003 | Check the bytes remaining before each multi-byte read or write in a codec, and clamp lengths taken from external structures to the buffer they describe before copying. | local |
| SDL-LIM-004 | Range-check every field of caller-supplied calendar data and name the field, its range and the bad value in the error; clamp converted times to the `SDL_Time` range. | local |
| SDL-LIM-005 | Give queues and ID ranges that the application or backends fill a named cap and a defined behaviour when it is reached. | local |
| SDL-LIM-006 | Range-check every index that comes from a backend or caller against both ends of its table (`> INVALID`/`>= 0` and `< COUNT`) before indexing. | core |
| SDL-LIM-007 | Treat a hint that is NULL, empty or unparseable as "use the built-in default", with the default stated at the read site. | core |
| SDL-LIM-008 | Bound the work done on untrusted file input with a default limit that a hint can override, and make strict-versus-lenient parsing a hint too. | local |
| SDL-LIM-009 | Process large or caller-sized requests in fixed-size chunks (4096 frames, 4096-byte copy buffers, 1024-byte load steps) so memory use and intermediate sizes stay bounded. | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| SDL-PRF-001 | Give the common case a fast path at the top of the function, with a comment saying what it skips; where the fast path rests on a cached flag, assert that the flag agrees with a fresh computation. | core |
| SDL-PRF-002 | Map hot memory primitives to the compiler builtin in the public header, and in hand-written fallbacks split aligned word-wide paths from unaligned byte paths. | local |
| SDL-PRF-003 | Detect CPU capabilities once into a bitmask, and make each `SDL_HasX()` a one-line mask test through a shared macro. | local |
| SDL-PRF-004 | Precompute conversion factors at init so hot getters do integer arithmetic only: a GCD-reduced numerator and denominator, or a 32.32 fixed-point multiplier when 128-bit math exists. | local |
| SDL-PRF-005 | Recycle fixed-size nodes and blocks through free lists, so hot producer/consumer paths allocate nothing in steady state. | core |
| SDL-PRF-006 | Test a cheap condition (an atomic, a count or a flag) before taking a lock or doing slow work, and say so where the early read is racy. | core |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| SDL-DOC-001 | Keep the API reference in the public headers, as a column-1 `/**` comment before every declaration whose first sentence is the summary, and give internal headers only plain `//` (or `/* */`) comments, not doc blocks. | core |
| SDL-DOC-002 | In public doc comments use only the supported tags, in a fixed order (summary, remarks, one `\param` per parameter with the declared name and in order, `\returns` only on non-void functions, `\threadsafety`, `\since`, `\sa`). | local |
| SDL-DOC-003 | Write the fixed house wording: `\returns` of a fallible function says what failure returns and "call SDL_GetError() for more information", every public function has a `\threadsafety` line using the stock phrases where they fit, and a pointer parameter is noted only when it "may be NULL". | local |
| SDL-DOC-004 | Give every public symbol `\since This <kind> is available since SDL X.Y.Z.`, naming the stable (even) release that first ships it, and mark enum values and struct fields added later with a trailing "(since SDL X.Y.Z)". | local |
| SDL-DOC-005 | Document enum values and struct fields with a trailing `/**< ... */` comment on the member's own line. | local |
| SDL-DOC-006 | Open each public header with a `/** # Category<Name> */` Markdown overview that explains the subsystem's model and points to its entry functions. | local |
| SDL-DOC-007 | Mark known gaps and doubts in place with `!!! FIXME:` and say what is wrong. | core |
| SDL-DOC-008 | Cite the source of every borrowed or non-obvious algorithm or constant beside it (paper, RFC, URL, author) with its licence when adapted, and mark algorithms whose output others depend on `DO NOT CHANGE`. | core |
| SDL-DOC-009 | In library sources write single-line comments with `//` and keep `/* ... */` for multi-line blocks; public headers keep `/* */` throughout. | core |
| SDL-DOC-010 | State an internal declaration's contract in a comment at the prototype whenever it has one: who calls it, its preconditions (`REQUIRES:`), what it must or must not do, locking, and who owns what it returns. | core |
| SDL-DOC-011 | Explain dangerous or order-sensitive code in place, saying why, and write warnings that must not be missed in capitals. | core |
| SDL-DOC-012 | In event subsystem files that mix static helpers with exported functions, mark where the exported functions begin with a `// Public functions` comment. | local |
| SDL-DOC-013 | Have the compiler and scripts check the doc comments: build with `-Wdocumentation` (an error under `SDL_WERROR`) with `\threadsafety` registered as a known tag, check `\param`/`\returns`/`\since` in the API generator, and compute "available since" from release tags. | local |
| SDL-DOC-014 | Give each automated test case a doc comment saying what it exercises, listing the API under test with `\sa` lines. | local |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| SDL-TST-001 | In automated tests, log each API call with `SDLTest_AssertPass("Call to X(...)")` and check its result with `SDLTest_AssertCheck(cond, "... expected: E, got: %…", actual)`. | local |
| SDL-TST-002 | Keep diagnostic tracing in the source behind a compile-time switch that is off by default (`#if 0` around `#define DEBUG_<X>`, a commented-out `// #define DEBUG_<X>`, or `#define DEBUG_<X> 0` tested with `#if`), so turning it on is a one-line edit. | core |
| SDL-TST-003 | Keep static-analyser output clean by handling each false positive at its line with the reason stated (a `NOLINT(<check>)` naming the check, `SDL_NO_THREAD_SAFETY_ANALYSIS` with a comment, or a small code change commented as being for the analyser), and build analysis configurations without the dynamic-API indirection. | core |
| SDL-TST-004 | Test both the fast path and the portable fallback: choose optimised code at run time through the CPU-feature queries so a hint can mask it, rerun the automated suite with every feature masked, and call a macro-accelerated function through its parenthesised name to reach the plain C version. | core |
| SDL-TST-005 | Register each library area's tests as static data: one `static const SDLTest_TestCaseReference` per case (function, name, description, enabled flag), a NULL-terminated array of case pointers, and one `SDLTest_TestSuiteReference` whose set-up and tear-down may be NULL. | local |
| SDL-TST-006 | Expose diagnostics that users may need in the field through hints and the log-priority system, off by default and cheap when off, rather than through special builds. | core |
| SDL-TST-007 | Give a driver subsystem a "dummy" backend that really drives the core (it waits in real time, consumes playback and produces silence), mark it demand-only so automatic selection never picks it, and give it a hint to scale its timing. | local |
| SDL-TST-008 | Run one generic validation routine over every implementation of an interface, and loop each driver test over every compiled driver through the public enumeration API, honouring the driver hint to narrow the run. | local |
| SDL-TST-009 | Draw all test randomness from the harness fuzzer, seeded per test from a hash of the run seed, suite, test and iteration, and print `--seed <s> --filter <test>` for each failure; draw the same random values whether or not test order is shuffled. | local |
| SDL-TST-010 | Count a test that made no assertions as not passed, and a test that never returned `TEST_COMPLETED` (or was aborted) as failed. | local |
| SDL-TST-011 | Fail the test run on any leaked allocation: run CI tests under the harness allocation tracker, print each outstanding allocation with a stack trace at exit, and have CTest fail on the summary line; offer a mode that fills new memory, and the grown part of every realloc, with random bytes. | local |
| SDL-TST-012 | Give every test a watchdog: the harness arms an SDL timer per case that exits the process, and CTest gives every non-interactive test a timeout (10 s unless the test declares its own) scaled by a configurable multiplier. | local |
| SDL-TST-013 | Declare every test program through one CMake function with keyword flags (`NONINTERACTIVE`, `NEEDS_RESOURCES`, `THREADS`, `NOTRACKMEM`, ...), reject unknown keywords, and register only `NONINTERACTIVE` programs with CTest, run with the dummy drivers. | local |
| SDL-TST-014 | Leave global state as you found it: flush shared queues at the start and end of tests, save and restore hints and callbacks a test changes, remove temporary files in set-up and tear-down while ignoring "not found", run the suite that cycles subsystems last, and run file-creating test binaries serially. | local |
| SDL-TST-015 | Test range and size handling at the edges: table tests carry the type limits and the cases on both sides of overflow, and the harness fuzzer offers boundary-value generators (`b1`, `b1+1`, `b2-1`, `b2` inside; `b1-1`, `b2+1` outside) for random edge inputs. | local |
| SDL-TST-016 | Gate CI on warnings and static checks: warnings as errors in CI by default (clang-tidy findings included), CMake dev warnings as errors, source-check scripts, and a poisoned copy of SDL's headers in the toolchain include path; one function applies the warning set to every target. | local |

## MOD: Module structure

### SDL-MOD-001: Start every source file with the zlib licence block, kept current by a script, and make `#include "SDL_internal.h"` its first include.

- **Rationale:** `SDL_internal.h` sets the feature macros, pulls in the generated build
  configuration (`HAVE_*`, `SDL_<SUBSYS>_<BACKEND>`), and, when the dynamic API is on, renames
  every public function to its `_REAL` name before any other header is seen. Including it first
  means every translation unit compiles in the same environment and no configuration macro is
  tested before it is defined. The licence block travels with each file, and one script rewrites
  the year everywhere.
- **Evidence:**
  - `src/SDL.c:1-21`: licence block, then `#include "SDL_internal.h"` (A).
  - `src/SDL_internal.h:63-75`: the build config, then `dynapi/SDL_dynapi_overrides.h` and
    `SDL_DECLSPEC` forced empty, which is why it must come first (A).
  - `src/stdlib/SDL_stdlib.c:21`, `src/cpuinfo/SDL_cpuinfo.c:22`: first include (C).
  - `src/thread/SDL_thread.c:21`, `src/core/unix/SDL_poll.c:22`: first include (D).
  - `src/events/SDL_events.c:21`: first include (E).
  - `src/io/SDL_iostream.c:21`, `src/audio/SDL_audio.c:21`: first include (F).
  - `src/test/SDL_test_harness.c:1-20`: same licence block in the test library (G).
  - `build-scripts/update-copyright.sh:11-14`: rewrites the year in the `Copyright ... Sam
    Lantinga` line of every file in the tree (G).
  - Search (run for this merge): 79 of the 80 in-scope `.c` files have `SDL_internal.h` as their
    first `#include`. The exception is `src/dynapi/SDL_dynapi.c:22`, which includes
    `SDL_build_config.h` instead because it builds the jump table and must not see the `_REAL`
    renames. 146 of the 148 in-scope `.c`/`.h` files carry the licence block; the two without are
    the imported `src/events/imKStoUCS.{c,h}`. 145 carry the current year; the slip is
    `src/SDL_generic_hashtable.h:3` (`1997-2025`).
  - Exception by design: `test/testautomation_*.c` are test programs, include `<SDL3/SDL.h>`
    rather than the internal header, and 27 of 28 have no licence block
    (`test/testautomation_stdlib.c:1-6`).
- **Check:** in each library `.c` file the first comment is the licence block with the current
  year and the first `#include` is `"SDL_internal.h"`. A violation is a system or module header
  included before it, or a missing or stale licence block in an SDL-owned file.
- **Applies when:** a library has a generated configuration header, and a symbol-renaming layer,
  that must take effect in every translation unit; and source files are distributed individually.
- **Don't apply when:** files must compile stand-alone (imported code, single-header libraries,
  generated tables meant for other projects), or a single top-level licence file is the chosen
  convention.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-MOD-002: Put each module's cross-file internal interface in a `*_c.h` header (hooks the rest of the library may call) or an `SDL_sys*.h` header (the front-end/backend contract), guarded with `SDL_<name>_h_` and declaring functions with `extern`.

- **Rationale:** what other modules may call is kept out of the public headers, so the public API
  surface stays exact while the core can still call module lifecycle hooks. The file name tells a
  reader whether a declaration is a cross-module hook (`_c.h`) or a backend obligation
  (`SDL_sys*.h`), and keeps the backend contract out of unrelated modules.
- **Evidence:**
  - `src/SDL_hints_c.h:21-33`: `SDL_internal.h`, guard `SDL_hints_c_h_`, four `extern`
    declarations, `#endif // SDL_hints_c_h_` (A).
  - `src/SDL.c:39-60`: the init code reaches every subsystem only through its `_c.h` or
    `SDL_sys*.h` (A).
  - `src/stdlib/SDL_getenv_c.h:23-24`: only `SDL_InitEnvironment`/`SDL_QuitEnvironment`;
    `src/stdlib/SDL_sysstdlib.h:25-29`: "most things you might need internally in here are public
    APIs", holding only `SDL_CaseFoldUnicode` (C).
  - `src/thread/SDL_thread_c.h:23-24,105`: guard and closing `#endif // SDL_thread_c_h_`;
    `src/thread/SDL_systhread.h:23-26`: "functions that need to be implemented by a port", guard
    `SDL_systhread_h_` (D).
  - `src/events/SDL_keyboard_c.h:21-24`: include then guard; `src/events/SDL_events_c.h:30-37`:
    an umbrella that includes the clipboard, display, drop, keyboard, mouse, touch, pen and
    window-event `_c.h` headers so a backend reaches every `SDL_Send*` with one include (E).
  - `src/filesystem/SDL_filesystem_c.h:22-28`: only `SDL_InitFilesystem`/`SDL_QuitFilesystem`;
    `src/audio/SDL_audio_c.h:22-25`: only `SDL_UpdateAudio`; `src/io/SDL_sysasyncio.h:130-142`
    and `src/filesystem/SDL_sysfilesystem.h:25-38`: the backend side (F).
  - Search (run for this merge): the 43 in-scope `_c.h`/`SDL_sys*.h` headers hold 242 `extern`
    function declarations against 18 bare prototypes, almost all in the generic thread fallback
    headers (`src/thread/generic/SDL_syscond_c.h:28-32`, `SDL_sysrwlock_c.h:28-34`).
    48 of the 68 in-scope headers have an `#ifndef SDL_<name>_h_` guard. Of the 20 without, most
    are tables, X-macro files or imported code (`src/dynapi/SDL_dynapi_procs.h`,
    `src/events/scancodes_*.h`, `src/events/imKStoUCS.h`); the hand-written ones without a guard
    are `src/SDL_properties_c.h`, `src/events/SDL_eventwatch_c.h`, `src/stdlib/SDL_getenv_c.h`,
    `src/thread/generic/SDL_sysmutex_c.h`, `src/thread/generic/SDL_systhread_c.h` and
    `src/thread/pthread/SDL_systhread_c.h`. One guard slip: `src/thread/pthread/SDL_sysmutex_c.h:23`
    uses `SDL_mutex_c_h_`.
- **Check:** list the internal headers. Each should be named `*_c.h` or `SDL_sys*.h`, guarded with
  `SDL_<file>_h_`, and declare functions with `extern`. A violation is an internal function
  declared in a public header, a non-static function declared ad hoc in a caller's `.c`, a `_c.h`
  that exposes backend structs, an `SDL_sys*.h` included by unrelated modules, or a hand-written
  header with no guard.
- **Applies when:** a C library has many modules that call each other, and pluggable backends,
  but must not export those calls.
- **Don't apply when:** the language has real module visibility, or a module has no cross-file
  callers (keep everything `static`) or no backends (one internal header is enough).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-MOD-003: Split each portable service into a front end that checks arguments and does the shared work, and platform backends that implement the `SDL_SYS_*` functions declared in one `SDL_sys*.h` header; backends may assume their arguments are valid.

- **Rationale:** validation, caching and generic algorithms are written once. A port supplies only
  the few primitives that really differ, so a new platform never touches the shared logic and its
  behaviour stays consistent.
- **Evidence:**
  - `src/thread/SDL_systhread.h:23,39-71`: "These are functions that need to be implemented by a
    port of SDL", then ten `SDL_SYS_*` declarations; `src/thread/SDL_thread.c:415`: the front
    end calls `SDL_SYS_CreateThread`; `src/thread/pthread/SDL_systhread.c:105` and
    `src/thread/generic/SDL_systhread.c:27`: two backends define it (D).
  - `src/timer/SDL_timer_c.h:37`: `SDL_SYS_DelayNS`, called from `src/timer/SDL_timer.c:679` and
    defined at `src/timer/unix/SDL_systimer.c:130` (D).
  - `src/filesystem/SDL_filesystem.c:28-34`: `SDL_RemovePath` checks `path` with `CHECK_PARAM`,
    then calls `SDL_SYS_RemovePath`; `src/filesystem/SDL_sysfilesystem.h:26-38`: the contract,
    all `SDL_SYS_*` externs (F).
  - `src/io/SDL_sysasyncio.h:130-131`: "param validation is done before calling this";
    `src/io/SDL_asyncio.c:77`: the front end calls `SDL_SYS_AsyncIOFromFile` after its own
    checks (F).
  - Scope limit (search run for this merge): within the in-scope tree, `SDL_SYS_` contracts exist
    only for threads, TLS, timers, the filesystem and async I/O. The time and loadso backends
    define the public functions directly (`src/time/unix/SDL_systime.c:104` defines
    `SDL_GetCurrentTime`), and audio uses a driver function table instead (SDL-MOD-011). Areas A,
    C and E have no backends.
  - Strength: Areas D and F only.
- **Check:** for each service with backends, look for one `SDL_sys*.h` that lists everything a
  backend must provide, public functions that validate and then delegate, and backend files that
  hold only OS calls. A violation is platform `#ifdef` logic in the shared file that belongs in a
  backend, a backend that re-checks public arguments its own way, or a backend that reaches into
  shared state outside the contract.
- **Applies when:** the same feature has to run on several OSes or several implementations.
- **Don't apply when:** there is only one implementation and no realistic second one; the layer is
  then just indirection.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-MOD-004: Wrap the whole body of a configure-selected backend file in one `#ifdef` on its configuration macro, closed at end of file with a comment naming the macro.

- **Rationale:** the build can list backend files freely and the generated configuration header,
  not the file list, decides which backend is live. A disabled backend compiles to an empty
  translation unit, and the closing comment says which guard a file-length `#endif` belongs to.
- **Evidence:**
  - `src/timer/unix/SDL_systimer.c:23,180`: `#ifdef SDL_TIMER_UNIX` ... `#endif // SDL_TIMER_UNIX` (D).
  - `src/time/unix/SDL_systime.c:23,222`: `SDL_TIME_UNIX` (D).
  - `src/loadso/dlopen/SDL_sysloadso.c:23,82`: `SDL_LOADSO_DLOPEN` (D).
  - `src/filesystem/unix/SDL_sysfilesystem.c:23,643`: `SDL_FILESYSTEM_UNIX` (F).
  - `src/filesystem/posix/SDL_sysfsops.c:24,462`: `#if defined(SDL_FSOPS_POSIX)` (F).
  - `src/audio/pipewire/SDL_pipewire.c:24,1490`: `SDL_AUDIO_DRIVER_PIPEWIRE` (F).
  - Scope limit (search run for this merge over every in-scope backend file): the six files above
    follow the rule. The thread backends do not: none of the six `src/thread/pthread/*.c` files is
    wrapped. CMake adds them (`cmake/sdlchecks.cmake:1167-1174`) and `src/thread/SDL_thread_c.h:26-45`
    picks the backend header from an `SDL_THREAD_*` chain ending in
    `#error Need thread implementation for this platform`. The dummy audio driver is also
    unwrapped and added by CMake (`CMakeLists.txt:1413`).
  - Strength: Areas D and F only.
- **Check:** in a backend file the first preprocessor conditional after `SDL_internal.h` is a
  single backend guard, and the last line closes it with `// <MACRO>`. A violation is a backend
  compiled in or out only by the build file list where the service otherwise uses guards, or a
  guard built from raw OS macros.
- **Applies when:** backends are chosen at configure time in C or C++ and the build should stay
  simple.
- **Don't apply when:** the build system already selects sources precisely and that is the
  project's single source of truth (as SDL itself does for its thread backends).
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-MOD-005: Keep library-owned objects opaque: the header declares only `typedef struct SDL_X SDL_X;`, and the owning file or module defines the body.

- **Rationale:** callers cannot depend on the layout, so each backend can hold whatever OS object
  it needs (a `pthread_mutex_t`, or a semaphore with owner and recursion count) and the
  implementation can change without breaking the ABI or the module's invariants. SDL3 made
  `SDL_IOStream` opaque and moved its function pointers into a separate public
  `SDL_IOStreamInterface`, so apps plug in implementations without seeing the object.
- **Evidence:**
  - `src/SDL_hashtable.h:98` `typedef struct SDL_HashTable SDL_HashTable;`, body only at
    `src/SDL_hashtable.c:40` (A, internal type).
  - `include/SDL3/SDL_iostream.h:172-182`: "This operates as an opaque handle", with apps
    supplying an `SDL_IOStreamInterface`; `include/SDL3/SDL_mutex.h:296,438,684,841`: opaque
    `SDL_Mutex`, `SDL_RWLock`, `SDL_Semaphore`, `SDL_Condition` (B).
  - `include/SDL3/SDL_stdinc.h:1768` `SDL_Environment`, body only at `src/stdlib/SDL_getenv.c:59-63`;
    `include/SDL3/SDL_stdinc.h:6029` `SDL_iconv_t`, body at `src/stdlib/SDL_iconv.c:113-117` (C).
  - `src/thread/pthread/SDL_sysmutex_c.h:31-38` and `src/thread/generic/SDL_sysmutex.c:27-32`:
    two different `struct SDL_Mutex` bodies, one per backend; `src/thread/pthread/SDL_syscond.c:37-40`,
    `src/thread/pthread/SDL_sysrwlock.c:26-29`; `include/SDL3/SDL_loadso.h:77`
    `SDL_SharedObject` is never defined, and `src/loadso/dlopen/SDL_sysloadso.c:52` casts the
    `dlopen` handle to it (D).
  - `src/events/SDL_keymap_c.h:26` typedef, body at `src/events/SDL_keymap.c:34-40` (E, internal
    type).
  - `src/io/SDL_iostream.c:54-61`: `struct SDL_IOStream` body; `src/audio/SDL_sysaudio.h:209`:
    `struct SDL_AudioStream`, shared only within the audio module (F).
  - Search (run for this merge): the in-scope public headers declare 13 handle types this way
    (`SDL_Thread`, the four mutex types, `SDL_AsyncIO`, `SDL_AsyncIOQueue`, `SDL_IOStream`,
    `SDL_Cursor`, `SDL_SharedObject`, `SDL_AudioStream`, `SDL_Environment`, `SDL_iconv_t`) and none
    of them has a struct body in `include/SDL3/`.
  - Deliberate exceptions: value types callers fill in or embed are transparent, e.g.
    `include/SDL3/SDL_atomic.h:405` `SDL_AtomicInt` (used inline) and `SDL_InitState`
    (`include/SDL3/SDL_mutex.h:1039`); `SDL_Mouse` is shared with video backends through
    `src/events/SDL_mouse_c.h`.
- **Check:** grep public (and cross-module internal) headers for struct bodies of handle types
  that callers only pass back to the library. A violation is a header exposing members of a
  library-owned object, or a file outside the owning module touching its members.
- **Applies when:** objects cross a stable ABI or several backends and carry internal state.
- **Don't apply when:** the type is a plain value (point, rectangle, spec, date) that callers fill
  in, must be embedded in caller structs, or is read in inline fast paths.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-MOD-006: Route every public function through a generated jump table (the dynamic API): internal code calls the `_REAL` names, entries are only ever appended, and the entry point checks the caller's API version and table size before filling it.

- **Rationale:** a statically linked or bundled SDL can be replaced at run time by a newer one
  through the `SDL3_DYNAMIC_API` environment variable, so abandoned programs keep working on new
  platforms. An older program passes a smaller table; a newer SDL can fill it because the layout
  is a prefix of its own. A change that breaks the prefix rule must bump `SDL_DYNAPI_VERSION`.
- **Evidence:**
  - `src/SDL_internal.h:65-75`: the overrides header is included and `SDL_DECLSPEC` forced off
    internally.
  - `src/dynapi/SDL_dynapi_overrides.h:23-30`: generated, `#define SDL_X SDL_X_REAL`, "New API
    symbols are added at the end".
  - `src/dynapi/SDL_dynapi.c:245-268`: `_DEFAULT` stubs initialise the table on first call, then
    public entry points jump through it.
  - `src/dynapi/SDL_dynapi_procs.h:23-29`: "NEVER REARRANGE THIS FILE, THE ORDER IS ABI LAW",
    add at the end, changing it means bumping the version.
  - `src/dynapi/SDL_dynapi.c:65-74`: `SDL_DYNAPI_VERSION`, "Respect it and use it sparingly".
  - `src/dynapi/SDL_dynapi.c:406-411`: rejects a wrong version or a larger table.
  - `src/dynapi/SDL_dynapi.c:445-448`: the exported entry point uses fixed-width types.
  - `src/dynapi/SDL_dynapi.h:25-40`: it can only be turned off by editing this header.
  - `docs/README-dynapi.md:33-61,107-112`: the design and the append-only policy.
  - Strength: Area A, documented in B's `docs/README-dynapi.md`.
- **Check:** every exported function is listed in the procs table and has a matching override;
  nothing in the library calls a public function by its exported name; diffs to the procs table
  only add lines at the end. A violation is an exported function missing from the table, an
  insertion in the middle, a changed signature without a version bump, or a hand edit to a
  generated file.
- **Applies when:** a library is often statically linked or shipped inside applications and must
  be replaceable later; any binary interface exposed as a table of function pointers.
- **Don't apply when:** the platform forbids dynamic loading (SDL turns it off for iOS, Android,
  Emscripten and consoles, `src/dynapi/SDL_dynapi.h:46-73`), or every consumer is rebuilt with
  the library.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-MOD-007: Mark each generated file "do not edit" with the name of its generator, and keep imported and generated files on named exclusion lists for the formatting and lint tools.

- **Rationale:** the generator keeps several files listing the same symbols in step, and a
  reader is told where to make a change instead. Formatting or "fixing" third-party code makes
  upstream merges painful; listing the exemptions in each tool keeps SDL's own code fully checked.
- **Evidence:**
  - `src/dynapi/SDL_dynapi_procs.h:24` and `src/dynapi/SDL_dynapi_overrides.h:23`: "DO NOT EDIT
    THIS FILE BY HAND. It is autogenerated by gendynapi.py."; `src/dynapi/gendynapi.py:22-25`:
    run it whenever a public API is added (A).
  - `src/stdlib/SDL_casefolding.h:22-26`: "generated by SDL/build-scripts/makecasefoldhashtable.pl
    ... Do not manually edit this file!" (C).
  - `src/audio/SDL_audio_channel_converters.h:22`: "DO NOT EDIT, THIS FILE WAS GENERATED BY
    build-scripts/gen_audio_channel_conversion.c" (F).
  - `build-scripts/updaterev.sh:34`: writes `SDL_revision.h` with "Generated by updaterev.sh, do
    not edit" (G).
  - `build-scripts/clang-format-src.sh:9-37`: formats all of `src/`, then `git checkout`s the
    listed third-party and generated files (G).
  - `cmake/3rdparty.cmake:1-20` (`get_clang_tidy_ignored_files`) fed to clang-tidy's
    `--line-filter` at `CMakeLists.txt:4187-4188` (G).
  - Limits: the exclusion lists are not exact. `build-scripts/check_stdlib_usage.py:168-180`
    also excludes SDL's own `src/stdlib` and `include/SDL3` (where libc names are legitimate), and
    the clang-format revert list does not name `SDL_casefolding.h` or
    `SDL_audio_channel_converters.h`. The generator-name banner wording varies by generator.
- **Check:** each generated file opens with a do-not-edit line naming its generator; each style
  tool has a named exclusion list. A violation is a hand edit to a generated file, a generated
  file with no banner, or an imported file reformatted in history.
- **Applies when:** a codebase commits generated files or vendors third-party sources.
- **Don't apply when:** all code is first-party and hand-written, or generated output is never
  committed.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-MOD-008: Build every public header from one skeleton: licence block, `# Category` overview, `SDL_<name>_h_` guard, `<SDL3/...>` includes only, `SDL_begin_code.h` and an `extern "C"` block, the declarations, then the closing `extern "C"`, `SDL_close_code.h` and `#endif /* SDL_<name>_h_ */`.

- **Rationale:** a header with a fixed frame can be read by regex tools (wikiheaders, gendynapi),
  works from C++ with nothing done by the caller, and always sets and restores compiler state
  around its declarations. The begin/close pair pushes and pops structure packing, so an app that
  includes SDL with its own `#pragma pack` set still gets SDL's ABI, and the pair fails the build
  when nested or unmatched. Only `SDL_stdinc.h` pulls in system headers, so every header gets the
  same basic types through one path.
- **Evidence:**
  - `include/SDL3/SDL_init.h:22-23` category comment, `:49-50` guard, `:52-54` SDL3 includes
    only, `:56-60` begin_code and `extern "C"`, `:502-508` close sequence.
  - `include/SDL3/SDL_error.h:48,53-57,220-226` and `include/SDL3/SDL_iostream.h:24-25,35,38-46,1378-1384`:
    the same frame. `include/SDL3/SDL_mutex.h:22-26,273-277,1111-1117`: the same frame with the
    guard placed before the category comment.
  - `include/SDL3/SDL_begin_code.h:36-40`: `#error Nested inclusion of SDL_begin_code.h`;
    `include/SDL3/SDL_close_code.h:30-33`: `#error SDL_close_code.h included without matching
    SDL_begin_code.h`.
  - `include/SDL3/SDL_begin_code.h:415-436`: packing pushed, with the reason in a comment;
    `include/SDL3/SDL_close_code.h:35-41`: popped.
  - Search (run for this merge) over the 23 in-scope public headers that declare things
    (all of area B's list except the begin/close pair and `SDL_platform_defines.h`, plus
    `SDL_asyncio.h`): each has the licence, exactly one `# Category` comment, one `extern "C" {`,
    one begin_code and one close_code include, an `SDL_<name>_h_` guard, and ends
    `#endif /* SDL_<name>_h_ */`. The only non-`<SDL3/...>` includes outside `SDL_stdinc.h` are
    platform intrinsics behind `#if` (`include/SDL3/SDL_assert.h:162` `<signal.h>`,
    `include/SDL3/SDL_atomic.h:291,327`, `include/SDL3/SDL_thread.h:52`); no header uses
    `#include "..."`.
  - Strength: Area B only.
- **Check:** compare each public header with the sequence above. A violation is a missing
  `extern "C"` block, a guard in another style (`_SDL_FOO_H`), declarations outside the begin/close
  bracket, a closing `#endif` with no comment naming the guard, a system header pulled into a
  subsystem header without a platform guard, or a quoted include.
- **Applies when:** a C library ships many public headers consumed by tools, by C++ or by other
  languages, and public structs must keep one layout whatever the includer's settings.
- **Don't apply when:** the headers are internal to one program, are generated by another tool,
  or wrap one system API whose types they must expose.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-MOD-009: Declare every exported function as `extern SDL_DECLSPEC <type> SDLCALL SDL_Name(...)`, so export visibility and calling convention come from macros.

- **Rationale:** one spelling marks the symbol for export and fixes the calling convention, so an
  app and SDL built with different compilers or flags still agree. It also makes public entry
  points easy to find with grep, which the dynamic-API generator relies on.
- **Evidence:**
  - `include/SDL3/SDL_begin_code.h:69-81`: "SDL uses this macro for all its public functions";
    `:83-102` documents `SDLCALL`.
  - `include/SDL3/SDL_init.h:500`, `include/SDL3/SDL_mutex.h:320`, `include/SDL3/SDL_iostream.h:282`:
    examples.
  - Search (run for this merge): all 541 `extern SDL_DECLSPEC` declarations in the 23
    in-scope public headers; the only other `extern` is `include/SDL3/SDL_atomic.h:169`, a
    compiler intrinsic declared under a platform `#ifdef`.
  - Strength: Area B only.
- **Check:** grep public headers for `^extern`. Every function declaration carries both macros.
  A bare `extern int foo(...)`, or one macro missing, is a violation.
- **Applies when:** a shared library has to work across compilers or ABIs and wants
  hidden-by-default visibility.
- **Don't apply when:** the library is static-only and built together with its single consumer.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-MOD-010: Call C library facilities only through their `SDL_` wrappers, even inside the library, and mark each deliberate raw call with the fixed comment a CI script checks for.

- **Rationale:** SDL must build without a C runtime, must honour an application-supplied
  allocator, and should behave the same everywhere (formatting, allocation, environment). One
  choke point, `src/stdlib`, keeps those guarantees; a mechanical check stops drift; the marker
  comment makes each exception visible and explains it to the next reader.
- **Evidence:**
  - `src/SDL_hints.c:92` `SDL_getenv`, `src/SDL_log.c:635` `SDL_vsnprintf`, and
    `src/dynapi/SDL_dynapi.c:436`, where even the jump-table copy uses `jump_table.SDL_memcpy` (A).
  - `src/stdlib/SDL_string.c:786-789`: `SDL_strlen` is where the raw `strlen` lives;
    `src/stdlib/SDL_getenv.c:143` `SDL_strdup`, `src/stdlib/SDL_iconv.c:224` `SDL_malloc`,
    `src/cpuinfo/SDL_cpuinfo.c:397` `SDL_strncmp` (C).
  - `src/thread/SDL_thread.c`, `src/events/SDL_events.c`, `src/audio/SDL_audio.c` use the
    wrappers throughout (15, 57 and 31 calls to the common ones) (D, E, F).
  - `src/test/SDL_test_harness.c:148-153`: `SDL_strlen`, `SDL_malloc` in the test library (G).
  - `build-scripts/check_stdlib_usage.py:32-155`: about 120 libc names that must be called as
    `SDL_<name>`; `:157-163` `printf`/`sprintf`/`puts` and friends banned outright;
    `:240-258` accepts only a same-line comment `This should NOT be SDL_<name>` or
    `Allow unsafe stdlib`; `:290-291` tells the author which to add (G).
  - `.github/workflows/generic.yml:435-441`: the script runs in the "Check Sources" CI step (G).
  - Marked exceptions: `src/SDL_utils.c:34` `free(ptr);  // This should NOT be SDL_free()`
    (Emscripten-owned memory); `src/dynapi/SDL_dynapi.c:547` raw `getenv`, with the reason at
    `:540` (it runs before the app can set its allocator).
  - Search (run for this merge) over the in-scope tree outside `src/stdlib` for bare `malloc`,
    `free`, `strlen`, `strcmp`, `memcpy`, `memset`, `getenv`, `snprintf`, `strdup` and similar:
    three hits. Two are the marked exceptions above; the third,
    `src/filesystem/unix/SDL_sysfilesystem.c:336`, is an unmarked `strlen` the CI script misses
    because it sits between string literals on that line. Last-resort output to stderr uses
    `fprintf`, which has no wrapper (`src/SDL_log.c:839`, `src/SDL_assert.c:277`).
- **Check:** grep sources outside the libc layer for bare libc calls; each hit without the marker
  comment on the same line is a violation. A project with a wrapper layer but no automated check
  also falls short of the rule.
- **Applies when:** a library has its own portability or allocator layer that callers are meant
  to use.
- **Don't apply when:** the code is an application content with the host libc, or imported
  third-party code kept in upstream style.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-MOD-011: Give objects that dispatch to an implementation a function table plus one opaque private pointer, register backends in a NULL-terminated `#ifdef`-guarded bootstrap table tried in order, and have the core NULL-check optional hooks or fill them with defaults.

- **Rationale:** the core manages lifetime, locking and status without knowing the backend's data,
  and each backend defines its private struct in its own header. Adding a backend is one line,
  priority is visible in one array, and users can force a driver without rebuilding. A missing
  optional hook means "not supported here" and the core carries on with a fallback.
- **Evidence:**
  - `src/io/SDL_iostream.c:54-61`: `SDL_IOStream` holds `iface` and `userdata`;
    `src/io/SDL_iostream.c:1593-1604`: no `size` hook, so the core seeks instead; `:1419`,
    `:1719`: optional `close`/`flush` checked (F).
  - `src/io/SDL_sysasyncio.h:119-128`: `SDL_AsyncIO` holds `iface` and `userdata` (F).
  - `src/audio/SDL_sysaudio.h:372-373`: `struct SDL_PrivateAudioData *hidden`;
    `src/audio/dummy/SDL_dummyaudio.h:28-32` and `src/audio/pipewire/SDL_pipewire.h:30-43`: each
    backend defines its own; `src/audio/dummy/SDL_dummyaudio.c:40`: allocated in `OpenDevice` (F).
  - `src/audio/SDL_sysaudio.h:379-386`: the `AudioBootStrap` record (name, desc, init,
    `demand_only`, `is_preferred`); `src/audio/SDL_audio.c:28-108`: the table in priority order,
    each entry under `#ifdef SDL_AUDIO_DRIVER_<NAME>`, ending in `NULL`;
    `src/audio/SDL_audio.c:1036-1078`: walks the comma-separated `SDL_HINT_AUDIO_DRIVER`, with
    legacy aliases at `:1053-1057`; `:1080-1098`: automatic selection skips `demand_only`;
    `src/audio/pipewire/SDL_pipewire.c:1483-1488`: a "preferred" and a plain record (F).
  - `src/audio/SDL_audio.c:939-956`: `FILL_STUB` gives every unset driver hook a default, so
    the core calls hooks without per-call checks (F).
  - `src/events/SDL_events.c:1195-1203` (`SendWakeupEvent` checked), `:1849-1867` (block in the
    backend only if both hooks exist, else poll); `src/events/SDL_keyboard.c:332-333,361-362`;
    `src/events/SDL_mouse.c:889-891` (`MoveCursor`), `:2035-2038` (`FreeCursor` hook or plain
    `SDL_free`); `src/events/SDL_mouse_c.h:75-92`: the hook table, one comment per hook (E,
    calling into the out-of-scope video and mouse backends).
  - Exception: mandatory hooks are called unchecked, e.g. `_this->PumpEvents` at
    `src/events/SDL_events.c:1588-1589`.
  - Strength: Areas E and F only.
- **Check:** each dispatching object has an interface table and one opaque pointer that only the
  implementation dereferences; each backend exports one bootstrap record; every call through an
  optional hook has a NULL check or a filled-in default. A violation is core code reaching into
  `hidden`/`userdata`, a backend adding fields to the shared struct, backends picked by `if/else`
  chains in the core, or an unchecked call to an optional hook.
- **Applies when:** a core manages objects whose behaviour comes from interchangeable,
  runtime-selectable implementations of uneven capability.
- **Don't apply when:** the implementation set is closed and small (a tagged union is clearer), or
  exactly one backend is compiled per build.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-MOD-012: Keep a portable generic implementation always available, built from SDL's own lower primitives, have backends fall back to it at run time or include it, and implement the whole `SDL_SYS_` contract with harmless results for missing features.

- **Rationale:** every feature works everywhere, perhaps slower. A port that has only a semaphore,
  or nothing, still gets mutexes, condition variables and TLS; a native backend that lacks one
  piece borrows the generic one; and the portable layer never needs `#ifdef`s about which hooks
  exist, because impossible operations return an error and best-effort ones a no-op success.
- **Evidence:**
  - `src/thread/generic/SDL_sysmutex.c:23` "An implementation of mutexes using semaphores";
    `src/thread/generic/SDL_syssem.c:23` semaphores from mutexes and condition variables;
    `src/thread/generic/SDL_syscond.c:23,31-40`: condition variables from semaphores, with
    `_generic` renaming so two implementations can be compiled in together (D).
  - `src/thread/pthread/SDL_systls.c:32-41`: falls back to `SDL_Generic_InitTLSData` when
    `pthread_key_create` fails (D). (The include form is seen at
    `src/thread/pthread/SDL_syssem.c:31-33`, which includes `../generic/SDL_syssem.c`, but only
    on Apple, outside scope.)
  - `src/thread/generic/SDL_systhread.c:27-61`: thread creation fails with "Threads are not
    supported on this platform", priority returns true, `GetCurrentThreadName` returns false;
    `src/thread/generic/SDL_syssem.c:27-34`: error-returning semaphores under
    `SDL_THREADS_DISABLED` (D).
  - `src/io/SDL_sysasyncio.h:139-142`: "the generic version is always available, since it is
    almost always needed as a fallback"; `src/io/generic/SDL_asyncio_generic.c:448-463`: it also
    supplies the `SDL_SYS_` entry points when no other backend exists (F).
  - `src/io/io_uring/SDL_asyncio_liburing.c:550-561`: "can't use liburing? Use the generic
    threadpool implementation instead" (F; the io_uring backend itself is outside the listed
    directories, cited for the hook).
  - `src/io/SDL_iostream.c:672`: "There's no fd_size because SDL_GetIOSize emulates it";
    `src/audio/SDL_audio.c:104-106`: the dummy driver is last in the table (F).
  - Strength: Areas D and F only.
- **Check:** for each optimised backend, look for a run-time path to the generic one; generic
  fallbacks call SDL primitives, not OS APIs; each backend defines every function in its
  `SDL_sys*.h`. A violation is an optimised backend that fails outright when its facility is
  missing, a fallback that duplicates OS code, a backend that copies a generic file instead of
  including or calling it, or a missing hook papered over with `#ifdef` in shared code.
- **Applies when:** a feature has a fast platform path and a slow portable one, and a backend
  contract is shared by ports of uneven capability.
- **Don't apply when:** the portable path would give wrong results rather than slower ones, or a
  missing feature must be caught at build time because a silent stub would hide a broken port.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-MOD-013: Ship the test framework as its own static library, and put each subsystem's automated tests in one `testautomation_<subsystem>.c` that exports exactly one suite object, declared in a shared header and listed once in the runner's NULL-terminated array.

- **Rationale:** tests and outside users link the same harness, assertion and fuzzing code without
  it growing the shipped library or its ABI. A new suite is added in three predictable places, and
  everything else in a test file stays `static`, so test files cannot collide.
- **Evidence:**
  - `CMakeLists.txt:537-542`: `add_library(SDL3_test STATIC)` with its own alias;
    `CMakeLists.txt:4581-4586`: installed and exported as a separate `SDL3testTargets` set.
  - `include/SDL3/SDL_test_harness.h:25` and `include/SDL3/SDL_test_assert.h:25`: "part of the
    SDL test library, not the main SDL library".
  - `test/CMakeLists.txt:186`: every test links `SDL3::SDL3_test` and SDL;
    `test/CMakeLists.txt:368-369`: all `testautomation*.c` globbed into one executable.
  - `test/testautomation_suites.h:15-41`: one `extern SDLTest_TestSuiteReference` per suite;
    `test/testautomation.c:25-54`: the single NULL-terminated list.
  - `test/testautomation_properties.c:414`, `test/testautomation_iostream.c:929`,
    `test/testautomation_timer.c:202`, `test/testautomation_events.c:340`: the one non-static
    object per file.
  - Search (run for this merge): 27 of the 28 `test/testautomation_*.c` files define exactly one
    `SDLTest_TestSuiteReference`; the 28th is the runner.
  - Strength: Area G only.
- **Check:** no harness symbol is compiled into the product library; every test file exports one
  suite symbol, and case functions and references are `static`. A violation is an extra
  non-static symbol, or a suite missing from the runner list.
- **Applies when:** a library has a reusable in-house harness, and many suites share one runner.
- **Don't apply when:** the tests are a single program, or the framework discovers tests itself.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## NAM: Naming

### SDL-NAM-001: Prefix every non-static function with `SDL_`: public and cross-file functions are `SDL_` plus PascalCase verb-noun, C-library replacements keep the exact lower-case libc name, backend hooks are `SDL_SYS_` and generic fallbacks `SDL_Generic_`; only `static` helpers may drop the prefix.

- **Rationale:** a C library shares one link namespace with its users, and one prefix with one
  word order makes SDL symbols obvious and predictable. The case after the prefix tells a caller
  which contract applies: PascalCase functions follow SDL's bool-and-error-string contract, while
  lower-case ones promise libc semantics. The layer prefix tells a reader where a function is
  defined and who may call it without opening a header.
- **Evidence:**
  - `src/SDL_hints.c:105,258` (`SDL_SetHintWithPriority`, `SDL_GetHint`),
    `src/SDL_hashtable.c:69,293` (`SDL_CreateHashTable`, `SDL_InsertIntoHashTable`); libc-style
    `SDL_startswith` at `src/SDL_utils.c:140`; static helpers without the prefix:
    `GetHintProperties` (`src/SDL_hints.c:62`), `find_item` (`src/SDL_hashtable.c:117`) (A).
  - `docs/README-migration.md:37`: "This only applies to camel case functions ... Lower case
    functions like SDL_strcmp() ... matching their C runtime counterpart";
    `include/SDL3/SDL_stdinc.h:2635,3254` (`SDL_memcpy`, `SDL_strlen`),
    `include/SDL3/SDL_iostream.h:530` (`SDL_GetIOSize`) (B).
  - `src/stdlib/SDL_stdlib.c:54` `SDL_atan2f` and `src/stdlib/SDL_string.c:1030` `SDL_strlcpy`
    beside `src/stdlib/SDL_getenv.c:171` `SDL_GetEnvironmentVariable`;
    `src/atomic/SDL_atomic.c:94` `SDL_CompareAndSwapAtomicInt`; `src/cpuinfo/SDL_cpuinfo.c:655,1093`
    (`SDL_GetNumLogicalCPUCores`, `SDL_HasSSE`) (C).
  - `src/thread/SDL_systhread.h:39-71` (`SDL_SYS_CreateThread` ...), `src/thread/SDL_thread_c.h:99`
    (`SDL_Generic_InitTLSData`), static `ThreadValid` at `src/thread/SDL_thread.c:323` and
    `CheckMonotonicTime` at `src/timer/unix/SDL_systimer.c:65` (D).
  - `src/events/SDL_keyboard_c.h:63-69`, `src/events/SDL_mouse.c:685`: cross-file
    `SDL_SendKeyboardKey`, `SDL_SendMouseMotion` (E).
  - `src/filesystem/SDL_sysfilesystem.h:26-38` (`SDL_SYS_*`), `src/io/SDL_iostream.c:1395`
    (`SDL_OpenIO`) (F).
  - Search (run for this merge) for non-static function definitions in the in-scope tree without
    the `SDL_` prefix: the exceptions are compiler-runtime replacements that must keep the
    runtime's name (`memcpy`/`memset`/`memmove` in `src/stdlib/SDL_memcpy.c:97` and siblings, and
    Windows-only `src/stdlib/SDL_mslibc.c`), platform entry points (`src/SDL.c:969`,
    `src/SDL_utils.c:32`), and one recorded slip: the audio core exports unprefixed internal
    functions (`src/audio/SDL_audiotypecvt.c:849` `ConvertAudioToFloat`,
    `src/audio/SDL_audiocvt.c:237` `ConvertAudio`, `src/audio/SDL_audio.c:200,634`
    `OnAudioStreamCreated`, `UnrefPhysicalAudioDevice`). Non-static global variables are
    prefixed too (`src/events/SDL_events.c:163` `SDL_event_lock`, `src/SDL_utils.c:187`
    `SDL_object_validation`), apart from driver bootstrap records (SDL-NAM-008).
  - Not part of the rule: file-static variables are mixed. 61 of 167 in-scope file statics
    outside `src/stdlib` carry `SDL_` (mostly in `src/*.c` and `src/events/`, e.g.
    `src/events/SDL_keyboard.c:60` `SDL_keyboard`); the audio, I/O and filesystem files use none
    (e.g. `src/timer/SDL_timer.c:543` `tick_start`, `src/events/SDL_mouse.c:45`
    `track_mouse_down`).
- **Check:** list the library's external symbols; each starts with `SDL_`, PascalCase reads
  verb-then-noun, and a lower-case name mirrors a real libc function and its semantics. A
  violation is an external symbol without the prefix, a backend hook not named `SDL_SYS_`, a
  libc-named function with SDL semantics, or a PascalCase function returning libc-style codes.
- **Applies when:** writing a C library that shares a flat symbol namespace and has both a libc
  replacement layer and an API of its own.
- **Don't apply when:** the language has namespaces or modules that already scope names.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-NAM-002: Name opposite operations with fixed verb pairs: `Create`/`Destroy` for objects, `Init`/`Quit` for subsystem state, `Open`/`Close` for streams and devices, `Load`/`Unload`, `Lock`/`Unlock`, `Add`/`Remove`, `Get`/`Set`; never call an object's teardown `Free`.

- **Rationale:** a reader who finds one half of a pair can guess the other, an auditor can check
  that every acquire has a release, and "free" never sits ambiguously between releasing raw
  memory (`SDL_free`) and tearing down an object. SDL keeps the pattern even when it reads oddly
  (`SDL_QuitQuit`), and SDL3 renamed its old `SDL_Free*` object functions to fit.
- **Evidence:**
  - `src/SDL_hashtable.c:69,458` (`SDL_CreateHashTable`/`SDL_DestroyHashTable`),
    `src/SDL_properties.c:311,328` (`SDL_LockProperties`/`SDL_UnlockProperties`),
    `src/SDL_hints.c:317,374` (`SDL_AddHintCallback`/`SDL_RemoveHintCallback`),
    `src/SDL_log_c.h:28-29` (`SDL_InitLog`/`SDL_QuitLog`) (A).
  - `docs/README-migration.md:292` `SDL_FreeAudioStream() => SDL_DestroyAudioStream()`, `:1183`
    `SDL_FreeCursor() => SDL_DestroyCursor()`; `include/SDL3/SDL_properties.h:134,579`. No
    in-scope public header declares an `SDL_Free*` function (search run for this merge) (B).
  - `src/stdlib/SDL_getenv.c:89,334` (`SDL_CreateEnvironment`/`SDL_DestroyEnvironment`);
    `src/stdlib/SDL_getenv_c.h:23-24` (`SDL_InitEnvironment`/`SDL_QuitEnvironment`) (C).
  - `src/thread/pthread/SDL_sysmutex.c:28,54`; `src/timer/SDL_timer_c.h:32-35` (`SDL_InitTicks`,
    `SDL_QuitTicks`, `SDL_InitTimers`, `SDL_QuitTimers`); `src/loadso/dlopen/SDL_sysloadso.c:35,75`
    (`SDL_LoadObject`/`SDL_UnloadObject`); `src/timer/SDL_timer.c:361,371` (`SDL_AddTimer`/
    `SDL_RemoveTimer`) (D).
  - `src/events/SDL_events_c.h:72-73,77-78` (`SDL_InitEvents`/`SDL_QuitEvents`,
    `SDL_InitQuit`/`SDL_QuitQuit`); `src/events/SDL_keyboard_c.h:35,87` (E).
  - `src/io/SDL_iostream.c:1395,1415` (`SDL_OpenIO`/`SDL_CloseIO`); `src/audio/SDL_audio.c:2008,1805`
    (`SDL_OpenAudioDevice`/`SDL_CloseAudioDevice`); `src/filesystem/SDL_filesystem_c.h:25-26` (F).
- **Check:** each `Create`, `Init`, `Open`, `Load`, `Lock` or `Add` function has a partner with the
  paired verb and the same noun. A violation is mixed vocabulary (`New`/`Free`, `Open`/`Destroy`,
  `Init`/`Shutdown`, `Deinit`, `Cleanup`) or an object teardown named `Free`.
- **Applies when:** any API with acquire and release operations over many resource kinds.
- **Don't apply when:** the language manages release itself (destructors, `with` blocks); even
  then keep the names consistent.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-NAM-003: In public headers, name enum values `SDL_<TYPE>_<VALUE>` in upper case, and give every typedef'd struct, enum or union a tag identical to its typedef name on the `typedef` line.

- **Rationale:** a value's prefix identifies its enum and values of different enums never collide
  in C's flat namespace. The doc tool is not a C parser and finds the name on the first line, and
  identical tag and typedef names make forward declarations and C++ use straightforward.
- **Evidence:**
  - `include/SDL3/SDL_iostream.h:53-55`: `typedef enum SDL_IOStatus` with `SDL_IO_STATUS_READY`.
  - `include/SDL3/SDL_properties.h:73-75` (`SDL_PROPERTY_TYPE_*`), `include/SDL3/SDL_mutex.h:975-977`
    (`SDL_INIT_STATUS_*`), `include/SDL3/SDL_log.h:130-132` (`SDL_LOG_PRIORITY_*`),
    `include/SDL3/SDL_events.h:90` (`SDL_EVENT_QUIT`).
  - `include/SDL3/SDL_iostream.h:92` `typedef struct SDL_IOStreamInterface`;
    `include/SDL3/SDL_mutex.h:1039` `typedef struct SDL_InitState`; `include/SDL3/SDL_events.h:343`.
  - `docs/README-documentation-rules.md:242-265`: "Struct/union/enum typedefs must have the name
    on the first line ... wikiheaders will complain loudly".
  - Search (run for this merge) over the 23 in-scope public headers: 75 `typedef` bodies matched,
    every tag equal to its typedef name; no anonymous `typedef struct {`/`typedef enum {` outside
    doc-comment examples.
  - Scope limit: internal headers do not follow it. `src/SDL_error_c.h:30-33` is an anonymous
    enum with `SDL_ErrorCodeNone` values, `src/SDL_utils_c.h:60` and
    `src/events/SDL_windowevents_c.h:31` are anonymous, and `src/audio/SDL_wave.h:105-108` uses
    unprefixed `RiffSizeNoHint`.
  - Strength: Area B only.
- **Check:** grep public headers for `typedef (struct|enum|union)\s*\{` and for tags that differ
  from the typedef name; check that every enum's values share one prefix derived from the type.
  Any of these is a violation.
- **Applies when:** C headers are parsed by tools or included from C++, in a flat namespace for
  enum constants.
- **Don't apply when:** the language scopes enum members (C++ `enum class`, Rust, PHP enums), or
  the types are private to implementation files.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### SDL-NAM-004: Name property keys `SDL_PROP_<OBJECT>_<NAME>_<TYPE>` with the dotted value `"SDL.<object>.<name>"`, defined straight after the function that uses them, and make each hint macro `SDL_HINT_<NAME>` expand to `"SDL_<NAME>"`, which is also its environment variable.

- **Rationale:** the property macro's suffix says which typed getter or setter to call, and the
  dotted value gives a namespace (`SDL.` for SDL's keys, `SDL.internal.` for private ones).
  Placing keys after their function lets the doc tool attach them to that page. For hints, the C
  symbol, the hint key and the environment variable are one name, so users can set a hint from
  the shell without looking anything up.
- **Evidence:**
  - `include/SDL3/SDL_properties.h:377-380`: the `SDL.` / `SDL.internal.` convention.
  - `include/SDL3/SDL_init.h:469-477`: `SDL_SetAppMetadataProperty` followed by its seven
    `SDL_PROP_APP_METADATA_*_STRING` keys; `include/SDL3/SDL_iostream.h:282-288`;
    `include/SDL3/SDL_thread.h:286-291`.
  - `docs/README-documentation-rules.md:118-128`: "Defines right below typedefs and functions bind".
  - `include/SDL3/SDL_hints.h:394,416`: `SDL_HINT_AUDIO_DEVICE_APP_ICON_NAME
    "SDL_AUDIO_DEVICE_APP_ICON_NAME"` and similar.
  - `src/SDL_hints.c:92`: the hint name is looked up directly with `SDL_getenv(name)` (A).
  - `src/events/SDL_mouse_c.h:33`: an internal key, `SDL_PROP_SURFACE_MONOCHROME_CURSOR_BOOLEAN
    "SDL.internal.surface.monochrome_cursor"`, follows the same scheme (E).
  - Search (run for this merge): all 40 `SDL_PROP_` defines in the in-scope public headers match
    `_(STRING|NUMBER|POINTER|BOOLEAN|FLOAT) "SDL.`; all 278 `SDL_HINT_` defines have the value
    `"SDL_" + <NAME>`.
  - Strength: A public-header convention; outside B it shows only in the hint lookup and one internal key, which is not enough to call it held across the code.
- **Check:** grep the key macros and compare each name with its value. A violation is a key
  without a type suffix, a suffix that disagrees with how the key is read, a value outside the
  library's namespace, or a hint whose string differs from its macro name.
- **Applies when:** an API passes extensible options as string-keyed typed bags, or runtime
  configuration keys can also come from the environment.
- **Don't apply when:** options are fixed struct fields, or keys are private and never typed by
  users.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-NAM-005: Put the unit in the name of every time value: `MS`/`NS` suffixes on functions, parameters and constants, and `SDL_<A>_TO_<B>` macros for conversions.

- **Rationale:** SDL mixes millisecond public calls with nanosecond internals. Without a unit in
  the name, a wrong-unit bug compiles silently and is off by a factor of a thousand or a million;
  with it, every call site shows the unit.
- **Evidence:**
  - `include/SDL3/SDL_timer.h:141` `SDL_MS_TO_NS`, `:213` `SDL_GetTicksNS`, `:283` `SDL_DelayNS`,
    `:432` `SDL_AddTimerNS`; `include/SDL3/SDL_mutex.h:791` and `include/SDL3/SDL_events.h:1481`:
    `Sint32 timeoutMS` (B).
  - `src/thread/SDL_thread.c:568-577`: `SDL_WaitSemaphoreTimeout(..., Sint32 timeoutMS)` converts
    and calls `SDL_WaitSemaphoreTimeoutNS(sem, timeoutNS)`; `src/timer/SDL_timer.c:361,366,677,682`:
    `SDL_AddTimer`/`SDL_AddTimerNS`, `SDL_Delay`/`SDL_DelayNS`; `src/core/unix/SDL_poll.c:33,67`:
    internal `SDL_IOReady(..., Sint64 timeoutNS)` converting with `SDL_NS_TO_MS`;
    `src/time/SDL_time.c:187` `SDL_SECONDS_TO_NS` (D).
  - `src/events/SDL_events.c:57-66`: `ENUMERATION_POLL_INTERVAL_NS`, `EVENT_POLL_INTERVAL_NS
    SDL_MS_TO_NS(1)`; `:1673`: internal `SDL_WaitEventTimeout_Device(..., Sint64 timeoutNS)` (E).
  - `src/io/SDL_asyncio.c:269`, `src/io/generic/SDL_asyncio_generic.c` (`wait_results(...,
    Sint32 timeoutMS)`): the unit carried into the backend hook (F).
  - Exceptions: `src/thread/pthread/SDL_syscond.c:121` uses the literal `1000000000`; the dummy
    audio driver's `io_delay` field gives its unit only in a comment
    (`src/audio/dummy/SDL_dummyaudio.h:31`, set at `src/audio/dummy/SDL_dummyaudio.c:52`). A plain
    `SDL_Delay` is accepted because milliseconds are the documented default and it has an `NS` twin.
- **Check:** every parameter, variable, constant or function that holds or takes a duration names
  its unit, and conversions go through named macros. A violation is a bare `timeout`, `delay` or
  `interval` with no suffixed twin, or a literal `1000000`.
- **Applies when:** an API takes or returns durations or timestamps as plain numbers, especially
  in more than one resolution.
- **Don't apply when:** the language has a duration type that carries the unit (`std::chrono`, Go
  `time.Duration`); use the type instead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-NAM-006: Mark variants of a public function with fixed suffixes: `_IO` for the twin that takes an `SDL_IOStream` instead of a path, `V` for the `va_list` twin, `WithProperties` for the extensible form, `_unsafe` for the twin that is not thread-safe, and `_r` for the twin that takes explicit caller state.

- **Rationale:** the base name stays the simple common call, each family of variants is spelled
  the same way everywhere so callers can guess its name, and danger or reentrancy is visible at
  every call site rather than only in the docs.
- **Evidence:**
  - `include/SDL3/SDL_iostream.h:732,755` `SDL_LoadFile_IO`/`SDL_LoadFile`;
    `include/SDL3/SDL_audio.h:2296` `SDL_LoadWAV_IO`.
  - `include/SDL3/SDL_error.h:89,108` `SDL_SetError`/`SDL_SetErrorV`;
    `include/SDL3/SDL_iostream.h:666,686` `SDL_IOprintf`/`SDL_IOvprintf`.
  - `include/SDL3/SDL_thread.h:286` `SDL_CreateThreadWithProperties`.
  - `include/SDL3/SDL_stdinc.h:1966` `SDL_getenv_unsafe`, documented at `:1959` "This function is
    not thread safe, consider using SDL_getenv() instead"; `src/stdlib/SDL_getenv.c:636` the safe
    `SDL_getenv` goes through the locked environment object.
  - `src/stdlib/SDL_random.c:64,91` `SDL_rand_bits_r`, `SDL_rand_r` take `Uint64 *state`;
    `include/SDL3/SDL_stdinc.h:4625-4626` thread-safe "as long as the state pointer isn't
    shared"; `include/SDL3/SDL_stdinc.h:2181` `SDL_qsort_r`.
  - The implementations carry the same names in their own areas (`src/SDL_error.c:40`,
    `src/io/SDL_iostream.c:1429`, `src/audio/SDL_wave.c:2088`), but no internal-only function
    uses these suffixes, so the convention is decided in the public headers.
  - Strength: Area B.
- **Check:** find variant functions and confirm they use the house suffix. A violation is an
  `SDL_LoadFileFromStream` or `SDL_SetErrorList` beside the convention, or a function touching
  unlocked process-global state with a plain name and no safe alternative.
- **Applies when:** an API offers several input forms of one operation, or mixes global-state
  convenience calls with reentrant ones.
- **Don't apply when:** overloading or default arguments express the variants, or everything is
  fully thread-safe or context-based.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-NAM-007: Name hint-change callbacks `SDL_<Setting>Changed` (a backend's `<DRIVER>_<Setting>Changed`) as `static void SDLCALL` with the `(userdata, name, oldValue, hint)` signature and the owning state as userdata, and name every internal event generator `SDL_Send<What>`.

- **Rationale:** settings are applied reactively; a uniform callback name and signature show which
  hint feeds which field, and passing the state struct as userdata keeps the callback off the
  globals. Backends find event entry points by name, and a reader knows that any `SDL_Send*` call
  may update state, run watchers and queue an event.
- **Evidence:**
  - `src/SDL_log.c:143,158` `SDL_LoggingChanged`; `src/SDL_utils.c:189,233`
    `SDL_InvalidParamChecksChanged` (A).
  - `src/timer/SDL_timer.c:578,606-607` `SDL_TimerResolutionChanged` (D).
  - `src/events/SDL_events.c:450,461,468,481` (`SDL_AutoUpdateJoysticksChanged`,
    `SDL_AutoUpdateSensorsChanged`, `SDL_PollSentinelChanged`, `SDL_EventLoggingChanged`);
    `src/events/SDL_keyboard.c:66` `SDL_KeycodeOptionsChanged` casting userdata to
    `SDL_Keyboard *`; `src/events/SDL_mouse.c:49-218`: fifteen mouse callbacks, all
    `SDL_Mouse*Changed`-style; `src/events/SDL_pen.c:122` (E).
  - `src/audio/pipewire/SDL_pipewire.c:1157,1318` `PIPEWIRE_StreamNameChanged`, registered with
    the device as userdata (F).
  - Search (run for this merge): all 25 hint callbacks in the in-scope tree are
    `static void SDLCALL ...Changed(void *userdata, const char *name, const char *oldValue, ...)`.
  - `src/events/SDL_keyboard_c.h:63-69,78-84` (`SDL_SendKeyboardKey` and variants,
    `SDL_SendKeyboardText`, `SDL_SendEditingText`); `src/events/SDL_events_c.h:56-70`
    (`SDL_SendAppEvent`, `SDL_SendKeymapChangedEvent`, `SDL_SendQuit`);
    `src/events/SDL_windowevents_c.h:42`; `src/events/SDL_mouse.c:685`; `src/events/SDL_touch.c:340` (E).
  - Scope note: the `SDL_Send` half is held in E only. The audio core queues its device events
    itself rather than through an `SDL_Send*` function (`src/audio/SDL_audio.c:765,828`).
  - Strength: On the hint-callback half, areas A, D, E, F.
- **Check:** callbacks passed to `SDL_AddHintCallback` match the pattern and signature; every
  externally visible function that ends in pushing an event is `SDL_Send...`. A violation is a
  different callback name pattern, a callback that reaches for globals when userdata would do, or
  an event producer named `Post...`, `Emit...`, `Queue...` or `Handle...`.
- **Applies when:** runtime configuration is pushed to modules through change callbacks, and many
  producers feed one event core.
- **Don't apply when:** configuration is read once at start-up, or there is one producer and the
  verb adds nothing.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-NAM-008: Name backend entry points `<DRIVER>_<EntryPoint>` (upper-case driver tag, then the interface field name), the registration record `<DRIVER>_bootstrap`, runtime-loaded library symbols `<DRIVER>_<library_symbol>`, and the static functions of one interface variant `<variant>_<operation>` in lower case.

- **Rationale:** a function's driver or variant and its role are readable from the name alone;
  the operation part matches the interface field it is assigned to; variants group together in a
  file holding several; and loaded symbols never clash with the real library prototypes.
- **Evidence:**
  - `src/audio/dummy/SDL_dummyaudio.c:105-110` (`impl->OpenDevice = DUMMYAUDIO_OpenDevice;` and
    siblings), `:130` `DUMMYAUDIO_bootstrap`.
  - `src/audio/pipewire/SDL_pipewire.c:1434-1443` (`PIPEWIRE_OpenDevice`, `PIPEWIRE_GetDeviceBuf`),
    `:61-64` (`PIPEWIRE_pw_init` and other loaded symbols), `:1483-1488` (bootstrap records).
  - `src/io/SDL_iostream.c:520-641` `fd_*`, `:739-842` `stdio_*`, `:907-975` `mem_*`,
    `:1278-1341` `dynamic_mem_*`; `src/io/generic/SDL_asyncio_generic.c:271-353`
    `generic_asyncio_*` and `generic_asyncioqueue_*`.
  - Search (run for this merge): 22 audio backend files assign `impl->OpenDevice =` in this form.
  - Strength: Area F.
- **Check:** in a backend file every function assigned into the driver struct matches
  `^[A-Z0-9]+_[A-Z][A-Za-z]+$`; function pointers assigned to `iface.read`, `iface.seek` and
  similar share one lower-case prefix per variant.
- **Applies when:** many backends or variants implement one interface in C, where there is no
  namespace.
- **Don't apply when:** the language has modules or namespaces, or each variant lives in its own
  file and namespace.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### SDL-NAM-009: Prefix test-library functions and types with `SDLTest_` and harness constants with `TEST_`/`ASSERT_`, and name each test case `<suite>_<case>` with that exact identifier as its name string.

- **Rationale:** the test library sits beside the `SDL_` namespace without colliding, and a reader
  can tell product API from scaffolding. `--filter`, the disabled-test listing and the printed
  repro command all work on the name string, so it must be the identifier a developer greps for.
- **Evidence:**
  - `include/SDL3/SDL_test_harness.h:47` (`TEST_ENABLED` and the other `TEST_`/`TEST_RESULT_`
    constants), `:64` (`SDLTest_TestCaseSetUpFp`); `include/SDL3/SDL_test_assert.h:46`
    (`ASSERT_FAIL`); `src/test/SDL_test_fuzzer.c:46` `SDLTest_FuzzerInit`.
  - `test/testautomation_properties.c:388-390`: `properties_testBasic, "properties_testBasic"`.
  - `src/test/SDL_test_harness.c:468`: the filter matches `testCase->name`; `:774`: the repro
    line prints it.
  - Search (run for this merge): every exported function in `include/SDL3/SDL_test*.h` starts
    with `SDLTest_`; 382 of 386 case references in `test/testautomation_*.c` have identifier ==
    string, the four misses being `*_roundNumbersCases` vs `*_roundNumberCases` typos in the math
    suite.
  - Strength: Area G.
- **Check:** grep the test library's exports for names not starting `SDLTest_`; for each
  `SDLTest_TestCaseReference`, compare the first field's identifier with the second field's
  string.
- **Applies when:** a helper library ships beside a main library that owns a prefix, and tests are
  registered by hand and selected by name.
- **Don't apply when:** the language has namespaces, or the framework derives test names itself.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-NAM-010: Name build options `SDL_<FEATURE>` with a `SDL_<FEATURE>_SHARED` runtime-loading variant, detection results `HAVE_<X>`, and compile-time driver switches `SDL_<SUBSYS>_DRIVER_<NAME>`.

- **Rationale:** a feature can be traced by name alone from the CMake option, through the
  detection result, to the `#ifdef` in C.
- **Evidence:**
  - `CMakeLists.txt:350-351`: `SDL_PIPEWIRE`, `SDL_PIPEWIRE_SHARED`.
  - `cmake/sdlchecks.cmake:151-154`: `HAVE_PIPEWIRE`, then `SDL_AUDIO_DRIVER_PIPEWIRE`.
  - `include/build_config/SDL_build_config.h.cmake:280,287`: `SDL_AUDIO_DRIVER_DUMMY`,
    `SDL_AUDIO_DRIVER_PIPEWIRE`.
  - `src/audio/SDL_audio.c:28-108` and `src/audio/pipewire/SDL_pipewire.c:24`: the C side tests
    the same `SDL_AUDIO_DRIVER_<NAME>` macros (SDL-MOD-004, SDL-MOD-011).
  - Strength: Area G.
- **Check:** a new option, detection variable or config macro that breaks the pattern (for
  example `ENABLE_FOO`, or `FOO_FOUND` leaking into C) is a violation.
- **Applies when:** a build has many optional features that surface as preprocessor switches.
- **Don't apply when:** there are only a handful of options.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## API: Interface design

### SDL-API-001: Signal failure only through the return value, in fixed shapes (`bool` false for actions, `NULL` for pointers, 0 for IDs, -1 for sizes and offsets) with the reason left for `SDL_GetError()`; libc-named replacements keep the libc failure convention and do not set the SDL error.

- **Rationale:** callers learn one success test (`if (SDL_Function())`) in place of a mix of
  negative codes and zero-means-success; SDL3 converted every negative-error-code function to
  `bool` for this. Libc replacements must stay drop-in, and setting an error can allocate, which
  is wrong inside the allocator layer.
- **Evidence:**
  - `docs/README-migration.md:9`: "Functions that previously returned a negative error code now return bool".
  - `include/SDL3/SDL_init.h:224-238`: `SDL_Init` returns `bool`, "call SDL_GetError()". Search: 165 `extern SDL_DECLSPEC bool SDLCALL` declarations in the in-scope headers; the `int`-returning ones are counts, comparisons and libc replacements, not status codes.
  - `include/SDL3/SDL_iostream.h:268-282` (`NULL`), `include/SDL3/SDL_properties.h:111-118` (0 for an ID), `include/SDL3/SDL_iostream.h:550-559` (-1 for an offset).
  - `src/SDL_properties.c:181-196`: `SDL_CreateProperties` returns 0 on each failure.
  - `src/thread/SDL_thread.c:374-395`: thread creation returns `NULL` after `SDL_SetError`.
  - `src/io/SDL_iostream.c:1608-1619`: `SDL_SeekIO` returns -1 with `SDL_InvalidParamError`/`SDL_Unsupported`.
  - `src/stdlib/SDL_getenv.c:350-354`: `SDL_setenv_unsafe` returns -1 with no error set; contrast `src/stdlib/SDL_getenv.c:272-280`, where `SDL_SetEnvironmentVariable` returns `SDL_InvalidParamError(...)`.
  - `src/stdlib/SDL_iconv.c:52-53`, `:231`: iconv returns `SDL_ICONV_ERROR` / `(SDL_iconv_t)-1` like POSIX.
  - `src/stdlib/SDL_malloc.c:6543` (SDL's wrapper code, not dlmalloc): "do _not_ set an error message in here, since it will allocate memory!"
  - Exception: `src/stdlib/SDL_string.c:2509`, `SDL_vswprintf` calls `SDL_SetError` on a race between two format passes.
- **Check:** list the fallible functions and their failure value. A CamelCase function returning
  0/-1 as a status, a failure value outside the four shapes, an SDL-named function that fails with
  no error set, or a libc-named function that sets an SDL error, is a violation.
- **Applies when:** a C API has many fallible calls and a side channel for error detail, possibly
  alongside a libc-compatible layer.
- **Don't apply when:** the language has exceptions or result types.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-002: Write the short forms and variant families of an operation as one-line wrappers over one full worker (`...WithPriority`, `...WithCleanup`, `...Internal`, `...TimeoutNS`, the property-based creator), passing only defaults, flags or converted units.

- **Rationale:** one implementation per behaviour; convenience and legacy forms cannot drift from
  the full one, and new options go into the worker once.
- **Evidence:**
  - `src/SDL_hints.c:253-256`: `SDL_SetHint` calls `SDL_SetHintWithPriority(..., SDL_HINT_NORMAL)`.
  - `src/SDL_properties.c:417-430`: `SDL_SetPointerProperty` and `SDL_SetFreeableProperty` call `SDL_SetPointerPropertyWithCleanup`.
  - `src/SDL.c:601-604`: `SDL_Init` calls `SDL_InitSubSystem`.
  - `src/timer/SDL_timer.c:298`, `:361-369`: `SDL_AddTimer` and `SDL_AddTimerNS` forward to the static `SDL_CreateTimer`; `:677-685` `SDL_Delay`/`SDL_DelayNS` both call `SDL_SYS_DelayNS`.
  - `src/thread/SDL_thread.c:427-452`: `SDL_CreateThreadRuntime` and `SDL_CreateThreadWithStackSize` build a property set and call the property-based creator, which reads the keys at `:380-383`.
  - `src/events/SDL_keyboard.c:675-698`: four `SDL_SendKeyboardKey*` wrappers pass `KEYBOARD_HARDWARE`, `...|KEYBOARD_IGNOREMODIFIERS` or `KEYBOARD_AUTORELEASE` to `SDL_SendKeyboardKeyInternal` (`:500`).
  - `src/events/SDL_events.c:1284-1288` (`SDL_PeepEvents` to `...Internal`), `:1290-1293` and `:1316-1319` (single-type forms call the range forms), `:1609-1612`, `:1616-1619`, `:1749-1752` (`SDL_PollEvent`/`SDL_WaitEvent` pass 0 / -1 to `SDL_WaitEventTimeoutNS`).
  - `src/events/SDL_mouse.c:1114-1123`: both `SDL_SendMouseButton*` call `SDL_PrivateSendMouseButton`.
- **Check:** a wrapper contains only argument defaults, unit conversion, `va_start`/`va_end` and
  one call. Two public functions with copied bodies, or a wrapper repeating part of the worker's
  logic, is a violation.
- **Applies when:** an API offers simple and detailed, or legacy and current, forms of one operation.
- **Don't apply when:** the forms differ in behaviour, not only in defaults.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-API-003: Give every printf- or scanf-style variadic family one `va_list` worker (`...V`) that does all the work, and make each `...` function only `va_start`, call it, and `va_end`.

- **Rationale:** other variadic wrappers (the log levels, the dynamic-API stubs) can forward their
  arguments, and only one function formats.
- **Evidence:**
  - Search of the in-scope headers: 15 public variadic functions (`SDL_SetError`, `SDL_LogMessage` and the 8 `SDL_Log*` levels, `SDL_sscanf`, `SDL_snprintf`, `SDL_swprintf`, `SDL_asprintf`, `SDL_IOprintf`) and 7 `va_list` workers; every variadic function maps to one (`SDL_Log*` all to `SDL_LogMessageV`).
  - `src/SDL_error.c:29-40`: `SDL_SetError` is `va_start` / `SDL_SetErrorV` / `va_end`.
  - `src/SDL_log.c:521-528`, `:593-600`, `:615`: each `SDL_Log*` calls `SDL_LogMessageV`.
  - `src/SDL_assert.c:62-68`: the internal `debug_print` forwards to `SDL_LogMessageV`.
  - `src/dynapi/SDL_dynapi.c:87-96`: the dynamic-API variadic stubs call the `V` form through the jump table; `src/dynapi/SDL_dynapi_procs.h:31-48` keeps variadic functions out of the direct-jump list.
  - `src/stdlib/SDL_string.c:1504-1509`, `:1916-1922`, `:1928-1934`, `:2533-2539`: `SDL_sscanf`, `SDL_snprintf`, `SDL_swprintf`, `SDL_asprintf` call their `v` forms.
  - Exception: `src/io/SDL_iostream.c:1673-1684`, `SDL_IOprintf` formats with `SDL_vasprintf` itself rather than calling `SDL_IOvprintf`.
- **Check:** every public `...` function has a `va_list` worker and contains nothing but the
  forward. Formatting logic in the `...` version is a violation.
- **Applies when:** C APIs with printf-style functions.
- **Don't apply when:** the language forwards variadic arguments natively.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### SDL-API-004: Declare every callback type `SDLCALL` with `void *userdata` as its first parameter, take (callback, userdata) as adjacent arguments when registering, and remove a registration by matching both.

- **Rationale:** every callback carries app context the same way, one function can be registered
  several times with different data and removed one at a time with no handle to keep, and the
  calling convention is pinned, because a mismatch is hard to diagnose and on many platforms the
  compiler cannot warn about it.
- **Evidence:**
  - `include/SDL3/SDL_begin_code.h:91-95`: why callbacks must be tagged `SDLCALL` (stated).
  - Search: all 26 `SDLCALL` function-pointer typedefs in the in-scope headers use `SDLCALL`; the only untagged ones are the generic `SDL_FunctionPointer` (`include/SDL3/SDL_stdinc.h:6387`) and the platform barrier type in `SDL_atomic.h:302`.
  - Userdata first: `include/SDL3/SDL_timer.h:334`, `include/SDL3/SDL_properties.h:216`, `:543`, `include/SDL3/SDL_events.h:1536`, `include/SDL3/SDL_log.h:485`, `include/SDL3/SDL_hints.h:5261`; internal `src/SDL_hashtable.h:135`, `:173`, `:200`, `:231`; `src/io/SDL_sysasyncio.h:91-96` (every queue-interface method).
  - Adjacent pair at registration: `include/SDL3/SDL_init.h:367` (`SDL_RunOnMainThread(callback, userdata, ...)`), `src/events/SDL_events.c:1958-1966` (add and remove event watch take the same pair).
  - Removal matches both: `src/SDL_hints.c:390`; `src/events/SDL_eventwatch.c:99-100` stores both, `:119` compares both.
  - Static callbacks are tagged too: `src/stdlib/SDL_getenv.c:200`, `:215`; `src/SDL_properties.c:119`, `:231`; `src/io/SDL_iostream.c:520`. Search: 95 `static ... SDLCALL` definitions across the foundation, stdlib, thread, timer, events, io and audio sources.
  - Calls pass userdata first: `src/audio/SDL_audioqueue.c:173`, `src/audio/SDL_audiocvt.c:821`, `src/filesystem/posix/SDL_sysfsops.c:123`.
  - Exceptions (12 of the 26 public typedefs do not put `userdata` first): libc mirrors with no context (`SDL_malloc_func` family, `SDL_CompareCallback`, whose `_r` twin at `include/SDL3/SDL_stdinc.h:2128` adds userdata first), the app-callback entry points that take `appstate` first, `SDL_ThreadFunction` (`data` only), `SDL_TLSDestructorCallback` (`include/SDL3/SDL_thread.h:578`, value only), and `SDL_AssertionHandler` (`include/SDL3/SDL_assert.h:565-566`, userdata last). Internal: `SetIOPropertiesFn` at `src/io/SDL_iostream.c:52` puts it second and has no `SDLCALL`.
- **Check:** grep function-pointer typedefs and functions whose address is passed as a callback.
  A missing `SDLCALL`, a context pointer missing or not first in a new callback type, a register
  function without a context argument, or a remove that matches the function alone, is a violation.
- **Applies when:** a C API calls back into application code.
- **Don't apply when:** the language has closures.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-API-005: Make hash-table iteration callbacks return `bool`, true to continue and false to stop, and end each one with `return true;  // keep iterating.`

- **Rationale:** one stop rule for every walk over SDL's internal hash table; the fixed comment
  tells the reader the return value is not a success flag.
- **Evidence:**
  - `src/SDL_hashtable.h:209-219`: documented, "\returns true to keep iterating, false to stop iteration".
  - `src/SDL_hashtable.c:398-404`: iteration stops when the callback returns false.
  - `src/SDL_properties.c:122`, `:273`, `:843`; `src/SDL_utils.c:270`, `:301`: `return true;  // keep iterating.`
  - `src/stdlib/SDL_getenv.c:205`, `:234`: the same in the environment code.
  - `src/audio/SDL_audio.c:976`, `:1156`, `:1537`, `:1601`: the same in the audio core.
  - Search: the comment appears 16 times in the in-scope tree (properties 7, audio 4, getenv 2, utils 2, hashtable header 1).
  - Scope: public enumerators use other shapes (`SDL_EnumeratePropertiesCallback` returns `void`; `SDL_EnumerateDirectoryCallback` returns the tri-state `SDL_EnumerationResult`, `include/SDL3/SDL_filesystem.h:385-416`), so the rule covers the hash-table callback type.
- **Check:** every `SDL_HashTableIterateCallback` returns `bool` with true meaning continue, and
  ends with the comment. A callback that uses true to mean stop, or returns a success flag, is a
  violation.
- **Applies when:** a callback-based enumeration API.
- **Don't apply when:** the language has iterators or generators.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-006: Give typed lookups a `default_value` argument that is returned when the key is missing, invalid or of another type, so a lookup never fails.

- **Rationale:** the caller states the fallback at the call site and needs no error branch for
  "not set".
- **Evidence:**
  - `src/SDL_properties.c:637-656`: `SDL_GetPointerProperty` starts from `default_value` and only replaces it on a typed hit; `:703-710` number, `:765-770` boolean.
  - `src/SDL_hints.c:283-298` (`SDL_GetStringInteger`), `:300-315` (`SDL_GetStringBoolean`, `SDL_GetHintBoolean`).
  - `src/SDL.c:172`: a caller passes `NULL` as the default.
  - `include/SDL3/SDL_properties.h:405`, `:451`, `:495` with `:484-485` ("`default_value` if it is not set or not a boolean property"); `include/SDL3/SDL_hints.h:5239`. Search: 15 `default_value` parameters in `SDL_properties.h`, 2 in `SDL_hints.h`.
- **Check:** getters over optional keyed values take a default and return it on every failure
  path. A getter that sets an error or returns a sentinel for "missing" with no way to pass a
  default is a violation.
- **Applies when:** reading configuration, options or loosely typed key/value data.
- **Don't apply when:** absence is a real error the caller must handle.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-API-007: Make destroy, free, close, unlock and quit-style release functions accept `NULL` (or a zero ID) as a silent no-op, and call them unconditionally from cleanup paths.

- **Rationale:** cleanup code, including a constructor's own failure path, can release everything
  it might have created without testing each pointer; with threads disabled the generic layer even
  hands out NULL mutexes, and every lock call becomes a no-op.
- **Evidence:**
  - `src/SDL_hashtable.c:445-447`, `:458-460`: clear and destroy check `if (table)`; `:80-83` a half-built table is destroyed through the same function.
  - `src/SDL_properties.c:98-100`, `:332-334` (`SDL_UnlockProperties` returns on 0), `:904-906` (`SDL_DestroyProperties`).
  - `src/stdlib/SDL_malloc.c:6617-6621` (`SDL_free(NULL)` returns), `src/stdlib/SDL_stdlib.c:570-572`, `src/stdlib/SDL_getenv.c:334-338` (also refuses to destroy the global environment), `src/stdlib/SDL_iconv.c:779-783` (accepts the invalid handle).
  - `include/SDL3/SDL_mutex.h:333`: "if mutex is NULL, it will return immediately" (stated); `src/thread/pthread/SDL_sysmutex.c:54-64`, `src/thread/pthread/SDL_syscond.c:69-81`, `:101-102` (a wait on NULL returns `true`), `src/thread/pthread/SDL_syssem.c:69-72`, `src/thread/pthread/SDL_sysrwlock.c:48-50`, `src/loadso/dlopen/SDL_sysloadso.c:75-77`.
  - `src/events/SDL_keymap.c:222-226` (`SDL_DestroyKeymap` returns on NULL) with `:55-59` (the constructor calls it after a partial failure); `src/events/SDL_mouse.c:1686-1689`, `:2011-2013`.
  - `src/io/SDL_iostream.c:1415-1418`, `src/io/SDL_asyncio.c:284-286`, `src/audio/SDL_audiocvt.c:1514-1516`, `src/audio/SDL_audio.c:612-614`.
  - Objects that can be closed and reopened also set freed fields back to NULL: `src/audio/SDL_audio.c:1791-1798`, `src/audio/dummy/SDL_dummyaudio.c:85-87`.
  - Exception: `src/test/SDL_test_harness.c:856-860`, `SDLTest_DestroyTestSuiteRunner` dereferences its argument unconditionally.
- **Check:** call each release or sync function with NULL: it must not crash or set an error.
  A release function that dereferences its argument unconditionally, or a caller that wraps a
  release call in `if (p)`, departs from the rule.
- **Applies when:** C APIs with explicit release functions, or objects built from several
  sub-resources in sequence.
- **Don't apply when:** a null handle is always a caller bug you want reported loudly; assert there.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-008: Let the application replace a global handler with `SDL_Set<X>`, read it back with `SDL_Get<X>` (which also returns the userdata), and get the built-in one with `SDL_GetDefault<X>` or `SDL_GetOriginal<X>`.

- **Rationale:** applications can wrap or chain the built-in handler instead of reimplementing it,
  and can always get back to it.
- **Evidence:**
  - `src/SDL_assert.c:400-409`: `SDL_SetAssertionHandler`, where `NULL` restores `SDL_PromptAssertion`; `:430-441` get-default and get (with userdata). Stated at `include/SDL3/SDL_assert.h:581-582` ("or NULL for the default handler").
  - `src/SDL_log.c:843-870`: `SDL_GetDefaultLogOutputFunction`, get (callback and userdata) and set.
  - `src/stdlib/SDL_malloc.c:6520-6551` (SDL's wrapper code): get and set the memory functions; all four `NULL` restores the originals (`:6540-6541`), stated at `include/SDL3/SDL_stdinc.h:1650-1652`.
  - Declared in `include/SDL3/SDL_assert.h:612`, `include/SDL3/SDL_log.h:500`, `include/SDL3/SDL_stdinc.h:1613`, `:1635`, `:1672`.
  - Scope: "NULL restores the default" holds for assertions and memory functions, not for logging; `SDL_SetLogOutputFunction` stores a NULL callback as given (`src/SDL_log.c:862-868`).
- **Check:** each replaceable global handler has set, get and get-default (or get-original)
  functions, and the getter returns the userdata too. A setter with no way back to the built-in
  handler is a violation.
- **Applies when:** a library has a global hook (logging, assertions, memory functions).
- **Don't apply when:** the hook is per-object.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-009: Identify objects that come and go at runtime by an unsigned-integer ID typedef in which 0 is never a valid object, have ID generators skip 0 when they wrap, and return 0 as the failure value.

- **Rationale:** a stale ID can be checked against a table where a stale pointer cannot, IDs fit
  in atomics, 0 terminates ID arrays, and "no device" and "failure" share one value.
- **Evidence:**
  - `include/SDL3/SDL_audio.h:367-374`: "Zero is used to signify an invalid/null device"; `include/SDL3/SDL_keyboard.h:56-60`, `include/SDL3/SDL_mouse.h:77-81`: "The value 0 is an invalid ID"; `include/SDL3/SDL_thread.h:87-92`: TLS IDs, "0 is the invalid ID"; `include/SDL3/SDL_properties.h:66`, `:125` and `include/SDL3/SDL_timer.h:308`, `:360`: ID typedefs that return 0 on failure.
  - `src/SDL_utils.c:174-183`: `SDL_GetNextObjectID` skips 0; `src/timer/SDL_timer.c:328`, `:480`: timer IDs come from it.
  - `src/SDL_properties.c:205-213`: the property-ID counter skips 0; `:315-317` 0 is rejected.
  - `src/SDL_hints.c:43`, `:64`: the hint store's properties ID is held in an `SDL_AtomicU32`.
  - `src/audio/SDL_audio.c:373-381`: device instance IDs are a counter + 1 shifted left with flag bits.
  - `src/events/SDL_keyboard_c.h:28-32`, `src/events/SDL_mouse_c.h:26-30`: `SDL_GLOBAL_<X>_ID 0` (not tied to a device) and `SDL_DEFAULT_<X>_ID 1`; `src/events/SDL_keyboard.c:128`, `src/events/SDL_mouse.c:334`, `src/events/SDL_touch.c:247`: `SDL_assert(<id> != 0)` when adding a device.
- **Check:** ID types never hand out 0 for a real object, every allocator of IDs avoids 0 after
  wrapping, and add/register functions assert or reject 0. -1 as "none" for an unsigned ID is a
  violation.
- **Applies when:** objects are created and destroyed by the system or other threads while the
  app holds references.
- **Don't apply when:** objects are owned by the caller with strict lifetimes, or IDs come from
  an outside system where 0 is valid.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-010: Keep a simple fixed-argument constructor for the common case, put every extensible option in a `...WithProperties(SDL_PropertiesID)` form or property keys, and expose an object's runtime attributes through `SDL_Get<Object>Properties`.

- **Rationale:** new options become new property keys, not new functions or signature changes, so
  the ABI holds while features grow; SDL3 moved global hints into creation properties.
- **Evidence:**
  - `include/SDL3/SDL_thread.h:286`, `:359`: `SDL_CreateThreadWithProperties`; `src/thread/SDL_thread.c:380-383` reads `SDL_PROP_THREAD_CREATE_*` keys with defaults, and `:427-452` the positional creators build a temporary property set and call it.
  - `docs/README-migration.md:842`: `SDL_HINT_THREAD_STACK_SIZE` replaced by `SDL_CreateThreadWithProperties()` (stated).
  - `include/SDL3/SDL_init.h:405`, `:469`: `SDL_SetAppMetadata` beside `SDL_SetAppMetadataProperty`; `src/SDL.c:123-129` the simple form sets three property keys.
  - `include/SDL3/SDL_iostream.h:496`, `src/io/SDL_iostream.c:1564-1584`: `SDL_GetIOProperties`.
  - `include/SDL3/SDL_audio.h:1157`, `src/audio/SDL_audiocvt.c:475-487`: `SDL_GetAudioStreamProperties`.
- **Check:** for each constructor with optional knobs, the options go through a property set, not
  a growing parameter list or a `CreateEx2`. New positional parameters on an existing function, or
  a global switch for a per-object setting, is a violation.
- **Applies when:** a stable-ABI API must keep adding per-object options.
- **Don't apply when:** the option set is small and closed, or the language has named or default
  arguments.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-011: Make the handle a function operates on its first parameter, and put the object's name in the function name (`SDL_ReadIO(SDL_IOStream *context, ...)`, `SDL_LockMutex(SDL_Mutex *mutex)`).

- **Rationale:** the C API reads like methods, and language bindings can map functions onto
  classes mechanically.
- **Evidence:**
  - `include/SDL3/SDL_iostream.h:609`: `SDL_ReadIO(SDL_IOStream *context, ...)`; `:1138` `SDL_WriteU8(SDL_IOStream *dst, ...)`.
  - `include/SDL3/SDL_mutex.h:346`: `SDL_LockMutex(SDL_Mutex *mutex)`.
  - `include/SDL3/SDL_properties.h:270`: `SDL_SetPointerProperty(SDL_PropertiesID props, ...)`.
  - Deliberate exception: `include/SDL3/SDL_audio.h:1046`, `SDL_BindAudioStream(devid, stream)`, where the device is the target.
- **Check:** for each handle type, list the functions that take it. A handle in a later position
  when it is neither a target nor a container argument is a violation.
- **Applies when:** a procedural API is organised around object handles.
- **Don't apply when:** free functions over plain values.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-API-012: Treat every string at the API boundary (filenames, names, hint values, text input) as UTF-8 unless a function's documentation says otherwise, and process it with SDL's UTF-8 helpers.

- **Rationale:** one encoding on every platform means apps never deal with wide-character or
  codepage differences; SDL converts at the OS boundary.
- **Evidence:**
  - `docs/README-strings.md:5-6`: "Unless otherwise specified, all strings in SDL, across all platforms, are UTF-8 encoded" (stated).
  - `include/SDL3/SDL_iostream.h:232-233`: UTF-8 filenames "regardless of the underlying operating system"; `include/SDL3/SDL_filesystem.h:90`: path returned in UTF-8; `include/SDL3/SDL_thread.h:242`: thread names UTF-8.
  - `src/stdlib/SDL_string.c:259`, `:1045`: `SDL_StepUTF8` and `SDL_utf8strlcpy`, the decoding and sequence-safe copy helpers.
  - `src/filesystem/SDL_filesystem.c:248-262`: glob matching case-folds file names by stepping UTF-8 codepoints.
  - `src/events/SDL_keyboard.c:763-767`: text-input events are split with `SDL_utf8strlcpy` so no UTF-8 sequence is cut.
- **Check:** look for `wchar_t`, locale-encoded strings or per-platform encodings in public
  signatures, and for byte-wise truncation of text. A public string in another encoding without a
  documented reason is a violation.
- **Applies when:** a cross-platform API handles text, paths or names.
- **Don't apply when:** the API is a thin binding to one OS's native string type.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-013: Version every interface struct that applications fill in: its first field is `Uint32 version`, set to `sizeof` the struct by `SDL_INIT_INTERFACE()`; the library rejects a smaller version, copies the struct into its own object, and the header pins the struct's size with a compile-time assert.

- **Rationale:** function-pointer slots can be appended in later releases while old binaries keep
  working; copying lets the caller's struct be a stack temporary; the size assert stops anyone
  changing the struct by accident without handling old versions.
- **Evidence:**
  - `include/SDL3/SDL_iostream.h:92-95`: `Uint32 version` first; `:162-170`: size assert with a comment on when it must change.
  - `include/SDL3/SDL_stdinc.h:1342-1346`: `SDL_INIT_INTERFACE` zeroes the struct and sets `version = sizeof(*(iface))`; `:1338-1340` names the other interfaces that use it.
  - `src/io/SDL_iostream.c:1401-1405`: `iface->version < sizeof(*iface)` is rejected; `:1409` `SDL_copyp(&iostr->iface, iface)`.
  - `src/io/SDL_iostream.c:670-671`: internal callers use the same macro (7 uses in that file).
- **Check:** each caller-filled vtable or descriptor struct has a leading version field, an
  initialiser macro, a library-side check and a copy. A growing struct without these, or keeping
  the caller's pointer instead of copying, is a violation.
- **Applies when:** apps pass a struct of callbacks or options that will gain fields across releases.
- **Don't apply when:** the struct is internal or fixed forever.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-API-014: Make bounded string writers take the destination capacity, always NUL-terminate when the capacity is non-zero, and return the length they would have written (a NULL or zero-size destination is a sizing call); annotate buffer and format-string parameters with SDL's capacity and format macros in both header and definition.

- **Rationale:** callers detect truncation by comparing the result with the capacity and can size
  a buffer with one dry run; no write runs past the buffer; static analysers (MSVC SAL, GCC/Clang
  format checking) can verify sizes and format arguments at every call site.
- **Evidence:**
  - `src/stdlib/SDL_string.c:1030-1041`: fallback `SDL_strlcpy` copies `min(srclen, maxlen-1)`, terminates, returns `srclen`; `:1098-1108` `SDL_strlcat` returns `dstlen + srclen`.
  - `src/stdlib/SDL_string.c:2247-2248`: `SDL_vsnprintf` treats `text == NULL` as `maxlen = 0`; `:2455-2460` terminates and returns the full length; `:2572-2578` `SDL_vasprintf` resizes to "Precisely what is needed" from that return.
  - `include/SDL3/SDL_stdinc.h:3297`: `SDL_strlcpy` documented to return the source length.
  - Callers pass `sizeof`: `src/cpuinfo/SDL_cpuinfo.c:742`, `src/thread/pthread/SDL_systhread.c:151`.
  - Annotations: `src/stdlib/SDL_memcpy.c:30`, `src/stdlib/SDL_memset.c:30` (`SDL_OUT_BYTECAP`/`SDL_IN_BYTECAP`); `src/stdlib/SDL_string.c:1030`, `:1098`, `:1504`, `:1916`; `include/SDL3/SDL_stdinc.h:2635` (the header carries the same); `src/SDL_error.c:29`, `src/SDL_log.c:521` (`SDL_PRINTF_FORMAT_STRING` in the foundation).
  - Search: no `strcpy`, `strcat`, `sprintf` or `vsprintf` calls anywhere in the in-scope tree.
- **Check:** a string-producing helper that takes no capacity, returns only success/failure, or
  leaves the buffer unterminated on truncation is a violation; so is a caller passing a literal
  size instead of `sizeof(buf)`, or a pointer+length or printf-style parameter without the
  annotation macros.
- **Applies when:** C code formats or copies into caller buffers and the toolchain understands
  buffer or format annotations.
- **Don't apply when:** the language has owned, growable strings.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-API-015: Return a list as one heap block holding a 0- or NULL-terminated array (followed by any strings or structs the entries point to) that the caller frees with a single `SDL_free`, take an optional `int *count` that is set to 0 on failure, and say so in the header.

- **Rationale:** the caller can iterate by count or to the terminator, cleanup is always one call,
  partial-failure cleanup disappears, and the snapshot stays valid while devices come and go.
- **Evidence:**
  - `src/stdlib/SDL_getenv.c:248-260`: count pass, one `SDL_malloc((count + 1) * sizeof(*result) + length)`, strings placed after the array, NULL terminator; `include/SDL3/SDL_stdinc.h:1853-1854`: "a single allocation that should be freed with SDL_free()".
  - `src/filesystem/SDL_filesystem.c:450-462`: glob results in the same layout; `include/SDL3/SDL_filesystem.h:571-572`.
  - `src/events/SDL_keyboard.c:177-199`, `src/events/SDL_mouse.c:397-419`: `count + 1` IDs, a 0 terminator, `*count = 0` on failure; `src/events/SDL_touch.c:84-109` the same, built under the lock; `src/events/SDL_touch.c:219-231`: a pointer array followed by `SDL_Finger` copies in one block.
  - `src/audio/SDL_audio.c:1549-1567`: audio device lists, null-terminated, count zeroed on failure.
  - `include/SDL3/SDL_keyboard.h:85-89`, `include/SDL3/SDL_mouse.h:250-254`, `include/SDL3/SDL_audio.h:540`: "may be NULL", "0 terminated", "freed with SDL_free()".
  - `docs/README-migration.md:1124`: a NULL-terminated array "disposed of by the caller with a single SDL_free() call" (stated).
- **Check:** list-returning functions allocate `count + 1` entries in one block, write a
  terminator, accept `count == NULL` and zero it on failure. A per-element free, a required count,
  returned internal storage, or no terminator is a violation.
- **Applies when:** a C API returns variable-length collections.
- **Don't apply when:** 0 is a valid element, elements must be freed or resized individually, or
  the language has owned collection types.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-API-016: Give each blocking wait one internal core function taking `Sint64 timeoutNS` (-1 waits forever, 0 tries once), and write the untimed, try and millisecond variants as wrappers that only convert the argument.

- **Rationale:** each primitive handles all three behaviours in one place, so the edge cases
  (zero, infinite, EINTR) are written and tested once.
- **Evidence:**
  - `src/SDL_internal.h:316-317`: the internal `SDL_WaitSemaphoreTimeoutNS` and `SDL_WaitConditionTimeoutNS` declarations.
  - `src/thread/SDL_thread.c:558-595`: `SDL_WaitSemaphore` passes -1, `SDL_TryWaitSemaphore` passes 0, the `Sint32 timeoutMS` forms convert (negative to -1); the same for conditions.
  - `src/thread/pthread/SDL_syssem.c:75-87`: the 0 and negative cases handled first; `src/thread/pthread/SDL_syscond.c:105-106`: negative means `pthread_cond_wait`.
  - `src/core/unix/SDL_poll.c:56-72`: the same encoding for fd readiness (`SDL_IOReady(fd, flags, Sint64 timeoutNS)`).
  - `src/events/SDL_events.c:1616-1619`, `:1749-1763`: `SDL_PollEvent`, `SDL_WaitEvent` and `SDL_WaitEventTimeout` wrap `SDL_WaitEventTimeoutNS`.
  - `include/SDL3/SDL_mutex.h:779-780`: "or -1 to wait indefinitely" (stated for the public form).
  - Scope: the public timed functions take `Sint32 timeoutMS` with the same -1/0 meaning; the async I/O queue interface also uses `Sint32 timeoutMS` (`src/io/SDL_sysasyncio.h:94`).
- **Check:** each blocking primitive has exactly one timed core, and the other entry points only
  convert arguments. Separate code paths for blocking and timed waits, or an ad hoc sentinel such
  as `UINT_MAX`, is a violation.
- **Applies when:** an API offers blocking, polling and timed variants of the same wait.
- **Don't apply when:** the platform call has no timed form and emulating one would hide busy-waiting.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-017: Accept optional out-parameters as NULL and write them only when non-NULL (or point a NULL one at a local dummy), and set every output to a defined value (zero, NULL, empty) before validating inputs or on every failure path.

- **Rationale:** callers ask only for the values they want, and can rely on outputs being defined
  even on failure; the dummy trick lets the body write unconditionally.
- **Evidence:**
  - `src/time/SDL_time.c:42-45`, `:62-67`: `if (day_of_week) {`, `if (dateFormat) {`; `:111`, `:128`: callers pass NULL for the value they don't want; `src/time/unix/SDL_systime.c:46`, `:78`: `if (df)`, `if (tf)`.
  - `src/thread/SDL_thread.c:499-511`: `*status = -1` on an invalid thread, the real status otherwise, each behind `if (status)`.
  - `src/filesystem/SDL_filesystem.c:130-137`: `SDL_PathInfo dummy; if (!info) info = &dummy; SDL_zerop(info);` before checking `path`; `:361-367` `dummycount` for `count`.
  - `src/audio/SDL_wave.c:2093-2101`: `spec`, `audio_buf` and `audio_len` cleared before validation; `src/audio/SDL_audiocvt.c:1545-1551`, `:538-544` (specs zeroed even when `stream` is invalid).
  - `src/io/SDL_iostream.c:1490-1493`, `:1504-1506`: `datasize` set on every exit.
  - `src/events/SDL_touch.c:88-90`, `src/events/SDL_keyboard.c:193-195`: `*count = 0` on failure.
- **Check:** every pointer output that the documentation marks optional is tested before the
  write, and every early return leaves outputs defined. An unconditional `*out =` on a parameter
  callers pass as NULL, or an early return that leaves an output untouched, is a violation.
- **Applies when:** a function returns data through pointers.
- **Don't apply when:** the output is the function's only purpose (return it), or the language has
  result types.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-API-018: A function that takes ownership of a resource (a `closeio` or `autoclose` flag, a value with a cleanup callback, a handle passed in) releases it on every path, argument and allocation failures included, and its documentation says so.

- **Rationale:** the caller hands off responsibility at the call and never has to work out whether
  ownership passed on an error path, which removes a class of leaks and double frees.
- **Evidence:**
  - `include/SDL3/SDL_iostream.h:720-721`: `closeio` "calls SDL_CloseIO() on `src` before returning, even in the case of an error"; `include/SDL3/SDL_audio.h:2270-2271`: same for `SDL_LoadWAV_IO`; `include/SDL3/SDL_iostream.h:461-463`: the stream "is still invalid once this function returns" after a failed close; `include/SDL3/SDL_properties.h:203-204`, `:222-223`: the cleanup callback "is also called if setting the property fails".
  - `src/io/SDL_iostream.c:660-667`: `SDL_IOFromFD` closes `fd` when its own `calloc` fails; `:682-684` `iface.close(iodata)` if `SDL_OpenIO` fails; `:863-870` the same for `FILE *`.
  - `src/io/SDL_iostream.c:1490-1496`, `:1547-1550`: the `done:` label closes when `closeio`, reached even after `CHECK_PARAM` fails (`:1437-1439`).
  - `src/audio/SDL_wave.c:2139-2142`: the same in `SDL_LoadWAV_IO`.
  - `src/io/SDL_asyncio.c:338`: `SDL_LoadFileAsync` always queues the close.
  - `src/SDL_properties.c:411-413`: `if (!result && cleanup) cleanup(userdata, value)`; `:399-402` a failed insert frees key and property; `src/SDL_hints.c:150` relies on this.
- **Check:** for each ownership-transfer parameter, trace every `return`: each must pass through
  the release. An early error return that leaves the passed resource unowned, or documentation
  silent on failure behaviour, is a violation.
- **Applies when:** an API accepts handles or values it will own.
- **Don't apply when:** ownership never crosses the call.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-API-019: Make filesystem operations succeed when the requested end state already holds: removing a missing path, creating an existing directory, or creating a directory whose parents are missing.

- **Rationale:** callers express an intent ("this should not exist", "this directory should
  exist") without a pre-check, which would be racy anyway.
- **Evidence:**
  - `src/filesystem/posix/SDL_sysfsops.c:170-174`: `ENOENT` on remove, "It's already gone, this is a success".
  - `src/filesystem/posix/SDL_sysfsops.c:326-334`: `EEXIST` on an existing directory is success.
  - `src/filesystem/SDL_filesystem.c:64-116`: `SDL_CreateDirectory` builds missing parents.
  - `include/SDL3/SDL_filesystem.h:363`: "This reports success if `path` already exists as a directory" (stated).
- **Check:** the error paths of remove, create and similar operations test for the benign errno.
  Failing on `ENOENT` for a delete is a violation.
- **Applies when:** file-management APIs for application code.
- **Don't apply when:** the caller must distinguish "created" from "already existed", as with lock files.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-API-020: Make a test case a function `int (*)(void *arg)` returning `TEST_COMPLETED`, `TEST_SKIPPED` or `TEST_ABORTED`, with per-suite set-up `void (*)(void **arg)` and tear-down `void (*)(void *arg)` passing fixture data through `arg`, and keep the runner's state opaque behind create, execute and destroy functions.

- **Rationale:** one fixed shape lets the harness drive any test, pass fixture state without
  globals, and tell "skipped" and "gave up" apart from "ran to the end"; the runner's fields can
  change without breaking callers.
- **Evidence:**
  - `include/SDL3/SDL_test_harness.h:51-54`, `:63-70`: return codes and function-pointer types.
  - `src/test/SDL_test_harness.c:251-280`: set-up, case, tear-down, and the mapping of return codes (a case that returns `TEST_STARTED` is treated as failed).
  - `test/testautomation_iostream.c:35`, `:78`: fixture functions; `test/testautomation_timer.c:122-126`: `TEST_SKIPPED` on a platform that cannot run the case.
  - `include/SDL3/SDL_test_harness.h:115`, `:126`, `:134`, `:143`: opaque `SDLTest_TestSuiteRunner` with create, destroy and execute; `src/test/SDL_test_harness.c:42-54`: the struct is defined in the `.c` only; `:821-861`: create allocates, destroy frees the copied strings.
- **Check:** test functions have that signature and every path returns one of the three codes;
  public headers show only the runner's incomplete type. A test returning a bare 0/1, or a public
  struct definition for the runner, is a violation.
- **Applies when:** writing a small C test harness.
- **Don't apply when:** using an existing xUnit framework with its own contract.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## ERR: Error handling

### SDL-ERR-001: Report failure by returning `false` (or NULL/0 for handles and IDs) with a message set through `SDL_SetError`, written as one statement, `return SDL_SetError(...)`, because the setter always returns `false`.

- **Rationale:** one error channel for the whole library (a per-thread message), and setting the
  message and returning the failure value cannot drift apart because they are one expression.
  The fixed-wording wrappers (`SDL_InvalidParamError`, `SDL_Unsupported`) keep messages for the
  same condition identical everywhere.
- **Evidence:**
  - `include/SDL3/SDL_error.h:35-45`: documents the idiom and that callers simply return `false` when the callee already set the error.
  - `include/SDL3/SDL_error.h:67-79`: "This function always returns false ... \returns false."
  - `include/SDL3/SDL_error.h:192`, `:216`: `SDL_Unsupported()` and `SDL_InvalidParamError(param)` expand to `SDL_SetError` with fixed wording.
  - `src/SDL_error.c:40-81`: `SDL_SetErrorV` ends in `return false`; `src/SDL_error.c:102-111`: `SDL_ClearError` returns `true`, so `src/SDL.c:590` can end with `return SDL_ClearError();`.
  - `src/SDL.c:346`, `src/SDL_hints.c:113`: foundation uses.
  - `src/thread/pthread/SDL_systhread.c:116`, `:127`; `src/thread/pthread/SDL_systls.c:62`; `src/timer/SDL_timer.c:406`; `src/time/unix/SDL_systime.c:219`: threads and time.
  - `src/events/SDL_keyboard.c:316`, `src/events/SDL_events.c:1515`, `:1521`, `src/events/SDL_mouse.c:1299`, `src/events/SDL_keymap.c:1077` (`return SDL_InvalidParamError("scancode")`).
  - `src/filesystem/posix/SDL_sysfsops.c:175`, `src/audio/SDL_audiocvt.c:843`, `src/audio/SDL_audio.c:1999`, `src/io/SDL_iostream.c:636`: I/O and audio.
  - In-scope search: 133 `return SDL_SetError(` in 19 files, 94 `return SDL_InvalidParamError(`; 260 `SDL_SetError(` calls in all, the rest mostly setting the error before a `goto` or `result = false`.
- **Check:** fallible functions return `bool`, or a pointer/ID with NULL/0 for failure; every
  failure path sets the error first, either here (`return SDL_SetError(...)` or a wrapper) or in a
  callee whose failure is passed on. A violation is an int status code or error enum, an
  errno-style global, a bare `return false` with no error set anywhere on the path, or a
  hand-worded message for a condition that has a wrapper.
- **Applies when:** a C library wants one uniform failure signal with a human-readable cause.
- **Don't apply when:** callers must branch on machine-readable error kinds; SDL's message is for
  people. Languages with exceptions or result types carry the message already.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-002: Set the error once, where the failure is detected; a caller that gets `false`/NULL from an SDL function passes it on without setting another, and an allocation failure is never reported again because the allocator wrappers already record it.

- **Rationale:** the first, most specific message survives instead of being replaced by a vaguer
  one from each wrapping layer, and no code formats a message (which allocates) while out of
  memory. `SDL_OutOfMemory` stores a code, not a formatted string, for the same reason.
- **Evidence:**
  - `src/stdlib/SDL_malloc.c:6570-6575`, `:6589-6594`, `:6607-6612`: `SDL_malloc`/`SDL_calloc`/`SDL_realloc` call `SDL_OutOfMemory()` on failure (SDL's own wrappers at the end of the file, not the dlmalloc part).
  - `src/SDL_error.c:113-122`: `SDL_OutOfMemory` sets an error code, no formatting.
  - `include/SDL3/SDL_error.h:44-45`: "just return `false` ... if the failing thing is known to call SDL_SetError(), so errors simply propagate through."
  - `src/thread/SDL_systhread.h:69-71`: "Do NOT call SDL_SetError in this case, as we've already set" one.
  - `src/time/SDL_time.c:176-178`: "The validation function sets the error string", then `return false`.
  - `src/audio/pipewire/SDL_pipewire.c:115`: "Don't call SDL_SetError(): SDL_LoadFunction already did."; `src/audio/SDL_audio.c:2036-2037`: "SDL_calloc already called SDL_OutOfMemory".
  - Plain pass-through after a failed allocation: `src/SDL_properties.c:187-190`, `src/SDL_hints.c:331-334`, `src/SDL_list.c:35-38`, `src/stdlib/SDL_getenv.c:91-94`, `src/stdlib/SDL_iconv.c:811-815`, `src/thread/SDL_thread.c:392-395`, `src/events/SDL_events.c:1117-1120`, `:1375-1378`, `src/io/SDL_iostream.c:1208-1211`.
  - Pass-through after a failed SDL call: `src/thread/SDL_thread.c:415-420`, `src/timer/SDL_timer.c:217-219`, `:309-311`.
  - In-scope search: no `SDL_SetError("out of memory...")`; only two explicit `SDL_OutOfMemory()` calls outside the allocator, `src/events/SDL_keyboard.c:214-217` and `src/events/SDL_mouse.c:450-453`, both commented "SDL_strdup() failed during insert" because the failure happened earlier inside a hash-table insert whose result was not checked.
- **Check:** after a failed `SDL_malloc`/`SDL_calloc`/`SDL_realloc`/`SDL_strdup`, or a failed
  SDL call that sets the error, the code cleans up and returns without `SDL_SetError` or
  `SDL_OutOfMemory`. A violation is a second message replacing the callee's, an out-of-memory
  message after an SDL allocation, or a failure point that sets nothing. `SDL_OutOfMemory()` is
  right only where an earlier, unchecked failure left no error, with a comment saying so.
- **Applies when:** errors live in one thread-local slot and all allocation goes through wrappers
  that can record failure.
- **Don't apply when:** the error mechanism supports chaining or wrapping (add context instead), or
  code calls a system allocator it does not wrap.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-003: Decide failure only from return values; library code reads `SDL_GetError()` only to log it or to save and restore it, and wraps teardown that runs on a failure path in `SDL_PushError()`/`SDL_PopError()` so the original message survives.

- **Rationale:** the error string can be stale or set during a call that succeeded, so it is a
  diagnostic, not a status. Undoing a partial start calls functions that may set errors of their
  own; the caller should see why the operation failed, not noise from the cleanup.
- **Evidence:**
  - `include/SDL3/SDL_error.h:130-138`: "You should *not* use the results of SDL_GetError() to decide if an error has occurred! ... SDL will *not* clear the error string for successful API calls."
  - `include/SDL3/SDL_error.h:140-145`: per-thread string, valid until the thread's error changes.
  - `docs/README-documentation-rules.md:285-287`: every `\returns` points to `SDL_GetError()` for more information.
  - `src/SDL_internal.h:279-288`: the `SDL_PushError`/`SDL_PopError` pair (strdup the message, restore it after).
  - `src/SDL.c:426-431`, `:453-458`, `:592-597`: failure paths in `SDL_InitSubSystem` quit other subsystems between push and pop (seven pairs in `SDL.c`).
  - `src/SDL_error.c:47-48` and `src/SDL_error_c.h:46`: two buffers so `SDL_SetError("%s", SDL_GetError())` (re-setting a saved message) is safe.
  - `src/audio/SDL_audio.c:1963`, `:1976`, `:1984`, `:1997`: the audio core reads `SDL_GetError()` only to put it in a debug log line.
  - In-scope search: `SDL_GetError()` appears in 5 files (`SDL_internal.h`, `SDL_error.c`, `SDL_error_c.h`, `SDL_hashtable.h` doc comment, `audio/SDL_audio.c` logging); none branches on it.
  - Scope: "never cleared on success" is the documented promise to callers but not what the code does everywhere. `src/SDL.c:590` returns `SDL_ClearError()` on success, `src/io/SDL_iostream.c:1645`, `:1668`, `:1717` clear it before calling the stream's read/write/flush so a 0 result can be told apart, and `src/events/SDL_events.c:1902-1904` clears it when a watcher filtered the event. These are recorded exceptions, so clearing is not part of the rule.
- **Check:** no library code tests `SDL_GetError()` for emptiness or content to decide what to do;
  teardown calls placed on a failure path, after the error is set and before returning, sit
  between `SDL_PushError()` and `SDL_PopError()`. A violation is branching on the message, or
  cleanup that can overwrite the message before the failure is returned.
- **Applies when:** errors are reported through a single global or thread-local slot.
- **Don't apply when:** errors are values returned up the stack.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-004: Check public parameters with `CHECK_PARAM(invalid) { ... }` blocks, one per argument, naming the argument in `SDL_InvalidParamError("name")`, so a build option can turn the checks into assertions or remove them.

- **Rationale:** one macro decides per build whether a bad argument is reported (default), also
  asserted (`SDL_ASSERT_INVALID_PARAMS`), or trusted and compiled out (`SDL_DISABLE_INVALID_PARAMS`,
  asserted in debug), and the message text (`Parameter 'x' is invalid`) is uniform enough for
  tests to compare.
- **Evidence:**
  - `src/SDL_internal.h:290-305`: four `#define CHECK_PARAM` lines for the three modes, with the promise comment at `:292-294`.
  - `src/SDL_hints.c:107-109`, `src/SDL_properties.c:278-283`, `src/SDL_hashtable.c:295-297`, `src/SDL.c:151-153`: foundation.
  - `src/stdlib/SDL_getenv.c:241-244`: stdlib.
  - `src/thread/SDL_thread.c:44-47`, `:62-64`; `src/timer/SDL_timer.c:304-307`, `:377-379`; `src/time/SDL_time.c:170-179`; `src/time/unix/SDL_systime.c:106-108`: threads and time.
  - `src/events/SDL_events.c:1229-1233` (unlocks the queue before reporting), `src/events/SDL_keymap.c:311-314`.
  - `src/io/SDL_iostream.c:1026-1033`, `src/filesystem/SDL_filesystem.c:30-32`, `src/audio/SDL_audiocvt.c:860-868`, `src/audio/SDL_audio.c:154`.
  - In-scope search: 150 `CHECK_PARAM(` matches, 146 uses plus the 4 definitions, in 19 files across foundation, stdlib, thread, timer, time, events, io, filesystem and audio.
  - Exceptions, consistent with the rule: in-scope search finds 7 `SDL_InvalidParamError` calls behind a plain `if`: six in the internal template header `src/SDL_generic_hashtable.h` (e.g. `:283-285`) and one at `src/SDL_properties.c:354-356`, a run-time lookup of an ID rather than a check of the argument's shape. Internal statics use plain `if`s (`src/io/SDL_asyncio.c:211`), and libc-named functions keep libc's contract with a plain `if` and `-1` (`src/stdlib/SDL_getenv.c:352-353`, `SDL_setenv_unsafe`).
- **Check:** public SDL-named entry points test pointer, ID and range arguments with `CHECK_PARAM`
  before use. A violation is a hand-written `if (!ptr) return SDL_SetError("ptr is NULL")` (or
  `SDL_InvalidParamError` behind a plain `if`) in a public function, or a required pointer left
  unchecked. Internal callers do not repeat the check.
- **Applies when:** one library serves both defensive builds and size- or speed-critical builds.
- **Don't apply when:** the check guards memory safety on untrusted input and must never compile
  out; use a plain `if` there.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-ERR-005: Never report a bad argument from a function that cannot signal failure: `void` destroy, free, unlock and remove functions treat NULL or an invalid handle as a no-op, getters that take a default return it silently, and SDL's own convenience functions give NULL or empty input a defined, harmless result.

- **Rationale:** a function with no failure channel should not leave a stray message nobody will
  look for, and teardown code can call destroy functions on half-built or absent objects without
  guarding each call.
- **Evidence:**
  - `include/SDL3/SDL_mutex.h:333`: "This function does not fail; if mutex is NULL, it will return immediately"; `include/SDL3/SDL_stdinc.h:1503`: "If `mem` is NULL, this function does nothing."
  - `src/SDL_hints.c:376-378` (`SDL_RemoveHintCallback`), `src/SDL_properties.c:332-334`, `src/SDL_hashtable.c:460`: void functions return on bad input; `src/SDL_properties.c:598-605`: `SDL_SetupPropertyQuery` fails with no error so the `SDL_Get*Property(props, name, default)` getters return the default; `src/SDL_hints.c:260-262`: `SDL_GetHint(NULL)` returns NULL.
  - `src/stdlib/SDL_malloc.c:6619-6621` (`SDL_free(NULL)`), `src/stdlib/SDL_getenv.c:336-338` (`SDL_DestroyEnvironment`), `src/stdlib/SDL_string.c:1943-1945` (NULL format becomes `""`), `:1979-1981` (NULL `%s` prints `(null)`), `src/stdlib/SDL_iconv.c:799-804` (NULL or empty encodings default to UTF-8), `src/stdlib/SDL_random.c:66-68`, `src/stdlib/SDL_getenv.c:568-570`.
  - `src/thread/pthread/SDL_sysmutex.c:54-59`, `src/thread/pthread/SDL_syscond.c:69-74`, `src/thread/pthread/SDL_syssem.c:61-66`, `src/thread/SDL_thread.c:532-534` (`SDL_DetachThread` on an invalid thread), `src/loadso/dlopen/SDL_sysloadso.c:77-79`.
  - `src/audio/SDL_audiocvt.c:1516-1518` (`SDL_DestroyAudioStream(NULL)`), `src/audio/SDL_audio.c:1808-1809` (`SDL_CloseAudioDevice` on an unknown ID).
  - In-scope search: no `SDL_InvalidParamError(...)` followed by a bare `return;`, i.e. no void function reports a bad argument.
  - Boundaries: getters that return NULL/0 with no default do set the error (`src/SDL.c:160-163`, `src/SDL_hashtable.c:414-417`, `src/events/SDL_keymap.c:311-314`), so the rule covers void functions and default-taking getters only. libc-named functions keep libc's contract instead (`src/stdlib/SDL_string.c:786-797`, `SDL_strlen` does not check NULL). The one void function that sets an error, `src/thread/pthread/SDL_sysmutex.c:145`, reports misuse (unlocking a mutex the thread doesn't own) in the `FAKE_RECURSIVE_MUTEX` fallback, not a bad argument.
- **Check:** void destroy/free/unlock/remove functions start with `if (!x) return;` (or an
  `if (x) { ... }` body) and set no error; default-taking getters return the default on bad
  input. A violation is `SDL_InvalidParamError`/`SDL_SetError` in a void function on bad input,
  a destroy function that crashes on NULL, or an SDL-specific (non-libc) function that
  dereferences an optional pointer unchecked.
- **Applies when:** errors are reported through a side channel and teardown code calls destroy
  functions freely.
- **Don't apply when:** errors travel in return values or exceptions, or the function must match a
  standard contract exactly (libc names).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-006: Undo a partly completed construction or init by calling the object's own destroy or quit function, written to skip members that were never created, rather than unwinding by hand.

- **Rationale:** teardown logic exists once and is exercised by both normal close and every
  failure point, so the two cannot drift apart. Zeroed allocation (SDL-MEM-001) makes "NULL means
  not created yet" true for every field the destroy function tests.
- **Evidence:**
  - `src/SDL_hashtable.c:79-90`: both failures in `SDL_CreateHashTable` call `SDL_DestroyHashTable`, which checks `table->lock` at `:462`.
  - `src/SDL.c:592-597`: `SDL_InitSubSystem`'s `quit_and_error` label calls `SDL_QuitSubSystem(flags_initialized)`.
  - `src/timer/SDL_timer.c:217-241`: every failure in `SDL_InitTimers` does `goto error`, which calls `SDL_QuitTimers()`; that checks each member before freeing (`:257`, `:263`, `:285`).
  - `src/thread/generic/SDL_syscond.c:61-63`: any of three semaphores failing calls `SDL_DestroyCondition_generic`, which checks each at `:76-84`; `src/thread/generic/SDL_syssem.c:77-79`.
  - `src/audio/SDL_audio.c:668-700`: every failed step in `CreatePhysicalAudioDevice` calls `FreePhysicalAudioDevice(device)`.
  - `src/audio/SDL_audio.c:1961-1965`: "mark this true even if impl.OpenDevice fails, so we know to clean up", then `ClosePhysicalAudioDevice`; `src/audio/dummy/SDL_dummyaudio.c:40-49`: the backend returns false with `hidden` half set and relies on that close.
  - `src/audio/SDL_audioqueue.c:163-166`, `src/audio/SDL_audiocvt.c:467-469`, `src/io/SDL_iostream.c:682-685`.
  - Exception: `src/SDL_properties.c:192-203` unwinds two steps inline in `SDL_CreateProperties`; short constructors sometimes free inline.
- **Check:** on constructor and init failure paths, look for a call to the matching destroy or
  quit, and check that it tests each member for NULL (or "not initialised") before releasing it.
  Where a backend's open can fail half-way, the "needs cleanup" flag is set before the call. A
  violation is a hand-written partial cleanup sequence that duplicates or differs from the
  destroy function.
- **Applies when:** objects or subsystems own several resources acquired in sequence.
- **Don't apply when:** construction acquires one or two resources (free them inline), or the
  language has RAII or `defer`.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-007: Put the result of `SDL_realloc` in a temporary and replace the original pointer only on success, so a failed grow leaves the old block either still valid or explicitly freed.

- **Rationale:** `p = realloc(p, n)` leaks the old block when realloc fails, and a container that
  commits its new size only after success is never left half-updated.
- **Evidence:**
  - `src/stdlib/SDL_string.c:2580-2586`: `np = SDL_realloc(p, size); if (!np) { SDL_free(p); ...}`.
  - `src/stdlib/SDL_getenv.c:466-474`: `new_env` temporary; the new variable is freed if the grow fails.
  - `src/stdlib/SDL_iconv.c:827-834`: the one same-variable form saves `oldstring` first and frees it on failure.
  - `src/thread/SDL_thread.c:102-106`: TLS array grows into `new_storage`.
  - `src/events/SDL_keyboard.c:130-136`, `src/events/SDL_mouse.c:336-342`, `src/events/SDL_eventwatch.c:93-102`: device and watcher arrays grow by one into a temporary, then commit pointer and count; removal compacts with `SDL_memmove` to keep order (`src/events/SDL_keyboard.c:158-160`).
  - `src/io/SDL_iostream.c:1463-1470`, `src/filesystem/posix/SDL_sysfsops.c:430-435`, `src/filesystem/unix/SDL_sysfilesystem.c:56-61`.
  - Shrinks keep the original if the shrink fails: `src/filesystem/unix/SDL_sysfilesystem.c:272-273`, `:288-289` ("return shrunk buffer if shrink worked out, unchanged original buffer if not"), `src/filesystem/SDL_filesystem.c:281-284`.
  - In-scope search: 24 `SDL_realloc(` calls; none assigns the result straight over its only copy of the original pointer.
- **Check:** `x = SDL_realloc(x, ...)` with no saved copy of `x` is a violation, and so is
  updating a container's count or capacity before the realloc has succeeded.
- **Applies when:** C code reallocates.
- **Don't apply when:** allocation failure aborts the process anyway.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### SDL-ERR-008: Retry interrupted system calls on `EINTR` inside the wrapper, offering a flag where a caller needs the interruption; when an OS call really fails, the message names what failed and, in I/O and filesystem code, appends `strerror(errno)`.

- **Rationale:** a signal interrupting a sleep, wait or read must not surface as a spurious timeout
  or I/O error, while event loops that want to see signals can opt out. Messages that carry the
  failing call or the OS reason point straight at what to investigate.
- **Evidence:**
  - `src/thread/pthread/SDL_syssem.c:82-84`, `:118-126`: `sem_wait`/`sem_timedwait` in `do { } while (rc < 0 && errno == EINTR)`.
  - `src/thread/pthread/SDL_syscond.c:128-132`: `case EINTR: goto tryagain;`.
  - `src/timer/unix/SDL_systimer.c:156-177`: `nanosleep` resumes with the remaining time.
  - `src/core/unix/SDL_poll.c:75`: retry unless `SDL_IOR_NO_RETRY`, defined at `src/core/unix/SDL_poll.h:29`.
  - `src/io/SDL_iostream.c:551-553`, `:558-560`, `:630-632`, `:832-834`: `read`/`write`/`fdatasync` loops.
  - `src/io/SDL_iostream.c:569-575`: `EAGAIN` becomes `SDL_IO_STATUS_NOT_READY`, other errors get `strerror`; `:634-636`: `EINVAL` on flushing a pipe is a no-op.
  - `src/filesystem/posix/SDL_sysfsops.c:113`, `:175`, `:241`: "Can't ...: %s" with `strerror(errno)`; `:328-337`: `origerrno` saved before `stat()` runs.
  - `src/thread/pthread/SDL_syscond.c:51`, `:59`, `src/thread/pthread/SDL_sysmutex.c:45`, `src/thread/pthread/SDL_systhread.c:217`, `:300`, `src/thread/pthread/SDL_systls.c:62`: pthread failures are worded `"<call>() failed"` (8 such messages, all in `src/thread/pthread/`).
  - In-scope search: 12 `EINTR` lines, all in `src/thread/pthread`, `src/timer/unix`, `src/core/unix/SDL_poll.c` and `src/io/SDL_iostream.c`; `strerror(` appears 21 times, only in `src/io/SDL_iostream.c` and `src/filesystem/posix/SDL_sysfsops.c`. Message wording differs by area (`src/time/unix/SDL_systime.c:118` prints the errno number), so the rule fixes only that the message identifies the failure.
- **Check:** blocking POSIX calls (`read`, `write`, `sem_wait`, `poll`, `nanosleep`, `fdatasync`)
  sit in an `EINTR` retry loop or document why not. A violation is a single call whose
  `-1`/`EINTR` reaches the caller as an error, a message after a syscall that names neither the
  call nor the OS reason, or `errno` read after other calls have run.
- **Applies when:** a library wraps interruptible POSIX calls and does not own signal handling.
- **Don't apply when:** the caller depends on `EINTR` to break out of a wait (expose that as an
  option, as `SDL_IOR_NO_RETRY` does), or messages go to end users who need the effect, not the
  syscall.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-ERR-009: Treat side steps such as an event allocation, an extra worker thread or a shrinking `realloc` as best-effort: when one fails, drop it, carry on with the main operation, and say in a comment what is lost.

- **Rationale:** a lost notification or a missed optimisation must not fail an operation that
  otherwise worked, and producers with nobody to report to (input backends, device threads) stay
  simple. The comment shows the ignored failure is deliberate.
- **Evidence:**
  - `src/events/SDL_events.c:346-347`, `:369-370`, `:374-375`: "this is now a leak, but you probably have bigger problems if malloc failed."
  - `src/events/SDL_events.c:2026-2032`: "Out of memory, nothing we can do..." when disabling an event.
  - `src/events/SDL_keyboard.c:773-776`, `:810-813`, `:865-868`; `src/events/SDL_mouse.c:336-339`: void producers return, without half-updated state, when the event copy or list grow fails.
  - `src/audio/SDL_audio.c:763-764`: "if allocation fails, you won't get an event, but we can't help that."
  - `src/io/generic/SDL_asyncio_generic.c:191`: "okay if this fails or the thread pool is maxed out."
  - `src/io/SDL_asyncio.c:338`: "if this fails, we'll have a resource leak, but this would already be a dramatic system failure."
  - `src/filesystem/SDL_filesystem.c:281-284`, `src/filesystem/unix/SDL_sysfilesystem.c:272-273`: a failed shrink keeps the original buffer.
  - `src/SDL_assert.c:325-330`: if the assertion mutex can't be created, the assertion is ignored ("oh well, I guess").
  - Scope: not every ignored return has a comment; `src/audio/SDL_audio.c:899` ignores `SDL_SetCurrentThreadPriority`'s result and `src/thread/SDL_thread.c:349` ignores `SDL_SetTLS`'s, both silently. The rule covers failures that are handled by dropping the step.
- **Check:** where a failure is handled by skipping a step and continuing, the step is a side
  effect, not the operation's purpose, nothing is left half-updated, and an adjacent comment says
  what is lost. A violation is a public `bool` function that swallows a failure of its main work,
  a missing NULL check (crash path) in a producer, or a dropped step with no comment.
- **Applies when:** code mixes core work with optional side effects, especially fire-and-forget
  notifications.
- **Don't apply when:** every step is required for correctness, or the caller can act on the
  failure; then return it.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-010: When a device fails or disappears, do not tear it down from the thread that noticed: mark it with an atomic "zombie" state, swap in no-op implementations that keep consuming or producing silence at the real rate, and leave cleanup and notifications to the main thread.

- **Rationale:** callers relying on callbacks keep making progress, streams do not fill with data
  that never drains, and backends calling in while holding their own locks cannot deadlock.
- **Evidence:**
  - `src/audio/SDL_audio.c:317-350`: the zombie implementations (wait at the device's rate, discard output, return silence).
  - `src/audio/SDL_audio.c:780-793`: `SetAudioDeviceZombieFunctions` swaps the function pointers, with the reason in a comment.
  - `src/audio/SDL_audio.c:816-817`: the three zombie states documented, moved by compare-and-swap.
  - `src/audio/SDL_audio.c:872-879`: the backend-facing call only marks the device and queues work with `SDL_RunOnMainThread`, explaining the deadlock risk.
  - `src/audio/SDL_audio.c:1241-1244`: the device thread picks up the zombie state.
  - `src/audio/SDL_audio.c:1351-1355`: a failure reports a disconnect but the loop keeps going.
- **Check:** in device error paths, freeing the device or calling into the application from the
  device or backend thread is a violation; the error path should only set the atomic state, swap
  implementations and queue main-thread work.
- **Applies when:** real-time worker threads drive hardware that can vanish.
- **Don't apply when:** failures can be reported synchronously to the caller.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-ERR-011: In automated tests, give each public function negative cases that assert the failure return and the error text after `SDL_ClearError()`, and when a precondition fails, free what the test holds and return `TEST_ABORTED`.

- **Rationale:** SDL's contract is "failure return plus a message", so testing only the return
  lets a function fail silently; uniform `SDL_InvalidParamError` text lets a test check that the
  right argument was rejected. Aborting after cleanup stops later steps running on a NULL handle
  and keeps the leak tracker quiet.
- **Evidence:**
  - `test/testautomation_audio.c:652-700`: clear the error, pass invalid specs, assert NULL and a non-empty error.
  - `test/testautomation_keyboard.c:102-115`: helper compares `SDL_GetError()` with `"Parameter 'scancode' is invalid"`, then clears it; used at `:221-231`; `:554` the same for `'name'`.
  - `test/testautomation_iostream.c:311-341`: `iostrm_testParamNegative`; `test/testautomation_properties.c:239-247`: `SDL_CopyProperties` with a 0 ID returns false.
  - `test/testautomation_iostream.c:361-366`, `:506-511`: assert the handle, return `TEST_ABORTED`; `test/testautomation_audio.c:1104-1114`, `:1126-1131`: free the stream and buffers before aborting.
  - `src/test/SDL_test_harness.c:269-271`: the harness counts `TEST_ABORTED` as a failure. Search: 117 `TEST_ABORTED` in 11 `test/testautomation_*.c` files.
  - The test library's own helpers, which run outside any test's accounting, check their inputs, log with `SDLTest_LogError` and return a sentinel instead of asserting: `src/test/SDL_test_harness.c:73-82`, `:123-141`, `:183-190`, `:826-835`; `src/test/SDL_test_fuzzer.c:458-461`, `:475-478`.
- **Check:** each suite has negative cases; error-text checks are preceded by a clear; every
  assert that guards later use is followed by an early `return TEST_ABORTED` that frees what was
  acquired. A violation is a happy-path-only suite, a dereference after a failed precondition, or
  an abort that leaks.
- **Applies when:** the API reports failure through a return value plus a separate error channel,
  and messages are generated uniformly.
- **Don't apply when:** errors are exceptions the test framework already checks, or messages are
  localised or free-form.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## MEM: Memory and ownership

### SDL-MEM-001: Allocate only through `SDL_malloc`, `SDL_calloc`, `SDL_realloc`, `SDL_strdup` and `SDL_free` (`SDL_aligned_alloc` for SIMD buffers), cast the result to the target type, size it from the pointer with `sizeof(*p)`, and create structs with `SDL_calloc(1, sizeof(*p))`.

- **Rationale:** applications can replace SDL's allocator (SDL-MEM-002) and out-of-memory is
  reported in one place (SDL-ERR-002). `sizeof(*p)` stays right if the type changes, the cast
  keeps code valid C++, and zeroed structs make "NULL means not set yet" true for every field,
  which SDL-ERR-006 relies on.
- **Evidence:**
  - `src/SDL_hints.c:145`, `:331`; `src/SDL_properties.c:187`, `:250`; `src/SDL_log.c:245`; `src/SDL_list.c:35`: foundation.
  - `src/stdlib/SDL_getenv.c:91`: stdlib.
  - `src/thread/SDL_thread.c:392` (`(SDL_Thread *)SDL_calloc(1, sizeof(*thread))`), `:222`; `src/thread/pthread/SDL_sysmutex.c:34`; `src/thread/pthread/SDL_sysrwlock.c:37`; `src/timer/SDL_timer.c:323`, `:336`.
  - `src/events/SDL_events.c:1117`, `:1375`.
  - `src/io/SDL_iostream.c:662`, `:1208`; `src/io/SDL_asyncio.c:64`, `:107`; `src/io/generic/SDL_asyncio_generic.c:369`; `src/audio/SDL_audio.c:663`; `src/audio/dummy/SDL_dummyaudio.c:40`; `src/audio/SDL_audioqueue.c:154`; `src/audio/SDL_audio.c:1974` (`SDL_aligned_alloc(SDL_GetSIMDAlignment(), ...)`).
  - In-scope search: 145 `SDL_malloc`/`SDL_calloc`/`SDL_realloc` calls; 70 sized with `sizeof(*x)` against 28 with `sizeof(Type)` (e.g. `src/SDL_hashtable.c:74`, `src/thread/pthread/SDL_syscond.c:47`, `src/thread/pthread/SDL_syssem.c:50`); 111 assignments cast against 13 uncast (e.g. `src/SDL_hashtable.c:251`, `src/stdlib/SDL_getenv.c:91`); 33 `SDL_calloc(1, sizeof(*x))`.
  - In-scope search: one raw allocator call, `free(ptr)` at `src/SDL_utils.c:34` in an Emscripten-only block, marked `// This should NOT be SDL_free()` (the marking convention and its CI check belong to SDL-MOD-010).
- **Check:** grep for unprefixed `malloc(`, `calloc(`, `realloc(`, `free(`, `strdup(` in library
  code (a violation unless marked); for allocations sized with `sizeof(Type)` where
  `sizeof(*p)` would do, or uncast results (minor violations); and for structs allocated with
  `SDL_malloc` and then filled field by field where a field could be missed.
- **Applies when:** a library must honour an application-supplied allocator.
- **Don't apply when:** the code is a standalone program that always uses the system allocator,
  or the language manages memory; the cast is optional in C-only code.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-MEM-002: Keep the allocator as one replaceable table of four functions that can only be set as a whole, so an application or the test library can swap in its own (a tracking allocator in tests) without ever mixing allocators.

- **Rationale:** a custom `malloc` paired with the default `free` is impossible, zero-size requests
  behave the same on every platform, and one hook point lets tests count and trace every
  allocation the library makes.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:1641-1662`: the documented contract: set before any allocation, all four NULL restores the originals, a mix of NULL and non-NULL fails without setting an error "(which allocates memory)".
  - `src/stdlib/SDL_malloc.c:6474-6484`: the static `s_mem` table, defaulting to the real allocator.
  - `src/stdlib/SDL_malloc.c:6540-6549`: all-NULL restores defaults; a partial set is refused, with the comment at `:6542-6543`.
  - `src/stdlib/SDL_malloc.c:6566-6568`, `:6584-6587`, `:6603-6605`: zero sizes become 1.
  - `src/stdlib/SDL_malloc.c:6486-6494`: optional live-allocation counter behind `SDL_TRACK_ALLOCATION_COUNT`.
  - `src/test/SDL_test_memory.c:336-344`: the tracker saves the current functions with `SDL_GetMemoryFunctions`, then installs its own set; `:138`, `:210`, `:373`: its own bookkeeping uses the saved `SDL_malloc_orig`/`SDL_free_orig`/`SDL_realloc_orig`, so it never recurses into itself.
  - `src/test/SDL_test_common.c:641-642` (`--trackmem`), `:712` (`SDLTest_LogAllocations()` at exit); `test/CMakeLists.txt:59`, `:688-690`: CTest can pass `--trackmem` to every test.
- **Check:** library code never calls the system allocator directly; nothing replaces one of the
  four functions alone; wrappers normalise size 0; a debug or tracking allocator calls the saved
  originals for its own data. A violation is any of these, or a second allocation path that
  bypasses the table.
- **Applies when:** a library is embedded in applications that may own memory policy, or wants
  leak tracking without an external tool.
- **Don't apply when:** the code is an application or service with one fixed allocator, and
  platform tools (ASan, Valgrind) cover leak checking.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-MEM-003: Copy every string or structure a caller passes to a setter, and return library-owned strings as `const char *` the caller must not free, passing them through `SDL_GetPersistentString` whenever the source could change or be freed.

- **Rationale:** the caller can free or reuse its buffer straight after the call, and a returned
  string stays valid after the object it came from is renamed, changed by another thread or
  destroyed. Ownership shows in the type: `const char *` means "don't free".
- **Evidence:**
  - `src/SDL_utils.c:459-502`: `SDL_GetPersistentString`, a per-thread hash of copies, "for short strings that might persist past the lifetime of the object they are related to"; declared at `src/SDL_utils_c.h:98`.
  - `src/SDL_hints.c:131`, `:147`; `src/SDL_properties.c:391`, `:458`; `src/SDL_log.c:500-504`: setters `SDL_strdup` their arguments.
  - `src/SDL_hints.c:270-273`: `SDL_GetHint` returns a persistent copy taken under the properties lock.
  - `src/stdlib/SDL_getenv.c:181-189`: copy taken while the environment lock is held.
  - `src/thread/SDL_thread.c:474`, `:486`, `:491`: thread names, including a stack buffer from the OS.
  - `src/events/SDL_touch.c:154`, `src/events/SDL_pen.c:194`, `src/events/SDL_keymap.c:1185-1188` (a name built on the stack).
  - `src/audio/SDL_audio.c:1663`: audio device names.
  - `include/SDL3/SDL_properties.h:275-276` ("This function makes a copy of the string"), `include/SDL3/SDL_iostream.h:432-433` ("makes a copy of `iface`"): copying is documented. Documented exceptions that borrow: `include/SDL3/SDL_iostream.h:297-298`, `:351-352` (memory streams; "must remain valid until you close the stream").
  - Other form of the same contract: the filesystem front end caches backend strings it then owns as `const char *` and frees in quit (`src/filesystem/SDL_sysfilesystem.h:25`, `src/filesystem/SDL_filesystem.c:493-528`, `:571-585`), while per-call results are `char *` for the caller to free (`src/filesystem/SDL_filesystem.c:530-543`).
  - Strings that are literals or static tables are returned directly (`src/events/SDL_keymap.c:1097-1098`).
  - In-scope search: `SDL_GetPersistentString(` in 9 files (hints, utils, getenv, thread, touch, pen, keymap, audio).
- **Check:** setters copy pointer arguments they keep, or document a borrow and its lifetime;
  getters returning `const char *` never hand out a pointer into an object that another thread or
  a later call can change or free, nor a stack buffer. A violation is storing the caller's
  pointer, returning `obj->name` directly from a freeable object, or returning `char *` to
  library-owned memory.
- **Applies when:** a C API passes strings across a boundary in both directions and objects live
  shorter than callers expect.
- **Don't apply when:** strings are immutable for the library's lifetime, are reference-counted
  or garbage-collected, or the API hands ownership to the caller.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-MEM-004: State in the documentation who owns every returned pointer: caller-owned memory "should be freed with SDL_free()", and library-owned data says how long it stays valid.

- **Rationale:** ownership is part of the contract and is written where callers read it, so nobody
  has to read the source to learn whether to free a result.
- **Evidence:**
  - `include/SDL3/SDL_filesystem.h:155-156`, `include/SDL3/SDL_audio.h:652-653`, `include/SDL3/SDL_iostream.h:715`: "should be freed with SDL_free()".
  - `include/SDL3/SDL_thread.h:391-392`: "The returned string is owned by SDL and guaranteed to live until the calling thread terminates."
  - `include/SDL3/SDL_keyboard.h:131-133`: pointer to an internal array, valid for the application's lifetime, "should not be freed".
  - `include/SDL3/SDL_error.h:143-145`: valid until the thread's error changes.
  - `include/SDL3/SDL_iostream.h:711-712`: the loaded buffer carries an extra NUL not counted in the size.
  - Internal headers follow suit: `src/filesystem/SDL_sysfilesystem.h:25` ("return a string that we can SDL_free()"), `src/audio/SDL_sysaudio.h:64` ("Don't free results").
  - Search over the in-scope headers: 19 "freed with SDL_free" statements in 6 headers.
- **Check:** for each function returning a pointer, the documentation says who frees it or how
  long a borrowed pointer stays valid. Silence is a violation, and so is a non-`const` pointer to
  library-owned memory.
- **Applies when:** an API returns pointers across a library boundary.
- **Don't apply when:** the language manages memory.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### SDL-MEM-005: Start short-lived buffers on the stack, a fixed buffer for formatted text or `SDL_small_alloc` for run-time sizes, and move to the heap only when the data does not fit.

- **Rationale:** the common short case costs no allocation, long inputs still work, and there is
  no risk of overflowing the stack on large inputs. The `isstack` flag makes the matching free
  correct either way.
- **Evidence:**
  - `src/SDL_internal.h:54-61`: `SDL_small_alloc` takes the stack below `SDL_MAX_SMALL_ALLOC_STACKSIZE` (128 bytes), else `SDL_malloc`; `SDL_small_free` matches.
  - `src/SDL_log.c:50`, `:618`, `:633-660`: render into a 256-byte stack buffer, allocate and re-render only if truncated; `src/SDL_log.c:747`: `SDL_small_alloc` for the output line.
  - `src/SDL_assert.c:41`, `:145-165`: the same for assertion messages.
  - `src/dynapi/SDL_dynapi.c:101-119`: 128-byte buffer, then `SDL_vasprintf`.
  - `src/stdlib/SDL_string.c:2480-2506`, `:2526-2528`: `tinybuf[64]` first, then `SDL_small_alloc` and a second pass.
  - `src/loadso/dlopen/SDL_sysloadso.c:60-66`: underscore-prefixed symbol name.
  - `src/events/SDL_mouse.c:1796`: temporary cursor frames.
  - `src/audio/SDL_audiocvt.c:186`: temporary channel buffer.
  - In-scope search: `SDL_small_alloc(` in 6 files (definition plus 5 uses).
- **Check:** temporary, variable-size buffers freed in the same function use `SDL_small_alloc`/
  `SDL_small_free` or a stack-buffer-then-heap pattern. A violation is an unconditional heap
  allocation for a few bytes on a frequent path (logging, formatting), or an unbounded VLA or
  `alloca`.
- **Applies when:** temporary buffers are usually small and the function is called often.
- **Don't apply when:** the buffer outlives the function, sizes are routinely large, or stack space
  is tight (deep recursion, small thread stacks).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-MEM-006: Make every quit or teardown function free its globals and reset each one to its initial value (NULL, 0, or the "unknown" sentinel), so the subsystem can be started again in the same process.

- **Rationale:** SDL supports repeated `SDL_Init`/`SDL_Quit` cycles, and test harnesses run them
  repeatedly. Stale pointers or "already initialised" values left behind would break the second
  cycle or cause double frees, and caches that depend on hints must be re-read.
- **Evidence:**
  - `src/SDL_properties.c:143-146`: the global table pointer is detached and set to NULL before the table is destroyed.
  - `src/stdlib/SDL_getenv.c:79-87`: `SDL_QuitEnvironment` detaches the global, then destroys it; called at `src/SDL.c:337`, paired with `SDL_InitEnvironment` at `:312`.
  - `src/cpuinfo/SDL_cpuinfo.c:1077-1079`: `SDL_QuitCPUInfo` resets the feature mask to its reset value so the hint is applied again; called at `src/SDL.c:752`.
  - `src/timer/SDL_timer.c:257-290`: thread, semaphore, lists and mutex each freed and set to NULL, and the init state cleared; `:638`: `tick_start = 0;`.
  - `src/thread/pthread/SDL_systls.c:69-76`: TLS key reset to `INVALID_PTHREAD_KEY`; `src/thread/SDL_thread.c:251`, `:255-258`.
  - `src/events/SDL_events.c:1047-1063`: counts zeroed, lists and lock set to NULL; `:178-185`; `src/events/SDL_keyboard.c:890-894`; `src/events/SDL_eventwatch.c:34-39`; `src/events/SDL_pen.c:157-158`.
  - `src/audio/SDL_audio.c:1206`: `SDL_zero(current_audio)` ends `SDL_QuitAudio`; `src/io/generic/SDL_asyncio_generic.c:257-265`: every thread-pool static reset; `src/filesystem/SDL_filesystem.c:571-585`: cached paths freed and NULLed.
- **Check:** in each `SDL_Quit*` or teardown, every `SDL_free(g)`/`Destroy(g)` of a file-scope
  `g` is followed by `g = NULL` (or the global is detached first), counts are zeroed, and lazy-init
  sentinels go back to "not yet". A violation is a freed global left dangling, or a static cache
  that depends on configuration but survives quit.
- **Applies when:** a library keeps state in globals with explicit init and quit that may run more
  than once per process.
- **Don't apply when:** state lives in a context object freed as a whole, or a value is truly
  process-constant (the CPU vendor string is not reset).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-MEM-007: Give pointer payloads in events to the queue through per-thread temporary memory (`SDL_AllocateTemporaryMemory`/`SDL_CreateTemporaryString`), which the queue moves with the event and frees on the consuming thread's next pump unless claimed.

- **Rationale:** events are copied by value, but text, drop and candidate payloads need heap
  storage. Moving each allocation from the producing thread's list into the event and back to
  the consumer's list means applications never free event strings, and
  `SDL_ClaimTemporaryMemory` lets a caller keep one.
- **Evidence:**
  - `src/events/SDL_events.c:357-396`: `SDL_FreeLater`, `SDL_AllocateTemporaryMemory`, `SDL_CreateTemporaryString`.
  - `src/events/SDL_events.c:302-333`: transfer into the event by event type; `:336-355`: transfer out on dequeue.
  - `src/events/SDL_events.c:398-412`: claim.
  - `src/events/SDL_events.c:1568-1569`: freed at the start of each pump.
  - `src/events/SDL_keyboard.c:773`, `:780`, `:810`, `:831`: producers use it.
  - `src/events/SDL_events_c.h:61-64`: the internal interface.
- **Check:** event fields holding pointers are filled from the temporary-memory API, never from a
  caller's buffer or a plain `SDL_malloc` the application would have to free. A new
  pointer-carrying event type without a case in `SDL_TransferTemporaryMemoryToEvent` is a
  violation.
- **Applies when:** by-value event or message structs must carry variable-size data without making
  the consumer free it.
- **Don't apply when:** consumers normally keep payloads past the next loop iteration; give them
  explicit ownership then.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-MEM-008: Count references to objects shared between threads with atomic Ref/Unref functions, let the last Unref remove the object from its lookup table and destroy it, and comment each extra reference with where it is released.

- **Rationale:** a device can be held at once by logical devices, its thread, pending main-thread
  work and the "default device" slot. The comments let a reviewer match every take with its
  release.
- **Evidence:**
  - `src/audio/SDL_audio.c:633-650`: `UnrefPhysicalAudioDevice` (with "Don't hold the device lock when calling this, as we may destroy the device!") and `RefPhysicalAudioDevice`.
  - `src/audio/SDL_audio.c:716`: "unref'd on device disconnect".
  - `src/audio/SDL_audio.c:1138`: "extra ref on default devices".
  - `src/audio/SDL_audio.c:2041`: "unref'd on successful SDL_CloseAudioDevice".
  - `src/audio/SDL_audio.c:862-865`: why a second Unref happens.
  - `src/audio/SDL_sysaudio.h:296-297`: the documented refcount field.
- **Check:** every Ref call has a comment or an obvious pairing with an Unref, and the destroying
  Unref runs without the object's own lock held. An unpaired reference is a leak.
- **Applies when:** objects are shared across threads with no single owner.
- **Don't apply when:** ownership is strictly tree-shaped.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-MEM-009: Allocate one extra byte and write a terminating NUL in every buffer filled from a file or stream, even binary ones, and leave that byte out of the reported size.

- **Rationale:** callers can treat loaded text as a C string with no extra copy.
- **Evidence:**
  - `src/io/SDL_iostream.c:1450`: `SDL_malloc(size + 1)`; `:1463`: the grow keeps `size + 1`; `:1488`: `data[size_total] = '\0'`.
  - `src/io/SDL_iostream.c:1307`: dynamic-memory streams "intentionally allocating more memory than needed so it can be null terminated".
  - `src/io/SDL_asyncio.c:328-330`: "over-allocate by one so we can add a null-terminator."
  - `include/SDL3/SDL_iostream.h:711-712`, `:737-738`: documented: "allocated with a zero byte at the end (null terminated) for convenience", not counted in the size.
- **Check:** whole-file and whole-stream loaders allocate `len + 1` and write `'\0'`; the returned
  length excludes it.
- **Applies when:** loading files that may be text.
- **Don't apply when:** the buffer is handed to a memory-mapped or zero-copy consumer.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

## TYP: Types and data layout

### SDL-TYP-001: Use `bool` for flags and success, SDL's fixed-width typedefs (`Uint8` to `Sint64`) for every sized or exchanged quantity, and 64-bit integer nanoseconds for time.

- **Rationale:** sizes and the ABI are the same on every compiler and platform, and a toolchain
  that breaks the assumption fails at build time. One integer time resolution (nanoseconds in 64
  bits) has no rounding drift and about 292 years of range.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:450-517`: `Sint8`..`Uint64` typedefs over `<stdint.h>`;
    `:1256-1264` compile-time size asserts for `bool` and every width (B).
  - `include/SDL3/SDL_init.h:78` `typedef Uint32 SDL_InitFlags`; `include/SDL3/SDL_properties.h:307`
    `Sint64` number properties; `include/SDL3/SDL_events.h:347` `Uint64 timestamp` "In
    nanoseconds" (B).
  - `src/dynapi/SDL_dynapi.c:445-447`: "Use specific types when an "int" might suffice to keep
    this sane" on the jump-table entry point (A).
  - `src/SDL.c:208` `Uint8 SDL_SubsystemRefCount[32]`; `src/SDL_hashtable.c:23-31` `Uint32` hash
    and bitfields; `src/SDL_properties.c:32-38` `Sint64`/`float`/`bool` in the value union (A).
  - `src/stdlib/SDL_murmur3.c:27`, `:37-38` `Uint32` arithmetic over `const Uint8 *bytes`;
    `src/stdlib/SDL_random.c:25` `Uint64` state, `:64` `Uint32` result; `src/stdlib/SDL_iconv.c:242`
    `Uint32 ch`, `:338` `Uint8 *p = (Uint8 *)src`; `src/cpuinfo/SDL_cpuinfo.c:927`
    `static Uint32 SDL_CPUFeatures` (C).
  - `src/timer/SDL_timer.c:36-37` `Uint64 interval; Uint64 scheduled;`, `:641`
    `Uint64 SDL_GetTicksNS(void)`; `src/timer/unix/SDL_systimer.c:79-94` counter built in a `Uint64`
    of nanoseconds; `src/time/SDL_time.c:197` "SDL_Time has a range of roughly 292 years" (D).
  - `src/events/SDL_events.c:1899` `event->common.timestamp = SDL_GetTicksNS()` (E).
  - `src/io/SDL_asyncio.c:143` `Uint64 offset, Uint64 size` in `SDL_ReadAsyncIO` (F).
- **Check:** stored, exchanged or bit-manipulated values use `bool` or an `Sint`/`Uint` typedef;
  durations and timestamps are 64-bit integers with a named unit. A violation is `long`,
  `unsigned`, plain `char *` byte parsing, or `float`/`double` seconds in a stored structure or
  across the API. Plain `int` and `size_t` remain normal for counts, indexes and libc-style returns.
- **Applies when:** portable C with binary-exchanged or persistent data, or a stable ABI.
- **Don't apply when:** the value is a plain loop counter or index; the time domain needs
  sub-nanosecond resolution or spans more than 292 years.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-TYP-002: Express flag sets as `#define` bit constants with a shared prefix and named composite masks, never as an enum; in public headers give the set a `typedef Uint32 SDL_<Name>Flags` and `u`-suffixed constants.

- **Rationale:** OR-ing enum values yields `int` (a type error in C++) and enum width is up to the
  compiler; a fixed unsigned typedef with unsigned constants avoids both. A shared prefix shows
  which field a flag belongs to, and named masks replace bare hex.
- **Evidence:**
  - `include/SDL3/SDL_init.h:78-87` `SDL_InitFlags` with `0x00000010u` constants;
    `include/SDL3/SDL_filesystem.h:356-358` `SDL_GlobFlags`, `(1u << 0)`;
    `include/SDL3/SDL_mouse.h:173` `SDL_MouseButtonFlags`; `include/SDL3/SDL_keycode.h:327-344`
    `SDL_Keymod` (`Uint16`) with `u` constants and the composite `SDL_KMOD_SHIFT` (B).
  - `src/cpuinfo/SDL_cpuinfo.c:102-116` `CPU_HAS_*` bits stored in `Uint32 SDL_CPUFeatures` (C).
  - `src/events/SDL_keyboard.c:35-40` `KEYBOARD_*` with `KEYBOARD_SOURCE_MASK`, `:42-45`
    `KEYCODE_OPTION_*` with `DEFAULT_KEYCODE_OPTIONS`; `src/events/SDL_keymap_c.h:28-32`
    `SDL_KEYMAP_*` (E).
  - Search: no flag enum (members `= 1 << n`) in the in-scope `src/` files; the one hit,
    `src/SDL_menu.h:37-39`, belongs to the out-of-scope tray/menu code. Internal flag constants
    usually omit the `u` suffix and the typedef; that part is a public-header rule.
- **Check:** bitmask types are integer typedefs with `#define` constants; masks are built from the
  named bits. A flags enum, signed constants OR-ed in a public header, or a raw literal tested
  against a flag field is a violation.
- **Applies when:** C APIs or structs with combinable option bits.
- **Don't apply when:** the language has a typed flags construct.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-TYP-003: Fix the layout of public structs that cross the ABI by value or that callers fill in: reserve or pad space, assert the size at compile time, and give caller-filled interfaces a `version` field set to `sizeof` and checked on entry.

- **Rationale:** compilers disagree about union size and alignment (the header names MSVC against
  GCC). Explicit padding plus an assert keeps one ABI and leaves room for later fields; the version
  field lets the library recognise an older caller's struct.
- **Evidence:**
  - `include/SDL3/SDL_events.h:1181-1194` `Uint8 padding[128]` with the MSVC/GCC reason, `:1198`
    `SDL_COMPILE_TIME_ASSERT(SDL_Event, ...)`; `:345-347` every event starts `type`, `reserved`,
    `Uint64 timestamp` (repeated in `SDL_DisplayEvent`, `:357-359`) so any event can be read
    through `common` (B).
  - `include/SDL3/SDL_iostream.h:95` `Uint32 version`, `:162-170` interface size asserted for 4-
    and 8-byte pointers with a comment on what to do if it fails; `include/SDL3/SDL_stdinc.h:1342-1346`
    `SDL_INIT_INTERFACE` zeroes the struct and sets `version = sizeof(*iface)`;
    `include/SDL3/SDL_mutex.h:1043` `void *reserved` in `SDL_InitState` (B).
  - `src/events/SDL_events.c:68-69` asserts `sizeof(Uint32) == sizeof(SDL_EventType)` "so the type
    in the SDL_Event aligns properly across the union" (E).
  - `src/io/SDL_iostream.c:1401` `CHECK_PARAM(iface->version < sizeof(*iface))` with "Update this
    to handle older versions of this interface" (F).
- **Check:** for each public by-value union or caller-filled interface struct, look for reserved
  or padding fields, a size assert, and (for interfaces) a version check in the implementation. A
  struct of this kind that grows with none of these is a violation. Plain output structs (for
  example `SDL_AudioSpec`, `SDL_DateTime`) are not covered and carry no padding.
- **Applies when:** structs cross a shared-library ABI and will evolve.
- **Don't apply when:** the structs are private, or library and consumer are always built together.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### SDL-TYP-004: Where an enum needs a "none" or "unset" state, make it the first member with value 0, named `..._INVALID`, `..._UNKNOWN` or `..._NONE`, and return it from queries that fail.

- **Rationale:** zeroed memory and failed lookups then mean "invalid", never a real value.
- **Evidence:**
  - `include/SDL3/SDL_properties.h:75` `SDL_PROPERTY_TYPE_INVALID`; `include/SDL3/SDL_log.h:132`
    `SDL_LOG_PRIORITY_INVALID`; `include/SDL3/SDL_thread.h:129` `SDL_THREAD_UNKNOWN`;
    `include/SDL3/SDL_audio.h:223` `SDL_AUDIO_UNKNOWN = 0x0000u`; `include/SDL3/SDL_scancode.h:54`
    `SDL_SCANCODE_UNKNOWN = 0`; `include/SDL3/SDL_filesystem.h:324` `SDL_PATHTYPE_NONE`;
    `include/SDL3/SDL_events.h:87` `SDL_EVENT_FIRST = 0` "Unused (do not remove)" (B).
  - `src/SDL_properties.c:624` `SDL_GetPropertyType` starts from `SDL_PROPERTY_TYPE_INVALID` (A).
  - `src/thread/SDL_thread.c:520` returns `SDL_THREAD_UNKNOWN` for a NULL thread (D).
  - `src/events/SDL_keymap.c:209` returns `SDL_SCANCODE_UNKNOWN` on failure (E).
  - `src/audio/SDL_audio.c:1264` asserts a live stream's format is not `SDL_AUDIO_UNKNOWN` (F).
- **Check:** for enums returned from queries or stored in zero-initialised structs, value 0 is
  the invalid member. An enum where 0 is a meaningful value and "unknown" sits elsewhere is a
  violation. Accepted exception: status enums whose 0 is the normal state, such as `SDL_IOStatus`
  (`include/SDL3/SDL_iostream.h:55`, `SDL_IO_STATUS_READY`). Enum padding to 32 bits
  (`..._ENUM_PADDING = 0x7FFFFFFF`) is not part of the rule: it occurs once, `SDL_events.h:328`.
- **Applies when:** enums appear in zero-initialised storage or as query results.
- **Don't apply when:** every value is meaningful and no unset state exists.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-TYP-005: Store values of several kinds as a tagged union (a type field plus a union), and read, convert and release them only inside a switch on the tag.

- **Rationale:** one storage cell holds any supported kind, and every access says which member it
  uses, so ownership of pointer members (strings, temporary memory) is released correctly.
- **Evidence:**
  - `src/SDL_properties.c:28-44` `SDL_Property`: `SDL_PropertyType type` plus a union;
    `:58-81` `SDL_FreePropertyContents` switches on the type before freeing; `:666-695` string
    conversion switches on the type (A).
  - `include/SDL3/SDL_events.h:1136-1139` `SDL_Event` union whose first member is `Uint32 type`,
    shared with every event struct (B).
  - `src/events/SDL_events.c:303-330` `SDL_TransferTemporaryMemoryToEvent` switches on
    `event->event.type` to find which member owns heap text; `:519` event logging switches on
    `event->type` (E).
- **Check:** every access to a union member sits inside a switch or test on the tag. Reading a
  member without checking the tag, or freeing a pointer member without one, is a violation.
- **Applies when:** a container or message must hold values of several types.
- **Don't apply when:** the language has sum types.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-TYP-006: Put linked-list fields (`next`, and `prev` for doubly linked lists, one pair per list) inside the struct itself instead of allocating separate list nodes.

- **Rationale:** no allocation is needed to put an object on a list, and an object can sit on
  several lists at once at no extra cost (the async I/O header says so).
- **Evidence:**
  - `src/SDL_hints.c:29-34` `SDL_HintWatch *next`; `src/SDL_log.c:58` `SDL_LogLevel *next` (A).
  - `src/timer/SDL_timer.c:30-40` `SDL_Timer *next`; `src/thread/SDL_thread.c:162-167`
    `SDL_TLSEntry *next` (D).
  - `src/events/SDL_events.c:143-149` `SDL_EventEntry` with `prev`/`next` around the `SDL_Event` (E).
  - `src/io/SDL_sysasyncio.h:44-46` `LINKED_LIST_DECLARE_FIELDS` and `:84-86` three pairs in
    `SDL_AsyncIOTask`, commented "to avoid the extra allocation"; `src/audio/SDL_sysaudio.h:180-185`,
    `:239-244` (binding list and all-streams list in one struct), `:283-285`;
    `src/audio/SDL_audioqueue.c:41` (F).
  - Exception: `src/SDL_list.h:25-29` is a separate-node list (`void *entry`), used only by
    out-of-scope code (tray, X11 toolkit, D-Bus).
- **Check:** look for separately allocated wrapper nodes around SDL objects in in-scope code; their
  absence is the norm. A new list type built from `SDL_ListNode` for a core object is a violation.
- **Applies when:** objects are linked into a small, known set of lists.
- **Don't apply when:** objects join an unbounded number of collections.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-TYP-007: For small optional arrays, keep fixed inline storage in the struct and a pointer that is either NULL (meaning default) or points at that storage.

- **Rationale:** no allocation in hot paths, and NULL still says "default layout" cheaply.
- **Evidence:**
  - `src/audio/SDL_audioqueue.c:39` `int *chmap`, `:51` `chmap_storage[SDL_MAX_CHANNELMAP_CHANNELS]`,
    `:244-247` copy into storage and point at it.
  - `src/audio/SDL_sysaudio.h:230-231` `input_chmap` / `input_chmap_storage`;
    `src/audio/SDL_audiocvt.c:426-432` NULL for default, else point at the storage.
  - `src/audio/SDL_sysaudio.h:53` the cap `SDL_MAX_CHANNELMAP_CHANNELS 8` with a `!!! FIXME`.
- **Check:** a fixed `*_storage` array with a matching pointer; the pointer is only ever NULL or
  the storage. Each storage array is sized by the named cap and carries the FIXME about growth.
- **Applies when:** the maximum size is small and known.
- **Don't apply when:** the size is unbounded.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-TYP-008: Encode an object's fixed category in the low bits of its integer ID, and test those bits only through small named predicate functions.

- **Rationale:** callers can tell playback from recording, or physical from logical, without a
  lookup; the hash function shifts the flag bits out.
- **Evidence:**
  - `src/audio/SDL_audio.c:377-383` ID layout documented in a comment and asserted.
  - `src/audio/SDL_audio.c:386-408` four predicates (`SDL_IsAudioDevicePhysical`, `...Logical`,
    `...Playback`, `...Recording`).
  - `src/audio/SDL_audio.c:991-995` the hash drops "the first two bits, since these are flags".
  - Search: the only bit tests on device IDs in `src/audio/` are inside those predicates
    (`:389`, `:395`, `:401`, `:407`).
- **Check:** bit tests on IDs appear only inside the named predicates, never inline.
- **Applies when:** IDs are opaque integers and the category never changes.
- **Don't apply when:** the category can change during the object's life.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MAC: Macros and preprocessor

### SDL-MAC-001: Define small helper macros and X-macro item macros right where they are used, and `#undef` them straight after.

- **Rationale:** long runs of near-identical lines get shorter, one list can generate several
  parallel structures without falling out of step, and the helper cannot leak into later code or
  clash with another helper.
- **Evidence:**
  - `src/dynapi/SDL_dynapi.c:223-228`, `:231-236`, `:239-243`, `:246-255`, `:419-421`, `:429-431`:
    `SDL_DYNAPI_PROC` redefined before each include of the list and `#undef`'d after;
    `src/dynapi/SDL_dynapi_procs.h:28` "this file gets included multiple times, don't add
    #pragma once" (A).
  - `src/SDL.c:905`/`:918` `CASE`; `src/SDL_utils.c:285`/`:297` `SDLOBJTYPECASE` (A).
  - `src/stdlib/SDL_string.c:1949`/`:2463` `TEXT_AND_LEN_ARGS` (C; a wide span, but undefined).
  - `src/events/SDL_events.c:499`/`:976` `uint`; `:520-522`/`:959` `SDL_EVENT_CASE`;
    `:560-574` `SDL_DISPLAYEVENT_CASE` (E).
  - `src/audio/SDL_audio.c:939-956` `FILL_STUB`; `:1827-1839` `CHECK_FMT_STRING`;
    `src/audio/SDL_audiocvt.c:898-913` `GENERIC_INTERLEAVE_FUNCTION` (F).
  - `src/test/SDL_test_memory.c:379-386`/`:456` `ADD_LINE`; `test/testautomation_stdlib.c:1292-1301`/`:1369`
    `WCSTOX_TEST_CASE`, `:1378`/`:1454` `STRTOX_TEST_CASE` (G).
  - Deviations: `src/events/SDL_events.c:550` `SDL_RENDEREVENT_CASE` is never undefined;
    `src/audio/pipewire/SDL_pipewire.c:122`/`:142` `SDL_PIPEWIRE_SYM` stays defined to file end.
- **Check:** each macro that serves one function, switch or table is `#undef`'d at the end of
  that block; list files included more than once have no include guard and say so. A local
  helper left defined to the end of the file is a violation.
- **Applies when:** a macro is only a shorthand for one table, switch or repeated step, or one
  list must produce several parallel forms.
- **Don't apply when:** the macro is part of a module's interface (put it in a header), or a
  static function would do with type checking.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-specific

### SDL-MAC-002: Wrap statement-like macros in `do { ... } while (0)`, make no-op fallbacks statement-shaped too, and when two macros must bracket code, open the block in the first and close it in the second.

- **Rationale:** the macro behaves as one statement after an unbraced `if`, a disabled form still
  needs its semicolon and compiles, and an open/close pair can only be used together in one scope.
- **Evidence:**
  - `src/SDL_internal.h:273-276` `SDL_abort` without libc; `:280-288` `SDL_PushError` opens
    `do {` and declares the saved string, `SDL_PopError` closes it; used at `src/SDL.c:428-430` (A).
  - `include/SDL3/SDL_stdinc.h:1342-1346` `SDL_INIT_INTERFACE`; `include/SDL3/SDL_assert.h:290-291`
    `SDL_disabled_assert`; `include/SDL3/SDL_begin_code.h:513` `SDL_FALLTHROUGH` fallback
    `do {} while (0)` (B).
  - `src/cpuinfo/SDL_cpuinfo.c:277-285` the no-op `cpuid` fallback (C).
  - `src/io/SDL_sysasyncio.h:48-55`, `:57-63` `LINKED_LIST_PREPEND`/`UNLINK` end `while (false)` (F).
  - Exceptions: `src/SDL_internal.h:55-60` `SDL_small_free` is a bare `if/else` (dangling-else
    hazard); the MSVC x64 `cpuid` at `src/cpuinfo/SDL_cpuinfo.c:267-275` uses bare braces.
- **Check:** each multi-statement macro is a single statement after expansion, and no-op versions
  of statement macros are not empty. A bare `{ ... }` or `if` macro is a violation.
- **Applies when:** function-like macros run statements.
- **Don't apply when:** the macro is an expression (parenthesise it), or an inline function will do.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### SDL-MAC-003: Wrap each compiler attribute in one `SDL_` macro, defined inside `#ifndef` so includers can override it, with an empty fallback (or a deliberately invalid symbol where silence would be dangerous), and annotate every printf/scanf-style function with the format macros.

- **Rationale:** code uses `SDL_NODISCARD`, `SDL_DEPRECATED` and the rest the same way on every
  compiler; the invalid-symbol fallback turns "this compiler can't align" into a build error;
  format annotations let GCC, Clang and MSVC SAL check every call site, in SDL and in apps.
- **Evidence:**
  - `include/SDL3/SDL_begin_code.h:371-379` `SDL_DEPRECATED`; `:519-530` `SDL_NODISCARD` with C23,
    GCC, MSVC and empty branches; `:564-576` `SDL_ALIGNED` falling back to
    `PLEASE_DEFINE_SDL_ALIGNED`; `include/SDL3/SDL_stdinc.h:1215-1245` format annotations per
    compiler; `include/SDL3/SDL_mutex.h:62-66` thread-safety attribute is a no-op except under
    clang analysis (B).
  - `include/SDL3/SDL_error.h:89`, `:108`; `include/SDL3/SDL_iostream.h:666`, `:686`;
    `include/SDL3/SDL_log.h:248`, `:468`: `SDL_PRINTF_FORMAT_STRING` plus
    `SDL_PRINTF_VARARG_FUNC(n)`/`...FUNCV(n)` (B).
  - `src/SDL_error.c:29`, `:40`; `src/SDL_log.c:521`: definitions repeat `SDL_PRINTF_FORMAT_STRING` (A).
  - `src/stdlib/SDL_string.c:1504` `SDL_SCANF_FORMAT_STRING`, `:1916` `SDL_snprintf` with
    `SDL_OUT_Z_CAP` and the format macro (C).
  - `src/thread/pthread/SDL_sysrwlock.c:56` `SDL_NO_THREAD_SAFETY_ANALYSIS` (D).
  - `src/io/SDL_iostream.c:1673`; `src/audio/SDL_audio.c:410` thread-safety macro (F).
  - Search: one raw attribute in in-scope `src/`, `src/SDL_assert.c:59`
    (`__attribute__((format(printf, 1, 2)))` under `#ifdef __GNUC__`), a deviation.
- **Check:** grep for raw `__attribute__`, `__declspec` or `[[...]]` in declarations outside the
  portability headers; each is a violation, as is an attribute macro with no fallback, or a
  function with a `fmt` parameter and `...`/`va_list` but no format annotation.
- **Applies when:** code must build on several compilers.
- **Don't apply when:** only one toolchain is supported.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-MAC-004: Document a public macro or type that is defined differently per platform once, in a `#ifdef SDL_WIKI_DOCUMENTATION_SECTION` branch holding a generic definition and the doc comment, and keep the real conditionals in branches the doc tool never sees.

- **Rationale:** the doc generator is not a preprocessor and would see many competing
  definitions; readers get one clean entry and the compiler never sees the documentation branch.
- **Evidence:**
  - `docs/README-documentation-rules.md:225-240` "Hide stuff from the compiler" states the
    convention.
  - `include/SDL3/SDL_begin_code.h:42-342` all attribute macros documented in one wiki block,
    closed by "end of wiki documentation section".
  - `include/SDL3/SDL_assert.h:85-97` `#define SDL_ASSERT_LEVEL SomeNumberBasedOnVariousFactors`,
    then `#elif` real logic; `include/SDL3/SDL_mutex.h:48-66`.
  - Count: 32 mentions of `SDL_WIKI_DOCUMENTATION_SECTION` across 6 in-scope headers (stdinc 15,
    assert 7, thread 5, atomic 3, mutex 1, begin_code 1).
- **Check:** a symbol with several conditional definitions has exactly one documented definition.
  A doc comment repeated on each branch, or a conditionally defined public symbol with no
  documentation, is a violation.
- **Applies when:** public symbols differ by platform and docs are generated from headers.
- **Don't apply when:** docs are not generated from source.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-MAC-005: Where a public header maps an `SDL_` function to a compiler builtin or libc function with a macro, the implementation file `#undef`s that macro and, under `SDL_DYNAMIC_API`, renames its definition to `<name>_REAL`.

- **Rationale:** callers get the inlined builtin, while the library still exports a real symbol
  that fits the dynamic-API jump table.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:2638-2643` `#define SDL_memcpy memcpy` unless `SDL_SLOW_MEMCPY`.
  - `src/stdlib/SDL_memcpy.c:24-29`, `src/stdlib/SDL_memset.c:24-29`,
    `src/stdlib/SDL_memmove.c:24-29` the matching `#undef` and `#define SDL_x SDL_x_REAL`.
  - `src/dynapi/gendynapi.py:498` the generator writes the same `_REAL` rename for every API
    function into the overrides header, which these files must redo after their `#undef`.
- **Check:** a function both shadowed by a header macro and defined in a `.c` file without the
  `#undef` and rename is a violation (the definition gets macro-expanded or misses the jump table).
- **Applies when:** a header macro and a real exported function share a name.
- **Don't apply when:** no macro shadows the function.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### SDL-MAC-006: Mark every intentional `switch` fall-through with `SDL_FALLTHROUGH;`.

- **Rationale:** the build enables `-Wimplicit-fallthrough`; the macro expands to the right
  attribute per compiler and records intent.
- **Evidence:**
  - `include/SDL3/SDL_begin_code.h:497-516` definition: `[[fallthrough]]`, GCC/Clang attribute at
    `:511`, statement-shaped no-op at `:513` (B).
  - `src/stdlib/SDL_memcpy.c:72`, `:75`; `src/stdlib/SDL_memset.c:70`, `:73`, `:106-112`;
    `src/stdlib/SDL_iconv.c:727`, `:749`; six uses in `src/stdlib/SDL_string.c` (`:1664`...`:2393`) (C).
  - `src/audio/SDL_wave.c:1705`, `:1844` (F).
  - `cmake/sdlcompilers.cmake:133-135` adds `-Wimplicit-fallthrough` (G).
  - Search: no comment-style fall-through markers in in-scope `src/`.
- **Check:** a non-empty `case` that reaches the next label without `break`, `return` or
  `SDL_FALLTHROUGH;` is a violation.
- **Applies when:** C or C++ code uses fall-through in switches.
- **Don't apply when:** the language forbids implicit fall-through.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-MAC-007: Bracket hand-aligned tables and inline-assembly blocks with `/* *INDENT-OFF* */ // clang-format off` and the matching `ON` pair.

- **Rationale:** the formatter (`.clang-format` at the repository root) would destroy the alignment
  that makes tables and assembly readable; the double marker serves GNU indent and clang-format.
- **Evidence:**
  - `src/stdlib/SDL_iconv.c:124`/`:158` encoding-name table; `src/cpuinfo/SDL_cpuinfo.c:141`/`:230`
    CPUID assembly (C).
  - `src/events/SDL_keysym_to_scancode.c:29`/`:389`; `src/events/scancodes_linux.h:27`/`:848` (E).
  - `src/SDL_assert.c:233`/`:244` uses the pair around embedded JavaScript, but in the Emscripten
    branch (out of scope), so it does not count for area A.
- **Check:** a hand-aligned table or asm block without the markers is a violation; markers around
  ordinary code are a smell.
- **Applies when:** a project runs an automatic formatter.
- **Don't apply when:** no formatter is used.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-MAC-008: Keep parked or debug-only code under `#if 0` with an adjacent comment saying why it is off or when to turn it on, rather than deleting it.

- **Rationale:** the reason the code is off stays next to it for whoever wants it back.
- **Evidence:**
  - `src/SDL_error.c:72-77` "Enable this if you want to see all errors printed as they occur" (A).
  - `src/cpuinfo/SDL_cpuinfo.c:749-750` `#if 0` with "!!! FIXME: Not used at the moment." (C).
  - `src/events/SDL_events.c:1327-1332` "we can't do this since we might be flushing while
    processing a resize event"; `src/events/SDL_mouse.c:550-556` parked `SDL_ResetMouse` "we will
    need it when Wayland adds compositor reconnect support"; `:602-608`; `src/events/SDL_pen.c:170`
    "not a public API at the moment"; `src/events/SDL_mouse_c.h:242-243` (E).
  - Count: 16 `#if 0` blocks in in-scope `src/`; 12 carry a reason on or next to the line. Bare:
    `src/events/SDL_keyboard.c:29` (a `DEBUG_KEYBOARD` switch), `src/events/SDL_touch.c:541`,
    `src/test/SDL_test_harness.c:311` (G, comment describes the function, not why it is off), and
    one more debug log.
- **Check:** each `#if 0` block has a comment on its line or directly above saying why it is off
  or how to use it. An unexplained `#if 0` block is a violation.
- **Applies when:** code is parked on purpose and may come back, or is a debug aid.
- **Don't apply when:** the code is simply dead; delete it and leave it to version control.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-MAC-009: Make a platform- or configuration-dependent choice once, as a macro near the top of the file (or the module's private header), and test or use only that macro below.

- **Rationale:** the combination logic (which clock, which environment API, generic-only or not)
  is written and explained in one place, and the code that uses it reads the same everywhere.
- **Evidence:**
  - `src/stdlib/SDL_getenv.c:33-56` derives one of `HAVE_WIN32_ENVIRONMENT`,
    `HAVE_LIBC_ENVIRONMENT`, `HAVE_LOCAL_ENVIRONMENT`, tested at `:347`, `:391`, `:480`, `:559`;
    `src/atomic/SDL_atomic.c:37-47` `HAVE_ATOMIC_LOAD_N`/`HAVE_ATOMIC_EXCHANGE_N`, `:72-74`
    `EMULATE_CAS`; `src/cpuinfo/SDL_cpuinfo.c:32-34` `USE_GETPAGESIZE`, used at `:36`, `:1281` (C).
  - `src/thread/pthread/SDL_syscond.c:31-35` `COND_CLOCK`, used at `:56`, `:110`;
    `src/thread/pthread/SDL_syssem.c:36-40` `SEM_CLOCK`, used at `:96`, `:120`, `:122`;
    `src/timer/unix/SDL_systimer.c:51-60` `SDL_MONOTONIC_CLOCK` with the reason, used at `:69`,
    `:91` (D).
  - `src/io/SDL_sysasyncio.h:33-41` `SDL_ASYNCIO_ONLY_HAVE_GENERIC` with instructions for ports,
    tested at `src/io/generic/SDL_asyncio_generic.c:449` (F).
- **Check:** a multi-term `#if defined(A) && (defined(B) || ...)` or a platform-varying literal
  repeated at several use sites is a violation; the derived macro appears once near the top.
- **Applies when:** a decision depends on more than one probe, or a varying value is used more
  than once.
- **Don't apply when:** the condition is a single probe used once; inline it with its `#if`.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

## PRT: Portability and configuration

### SDL-PRT-001: Choose libc and OS facilities with configure-probed `HAVE_*` macros, never platform names, give each `#if` a fallback that still meets the contract, and include system headers in portable code only behind their `HAVE_<HEADER>_H`.

- **Rationale:** the same sources build on platforms with partial or no C library; the build
  system, not the source, decides what exists, and a missing feature degrades instead of failing
  to build. Adding a probe is one word in a list.
- **Evidence:**
  - `CMakeLists.txt:1113-1143` header list probed with `check_include_file`, `:1145-1188` symbol
    list probed with `check_symbol_exists` into `HAVE_<FN>`, `:1231-1245` Unix-only probes
    (`fdatasync`, `nanosleep`, `localtime_r`...); `include/build_config/SDL_build_config.h.cmake:46-58`,
    `:83`, `:99` `#cmakedefine HAVE_...` (G).
  - `src/SDL_internal.h:94-128` every libc header behind `HAVE_*_H`; `src/SDL_log.c:35-37`;
    `src/dynapi/SDL_dynapi.c:33-38`; `src/SDL.c:114` `HAVE__EXIT` (A).
  - `src/stdlib/SDL_stdlib.c:36-43` `SDL_atanf` uses `atanf` or `(float)SDL_atan(...)` (56 `HAVE_`
    mentions in the file); `src/stdlib/SDL_string.c:786-797` `SDL_strlen`, `:1030-1043`
    `SDL_strlcpy` (90 mentions); `src/stdlib/SDL_strtokr.c:26-29` (C).
  - `src/thread/pthread/SDL_syscond.c:109-120` `HAVE_CLOCK_GETTIME` else `gettimeofday`;
    `src/timer/unix/SDL_systimer.c:150-176` `HAVE_NANOSLEEP` else `select`;
    `src/time/unix/SDL_systime.c:176-186` `localtime_r`/`gmtime_r` else the plain versions;
    `src/core/unix/SDL_poll.c:52-74` `HAVE_PPOLL` else `poll` (D).
  - `src/events/SDL_quit.c:25-33` `HAVE_SIGNAL_H`/`HAVE_SIGACTION` derive `HAVE_SIGNAL_SUPPORT`,
    `:75-92` `sigaction` path then `signal` (E).
  - `src/io/SDL_iostream.c:703-737` large-file `fseek` chain ending in a `long` fallback;
    `src/filesystem/posix/SDL_sysfsops.c:405-419` `HAVE_ST_MTIM`, Apple, then seconds only (F).
  - Scope note: backend files already wrapped in their driver macro (for example the pthread
    files) include their OS headers directly; platform names are still used for real platform
    behaviour (`src/io/SDL_iostream.c:510-513` Apple and Haiku quirks before `HAVE_FDATASYNC`).
- **Check:** each optional libc or OS call is under a `HAVE_` test with a working `#else`; a
  system `#include` in portable code is under its `HAVE_..._H`. A platform name standing in for a
  feature test, an unconditional `#include <stdio.h>` in portable code, or an `#if` with no
  fallback is a violation.
- **Applies when:** code targets many platforms or C runtimes with uneven API support.
- **Don't apply when:** there is one fixed hosted target, where feature macros only add dead
  branches.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-PRT-002: Choose platform code with SDL's own `SDL_PLATFORM_<NAME>` macros, in chains ordered best-first that end in a generic fallback or a hard `#error`/`#warning`.

- **Rationale:** platform detection (`linux`, `__linux`, `__linux__`, Android exclusions) lives in
  one header and the rest of the code tests one spelling; the fastest correct primitive wins, and
  a new port either works slowly or fails loudly at build time.
- **Evidence:**
  - `include/SDL3/SDL_platform_defines.h:91-101` `SDL_PLATFORM_LINUX` from three raw spellings,
    noting Android does not define it; `:33-40` AIX; `include/SDL3/SDL_begin_code.h:391` and
    `include/SDL3/SDL_thread.h:51` test only `SDL_PLATFORM_*`; `docs/README-migration.md:1325`
    `SDL_PLATFORM_WINDOWS` "true for all Windows platforms" (B).
  - `src/SDL.c:781-857` `SDL_GetPlatform` chain ending in `"Unknown (see SDL_platform.h)"`;
    `src/dynapi/SDL_dynapi.c:510-511` `#error Please define your platform.` (A).
  - `src/stdlib/SDL_memcpy.c:32-42` `__builtin_memcpy`, `memcpy`, `bcopy`, then a C loop;
    `src/atomic/SDL_atomic.c:178-201` MSVC intrinsics, `__atomic`, `__sync`, Solaris, then a CAS
    loop; `:117-118`, `:145-146`, `:173-174` `#error Please define your platform.`;
    `src/atomic/SDL_spinlock.c:130-147` last resort a mutex, "Terrible terrible damage";
    `src/cpuinfo/SDL_cpuinfo.c:435-440`, `:517-519` `#warning ... Write me.` (C).
  - Count: 339 `SDL_PLATFORM_` mentions in in-scope `src/`; raw OS macros appear 7 times
    (`src/dynapi/SDL_dynapi.c:52`, `:461`, `:519`, `:541` `WIN32`/`_WIN32`;
    `src/stdlib/SDL_memset.c:85` `__APPLE__`; `src/timer/unix/SDL_systimer.c:55` `__ANDROID__`;
    `src/SDL.c:853` `__managarm__`), recorded exceptions.
- **Check:** platform tests outside the detection header use `SDL_PLATFORM_*`; every chain has a
  final `#else` that is a working fallback or a build error. A raw `__linux__`/`_WIN32`/`__APPLE__`
  test, or a chain whose `#else` silently compiles to nothing, is a violation. (Compiler tests
  such as `__GNUC__` are a separate matter.)
- **Applies when:** one source tree serves many platforms.
- **Don't apply when:** there is one target.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-PRT-003: Test whether a compiler builtin exists with `SDL_HAS_BUILTIN(x)`/`SDL_HAS_EXTENSION(x)`, which are 0 where unsupported, and keep a plain-C version beside each builtin fast path.

- **Rationale:** a feature test stays correct as compilers change, and the plain version keeps
  unknown compilers working.
- **Evidence:**
  - `include/SDL3/SDL_begin_code.h:268-282` "Use this instead of checking the clang version if
    possible"; `:355-368` both macros fall back to 0 (B).
  - `include/SDL3/SDL_stdinc.h:6309-6316` portable `SDL_size_mul_check_overflow`, `:6318-6328`
    `#if SDL_HAS_BUILTIN(__builtin_mul_overflow)` replaces it (B).
  - `src/atomic/SDL_atomic.c:41`, `:44` `SDL_HAS_BUILTIN(__atomic_load_n)` / `__atomic_exchange_n`,
    with the CAS-loop fallbacks below (C).
  - Limit: version checks remain where a builtin is not testable or predates `__has_builtin`
    (`src/atomic/SDL_atomic.c:37`, `src/audio/SDL_audiotypecvt.c:539`, `:818`,
    `include/SDL3/SDL_begin_code.h:508-510`); the header says "if possible".
- **Check:** look for `__GNUC__ >= N` or `__clang_major__` guards around a single builtin that
  `SDL_HAS_BUILTIN` could test; a builtin used with no portable fallback is a violation.
- **Applies when:** using compiler builtins for speed or safety.
- **Don't apply when:** the toolchain is pinned.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### SDL-PRT-004: When a subsystem can be compiled out (`SDL_<X>_DISABLED`), keep its entry points, which fail with "SDL not built with <x> support", give shared hooks empty stubs, and guard every call into it.

- **Rationale:** a trimmed build keeps the same API and a readable failure instead of a link
  error, and callers of stubbed hooks need no `#ifdef` of their own.
- **Evidence:**
  - `src/SDL.c:437-439` video, `:464-466` audio, `:491-493` joystick, `:536-538` haptic: the
    `#else` branch sets "SDL not built with ... support" and fails init;
    `src/SDL_internal.h:196-228` disabling a subsystem also undefines its drivers (A).
  - `src/thread/generic/SDL_syssem.c:26-31` under `SDL_THREADS_DISABLED`, `SDL_CreateSemaphore`
    still exists and fails with "SDL not built with thread support" (D).
  - `src/events/SDL_events.c:33-38` conditional includes; `:431-435`
    `SDL_OnUpdateJoysticksChanged` is an empty stub under `SDL_JOYSTICK_DISABLED`; `:1531-1551`
    pump calls guarded; `:2116-2121`, `:2142-2147` hint registration and removal guarded;
    `:1079-1100` `SDL_THREADS_DISABLED` skips the queue lock (E).
- **Check:** each `#ifndef SDL_X_DISABLED` around an entry point has an `#else` that sets an error;
  calls into a disableable subsystem sit under its guard; hooks declared in shared headers have
  stubs. An `#ifdef` that removes a public function, or an unguarded call that breaks the
  disabled build, is a violation.
- **Applies when:** a library supports feature-trimmed builds behind a stable API.
- **Don't apply when:** features are separate libraries.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-PRT-005: Probe optional OS features at run time once, cache the result in file statics behind a "checked" flag, try sources in turn while the value is still unknown and end in a safe default, and define constants that old headers may lack under `#ifndef`.

- **Rationale:** one binary runs on systems with and without a feature without a hard link
  dependency, the probe is not repeated on hot paths, and builds against old SDKs still compile.
- **Evidence:**
  - `src/thread/pthread/SDL_systhread.c:87-103` `dlsym` of `pthread_setname_np` behind
    `checked_setname`, `:111-112` "do this here before any threads exist, so there's no race
    condition"; `src/timer/unix/SDL_systimer.c:62-77` `checked_monotonic_time`/`has_monotonic_time`,
    probed lazily at `:83-85`; `src/thread/pthread/SDL_systls.c:34-39` a failed
    `pthread_key_create` switches permanently to generic TLS (D).
  - `src/cpuinfo/SDL_cpuinfo.c:657-688` logical cores: `sysconf`, `sysctlbyname`, Windows, 3DS,
    each under `if (SDL_NumLogicalCPUCores <= 0)`, ending "There has to be at least 1, right?";
    `:1260-1295` page size ending "unknown page size, sorry"; `:1008`, `:1303` cached feature and
    alignment statics; `:64-72`, `:83-85`, `:523-531` `AT_HWCAP`, `HWCAP_NEON`,
    `PPC_FEATURE_HAS_ALTIVEC`, `HWCAP2_SVE2` under `#ifndef` (C).
  - `src/audio/SDL_wave.c:23-32` `INT_MAX` and `SIZE_MAX` defined if the headers did not (F).
- **Check:** optional OS functions are looked up through `dlsym` or a probe, with the result kept
  in statics behind a flag; a multi-source query validates each result and ends in a default; a
  system constant is defined only under `#ifndef`. A hard reference to an optional symbol, a probe
  repeated on every call, or an unguarded redefinition is a violation.
- **Applies when:** a binary must run across OS versions with different feature sets.
- **Don't apply when:** the minimum supported platform guarantees the feature; link directly then.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-PRT-006: Measure intervals and timeouts on a monotonic clock: in the platform layer prefer `CLOCK_MONOTONIC_RAW`/`CLOCK_MONOTONIC`, and elsewhere use `SDL_GetTicksNS()`, which is built on it.

- **Rationale:** a wall-clock jump (NTP, the user changing the time) must not make a timeout fire
  early or hang.
- **Evidence:**
  - `src/timer/unix/SDL_systimer.c:51-60` prefers `CLOCK_MONOTONIC_RAW` ("not subject to
    adjustment by NTP"), `gettimeofday` fallback at `:102-109`; `src/timer/SDL_timer.c:641-656`
    `SDL_GetTicksNS` derives from `SDL_GetPerformanceCounter` (D).
  - `src/thread/pthread/SDL_syscond.c:31-35` and `:55-57` condition variables use
    `CLOCK_MONOTONIC` through `pthread_condattr_setclock`; `src/thread/pthread/SDL_syssem.c:36-40`
    semaphores use it when `sem_clockwait` exists (D).
  - `src/events/SDL_events.c:1773`, `:1835` event-wait timeouts measured with `SDL_GetTicksNS()` (E).
- **Check:** a timeout or elapsed-time calculation uses the monotonic clock or `SDL_GetTicksNS`.
  `time()`, `gettimeofday()` or `CLOCK_REALTIME` used for durations when a monotonic option exists
  is a violation.
- **Applies when:** code measures intervals or waits with deadlines.
- **Don't apply when:** the value really is calendar time, as in `SDL_GetCurrentTime`
  (`src/time/unix/SDL_systime.c:111` `CLOCK_REALTIME`).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-PRT-007: Load optional system libraries at run time by default: an `SDL_<X>_SHARED` option makes CMake pass the library's SONAME as `..._DYNAMIC`, and the backend declares one function pointer per symbol, fills them through one macro that looks the symbol up or assigns it directly, and records the soft dependency with `SDL_ELF_NOTE_DLOPEN`.

- **Rationale:** one binary runs on systems that lack PipeWire, ALSA and the rest; a missing
  library disables a backend instead of stopping the program from starting, and the backend code
  is the same whether linked or loaded. The ELF note lets packagers find the dependency.
- **Evidence:**
  - `CMakeLists.txt:241` `SDL_DEPS_SHARED`, `:351` `SDL_PIPEWIRE_SHARED` depends on it;
    `cmake/sdlchecks.cmake:8-12` `FindLibraryAndSONAME`, `:159-166` SONAME passed as
    `SDL_AUDIO_DRIVER_PIPEWIRE_DYNAMIC` or a normal link; `include/build_config/SDL_build_config.h.cmake:288`.
    Count: 17 `SDL_*_SHARED` options in `CMakeLists.txt`, 14 `_DYNAMIC` SONAME assignments in
    `cmake/sdlchecks.cmake` (G).
  - `src/audio/pipewire/SDL_pipewire.c:61-97` the `PIPEWIRE_` pointers; `:99-106` the ELF note;
    `:122-124` dynamic `SDL_PIPEWIRE_SYM`, `:142` static variant; `:197-213` load, resolve, init (F).
- **Check:** each optional third-party dependency has a `_SHARED` switch and a dlopen path, and
  the backend calls its symbols only through the `<DRIVER>_` pointers. A hard link to an optional
  desktop library with no runtime-loading alternative is a violation.
- **Applies when:** a library ships as one binary across systems with differing optional libraries.
- **Don't apply when:** the dependency is mandatory, or the build targets one fixed system image.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-PRT-008: Write each CMake backend check as a gated `Check<Backend>` macro headed by a `# Requires:`/`# Optional:` comment that adds the backend's sources and sets its driver macro only on success, and declare build options through the `set_option`/`dep_option` wrappers that record them and switch dependents off.

- **Rationale:** adding a backend is adding a directory plus one check of known shape; the build
  never compiles a backend whose dependencies were not found, impossible option combinations
  cannot be configured, and the summary lists every option.
- **Evidence:**
  - `cmake/sdlchecks.cmake:75-93` `CheckOSS`, `:137-171` `CheckPipewire` (glob sources, set
    `SDL_AUDIO_DRIVER_*`, `HAVE_SDL_AUDIO`). Count: 19 `# Requires:` headers across 30 `Check*`
    macros.
  - `CMakeLists.txt:2374-2399` filesystem, time and timer Unix backends wired the same way.
  - `cmake/macros.cmake:1-18` `set_option`/`dep_option` append to `ALLOPTIONS`; `:398-400` the
    summary prints them sorted; `CMakeLists.txt:241`, `:351` options declared through the wrappers.
  - Exceptions: bare `option()` in `define_sdl_subsystem` (`CMakeLists.txt:254`) and for
    `SDL_TEST_LIBRARY` (`:430`). `SDL_missing_dependency`
    (`cmake/macros.cmake:447-461`) is not part of the rule: every caller is an X11 (video) sub-option.
- **Check:** a backend's sources are added only inside its check and its driver macro is set only
  on success; feature options go through the wrappers with a dependency expression. A backend
  source listed unconditionally is a violation.
- **Applies when:** a library has pluggable backends chosen at configure time and many
  interdependent options.
- **Don't apply when:** there is one backend per platform and a few independent options.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## INV: Invariants and assertions

### SDL-INV-001: Use `SDL_assert` for invariants the code itself maintains (list linkage, counts, calling thread, "cannot fail" results, internal helpers' arguments) and never for caller input; write unreachable branches as `SDL_assert(!"message")`, usually with a comment saying why the condition must hold.

- **Rationale:** an invariant that fails is an SDL bug, not a caller error, so it should stop a
  debug build loudly and cost nothing in release. Caller mistakes go through `CHECK_PARAM` and an
  error (SDL-ERR-004). Functions documented as unable to fail (`SDL_LockMutex` returns void) have
  no other channel.
- **Evidence:**
  - `src/SDL_hashtable.c:137`, `:187`, `:227`, `:243`: probe lengths and occupancy; `src/SDL.c:214`, `:237`: refcount below 255; `src/SDL_properties.c:215`: "should NOT be in the hash table already".
  - `src/stdlib/SDL_getenv.c:259`: count and copy passes agree; `src/stdlib/SDL_string.c:71`: after the clamp at `:51-52`; `src/cpuinfo/SDL_cpuinfo.c:1306`.
  - `src/thread/pthread/SDL_sysmutex.c:81`: `SDL_assert(rc == 0);  // assume we're in a lot of trouble if this assert fails.`; `:107`, `:117` and `src/thread/pthread/SDL_sysrwlock.c:81`, `:98`: `SDL_assert(!"Error trying to lock ...")`; `src/thread/SDL_thread.c:627` (calling thread), `:242`; `src/timer/SDL_timer.c:610`; `src/timer/unix/SDL_systimer.c:99`: `SDL_assert(false)` in an impossible `#else`.
  - `src/events/SDL_events.c:1143`, `:1171`, `:1175`, `:1185` (queue head, links, count), `:1566` (`SDL_IsMainThread()`, "check in debug builds"), `:1821-1822` ("We should have completely handled timeoutNS == 0 above"); `src/events/SDL_pen.c:136-138`; `src/events/SDL_touch.c:68`.
  - `src/io/SDL_iostream.c:1337` ("we should have allocated enough to cover this!"); `src/filesystem/SDL_filesystem.c:455`, `:458` ("this should never fail for a memory stream!"); `src/audio/SDL_audio.c:1254-1255`, `:740-741` (backend contract asserted); `src/audio/SDL_audio.c:1217`, `src/audio/SDL_audiocvt.c:219`, `src/audio/SDL_audiotypecvt.c:882`: `SDL_assert(!"...")` in impossible cases.
  - In-scope search: 202 `SDL_assert(` in 37 files; 14 `SDL_assert(!"...")`/`SDL_assert(false)`, all in thread, timer and audio code. `SDL_assert_release`/`_always`/`_paranoid` appear only inside the `CHECK_PARAM` definitions (`src/SDL_internal.h:296`, `:302`). Pointer asserts such as `src/audio/SDL_audio.c:202`, `src/filesystem/SDL_filesystem.c:147-149`, `src/SDL_utils.c:224` sit in internal (static or `_c.h`-declared) functions, not public entry points.
- **Check:** asserted expressions concern state only a bug inside SDL can break. A violation is an
  `SDL_assert` on a public function's argument or on external data with no runtime handling, a
  silent `return` on an impossible state, or a reported error (`SDL_SetError`) for a condition
  that only an SDL bug could cause.
- **Applies when:** a library separates its own bugs from caller errors and ships debug builds.
- **Don't apply when:** the condition can be triggered by outside input, which needs a real runtime
  check in every build.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-INV-002: Pin every size, layout and table-to-enum assumption with a named `SDL_COMPILE_TIME_ASSERT(name, condition)` beside the code that relies on it.

- **Rationale:** adding an enum value, porting to a platform with surprising type sizes, or
  changing a struct breaks the build where the assumption is written instead of corrupting data
  at run time.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:223-240`: the macro uses `static_assert`/`_Static_assert` where available and a negative-array typedef as the last fallback; `include/SDL3/SDL_stdinc.h:1256-1268`: fixed type widths; `include/SDL3/SDL_events.h:1198`: `SDL_Event` size equals its padding; `include/SDL3/SDL_iostream.h:168-170`: interface size per pointer width.
  - `src/SDL_log.c:93`, `:111`: name tables against enum counts; `src/SDL_hashtable.c:35`, `:516`; `src/SDL.c:78-92`: version fields; `src/SDL_utils.c:51`, `:172`.
  - `src/stdlib/SDL_iconv.c:33`: `sizeof(iconv_t) <= sizeof(SDL_iconv_t)` before casting handles; `src/stdlib/SDL_string.c:44`, `:436-437` (with a comment on which function assumes it).
  - `src/events/SDL_events.c:493`: pen axis names against `SDL_PEN_AXIS_COUNT`; `src/events/SDL_keymap.c:769`: the scancode name table is sized by `SDL_SCANCODE_COUNT`.
  - `src/audio/SDL_audio.c:370`: ordering of the default-device constants; `src/audio/SDL_wave.c:27`; `src/audio/SDL_audiotypecvt.c:34`: `sizeof(float) == sizeof(Uint32)` for type punning.
  - In-scope search: 44 uses in 12 files. Of these, 16 in `src/atomic/SDL_atomic.c` and 1 in `src/atomic/SDL_spinlock.c` sit in MSVC/Solaris branches (e.g. `src/atomic/SDL_atomic.c:97`) outside the Linux scope; they follow the same habit but are not counted here.
- **Check:** a reinterpretation cast between types, a lookup table indexed by an enum, or a comment
  assuming a size ("this struct is 56 bytes") with no adjacent compile-time assertion or
  enum-sized declaration is a violation.
- **Applies when:** code depends on type sizes, layout or enum counts for ABI, punning or lookup
  tables.
- **Don't apply when:** the assumption is guaranteed by the language standard, or the table is
  generated from the enum.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-INV-003: Grade runtime assertions into levels (`SDL_assert_release`, `SDL_assert`, `SDL_assert_paranoid`) selected by one `SDL_ASSERT_LEVEL`, exposed as a validated build option, and keep a disabled assertion's condition compiled inside `sizeof`.

- **Rationale:** cheap checks can stay on in release builds and expensive ones run only in
  paranoid builds; packagers choose without editing source, a typo cannot pick a level, and a
  disabled assertion still catches syntax and type errors and silences unused-variable warnings at
  no run-time cost.
- **Evidence:**
  - `include/SDL3/SDL_assert.h:85-104`: levels 0-3, defaulting from `SDL_DEFAULT_ASSERT_LEVEL`, else 2 for debug builds and 1 otherwise.
  - `include/SDL3/SDL_assert.h:278-291`: `SDL_disabled_assert` wraps the condition in `(void) sizeof ((condition) ? 1 : 0)`.
  - `include/SDL3/SDL_assert.h:507-515`: each level maps the three macros to enabled or disabled forms.
  - `CMakeLists.txt:312`: `SDL_ASSERTIONS` option (`auto/disabled/release/enabled/paranoid`); `CMakeLists.txt:622-637`: mapped to `SDL_DEFAULT_ASSERT_LEVEL` 0-3, `FATAL_ERROR` on anything else.
  - `CMakeLists.txt:517`, `:525`, `:541`: `DEBUG` defined for the shared, static and test libraries in Debug builds.
  - Note: in-scope library code uses only the middle level, `SDL_assert` (202 uses), plus `SDL_assert_always` inside `CHECK_PARAM`; the other levels are offered to applications.
- **Check:** the assertion family has more than one level chosen in one place; the disabled form
  still compiles its condition; the build validates the chosen level. A single on/off assert, or a
  disabled form that expands to nothing, is a violation.
- **Applies when:** a library wants some assertions to ship in release builds and has checks of
  differing cost.
- **Don't apply when:** the language's own assert facility already offers levels, or a single
  NDEBUG switch is enough.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-INV-004: Register each raw-pointer handle of a validated type in the typed object registry on creation, check it with `SDL_ObjectValid(obj, TYPE)` before use, clear the registration before freeing or detaching, and log anything still registered at shutdown as leaked.

- **Rationale:** a stale or wrong-type pointer passed to the API is caught (when validation is on)
  instead of being dereferenced; clearing first avoids a race with a concurrent caller; leaks show
  up in the log without a separate leak checker.
- **Evidence:**
  - `src/SDL_utils_c.h:77-96`: the registry API; `SDL_ObjectValid` treats NULL as invalid and returns true when validation is switched off.
  - `src/SDL_utils.c:189-210`: validation turned off through `SDL_HINT_INVALID_PARAM_CHECKS` unless `OBJECT_VALIDATION_REQUIRED` (set by the `CHECK_PARAM` assert modes, `src/SDL_internal.h:295`, `:301`).
  - `src/SDL_utils.c:222-241`: register and unregister; `src/SDL_utils.c:281-313`: leaked objects logged by type and the table destroyed at quit, from `src/SDL.c:747`.
  - `src/thread/SDL_thread.c:323-326`: `ThreadValid`; `:412`, `:417`, `:512`, `:539`: set valid on create, cleared on failure, before free and before detach.
  - `src/events/SDL_keyboard.c:315`: the same check used for window handles.
  - In-scope search: the only registered object type in the core is `SDL_OBJECT_TYPE_THREAD`; other pointer handles in scope (`SDL_IOStream`, `SDL_AudioStream`, `SDL_Mutex`, `SDL_Environment`) are not registered, and ID-based objects (properties, audio devices, timers) are checked by table lookup instead. So although the mechanism shows up in three areas, it is not a practice held across the core: local.
- **Check:** for a handle type that uses the registry, public functions validate before
  dereferencing and every free clears the registration first. A violation is a public function of
  such a type trusting the pointer, or a free that leaves the registry entry behind.
- **Applies when:** a C API hands out raw pointers as handles and misuse is common enough to be
  worth catching.
- **Don't apply when:** handles are indices or generation-counted IDs already checked by
  construction.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-INV-005: Annotate the lock API for Clang thread-safety analysis, mark lock implementations that the analysis cannot model with `SDL_NO_THREAD_SAFETY_ANALYSIS` and a comment saying why, and in files that use the annotations mark lock-guarded data `SDL_GUARDED_BY` and back helpers that need the lock with a lock-held assert.

- **Rationale:** callers' lock discipline is checked at compile time when the analysis is switched
  on, at no cost for other compilers. Opt-outs are explicit and explained (a NULL mutex is legal),
  and debug builds catch helpers called without the lock.
- **Evidence:**
  - `include/SDL3/SDL_mutex.h:48-68`: the attributes compile to nothing unless `SDL_THREAD_SAFETY_ANALYSIS` is defined with clang, with instructions for enabling it.
  - `include/SDL3/SDL_mutex.h:346`, `:369`, `:391`, `:521`, `:641`: `SDL_LockMutex ... SDL_ACQUIRE(mutex)`, `SDL_TRY_ACQUIRE`, `SDL_RELEASE`, `SDL_ACQUIRE_SHARED`, `SDL_RELEASE_GENERIC`.
  - `src/thread/pthread/SDL_sysmutex.c:62`, `:127`; `src/thread/pthread/SDL_sysrwlock.c:56`, `:64`, `:106`; `src/thread/generic/SDL_sysmutex.c:64`; `src/thread/generic/SDL_sysrwlock.c:95`, `:108`, `:176`: every opt-out commented "clang doesn't know about NULL mutexes".
  - `src/SDL_log.c:71-75`, `:95-96`: guarded statics, with a comment explaining which lock and why.
  - `src/events/SDL_touch.c:32-41`: every field and global `SDL_GUARDED_BY(SDL_event_lock)`; `:54-69`: `SDL_ACQUIRE`/`SDL_RELEASE`/`SDL_ASSERT_CAPABILITY` wrappers with a counting assert; `:116`, `:129`: helpers call `SDL_AssertTouchLocked()`.
  - `src/events/SDL_pen.c:48-49`, `:59-62`: guarded globals and `SDL_REQUIRES_SHARED`, plus a comment that the result is valid only under the lock.
  - `src/audio/SDL_audio.c:410`, `:418`, `:427`: opt-outs commented `!!! FIXME: SDL_ACQUIRE`/`SDL_RELEASE`, marking where annotation is still owed.
  - `src/dynapi/SDL_dynapi.h:62-63`: the dynamic API is switched off under `SDL_THREAD_SAFETY_ANALYSIS` "so reports are more clear".
  - In-scope search: annotation macros appear in 8 library files (log, touch, pen, audio, and the four pthread/generic mutex and rwlock files). Adoption of `SDL_GUARDED_BY` is partial: hints, properties, the event queue and timers guard data with locks but carry no annotations.
- **Check:** public lock and unlock functions carry capability annotations; every
  `SDL_NO_THREAD_SAFETY_ANALYSIS` has a comment; in a file that already annotates, lock-guarded
  globals carry `SDL_GUARDED_BY` and functions expecting the lock carry `SDL_REQUIRES*` or assert
  it. A violation is an unannotated lock wrapper, a silent opt-out, or an unannotated guarded
  global in an annotated file. Unannotated older files are a known gap, not a violation.
- **Applies when:** C or C++ code with explicit locks is built with clang at least sometimes.
- **Don't apply when:** the toolchain has no such analysis and nobody will run it, or locking is
  message-based.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-INV-006: Run automated tests with the assertion response forced to abort through the environment, so a failed assertion never waits on a prompt, and keep side effects out of assertion expressions, as the clang-tidy configuration checks for SDL's assert macros.

- **Rationale:** an internal `SDL_assert` in an unattended run must kill the test, not pop up a
  dialog or be ignored; and checks that vanish at a lower assertion level must not change
  behaviour.
- **Evidence:**
  - `test/CMakeLists.txt:659-663`: `SDL_ASSERT=abort` in every CTest test's environment.
  - `src/SDL_assert.c:177-196`: "let env. variable override, so unit tests won't block in a GUI", mapping the hint to abort/break/retry/ignore, unknown values to abort.
  - `src/SDL_assert.c:400-409`: the handler is replaceable, NULL restoring the interactive prompt; `src/SDL_assert.c:96-121`: a report of all assertions since init, printed at quit when the application installed its own handler.
  - `.clang-tidy:4` and `:50-51`: `bugprone-assert-side-effect` enabled with `SDL_assert, SDL_assert_release, SDL_assert_paranoid, SDL_assert_always, SDL_COMPILE_TIME_ASSERT` as the macro names.
  - Exception: `src/test/SDL_test_assert.c:69` places `SDLTest_AssertCheck(...)`, which logs and counts, inside `SDL_assert`; at assertion levels 0 and 1 that check would not run. It is the one side-effecting assertion found, in the test library.
- **Check:** CI and CTest set a non-interactive assertion policy; library and test code pass only
  side-effect-free expressions to the assert macros. A violation is a test run that can block on a
  prompt, or an assert argument that calls a function with effects or modifies state.
- **Applies when:** the library's assertions can prompt or continue at run time.
- **Don't apply when:** assertions always abort.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## CTL: Function shape and control flow

### SDL-CTL-001: Open functions with guard clauses that return early on NULL, invalid or no-work input, so the main path stays unindented.

- **Rationale:** each precondition is visible on its own line at the top, and the happy path reads
  straight through.
- **Evidence:**
  - `src/stdlib/SDL_getenv.c:175-179`: NULL env, then NULL or empty name; `src/stdlib/SDL_iconv.c:245-254`: invalid handle, reset request, no output space, each returning its own code; `src/stdlib/SDL_random.c:97-103`: `n < 0` returns 0 with the reason; `src/stdlib/SDL_string.c:272-274`.
  - `src/thread/pthread/SDL_syscond.c:80-82`, `:90-92`: `if (!cond) { return; }`; `src/thread/SDL_thread.c:519-521`, `:532-534`: `if (!ThreadValid(thread)) { return ...; }`.
  - `src/timer/SDL_timer.c:213-215`, `:250-252`: return early when init or quit is not this thread's job.
  - `src/SDL_properties.c:315-317`, `src/io/SDL_iostream.c:1610-1618`: guards written with `CHECK_PARAM` (`src/SDL_internal.h:296-304`). Search: 141 `CHECK_PARAM(` guards in 17 in-scope files.
  - Exception: constructors nest their set-up under `if (obj) {` after the allocation (`src/thread/pthread/SDL_sysmutex.c:34-35`).
- **Check:** validation sits at the top as early returns. The whole body of a non-constructor
  wrapped in `if (valid) { ... }` is a violation.
- **Applies when:** functions have preconditions on their arguments.
- **Don't apply when:** there is nothing to validate, or a single cleanup path is needed after
  acquisitions (use SDL-CTL-003).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-CTL-002: Write a mutex's critical section as a braced block directly between the lock and unlock calls, and never leave it without unlocking: either set a result variable inside and return once after the unlock, or call the unlock immediately before an early return.

- **Rationale:** the brace block shows the extent of the lock at a glance and makes a return path
  that skips the unlock easy to spot.
- **Evidence:**
  - `src/stdlib/SDL_getenv.c:181-191`, `:282-306`, `:320-331`: result set inside the block, one return after the unlock.
  - `src/SDL_log.c:214-223`, `:670-674`; `src/SDL_properties.c:298-306`, `:862-866`; `src/SDL_hashtable.c:448-454` (a read-write lock).
  - `src/events/SDL_events.c:1217-1232`: the block, with unlocks before `return -1` at `:1225` and `:1230`; `:1335-1340`; `src/events/SDL_eventwatch.c:50-57`; `src/events/SDL_touch.c:211-224` (unlock before each return at `:215`, `:222`).
  - Search: 39 of the 177 lock calls in the in-scope tree are followed by a `{` on the next line: events 23 (`SDL_events.c` 10 of 13, `SDL_touch.c` 10 of 11, `SDL_eventwatch.c` 3 of 3), log 8 of 11, getenv 4 of 4, properties 2 of 7, hashtable 1 of 6, audio 1 of 59. The audio core, pen and async I/O code lock without a block.
- **Check:** after a lock call, a `{` opens the critical section and the `}` precedes the unlock;
  every `return` inside is preceded by an unlock. A return inside a locked region without an
  unlock is a bug; a long locked region with no block is a departure in the modules that use it.
- **Applies when:** manual lock and unlock in C.
- **Don't apply when:** the language has RAII lock guards, `with` or `defer`.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-CTL-003: Use `goto` only to jump forward to one cleanup or exit label (`done:`, `error:`, `cleanup:`, `quit_and_error:`) where handles initialised to NULL at the top are released, to retry a call interrupted by EINTR, or to leave a `switch` nested in a loop; short constructors unwind inline instead.

- **Rationale:** a single exit label keeps cleanup in one place in a language without destructors,
  and NULL initialisation keeps the label's releases safe whatever point the failure came from.
  Restricting `goto` to these shapes keeps it from becoming general control flow.
- **Evidence:**
  - Search: 57 `goto` statements in 9 in-scope files, targeting `quit_and_error` (21), `done` (17), `error` (7), `cleanup` (5), `found_date` (3), `error2` (2), `tryagain` (1), `append_slash` (1). All jump forward except `tryagain`.
  - `src/SDL.c:383`, `:413` (jumps) and `:592-598`: `quit_and_error:` quits exactly `flags_initialized`, recorded at `:404`.
  - `src/timer/SDL_timer.c:219`, `:224`, `:232`, `:238-241`: `goto error;` to one label.
  - `src/filesystem/posix/SDL_sysfsops.c:246-299`: `SDL_SYS_CopyFile`, handles NULL at the top, `goto done;` six times, `output = NULL;  // it's gone, even if it failed.` at `:287`.
  - `src/io/SDL_iostream.c:1437-1439`, `:1490-1497`; `src/audio/SDL_wave.c:2139-2143`; `src/events/SDL_mouse.c:1846-1850`.
  - `src/thread/pthread/SDL_syscond.c:128-132`: the one backward jump, a `tryagain:` retry on EINTR.
  - `src/time/unix/SDL_systime.c:58`, `:76`: `goto found_date;` out of a `switch` inside a loop.
  - Inline unwinding: no `goto` in `src/stdlib/` (excluding the imported files), `src/atomic/` or `src/cpuinfo/`; their constructors release in reverse at each failure point (`src/stdlib/SDL_getenv.c:96-107`, `src/stdlib/SDL_iconv.c:829-834`). Short constructors elsewhere do the same (`src/SDL_properties.c:192-196`, `src/events/SDL_keymap.c:57-59`).
- **Check:** every `goto` jumps forward to a cleanup or exit label, or is an EINTR retry. A
  backward `goto` used as a loop, a `goto` into the middle of logic, a function with three or more
  acquisitions whose early returns each repeat the frees, or a resource released before the label
  but not set to NULL, is a violation.
- **Applies when:** C functions acquire several resources and need one cleanup path.
- **Don't apply when:** the language has RAII, `defer` or `finally`, or only one or two resources
  are involved (unwind inline).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### SDL-CTL-004: Format SDL's own code with the repository `.clang-format`: 4-space indents and no tabs, function and struct braces on their own line, control-statement braces on the same line, braces on every `if` body, `} else {`, case labels not indented, `*` bound to the name, and no column limit.

- **Rationale:** one machine-checkable layout ends style debates; braces on every body prevent the
  dangling-statement bug; no column limit keeps macros and long log lines whole.
- **Evidence:**
  - `.clang-format:16` (`AllowShortIfStatementsOnASingleLine: Never`), `:29` (`AfterControlStatement: Never`), `:31` (`AfterFunction: true`), `:34` (`AfterStruct: true`), `:37` (`BeforeElse: false`), `:55` (`ColumnLimit: 0`), `:57` (`IndentWidth: 4`), `:59` (`IndentCaseLabels: false`), `:65` (`PointerAlignment: Right`), `:78` (`UseTab: Never`).
  - `build-scripts/clang-format-src.sh:7-25`: applied to all of `src/`, then imported and generated files are reverted.
  - `src/thread/SDL_thread.c:39-55`, `src/SDL_error.c:29-38`, `src/io/SDL_iostream.c:1608-1619`: function braces on their own line, braces on single-statement `if` bodies; `src/timer/SDL_timer.c:403-407`: `} else {`; `src/time/unix/SDL_systime.c:52-58`: case labels at switch level.
  - Search for unbraced `if`/`while`/`for` bodies in the in-scope tree: hits only in the adapted xdg-user-dirs code (`src/filesystem/unix/SDL_sysfilesystem.c:355-358` says it was copied) and one slip in `src/test/SDL_test_memory.c:225`.
  - Search for tab indentation: 25 lines in `SDL_utf8strlcpy` (`src/stdlib/SDL_string.c:1049` on), plus single slips such as `src/thread/SDL_thread.c:420`.
- **Check:** run the project's clang-format in dry-run mode on hand-written files, or look for
  unbraced bodies, K&R function braces and tabs. Any diff it reports on SDL-owned code is a violation.
- **Applies when:** a project can ship a formatter configuration.
- **Don't apply when:** the code is imported third-party code, which keeps its own style.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### SDL-CTL-005: Start subsystems and process-wide services in dependency order and stop them in exactly the reverse order, and let a dependent subsystem start and stop its prerequisite itself.

- **Rationale:** each layer's shutdown can rely on the layers below it still being up, foundations
  such as TLS and ticks are ready before any SDL thread starts, and callers don't need to know the
  dependency graph.
- **Evidence:**
  - `src/SDL.c:301-315` against `:332-338`: `SDL_InitMainThread` runs TLS, environment, ticks, filesystem, event lock; `SDL_QuitMainThread` runs the same five in reverse.
  - `src/thread/SDL_thread.c:390`: thread creation calls `SDL_InitMainThread()` first.
  - `src/SDL.c:410-413` ("video implies events") and `:672-677` (video quit stops events).
  - `src/SDL.c:728-764`: `SDL_Quit` stops subsystems, then timers, then log, hints, properties, then main-thread state.
  - `src/SDL.c:211-215`: per-subsystem reference counts.
- **Check:** the quit sequence is the init sequence reversed, and each subsystem that needs
  another counts a reference on it. A quit order that tears down a dependency first is a violation.
- **Applies when:** a library has layered global subsystems.
- **Don't apply when:** subsystems are independent.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-CTL-006: Check `SDL_EventEnabled(type)` before building an event, under the comment `// Post the event, if desired`.

- **Rationale:** disabled events cost nothing past the state update (no struct fill, no copy, no
  watcher dispatch), and the fixed comment marks the posting point in every producer.
- **Evidence:**
  - `src/events/SDL_keyboard.c:610-611`, `:753-754`, `:801-802`, `:857-858`; `src/events/SDL_mouse.c:894-895`; `src/events/SDL_touch.c:558-559`.
  - Search: the comment appears 13 times in 6 files in `src/events/` and nowhere else in scope.
  - `src/audio/SDL_audio.c:2802`: the audio core checks it when flushing its pending device events.
- **Check:** each producer wraps `SDL_Event` construction and the push in
  `if (SDL_EventEnabled(type))`. Building the event (or copying payloads) first and relying on the
  queue to drop it is a violation.
- **Applies when:** event types can be disabled and some are high-frequency.
- **Don't apply when:** every event is always delivered.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-CTL-007: Write a worker thread's body as exported Setup, Iterate and Shutdown pieces, with the thread entry point a thin loop over them, so a backend that brings its own thread or callback can drive the same logic.

- **Rationale:** backends whose OS delivers callbacks on its own threads reuse the core loop
  instead of copying it.
- **Evidence:**
  - `src/audio/SDL_sysaudio.h:108-115`: the exported pieces, "Backends can call them directly if they aren't using the SDL-provided thread" (stated).
  - `src/audio/SDL_audio.c:1374-1389`, `:1496-1511`: the playback and recording thread entry points are loops of Iterate and Wait.
  - `src/audio/pipewire/SDL_pipewire.c:1063`, `:1113`: the PipeWire callbacks call `SDL_*AudioThreadIterate`.
- **Check:** thread functions contain no logic beyond calling the pieces; backends with their own
  threads call Iterate rather than re-implementing mixing.
- **Applies when:** a core loop must run on threads the core does not always own.
- **Don't apply when:** the core always owns the thread.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## STA: State and reentrancy

### SDL-STA-001: Guard one-time start-up and shut-down of lazily initialised shared state with an `SDL_InitState` and the `SDL_ShouldInit` / `SDL_SetInitialized` / `SDL_ShouldQuit` protocol, never a bare static flag; give each subsystem an `SDL_Init<X>` that returns `bool` and an `SDL_Quit<X>` that returns `void` and is safe when not initialised.

- **Rationale:** several threads may trigger initialisation at once; exactly one does the work, the
  others wait, a failed init leaves the state ready to try again, and quitting is protected the
  same way. Start-up can fail and must say so; shut-down must always succeed so it can run from
  error paths without checks.
- **Evidence:**
  - `src/thread/SDL_thread.c:597-634`: the protocol, a CAS on an atomic status with `SDL_Delay(1)` back-off and an assert that the same thread completes the transition.
  - `include/SDL3/SDL_mutex.h:38-40`, `:983-990`, `:1046-1052`: documented for applications too (stated).
  - `src/SDL_properties.c:107-117`, `:125-149`; `src/SDL_log.c:148-161`, `:163-167`; `src/SDL_utils.c:226-234`, `:306-313`.
  - `src/timer/SDL_timer.c:213`, `:235`, `:239`, `:250`, `:290`: used for the timer subsystem, including the failure path.
  - `src/io/generic/SDL_asyncio_generic.c:203-231`: "JUST IN CASE two things try to start at the same time"; `src/audio/SDL_audioresample.c:577-581`.
  - Search: 7 `SDL_ShouldInit` users in the in-scope tree, plus the io_uring and Windows async I/O backends.
  - Init/Quit shape: `src/SDL_properties_c.h:22`, `:26`; `src/stdlib/SDL_getenv_c.h:23-24`; `src/events/SDL_events_c.h:72-73`; `src/audio/SDL_sysaudio.h:59-62`; quit returns early when not initialised at `src/SDL_properties.c:127-129`, `src/SDL_log.c:165-167`, `src/timer/SDL_timer.c:250-252`; `src/SDL.c:592-598` calls quit for whatever was started on the error path.
  - Scope: subsystems started only through `SDL_InitSubSystem` keep plain flags under its reference counting (`src/events/SDL_mouse.c:42`, `src/audio/pipewire/SDL_pipewire.c:58`); first-use caches with a tolerated race are SDL-STA-005.
- **Check:** lazily initialised globals reachable from more than one thread are set up only
  between `SDL_ShouldInit` and `SDL_SetInitialized`, torn down between `SDL_ShouldQuit` and
  `SDL_SetInitialized(false)`, and every successful `Should*` reaches `SetInitialized` on every
  path. An unsynchronised `static bool initialized` on such state, a quit function that can fail,
  or one that crashes when init never ran, is a violation.
- **Applies when:** global state may be initialised from more than one thread, or more than once.
- **Don't apply when:** init happens only on one known thread, or the language has `once`
  primitives with the same semantics.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-STA-002: Make entry points that may be called before `SDL_Init` (or from threads SDL did not create) set up what they need on first use, and create optional per-object resources only when first needed.

- **Rationale:** applications set hints, properties and log levels and read ticks before
  initialising SDL; these calls must work regardless of order. Objects that never use an optional
  feature pay nothing for it.
- **Evidence:**
  - `src/SDL_properties.c:151-154`, `:183`: `SDL_CreateProperties` calls `SDL_CheckInitProperties`.
  - `src/SDL_log.c:186-195`, `:212`: `SDL_CheckInitLog`.
  - `src/SDL_assert.c:325-331`: creates its mutex if "never called SDL_Init()?".
  - `src/dynapi/SDL_dynapi.c:245-251`: every function's first call initialises the jump table.
  - `src/SDL_hints.c:116`: `GetHintProperties(true)` creates the hint store on demand.
  - `src/stdlib/SDL_getenv.c:66-71`: the global environment is created on first `SDL_GetEnvironment`.
  - `src/timer/SDL_timer.c:645-647`, `:663-665`: `if (!tick_start) { SDL_InitTicks(); }`; `:309` `SDL_CreateTimer` calls `SDL_CheckInitTimers`; `src/timer/unix/SDL_systimer.c:83-85`, `:115-117`: the monotonic probe runs on first use.
  - `src/thread/SDL_thread.c:66-70`: `SDL_SetTLS` calls `SDL_InitTLSData`, with the remaining race noted in a comment.
  - `src/io/SDL_iostream.c:49-52`, `:1571-1581`: stream properties built on the first `SDL_GetIOProperties`, then the fill-in callback is cleared; `src/audio/SDL_audiocvt.c:482-486`; `src/audio/SDL_audio.c:2146-2147` (the postmix buffer).
- **Check:** public functions that depend on module state either initialise it themselves or fail
  cleanly with an error. A crash or silent wrong result when called before init, or a rarely used
  resource built eagerly in every constructor, is a violation.
- **Applies when:** a library has configuration calls that come before its main init, or optional
  per-object features.
- **Don't apply when:** init is expensive or visible and should happen only on request, or lazy
  creation would put the work on a real-time path.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-STA-003: Publish lazily created shared singletons, and decide who frees an object two threads may each be last to touch, with an atomic compare-and-swap; the side that loses the race cleans up.

- **Rationale:** no global lock is needed for first use, nothing leaks when two threads race, and
  exactly one path frees an object without a lock that could outlive it.
- **Evidence:**
  - `src/SDL_hints.c:62-74`: create, CAS from 0, the loser destroys its copy and reads the winner's; `src/SDL_properties.c:156-179`: the same for global properties.
  - `src/SDL_hints.c:50-60`, `src/SDL_properties.c:131-138`: teardown swaps to 0 first.
  - `src/thread/SDL_thread.c:357-365`: the finishing thread tries ALIVE to COMPLETE, then DETACHING to COMPLETE, and frees if both fail; `:536-546`: the detacher tries ALIVE to DETACHING, then DETACHING to DETACHED, and frees if that fails; `src/thread/SDL_thread_c.h:49-50`: the internal-only `SDL_THREAD_DETACHING` state.
- **Check:** lazy globals are published with a CAS from 0/NULL and the failure branch frees the
  local copy; objects with shared final ownership have CAS transitions and exactly one freeing
  path. Check-then-set on a shared pointer, or a flag checked and freed in two non-atomic steps,
  is a violation.
- **Applies when:** a rarely used global can be built on demand from any thread, or two parties
  race to release an object.
- **Don't apply when:** construction has side effects that cannot be undone, or a reference count
  or single owner would do.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-STA-004: Make callback dispatch safe against re-entry: read `next` before calling an entry, detach or snapshot what you iterate, defer removals made during dispatch, and look objects up again after callbacks return.

- **Rationale:** callbacks may add or remove callbacks, or destroy the object being reported; the
  core never walks a structure the callback can change and never touches a possibly freed object.
- **Evidence:**
  - `src/SDL_hints.c:133-137`, `:186-190`, `:224-229`: "Save the next entry in case this one is deleted".
  - `src/events/SDL_eventwatch.c:52-53`: "Make sure we only dispatch the current watcher list"; `:60-78` and `:120-122`: removal during dispatch only flags `removed`, the list is compacted afterwards.
  - `src/events/SDL_events.c:1446-1457`: the main-thread callback list is detached under the lock and run after unlocking.
  - `src/events/SDL_windowevents.c:231-232` ("The window might be destroyed in an event handler, so cache..."), `:258-259` (window looked up again by ID).
  - `src/timer/SDL_timer.c:397-398`: removing a timer only sets its `canceled` flag; the timer thread skips and frees it later (`:162-186`).
- **Check:** around every call into user or backend callbacks, ask what happens if the callback
  changes the list or frees the object. `entry = entry->next` after the call, iterating a live
  list, or using a raw object pointer after the callback, is a violation.
- **Applies when:** library code calls user callbacks that can call back into the library.
- **Don't apply when:** callbacks are documented as unable to re-enter and that is enforced, or the
  list is copied before dispatch.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-STA-005: Compute expensive or system-queried values once, on first request, into a static cache marked "not yet computed" by a sentinel, and return the cached value afterwards; where a first-use race is harmless, tolerate it and say so.

- **Rationale:** no start-up cost for values most programs never ask for, and repeated calls cost
  a compare.
- **Evidence:**
  - `src/cpuinfo/SDL_cpuinfo.c:653-657`: logical core count, 0 = unknown; `:1243-1247`: page size, -1; `:925-927`, `:1008`: features, `SDL_CPUFEATURES_RESET_VALUE`; `:294-296`: `static bool checked`.
  - `src/stdlib/SDL_random.c:25-26`, `:39-41`: the seed is set on first use.
  - `src/atomic/SDL_spinlock.c:134-136`: "Race condition on first lock..." (the tolerated race stated).
  - `src/SDL.c:954-964`: `SDL_GetSandbox` detects once.
  - `src/SDL_properties.c:671-688`: number and float properties cache their string form in `string_storage` on first string read.
  - `src/timer/unix/SDL_systimer.c:62-63`, `:83-85`: `checked_monotonic_time`.
- **Check:** values recomputed on every call from system queries, or caches with no distinguishable
  "not yet computed" value, are violations.
- **Applies when:** a value is costly to obtain and does not change while the process (or object)
  lives.
- **Don't apply when:** the value can change (hot-plugged CPUs, live memory figures), or a racy
  first initialisation would be harmful (use SDL-STA-001).
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-STA-006: Implement each global-state convenience function as a thin wrapper that passes the global into an explicit-state version of itself.

- **Rationale:** one implementation; callers who need isolation or thread safety use the explicit form.
- **Evidence:**
  - `src/stdlib/SDL_random.c:37-62`: `SDL_rand`, `SDL_randf` and `SDL_rand_bits` seed if needed, then call the `_r` form with `&SDL_rand_state`.
  - `src/stdlib/SDL_getenv.c:636-639`: `SDL_getenv` is `SDL_GetEnvironmentVariable(SDL_GetEnvironment(), name)`.
  - `src/stdlib/SDL_getenv.c:356-358`: `SDL_setenv_unsafe` also updates the cached `SDL_Environment` through the explicit API.
- **Check:** duplicated logic between a global and an explicit-state variant is a violation.
- **Applies when:** offering a convenience API over stateful machinery.
- **Don't apply when:** there is no reason to expose the state.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-STA-007: Declare flags, counters and small state machines shared between threads as `SDL_AtomicInt` / `SDL_AtomicU32`, and touch them only through the atomic accessors (`SDL_GetAtomicInt`, `SDL_SetAtomicInt`, `SDL_CompareAndSwapAtomicInt`, `SDL_AtomicIncRef`).

- **Rationale:** shared mutable state is visible in the type, every access to it is atomic and
  greppable, and no field another thread writes is read plainly.
- **Evidence:**
  - `src/thread/SDL_thread_c.h:58`: `SDL_AtomicInt state;` with CAS transitions at `src/thread/SDL_thread.c:358-365`, `:537-546`; `src/thread/SDL_thread.c:31-32`, `:73-91`: TLS ID allocation by CAS.
  - `src/timer/SDL_timer.c:38`, `:66`: `canceled` and `active`, read at `:140`, `:162` and set at `:186`, `:227`, `:398`.
  - `src/SDL_hints.c:43`: the hint store's ID in an `SDL_AtomicU32`; `src/SDL_utils.c:176-180`: the object-ID counter.
  - `src/events/SDL_events.c:118`, `:126`, `:155`: sentinel, user-event and queue counts.
  - `src/audio/SDL_sysaudio.h:202-204`, `:260`: device counts, `shutting_down`, `paused`; `src/io/SDL_sysasyncio.h:103`: `tasks_inflight`.
- **Check:** a field written by one thread and read by another is either an atomic type accessed
  through the atomic API or protected by a named lock. A plain `int` or `bool` flag shared between
  threads is a violation.
- **Applies when:** threads share small flags or state machines.
- **Don't apply when:** the data is larger than a word, or several fields must change together;
  use a lock.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-STA-008: Write the threading and locking contract at the declaration: which thread owns shared data, which lock guards it (`SDL_GUARDED_BY` or a comment), races knowingly accepted, the lock a function expects ("you MUST hold ..."), and each public function's `\threadsafety`; give variants that assume the lock is held an `AlreadyLocked` suffix.

- **Rationale:** concurrency assumptions cannot be seen in C types; stating them where the data or
  function is declared lets reviewers check lock discipline by reading and stops a later edit from
  touching data from the wrong side.
- **Evidence:**
  - `src/timer/SDL_timer.c:52`, `:61`, `:68`: "Data used by the main thread", "Data used to communicate with the timer thread", "only touched by the timer thread"; `:74-78` gives the design.
  - `src/thread/SDL_thread.c:29`: "The storage is local to the thread, but the IDs are global"; `:66-69`, `:79-81`: accepted races; `src/thread/pthread/SDL_systhread.c:111`: "before any threads exist, so there's no race condition"; `src/thread/SDL_thread_c.h:104`: which threads get NULL.
  - `src/audio/SDL_audio.c:241`, `:254`, `:553`, `:633`, `:780`, `:1758`, `:1883`; `src/audio/SDL_audiocvt.c:796`, `:1205`: lock preconditions on internal functions; `src/audio/SDL_sysaudio.h:86-93`: `SDL_AudioDeviceFormatChangedAlreadyLocked` and "DOES NOT LOCK THE DEVICE"; `src/audio/SDL_audio.c:410-427`: helpers marked `SDL_NO_THREAD_SAFETY_ANALYSIS` with FIXMEs for the proper annotation.
  - `src/SDL_log.c:71-75`, `:95-96`: `SDL_GUARDED_BY(SDL_log_lock)` / `(SDL_log_function_lock)`, with a comment on why; `src/events/SDL_touch.c:32-33`, `src/events/SDL_pen.c:48-49`: the same annotation.
  - `docs/README-documentation-rules.md:97`: "`\threadsafety description` (one per function/macro)" (stated); search: 599 `\threadsafety` tags in the in-scope headers, which declare 530 functions (the rest are on macros).
- **Check:** every global or struct reached from more than one thread names its owner or lock, and
  every static function touching lock-protected fields without taking the lock says which lock it
  expects. Shared state with no stated rule, or a public function without `\threadsafety`, is a
  violation.
- **Applies when:** a module has data or functions reached from several threads.
- **Don't apply when:** the code is single-threaded, or the language enforces ownership (Rust
  `Send`/`Sync`) or the compiler checks thread-safety annotations fully.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-STA-009: Keep a subsystem's state in one file-static struct, and in the events and timer code reach it through a local pointer alias at the top of each function.

- **Rationale:** all state is visible in one definition, and code reads `keyboard->modstate`
  throughout, so moving the state into a context object later is mechanical.
- **Evidence:**
  - `src/events/SDL_keyboard.c:47-60`: the `SDL_Keyboard` struct and `static SDL_Keyboard SDL_keyboard`; search: 20 functions open with `SDL_Keyboard *keyboard = &SDL_keyboard;`.
  - `src/events/SDL_mouse.c:38`: `static SDL_Mouse SDL_mouse`; search: 41 functions open with `SDL_Mouse *mouse = SDL_GetMouse();`.
  - `src/events/SDL_events.c:151-160`: the event queue as one anonymous static struct `SDL_EventQ`.
  - `src/timer/SDL_timer.c:50-72`: `SDL_TimerData` and `static SDL_TimerData SDL_timer_data`; search: 7 functions open with `SDL_TimerData *data = &SDL_timer_data;`.
  - `src/audio/SDL_audio.c:110`: `static SDL_AudioDriver current_audio`, one struct used directly without an alias.
  - Departures: device lists stay loose statics beside the struct (`src/events/SDL_keyboard.c:61-64`, `src/events/SDL_mouse.c:39-42`), and the log module keeps loose statics (`src/SDL_log.c:70-96`).
- **Check:** a subsystem's globals are gathered into a struct; in modules that use the alias
  style, functions take the alias rather than naming the global. Many loose static variables for
  one subsystem is a departure.
- **Applies when:** singleton subsystems in C.
- **Don't apply when:** several instances are needed; pass a context pointer instead.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-STA-010: Track input state in the core and drop incoming reports that would not change it.

- **Rationale:** backends can report noisily (repeats, duplicate releases, zero motion) and
  applications still see one event per real change; SDL's own key, button and finger state stays
  the single source of truth.
- **Evidence:**
  - `src/events/SDL_keyboard.c:520-539`: "Drop events that don't change state": release of an up key returns false, a press of a down key becomes a repeat.
  - `src/events/SDL_mouse.c:852-857`: zero relative motion dropped.
  - `src/events/SDL_touch.c:539-546`: unchanged finger motion dropped.
  - `src/events/SDL_windowevents.c:84-86`, `:90-92`, `:117-119`: SHOWN, HIDDEN and MOVED ignored when nothing changed.
- **Check:** producers compare the new value with the stored state before posting. A producer that
  posts every backend report unchanged is a violation.
- **Applies when:** normalising input from many backends.
- **Don't apply when:** consumers need the raw report stream.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-STA-011: Pair every `SDL_AddHintCallback` made in a module's init with an `SDL_RemoveHintCallback` (same hint, callback and userdata) in its quit, including on init failure paths.

- **Rationale:** a hint callback left behind after quit would write into freed or reset state the
  next time the hint changes.
- **Evidence:**
  - `src/events/SDL_events.c:2117-2123` against `:2140-2146`; `src/events/SDL_keyboard.c:91-92` against `:902-903`; `src/events/SDL_pen.c:145-146` against `:153-154`.
  - `src/SDL_log.c:158` against `:169`; `src/SDL_utils.c:233` against `:312`.
  - `src/timer/SDL_timer.c:606` against `:633`.
  - Search: `src/events/` holds 21 adds and 21 removes. Departures: `SDL_InitEvents`'s failure path (`src/events/SDL_events.c:2125-2127`) removes one of the callbacks it added; `src/events/SDL_mouse.c` adds `SDL_HINT_VITA_TOUCH_MOUSE_DEVICE` (Vita branch) with no matching remove.
- **Check:** count adds and removes per module and match them by hint, callback and userdata,
  including on init failure paths.
- **Applies when:** modules subscribe to global notifications.
- **Don't apply when:** the subscription lives exactly as long as the process.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-STA-012: In signal handlers only set flags, and turn them into events on the next event pump.

- **Rationale:** signal handlers may not allocate or lock, and posting an event does both; setting
  flags keeps the handler async-signal-safe.
- **Evidence:**
  - `src/events/SDL_quit.c:54-57`: "We can't send it in signal handler; SDL_malloc() might be interrupted!" (stated).
  - `src/events/SDL_quit.c:166-187`: `SDL_SendPendingSignalEvents` turns the flags into events.
  - `src/events/SDL_events.c:1559`: called from pump maintenance.
- **Check:** signal handlers touch only flag variables. Any SDL call other than re-installing the
  handler is a violation.
- **Applies when:** signals must reach an event loop.
- **Don't apply when:** the platform delivers signals through a file descriptor (signalfd) you can poll.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### SDL-STA-013: Keep event pumping on the main thread (asserted in debug builds), and hand work from other threads to it with `SDL_RunOnMainThread` plus a wakeup.

- **Rationale:** window systems require their calls on one thread; the queue itself is locked so
  any thread may push, but pumping and backend calls stay on the main thread.
- **Evidence:**
  - `src/events/SDL_events.c:1565-1566`: the assert in the pump.
  - `src/events/SDL_events.c:1471-1523`: `SDL_RunOnMainThread` queues the callback, calls `SDL_SendWakeupEvent()`, and optionally waits on a semaphore.
  - `src/events/SDL_events.c:1713-1720`: re-checks the queue after setting `wakeup_window`, to avoid a lost wakeup.
  - `include/SDL3/SDL_keyboard.h:91`: "\threadsafety This function should only be called on the main thread." (stated)
- **Check:** functions that pump events or call into the video backend assert, or document, the
  main thread; cross-thread requests go through the main-thread callback queue.
- **Applies when:** the platform's UI API is single-threaded.
- **Don't apply when:** everything is thread-safe or the library is single-threaded.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-STA-014: On a real-time path, never block, call into the application or post events while holding an internal lock: block in a separate Wait step taken without the lock, queue events on a pending list the main thread's pump flushes, and do large copies or setup outside the lock, taking it only to link in the result.

- **Rationale:** it prevents deadlocks with application event filters and backend locks, and keeps
  the audio thread from stalling or being starved.
- **Evidence:**
  - `src/audio/SDL_audio.c:1343`: "PlayDevice SHOULD NOT BLOCK, as we are holding a lock right now. Block in WaitDevice instead!"; `:1422` the same for recording.
  - `src/audio/SDL_sysaudio.h:157`: `PostOpenDevice` "runs after OpenDevice _without the device lock held_"; `src/audio/pipewire/SDL_pipewire.c:1334`.
  - `src/audio/SDL_audio.c:761-773`: the pending-event list; `:804-807`: the reasoning ("risk deadlocks and other disasters"); `:2780-2785`: `SDL_UpdateAudio` flushes it from the pump.
  - `src/audio/pipewire/SDL_pipewire.c:1051-1052`: the callback writes silence rather than block while OpenDevice holds the lock.
  - `src/audio/SDL_audiocvt.c:874-891`: large puts are copied "outside of the stream lock, otherwise the output device is likely to be starved".
- **Check:** inside a locked region on a device thread, look for sleeps, condition waits,
  `SDL_PushEvent`, application callbacks, or `memcpy`/allocation of caller-sized data. The postmix
  and stream callbacks are deliberate, documented exceptions.
- **Applies when:** real-time threads share state with application-facing code.
- **Don't apply when:** there is no real-time constraint and no application callbacks, or the
  critical section is tiny either way.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-STA-015: Keep the test library's per-run state in file-static globals and have the harness reset all of it before each test case.

- **Rationale:** assertion counters and the random context belong to exactly one test at a time;
  resetting them in one place makes every test start from the same state.
- **Evidence:**
  - `src/test/SDL_test_assert.c:31`, `:34`: static counters; `:120-124`: reset.
  - `src/test/SDL_test_fuzzer.c:35`, `:40`, `:46-50`: static invocation count and RNG context, reset by `SDLTest_FuzzerInit`.
  - `src/test/SDL_test_harness.c:241-245`: both reset before each case.
  - The tracking allocator, which any thread can call, guards its tables with an atomic spin lock instead: `src/test/SDL_test_memory.c:76-87`.
- **Check:** any per-test state in the harness has a reset call on the per-test path. A counter
  that carries over between tests is a violation.
- **Applies when:** a single-process harness runs tests one after another.
- **Don't apply when:** tests run in parallel in one process (this design is not thread-safe).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## LIM: Limits and input validation

### SDL-LIM-001: Check size arithmetic for overflow before doing it (`SDL_size_add_check_overflow`/`SDL_size_mul_check_overflow`, or a divide-the-limit test), and on overflow refuse, fall back, or clamp to the result type rather than wrap.

- **Rationale:** a size taken from input or formatted output must not wrap into a tiny allocation
  and then a heap overrun; a wrapped parse gives a wrong value.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:6309-6316` multiply helper, `:6348-6355` add helper, both
    returning false on overflow and writing through a pointer, builtin variant at `:6318-6328` (B).
  - `src/SDL_log.c:643-657` checked `len + 1`, falling back to the truncated stack buffer;
    `src/SDL_assert.c:156-165`; `src/SDL_hashtable.c:37-38` `MAX_HASHTABLE_SIZE` chosen so
    arithmetic cannot overflow, enforced at `:279-281` (A).
  - `src/stdlib/SDL_stdlib.c:537-540` aligned allocation size built from three checked additions;
    `src/stdlib/SDL_string.c:398-407` number scanner tests `radix > ullong_max / value` and
    `digit > ullong_max - value`, then clamps at `:420-425` (C).
  - `src/audio/SDL_wave.c:44-51` `SafeMult`, used at `:677-681`; `:1515`
    `SDL_MAX_SINT64 - chunk->length < chunk->position`; `src/io/SDL_iostream.c:1447`, `:1460`
    `size >= SDL_SIZE_MAX - 1`; `src/audio/SDL_audioqueue.c:390-393`, `:616-619` saturate at
    `SDL_SIZE_MAX`; `src/audio/SDL_audiocvt.c:1475-1476` "if this overflows an int, just clamp it
    to a maximum" (F).
  - Count: the helpers are called 5 times in in-scope `src/` (3 files); elsewhere the same check
    is written by hand.
- **Check:** every multiplication or addition feeding an allocation size, file offset or parsed
  number has a guard first. A bare `malloc(count * size)` or `malloc(len + 1)` with `len` from
  outside, or digit accumulation without an overflow test, is a violation.
- **Applies when:** sizes or numbers come from callers, files or formatted output.
- **Don't apply when:** operands are small compile-time constants.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-LIM-002: Never fail a UTF-8/UTF-16 decode on malformed input: substitute U+FFFD, advance at least one unit, and reject overlong forms and surrogates.

- **Rationale:** bad text from files, users or the OS cannot stall a loop or crash a parser, and
  overlong or surrogate encodings cannot slip past later checks.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:4190-4193` `SDL_INVALID_UNICODE_CODEPOINT` is what `SDL_StepUTF8`
    reports on encoding errors; `:3565-3568`, `:4143-4152` string functions document that invalid
    bytes are treated as U+FFFD (B).
  - `src/stdlib/SDL_string.c:254-256` "bogus byte, skip ahead, return a REPLACEMENT CHARACTER";
    overlong checks at `:219`, `:231`, `:247`, surrogates at `:232`; `:51-54` `SDL_UCS4ToUTF8`
    replaces values above U+10FFFF and surrogates; `:297-302` orphaned UTF-16 surrogates become
    the replacement character (C).
  - `src/stdlib/SDL_iconv.c:357-360`, `:423-435` the fallback iconv keeps `return SDL_ICONV_EILSEQ`
    commented out and substitutes `UNKNOWN_UNICODE` ("Potential security risk" at `:424`);
    `:851-854` `SDL_iconv_string` stops if a pass makes no progress (C).
  - Scope: `StepUTF8` does not reject 4-byte sequences above U+10FFFF (`:240-250`); only the
    encoder and iconv check that bound.
- **Check:** a decoder that returns an error for bad input, loops without advancing, or accepts
  overlong sequences or surrogates is a violation.
- **Applies when:** decoding text from untrusted or OS sources.
- **Don't apply when:** strict validation is the point (a validator that must report bad input).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-LIM-003: Check the bytes remaining before each multi-byte read or write in a codec, and clamp lengths taken from external structures to the buffer they describe before copying.

- **Rationale:** length-bounded parsing works on non-terminated and streaming buffers, and a
  backend or file that lies about a size cannot make SDL read or write out of bounds.
- **Evidence:**
  - `src/stdlib/SDL_string.c:215`, `:224`, `:238` `slen >= 2/3/4` before reading trailing bytes;
    `:262-263` a caller with no length is capped at 4; `src/stdlib/SDL_iconv.c:406-408`
    `srclen < left` returns `SDL_ICONV_EINVAL`, `:441-443` the same for UTF-16; `:600-601`,
    `:607-608` `dstlen < n` returns `SDL_ICONV_E2BIG` (C).
  - `src/audio/pipewire/SDL_pipewire.c:1090-1092` chunk offset and size clamped with `SPA_MIN`
    against `maxsize` and the buffer; `src/io/SDL_iostream.c:945-948` `mem_io` clamps to the bytes
    available, `:932-937` `mem_seek` clamps to the buffer; `src/audio/SDL_wave.c:1542-1544`
    partial read clamped to the chunk length (F).
- **Check:** indexing `p[1]`..`p[3]` after only a lead-byte test, or a `memcpy` whose length comes
  from a structure SDL does not control with no `min()` against the destination, is a violation.
- **Applies when:** parsing variable-length encodings or copying data described by external
  metadata.
- **Don't apply when:** the input is validated and bounded by construction, or the length was
  computed by SDL itself.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-LIM-004: Range-check every field of caller-supplied calendar data and name the field, its range and the bad value in the error; clamp converted times to the `SDL_Time` range.

- **Rationale:** bad dates would otherwise produce silently wrong times, and a message such as
  "Month out of range [1-12], requested: 13" diagnoses itself; clamping keeps conversions from
  overflowing.
- **Evidence:**
  - `src/time/SDL_time.c:80-83` `"Month out of range [1-12], requested: %i"` before indexing
    `DAYS_IN_MONTH`; `:102-109`, `:119-126` month and day checks; `:132-162` `SDL_DateTimeIsValid`
    checks each field, allowing second 60 for leap seconds (`:152-154`).
  - `src/time/SDL_time.c:183-186` clamps to `min_seconds`/`max_seconds` and reports "SDL_Time value
    clamped"; `:216-217` Windows file time clamped silently; `src/time/unix/SDL_systime.c:145`
    `tv_sec` clamped before conversion.
  - Slip: `:107`, `:124` and `:141` print `month` where the day is meant.
  - Scope: "clamp and also report" happens once (`:184-185`); the other clamps are silent, so
    the rule is clamping, with a report only where the input came from the caller.
- **Check:** functions that take structured numeric input validate each field against its domain
  before use, with range and value in the message; conversions between time ranges clamp. Unchecked
  indexing such as `DAYS_IN_MONTH[month - 1]`, or a narrowing multiply that can overflow, is a
  violation.
- **Applies when:** callers supply structured values with bounded fields, or values are converted
  between ranges.
- **Don't apply when:** the values come from a trusted source already validated, or an
  out-of-range value must be rejected outright.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-LIM-005: Give queues and ID ranges that the application or backends fill a named cap and a defined behaviour when it is reached.

- **Rationale:** an application that never drains the queue, or a backend that floods it, cannot
  use unbounded memory, and the cap is easy to find and tune.
- **Evidence:**
  - `src/events/SDL_events.c:53-54` `SDL_MAX_QUEUED_EVENTS 65535` "An arbitrary limit so we don't
    have unbounded growth", enforced at `:1111-1114` with "Event queue is full"; `:2060-2064`
    `SDL_RegisterEvents` returns 0 past `SDL_EVENT_LAST`; `src/events/SDL_keymap.c:212-217`
    reserved scancodes wrap after `SDL_SCANCODE_RESERVED + 100` (E).
  - `src/SDL_hashtable.c:37-38`, `:66`, `:279-281` the hash table refuses to grow past
    `MAX_HASHTABLE_SIZE` (A).
  - Scope: not every growable structure has a cap; timer lists, hint watchers, property sets and
    audio queues have no cap.
- **Check:** each queue or ID allocator fed from outside the library has a named limit and returns
  an error or wraps at it. Unbounded append to such a structure is a violation.
- **Applies when:** producers and consumers are decoupled.
- **Don't apply when:** size is bounded by construction.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-LIM-006: Range-check every index that comes from a backend or caller against both ends of its table (`> INVALID`/`>= 0` and `< COUNT`) before indexing.

- **Rationale:** backends pass raw hardware codes and callers pass enums; one bad value must not
  read or write outside a state array such as `keystate[SDL_SCANCODE_COUNT]`.
- **Evidence:**
  - `src/SDL_log.c:472` `priority <= SDL_LOG_PRIORITY_INVALID || priority >= SDL_LOG_PRIORITY_COUNT`
    before indexing prefixes; `:496` the same in `CHECK_PARAM` (A).
  - `src/events/SDL_keyboard.c:520` `scancode > SDL_SCANCODE_UNKNOWN && scancode < SDL_SCANCODE_COUNT`;
    `src/events/SDL_keymap.c:311`, `:1076`, `:1088` `CHECK_PARAM` with an `(int)` cast to catch
    negatives; `src/events/SDL_scancode_tables.c:65` `keycode >= 0 && keycode < num_entries`;
    `src/events/SDL_events.c:882` pen axis checked against `SDL_arraysize` (E).
  - `src/audio/SDL_audiocvt.c:127-137` `SDL_ChannelMapIsBogus` rejects mappings `< -1` or
    `>= channels` (F).
- **Check:** every array indexed by an outside value has an explicit lower and upper bound test
  in the same function; a lookup with only an upper bound on a signed value is a violation.
- **Applies when:** indexing with values from drivers, files or users.
- **Don't apply when:** the index comes from a bounded internal loop.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-LIM-007: Treat a hint that is NULL, empty or unparseable as "use the built-in default", with the default stated at the read site.

- **Rationale:** clearing a hint restores the default with no special handling, and a bad string
  cannot push state into an undefined value.
- **Evidence:**
  - `src/SDL_hints.c:300-309` `SDL_GetStringBoolean(value, default)` returns the default for NULL
    or empty (A).
  - `src/timer/SDL_timer.c:582-587` timer resolution: "Unless the hint says otherwise", default 1 (D).
  - `src/events/SDL_events.c:483` `(hint && *hint) ? SDL_clamp(SDL_atoi(hint), 0, 3) : 0`;
    `src/events/SDL_keyboard.c:70-85` `DEFAULT_KEYCODE_OPTIONS` when empty;
    `src/events/SDL_mouse.c:53-61`, `:68-72`, `:79-85`, `:222-226`; boolean hints through
    `SDL_GetStringBoolean(hint, default)` at `src/events/SDL_events.c:463`, `:470` and
    `src/events/SDL_mouse.c:105`, `:112` (E).
  - `src/audio/SDL_audio.c:167-174` sample-frames hint used only if `> 0`;
    `src/audio/SDL_wave.c:1444-1457` unrecognised strings fall to `RiffSizeNoHint`, `:1793-1797`
    chunk limit used only if it parses, clamped to `SDL_MAX_UINT32` (F).
  - Scope: numeric hints are range-checked in some places (`SDL_events.c:483`, the audio and
    WAVE hints) but not all (`SDL_mouse.c:54` double-click time is taken as is), so clamping is
    not part of the rule.
- **Check:** each hint read handles NULL and `""` (and failed parses) by keeping a stated default.
  Dereferencing a hint unchecked, or leaving state undefined when the hint is cleared, is a
  violation.
- **Applies when:** configuration arrives as strings at run time.
- **Don't apply when:** values are validated centrally before callbacks see them.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-LIM-008: Bound the work done on untrusted file input with a default limit that a hint can override, and make strict-versus-lenient parsing a hint too.

- **Rationale:** corrupt or malicious files cannot waste unbounded time, and users who need to
  load unusual files can loosen the limits without rebuilding.
- **Evidence:**
  - `src/audio/SDL_wave.c:1777` `chunkcountlimit = 10000`; `:1792-1798` `SDL_HINT_WAVE_CHUNK_LIMIT`
    overrides it; `:1859-1862` "Abort after too many chunks or else corrupt files may waste time".
  - `src/audio/SDL_wave.c:2122-2124` the RIFF size, truncation and fact-chunk hints read before
    loading; `:716-721` truncation handling depends on the hint.
- **Check:** parser loops over untrusted structures have a counter limit; strictness is a
  setting, not hard-coded. A loop over file-supplied chunks with no limit is a violation.
- **Applies when:** parsing file formats supplied by users.
- **Don't apply when:** the input is trusted and internal.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-LIM-009: Process large or caller-sized requests in fixed-size chunks (4096 frames, 4096-byte copy buffers, 1024-byte load steps) so memory use and intermediate sizes stay bounded.

- **Rationale:** memory use stays bounded and the "potential integer overflows" of computing one
  huge intermediate size are avoided.
- **Evidence:**
  - `src/audio/SDL_audiocvt.c:1396-1397` "Process the data in chunks to avoid allocating too much
    memory (and potential integer overflows)", `chunk_size = 4096`.
  - `src/filesystem/posix/SDL_sysfsops.c:251` `maxlen = 4096`, `:270-274` copy loop.
  - `src/io/SDL_iostream.c:1431` `FILE_CHUNK_SIZE = 1024`, `:1457-1471` growth in chunk steps
    with the overflow test.
- **Check:** a loop over caller-sized data caps each step; a single scratch allocation of a
  caller-chosen size is a violation.
- **Applies when:** the input size is unbounded.
- **Don't apply when:** the data is small and known.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### SDL-PRF-001: Give the common case a fast path at the top of the function, with a comment saying what it skips; where the fast path rests on a cached flag, assert that the flag agrees with a fresh computation.

- **Rationale:** the frequent call stays cheap while the general path stays simple, and the
  comment records why skipping the rest is safe. The assertion catches a stale cached flag in
  debug builds.
- **Evidence:**
  - `src/SDL.c:704-708`: "Fast path for checking one flag" in `SDL_WasInit` (A).
  - `src/SDL_log.c:265-271`: "Bypass the lock for known categories", with the visibility caveat
    stated (A).
  - `src/SDL_hashtable.c:402-403`: iteration stops "because we've seen all the live items" (A).
  - `src/thread/pthread/SDL_syssem.c:75-87`: "Try the easy cases first": zero and infinite
    timeouts before the timed-wait set-up (D).
  - `src/audio/SDL_audio.c:1255-1258`: `SDL_assert(AudioDeviceCanUseSimpleCopy(device) ==
    device->simple_copy)` then "This is an extremely likely scenario, so we special-case it";
    `src/audio/SDL_audio.c:242-252`: the predicate (F).
  - `src/audio/SDL_audioqueue.c:558-571`: "Can we get all of the data straight from this track?";
    `src/audio/SDL_audiocvt.c:1228-1246`: "Not resampling? It's an easy conversion";
    `src/io/SDL_iostream.c:766-769`: the no-op seek from `SDL_TellIO` skips `fseek` (F).
  - The cached-flag assertion is seen only in the audio core.
- **Check:** shortcut branches carry a comment naming the case and why it is safe; a cached
  eligibility flag is paired with an assertion that recomputes it. A violation is an unexplained
  early return that skips locking or work, or a cached flag with no consistency check.
- **Applies when:** a function is called often and one case dominates.
- **Don't apply when:** the function is not hot, or the fast path duplicates logic for no
  measurable gain.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-PRF-002: Map hot memory primitives to the compiler builtin in the public header, and in hand-written fallbacks split aligned word-wide paths from unaligned byte paths.

- **Rationale:** callers get compiler-inlined `memcpy`; platforms without a C library still get a
  reasonably fast word loop that never makes misaligned word accesses.
- **Evidence:**
  - `include/SDL3/SDL_stdinc.h:2637-2643`: "Take advantage of compiler optimizations for memcpy":
    `SDL_memcpy` becomes `memcpy` unless `SDL_SLOW_MEMCPY`.
  - `src/stdlib/SDL_memcpy.c:32-36`: `__builtin_memcpy`, "twice as fast as the C code below";
    `:43-79`: the fallback checks alignment, then a `Uint32` loop, then the tail.
  - `src/stdlib/SDL_memset.c:46-64`: aligns the head byte by byte before the 32-bit loop.
  - `src/stdlib/SDL_murmur3.c:42-61`: aligned direct reads, `SDL_memcpy` for unaligned input.
  - Strength: Area C.
- **Check:** a word-sized pointer cast over a buffer of unknown alignment is a violation; so is a
  hand-written copy loop where a builtin is available.
- **Applies when:** writing low-level byte-processing loops in C that must run without libc.
- **Don't apply when:** the runtime's own primitives are always available and fast.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### SDL-PRF-003: Detect CPU capabilities once into a bitmask, and make each `SDL_HasX()` a one-line mask test through a shared macro.

- **Rationale:** CPUID and auxv queries are slow and may involve assembly or system calls;
  queries from hot paths must be cheap.
- **Evidence:**
  - `src/cpuinfo/SDL_cpuinfo.c:102-116`: `CPU_HAS_*` bit flags.
  - `src/cpuinfo/SDL_cpuinfo.c:1006-1075`: one computation fills `SDL_CPUFeatures` and
    `SDL_SIMDAlignment`, guarded by a reset value.
  - `src/cpuinfo/SDL_cpuinfo.c:1081`: `CPU_FEATURE_AVAILABLE(f)`; all 15 `SDL_HasX` functions
    that follow are one-line `return CPU_FEATURE_AVAILABLE(...)` (search run for this merge).
  - Strength: Area C.
- **Check:** a feature query that re-runs detection on each call is a violation.
- **Applies when:** capability detection is costly and stable for the life of the process.
- **Don't apply when:** capabilities can change at run time.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-PRF-004: Precompute conversion factors at init so hot getters do integer arithmetic only: a GCD-reduced numerator and denominator, or a 32.32 fixed-point multiplier when 128-bit math exists.

- **Rationale:** `SDL_GetTicks` is called constantly. Converting counter units to nanoseconds
  must not overflow or need a 64-bit divide by a large frequency on every call.
- **Evidence:**
  - `src/timer/SDL_timer.c:539-552`: factor storage for both strategies.
  - `src/timer/SDL_timer.c:612-623`: the factors computed once in `SDL_InitTicks`.
  - `src/timer/SDL_timer.c:649-655` and `:667-673`: the getters use them, splitting quotient and
    remainder to avoid overflow.
  - Strength: Area D.
- **Check:** hot conversion paths use factors computed once. A violation is
  `counter * 1000000000 / freq` on every call.
- **Applies when:** a high-frequency getter converts between unit systems.
- **Don't apply when:** the conversion is rare, so a direct formula's clarity wins.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-PRF-005: Recycle fixed-size nodes and blocks through free lists, so hot producer/consumer paths allocate nothing in steady state.

- **Rationale:** reusing nodes avoids allocator locks and latency spikes on the event queue, the
  timer thread and the real-time audio path. The timer service adds a hand-off shape around its
  free list: producers hold a spinlock only to link a node into a pending list, one owning thread
  sorts and dispatches, and the two groups of fields sit on separate cache lines.
- **Evidence:**
  - `src/timer/SDL_timer.c:313-327`: reuse a node from the free list before `SDL_malloc`;
    `:74-78`: "any thread might add a timer, but a single thread manages the active timer queue";
    `:58-59`: `cache_pad[SDL_CACHELINE_SIZE]` between main-thread and timer-thread fields;
    `:114-128` and `:350-356`: spinlock hand-off of pending and freed nodes, then a semaphore
    wake-up (D).
  - `src/events/SDL_events.c:159`: the `free` list in `SDL_EventQ`; `:1116-1124`: pop from it,
    else `SDL_malloc`; `:1183-1184`: push on cut; `:1041-1045`: freed only on shutdown (E).
  - `src/audio/SDL_audioqueue.c:28-34`: `SDL_MemoryPool` with `max_free`; `:112-113`: "Keeping a
    list of free chunks reduces memory allocations"; `:160-161`: track and chunk pools capped at
    8 and 4 free blocks (F).
  - `src/audio/SDL_sysaudio.h:234-235` and `src/audio/SDL_audio.c:2694-2723`: scratch buffers kept
    per object and reallocated only when they must grow (F).
  - Scope: only the timer has the single-service-thread hand-off, so it is context, not a requirement.
- **Check:** hot structures that churn equal-sized nodes reuse them. A violation is a
  `malloc`/`free` per event, per timer or per audio buffer, or producers locking the consumer's
  whole structure rather than linking into a pending list.
- **Applies when:** many small equal-sized allocations happen at a high rate, or a path has
  real-time deadlines.
- **Don't apply when:** the general allocator is already pooled and fast enough, or the
  allocation rate is negligible.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-PRF-006: Test a cheap condition (an atomic, a count or a flag) before taking a lock or doing slow work, and say so where the early read is racy.

- **Rationale:** the common case (nothing registered, already initialised, nothing pending) stays
  lock-free. Where the unlocked read can be stale, a comment records why that is harmless.
- **Evidence:**
  - `src/SDL_log.c:265-271`: priority read without the lock for known categories, with the
    visibility caveat in the comment (A).
  - `src/thread/SDL_thread.c:597-608`: `SDL_ShouldInit` reads the atomic status first and only
    tries a compare-and-swap while not yet initialised (D).
  - `src/events/SDL_eventwatch.c:46-48`: no filter and no watchers, return before locking;
    `src/events/SDL_events.c:1781-1783`: pump only if `SDL_sentinel_pending` is 0; `:2048-2049`:
    the disabled-event check is two array reads, with the bitmap block allocated lazily at
    `:2025-2027`; `src/events/SDL_keyboard.c:705`: the autorelease scan only if
    `autorelease_pending` (E).
  - `src/audio/SDL_audio.c:2784-2790`: `SDL_UpdateAudio` peeks at the pending list under a read
    lock and returns "nothing to do, check next time" before taking the write lock (F).
- **Check:** per-event or per-frame paths have a cheap early-out before locks and full scans. A
  violation is taking a mutex per event when nothing is registered, or an unlocked early read
  with no note on why its race is benign.
- **Applies when:** a path runs per event, per frame or per call and usually has nothing to do.
- **Don't apply when:** the early check would race in a way that matters.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

## DOC: Comments and documentation

### SDL-DOC-001: Keep the API reference in the public headers, as a column-1 `/**` comment before every declaration whose first sentence is the summary, and give internal headers only plain `//` (or `/* */`) comments, not doc blocks.

- **Rationale:** header readers and wiki readers see the same text, because the wiki is generated
  from the headers and synced back, and an API change and its documentation land in the same
  commit. Internal code stays terse; only the public header is a reference.
- **Evidence:**
  - `docs/README-documentation-rules.md:17-21`: "The wiki and headers share the same text";
    `:69-75`: `/**` comments "must start in the first column"; `:148-153`: "The first line is the
    summary"; `docs/README-contributing.md:104`: API documentation is edited in the header (B).
  - `include/SDL3/SDL_init.h:181-183`: the block before `SDL_Init` (B).
  - Search (run for this merge): all 541 `extern SDL_DECLSPEC` declarations in the 23 in-scope
    public headers are directly preceded by a column-1 `/**` block (B).
  - `src/SDL_utils_c.h:27-36,102`: one-line `//` notes on internal functions (A).
  - `src/thread/SDL_systhread.h:35-71`: `//` and `/* */` notes on each backend hook (D).
  - `src/events/SDL_keyboard_c.h:34-90`, `src/audio/SDL_sysaudio.h:58-80`: the same plain comments
    (E, F).
  - Search (run for this merge): 65 of the 68 in-scope internal headers contain no `/**` doc block.
    The exceptions are `src/SDL_hashtable.h` (24 blocks, kept because "this is over-documented
    because it was almost a public API", `src/SDL_hashtable.h:22-23`), one stray block at
    `src/SDL_utils_c.h:44`, and two banner lines in `src/audio/SDL_wave.h:25,27`.
- **Check:** every public declaration has a column-1 doc block directly above it starting with a
  one-sentence summary; internal headers carry no doc blocks unless the API is meant to go
  public. A violation is an undocumented public symbol, a reference kept in a separate
  hand-written file, or Doxygen blocks spreading into internal headers.
- **Applies when:** a library has a public API and generated reference documentation.
- **Don't apply when:** internal APIs are consumed by other teams and need reference docs of their
  own.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-DOC-002: In public doc comments use only the supported tags, in a fixed order (summary, remarks, one `\param` per parameter with the declared name and in order, `\returns` only on non-void functions, `\threadsafety`, `\since`, `\sa`).

- **Rationale:** a fixed structure lets the tool build consistent pages, and a reviewer or a
  script can check completeness mechanically.
- **Evidence:**
  - `docs/README-documentation-rules.md:90-98`: the supported tags and how many of each;
    `:353-357`: "wikiheaders will reorder standard sections".
  - `include/SDL3/SDL_init.h:223-237`: `\param`, `\returns`, `\threadsafety`, `\since`, `\sa` in
    that order.
  - `src/dynapi/gendynapi.py:380-422`: warns when the `\param` count or names, `\returns` or
    `\since` do not match the prototype (A, the generator that reads the headers).
  - Search (run for this merge) over the 541 exported functions in the 23 in-scope headers: every
    `\param` list matches the declared parameter names in order; no `void` function has
    `\returns` and every non-void one does; the standard tags appear in the standard order.
  - Strength: Area B, with the check in A's generator.
- **Check:** parse each doc block. A violation is a missing or misnamed `\param`, a `\returns` on
  `void` or a missing one, an out-of-order section, or another tag style (`@param`).
- **Applies when:** documentation is generated from structured comments.
- **Don't apply when:** the toolchain has its own fixed format; adopt the parts that fit.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-DOC-003: Write the fixed house wording: `\returns` of a fallible function says what failure returns and "call SDL_GetError() for more information", every public function has a `\threadsafety` line using the stock phrases where they fit, and a pointer parameter is noted only when it "may be NULL".

- **Rationale:** readers learn the error contract, the thread-safety contract and the nullability
  convention once. Thread safety becomes a required field that reads the same everywhere, and
  marking only nullable pointers keeps the tables short and makes the exceptions stand out.
- **Evidence:**
  - `docs/README-documentation-rules.md:277-292`: keep `\param`/`\returns` short, the
    `SDL_GetError()` exception, and the "May be NULL." convention.
  - `include/SDL3/SDL_init.h:224-225`: "true on success or false on failure; call SDL_GetError()
    for more information."; `include/SDL3/SDL_properties.h:111-112` (0 variant);
    `include/SDL3/SDL_iostream.h:268-269` (NULL variant).
  - `include/SDL3/SDL_init.h:227` "This function should only be called on the main thread.";
    `include/SDL3/SDL_iostream.h:477` "Do not use the same SDL_IOStream from two threads at
    once."; `include/SDL3/SDL_properties.h:149-151`: the stock phrase extended with the locks held.
  - `include/SDL3/SDL_iostream.h:718-719`, `include/SDL3/SDL_keyboard.h:85-86`,
    `include/SDL3/SDL_mouse.h:250-251`: "may be NULL."
  - Search (run for this merge) over the 23 in-scope headers: 84 copies of the exact bool
    sentence and 183 `\returns` blocks pointing to `SDL_GetError()`; 540 of 541 exported functions
    have `\threadsafety` (the miss is `SDL_HasSVE2`, `include/SDL3/SDL_cpuinfo.h:294`); 402 use "It
    is safe to call this function from any thread." and 45 "This function should only be called
    on the main thread."; 22 "may be NULL" notes.
  - Strength: Area B.
- **Check:** each fallible function's `\returns` names the failure value and the error query; each
  public function has a thread-safety line; each NULL-tolerant pointer parameter says so. A
  violation is free-form error wording, a missing or vague ("mostly thread safe") thread-safety
  line, or the NULL note on an argument the implementation dereferences unchecked.
- **Applies when:** an API has a uniform error convention, is usable from several threads, and
  takes optional pointer arguments.
- **Don't apply when:** functions cannot fail, the library is single-threaded, or the language has
  option types.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-DOC-004: Give every public symbol `\since This <kind> is available since SDL X.Y.Z.`, naming the stable (even) release that first ships it, and mark enum values and struct fields added later with a trailing "(since SDL X.Y.Z)".

- **Rationale:** users targeting an older stable release can see what they can rely on; since
  development releases are odd-numbered, the docs only cite releases that ship.
- **Evidence:**
  - `docs/README-documentation-rules.md:96,466-481`: one `\since` per comment, and member
    versioning with an example.
  - `docs/README-versions.md:5-10`: the odd/even policy.
  - `include/SDL3/SDL_mouse.h:119`: enum member "(since SDL 3.6.0)"; `include/SDL3/SDL_events.h:1162`:
    union member "(since SDL 3.6.0)"; `include/SDL3/SDL_properties.h:522`: `\since ... SDL 3.6.0`
    in a 3.5.x development tree.
  - Search (run for this merge) over the 23 in-scope headers: 1,095 of 1,096 `\since` lines use the
    standard sentence (the exception is `include/SDL3/SDL_events.h:910`, `\since 3.6.0`); every
    "since SDL X.Y.Z" cites an even minor version (3.2, 3.4 or 3.6). One cites an odd patch
    release, `include/SDL3/SDL_hints.h:2644` (3.2.5), against the policy that stable means even
    minor and even patch.
  - Strength: Area B.
- **Check:** every public symbol carries the standard sentence citing a released or the next
  stable version, and later-added members carry the note. A violation is a missing tag, a
  development version number, or an added member with no note.
- **Applies when:** a library has a long-lived stable ABI and users on older versions.
- **Don't apply when:** internal or unversioned code.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-DOC-005: Document enum values and struct fields with a trailing `/**< ... */` comment on the member's own line.

- **Rationale:** each member's meaning sits next to it, and the doc tool turns these comments into
  the "Values" and "Fields" tables.
- **Evidence:**
  - `include/SDL3/SDL_iostream.h:55-60`: `SDL_IOStatus` values; `include/SDL3/SDL_init.h:111-113`:
    `SDL_AppResult` values; `include/SDL3/SDL_init.h:80-87`: flag constants;
    `include/SDL3/SDL_events.h:345-347`: struct fields.
  - Search (run for this merge): 543 trailing `/**<` member comments in the 23 in-scope headers,
    and 22 preceding `/**` blocks inside type bodies, used for group notes such as
    `include/SDL3/SDL_events.h:317-319`.
  - Accepted gaps: self-describing value lists are left bare (`include/SDL3/SDL_properties.h:75-80`
    `SDL_PROPERTY_TYPE_*`, `include/SDL3/SDL_log.h:92-101` `SDL_LOG_CATEGORY_*`), as are a few
    flags (`SDL_INIT_HAPTIC`, `SDL_INIT_EVENTS`, `include/SDL3/SDL_init.h:83,85`) and padding
    fields (`include/SDL3/SDL_events.h:346`).
  - Strength: Area B.
- **Check:** members whose meaning is not obvious from the name carry a same-line `/**<` comment.
  A violation is an undocumented member that needs explanation, or a member comment in another
  style.
- **Applies when:** reference docs are generated for data types.
- **Don't apply when:** the structs are private.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-DOC-006: Open each public header with a `/** # Category<Name> */` Markdown overview that explains the subsystem's model and points to its entry functions.

- **Rationale:** each subsystem gets a conceptual introduction above its symbol list on the wiki,
  and it lives with the code. The category is the header name without `SDL_` unless a
  `/* WIKI CATEGORY: X */` line overrides it.
- **Evidence:**
  - `docs/README-documentation-rules.md:417-464`: how headers are categorised and how category
    documentation is written.
  - `include/SDL3/SDL_init.h:22-47`, `include/SDL3/SDL_properties.h:22-46`.
  - `include/SDL3/SDL_iostream.h:22-33`: with a `WIKI CATEGORY` override;
    `include/SDL3/SDL_begin_code.h:22-26`.
  - Search (run for this merge): each of the 23 in-scope public headers has exactly one
    `# Category` comment.
  - Strength: Area B.
- **Check:** each public header begins with a subsystem overview. A header with none, or one that
  only lists functions without explaining the model, is a violation.
- **Applies when:** a public API is split into subsystem headers.
- **Don't apply when:** single-header micro-libraries.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-DOC-007: Mark known gaps and doubts in place with `!!! FIXME:` and say what is wrong.

- **Rationale:** debt stays visible where the next reader will hit it, under one greppable tag,
  often with the intended fix.
- **Evidence:**
  - `src/SDL_assert.c:205`, `src/dynapi/SDL_dynapi.c:407` "can maybe handle older versions?" (A).
  - `src/stdlib/SDL_getenv.c:61` "reuse SDL_HashTable's lock."; `src/atomic/SDL_spinlock.c:159`;
    `src/atomic/SDL_atomic.c:28` (C).
  - `src/thread/SDL_systhread.h:74` "this declaration should be in SDL_thread_c.h, right?";
    `src/thread/pthread/SDL_systhread.c:186`, with a link (D).
  - `src/events/SDL_events.c:504` "This code is kinda ugly, sorry." (E).
  - `src/io/SDL_asyncio.c:327`, `src/io/generic/SDL_asyncio_generic.c:210` "this should probably
    have a hint to override", `src/audio/SDL_sysaudio.h:173` "rename this" (F).
  - Search (run for this merge) over the in-scope tree: 55 `!!! FIXME` markers in 22 files, against
    10 bare `FIXME`s (e.g. `src/atomic/SDL_spinlock.c:153`, `src/io/SDL_iostream.c:226`) and 6
    `TODO`s (e.g. `src/SDL_hashtable.c:25`); no `XXX`.
- **Check:** grep for `FIXME`, `TODO` and `XXX`. Each known-limitation note uses the house tag and
  states the problem. A violation is another tag, or a FIXME with no explanation.
- **Applies when:** a team keeps small debts in code rather than only in an issue tracker.
- **Don't apply when:** policy requires every debt to have a tracker entry; link it then.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-DOC-008: Cite the source of every borrowed or non-obvious algorithm or constant beside it (paper, RFC, URL, author) with its licence when adapted, and mark algorithms whose output others depend on `DO NOT CHANGE`.

- **Rationale:** a reader can check the code against the original and knows its provenance is
  clean; a well-meant "optimisation" that changes a depended-on result would silently break
  stored or matched values.
- **Evidence:**
  - `src/SDL_utils.c:100-101`: "Algorithm adapted with thanks from John Cook's blog post", with
    the URL (A).
  - `src/stdlib/SDL_iconv.c:350,437`: `// RFC 3629`, `// RFC 2781`; `src/stdlib/SDL_random.c:70-83`:
    the LCG constants, how they were tested, and the Steele/Vigna paper with DOI;
    `src/stdlib/SDL_murmur3.c:23-25`: public-domain origin; `src/atomic/SDL_atomic.c:49-70`: the
    striped spinlock design, credited (C).
  - `src/stdlib/SDL_crc16.c:23-31` and `src/stdlib/SDL_crc32.c:23-37`: public-domain origin, then
    "NOTE: DO NOT CHANGE THIS ALGORITHM / There is code that relies on this in the joystick code",
    with faster alternatives pointed to instead (C).
  - `src/time/SDL_time.c:25-28`: Howard Hinnant's date algorithms with a URL;
    `src/thread/generic/SDL_syscond.c:24-27`: the BeOS implementation and its authors;
    `src/timer/unix/SDL_systimer.c:36-46`: contributor note and the monotonic_clock project (D).
  - `src/events/scancodes_linux.h:23-26`: the mapping table names its source, the kernel's
    `input.h` (E).
  - `src/audio/SDL_audioresample.c:26-27,477-478`: the bandlimited-interpolation reference and the
    window formulas; `src/filesystem/unix/SDL_sysfilesystem.c:356-359`: functions copied from
    xdg-user-dirs, "adapted to work with SDL" and with their licence (F).
  - The `DO NOT CHANGE` marker appears only on the two CRCs.
- **Check:** magic constants, dense formulas or adapted code carry a reference comment; functions
  whose output is persisted or matched elsewhere carry a stability note. A violation is a
  borrowed algorithm with no source, or a depended-on checksum with no warning.
- **Applies when:** implementing standard algorithms, adapting third-party code, or producing
  output that other code stores or compares.
- **Don't apply when:** the algorithm is textbook (a linked-list insert) or the output is
  transient.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### SDL-DOC-009: In library sources write single-line comments with `//` and keep `/* ... */` for multi-line blocks; public headers keep `/* */` throughout.

- **Rationale:** one visual convention: a `/*` signals a paragraph worth reading and `//` a short
  note. The public headers are consumed by every compiler and language binding an application
  uses, so they stay with the traditional form.
- **Evidence:**
  - `src/thread/SDL_thread.c:29,72`: `//` one-liners; `:66-69`: a multi-line `/* */` block;
    `src/timer/SDL_timer.c:109-113`: a multi-line block (D).
  - Search (run for this merge) counting `//` comments against one-line `/* ... */` comments per
    directory, excluding generated and imported files: root `src/` 293 vs 16, `src/dynapi` 55 vs 0
    (A); `src/atomic` 31 vs 0, `src/cpuinfo` 51 vs 2, `src/stdlib` 275 vs 44, most of the 44 in the
    Windows-only `SDL_mslibc.c` and the imported `SDL_strtokr.c` (C); `src/thread` 169 vs 2,
    `src/timer` 79 vs 0, `src/time` 18 vs 0 (D); `src/io` 148 vs 0, `src/filesystem` 105 vs 4,
    `src/audio` 957 vs 23 (F). In `src/events` the one-line `/* */` hits are inline index
    annotations in data tables (`src/events/SDL_keymap.c:771-773` `/* 0 */ NULL,`); prose
    comments there use `//` (`src/events/SDL_events.c:163`) (E).
  - Slips: `src/thread/SDL_thread_c.h:58`, `src/thread/pthread/SDL_systhread.c:273`,
    `src/SDL.c:891,894`.
  - Public headers: 236 one-line `/* */` comments and no `//` comments outside URLs and `*//*`
    group closers in the 23 in-scope headers (e.g. `include/SDL3/SDL_init.h:57` "/* Set up for C
    function definitions, even when using C++ */") (B).
- **Check:** in `src/`, grep for `/* ... */` comments that open and close on one line outside data
  tables; each is a minor violation. In public headers, a `//` comment is a violation.
- **Applies when:** the library sources are built as C99 or later.
- **Don't apply when:** the code must build as C89 (as the public headers effectively must).
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### SDL-DOC-010: State an internal declaration's contract in a comment at the prototype whenever it has one: who calls it, its preconditions (`REQUIRES:`), what it must or must not do, locking, and who owns what it returns.

- **Rationale:** the internal header is the only specification a porter or backend author reads,
  so constraints such as "may not fail", "do NOT call SDL_SetError" or "don't free results" live
  next to the prototype.
- **Evidence:**
  - `src/SDL_utils_c.h:35-36`: "Returns 0/0 if either input is 0 or the ratio is too large";
    `:102`: when the function logs (A).
  - `src/thread/SDL_systhread.h:35-71`: every `SDL_SYS_` prototype commented, with an implementer
    rule at `:69-70` ("Return false if can't provide. Do NOT call SDL_SetError");
    `src/time/SDL_time_c.h:29-31` (D).
  - `src/events/SDL_events_c.h:39-49`: what the event lock protects; `src/events/SDL_mouse_c.h:107`:
    "(x) and (y) are never NULL and set to zero before call" (E).
  - `src/audio/SDL_sysaudio.h:58-80`: "Used by src/SDL.c", "Backends should call this", "Don't
    free results"; `src/audio/SDL_audioqueue.h:46-66`: `REQUIRES:` lines;
    `src/filesystem/SDL_sysfilesystem.h:25`: "return a string that we can SDL_free()";
    `src/io/SDL_sysasyncio.h:130-139` (F).
  - Scope limit (search run for this merge over the 43 in-scope `_c.h`/`SDL_sys*.h` headers): of
    242 `extern` function declarations, 115 have a comment directly above or on the line, 103
    follow another declaration in a group (often under one shared comment), and 24 start a group
    with no comment. Self-explanatory Init/Quit hooks are commonly left bare
    (`src/SDL_hints_c.h:28-31`, `src/events/SDL_eventwatch_c.h:40-44`, `src/timer/SDL_timer_c.h:32-35`).
    So the rule is "every contract is written down", not "every declaration has a comment".
  - Scope: the rule is that contracts are written at the prototype, not that every declaration has its own comment.
- **Check:** for each internal declaration with a precondition, locking rule, ownership transfer or
  caller restriction, the comment at the prototype states it. A violation is such a constraint
  found only in the implementation or not at all.
- **Applies when:** internal interfaces are implemented or called by several people or ports.
- **Don't apply when:** the function is file-local, or its name says everything and it has no
  contract.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-DOC-011: Explain dangerous or order-sensitive code in place, saying why, and write warnings that must not be missed in capitals.

- **Rationale:** concurrency and lifetime hazards are invisible in the code alone, and a reorder
  that looks harmless in review can break an invariant. The warning sits where a maintainer would
  change things.
- **Evidence:**
  - `src/dynapi/SDL_dynapi.c:82-83`: "BE CAREFUL CALLING ANY SDL CODE IN HERE, IT WILL BLOW UP";
    `src/SDL_properties.c:140-142`: why the table is freed by hand (recursive rwlock) (A).
  - `src/thread/pthread/SDL_sysmutex.c:70-73,136-140` and `src/thread/generic/SDL_sysmutex.c:72-75`:
    "The order of operations is important", with the reason; `src/thread/SDL_thread.c:362`:
    "Can't free later, we've already cleaned up TLS" (D).
  - `src/events/SDL_events.c:1714-1715`: "Check again before waiting: another thread might have
    added an event ... before wakeup_window was set" (E).
  - `src/audio/SDL_audio.c:1745-1750` ("BE CAREFUL WITH THIS."), `:1773` ("YOU MUST PROTECT KEY
    POINTS ..."), `:1343` ("PlayDevice SHOULD NOT BLOCK, as we are holding a lock right now");
    `src/audio/SDL_sysaudio.h:124`: "It has rules, don't use this if you don't know how to use
    it!" (F).
  - Capital-letter warnings are seen in A and F; D and E state the hazard in plain case.
- **Check:** lock juggling, temporary lock releases, statement order that guards a race or a
  lifetime, and calls that must not happen in a context have a comment explaining why. A
  violation is an unexplained ordering dependency or lock release.
- **Applies when:** code has concurrency or lifetime subtleties.
- **Don't apply when:** the order is a plain data dependency the code already shows; comments
  that repeat the code are noise.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### SDL-DOC-012: In event subsystem files that mix static helpers with exported functions, mark where the exported functions begin with a `// Public functions` comment.

- **Rationale:** readers can skip the static helpers and hint callbacks at the top and jump to the
  entry points.
- **Evidence:**
  - `src/events/SDL_keyboard.c:88`, `src/events/SDL_mouse.c:229`, `src/events/SDL_touch.c:48`,
    `src/events/SDL_quit.c:112`, `src/events/SDL_events.c:1614`; `src/events/SDL_pen.c:132`
    (`// public API ...`).
  - Search (run for this merge): the marker appears in 6 of the 7 event files with more than ten
    exported functions (the exception is `src/events/SDL_keymap.c`) and in no in-scope file
    outside `src/events/`. Placement is loose: in `src/events/SDL_quit.c` statics follow it.
  - Strength: Area E.
- **Check:** in a large events file, the first exported function is preceded by the section
  comment.
- **Applies when:** files mix many static helpers with exported functions.
- **Don't apply when:** files are small or all-public.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-DOC-013: Have the compiler and scripts check the doc comments: build with `-Wdocumentation` (an error under `SDL_WERROR`) with `\threadsafety` registered as a known tag, check `\param`/`\returns`/`\since` in the API generator, and compute "available since" from release tags.

- **Rationale:** a doc comment that refers to a missing parameter or uses an unknown tag fails the
  build, and version annotations are not typed from memory.
- **Evidence:**
  - `cmake/sdlcompilers.cmake:91-100` (`-Wdocumentation`, `-Werror=documentation` under
    `SDL_WERROR`), `:102-111` (unknown-command), `:113-121` (`-fcomment-block-commands=threadsafety`)
    (G).
  - `build-scripts/fnsince.pl:18-23`: reads `git tag`; `:135,143,157`: writes "This function is
    available since SDL ..." into the wiki pages, which wikiheaders syncs with the headers (G).
  - `src/dynapi/gendynapi.py:380-422`: warnings for mismatched `\param`, `\returns` and `\since`
    (A).
  - Strength: Areas G and A.
- **Check:** the build enables doc-comment diagnostics, and version notes come from a script.
- **Applies when:** API docs live in headers and are published.
- **Don't apply when:** docs are maintained separately from the code.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-DOC-014: Give each automated test case a doc comment saying what it exercises, listing the API under test with `\sa` lines.

- **Rationale:** readers can go from a public function to the tests that cover it, and the
  description doubles as the case's description string.
- **Evidence:**
  - `test/testautomation_events.c:42-47`: "Test pumping and peeking events." with
    `\sa SDL_PumpEvents`, `\sa SDL_PollEvent`.
  - `test/testautomation_iostream.c:92-97`: the same on a helper.
  - Search (run for this merge): 224 `\sa` lines in 15 of the 28 `test/testautomation_*.c` files;
    the others use a one-line `/** Call to X */` comment (`test/testautomation_timer.c:29-31`).
  - Strength: Area G.
- **Check:** each `static int SDLCALL <suite>_<case>` is preceded by a `/** ... */` naming the API
  it covers.
- **Applies when:** tests serve as documentation of API behaviour.
- **Don't apply when:** the test name alone fully states the case.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## TST: Testing and debug support

### SDL-TST-001: In automated tests, log each API call with `SDLTest_AssertPass("Call to X(...)")` and check its result with `SDLTest_AssertCheck(cond, "... expected: E, got: %…", actual)`.

- **Rationale:** the console log is the only failure report a CI run gives. Read top to bottom it is a trace of which call was made and what it returned, and a failed check prints both the expected and the actual value, so no debugger is needed to see what went wrong.
- **Evidence:**
  - `test/testautomation_timer.c:36-38`: `SDL_GetPerformanceCounter()`, then the pass line, then a check printing "expected: >0, got: %…".
  - `test/testautomation_timer.c:147-149`: same pair on removing an already-removed timer (expects false).
  - `test/testautomation_time.c:164-166`: same pair for an out-of-range month (expects -1).
  - `test/testautomation_properties.c:38-41`: same pair on `SDL_CreateProperties()`.
  - `test/testautomation_iostream.c:108-110`: same pair on `SDL_SeekIO`.
  - `test/testautomation_stdlib.c:20-22`: same pair on `SDL_strnlen`.
  - `src/test/SDL_test_assert.c:75-116`: `SDLTest_AssertCheck` logs pass or fail with the formatted message and counts it; `SDLTest_AssertPass` logs and counts a pass.
  - Counts (search run at the commit): 767 `SDLTest_AssertPass("Call to` lines in 18 files under `test/`; 2,346 `SDLTest_AssertCheck(` calls under `test/`; 23 of the 29 `test/testautomation_*.c` files use the "expected … got" wording.
- **Check:** each call under test is followed by a pass line naming the call and a check whose message prints the actual value. A violation is a bare condition with no actual value in the message, or a checked call with no preceding pass line. Testing the failure returns themselves is SDL-ERR-011.
- **Applies when:** a project has a home-grown test harness whose console log is the failure report.
- **Don't apply when:** the test framework already prints both sides of a failed assertion; follow its idiom.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-TST-002: Keep diagnostic tracing in the source behind a compile-time switch that is off by default (`#if 0` around `#define DEBUG_<X>`, a commented-out `// #define DEBUG_<X>`, or `#define DEBUG_<X> 0` tested with `#if`), so turning it on is a one-line edit.

- **Rationale:** developers get detailed traces of hot paths without writing new instrumentation, and release builds carry none of it, not even a branch.
- **Evidence:**
  - `src/SDL_error.c:72-77`: `#if 0` block that logs every error as it is set, with a comment saying when to enable it and warning that many internal errors are recoverable (area A).
  - `src/dynapi/SDL_dynapi.c:270-271`: `#define ENABLE_SDL_CALL_LOGGING 0` gates a logging wrapper for every public call; `:414-418` once compiled in, the wrappers are selected by the `SDL_DYNAPI_LOG_CALLS` environment variable (area A).
  - `src/events/SDL_keyboard.c:29-31`: `#if 0 / #define DEBUG_KEYBOARD / #endif`; used at `:228-230` and `:509-511` around `SDL_Log` (area E).
  - `src/events/SDL_mouse.c:33`: `// #define DEBUG_MOUSE`; used at `:852-854` (area E).
  - `src/events/SDL_touch.c:541-543`: the same trace line under a bare `#if 0` (area E).
  - `src/audio/SDL_sysaudio.h:27-34`: `DEBUG_AUDIOSTREAM 0`, `DEBUG_AUDIO_CONVERT 0`, and `LOG_DEBUG_AUDIO_CONVERT` defined to nothing when off (area F).
  - `src/audio/SDL_audiocvt.c:830-832` and `:1222-1224`: `#if DEBUG_AUDIOSTREAM` around `SDL_Log` (area F). `LOG_DEBUG_AUDIO_CONVERT` appears 80 times in `src/audio/SDL_audiotypecvt.c` and `src/audio/SDL_audio_channel_converters.h`.
  - Secondary form, commented-out log lines at useful points: `src/filesystem/SDL_filesystem.c:310`, `:332`, `:349`, `:488`; `src/audio/SDL_audio.c:870` (area F).
  - Exception noted: `src/timer/SDL_timer.c:26` has `// #define DEBUG_TIMERS` but nothing in the file tests it, so it is a leftover switch, not a counter-example.
- **Check:** trace logging in internal code is inside a named switch or `#if 0` that is off in the committed source. A violation is debug logging that always runs, or a runtime check on a hot path where a compile-time switch would do. Runtime diagnostics meant for users are SDL-TST-006.
- **Applies when:** a library has hard-to-observe internal behaviour (queues, conversions, state machines) that developers occasionally need to trace.
- **Don't apply when:** the project forbids dead code in source, or a runtime log level is cheap enough to leave on.
- **Strength:** core (areas A, E, F)
- **Basis:** practised (only the `SDL_error.c` switch carries an explanatory comment; the others are bare)
- **Transfer:** C-family

### SDL-TST-003: Keep static-analyser output clean by handling each false positive at its line with the reason stated (a `NOLINT(<check>)` naming the check, `SDL_NO_THREAD_SAFETY_ANALYSIS` with a comment, or a small code change commented as being for the analyser), and build analysis configurations without the dynamic-API indirection.

- **Rationale:** when the analysers report nothing, a new report gets attention. Each suppression is narrow and explains itself, so it can be reviewed and removed later, and no check is turned off for the whole tree.
- **Evidence:**
  - `src/dynapi/SDL_dynapi.h:62-63`: `SDL_DYNAMIC_API 0` under `__clang_analyzer__`, IntelliSense, `SDL_THREAD_SAFETY_ANALYSIS` and ReSharper, "so reports are more clear" (area A).
  - `src/SDL.c:588`: `(void)flags_initialized; // make static analysis happy, since this only gets used in error cases.` (area A).
  - `src/stdlib/SDL_string.c:1143`: `// NOLINT(clang-analyzer-core.uninitialized.Assign)`; `:1553`, `:2242`, `src/stdlib/SDL_memset.c:124`, `:133`: `NOLINTNEXTLINE(<check>)` (area C). Every `NOLINT` in `src/` and `test/` names its check (search at the commit: no bare `NOLINT`).
  - `src/thread/pthread/SDL_sysmutex.c:62`, `:127` and `src/thread/generic/SDL_sysmutex.c:64`, `:108`: `SDL_NO_THREAD_SAFETY_ANALYSIS // clang doesn't know about NULL mutexes` (area D).
  - `src/audio/SDL_audio.c:2198`: `result = false;  // to pacify the static analyzer, that doesn't realize SDL_SetError() always returns false.` (area F).
  - `src/audio/SDL_wave.c:1235-1236` and `:1366`: realloc of at least 1 byte "to keep static analysis happy" (area F).
  - `test/testautomation_audio.c:114`: `/* NOLINT(clang-analyzer-core.NullDereference): Checked for NULL above */` (area G).
  - Not part of the rule: `(void)x;` casts for unused values. There are 41 in 7 in-scope files, only 4 carry a comment (`src/SDL.c:588`, `src/SDL_assert.c:150`, `src/cpuinfo/SDL_cpuinfo.c:623`, `:645`), and unused callback parameters elsewhere (for example the hint callbacks in `src/events/SDL_events.c:481`) are left uncast. The cast is a habit in some files, not a rule.
- **Check:** each analyser suppression sits on one line or function, names the check or carries a reason, and no check is disabled tree-wide to quiet one site. A violation is a bare `NOLINT`, an unexplained `SDL_NO_THREAD_SAFETY_ANALYSIS`, or a check removed from `.clang-tidy` to silence one false positive.
- **Applies when:** the project runs static analysers (clang-tidy, the Clang analyser, thread-safety analysis) in CI.
- **Don't apply when:** no analyser is run; the suppressions would be noise.
- **Strength:** core (areas A, C, D, F, G)
- **Basis:** both
- **Transfer:** C-family

### SDL-TST-004: Test both the fast path and the portable fallback: choose optimised code at run time through the CPU-feature queries so a hint can mask it, rerun the automated suite with every feature masked, and call a macro-accelerated function through its parenthesised name to reach the plain C version.

- **Rationale:** CI machines have every SIMD extension and every compiler builtin, so without a switch the scalar and fallback code that some users actually run would never execute in testing.
- **Evidence:**
  - `src/cpuinfo/SDL_cpuinfo.c:935-1004`: `SDL_CPUFeatureMaskFromHint` parses `SDL_HINT_CPU_FEATURE_MASK` (`all`, `+`/`-` items); `:1072` applies it to the detected features, so every `SDL_Has*()` query obeys it (area C).
  - `include/SDL3/SDL_hints.h:724-755`: the hint documented, with the item list and the `+`/`-` prefixes (area B).
  - `src/audio/SDL_audiotypecvt.c:943-955` and `:969-981`: audio converters picked through `SDL_HasSSE41()`/`SDL_HasSSE2()`/`SDL_HasNEON()` with a `Scalar` else-branch; `src/audio/SDL_audioresample.c:541`, `:549` and `src/audio/SDL_audiocvt.c:359`, `:363` do the same, so the mask reaches them (area F).
  - `test/CMakeLists.txt:736-740`: `testautomation-no-simd` and `testplatform-no-simd` run with `SDL_CPU_FEATURE_MASK=-all` (area G).
  - `test/testautomation_stdlib.c:1021-1028`: `(SDL_size_mul_check_overflow)(...)` with the comment "This disables the macro that tries to use a gcc/clang builtin, so we test the fallback implementation instead"; again at `:1052`, `:1077`, `:1102` (area G). The macro it bypasses is `include/SDL3/SDL_stdinc.h:6323-6327`.
- **Check:** every optimised path is selected at run time through the feature queries (not only at compile time) and has a scalar branch, and a CI run forces that branch; every function shadowed by a builtin macro has a test calling the function form. A violation is a SIMD path chosen by `#ifdef` alone with no scalar alternative reachable at run time, or a macro-shadowed fallback no test reaches.
- **Applies when:** code has runtime-dispatched SIMD paths or function-like macros that replace real functions.
- **Don't apply when:** there is only one implementation.
- **Strength:** core (areas C, F, G; B documents the hint)
- **Basis:** both
- **Transfer:** any language (the parenthesised-name trick is C-family)

### SDL-TST-005: Register each library area's tests as static data: one `static const SDLTest_TestCaseReference` per case (function, name, description, enabled flag), a NULL-terminated array of case pointers, and one `SDLTest_TestSuiteReference` whose set-up and tear-down may be NULL.

- **Rationale:** the runner can list, filter, count and shuffle tests without running them, and disabling a case is a one-word change that still shows it in the listing.
- **Evidence:**
  - `include/SDL3/SDL_test_harness.h:75-98`: the case and suite structs; the comments say the case list ends in NULL and that NULL fixtures are skipped.
  - `test/testautomation_properties.c:385-419`: divider, four case references, NULL-terminated array, suite with NULL set-up and tear-down.
  - `test/testautomation_timer.c:177-207`: same, with a set-up function.
  - `test/testautomation_iostream.c:871-934`: same, with set-up and tear-down.
  - `test/testautomation_stdlib.c:1536-1560`: the libc-replacement layer gets its own suite of 14 cases in the same shape.
  - `test/testautomation.c:25-54`: one NULL-terminated array of suite pointers; `:111-121`: `--list` walks the tables and marks disabled cases.
  - Counts: 27 of the 29 `test/testautomation_*.c` files define a `SDLTest_TestSuiteReference`; 24 use the `/* ================= Test References ================== */` divider.
- **Check:** each test file ends with a reference table in this shape and its suite is listed in `testautomation.c`. A disabled case uses `TEST_DISABLED`, not `#if 0` around the reference.
- **Applies when:** C tests without reflection or test discovery.
- **Don't apply when:** the language's framework discovers tests itself.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-TST-006: Expose diagnostics that users may need in the field through hints and the log-priority system, off by default and cheap when off, rather than through special builds.

- **Rationale:** a user can switch on diagnostics in a shipped build with an environment variable, which makes bug reports from machines the developers cannot reach actionable.
- **Evidence:**
  - `src/SDL_log.c:406-419`: `DEBUG_INVOCATION` raises the default priorities and `SDL_HINT_LOGGING` sets per-category priorities at run time (area A).
  - `src/SDL_utils.c:663-666` with `src/SDL_utils_c.h:102-103`: `SDL_DebugLogBackend` logs which backend a subsystem chose at debug priority, so it shows up only when logging is turned up (area A).
  - `src/events/SDL_events.c:473-484`: `SDL_HINT_EVENT_LOGGING` verbosity, levels documented in the comment; `:1126-1128` each queued event logged when verbosity > 0; `:1020-1032` `SDL_EVENT_QUEUE_STATISTICS` reports the high-water mark at shutdown; `:1151-1152` the mark tracked (area E).
  - `src/audio/SDL_audio.c:1102`: the audio subsystem reports its chosen driver through `SDL_DebugLogBackend`; `:1922` and `:1958` `SDL_LogDebug(SDL_LOG_CATEGORY_AUDIO, ...)` on device open and reopen (area F).
  - `include/SDL3/SDL_hints.h:984-1006`: `SDL_HINT_EVENT_LOGGING` documented, "generally meant to be used to debug SDL itself"; `:2745-2774` `SDL_HINT_LOGGING` (area B).
- **Check:** diagnostics a user might need are switchable at run time and cost about one branch, or one priority check, when off. A violation is a diagnostic that exists only in a debug build when it would cost little to ship, or one that is on by default.
- **Applies when:** a library runs on machines its developers cannot reach.
- **Don't apply when:** the diagnostic is too costly to compile in; use a compile-time switch (SDL-TST-002).
- **Strength:** core (areas A, B, E, F)
- **Basis:** both
- **Transfer:** any language

### SDL-TST-007: Give a driver subsystem a "dummy" backend that really drives the core (it waits in real time, consumes playback and produces silence), mark it demand-only so automatic selection never picks it, and give it a hint to scale its timing.

- **Rationale:** the whole core (device threads, mixing, streams) can run headless in CI without hardware, and tests can run faster than real time.
- **Evidence:**
  - `src/audio/dummy/SDL_dummyaudio.c:32-36`: `WaitDevice` sleeps for the buffer's duration.
  - `src/audio/dummy/SDL_dummyaudio.c:52-60`: the delay computed from frames and rate, scaled by `SDL_HINT_AUDIO_DUMMY_TIMESCALE`.
  - `src/audio/dummy/SDL_dummyaudio.c:96-101`: recording returns a full buffer of silence.
  - `src/audio/dummy/SDL_dummyaudio.c:130-132`: bootstrap record with `demand_only` true; the field's meaning is stated at `src/audio/SDL_sysaudio.h:384` ("request explicitly, or it won't be available").
  - `src/audio/SDL_audio.c:1082-1084`: automatic driver selection skips demand-only drivers.
  - `test/CMakeLists.txt:650-662`: CTest runs every test with `SDL_AUDIO_DRIVER=dummy` (and the dummy video driver).
- **Check:** each pluggable subsystem has a no-hardware backend that goes through the real core paths, not one that stubs the API out, and it is never chosen without being asked for.
- **Applies when:** code drives hardware or services that are not present in CI.
- **Don't apply when:** the real dependency can be run cheaply in CI.
- **Strength:** local (audio is the only in-scope driver subsystem; the video dummy driver is out of scope)
- **Basis:** both
- **Transfer:** any language

### SDL-TST-008: Run one generic validation routine over every implementation of an interface, and loop each driver test over every compiled driver through the public enumeration API, honouring the driver hint to narrow the run.

- **Rationale:** every variant is held to the same contract, and the same test binary covers whatever drivers a CI machine has built in.
- **Evidence:**
  - `test/testautomation_iostream.c:98`: `testGenericIOStreamValidations` defined; applied at `:369`, `:402`, `:520`, `:559`, `:602`, `:634` to memory, const-memory, dynamic-memory and file streams.
  - `test/testautomation_audio.c:100`, `:106-119`: loop over `SDL_GetNumAudioDrivers()`/`SDL_GetAudioDriver(i)`, skipping drivers other than `SDL_HINT_AUDIO_DRIVER` when it is set; the same loop at `:164-188`.
- **Check:** for each interface with several implementations, one shared helper is used by every variant's test. A violation is copy-pasted per-variant checks that drift apart.
- **Applies when:** an interface has several implementations.
- **Don't apply when:** there is one implementation.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-TST-009: Draw all test randomness from the harness fuzzer, seeded per test from a hash of the run seed, suite, test and iteration, and print `--seed <s> --filter <test>` for each failure; draw the same random values whether or not test order is shuffled.

- **Rationale:** any failing randomised run can be replayed exactly, for one test alone, and a failure found with `--random-order` reproduces without it.
- **Evidence:**
  - `src/test/SDL_test_harness.c:111-168`: the exec key is the first half of the MD5 of run seed, suite name, test name and iteration.
  - `src/test/SDL_test_harness.c:242`: `SDLTest_FuzzerInit(execKey)` before each case; `:664-671` key computed per iteration and logged.
  - `src/test/SDL_test_fuzzer.c:46-50`: the fuzzer's context is reset from the key.
  - `src/test/SDL_test_harness.c:771-775`: "Harness input to repro failures" with `--seed` and `--filter`.
  - `src/test/SDL_test_harness.c:531-550`: the shuffle loop always draws and swaps only if `randomOrder`, with the comment at `:537-543` stating why; `:592-605` the same for cases within a suite.
  - Tests use it: `test/testautomation_iostream.c:103`, `test/testautomation_timer.c:76`, `:153`, `test/testautomation_events.c:54`, `test/testautomation_audio.c:602-604`. Counts: 14 of 29 `test/testautomation_*.c` files call `SDLTest_Random*`; none calls `rand`, `srand`, `random` or `SDL_rand*`.
- **Check:** no `rand()`, time-seeded or global RNG in tests; random values come from `SDLTest_Random*`. Optional behaviour that shares the RNG draws unconditionally and applies conditionally.
- **Applies when:** tests use random inputs.
- **Don't apply when:** tests are fully deterministic tables.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-TST-010: Count a test that made no assertions as not passed, and a test that never returned `TEST_COMPLETED` (or was aborted) as failed.

- **Rationale:** an empty or half-written test cannot show up as green.
- **Evidence:**
  - `src/test/SDL_test_assert.c:144-155`: `SDLTest_AssertSummaryToTestResult` returns `TEST_RESULT_NO_ASSERT` when nothing passed or failed.
  - `src/test/SDL_test_harness.c:263-275`: `TEST_STARTED` ("did not return a TEST_COMPLETED value; assume it failed") and `TEST_ABORTED` become failures; otherwise the assert summary decides.
  - `src/test/SDL_test_harness.c:674-682`: anything not passed or skipped is counted as failed; `:709-710` logged as "No Asserts".
- **Check:** the harness distinguishes "no assertions" from "passed" and requires an explicit completion value.
- **Applies when:** writing or choosing a test harness.
- **Don't apply when:** the framework already does this.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-TST-011: Fail the test run on any leaked allocation: run CI tests under the harness allocation tracker, print each outstanding allocation with a stack trace at exit, and have CTest fail on the summary line; offer a mode that fills new memory, and the grown part of every realloc, with random bytes.

- **Rationale:** every CI test doubles as a leak test with a backtrace per leaked block, and code that reads memory it never wrote fails visibly instead of seeing convenient zeros.
- **Evidence:**
  - `test/CMakeLists.txt:59`: `SDLTEST_TRACKMEM` option; `:687-692` adds `--trackmem` unless the target is `NOTRACKMEM`; `:705` `FAIL_REGULAR_EXPRESSION "Total: … in [1-9]… allocations"`; opt-out example `:384`.
  - `.github/workflows/generic.yml:232`: `-DSDLTEST_TRACKMEM=ON` in CI.
  - `src/test/SDL_test_common.c:641-644`: `--trackmem` and `--randmem` handled at start-up; `:712` `SDLTest_LogAllocations()` at quit.
  - `src/test/SDL_test_memory.c:146-193`: stack capture per allocation; `:448` the "Total: … in … allocations" line.
  - `src/test/SDL_test_memory.c:220-231`: `rand_fill_memory`; `:240` malloc filled; `:269-272` only the grown tail of a realloc filled; `:353-358` `SDLTest_RandFillAllocations`; calloc left zeroed (`:245-254`).
- **Check:** CI runs tests under an allocation tracker and treats leaks as failures; opt-outs are explicit per target. The debug allocator has a fill mode reachable from the command line.
- **Applies when:** a C library manages its own memory and has automated tests.
- **Don't apply when:** a sanitizer or Valgrind already runs on every test in CI.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### SDL-TST-012: Give every test a watchdog: the harness arms an SDL timer per case that exits the process, and CTest gives every non-interactive test a timeout (10 s unless the test declares its own) scaled by a configurable multiplier.

- **Rationale:** a hang becomes a failure with a clear cause, and slow CI machines get more time without editing tests.
- **Evidence:**
  - `src/test/SDL_test_harness.c:57`: per-case timeout (3600 s); `:173-211` the timer and `SDLTest_BailOut`, which calls `exit(TEST_ABORTED)`; `:248` armed before each case.
  - `test/CMakeLists.txt:648`: `SDLTEST_TIMEOUT_MULTIPLIER`; `:711-716` default 10 s times the multiplier; `:369`, `:444` per-test overrides (120, 40).
  - `.github/workflows/create-test-plan.py:563` and `:688`: multipliers 2 and 4 for slow CI jobs.
- **Check:** every automated test has a timeout; long tests declare theirs with `NONINTERACTIVE_TIMEOUT`.
- **Applies when:** tests can block (threads, timers, devices).
- **Don't apply when:** the runner already enforces timeouts by default.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-TST-013: Declare every test program through one CMake function with keyword flags (`NONINTERACTIVE`, `NEEDS_RESOURCES`, `THREADS`, `NOTRACKMEM`, ...), reject unknown keywords, and register only `NONINTERACTIVE` programs with CTest, run with the dummy drivers.

- **Rationale:** interactive demos and automated tests share one build, but only those that need no human and no hardware run in CI.
- **Evidence:**
  - `test/CMakeLists.txt:158-162`: `add_sdl_test_executable` parses the keywords and stops with `FATAL_ERROR` on unknown ones.
  - `test/CMakeLists.txt:193-196`: `NOTRACKMEM` and `NONINTERACTIVE` recorded as target properties.
  - `test/CMakeLists.txt:650-662`: the CTest environment selects the dummy audio and video drivers and `SDL_ASSERT=abort`.
  - `test/CMakeLists.txt:665-668`, `:696-700`: `add_sdl_test` creates a CTest entry only for non-interactive targets.
- **Check:** every automated test is declared through the function and marked non-interactive; no CI test needs a display or sound card. A violation is a raw `add_test` or an interactive program registered with CTest.
- **Applies when:** a project mixes demo programs and automated tests.
- **Don't apply when:** all test programs are automated.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### SDL-TST-014: Leave global state as you found it: flush shared queues at the start and end of tests, save and restore hints and callbacks a test changes, remove temporary files in set-up and tear-down while ignoring "not found", run the suite that cycles subsystems last, and run file-creating test binaries serially.

- **Rationale:** the tests share one process and one working directory, so leftovers from one test must not change another's result.
- **Evidence:**
  - `test/testautomation_events.c:57-58`: flush all events at the start; `:99-100` flush again "otherwise other tests that rely on event are in bad state".
  - `test/testautomation_hints.c:105-109`, `:128-129`: each hint's original value copied and set back.
  - `test/testautomation_log.c:20`, `:26`: the log output function saved in set-up and restored in tear-down.
  - `test/testautomation_iostream.c:42-45`: files from previous runs removed, errors ignored; `:82-87` tear-down removes them.
  - `test/testautomation.c:52`: subsystems suite last, "not interfere with other test environment"; `src/test/SDL_test_harness.c:518-519` keeps it out of the shuffle.
  - `test/CMakeLists.txt:741-742`: `RUN_SERIAL` for the two testautomation runs, which create temporary files.
- **Check:** tests that touch global queues, hints, callbacks or files restore them. A violation is a test that passes alone and fails after another.
- **Applies when:** tests share process-wide state.
- **Don't apply when:** each test runs in a fresh process with a fresh directory.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-TST-015: Test range and size handling at the edges: table tests carry the type limits and the cases on both sides of overflow, and the harness fuzzer offers boundary-value generators (`b1`, `b1+1`, `b2-1`, `b2` inside; `b1-1`, `b2+1` outside) for random edge inputs.

- **Rationale:** off-by-one and overflow bugs live at the edges, not in uniformly random values.
- **Evidence:**
  - `test/testautomation_stdlib.c:979-1003`: multiplication and addition tables including `SDL_SIZE_MAX`, `SDL_SIZE_MAX / 2 + 1` and the first overflowing values; `:1017-1041` the table loop.
  - `test/testautomation_stdlib.c:1341`: `SDL_wcstol` at `2147483647`.
  - `test/testautomation_time.c:65-73`: edge dates (the nanosecond either side of the epoch, a leap day, dates before 1970).
  - `src/test/SDL_test_fuzzer.c:155-236`: unsigned boundary generator with worked examples in the comment; `:278-362` signed; `:231`, `:357` `SDL_Unsupported()` when no outside value exists.
  - Limit: outside the harness's own self-test (`test/testautomation_sdltest.c`) no in-scope test calls the boundary generators, so the practised part of the rule is the edge tables.
- **Check:** tests of size or range handling include the limits and the values just past them. A violation is a range function tested only with mid-range values.
- **Applies when:** functions take sizes, counts or ranged integers.
- **Don't apply when:** inputs are not numeric.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### SDL-TST-016: Gate CI on warnings and static checks: warnings as errors in CI by default (clang-tidy findings included), CMake dev warnings as errors, source-check scripts, and a poisoned copy of SDL's headers in the toolchain include path; one function applies the warning set to every target.

- **Rationale:** each job fails on any new warning, lint hit, wrapper bypass or accidental use of an installed SDL instead of the tree being built.
- **Evidence:**
  - `.github/workflows/create-test-plan.py:228`, `:257`: `clang_tidy` and `werror` default to true per job; `:948-949` Ubuntu jobs run the source checks; per-job opt-outs carry reasons (for example `:431`, `:679`).
  - `.github/workflows/generic.yml:227-233`: `-Werror=dev -Werror=deprecated`, `-DSDL_WERROR`, `-DSDLTEST_TRACKMEM=ON`, `-DSDL_CLANG_TIDY`.
  - `.github/workflows/generic.yml:174-189`: every public header copied into the toolchain as `#error "System SDL headers must not be used by build system"`.
  - `.github/workflows/generic.yml:435-441`: `test-versioning.sh` and `check_stdlib_usage.py`.
  - `.clang-tidy:1-59`: a curated check list, with SDL's assert macros registered for `bugprone-assert-side-effect`.
  - `CMakeLists.txt:4182-4190`: clang-tidy runs with `--warnings-as-errors=*` when `SDL_WERROR` is set.
  - `cmake/sdlcompilers.cmake:38-157`: `SDL_AddCommonCompilerFlags` adds `-Wall`, `-Wundef`, `-Wfloat-conversion`, `-Wshadow`, `-Wimplicit-fallthrough`, and `-Werror` plus `--no-undefined-version` under `SDL_WERROR`; applied at `CMakeLists.txt:516`, `:524`, `:540` and `test/CMakeLists.txt:184`.
- **Check:** CI fails on warnings and on each custom check; the warning set lives in one function used by every target; a job that turns `werror` or clang-tidy off says why.
- **Applies when:** a project has CI across several compilers.
- **Don't apply when:** third-party toolchains produce warnings you cannot fix; turn `werror` off for that job only, as SDL does.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language
